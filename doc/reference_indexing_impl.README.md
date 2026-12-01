# JBrowse reference resolution: integration design

This document describes the reference-resolution design for `CBIIT/icdc-dataloader`.
It distinguishes the reviewed demo from proposed behavior and lists the remaining
owner confirmations. It does not certify the deployed implementation.

## 1. Execution and placement

### Placement

Prefect orchestrates the loader process that writes to OpenSearch. OpenSearch
stores and serves the indexed results; it is not the Prefect service.

The indexing process reads BAM and VCF headers to identify the reference used
by inspected files, grouped by study and file type. `es_loader.py` invokes the
resolver under the repository's `jbrowse/` package in the existing loader runtime.
The same module can also be invoked independently by a scheduled job.

The deployed Prefect flow/task, worker, source revision, and dependency on
successful Neo4j loading must be recorded by the pipeline owner.

### Execution modes

Reference processing can run in three modes, listed in order of preference:

1. **Both — Preferred:** Inspect files on a schedule and save results. During indexing, run reference processing only for newly added BAM/VCF files or pending retries, reusing saved results where valid.
   - **Reason:** Prepares results in advance while handling newly added files.
   - **Trade-off:** Requires result persistence and coordination to prevent duplicate inspection or overlapping publication.
2. **During indexing:** Read headers within the indexing run, reusing saved results for unchanged files.
   - **Reason:** Fits the existing pipeline without a separate schedule.
   - **Trade-off:** New files increase indexing time.
3. **On a schedule:** Inspect headers separately and save results for indexing.
   - **Reason:** Keeps header inspection out of indexing.
   - **Trade-off:** New files may remain unresolved until the next run.

**Recommendation:** Start with processing during indexing and saved-result reuse.
Add scheduled processing when inspection time or file volume justifies it. New
Production schedules/triggers remain outside the integration-contract ticket.

**Reviewed demo:** Indexing integration and standalone commands are available.
The supplied snapshot selects one representative per study/type and stores results
in OpenSearch. The five-success sampling, retry policy, and `reference_store`
workflow below describe the intended design; later local changes need verification.

### New-file gate

Automatic reference processing runs only when newly added eligible BAM/VCF UUIDs
are detected, or a previously failed new-file task is due for retry. A scheduled
invocation may check the inventory and exit without performing reference work.

- Compare the current eligible UUID inventory with the last successfully committed inventory checkpoint associated with `reference_store`.
- If there are no new UUIDs and no eligible pending retries, skip header inspection and leave `reference` and `reference_store` unchanged.
- Process only affected study/file-type groups and reuse valid saved evidence.
- Commit the new inventory checkpoint only after reference publication and store refresh have completed successfully.
- Keep failed new-file work pending; do not hide it by marking the run complete.

The inventory checkpoint must track all file UUIDs considered in a completed
sampling run, separately from the UUIDs actually inspected. Otherwise unsampled
files would incorrectly appear new on every invocation. A checkpoint records
inventory coverage, not evidence that every file's header was read.

This gate applies to reference processing, not all OpenSearch indexes. Study,
clinical, or other metadata changes may still require ordinary indexing.
Changed content under an existing UUID, catalog/resolver changes, and restoration
of a deleted index require an explicit maintenance/remap/recovery invocation;
they do not automatically bypass the new-file gate. Immutable content identity
is still required to validate saved evidence when it is reused.

### Design flow

```mermaid
flowchart TD
    A["Prefect indexing run or scheduled invocation"] --> B["Read eligible UUID inventory and saved checkpoint"]
    B --> Q{"New BAM/VCF files or due retries?"}
    Q -->|No| S["Skip reference processing; preserve both indexes"]
    Q -->|Yes| R["Load and validate catalog"]
    R --> C{"Inputs valid?"}
    C -->|No| X["Stop reference processing; preserve published results and store"]
    C -->|Yes| D["Read saved evidence and versions from reference_store"]
    D --> E{"Saved evidence reusable?"}
    E -->|Yes| F["Reuse result or remap evidence for changed catalog"]
    E -->|No| G["Randomly inspect files: target 5 successes; cap 25 distinct attempts"]
    F --> H["Assemble candidate results; record errors and conflicts"]
    G --> H
    H --> I{"Candidate passes publication checks?"}
    I -->|No| X
    I -->|Yes| J["Preserve reference_store; reload reference"]
    J --> K{"Publication validated?"}
    K -->|No| L["Restore previous result set from reference_store"]
    K -->|Yes| M["Create and validate temporary store copy"]
    M --> N{"Store copy validated?"}
    N -->|No| O["Keep previous reference_store; log refresh failure"]
    N -->|Yes| P["Replace reference_store; commit version and inventory checkpoint"]
```

The flow describes indexing publication. A scheduled invocation uses the same
preparation logic; any publication is still coordinated by the loader. Exact
publication checks and concurrency controls are review decisions. A failed
inspection remains an explicit outcome, not an automatic whole-run failure.
On the first run, no previous stored result set exists to restore.

The backend reads `reference` through GraphQL. Reload/restore can temporarily
make it unavailable or incomplete. Saved evidence must be read and candidate
results prepared before clearing `reference`.

## 2. Implementation components

| Component | Responsibility |
| --- | --- |
| `es_loader.py` | Invokes reference processing and coordinates loader publication. |
| `jbrowse/reference_loader.py` | Gets file access, reads BAM/VCF headers, and prepares reference results. |
| `jbrowse/canonical_reference.py` | Maps evidence using the YAML reference catalog. |
| `jbrowse/reference_snapshot.py` | Proposed helpers for copying, validating, and restoring stored result sets. |
| `es_loader.yml.j2` | Configures file-service access and the [reference catalog](#reference-catalog) location/version. |
| Reference catalog YAML | Defines canonical references, aliases, inspection settings, UCSC URLs, and version information. |

The Python modules run synchronously within the existing loader process. No
separate resolver service or container is required.

**Inspection scope:** Target five successful header inspections per study and
file type, with at most 25 distinct attempted files per group. BAM and VCF are
the initial formats. Other formats require corresponding reader implementations.

### Reference catalog

Catalog location:
[reference-genome-catalog/references-v1.0.0.yml](https://github.com/CBIIT/bento-jbrowse-viewer/blob/main/reference-genome-catalog/references-v1.0.0.yml).

The reference catalog YAML provides:

- **Canonical reference IDs** and assembly versions.
- **Aliases and matching terms** for interpreting header evidence.
- **JBrowse assembly names** for viewer configuration.
- **UCSC URLs** for chromosome/sequence APIs, hosted `.2bit` sequences, and optional chromosome-size files.
- **Eligible file types**, initially BAM and VCF.
- **Inspection limits** per study and file type.
- **Catalog schema and release versions** for tracking changes.

The loader records the catalog release, commit when established, and content
SHA256 with mapping results. A branch URL alone does not establish the exact Git
commit. Published catalog releases remain unchanged; updates receive a new release.

The catalog configures eligible formats and sampling limits. It does not create
readers for unsupported formats. The maximum distinct attempt count should also
be configurable, with the proposed initial value of 25.

## 3. Input and file access

### Accessing file UUIDs from Neo4j

Data loading first creates file nodes in Neo4j. Indexing copies UUIDs and
metadata into the OpenSearch `files` index, which the demo resolver reads.
Build `files` before reference processing when both run together. Existing
Neo4j files can be reindexed without loading new metadata.

### Selecting eligible file types

The intended resolver uses the inventory's file-type/format metadata to select
formats configured in YAML. The implementation must explicitly normalize the
actual source field: the reviewed demo reads `file_format` and filename extensions,
not `file_type`. File type does not identify unchanged content.

### File selection

Randomly select distinct eligible UUIDs per study/type, aiming for five successful
header inspections. Replace a failed file with another unattempted file after its
bounded retries. Stop at five successes, 25 distinct files, or exhaustion of the
eligible inventory, whichever occurs first.

Do not count retries as additional distinct files. A readable header with no
reference metadata counts as an inspection success but records missing evidence.
Do not replace a successfully inspected file because its evidence conflicts with
another reference. Record selected UUIDs, outcomes, and the stopping reason.

### Accessing files through the file-service API

Call `GET {file_service_api}/{file_uuid}` to obtain a plain-text temporary S3
URL, then use `pysam` to read the BAM/VCF header. This URL provides access to study
data; the reference genome sequence is hosted by UCSC. Do not persist signed URLs.

### Identity and matching index: confirmation required

The authoritative immutable file-content identity and matching BAI/CSI/TBI
identity/association/access must still be documented. UUID and file type do not
establish these. Do not claim unchanged-content reuse until the identity contract
is confirmed. Catalog version and resolver version are separate invalidation inputs.

## 4. Reference result structure

Reference results include study and file-format information, header evidence, canonical reference mappings, catalog provenance, and UCSC reference URLs.

### GraphQL definition

```graphql
type ReferenceTrack {
  """Study identifier, such as ORGANOIDS01."""
  study_code: String!
  """File format represented by this document: BAM or VCF."""
  file_format: String!
  """Header collection result: collected, missing, or error."""
  status: String!
  """Exception class when header collection failed; otherwise null."""
  error_type: String
  """Canonical reference ID. Null for conflicts or collection errors."""
  reference_id: String
  """Canonical matching result: matched, defaulted, conflict, or error."""
  mapping_status: String
  """Whether sequence content was verified. Header matching alone does not verify sequence identity."""
  sequence_verified: Boolean
  """JBrowse assembly name associated with the canonical reference."""
  jbrowse_assembly_name: String
  """UCSC assembly identifiers and URLs obtained from the reference catalog."""
  ucsc_reference: UcscReference
  """Release version of the reference catalog."""
  catalog_release: String
  """Git commit SHA when established for the loaded catalog; otherwise null."""
  catalog_commit: String
  """SHA-256 fingerprint of the catalog contents used for mapping."""
  catalog_sha256: String
  """Original header evidence and source UUIDs."""
  reference_seq_evidence: [ReferenceSequenceEvidence!]!
}
type UcscReference {
  """UCSC genome identifier, such as canFam3 or GCF_011100685.1."""
  genome: String
  """Assembly hub URL when using a UCSC GenArk assembly."""
  hub_url: String
  """UCSC API endpoint for chromosome names and lengths."""
  chromosomes_api_url: String
  """UCSC sequence API endpoint; requests also supply genome, chromosome, and coordinates."""
  sequence_api_url: String
  """UCSC-hosted .2bit sequence URL used by JBrowse."""
  two_bit_url: String
  """Optional chromosome names and lengths file."""
  chrom_sizes_url: String
}
type ReferenceSequenceEvidence {
  source_file_uuid: String!
  source: String!
  key: String!
  value: String!
}

```


### OpenSearch mapping additions

Add the following properties to the existing `reference` index mapping:

```yaml
catalog_release:
  type: keyword
ucsc_reference:
  type: object
  properties:
    genome:
      type: keyword
    hub_url:
      type: keyword
      index: false
    chromosomes_api_url:
      type: keyword
      index: false
    sequence_api_url:
      type: keyword
      index: false
    two_bit_url:
      type: keyword
      index: false
    chrom_sizes_url:
      type: keyword
      index: false

```


`index: false` keeps URLs stored and retrievable without making them searchable.
UCSC `.2bit` references do not require separate FASTA `.fai` or `.gzi` indexes. The optional chromosome sizes file provides sequence names and lengths.

### Data flow and publication

- The reference catalog defines the UCSC identifiers and URLs.
- The resolver includes these values and catalog provenance in saved mapping results.
- The OpenSearch loader is the only component that publishes the reference fields to the `reference` index.
- The GraphQL API exposes the published fields to JBrowse.
- JBrowse uses the UCSC API for chromosome metadata and the hosted `.2bit` file for sequence access.

### Implementation updates

1. Add `ucsc_reference` and `catalog_release` to the reference catalog.
2. Update the catalog reader and resolver output to preserve these values.
3. Update the OpenSearch mapping and loader publication fields.
4. Update the GraphQL schema and Java resolver output-property list.
5. Update the frontend query and viewer configuration to consume the published UCSC URLs.
Schema and mapping changes alone do not populate the new fields.

## 5. Result storage, reuse, and recovery

### Current storage and index structure

The demo stores evidence and mappings in `reference` with document keys such as
`{study_code}:{file_format}`. The proposed design adds a reserved result store:

| Index | Purpose |
| --- | --- |
| `reference` | Current results consumed by the backend GraphQL API. |
| `reference_store` | Most recent validated result set retained for reuse and recovery. |

The store preserves the source document mapping, IDs, evidence, canonical
mappings, catalog provenance, and UCSC URLs. Store support does not require
changes to the existing `ReferenceTrack` fields.

### First run

1. Populate and validate `reference`.
2. Copy the validated results into `reference_store`.
3. Validate the saved copy and record its version.

No previous result set is available for recovery until this succeeds. Partial
first-run writes must not be treated as a known-good source on a later retry.

### Subsequent runs

1. Preserve `reference_store` and read the successful inventory checkpoint.
2. Check for newly added BAM/VCF UUIDs or eligible pending retries. If neither exists, skip automatic reference processing.
3. For affected groups, compare content/catalog/resolver identities and reuse valid saved evidence.
4. Prepare and validate the candidate result set before clearing `reference`.
5. Clear/reload only `reference`, then validate publication.
6. If publication fails, restore the previous result set from `reference_store`.
7. If publication succeeds, create and validate a temporary store copy before replacing `reference_store`.
8. Commit the store version and inventory checkpoint only after successful publication and store refresh.

An explicit maintenance/remap/recovery invocation can process existing files or
restore a missing index without new UUIDs. Normal automatic runs use the gate above.

Exclude `reference_store` and temporary store indexes from ordinary index
rebuilding. Coordinate overlapping scheduled/indexing runs so an older run cannot
replace newer validated data. A failure refreshing the store leaves the previous
store intact and must be reported, even if publication itself succeeded.

Upserts alone are not an exact replacement: they leave old IDs absent from the
new result set. Store refresh and full restoration must reproduce the complete
selected set of IDs/documents. Do not discard the only known-good copy while
replacing the store. The exact safe promotion mechanism remains to be documented.

The backend continues to read `reference`; availability can be interrupted during
reload/restore. Restoring a previous published set does not establish a valid
mapping for newly added or changed file content. Such files remain unresolved.

### Store version

Record the result-set version in the store index's mapping `_meta`:

```json
{
  {
  "_meta": {
      "target_version": "1.0.0",
      "updated_at": "2026-11-30T20:00:00Z"
    }
  }
}
```

Record a new version only after a complete successful store refresh. Documents
retain catalog provenance. The store version identifies the saved result set;
it is not a substitute for file-content, catalog, or resolver identity.

### Permissions and publication ownership

The loader is the only publisher of the reference fields. It manages copying,
validation, and recovery through the proposed store helpers. Its environment
role needs appropriate access to `reference`, `reference_store`, and temporary
store indexes. The backend needs read access to `reference`, not store-management
permissions. Record the publication/recovery owner and their acknowledgement.

### Protection boundary and requirement agreement

This design supports reuse and rollback inside OpenSearch. It does not protect
against loss of both indexes or the entire OpenSearch service.

The original ticket requires results outside OpenSearch. Accepting preserved
OpenSearch indexes instead requires an explicit requirement change and owner
agreement. That requirement is outstanding until the change is accepted or an
external durable store is provided.

## 6. Retry and failure handling

### Reference catalog failures

- Load/validate the catalog before inspection or modifying `reference`.
- Retry temporary network/server failures up to three attempts.
- If still unavailable, fail reference processing and preserve existing results.
- Invalid YAML or catalog configuration needs correction, not repeated retries.

### File-service and header-inspection failures

- Retry temporary connection, timeout, rate-limit, and server failures within a bounded per-file limit.
- Renew an expired signed URL through the file service within that limit.
- After retries fail, log the failure and choose another unattempted eligible file.
- Stop at five successful inspections, 25 distinct file attempts, or exhaustion of eligible files, whichever occurs first.
- Retrying a UUID does not consume another distinct-file attempt, but does consume its retry/time budget.
- Persistent permission errors, missing files, and malformed input are recorded; do not endlessly retry them.
- Keep all readable evidence, including missing-metadata and conflicting outcomes.

The reviewed file-service call uses 10-second connection and 30-second read
timeouts. Confirm the target per-file retry count, backoff delays, and a separate
hard deadline for native header inspection. Those limits remain review items;
a requests timeout does not bound a blocked native reader.

### Study-level outcomes

- Five successful inspections complete the target sample even if earlier attempts failed.
- Fewer than five successes produce an incomplete sample; record whether inventory exhaustion or failures caused it.
- Zero successes produce an error for that study/type.
- A readable header without reference metadata is a successful inspection with missing evidence.
- Conflicting evidence produces `mapping_status: conflict` and requires review.
- Access failures do not justify assigning the default reference.

Sample completeness is distinct from collection/mapping status. Its stored
fields and GraphQL exposure remain to be agreed; the current schema does not
encode sample counts or completeness. Logs must record the counts in the meantime.
The acceptance policy deciding whether incomplete/conflicting candidates are
published must also be documented before rollout.

### Scheduled recovery

Proposed transient-failure recovery intervals:

1. Retry unresolved work after 15 minutes.
2. If it still fails, retry after one hour.
3. Return to the normal schedule after those attempts and notify the configured owner/channel.

Reuse successful unchanged results. Permanent errors wait for corrected access,
metadata, or configuration. The normal schedule and notification destination
remain to be agreed. GraphQL may expose status but is not itself an alert channel.
New Production schedules remain outside this ticket's implementation scope.

## 7. Logging and monitoring

Use the existing loader logger for reference-processing events. Logs include:

- Run ID, timestamps, and catalog release/hash.
- Study, file type, selected UUIDs, attempts, replacements, and stopping reason.
- Inspection outcomes, durations, retries, and sanitized error classifications.
- Reused, newly inspected, or remapped results.
- Sample success/failure counts, incomplete samples, and mapping conflicts.
- Store version, validation, publication, store-refresh, and recovery outcomes.

Never log signed URLs, credentials, or tokens. Check native-reader diagnostics
as well as Python logging; the demo's exception-message suppression alone does
not ensure every output stream is sanitized.

For Prefect executions, make logs available in the relevant flow/task run.
Independent scheduled runs must use the environment's central logging destination.
Record the actual log location and operator access instructions during deployment.

## 8. Review decisions and closure

| Item | Required confirmation |
| --- | --- |
| Pipeline | Deployed Prefect flow/task, worker, source revision, invocation, and dependency order. |
| Execution | Initial selected mode and coordination of overlapping runs. |
| Identity/access | Authoritative file-content identity and matching data-index identity/access. |
| Result handling | Completeness fields, candidate acceptance rules, safe result-store promotion, and the inventory checkpoint record shape. |
| Retry policy | Per-file attempt count, backoff, and native-reader hard deadline. |
| Operations | Environment permissions, log destination, recovery/notification owner, and acknowledgement of loader-only publication. |
| Storage requirement | Acceptance of the documented OpenSearch-only exception, or provision of external durable storage. |

This is a reviewable integration design. It does not claim that the unresolved
items have been approved or that the original ticket's full Definition of Done
has already been met. No application code is changed by this document.
