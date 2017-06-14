This first test will add integers 10.000 times.

Here is the c++ code:

```c++
#include <iostream>
#include <chrono>


void test(int i);

int main() {
    std::cout << "Hello, World!" << std::endl;


    for (int i = 0; i < 1000; i++) {
        test(i);
    }



    return 0;
}


void test(int pos) {
    auto start = std::chrono::high_resolution_clock::now();

    // operation to be timed ...

    for (int i = 0; i < 10000; i++) {
        i++;
    }


    auto finish = std::chrono::high_resolution_clock::now();
    
    std::cout << "iteration " 
              << pos << " took " << 
              std::chrono::duration_cast<std::chrono::nanoseconds>(finish-start).count() 
              << "ns\n";

}
```

And here follows the java code:

```java
package io.mateu.javavsc;

/**
 * Hello world!
 *
 */
public class App 
{
    public static void main( String[] args )
    {

        System.out.println( "Hello World!" );

        for (int i = 0; i < 1000; i++) {
            test(i);
        }

    }

    public static void test(int pos) {
        long t0 = System.nanoTime();

        for (int i = 0; i < 10000; i++) {
            i++;
        }

        long t1 = System.nanoTime();

        System.out.println("iteration " + pos 
                + " took " + (t1 - t0) + " ns.");
    }
}

```

## Runing the c++ version

It took approximately 19.000 ns for each iteration. The execution time was more or less the same for the 1000 iterations.

When run in debug it took 20.000 ns for each iteration. Also the same time for each call to the test() method.


## Runing the java version

It took approximately from 70.000 to 1815107 ns for the first 63 call to the test() method, but from execution 64 the time was of only 50 ns.

I understand that, as expected, as soon as the JIT compiler run the execution time downloaded to better times than for C++. 

## So the winner is Java
  

