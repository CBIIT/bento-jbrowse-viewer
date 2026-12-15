### 1. Execution and placement

#### Placement
***OpenSearch*** here refers to the Prefect service.

The OpenSearch indexing service reads BAM and VCF headers to identify the reference sequence used by the inspected files, grouped by study and file type.

During OpenSearch indexing, `es_loader.py` invokes the resolver. The same
module can also be invoked independently by a scheduled job.

The resolver resides in the `jbrowse/` package of `CBIIT/icdc-dataloader` and runs within the existing loader runtime.


#### Execution modes
Reference processing can run in three modes, listed in order of preference:

1. **Both — Preferred:** Inspect files on a schedule and save the results. During indexing, reuse those results and inspect only files whose results are missing or outdated.
   - **Reason:** Prepares results in advance while allowing indexing to handle new or changed files.
   - **Trade-off:** Requires durable storage and coordination to prevent duplicate inspection.

2. **During indexing:** Read headers as part of the OpenSearch indexing run, reusing saved results for unchanged files.
   - **Reason:** Fits the existing pipeline without requiring a separate schedule.
   - **Trade-off:** Header inspection increases indexing time for new or changed files.

3. **On a schedule:** Run header inspection separately through a scheduled job and save the results for indexing.
   - **Reason:** Keeps header inspection out of indexing, making rebuilds faster and more predictable.
   - **Trade-off:** Files may remain without reference mappings until the next scheduled run.

**Recommendation:** Start with processing during indexing and durable result reuse. Add scheduled processing when inspection time or file volume justifies the combined approach.

**Current demo:** Indexing integration and standalone commands are available. Scheduled execution and durable result reuse outside OpenSearch are not yet implemented.

### 2. Implementation components

| Component | Responsibility |
| --- | --- |
| `es_loader.py` | Invokes reference processing during OpenSearch indexing. |
| `jbrowse/reference_loader.py` | Gets file access, reads BAM/VCF headers, and writes reference results. |
| `jbrowse/canonical_reference.py` | Maps header evidence to canonical references using the YAML catalog. |
| `es_loader.yml.j2` | Configures the file-service endpoint and [reference catalog](#reference-catalog) location and version. |
| Reference catalog YAML | Defines canonical references, matching rules, inspection settings, reference sequence url and catalog version information. |

The Python components currently run synchronously within the existing loader process. No separate resolver service or container is required.

**Inspection scope:** The proposed implementation inspects up to 5 BAM files and 5 VCF files per study. The current demo inspects one representative file per study and file type. 

**File-type configuration:** The reference catalog YAML defines the file types eligible for header inspection and the maximum number of files inspected per study and file type. Initially, BAM and VCF are supported. Additional formats require a corresponding reader implementation.


#### Reference catalog

The reference catalog YAML provides:

- **Canonical reference IDs** and assembly versions.
- **Aliases and matching terms** for identifying references from header evidence.
- **JBrowse assembly names** for viewer configuration.
- **UCSC reference URLs**, including API endpoints for chromosome metadata and sequence retrieval, and hosted `.2bit` URLs for JBrowse sequence access.
- **Reference asset filenames**, including FASTA and associated indexes, when file-based references are used.
- **File types to inspect**, initially BAM and VCF.
- **Inspection limits** per study and file type.
- **Catalog schema and release versions** for tracking changes.

### 3. Input and file access

#### Accessing file UUIDs from Neo4j

The data-loading process must first create the file nodes in Neo4j. The indexing process copies their UUIDs and metadata into the OpenSearch `files` index, which the reference resolver reads.

#### Selecting eligible file types

The resolver uses the `file_type` value to identify eligible files, such as BAM and VCF, based on the types configured in the reference catalog YAML.

File type identifies the format; it does not establish whether the file content has changed.

#### File selection

The resolver randomly selects up to five eligible files per study and file type. If fewer than five files are available, it selects all available files. Selection is without replacement, so each file is inspected at most once within that sample.

The selected file UUIDs are recorded with the inspection results for traceability.

#### Accessing files through the file-service API

The resolver calls `GET {file_service_api}/{file_uuid}` to obtain a temporary S3 download URL. It uses that URL to read the BAM or VCF header and extract reference sequence evidence.

### 4. Reference result structure

Reference results include study and file-format information, header evidence, canonical reference mappings, catalog provenance, and UCSC reference URLs.

#### GraphQL definition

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

#### OpenSearch mapping additions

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

#### Data flow and publication

- The reference catalog defines the UCSC identifiers and URLs.
- The resolver includes these values and catalog provenance in saved mapping results.
- The OpenSearch loader is the only component that publishes the reference fields to the `reference` index.
- The GraphQL API exposes the published fields to JBrowse.
- JBrowse uses the UCSC API for chromosome metadata and the hosted `.2bit` file for sequence access.

#### Implementation updates

1. Add `ucsc_reference` and `catalog_release` to the reference catalog.
2. Update the catalog reader and resolver output to preserve these values.
3. Update the OpenSearch mapping and loader publication fields.
4. Update the GraphQL schema and Java resolver output-property list.
5. Update the frontend query and viewer configuration to consume the published UCSC URLs.

Schema and mapping changes alone do not populate the new fields.

### 5. Result storage, backup, and recovery

#### Current storage

Reference evidence and mapping results are stored in the OpenSearch `reference` index. The demo uses `{study_code}:{file_format}` as the document key.

#### Index structure

The proposed backup design uses two indexes within the same OpenSearch service:

| Index | Purpose |
| --- | --- |
| `reference` | Current reference results consumed by the backend GraphQL API. |
| `reference_store` | Most recent successfully validated result set used for recovery or rollback. |

The backup preserves the source document mapping, document IDs, and contents, including header evidence, canonical mappings, catalog provenance, and UCSC URLs.

No changes to the `ReferenceTrack` document structure or GraphQL schema are required for backup support.

#### First run

1. Populate the `reference` index.
2. Validate the results.
3. Copy the validated result set into `reference_store`.
4. Validate the backup and record its version.

Recovery from a previous result set is unavailable until the first backup succeeds.

#### Subsequent runs

1. Preserve `reference_store`.
2. Prepare the replacement results, reusing saved evidence where valid.
3. Clear and reload only the `reference` index.
4. Validate the reloaded results.
5. If reloading fails, restore `reference` from `reference_store`.
6. If reloading succeeds, refresh `reference_store` from the validated result set.

Clearing `reference` does not clear `reference_store`. The backup index must be excluded from routine index rebuilding.

The backend continues to read `reference`. Its data may be temporarily unavailable or incomplete while that index is reloaded or restored.

#### Backup replacement

Updating documents does not automatically clear an index. Upserts replace matching document IDs and add new ones, but leave old documents that are absent from the new result set.

The refreshed backup must exactly match the validated result set. Create and validate a temporary backup copy before replacing the previous backup, so a failed refresh does not destroy the recovery copy.

#### Backup version

The backup index records its version in the mapping `_meta` field:

```json
{
  "_meta": {
    "backup_version": "2026-11-30T20:00:00Z"
  }
}
```

Each completed backup receives a new version. Individual documents retain their catalog release and hash.

#### Protection boundary and ticket requirement

This procedure supports rollback within OpenSearch without requiring external storage. It does not protect against loss of both indexes or the entire OpenSearch service.

The original ticket explicitly requires storage outside OpenSearch. That requirement must either be implemented through an external durable store or explicitly revised to accept this index-based recovery design.


### 6. Retry and failure handling

#### Reference catalog failures

The resolver loads and validates the reference catalog before inspecting files or modifying the affected reference index.

- Retry temporary network or server failures up to three attempts.
- If the catalog remains unavailable, fail the reference-processing run and preserve existing results.
- Invalid YAML or invalid catalog configuration requires correction; repeated retries are not useful.

#### File-service and header-inspection failures

The resolver randomly selects eligible files without replacement, aiming to inspect five files successfully per study and file type.

- If file access or header inspection fails after the configured retries, record the failure and randomly select another unattempted file.
- Stop after five successful header inspections, 25 distinct file attempts
- A readable header with no reference metadata counts as a successful inspection; record the missing evidence.
- Log selected UUIDs, failures, replacements, and the reason processing stopped.

#### Study-level outcomes

- If some files succeed, retain their evidence and record the failed inspections. Mark the sample as incomplete.
- If all selected files fail, record an error for that study and file type.
- Do not assign a default reference because file access failed.
- Conflicting evidence is recorded as a conflict and requires revie

#### Scheduled recovery

Retry unresolved transient failures more frequently at first, then reduce the retry frequency if failures continue.

A proposed recovery schedule is:

1. Retry unresolved work after 15 minutes.
2. If it still fails, retry after one hour.
3. After repeated failures, return it to the normal schedule and notify issue with graphql.

### 7. Logging and monitoring

The resolver writes logs through the existing OpenSearch loader logger so reference-processing events appear in the indexing run logs.

Logs include:

- Run identifier, start/end time, and catalog release/hash.
- Study code, file type, and selected file UUIDs.
- Inspection outcome, retry attempt, duration, and sanitized error reason.
- Whether a result was reused, newly inspected, or remapped.
- Run totals for successful, failed, incomplete, and conflicting results.

