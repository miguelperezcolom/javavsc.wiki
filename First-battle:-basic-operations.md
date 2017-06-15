This first test will do some basic operations.

- add and substract integers 10000 times
- calculate 100 digits from number PI

The first tests showed that, as expected, runtime times were more or less the same for java and c++.

For java we had to wait the JIT to run before seeing decent times, but it just took 60 iterations for it to happen. 

Those 60 iterations warmup are twopenny if we think that, on production, a server will be running during days and each day it will handle millions of requests.

My first tests were of no use as when compilers optimized the code my operations where simply removed. I had to modify my initial tests until I was sure that it was being actually executed.

Here you have a little comparison of my tests:

Language | Avg. time for test 1 | Avg. time for test 2
-------- | -------------------- | --------------------
Java on Oracle's jdk 1.8 | 40 ns | 75 ms
C++ compiled with clang compiler | 50 ns | 70 ms
C++ compiled with VS2015 in release mode and O2 optimizations | 2 ms | 666 ms

Where test1 just adds and substracts integers 10.000 times and test 2 calculates the first 100 digits of number PI.

Test 2 was slightly better for c++, but I understand that it was due to the way the result was built. I'm sure that if I work a little more on it execution times on java will become the best even for test 2. 


All tests run on my macbook pro. Windows test was also run on my macbook, runing windows 10 installed on a partition of my macbook.

## And the winner is

Results are quite clear: for run tests there is **no significant difference**.

I will wait for further testing, though I think the real difference will come because of the way each one implements data structures like hashmaps or strings. 

I discard the results on windows as I would not seriously deploy anything on windows. Not against microsoft, but there are better things out there ;)


