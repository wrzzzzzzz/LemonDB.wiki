# Multi-threaded Database! -- by Lemonion Inc.

## Introduction
In the company Lemonion, the database `LemonDB` is used to keep track of all kinds of important customers' information. However, due to some serious crash, some of the source codes got lost and the database cannot operate properly. Under this situation, it was required that our team restore all the required functions, while at the same time make some improvements to the original database. In other words, refine the database system to be faster and more neatly designed.

To realize this, the team had designed and implemented a multithreaded-version `LemonDB` database, which featured dividing each requested table into smaller parts —— say, splitting tables fewer chunks of rows —— and let each thread operate on each part of the table. By testing the time needed to receive and process a set of queries and comparing this time with the time spent by the baseline program, it was discovered that our program truly ran faster, which greatly increased the efficiency.

## How to Use
### Table Convention
The tables that this database program can read from should follow conventional SQL database table conventions. A simple example is given below.
```
Student 4
KEY studentID class totalCredit
r0     1       202    148
r1     2       203    238
r2     3       204    391
```
To be noted is that, for this project, the values in the table should be integers.
### Data Retrieval Convension
Users can write their own `.query` files to get data, also conduct operations on the tables as they like. For the query files, to get certain data, users should follow the convention of standard `SQL` language pattern. A simple test file example is given as follows.
```bash
LOAD ../db/t1.tbl;
LOAD ../db/t2.tbl;
INSERT ( r0 -14 17 2 20 23 19 7 -10 7 29 15 7 -6 12 14 -30 ) FROM t2;
SUM ( cF ) FROM t1 WHERE ( c2 < 0 ) ( c3 > 10 );
DUMP t1 t1.tbl;
DUMP t2 t2.tbl;
QUIT;
```
Users can feel free to write their own retrieval queries based on their needs. Specifically, our version of database program can deal with the following operations:
- Operations on table data
    - `ADD`
    - `COUNT`
    - `DELETE`
    - `DUPLICATE`
    - `INSERT`
    - `MAX`
    - `MIN`
    - `SELECT`
    - `SUBTRACT`
    - `SUM`
    - `SWAP`
    - `UPDATE`
- Data Management
    - `COPYTABLE`
    - `DUMP`
    - `DROP`
    - `TRUNCATE`
### Compile
Before running, the program can be compiled in this way (p.s. given that the user has cloned our repository to his own Linux computer):
```bash
cd src/build # go to the build directory
cmake -DCMAKE_C_COMPILER=/usr/bin/clang -DCMAKE_CXX_COMPILER=/usr/bin/clang++-16 .. # form a configuration file used for compilation
cmake --build . -- -j8 # compile
mkdir bin # create a new directory for running
cp ./lemondb bin
cd bin # go to bin
```
### Run the Program
After getting everything ready, users can now retrieve certain data from tables and conduct certain operations. To run the program, run the following command:
```
./lemondb --listen $ some query file $  > test.out
```
The expected results can be found in the file `test.out`.
## Design
### Threadpool
To employ the idea of initializing more threads to run the set of queries, we created a threadpool class, whose main body includes a vector of `ThreadWorker` instances, where the execution function of each function is called so that corresponding operations can be performed. Also, a certain number of threads were either input by the user or pre-defined at the beginning by default for later use. In that way, more parallel operating units are enabled to run at the same time to finish same number of tasks, which can increase on the processing speed. For instance, suppose we have 32 queries. In the single-threaded version, the thread needs to deal with 32 of them one by one. But if we create a threadpool, efficiency can be increased by sending one query to each `ThreadWorker` to complete on the whole task.
### Multi-threading ore not? Within Query
To further employ the idea of multithreading, we thought over the characteristics of different queries, and divided them into two groups. For the first group including `INSERT`, `ADD`, `UPDATE` and all of those in the data management group, the case is that time complexity is the same by applying either single-threaded or multi-threaded version. Moreover, multi-threads may waste some time on processes of locking and unlocking.

For the second group including all the remaining query types, to make things faster, our idea is to break down large tables into smaller parts, let each thread take on and process the several parts separately, and then merging the separate results together for final processing, finally reaching the final result. Through this straightforward design, compared with one thread processing one whole table all the way through, dividing the task among several threads working at the same time would make things faster.
### Common Problems and Solutions
As for problems, the first one worth mentioning is that when distributing threads to multi-threaded queries, it's important to make sure that the thread number allocated to the query is smaller or equal to the remaining threads in the threadpool which are not working. Otherwise, not enough threads will be available on request and there'll be trouble.

The second problem lies in a deadlock condition on `QUIT` when exiting. Instead of quitting normally, the following behavior was observed:
```bash
terminate called after throwing an instance of 'std::system_error'
  what():  Resource deadlock avoided
Aborted
```
We later found out that the reason was due to a thread mis-joining itself in the end, and the problem was fixed.

Apart from all of these, we also dealt and fixed many other problems throughout the process. The details can be found in `changelog.md`.
## Validation
The correctness of our program can be readily available from the report sent by drone, which was generated by our run.sh testing file.

As for the speed of the program, it can be validated by running the following commands sequentially and comparing the real time elapse.
```bash
time ./lemondb --listen $ some query file $ # our program
time lemondb --listen $ some query file $ # baseline
```
By running the time test several times and comparing with the baseline performance, we can safely draw the conclusion that we significantly improved the speed of the database system and increased on efficiency, by improving on the speed for several times.
## Acknowledgement
Many thanks to four of the members in our team, who all payed great efforts designing and refining the whole project. Much gratitude to the teaching team who provided kind reminders and support. Looking back to the very beginning, we really appreciate this set of working experiences in Lemonion Inc., which were challenging but truly rewarding for all of us.
## Copyright
Lemonion Inc. 2018