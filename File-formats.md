Parquet
=======
For making use of the DIAMOND output in the context of big data analytics, we recommend the
[Apache Parquet](https://parquet.apache.org/) file format and/or the [DuckDB](https://duckdb.org/)
database system.

The DuckDB [Command Line Interface](https://duckdb.org/docs/api/cli.html) can be used to convert
DIAMOND tabular output format into Parquet or the DuckDB format, either using an intermediate
TSV file or directly piping the output of DIAMOND into DuckDB. For this purpose, the DIAMOND
tabular output format should be used with header lines (option `--header simple`).

From TSV to Parquet:

    duckdb -c "COPY(select * from read_csv_auto('/Path/To/TSV_FILE', types = [VARCHAR, VARCHAR, DOUBLE, HUGEINT, HUGEINT, HUGEINT, HUGEINT, HUGEINT, HUGEINT, HUGEINT, DOUBLE, DOUBLE], names = [‘qseqid’, ’sseqid’, ‘pident’, ‘length’, ‘mismatch’, ‘gapopen’, ‘qstart’, ‘qend’, ‘sstart’, ‘send’, ‘evalue’, ‘bitscore’])) TO 'diamond_duckdb.parquet' WITH (FORMAT 'PARQUET')"

From DIAMOND to Parquet:

    /Path/To/diamond [DIAMOND Mode] --db [Database] --query [Query] --outfmt 6 | /Path/To/duckdb -c "COPY(select * from read_csv_auto('/dev/stdin', types = [VARCHAR, VARCHAR, DOUBLE, HUGEINT, HUGEINT, HUGEINT, HUGEINT, HUGEINT, HUGEINT, HUGEINT, DOUBLE, DOUBLE], names = [‘qseqid’, ’sseqid’, ‘pident’, ‘length’, ‘mismatch’, ‘gapopen’, ‘qstart’, ‘qend’, ‘sstart’, ‘send’, ‘evalue’, ‘bitscore’])) TO 'diamond_duckdb.parquet' WITH (FORMAT 'PARQUET')"

From TSV to DuckDB Database:

    /Path/To/duckdb [Database name] -c "create table [Name of the table] as select * from read_csv_auto('/Path/To/TSV_FILE', types = [VARCHAR, VARCHAR, DOUBLE, HUGEINT, HUGEINT, HUGEINT, HUGEINT, HUGEINT, HUGEINT, HUGEINT, DOUBLE, DOUBLE], names = [‘qseqid’, ’sseqid’, ‘pident’, ‘length’, ‘mismatch’, ‘gapopen’, ‘qstart’, ‘qend’, ‘sstart’, ‘send’, ‘evalue’, ‘bitscore’])"


From DIAMOND to DuckDB Database:

    /Path/To/diamond  [DIAMOND Mode] --db [Database] --query [Query] --outfmt 6  | /Path/To/duckdb [Database name] -c "create table [Name of the table] as select * from read_csv_auto('/dev/stdin', types = [VARCHAR, VARCHAR, DOUBLE, HUGEINT, HUGEINT, HUGEINT, HUGEINT, HUGEINT, HUGEINT, HUGEINT, DOUBLE, DOUBLE], names = [‘qseqid’, ’sseqid’, ‘pident’, ‘length’, ‘mismatch’, ‘gapopen’, ‘qstart’, ‘qend’, ‘sstart’, ‘send’, ‘evalue’, ‘bitscore’])"

The Output can than be examined from DuckDB CLI Tool and is saved to the DuckDB Database.  
Following the "--outfmt 6" option, additional output options can be specified.  
Then the types in the DuckDB table must be changed accordingly to those output options, to assure the right datatype of the output columns,  
as well as the names of the columns.  

Memory limit:
The memory that DuckDB uses can be limited by adding the "SET memory_limit = '1GB'" option.
It might be necessary to change the number of threads that DuckDB uses.
Be aware that DuckDB might exceed this memory by a small amount.

From TSV to Parquet with limited memory:

    /Path/To/duckdb -c "SET memory_limit = [LIMIT];SET threads=[NUMBER OF THREADS]; SET NCOPY(select * from read_csv_auto('/Path/To/TSV_FILE', types = [VARCHAR, VARCHAR, DOUBLE, HUGEINT, HUGEINT, HUGEINT, HUGEINT, HUGEINT, HUGEINT, HUGEINT, DOUBLE, DOUBLE], names = [‘qseqid’, ’sseqid’, ‘pident’, ‘length’, ‘mismatch’, ‘gapopen’, ‘qstart’, ‘qend’, ‘sstart’, ‘send’, ‘evalue’, ‘bitscore’])) TO 'diamond_duckdb.parquet' WITH (FORMAT 'PARQUET')"
FROM DIAMOND to Parquet with limited memory:

    /Path/To/diamond [DIAMOND Mode] --db [Database] --query [Query] --outfmt 6 | /Path/To/duckdb -c "SET memory_limit = [LIMIT];SET threads=[NUMBER OF THREADS];COPY(select * from read_csv_auto('/dev/stdin', types = [VARCHAR, VARCHAR, DOUBLE, HUGEINT, HUGEINT, HUGEINT, HUGEINT, HUGEINT, HUGEINT, HUGEINT, DOUBLE, DOUBLE], names = [‘qseqid’, ’sseqid’, ‘pident’, ‘length’, ‘mismatch’, ‘gapopen’, ‘qstart’, ‘qend’, ‘sstart’, ‘send’, ‘evalue’, ‘bitscore’])) TO 'diamond_duckdb.parquet' WITH (FORMAT 'PARQUET')"

Benchmarks:

|Size | TSV to Parquet |  TSV in DuckDB database |
|:----------|:---------------|:------|
|12 GB| 0m33.157s      | 0m30.596s |
|24 GB| 1m4.645s       |   0m51.964s |
|48 GB| 2m4.457s                |    1m37.319s |
|96 GB| 3m59.649s   |    3m2.770s |
|192 GB| 9m26.08s  |    7m20.66s |

The benchmark was run on max. 20 cores in parallel.  
On a MacBook, it took 6 min to read a 12 GB TSV file into Parquet.