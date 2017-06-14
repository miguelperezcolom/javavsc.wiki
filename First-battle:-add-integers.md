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
