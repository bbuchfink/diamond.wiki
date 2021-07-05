This benchmark shows runtimes of Diamond v2.0.10 and BLAST of searching the E. coli and A. thaliana proteomes against the NCBI NR database (April 2021, 370 million sequences). The benchmark was run on a AMD Ryzen Threadripper 3960X 24-Core system with 256 GB of RAM.

**Note that Diamond is optimized for large query datasets, and using a small query file like the genes of a single organism does not achieve optimal efficiency and speed. Sets of smaller query files should be combined into a larger file and searched together if possible.**

<img src="https://github.com/bbuchfink/diamond/wiki/small_query_1.png" height="700" alt="Runtimes E. coli vs. NR">
<img src="https://github.com/bbuchfink/diamond/wiki/small_query_2.png" height="700" alt="Runtimes A. thaliana vs. NR">

Runtimes for BLAST are estimates based on a sample.

The benchmark was run using diamond with a database in BLAST format, which can be expected to be more efficient in particular for small query files, since it takes advantage of memory mapped files to cache the database in memory. Note that several "warmup" runs may be necessary to make the system fully cache a database in memory.

The parameters for the runs were: `-c1 --algo 1 -g300`

The `--algo 1` option selects the query-indexed algorithm to improve performance for small query files. The program will usually auto-detect if this option should be used, so it can be omitted from the command line.

The global ranking `-g` option sets the number of targets for which extensions will be computed for each query, and is a heuristic that is useful when only a small number of best hits per query are required. Depending on the desired reporting accuracy, this number should be increased, or the option may be omitted to maintain the more conservative default behaviour.