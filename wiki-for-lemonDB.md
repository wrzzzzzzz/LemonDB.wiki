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
To further employ the idea of multithreading, we thought over the characteristics of different queries, and divided them into two groups. For the first group including