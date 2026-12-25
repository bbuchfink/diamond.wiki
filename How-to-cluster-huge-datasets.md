> [!WARNING]
> This document applies to DIAMOND v2.2.9 or later.

For clustering a huge input file of several billion sequences, the first reasonable option is
to use the `linclust` workflow on a single server, possibly adjusting `--approx-id`. This
should still finish in good time and provide good sensitivity at lower identity cutoffs. To
increase sensitivity, you can use the `cluster` workflow and add all-vs-all alignment rounds.

You can use the `--single-step` option together with `--parallel-tmpdir` (see below) to run
a single computational step in the workflow and exit, then run the same command again to
continue until finished. That can make it easier to orchestrate a big clustering run in a
controlled way and help if jobs have a time limit.

# Parallel linclust

The `linclust` workflow can be run in parallel across multiple compute nodes using the
`--parallel-tmpdir` option.

Say we want to cluster at cutoff values of 30% sequence identity and 90% member coverage, the
first step would be (on a system with 500 GB of memory):

    diamond linclust -d input.fasta -o clusters.tsv -M 500G --approx-id 30 --member-cover 90 \
        --parallel-tmpdir /path/to/shared/working/dir/

Multiple processes need to be run with the same parameters, input files and shared working directory
 (not necessarily simultaneously). Processes can run on different servers as long as they have shared
file system.

A subdirectory named `diamond-tmp-2.2.4` will be created in the shared working directory. This
directory needs to be removed before running any independent clustering workflows with the same
shared working directory.

The input file can be a FASTA file, BLAST database or DIAMOND binary database format (`.dmnd` extension).

## Error handling

In case the run is aborted or fails due to an error such as job time limit, you can run the recover
workflow once on a head node like this:

    diamond recover --parallel-tmpdir /path/to/shared/working/dir/

After this, the run can be continued with the same call it was begun on the worker nodes. Computations
will continue where they left off.

# Parallel all-vs-all alignment

When the sensitivity of full all-vs-all alignment is desired, the representatives from the `linclust`
 run should be subjected to further rounds of all-vs-all alignment. The `--parallel-tmpdir` option is
only directly supported for the `linclust` and the alignment workflows, not to run a cascased clustering
workflow with both linear and all-vs-all rounds.

You can create a FASTA file of the representatives from previous clustering rounds, build a diamond
database from it and then run all-vs-all alignment using the multiprocessing feature of the alignment
workflow if needed.

To set up a multi-node run we use the `--mp-init` option once on a head node:

    diamond blastp -q reps.faa -d reps -o out -f 6 qseqid sseqid corrected_bitscore \
        --approx-id 30 --query-cover 90 -k1000 -c1 --fast --multiprocessing --mp-init \
        --parallel-tmpdir $PTMP

We use `-k1000` to limit the output to a reasonable size, but other values can be used here. The `$PTMP`
variable needs to point to a directory accessible by all compute nodes. Once initialized, we can run
the actual alignment within our submit script or similar:

    diamond blastp -q reps.faa -d reps -o out -f 6 qseqid sseqid corrected_bitscore \
        --approx-id 30 --query-cover 90 -k1000 -c1 --fast --multiprocessing --parallel-tmpdir $PTMP

The call above should be executed in a parallel way on many compute nodes. When finished, we compute
the actual clustering based on the alignment output:

    cat out_* > out.tsv
    samtools faidx reps.faa
    diamond greedy-vertex-cover --edges out.tsv -d reps.faa.fai --edge-format triplet \
        -o clusters_round_2.tsv --connected-component-depth 0

The resulting representative sequences of this clustering can then be subjected to another round of
all-vs-all alignment and clustering. Note that the `greedy-vertex-cover` workflow does not group the
output file by clusters, so use `cut -f1 clusters_round_2.tsv | sort -u` to obtain a list of representatives.
To compute a deeper clustering, it is recommended to chain multiple rounds with increasing sensitivity,
e.g. `--fast`, *default*, `--sensitive`, `--very-sensitive`.

See also: [Distributed computing](6.-Distributed-computing)

# Debugging

This feature is still in development and issues may occur. The `-M` option is not a hard memory
limit. If a job fails due to running out of memory, substantially reduce this number. Higher numbers
for `-M` also increase temporary disk space use, so reduce this number if a run fails due to this.

It helps to run the software using `--log` to get more verbose console output. For making a support
request, ideally send the full console output on all nodes along with the `diamond_job.log` file
that is stored in `diamond-tmp-2.2.4`.