# `cluster`/`linclust`/`deepclust` workflow

- `--no-block-size-limit`

  Do not limit the block size to recommended maximums.

# `recluster` workflow

Fixes errors in a given clustering where a cluster member sequence does not satisfy the clustering criterion
against its representative. Such errors may arise due to the heuristic nature of the cascaded clustering algorithm
due to the merging of clusters based on alignments of their representative sequences.

These parameters of the `cluster` workflow apply accordingly: `--database/-d`, `--out/-o`, `--header`,
`--memory-limit/-M`, `--approx-id`, `--no-block-size-limit`, `--member-cover`.

# `reassign` workflow

For a given clustering, attempts to reassign all non-representative sequences to the closest representative
sequence that satisfies the clustering criterion as measured by the e-value of the local alignment.

These parameters of the `cluster` workflow apply accordingly: `--database/-d`, `--out/-o`, `--header`,
`--memory-limit/-M`, `--approx-id`, `--no-block-size-limit`, `--member-cover`.

# `greedy-vertex-cover` workflow

Compute greedy vertex cover clustering based on alignment input.

- `--edges`
  Input file containing alignments/graph edges for clustering. By default, a TSV file with 5 columns is
  expected: query target query-cover target-cover edge-weight.

- `--database/-d`
  A TSV file whose first column needs to be a list of all accessions that occur in the edges file as
  either query or target. This must *not* be a sequence database file.
  
- `--edge-format (triplet)`
  Enable triplet edge format: query target edge-weight. The semantic is *unidirectional* representation
  of the query by the target.

- `--centroid-out`
  Output file for representative list.

- `--out/-o`
  The output clustering as a 2-column TSV format. This file does *not* group clusters together.
  
These parameters of the `cluster` workflow apply accordingly: `--header`, `--member-cover`.
