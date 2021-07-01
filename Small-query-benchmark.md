This benchmark shows runtimes of Diamond v2.0.10 and BLAST of searching the E. coli and A. thaliana proteomes against the NCBI NR database (April 2021, 370 million sequences). The benchmark was run on a AMD Ryzen Threadripper 3960X 24-Core system with 256 GB of RAM.

Note that Diamond is optimized for large query datasets, and using a small query file like the genes of a single organism does not achieve optimal efficiency and speed. Sets of smaller query files should be combined into larger files and searched together if possible.

<img src="https://github.com/bbuchfink/diamond/wiki/small_query_1.png" height="700" alt="Runtimes E. coli vs. NR">
<img src="https://github.com/bbuchfink/diamond/wiki/small_query_2.png" height="700" alt="Runtimes A. thaliana vs. NR">