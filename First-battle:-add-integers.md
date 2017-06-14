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
	int total = 0;
	for (int i = 0; i < 10000; i++) {
		total += i;
	}


	auto finish = std::chrono::high_resolution_clock::now();

	std::cout << "total=" << total << "\n";

	std::cout << "iteration "
		<< pos << " took " <<
		std::chrono::duration_cast<std::chrono::nanoseconds>(finish - start).count()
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

It took approximately 50 ns for each iteration. 

The execution time was more or less the same for the 1000 iterations.


## Runing the java version

It took approximately from 70.000 to 1815107 ns for the first 63 call to the test() method, but from execution 64 the time was of only 40 ns.

I understand that, as expected, as soon as the JIT compiler run the execution time downloaded to better times than for C++. 

## So the winner is none
  
Execution times have been slightly better with java but, anyway, I will say we have a technical tie for the first test.

It's nice to see that my expectations are being fulfilled ;)


## Full c++ output

```
total=49995000
iteration 0 took 234ns
total=49995000
iteration 1 took 67ns
total=49995000
iteration 2 took 69ns
total=49995000
iteration 3 took 59ns
total=49995000
iteration 4 took 71ns
total=49995000
iteration 5 took 60ns
total=49995000
iteration 6 took 77ns
total=49995000
iteration 7 took 73ns
total=49995000
iteration 8 took 61ns
total=49995000
iteration 9 took 77ns
total=49995000
iteration 10 took 62ns
total=49995000
iteration 11 took 77ns
total=49995000
iteration 12 took 60ns
total=49995000
iteration 13 took 63ns
total=49995000
iteration 14 took 72ns
total=49995000
iteration 15 took 70ns
total=49995000
iteration 16 took 75ns
total=49995000
iteration 17 took 79ns
total=49995000
iteration 18 took 60ns
total=49995000
iteration 19 took 75ns
total=49995000
iteration 20 took 70ns
total=49995000
iteration 21 took 72ns
total=49995000
iteration 22 took 63ns
total=49995000
iteration 23 took 58ns
total=49995000
iteration 24 took 66ns
total=49995000
iteration 25 took 70ns
total=49995000
iteration 26 took 205ns
total=49995000
iteration 27 took 76ns
total=49995000
iteration 28 took 76ns
total=49995000
iteration 29 took 78ns
total=49995000
iteration 30 took 75ns
total=49995000
iteration 31 took 78ns
total=49995000
iteration 32 took 61ns
total=49995000
iteration 33 took 63ns
total=49995000
iteration 34 took 72ns
total=49995000
iteration 35 took 71ns
total=49995000
iteration 36 took 71ns
total=49995000
iteration 37 took 61ns
total=49995000
iteration 38 took 57ns
total=49995000
iteration 39 took 57ns
total=49995000
iteration 40 took 66ns
total=49995000
iteration 41 took 66ns
total=49995000
iteration 42 took 77ns
total=49995000
iteration 43 took 69ns
total=49995000
iteration 44 took 65ns
total=49995000
iteration 45 took 65ns
total=49995000
iteration 46 took 65ns
total=49995000
iteration 47 took 56ns
total=49995000
iteration 48 took 68ns
total=49995000
iteration 49 took 70ns
total=49995000
iteration 50 took 58ns
total=49995000
iteration 51 took 61ns
total=49995000
iteration 52 took 148ns
total=49995000
iteration 53 took 76ns
total=49995000
iteration 54 took 82ns
total=49995000
iteration 55 took 77ns
total=49995000
iteration 56 took 78ns
total=49995000
iteration 57 took 80ns
total=49995000
iteration 58 took 77ns
total=49995000
iteration 59 took 61ns
total=49995000
iteration 60 took 57ns
total=49995000
iteration 61 took 62ns
total=49995000
iteration 62 took 74ns
total=49995000
iteration 63 took 80ns
total=49995000
iteration 64 took 79ns
total=49995000
iteration 65 took 82ns
total=49995000
iteration 66 took 79ns
total=49995000
iteration 67 took 77ns
total=49995000
iteration 68 took 81ns
total=49995000
iteration 69 took 78ns
total=49995000
iteration 70 took 79ns
total=49995000
iteration 71 took 80ns
total=49995000
iteration 72 took 59ns
total=49995000
iteration 73 took 69ns
total=49995000
iteration 74 took 72ns
total=49995000
iteration 75 took 83ns
total=49995000
iteration 76 took 77ns
total=49995000
iteration 77 took 125ns
total=49995000
iteration 78 took 73ns
total=49995000
iteration 79 took 70ns
total=49995000
iteration 80 took 68ns
total=49995000
iteration 81 took 58ns
total=49995000
iteration 82 took 58ns
total=49995000
iteration 83 took 71ns
total=49995000
iteration 84 took 60ns
total=49995000
iteration 85 took 67ns
total=49995000
iteration 86 took 59ns
total=49995000
iteration 87 took 75ns
total=49995000
iteration 88 took 62ns
total=49995000
iteration 89 took 67ns
total=49995000
iteration 90 took 58ns
total=49995000
iteration 91 took 62ns
total=49995000
iteration 92 took 69ns
total=49995000
iteration 93 took 58ns
total=49995000
iteration 94 took 72ns
total=49995000
iteration 95 took 69ns
total=49995000
iteration 96 took 55ns
total=49995000
iteration 97 took 78ns
total=49995000
iteration 98 took 72ns
total=49995000
iteration 99 took 70ns
total=49995000
iteration 100 took 66ns
total=49995000
iteration 101 took 68ns
total=49995000
iteration 102 took 58ns
total=49995000
iteration 103 took 137ns
total=49995000
iteration 104 took 68ns
total=49995000
iteration 105 took 58ns
total=49995000
iteration 106 took 64ns
total=49995000
iteration 107 took 60ns
total=49995000
iteration 108 took 62ns
total=49995000
iteration 109 took 58ns
total=49995000
iteration 110 took 55ns
total=49995000
iteration 111 took 57ns
total=49995000
iteration 112 took 69ns
total=49995000
iteration 113 took 80ns
total=49995000
iteration 114 took 67ns
total=49995000
iteration 115 took 68ns
total=49995000
iteration 116 took 58ns
total=49995000
iteration 117 took 62ns
total=49995000
iteration 118 took 63ns
total=49995000
iteration 119 took 63ns
total=49995000
iteration 120 took 72ns
total=49995000
iteration 121 took 75ns
total=49995000
iteration 122 took 68ns
total=49995000
iteration 123 took 64ns
total=49995000
iteration 124 took 68ns
total=49995000
iteration 125 took 70ns
total=49995000
iteration 126 took 74ns
total=49995000
iteration 127 took 71ns
total=49995000
iteration 128 took 330ns
total=49995000
iteration 129 took 82ns
total=49995000
iteration 130 took 73ns
total=49995000
iteration 131 took 71ns
total=49995000
iteration 132 took 75ns
total=49995000
iteration 133 took 70ns
total=49995000
iteration 134 took 56ns
total=49995000
iteration 135 took 78ns
total=49995000
iteration 136 took 59ns
total=49995000
iteration 137 took 57ns
total=49995000
iteration 138 took 57ns
total=49995000
iteration 139 took 58ns
total=49995000
iteration 140 took 68ns
total=49995000
iteration 141 took 57ns
total=49995000
iteration 142 took 57ns
total=49995000
iteration 143 took 56ns
total=49995000
iteration 144 took 60ns
total=49995000
iteration 145 took 63ns
total=49995000
iteration 146 took 77ns
total=49995000
iteration 147 took 65ns
total=49995000
iteration 148 took 57ns
total=49995000
iteration 149 took 55ns
total=49995000
iteration 150 took 55ns
total=49995000
iteration 151 took 55ns
total=49995000
iteration 152 took 63ns
total=49995000
iteration 153 took 255ns
total=49995000
iteration 154 took 56ns
total=49995000
iteration 155 took 76ns
total=49995000
iteration 156 took 65ns
total=49995000
iteration 157 took 55ns
total=49995000
iteration 158 took 56ns
total=49995000
iteration 159 took 65ns
total=49995000
iteration 160 took 73ns
total=49995000
iteration 161 took 58ns
total=49995000
iteration 162 took 56ns
total=49995000
iteration 163 took 62ns
total=49995000
iteration 164 took 57ns
total=49995000
iteration 165 took 60ns
total=49995000
iteration 166 took 74ns
total=49995000
iteration 167 took 60ns
total=49995000
iteration 168 took 57ns
total=49995000
iteration 169 took 58ns
total=49995000
iteration 170 took 57ns
total=49995000
iteration 171 took 69ns
total=49995000
iteration 172 took 77ns
total=49995000
iteration 173 took 56ns
total=49995000
iteration 174 took 69ns
total=49995000
iteration 175 took 63ns
total=49995000
iteration 176 took 59ns
total=49995000
iteration 177 took 175ns
total=49995000
iteration 178 took 107ns
total=49995000
iteration 179 took 56ns
total=49995000
iteration 180 took 82ns
total=49995000
iteration 181 took 85ns
total=49995000
iteration 182 took 82ns
total=49995000
iteration 183 took 72ns
total=49995000
iteration 184 took 83ns
total=49995000
iteration 185 took 68ns
total=49995000
iteration 186 took 73ns
total=49995000
iteration 187 took 68ns
total=49995000
iteration 188 took 80ns
total=49995000
iteration 189 took 65ns
total=49995000
iteration 190 took 75ns
total=49995000
iteration 191 took 75ns
total=49995000
iteration 192 took 70ns
total=49995000
iteration 193 took 70ns
total=49995000
iteration 194 took 66ns
total=49995000
iteration 195 took 72ns
total=49995000
iteration 196 took 74ns
total=49995000
iteration 197 took 73ns
total=49995000
iteration 198 took 75ns
total=49995000
iteration 199 took 73ns
total=49995000
iteration 200 took 68ns
total=49995000
iteration 201 took 74ns
total=49995000
iteration 202 took 140ns
total=49995000
iteration 203 took 86ns
total=49995000
iteration 204 took 71ns
total=49995000
iteration 205 took 57ns
total=49995000
iteration 206 took 67ns
total=49995000
iteration 207 took 78ns
total=49995000
iteration 208 took 62ns
total=49995000
iteration 209 took 64ns
total=49995000
iteration 210 took 65ns
total=49995000
iteration 211 took 58ns
total=49995000
iteration 212 took 58ns
total=49995000
iteration 213 took 64ns
total=49995000
iteration 214 took 59ns
total=49995000
iteration 215 took 57ns
total=49995000
iteration 216 took 57ns
total=49995000
iteration 217 took 63ns
total=49995000
iteration 218 took 70ns
total=49995000
iteration 219 took 70ns
total=49995000
iteration 220 took 67ns
total=49995000
iteration 221 took 59ns
total=49995000
iteration 222 took 76ns
total=49995000
iteration 223 took 73ns
total=49995000
iteration 224 took 64ns
total=49995000
iteration 225 took 60ns
total=49995000
iteration 226 took 67ns
total=49995000
iteration 227 took 151ns
total=49995000
iteration 228 took 76ns
total=49995000
iteration 229 took 83ns
total=49995000
iteration 230 took 82ns
total=49995000
iteration 231 took 81ns
total=49995000
iteration 232 took 70ns
total=49995000
iteration 233 took 70ns
total=49995000
iteration 234 took 67ns
total=49995000
iteration 235 took 67ns
total=49995000
iteration 236 took 77ns
total=49995000
iteration 237 took 70ns
total=49995000
iteration 238 took 75ns
total=49995000
iteration 239 took 72ns
total=49995000
iteration 240 took 66ns
total=49995000
iteration 241 took 82ns
total=49995000
iteration 242 took 60ns
total=49995000
iteration 243 took 68ns
total=49995000
iteration 244 took 76ns
total=49995000
iteration 245 took 75ns
total=49995000
iteration 246 took 70ns
total=49995000
iteration 247 took 65ns
total=49995000
iteration 248 took 75ns
total=49995000
iteration 249 took 72ns
total=49995000
iteration 250 took 56ns
total=49995000
iteration 251 took 77ns
total=49995000
iteration 252 took 172ns
total=49995000
iteration 253 took 68ns
total=49995000
iteration 254 took 72ns
total=49995000
iteration 255 took 64ns
total=49995000
iteration 256 took 64ns
total=49995000
iteration 257 took 75ns
total=49995000
iteration 258 took 60ns
total=49995000
iteration 259 took 73ns
total=49995000
iteration 260 took 76ns
total=49995000
iteration 261 took 61ns
total=49995000
iteration 262 took 75ns
total=49995000
iteration 263 took 65ns
total=49995000
iteration 264 took 60ns
total=49995000
iteration 265 took 63ns
total=49995000
iteration 266 took 73ns
total=49995000
iteration 267 took 76ns
total=49995000
iteration 268 took 63ns
total=49995000
iteration 269 took 74ns
total=49995000
iteration 270 took 69ns
total=49995000
iteration 271 took 66ns
total=49995000
iteration 272 took 66ns
total=49995000
iteration 273 took 70ns
total=49995000
iteration 274 took 75ns
total=49995000
iteration 275 took 59ns
total=49995000
iteration 276 took 70ns
total=49995000
iteration 277 took 150ns
total=49995000
iteration 278 took 70ns
total=49995000
iteration 279 took 60ns
total=49995000
iteration 280 took 60ns
total=49995000
iteration 281 took 59ns
total=49995000
iteration 282 took 71ns
total=49995000
iteration 283 took 65ns
total=49995000
iteration 284 took 67ns
total=49995000
iteration 285 took 64ns
total=49995000
iteration 286 took 65ns
total=49995000
iteration 287 took 66ns
total=49995000
iteration 288 took 65ns
total=49995000
iteration 289 took 77ns
total=49995000
iteration 290 took 98ns
total=49995000
iteration 291 took 73ns
total=49995000
iteration 292 took 65ns
total=49995000
iteration 293 took 72ns
total=49995000
iteration 294 took 64ns
total=49995000
iteration 295 took 60ns
total=49995000
iteration 296 took 65ns
total=49995000
iteration 297 took 69ns
total=49995000
iteration 298 took 67ns
total=49995000
iteration 299 took 70ns
total=49995000
iteration 300 took 72ns
total=49995000
iteration 301 took 57ns
total=49995000
iteration 302 took 139ns
total=49995000
iteration 303 took 85ns
total=49995000
iteration 304 took 63ns
total=49995000
iteration 305 took 61ns
total=49995000
iteration 306 took 56ns
total=49995000
iteration 307 took 57ns
total=49995000
iteration 308 took 56ns
total=49995000
iteration 309 took 58ns
total=49995000
iteration 310 took 57ns
total=49995000
iteration 311 took 57ns
total=49995000
iteration 312 took 58ns
total=49995000
iteration 313 took 55ns
total=49995000
iteration 314 took 60ns
total=49995000
iteration 315 took 67ns
total=49995000
iteration 316 took 57ns
total=49995000
iteration 317 took 55ns
total=49995000
iteration 318 took 70ns
total=49995000
iteration 319 took 70ns
total=49995000
iteration 320 took 57ns
total=49995000
iteration 321 took 56ns
total=49995000
iteration 322 took 60ns
total=49995000
iteration 323 took 60ns
total=49995000
iteration 324 took 62ns
total=49995000
iteration 325 took 57ns
total=49995000
iteration 326 took 81ns
total=49995000
iteration 327 took 152ns
total=49995000
iteration 328 took 66ns
total=49995000
iteration 329 took 57ns
total=49995000
iteration 330 took 68ns
total=49995000
iteration 331 took 57ns
total=49995000
iteration 332 took 62ns
total=49995000
iteration 333 took 57ns
total=49995000
iteration 334 took 57ns
total=49995000
iteration 335 took 60ns
total=49995000
iteration 336 took 57ns
total=49995000
iteration 337 took 57ns
total=49995000
iteration 338 took 62ns
total=49995000
iteration 339 took 60ns
total=49995000
iteration 340 took 57ns
total=49995000
iteration 341 took 60ns
total=49995000
iteration 342 took 55ns
total=49995000
iteration 343 took 57ns
total=49995000
iteration 344 took 60ns
total=49995000
iteration 345 took 55ns
total=49995000
iteration 346 took 57ns
total=49995000
iteration 347 took 65ns
total=49995000
iteration 348 took 57ns
total=49995000
iteration 349 took 69ns
total=49995000
iteration 350 took 58ns
total=49995000
iteration 351 took 68ns
total=49995000
iteration 352 took 255ns
total=49995000
iteration 353 took 82ns
total=49995000
iteration 354 took 77ns
total=49995000
iteration 355 took 71ns
total=49995000
iteration 356 took 55ns
total=49995000
iteration 357 took 61ns
total=49995000
iteration 358 took 58ns
total=49995000
iteration 359 took 55ns
total=49995000
iteration 360 took 71ns
total=49995000
iteration 361 took 55ns
total=49995000
iteration 362 took 60ns
total=49995000
iteration 363 took 63ns
total=49995000
iteration 364 took 56ns
total=49995000
iteration 365 took 55ns
total=49995000
iteration 366 took 63ns
total=49995000
iteration 367 took 58ns
total=49995000
iteration 368 took 57ns
total=49995000
iteration 369 took 74ns
total=49995000
iteration 370 took 61ns
total=49995000
iteration 371 took 68ns
total=49995000
iteration 372 took 56ns
total=49995000
iteration 373 took 57ns
total=49995000
iteration 374 took 63ns
total=49995000
iteration 375 took 71ns
total=49995000
iteration 376 took 58ns
total=49995000
iteration 377 took 145ns
total=49995000
iteration 378 took 80ns
total=49995000
iteration 379 took 87ns
total=49995000
iteration 380 took 74ns
total=49995000
iteration 381 took 57ns
total=49995000
iteration 382 took 61ns
total=49995000
iteration 383 took 66ns
total=49995000
iteration 384 took 82ns
total=49995000
iteration 385 took 78ns
total=49995000
iteration 386 took 85ns
total=49995000
iteration 387 took 80ns
total=49995000
iteration 388 took 61ns
total=49995000
iteration 389 took 74ns
total=49995000
iteration 390 took 67ns
total=49995000
iteration 391 took 60ns
total=49995000
iteration 392 took 75ns
total=49995000
iteration 393 took 87ns
total=49995000
iteration 394 took 73ns
total=49995000
iteration 395 took 75ns
total=49995000
iteration 396 took 78ns
total=49995000
iteration 397 took 68ns
total=49995000
iteration 398 took 83ns
total=49995000
iteration 399 took 82ns
total=49995000
iteration 400 took 85ns
total=49995000
iteration 401 took 77ns
total=49995000
iteration 402 took 165ns
total=49995000
iteration 403 took 123ns
total=49995000
iteration 404 took 83ns
total=49995000
iteration 405 took 68ns
total=49995000
iteration 406 took 72ns
total=49995000
iteration 407 took 67ns
total=49995000
iteration 408 took 77ns
total=49995000
iteration 409 took 72ns
total=49995000
iteration 410 took 72ns
total=49995000
iteration 411 took 72ns
total=49995000
iteration 412 took 63ns
total=49995000
iteration 413 took 70ns
total=49995000
iteration 414 took 65ns
total=49995000
iteration 415 took 66ns
total=49995000
iteration 416 took 79ns
total=49995000
iteration 417 took 74ns
total=49995000
iteration 418 took 72ns
total=49995000
iteration 419 took 66ns
total=49995000
iteration 420 took 68ns
total=49995000
iteration 421 took 74ns
total=49995000
iteration 422 took 73ns
total=49995000
iteration 423 took 74ns
total=49995000
iteration 424 took 74ns
total=49995000
iteration 425 took 71ns
total=49995000
iteration 426 took 72ns
total=49995000
iteration 427 took 146ns
total=49995000
iteration 428 took 87ns
total=49995000
iteration 429 took 72ns
total=49995000
iteration 430 took 71ns
total=49995000
iteration 431 took 74ns
total=49995000
iteration 432 took 70ns
total=49995000
iteration 433 took 74ns
total=49995000
iteration 434 took 65ns
total=49995000
iteration 435 took 72ns
total=49995000
iteration 436 took 75ns
total=49995000
iteration 437 took 70ns
total=49995000
iteration 438 took 68ns
total=49995000
iteration 439 took 66ns
total=49995000
iteration 440 took 73ns
total=49995000
iteration 441 took 75ns
total=49995000
iteration 442 took 73ns
total=49995000
iteration 443 took 75ns
total=49995000
iteration 444 took 75ns
total=49995000
iteration 445 took 65ns
total=49995000
iteration 446 took 77ns
total=49995000
iteration 447 took 73ns
total=49995000
iteration 448 took 64ns
total=49995000
iteration 449 took 70ns
total=49995000
iteration 450 took 72ns
total=49995000
iteration 451 took 75ns
total=49995000
iteration 452 took 133ns
total=49995000
iteration 453 took 79ns
total=49995000
iteration 454 took 68ns
total=49995000
iteration 455 took 66ns
total=49995000
iteration 456 took 57ns
total=49995000
iteration 457 took 70ns
total=49995000
iteration 458 took 73ns
total=49995000
iteration 459 took 70ns
total=49995000
iteration 460 took 75ns
total=49995000
iteration 461 took 71ns
total=49995000
iteration 462 took 70ns
total=49995000
iteration 463 took 71ns
total=49995000
iteration 464 took 66ns
total=49995000
iteration 465 took 70ns
total=49995000
iteration 466 took 66ns
total=49995000
iteration 467 took 77ns
total=49995000
iteration 468 took 75ns
total=49995000
iteration 469 took 78ns
total=49995000
iteration 470 took 70ns
total=49995000
iteration 471 took 67ns
total=49995000
iteration 472 took 78ns
total=49995000
iteration 473 took 68ns
total=49995000
iteration 474 took 69ns
total=49995000
iteration 475 took 69ns
total=49995000
iteration 476 took 70ns
total=49995000
iteration 477 took 165ns
total=49995000
iteration 478 took 67ns
total=49995000
iteration 479 took 61ns
total=49995000
iteration 480 took 56ns
total=49995000
iteration 481 took 73ns
total=49995000
iteration 482 took 67ns
total=49995000
iteration 483 took 70ns
total=49995000
iteration 484 took 60ns
total=49995000
iteration 485 took 83ns
total=49995000
iteration 486 took 82ns
total=49995000
iteration 487 took 70ns
total=49995000
iteration 488 took 72ns
total=49995000
iteration 489 took 75ns
total=49995000
iteration 490 took 70ns
total=49995000
iteration 491 took 65ns
total=49995000
iteration 492 took 63ns
total=49995000
iteration 493 took 68ns
total=49995000
iteration 494 took 61ns
total=49995000
iteration 495 took 63ns
total=49995000
iteration 496 took 67ns
total=49995000
iteration 497 took 57ns
total=49995000
iteration 498 took 63ns
total=49995000
iteration 499 took 75ns
total=49995000
iteration 500 took 65ns
total=49995000
iteration 501 took 70ns
total=49995000
iteration 502 took 170ns
total=49995000
iteration 503 took 82ns
total=49995000
iteration 504 took 61ns
total=49995000
iteration 505 took 75ns
total=49995000
iteration 506 took 76ns
total=49995000
iteration 507 took 85ns
total=49995000
iteration 508 took 80ns
total=49995000
iteration 509 took 70ns
total=49995000
iteration 510 took 69ns
total=49995000
iteration 511 took 65ns
total=49995000
iteration 512 took 74ns
total=49995000
iteration 513 took 67ns
total=49995000
iteration 514 took 68ns
total=49995000
iteration 515 took 73ns
total=49995000
iteration 516 took 72ns
total=49995000
iteration 517 took 72ns
total=49995000
iteration 518 took 71ns
total=49995000
iteration 519 took 72ns
total=49995000
iteration 520 took 75ns
total=49995000
iteration 521 took 70ns
total=49995000
iteration 522 took 72ns
total=49995000
iteration 523 took 75ns
total=49995000
iteration 524 took 73ns
total=49995000
iteration 525 took 67ns
total=49995000
iteration 526 took 72ns
total=49995000
iteration 527 took 153ns
total=49995000
iteration 528 took 100ns
total=49995000
iteration 529 took 77ns
total=49995000
iteration 530 took 72ns
total=49995000
iteration 531 took 65ns
total=49995000
iteration 532 took 65ns
total=49995000
iteration 533 took 73ns
total=49995000
iteration 534 took 80ns
total=49995000
iteration 535 took 73ns
total=49995000
iteration 536 took 72ns
total=49995000
iteration 537 took 73ns
total=49995000
iteration 538 took 70ns
total=49995000
iteration 539 took 75ns
total=49995000
iteration 540 took 75ns
total=49995000
iteration 541 took 73ns
total=49995000
iteration 542 took 75ns
total=49995000
iteration 543 took 70ns
total=49995000
iteration 544 took 75ns
total=49995000
iteration 545 took 62ns
total=49995000
iteration 546 took 58ns
total=49995000
iteration 547 took 63ns
total=49995000
iteration 548 took 71ns
total=49995000
iteration 549 took 73ns
total=49995000
iteration 550 took 73ns
total=49995000
iteration 551 took 78ns
total=49995000
iteration 552 took 160ns
total=49995000
iteration 553 took 70ns
total=49995000
iteration 554 took 71ns
total=49995000
iteration 555 took 62ns
total=49995000
iteration 556 took 80ns
total=49995000
iteration 557 took 82ns
total=49995000
iteration 558 took 63ns
total=49995000
iteration 559 took 75ns
total=49995000
iteration 560 took 70ns
total=49995000
iteration 561 took 80ns
total=49995000
iteration 562 took 84ns
total=49995000
iteration 563 took 75ns
total=49995000
iteration 564 took 56ns
total=49995000
iteration 565 took 69ns
total=49995000
iteration 566 took 68ns
total=49995000
iteration 567 took 72ns
total=49995000
iteration 568 took 65ns
total=49995000
iteration 569 took 68ns
total=49995000
iteration 570 took 65ns
total=49995000
iteration 571 took 66ns
total=49995000
iteration 572 took 69ns
total=49995000
iteration 573 took 65ns
total=49995000
iteration 574 took 67ns
total=49995000
iteration 575 took 73ns
total=49995000
iteration 576 took 70ns
total=49995000
iteration 577 took 142ns
total=49995000
iteration 578 took 78ns
total=49995000
iteration 579 took 70ns
total=49995000
iteration 580 took 74ns
total=49995000
iteration 581 took 57ns
total=49995000
iteration 582 took 69ns
total=49995000
iteration 583 took 65ns
total=49995000
iteration 584 took 77ns
total=49995000
iteration 585 took 78ns
total=49995000
iteration 586 took 75ns
total=49995000
iteration 587 took 79ns
total=49995000
iteration 588 took 56ns
total=49995000
iteration 589 took 73ns
total=49995000
iteration 590 took 60ns
total=49995000
iteration 591 took 79ns
total=49995000
iteration 592 took 73ns
total=49995000
iteration 593 took 77ns
total=49995000
iteration 594 took 75ns
total=49995000
iteration 595 took 80ns
total=49995000
iteration 596 took 70ns
total=49995000
iteration 597 took 74ns
total=49995000
iteration 598 took 75ns
total=49995000
iteration 599 took 67ns
total=49995000
iteration 600 took 68ns
total=49995000
iteration 601 took 76ns
total=49995000
iteration 602 took 162ns
total=49995000
iteration 603 took 89ns
total=49995000
iteration 604 took 75ns
total=49995000
iteration 605 took 73ns
total=49995000
iteration 606 took 63ns
total=49995000
iteration 607 took 78ns
total=49995000
iteration 608 took 73ns
total=49995000
iteration 609 took 56ns
total=49995000
iteration 610 took 71ns
total=49995000
iteration 611 took 80ns
total=49995000
iteration 612 took 65ns
total=49995000
iteration 613 took 80ns
total=49995000
iteration 614 took 60ns
total=49995000
iteration 615 took 82ns
total=49995000
iteration 616 took 75ns
total=49995000
iteration 617 took 73ns
total=49995000
iteration 618 took 69ns
total=49995000
iteration 619 took 60ns
total=49995000
iteration 620 took 66ns
total=49995000
iteration 621 took 68ns
total=49995000
iteration 622 took 64ns
total=49995000
iteration 623 took 75ns
total=49995000
iteration 624 took 77ns
total=49995000
iteration 625 took 77ns
total=49995000
iteration 626 took 144ns
total=49995000
iteration 627 took 82ns
total=49995000
iteration 628 took 77ns
total=49995000
iteration 629 took 79ns
total=49995000
iteration 630 took 80ns
total=49995000
iteration 631 took 80ns
total=49995000
iteration 632 took 77ns
total=49995000
iteration 633 took 78ns
total=49995000
iteration 634 took 86ns
total=49995000
iteration 635 took 77ns
total=49995000
iteration 636 took 81ns
total=49995000
iteration 637 took 78ns
total=49995000
iteration 638 took 78ns
total=49995000
iteration 639 took 76ns
total=49995000
iteration 640 took 75ns
total=49995000
iteration 641 took 80ns
total=49995000
iteration 642 took 80ns
total=49995000
iteration 643 took 90ns
total=49995000
iteration 644 took 83ns
total=49995000
iteration 645 took 78ns
total=49995000
iteration 646 took 77ns
total=49995000
iteration 647 took 70ns
total=49995000
iteration 648 took 62ns
total=49995000
iteration 649 took 72ns
total=49995000
iteration 650 took 80ns
total=49995000
iteration 651 took 142ns
total=49995000
iteration 652 took 64ns
total=49995000
iteration 653 took 76ns
total=49995000
iteration 654 took 75ns
total=49995000
iteration 655 took 72ns
total=49995000
iteration 656 took 72ns
total=49995000
iteration 657 took 67ns
total=49995000
iteration 658 took 84ns
total=49995000
iteration 659 took 77ns
total=49995000
iteration 660 took 57ns
total=49995000
iteration 661 took 82ns
total=49995000
iteration 662 took 62ns
total=49995000
iteration 663 took 68ns
total=49995000
iteration 664 took 75ns
total=49995000
iteration 665 took 70ns
total=49995000
iteration 666 took 60ns
total=49995000
iteration 667 took 75ns
total=49995000
iteration 668 took 68ns
total=49995000
iteration 669 took 68ns
total=49995000
iteration 670 took 80ns
total=49995000
iteration 671 took 63ns
total=49995000
iteration 672 took 65ns
total=49995000
iteration 673 took 73ns
total=49995000
iteration 674 took 68ns
total=49995000
iteration 675 took 81ns
total=49995000
iteration 676 took 146ns
total=49995000
iteration 677 took 80ns
total=49995000
iteration 678 took 85ns
total=49995000
iteration 679 took 70ns
total=49995000
iteration 680 took 86ns
total=49995000
iteration 681 took 75ns
total=49995000
iteration 682 took 70ns
total=49995000
iteration 683 took 75ns
total=49995000
iteration 684 took 62ns
total=49995000
iteration 685 took 74ns
total=49995000
iteration 686 took 75ns
total=49995000
iteration 687 took 75ns
total=49995000
iteration 688 took 69ns
total=49995000
iteration 689 took 72ns
total=49995000
iteration 690 took 58ns
total=49995000
iteration 691 took 72ns
total=49995000
iteration 692 took 70ns
total=49995000
iteration 693 took 75ns
total=49995000
iteration 694 took 76ns
total=49995000
iteration 695 took 65ns
total=49995000
iteration 696 took 73ns
total=49995000
iteration 697 took 69ns
total=49995000
iteration 698 took 79ns
total=49995000
iteration 699 took 75ns
total=49995000
iteration 700 took 67ns
total=49995000
iteration 701 took 164ns
total=49995000
iteration 702 took 72ns
total=49995000
iteration 703 took 72ns
total=49995000
iteration 704 took 75ns
total=49995000
iteration 705 took 70ns
total=49995000
iteration 706 took 75ns
total=49995000
iteration 707 took 77ns
total=49995000
iteration 708 took 65ns
total=49995000
iteration 709 took 57ns
total=49995000
iteration 710 took 75ns
total=49995000
iteration 711 took 60ns
total=49995000
iteration 712 took 69ns
total=49995000
iteration 713 took 55ns
total=49995000
iteration 714 took 79ns
total=49995000
iteration 715 took 72ns
total=49995000
iteration 716 took 71ns
total=49995000
iteration 717 took 69ns
total=49995000
iteration 718 took 62ns
total=49995000
iteration 719 took 72ns
total=49995000
iteration 720 took 64ns
total=49995000
iteration 721 took 73ns
total=49995000
iteration 722 took 75ns
total=49995000
iteration 723 took 80ns
total=49995000
iteration 724 took 69ns
total=49995000
iteration 725 took 77ns
total=49995000
iteration 726 took 152ns
total=49995000
iteration 727 took 63ns
total=49995000
iteration 728 took 83ns
total=49995000
iteration 729 took 83ns
total=49995000
iteration 730 took 69ns
total=49995000
iteration 731 took 65ns
total=49995000
iteration 732 took 68ns
total=49995000
iteration 733 took 80ns
total=49995000
iteration 734 took 77ns
total=49995000
iteration 735 took 68ns
total=49995000
iteration 736 took 77ns
total=49995000
iteration 737 took 77ns
total=49995000
iteration 738 took 58ns
total=49995000
iteration 739 took 66ns
total=49995000
iteration 740 took 70ns
total=49995000
iteration 741 took 75ns
total=49995000
iteration 742 took 77ns
total=49995000
iteration 743 took 80ns
total=49995000
iteration 744 took 60ns
total=49995000
iteration 745 took 76ns
total=49995000
iteration 746 took 63ns
total=49995000
iteration 747 took 78ns
total=49995000
iteration 748 took 77ns
total=49995000
iteration 749 took 55ns
total=49995000
iteration 750 took 73ns
total=49995000
iteration 751 took 159ns
total=49995000
iteration 752 took 78ns
total=49995000
iteration 753 took 72ns
total=49995000
iteration 754 took 68ns
total=49995000
iteration 755 took 60ns
total=49995000
iteration 756 took 73ns
total=49995000
iteration 757 took 75ns
total=49995000
iteration 758 took 77ns
total=49995000
iteration 759 took 66ns
total=49995000
iteration 760 took 75ns
total=49995000
iteration 761 took 75ns
total=49995000
iteration 762 took 57ns
total=49995000
iteration 763 took 66ns
total=49995000
iteration 764 took 68ns
total=49995000
iteration 765 took 69ns
total=49995000
iteration 766 took 70ns
total=49995000
iteration 767 took 61ns
total=49995000
iteration 768 took 73ns
total=49995000
iteration 769 took 77ns
total=49995000
iteration 770 took 63ns
total=49995000
iteration 771 took 70ns
total=49995000
iteration 772 took 69ns
total=49995000
iteration 773 took 73ns
total=49995000
iteration 774 took 68ns
total=49995000
iteration 775 took 78ns
total=49995000
iteration 776 took 150ns
total=49995000
iteration 777 took 70ns
total=49995000
iteration 778 took 56ns
total=49995000
iteration 779 took 58ns
total=49995000
iteration 780 took 58ns
total=49995000
iteration 781 took 69ns
total=49995000
iteration 782 took 69ns
total=49995000
iteration 783 took 70ns
total=49995000
iteration 784 took 70ns
total=49995000
iteration 785 took 72ns
total=49995000
iteration 786 took 70ns
total=49995000
iteration 787 took 67ns
total=49995000
iteration 788 took 74ns
total=49995000
iteration 789 took 76ns
total=49995000
iteration 790 took 70ns
total=49995000
iteration 791 took 78ns
total=49995000
iteration 792 took 90ns
total=49995000
iteration 793 took 78ns
total=49995000
iteration 794 took 70ns
total=49995000
iteration 795 took 58ns
total=49995000
iteration 796 took 65ns
total=49995000
iteration 797 took 66ns
total=49995000
iteration 798 took 78ns
total=49995000
iteration 799 took 66ns
total=49995000
iteration 800 took 82ns
total=49995000
iteration 801 took 127ns
total=49995000
iteration 802 took 75ns
total=49995000
iteration 803 took 82ns
total=49995000
iteration 804 took 60ns
total=49995000
iteration 805 took 59ns
total=49995000
iteration 806 took 63ns
total=49995000
iteration 807 took 70ns
total=49995000
iteration 808 took 83ns
total=49995000
iteration 809 took 80ns
total=49995000
iteration 810 took 77ns
total=49995000
iteration 811 took 73ns
total=49995000
iteration 812 took 75ns
total=49995000
iteration 813 took 79ns
total=49995000
iteration 814 took 67ns
total=49995000
iteration 815 took 58ns
total=49995000
iteration 816 took 75ns
total=49995000
iteration 817 took 72ns
total=49995000
iteration 818 took 66ns
total=49995000
iteration 819 took 71ns
total=49995000
iteration 820 took 69ns
total=49995000
iteration 821 took 62ns
total=49995000
iteration 822 took 69ns
total=49995000
iteration 823 took 70ns
total=49995000
iteration 824 took 67ns
total=49995000
iteration 825 took 77ns
total=49995000
iteration 826 took 187ns
total=49995000
iteration 827 took 62ns
total=49995000
iteration 828 took 88ns
total=49995000
iteration 829 took 76ns
total=49995000
iteration 830 took 80ns
total=49995000
iteration 831 took 77ns
total=49995000
iteration 832 took 75ns
total=49995000
iteration 833 took 73ns
total=49995000
iteration 834 took 63ns
total=49995000
iteration 835 took 71ns
total=49995000
iteration 836 took 77ns
total=49995000
iteration 837 took 66ns
total=49995000
iteration 838 took 73ns
total=49995000
iteration 839 took 72ns
total=49995000
iteration 840 took 77ns
total=49995000
iteration 841 took 70ns
total=49995000
iteration 842 took 64ns
total=49995000
iteration 843 took 73ns
total=49995000
iteration 844 took 75ns
total=49995000
iteration 845 took 62ns
total=49995000
iteration 846 took 72ns
total=49995000
iteration 847 took 64ns
total=49995000
iteration 848 took 67ns
total=49995000
iteration 849 took 75ns
total=49995000
iteration 850 took 65ns
total=49995000
iteration 851 took 160ns
total=49995000
iteration 852 took 77ns
total=49995000
iteration 853 took 76ns
total=49995000
iteration 854 took 73ns
total=49995000
iteration 855 took 70ns
total=49995000
iteration 856 took 73ns
total=49995000
iteration 857 took 60ns
total=49995000
iteration 858 took 72ns
total=49995000
iteration 859 took 77ns
total=49995000
iteration 860 took 74ns
total=49995000
iteration 861 took 75ns
total=49995000
iteration 862 took 60ns
total=49995000
iteration 863 took 76ns
total=49995000
iteration 864 took 63ns
total=49995000
iteration 865 took 97ns
total=49995000
iteration 866 took 68ns
total=49995000
iteration 867 took 57ns
total=49995000
iteration 868 took 65ns
total=49995000
iteration 869 took 86ns
total=49995000
iteration 870 took 72ns
total=49995000
iteration 871 took 65ns
total=49995000
iteration 872 took 60ns
total=49995000
iteration 873 took 67ns
total=49995000
iteration 874 took 65ns
total=49995000
iteration 875 took 61ns
total=49995000
iteration 876 took 158ns
total=49995000
iteration 877 took 90ns
total=49995000
iteration 878 took 81ns
total=49995000
iteration 879 took 80ns
total=49995000
iteration 880 took 75ns
total=49995000
iteration 881 took 68ns
total=49995000
iteration 882 took 56ns
total=49995000
iteration 883 took 69ns
total=49995000
iteration 884 took 70ns
total=49995000
iteration 885 took 68ns
total=49995000
iteration 886 took 59ns
total=49995000
iteration 887 took 70ns
total=49995000
iteration 888 took 68ns
total=49995000
iteration 889 took 68ns
total=49995000
iteration 890 took 59ns
total=49995000
iteration 891 took 57ns
total=49995000
iteration 892 took 62ns
total=49995000
iteration 893 took 55ns
total=49995000
iteration 894 took 63ns
total=49995000
iteration 895 took 63ns
total=49995000
iteration 896 took 85ns
total=49995000
iteration 897 took 58ns
total=49995000
iteration 898 took 72ns
total=49995000
iteration 899 took 67ns
total=49995000
iteration 900 took 60ns
total=49995000
iteration 901 took 449ns
total=49995000
iteration 902 took 92ns
total=49995000
iteration 903 took 75ns
total=49995000
iteration 904 took 75ns
total=49995000
iteration 905 took 73ns
total=49995000
iteration 906 took 68ns
total=49995000
iteration 907 took 77ns
total=49995000
iteration 908 took 76ns
total=49995000
iteration 909 took 76ns
total=49995000
iteration 910 took 75ns
total=49995000
iteration 911 took 72ns
total=49995000
iteration 912 took 70ns
total=49995000
iteration 913 took 73ns
total=49995000
iteration 914 took 71ns
total=49995000
iteration 915 took 78ns
total=49995000
iteration 916 took 61ns
total=49995000
iteration 917 took 58ns
total=49995000
iteration 918 took 64ns
total=49995000
iteration 919 took 65ns
total=49995000
iteration 920 took 67ns
total=49995000
iteration 921 took 59ns
total=49995000
iteration 922 took 71ns
total=49995000
iteration 923 took 65ns
total=49995000
iteration 924 took 74ns
total=49995000
iteration 925 took 57ns
total=49995000
iteration 926 took 145ns
total=49995000
iteration 927 took 89ns
total=49995000
iteration 928 took 78ns
total=49995000
iteration 929 took 74ns
total=49995000
iteration 930 took 78ns
total=49995000
iteration 931 took 80ns
total=49995000
iteration 932 took 70ns
total=49995000
iteration 933 took 77ns
total=49995000
iteration 934 took 57ns
total=49995000
iteration 935 took 80ns
total=49995000
iteration 936 took 82ns
total=49995000
iteration 937 took 68ns
total=49995000
iteration 938 took 63ns
total=49995000
iteration 939 took 63ns
total=49995000
iteration 940 took 80ns
total=49995000
iteration 941 took 80ns
total=49995000
iteration 942 took 76ns
total=49995000
iteration 943 took 79ns
total=49995000
iteration 944 took 80ns
total=49995000
iteration 945 took 75ns
total=49995000
iteration 946 took 75ns
total=49995000
iteration 947 took 76ns
total=49995000
iteration 948 took 80ns
total=49995000
iteration 949 took 60ns
total=49995000
iteration 950 took 65ns
total=49995000
iteration 951 took 123ns
total=49995000
iteration 952 took 70ns
total=49995000
iteration 953 took 70ns
total=49995000
iteration 954 took 77ns
total=49995000
iteration 955 took 80ns
total=49995000
iteration 956 took 59ns
total=49995000
iteration 957 took 65ns
total=49995000
iteration 958 took 60ns
total=49995000
iteration 959 took 55ns
total=49995000
iteration 960 took 55ns
total=49995000
iteration 961 took 59ns
total=49995000
iteration 962 took 72ns
total=49995000
iteration 963 took 55ns
total=49995000
iteration 964 took 78ns
total=49995000
iteration 965 took 57ns
total=49995000
iteration 966 took 80ns
total=49995000
iteration 967 took 57ns
total=49995000
iteration 968 took 74ns
total=49995000
iteration 969 took 65ns
total=49995000
iteration 970 took 76ns
total=49995000
iteration 971 took 73ns
total=49995000
iteration 972 took 60ns
total=49995000
iteration 973 took 68ns
total=49995000
iteration 974 took 55ns
total=49995000
iteration 975 took 67ns
total=49995000
iteration 976 took 105ns
total=49995000
iteration 977 took 80ns
total=49995000
iteration 978 took 60ns
total=49995000
iteration 979 took 63ns
total=49995000
iteration 980 took 77ns
total=49995000
iteration 981 took 79ns
total=49995000
iteration 982 took 79ns
total=49995000
iteration 983 took 71ns
total=49995000
iteration 984 took 70ns
total=49995000
iteration 985 took 73ns
total=49995000
iteration 986 took 76ns
total=49995000
iteration 987 took 73ns
total=49995000
iteration 988 took 79ns
total=49995000
iteration 989 took 75ns
total=49995000
iteration 990 took 79ns
total=49995000
iteration 991 took 63ns
total=49995000
iteration 992 took 77ns
total=49995000
iteration 993 took 72ns
total=49995000
iteration 994 took 77ns
total=49995000
iteration 995 took 78ns
total=49995000
iteration 996 took 58ns
total=49995000
iteration 997 took 73ns
total=49995000
iteration 998 took 76ns
total=49995000
iteration 999 took 76ns
```

## Full java output

```
iteration 0 took 114220 ns.
iteration 1 took 95036 ns.
iteration 2 took 85007 ns.
iteration 3 took 67748 ns.
iteration 4 took 72706 ns.
iteration 5 took 71694 ns.
iteration 6 took 67457 ns.
iteration 7 took 73132 ns.
iteration 8 took 71055 ns.
iteration 9 took 72310 ns.
iteration 10 took 160312 ns.
iteration 11 took 189701 ns.
iteration 12 took 149122 ns.
iteration 13 took 72460 ns.
iteration 14 took 2694336 ns.
iteration 15 took 21058 ns.
iteration 16 took 24774 ns.
iteration 17 took 22290 ns.
iteration 18 took 12300 ns.
iteration 19 took 13260 ns.
iteration 20 took 18122 ns.
iteration 21 took 36290 ns.
iteration 22 took 18139 ns.
iteration 23 took 13861 ns.
iteration 24 took 17021 ns.
iteration 25 took 13662 ns.
iteration 26 took 16298 ns.
iteration 27 took 15017 ns.
iteration 28 took 130637 ns.
iteration 29 took 16427 ns.
iteration 30 took 13869 ns.
iteration 31 took 16350 ns.
iteration 32 took 15467 ns.
iteration 33 took 15223 ns.
iteration 34 took 17672 ns.
iteration 35 took 15348 ns.
iteration 36 took 29053 ns.
iteration 37 took 17849 ns.
iteration 38 took 134082 ns.
iteration 39 took 14108 ns.
iteration 40 took 17558 ns.
iteration 41 took 15526 ns.
iteration 42 took 17498 ns.
iteration 43 took 14881 ns.
iteration 44 took 16426 ns.
iteration 45 took 16989 ns.
iteration 46 took 15555 ns.
iteration 47 took 17031 ns.
iteration 48 took 14999 ns.
iteration 49 took 17202 ns.
iteration 50 took 15619 ns.
iteration 51 took 15520 ns.
iteration 52 took 16982 ns.
iteration 53 took 16506 ns.
iteration 54 took 15563 ns.
iteration 55 took 16277 ns.
iteration 56 took 15307 ns.
iteration 57 took 2689121 ns.
iteration 58 took 19167 ns.
iteration 59 took 16920 ns.
iteration 60 took 18174 ns.
iteration 61 took 17623 ns.
iteration 62 took 18670 ns.
iteration 63 took 19144 ns.
iteration 64 took 17287 ns.
iteration 65 took 17051 ns.
iteration 66 took 15820 ns.
iteration 67 took 18650 ns.
iteration 68 took 18380 ns.
iteration 69 took 17604 ns.
iteration 70 took 18807 ns.
iteration 71 took 18822 ns.
iteration 72 took 17564 ns.
iteration 73 took 141569 ns.
iteration 74 took 13619 ns.
iteration 75 took 1863375 ns.
iteration 76 took 15476 ns.
iteration 77 took 53010 ns.
iteration 78 took 15069 ns.
iteration 79 took 46639 ns.
iteration 80 took 14340 ns.
iteration 81 took 41040 ns.
iteration 82 took 15466 ns.
iteration 83 took 41536 ns.
iteration 84 took 15179 ns.
iteration 85 took 49547 ns.
iteration 86 took 17156 ns.
iteration 87 took 45410 ns.
iteration 88 took 17266 ns.
iteration 89 took 42293 ns.
iteration 90 took 14588 ns.
iteration 91 took 46269 ns.
iteration 92 took 14885 ns.
iteration 93 took 44073 ns.
iteration 94 took 15246 ns.
iteration 95 took 41083 ns.
iteration 96 took 15732 ns.
iteration 97 took 42270 ns.
iteration 98 took 16230 ns.
iteration 99 took 44855 ns.
iteration 100 took 43 ns.
iteration 101 took 52 ns.
iteration 102 took 60 ns.
iteration 103 took 50 ns.
iteration 104 took 40 ns.
iteration 105 took 50 ns.
iteration 106 took 44 ns.
iteration 107 took 64 ns.
iteration 108 took 44 ns.
iteration 109 took 82 ns.
iteration 110 took 78 ns.
iteration 111 took 48 ns.
iteration 112 took 45 ns.
iteration 113 took 49 ns.
iteration 114 took 47 ns.
iteration 115 took 47 ns.
iteration 116 took 46 ns.
iteration 117 took 44 ns.
iteration 118 took 47 ns.
iteration 119 took 52 ns.
iteration 120 took 47 ns.
iteration 121 took 47 ns.
iteration 122 took 80 ns.
iteration 123 took 75 ns.
iteration 124 took 44 ns.
iteration 125 took 50 ns.
iteration 126 took 75 ns.
iteration 127 took 49 ns.
iteration 128 took 44 ns.
iteration 129 took 46 ns.
iteration 130 took 44 ns.
iteration 131 took 84 ns.
iteration 132 took 49 ns.
iteration 133 took 43 ns.
iteration 134 took 45 ns.
iteration 135 took 45 ns.
iteration 136 took 46 ns.
iteration 137 took 44 ns.
iteration 138 took 46 ns.
iteration 139 took 45 ns.
iteration 140 took 46 ns.
iteration 141 took 37 ns.
iteration 142 took 42 ns.
iteration 143 took 55 ns.
iteration 144 took 54 ns.
iteration 145 took 48 ns.
iteration 146 took 42 ns.
iteration 147 took 54 ns.
iteration 148 took 44 ns.
iteration 149 took 38 ns.
iteration 150 took 52 ns.
iteration 151 took 62 ns.
iteration 152 took 33 ns.
iteration 153 took 36 ns.
iteration 154 took 37 ns.
iteration 155 took 37 ns.
iteration 156 took 36 ns.
iteration 157 took 37 ns.
iteration 158 took 39 ns.
iteration 159 took 37 ns.
iteration 160 took 33 ns.
iteration 161 took 37 ns.
iteration 162 took 44 ns.
iteration 163 took 45 ns.
iteration 164 took 36 ns.
iteration 165 took 34 ns.
iteration 166 took 44 ns.
iteration 167 took 45 ns.
iteration 168 took 43 ns.
iteration 169 took 43 ns.
iteration 170 took 53 ns.
iteration 171 took 46 ns.
iteration 172 took 43 ns.
iteration 173 took 54 ns.
iteration 174 took 44 ns.
iteration 175 took 43 ns.
iteration 176 took 47 ns.
iteration 177 took 40 ns.
iteration 178 took 47 ns.
iteration 179 took 46 ns.
iteration 180 took 40 ns.
iteration 181 took 37 ns.
iteration 182 took 41 ns.
iteration 183 took 81 ns.
iteration 184 took 56 ns.
iteration 185 took 56 ns.
iteration 186 took 52 ns.
iteration 187 took 42 ns.
iteration 188 took 51 ns.
iteration 189 took 49 ns.
iteration 190 took 36 ns.
iteration 191 took 60 ns.
iteration 192 took 42 ns.
iteration 193 took 49 ns.
iteration 194 took 48 ns.
iteration 195 took 43 ns.
iteration 196 took 43 ns.
iteration 197 took 47 ns.
iteration 198 took 39 ns.
iteration 199 took 44 ns.
iteration 200 took 43 ns.
iteration 201 took 47 ns.
iteration 202 took 51 ns.
iteration 203 took 39 ns.
iteration 204 took 41 ns.
iteration 205 took 44 ns.
iteration 206 took 47 ns.
iteration 207 took 40 ns.
iteration 208 took 52 ns.
iteration 209 took 54 ns.
iteration 210 took 44 ns.
iteration 211 took 48 ns.
iteration 212 took 44 ns.
iteration 213 took 47 ns.
iteration 214 took 45 ns.
iteration 215 took 43 ns.
iteration 216 took 44 ns.
iteration 217 took 46 ns.
iteration 218 took 48 ns.
iteration 219 took 47 ns.
iteration 220 took 51 ns.
iteration 221 took 44 ns.
iteration 222 took 44 ns.
iteration 223 took 49 ns.
iteration 224 took 46 ns.
iteration 225 took 55 ns.
iteration 226 took 54 ns.
iteration 227 took 50 ns.
iteration 228 took 48 ns.
iteration 229 took 49 ns.
iteration 230 took 43 ns.
iteration 231 took 51 ns.
iteration 232 took 51 ns.
iteration 233 took 42 ns.
iteration 234 took 41 ns.
iteration 235 took 42 ns.
iteration 236 took 44 ns.
iteration 237 took 41 ns.
iteration 238 took 42 ns.
iteration 239 took 41 ns.
iteration 240 took 49 ns.
iteration 241 took 52 ns.
iteration 242 took 40 ns.
iteration 243 took 46 ns.
iteration 244 took 49 ns.
iteration 245 took 48 ns.
iteration 246 took 45 ns.
iteration 247 took 52 ns.
iteration 248 took 41 ns.
iteration 249 took 42 ns.
iteration 250 took 41 ns.
iteration 251 took 42 ns.
iteration 252 took 57 ns.
iteration 253 took 52 ns.
iteration 254 took 52 ns.
iteration 255 took 51 ns.
iteration 256 took 50 ns.
iteration 257 took 43 ns.
iteration 258 took 38 ns.
iteration 259 took 43 ns.
iteration 260 took 46 ns.
iteration 261 took 39 ns.
iteration 262 took 43 ns.
iteration 263 took 46 ns.
iteration 264 took 39 ns.
iteration 265 took 46 ns.
iteration 266 took 37 ns.
iteration 267 took 42 ns.
iteration 268 took 42 ns.
iteration 269 took 37 ns.
iteration 270 took 58 ns.
iteration 271 took 46 ns.
iteration 272 took 46 ns.
iteration 273 took 45 ns.
iteration 274 took 41 ns.
iteration 275 took 40 ns.
iteration 276 took 50 ns.
iteration 277 took 43 ns.
iteration 278 took 45 ns.
iteration 279 took 40 ns.
iteration 280 took 40 ns.
iteration 281 took 45 ns.
iteration 282 took 36 ns.
iteration 283 took 48 ns.
iteration 284 took 46 ns.
iteration 285 took 49 ns.
iteration 286 took 41 ns.
iteration 287 took 43 ns.
iteration 288 took 44 ns.
iteration 289 took 42 ns.
iteration 290 took 61 ns.
iteration 291 took 42 ns.
iteration 292 took 40 ns.
iteration 293 took 42 ns.
iteration 294 took 41 ns.
iteration 295 took 45 ns.
iteration 296 took 48 ns.
iteration 297 took 44 ns.
iteration 298 took 41 ns.
iteration 299 took 46 ns.
iteration 300 took 40 ns.
iteration 301 took 39 ns.
iteration 302 took 45 ns.
iteration 303 took 39 ns.
iteration 304 took 39 ns.
iteration 305 took 41 ns.
iteration 306 took 42 ns.
iteration 307 took 41 ns.
iteration 308 took 41 ns.
iteration 309 took 46 ns.
iteration 310 took 39 ns.
iteration 311 took 47 ns.
iteration 312 took 78 ns.
iteration 313 took 39 ns.
iteration 314 took 42 ns.
iteration 315 took 38 ns.
iteration 316 took 40 ns.
iteration 317 took 48 ns.
iteration 318 took 36 ns.
iteration 319 took 52 ns.
iteration 320 took 45 ns.
iteration 321 took 46 ns.
iteration 322 took 45 ns.
iteration 323 took 46 ns.
iteration 324 took 35 ns.
iteration 325 took 41 ns.
iteration 326 took 39 ns.
iteration 327 took 51 ns.
iteration 328 took 41 ns.
iteration 329 took 40 ns.
iteration 330 took 40 ns.
iteration 331 took 45 ns.
iteration 332 took 59 ns.
iteration 333 took 47 ns.
iteration 334 took 39 ns.
iteration 335 took 41 ns.
iteration 336 took 49 ns.
iteration 337 took 47 ns.
iteration 338 took 49 ns.
iteration 339 took 46 ns.
iteration 340 took 36 ns.
iteration 341 took 44 ns.
iteration 342 took 38 ns.
iteration 343 took 42 ns.
iteration 344 took 38 ns.
iteration 345 took 44 ns.
iteration 346 took 40 ns.
iteration 347 took 40 ns.
iteration 348 took 39 ns.
iteration 349 took 42 ns.
iteration 350 took 40 ns.
iteration 351 took 57 ns.
iteration 352 took 52 ns.
iteration 353 took 39 ns.
iteration 354 took 42 ns.
iteration 355 took 52 ns.
iteration 356 took 42 ns.
iteration 357 took 39 ns.
iteration 358 took 51 ns.
iteration 359 took 45 ns.
iteration 360 took 35 ns.
iteration 361 took 36 ns.
iteration 362 took 33 ns.
iteration 363 took 33 ns.
iteration 364 took 36 ns.
iteration 365 took 34 ns.
iteration 366 took 33 ns.
iteration 367 took 73 ns.
iteration 368 took 37 ns.
iteration 369 took 79 ns.
iteration 370 took 33 ns.
iteration 371 took 36 ns.
iteration 372 took 44 ns.
iteration 373 took 42 ns.
iteration 374 took 37 ns.
iteration 375 took 37 ns.
iteration 376 took 37 ns.
iteration 377 took 36 ns.
iteration 378 took 36 ns.
iteration 379 took 36 ns.
iteration 380 took 36 ns.
iteration 381 took 36 ns.
iteration 382 took 45 ns.
iteration 383 took 59 ns.
iteration 384 took 49 ns.
iteration 385 took 42 ns.
iteration 386 took 43 ns.
iteration 387 took 43 ns.
iteration 388 took 44 ns.
iteration 389 took 48 ns.
iteration 390 took 48 ns.
iteration 391 took 42 ns.
iteration 392 took 52 ns.
iteration 393 took 43 ns.
iteration 394 took 42 ns.
iteration 395 took 44 ns.
iteration 396 took 78 ns.
iteration 397 took 41 ns.
iteration 398 took 74 ns.
iteration 399 took 44 ns.
iteration 400 took 42 ns.
iteration 401 took 40 ns.
iteration 402 took 39 ns.
iteration 403 took 38 ns.
iteration 404 took 42 ns.
iteration 405 took 72 ns.
iteration 406 took 41 ns.
iteration 407 took 43 ns.
iteration 408 took 80 ns.
iteration 409 took 43 ns.
iteration 410 took 43 ns.
iteration 411 took 47 ns.
iteration 412 took 82 ns.
iteration 413 took 75 ns.
iteration 414 took 41 ns.
iteration 415 took 45 ns.
iteration 416 took 43 ns.
iteration 417 took 40 ns.
iteration 418 took 45 ns.
iteration 419 took 40 ns.
iteration 420 took 61 ns.
iteration 421 took 39 ns.
iteration 422 took 41 ns.
iteration 423 took 35 ns.
iteration 424 took 42 ns.
iteration 425 took 39 ns.
iteration 426 took 46 ns.
iteration 427 took 44 ns.
iteration 428 took 38 ns.
iteration 429 took 38 ns.
iteration 430 took 42 ns.
iteration 431 took 40 ns.
iteration 432 took 43 ns.
iteration 433 took 42 ns.
iteration 434 took 41 ns.
iteration 435 took 43 ns.
iteration 436 took 38 ns.
iteration 437 took 42 ns.
iteration 438 took 44 ns.
iteration 439 took 42 ns.
iteration 440 took 40 ns.
iteration 441 took 43 ns.
iteration 442 took 82 ns.
iteration 443 took 76 ns.
iteration 444 took 82 ns.
iteration 445 took 83 ns.
iteration 446 took 41 ns.
iteration 447 took 41 ns.
iteration 448 took 42 ns.
iteration 449 took 42 ns.
iteration 450 took 41 ns.
iteration 451 took 40 ns.
iteration 452 took 73 ns.
iteration 453 took 41 ns.
iteration 454 took 42 ns.
iteration 455 took 38 ns.
iteration 456 took 44 ns.
iteration 457 took 41 ns.
iteration 458 took 38 ns.
iteration 459 took 40 ns.
iteration 460 took 39 ns.
iteration 461 took 37 ns.
iteration 462 took 38 ns.
iteration 463 took 58 ns.
iteration 464 took 41 ns.
iteration 465 took 40 ns.
iteration 466 took 40 ns.
iteration 467 took 38 ns.
iteration 468 took 38 ns.
iteration 469 took 39 ns.
iteration 470 took 43 ns.
iteration 471 took 34 ns.
iteration 472 took 41 ns.
iteration 473 took 39 ns.
iteration 474 took 38 ns.
iteration 475 took 44 ns.
iteration 476 took 42 ns.
iteration 477 took 41 ns.
iteration 478 took 41 ns.
iteration 479 took 43 ns.
iteration 480 took 42 ns.
iteration 481 took 43 ns.
iteration 482 took 41 ns.
iteration 483 took 42 ns.
iteration 484 took 43 ns.
iteration 485 took 42 ns.
iteration 486 took 43 ns.
iteration 487 took 41 ns.
iteration 488 took 38 ns.
iteration 489 took 42 ns.
iteration 490 took 42 ns.
iteration 491 took 43 ns.
iteration 492 took 36 ns.
iteration 493 took 41 ns.
iteration 494 took 43 ns.
iteration 495 took 40 ns.
iteration 496 took 41 ns.
iteration 497 took 47 ns.
iteration 498 took 40 ns.
iteration 499 took 45 ns.
iteration 500 took 46 ns.
iteration 501 took 72 ns.
iteration 502 took 41 ns.
iteration 503 took 42 ns.
iteration 504 took 80 ns.
iteration 505 took 33 ns.
iteration 506 took 35 ns.
iteration 507 took 35 ns.
iteration 508 took 36 ns.
iteration 509 took 35 ns.
iteration 510 took 35 ns.
iteration 511 took 32 ns.
iteration 512 took 35 ns.
iteration 513 took 35 ns.
iteration 514 took 36 ns.
iteration 515 took 32 ns.
iteration 516 took 35 ns.
iteration 517 took 35 ns.
iteration 518 took 35 ns.
iteration 519 took 35 ns.
iteration 520 took 41 ns.
iteration 521 took 35 ns.
iteration 522 took 35 ns.
iteration 523 took 32 ns.
iteration 524 took 32 ns.
iteration 525 took 35 ns.
iteration 526 took 56 ns.
iteration 527 took 48 ns.
iteration 528 took 44 ns.
iteration 529 took 80 ns.
iteration 530 took 84 ns.
iteration 531 took 84 ns.
iteration 532 took 41 ns.
iteration 533 took 40 ns.
iteration 534 took 40 ns.
iteration 535 took 39 ns.
iteration 536 took 48 ns.
iteration 537 took 41 ns.
iteration 538 took 42 ns.
iteration 539 took 41 ns.
iteration 540 took 41 ns.
iteration 541 took 40 ns.
iteration 542 took 46 ns.
iteration 543 took 40 ns.
iteration 544 took 39 ns.
iteration 545 took 49 ns.
iteration 546 took 44 ns.
iteration 547 took 42 ns.
iteration 548 took 42 ns.
iteration 549 took 41 ns.
iteration 550 took 42 ns.
iteration 551 took 42 ns.
iteration 552 took 39 ns.
iteration 553 took 40 ns.
iteration 554 took 45 ns.
iteration 555 took 42 ns.
iteration 556 took 40 ns.
iteration 557 took 52 ns.
iteration 558 took 51 ns.
iteration 559 took 44 ns.
iteration 560 took 41 ns.
iteration 561 took 41 ns.
iteration 562 took 41 ns.
iteration 563 took 43 ns.
iteration 564 took 40 ns.
iteration 565 took 48 ns.
iteration 566 took 41 ns.
iteration 567 took 41 ns.
iteration 568 took 43 ns.
iteration 569 took 41 ns.
iteration 570 took 42 ns.
iteration 571 took 39 ns.
iteration 572 took 42 ns.
iteration 573 took 43 ns.
iteration 574 took 41 ns.
iteration 575 took 38 ns.
iteration 576 took 41 ns.
iteration 577 took 42 ns.
iteration 578 took 40 ns.
iteration 579 took 42 ns.
iteration 580 took 74 ns.
iteration 581 took 74 ns.
iteration 582 took 42 ns.
iteration 583 took 40 ns.
iteration 584 took 40 ns.
iteration 585 took 43 ns.
iteration 586 took 39 ns.
iteration 587 took 40 ns.
iteration 588 took 40 ns.
iteration 589 took 48 ns.
iteration 590 took 39 ns.
iteration 591 took 39 ns.
iteration 592 took 41 ns.
iteration 593 took 37 ns.
iteration 594 took 39 ns.
iteration 595 took 43 ns.
iteration 596 took 52 ns.
iteration 597 took 42 ns.
iteration 598 took 44 ns.
iteration 599 took 41 ns.
iteration 600 took 44 ns.
iteration 601 took 42 ns.
iteration 602 took 42 ns.
iteration 603 took 50 ns.
iteration 604 took 43 ns.
iteration 605 took 41 ns.
iteration 606 took 43 ns.
iteration 607 took 43 ns.
iteration 608 took 50 ns.
iteration 609 took 42 ns.
iteration 610 took 42 ns.
iteration 611 took 82 ns.
iteration 612 took 74 ns.
iteration 613 took 82 ns.
iteration 614 took 40 ns.
iteration 615 took 39 ns.
iteration 616 took 41 ns.
iteration 617 took 40 ns.
iteration 618 took 44 ns.
iteration 619 took 42 ns.
iteration 620 took 40 ns.
iteration 621 took 41 ns.
iteration 622 took 41 ns.
iteration 623 took 42 ns.
iteration 624 took 41 ns.
iteration 625 took 45 ns.
iteration 626 took 41 ns.
iteration 627 took 42 ns.
iteration 628 took 41 ns.
iteration 629 took 41 ns.
iteration 630 took 39 ns.
iteration 631 took 42 ns.
iteration 632 took 76 ns.
iteration 633 took 74 ns.
iteration 634 took 42 ns.
iteration 635 took 80 ns.
iteration 636 took 44 ns.
iteration 637 took 42 ns.
iteration 638 took 43 ns.
iteration 639 took 44 ns.
iteration 640 took 40 ns.
iteration 641 took 44 ns.
iteration 642 took 40 ns.
iteration 643 took 45 ns.
iteration 644 took 37 ns.
iteration 645 took 43 ns.
iteration 646 took 40 ns.
iteration 647 took 37 ns.
iteration 648 took 45 ns.
iteration 649 took 47 ns.
iteration 650 took 41 ns.
iteration 651 took 43 ns.
iteration 652 took 35 ns.
iteration 653 took 56 ns.
iteration 654 took 42 ns.
iteration 655 took 40 ns.
iteration 656 took 40 ns.
iteration 657 took 42 ns.
iteration 658 took 41 ns.
iteration 659 took 41 ns.
iteration 660 took 41 ns.
iteration 661 took 37 ns.
iteration 662 took 44 ns.
iteration 663 took 42 ns.
iteration 664 took 42 ns.
iteration 665 took 44 ns.
iteration 666 took 41 ns.
iteration 667 took 40 ns.
iteration 668 took 39 ns.
iteration 669 took 39 ns.
iteration 670 took 40 ns.
iteration 671 took 42 ns.
iteration 672 took 40 ns.
iteration 673 took 52 ns.
iteration 674 took 43 ns.
iteration 675 took 40 ns.
iteration 676 took 40 ns.
iteration 677 took 49 ns.
iteration 678 took 48 ns.
iteration 679 took 42 ns.
iteration 680 took 42 ns.
iteration 681 took 35 ns.
iteration 682 took 42 ns.
iteration 683 took 41 ns.
iteration 684 took 43 ns.
iteration 685 took 47 ns.
iteration 686 took 41 ns.
iteration 687 took 42 ns.
iteration 688 took 41 ns.
iteration 689 took 42 ns.
iteration 690 took 40 ns.
iteration 691 took 43 ns.
iteration 692 took 43 ns.
iteration 693 took 37 ns.
iteration 694 took 37 ns.
iteration 695 took 40 ns.
iteration 696 took 42 ns.
iteration 697 took 41 ns.
iteration 698 took 40 ns.
iteration 699 took 42 ns.
iteration 700 took 41 ns.
iteration 701 took 81 ns.
iteration 702 took 40 ns.
iteration 703 took 42 ns.
iteration 704 took 41 ns.
iteration 705 took 78 ns.
iteration 706 took 43 ns.
iteration 707 took 44 ns.
iteration 708 took 43 ns.
iteration 709 took 39 ns.
iteration 710 took 41 ns.
iteration 711 took 42 ns.
iteration 712 took 39 ns.
iteration 713 took 42 ns.
iteration 714 took 41 ns.
iteration 715 took 43 ns.
iteration 716 took 41 ns.
iteration 717 took 40 ns.
iteration 718 took 41 ns.
iteration 719 took 43 ns.
iteration 720 took 43 ns.
iteration 721 took 42 ns.
iteration 722 took 45 ns.
iteration 723 took 40 ns.
iteration 724 took 39 ns.
iteration 725 took 45 ns.
iteration 726 took 42 ns.
iteration 727 took 44 ns.
iteration 728 took 42 ns.
iteration 729 took 43 ns.
iteration 730 took 44 ns.
iteration 731 took 42 ns.
iteration 732 took 44 ns.
iteration 733 took 42 ns.
iteration 734 took 44 ns.
iteration 735 took 44 ns.
iteration 736 took 42 ns.
iteration 737 took 45 ns.
iteration 738 took 44 ns.
iteration 739 took 45 ns.
iteration 740 took 40 ns.
iteration 741 took 47 ns.
iteration 742 took 41 ns.
iteration 743 took 38 ns.
iteration 744 took 39 ns.
iteration 745 took 40 ns.
iteration 746 took 38 ns.
iteration 747 took 41 ns.
iteration 748 took 38 ns.
iteration 749 took 40 ns.
iteration 750 took 41 ns.
iteration 751 took 36 ns.
iteration 752 took 39 ns.
iteration 753 took 41 ns.
iteration 754 took 41 ns.
iteration 755 took 42 ns.
iteration 756 took 42 ns.
iteration 757 took 43 ns.
iteration 758 took 39 ns.
iteration 759 took 41 ns.
iteration 760 took 41 ns.
iteration 761 took 46 ns.
iteration 762 took 41 ns.
iteration 763 took 41 ns.
iteration 764 took 42 ns.
iteration 765 took 43 ns.
iteration 766 took 39 ns.
iteration 767 took 39 ns.
iteration 768 took 43 ns.
iteration 769 took 41 ns.
iteration 770 took 44 ns.
iteration 771 took 43 ns.
iteration 772 took 46 ns.
iteration 773 took 43 ns.
iteration 774 took 46 ns.
iteration 775 took 45 ns.
iteration 776 took 43 ns.
iteration 777 took 41 ns.
iteration 778 took 40 ns.
iteration 779 took 44 ns.
iteration 780 took 41 ns.
iteration 781 took 44 ns.
iteration 782 took 44 ns.
iteration 783 took 49 ns.
iteration 784 took 41 ns.
iteration 785 took 40 ns.
iteration 786 took 37 ns.
iteration 787 took 36 ns.
iteration 788 took 40 ns.
iteration 789 took 38 ns.
iteration 790 took 38 ns.
iteration 791 took 40 ns.
iteration 792 took 38 ns.
iteration 793 took 36 ns.
iteration 794 took 45 ns.
iteration 795 took 41 ns.
iteration 796 took 41 ns.
iteration 797 took 38 ns.
iteration 798 took 38 ns.
iteration 799 took 39 ns.
iteration 800 took 41 ns.
iteration 801 took 39 ns.
iteration 802 took 42 ns.
iteration 803 took 32 ns.
iteration 804 took 39 ns.
iteration 805 took 36 ns.
iteration 806 took 38 ns.
iteration 807 took 38 ns.
iteration 808 took 43 ns.
iteration 809 took 37 ns.
iteration 810 took 40 ns.
iteration 811 took 39 ns.
iteration 812 took 37 ns.
iteration 813 took 37 ns.
iteration 814 took 42 ns.
iteration 815 took 40 ns.
iteration 816 took 42 ns.
iteration 817 took 48 ns.
iteration 818 took 39 ns.
iteration 819 took 39 ns.
iteration 820 took 39 ns.
iteration 821 took 39 ns.
iteration 822 took 42 ns.
iteration 823 took 40 ns.
iteration 824 took 42 ns.
iteration 825 took 37 ns.
iteration 826 took 48 ns.
iteration 827 took 51 ns.
iteration 828 took 65 ns.
iteration 829 took 42 ns.
iteration 830 took 41 ns.
iteration 831 took 61 ns.
iteration 832 took 51 ns.
iteration 833 took 74 ns.
iteration 834 took 42 ns.
iteration 835 took 44 ns.
iteration 836 took 38 ns.
iteration 837 took 39 ns.
iteration 838 took 43 ns.
iteration 839 took 45 ns.
iteration 840 took 41 ns.
iteration 841 took 40 ns.
iteration 842 took 42 ns.
iteration 843 took 43 ns.
iteration 844 took 43 ns.
iteration 845 took 44 ns.
iteration 846 took 40 ns.
iteration 847 took 41 ns.
iteration 848 took 53 ns.
iteration 849 took 50 ns.
iteration 850 took 45 ns.
iteration 851 took 41 ns.
iteration 852 took 42 ns.
iteration 853 took 47 ns.
iteration 854 took 42 ns.
iteration 855 took 42 ns.
iteration 856 took 43 ns.
iteration 857 took 44 ns.
iteration 858 took 41 ns.
iteration 859 took 43 ns.
iteration 860 took 41 ns.
iteration 861 took 48 ns.
iteration 862 took 41 ns.
iteration 863 took 35 ns.
iteration 864 took 42 ns.
iteration 865 took 44 ns.
iteration 866 took 42 ns.
iteration 867 took 43 ns.
iteration 868 took 44 ns.
iteration 869 took 48 ns.
iteration 870 took 59 ns.
iteration 871 took 45 ns.
iteration 872 took 37 ns.
iteration 873 took 41 ns.
iteration 874 took 43 ns.
iteration 875 took 38 ns.
iteration 876 took 39 ns.
iteration 877 took 43 ns.
iteration 878 took 38 ns.
iteration 879 took 48 ns.
iteration 880 took 40 ns.
iteration 881 took 64 ns.
iteration 882 took 39 ns.
iteration 883 took 42 ns.
iteration 884 took 46 ns.
iteration 885 took 78 ns.
iteration 886 took 76 ns.
iteration 887 took 42 ns.
iteration 888 took 44 ns.
iteration 889 took 42 ns.
iteration 890 took 76 ns.
iteration 891 took 42 ns.
iteration 892 took 42 ns.
iteration 893 took 42 ns.
iteration 894 took 46 ns.
iteration 895 took 87 ns.
iteration 896 took 44 ns.
iteration 897 took 43 ns.
iteration 898 took 38 ns.
iteration 899 took 41 ns.
iteration 900 took 41 ns.
iteration 901 took 36 ns.
iteration 902 took 43 ns.
iteration 903 took 40 ns.
iteration 904 took 41 ns.
iteration 905 took 41 ns.
iteration 906 took 38 ns.
iteration 907 took 40 ns.
iteration 908 took 43 ns.
iteration 909 took 44 ns.
iteration 910 took 38 ns.
iteration 911 took 44 ns.
iteration 912 took 35 ns.
iteration 913 took 79 ns.
iteration 914 took 41 ns.
iteration 915 took 73 ns.
iteration 916 took 42 ns.
iteration 917 took 78 ns.
iteration 918 took 39 ns.
iteration 919 took 40 ns.
iteration 920 took 40 ns.
iteration 921 took 41 ns.
iteration 922 took 79 ns.
iteration 923 took 40 ns.
iteration 924 took 40 ns.
iteration 925 took 39 ns.
iteration 926 took 41 ns.
iteration 927 took 42 ns.
iteration 928 took 40 ns.
iteration 929 took 58 ns.
iteration 930 took 45 ns.
iteration 931 took 40 ns.
iteration 932 took 43 ns.
iteration 933 took 77 ns.
iteration 934 took 40 ns.
iteration 935 took 46 ns.
iteration 936 took 48 ns.
iteration 937 took 41 ns.
iteration 938 took 36 ns.
iteration 939 took 39 ns.
iteration 940 took 41 ns.
iteration 941 took 44 ns.
iteration 942 took 42 ns.
iteration 943 took 40 ns.
iteration 944 took 46 ns.
iteration 945 took 40 ns.
iteration 946 took 43 ns.
iteration 947 took 76 ns.
iteration 948 took 46 ns.
iteration 949 took 41 ns.
iteration 950 took 41 ns.
iteration 951 took 43 ns.
iteration 952 took 43 ns.
iteration 953 took 51 ns.
iteration 954 took 46 ns.
iteration 955 took 38 ns.
iteration 956 took 41 ns.
iteration 957 took 43 ns.
iteration 958 took 41 ns.
iteration 959 took 40 ns.
iteration 960 took 41 ns.
iteration 961 took 41 ns.
iteration 962 took 46 ns.
iteration 963 took 44 ns.
iteration 964 took 40 ns.
iteration 965 took 42 ns.
iteration 966 took 42 ns.
iteration 967 took 32 ns.
iteration 968 took 42 ns.
iteration 969 took 52 ns.
iteration 970 took 55 ns.
iteration 971 took 39 ns.
iteration 972 took 39 ns.
iteration 973 took 51 ns.
iteration 974 took 39 ns.
iteration 975 took 41 ns.
iteration 976 took 42 ns.
iteration 977 took 43 ns.
iteration 978 took 49 ns.
iteration 979 took 42 ns.
iteration 980 took 37 ns.
iteration 981 took 42 ns.
iteration 982 took 41 ns.
iteration 983 took 41 ns.
iteration 984 took 41 ns.
iteration 985 took 45 ns.
iteration 986 took 42 ns.
iteration 987 took 39 ns.
iteration 988 took 41 ns.
iteration 989 took 39 ns.
iteration 990 took 42 ns.
iteration 991 took 47 ns.
iteration 992 took 39 ns.
iteration 993 took 40 ns.
iteration 994 took 42 ns.
iteration 995 took 46 ns.
iteration 996 took 43 ns.
iteration 997 took 43 ns.
iteration 998 took 40 ns.
iteration 999 took 46 ns.
```

## Running in Windows

When run on windows, the response times are quite different.

It was run in release mode with Maximize Speed (/O2).


```
total=49995000
iteration 0 took 2389ns
total=49995000
iteration 1 took 2390ns
total=49995000
iteration 2 took 3072ns
total=49995000
iteration 3 took 2730ns
total=49995000
iteration 4 took 3413ns
total=49995000
iteration 5 took 2731ns
total=49995000
iteration 6 took 2730ns
total=49995000
iteration 7 took 2731ns
total=49995000
iteration 8 took 3414ns
total=49995000
iteration 9 took 3072ns
total=49995000
iteration 10 took 2048ns
total=49995000
iteration 11 took 2048ns
total=49995000
iteration 12 took 2048ns
total=49995000
iteration 13 took 2730ns
total=49995000
iteration 14 took 3755ns
total=49995000
iteration 15 took 2389ns
total=49995000
iteration 16 took 3072ns
total=49995000
iteration 17 took 2731ns
total=49995000
iteration 18 took 3414ns
total=49995000
iteration 19 took 4096ns
total=49995000
iteration 20 took 2731ns
total=49995000
iteration 21 took 2390ns
total=49995000
iteration 22 took 2390ns
total=49995000
iteration 23 took 2731ns
total=49995000
iteration 24 took 3755ns
total=49995000
iteration 25 took 2730ns
total=49995000
iteration 26 took 3072ns
total=49995000
iteration 27 took 3072ns
total=49995000
iteration 28 took 3072ns
total=49995000
iteration 29 took 2731ns
total=49995000
iteration 30 took 3072ns
total=49995000
iteration 31 took 3072ns
total=49995000
iteration 32 took 2731ns
total=49995000
iteration 33 took 2048ns
total=49995000
iteration 34 took 2730ns
total=49995000
iteration 35 took 2389ns
total=49995000
iteration 36 took 3755ns
total=49995000
iteration 37 took 3072ns
total=49995000
iteration 38 took 2731ns
total=49995000
iteration 39 took 2390ns
total=49995000
iteration 40 took 2730ns
total=49995000
iteration 41 took 3072ns
total=49995000
iteration 42 took 2390ns
total=49995000
iteration 43 took 3413ns
total=49995000
iteration 44 took 2390ns
total=49995000
iteration 45 took 3413ns
total=49995000
iteration 46 took 2730ns
total=49995000
iteration 47 took 2390ns
total=49995000
iteration 48 took 3755ns
total=49995000
iteration 49 took 2731ns
total=49995000
iteration 50 took 2730ns
total=49995000
iteration 51 took 3072ns
total=49995000
iteration 52 took 3072ns
total=49995000
iteration 53 took 2389ns
total=49995000
iteration 54 took 2731ns
total=49995000
iteration 55 took 3072ns
total=49995000
iteration 56 took 3072ns
total=49995000
iteration 57 took 2389ns
total=49995000
iteration 58 took 2390ns
total=49995000
iteration 59 took 3755ns
total=49995000
iteration 60 took 3072ns
total=49995000
iteration 61 took 3413ns
total=49995000
iteration 62 took 3072ns
total=49995000
iteration 63 took 3414ns
total=49995000
iteration 64 took 3413ns
total=49995000
iteration 65 took 3755ns
total=49995000
iteration 66 took 2390ns
total=49995000
iteration 67 took 3072ns
total=49995000
iteration 68 took 3754ns
total=49995000
iteration 69 took 3072ns
total=49995000
iteration 70 took 3072ns
total=49995000
iteration 71 took 3754ns
total=49995000
iteration 72 took 3072ns
total=49995000
iteration 73 took 3072ns
total=49995000
iteration 74 took 2731ns
total=49995000
iteration 75 took 3072ns
total=49995000
iteration 76 took 3072ns
total=49995000
iteration 77 took 3755ns
total=49995000
iteration 78 took 3072ns
total=49995000
iteration 79 took 2389ns
total=49995000
iteration 80 took 3755ns
total=49995000
iteration 81 took 3072ns
total=49995000
iteration 82 took 3414ns
total=49995000
iteration 83 took 3072ns
total=49995000
iteration 84 took 2731ns
total=49995000
iteration 85 took 3072ns
total=49995000
iteration 86 took 2048ns
total=49995000
iteration 87 took 2389ns
total=49995000
iteration 88 took 2731ns
total=49995000
iteration 89 took 3072ns
total=49995000
iteration 90 took 3072ns
total=49995000
iteration 91 took 3072ns
total=49995000
iteration 92 took 3413ns
total=49995000
iteration 93 took 2731ns
total=49995000
iteration 94 took 3413ns
total=49995000
iteration 95 took 3414ns
total=49995000
iteration 96 took 3072ns
total=49995000
iteration 97 took 3414ns
total=49995000
iteration 98 took 2048ns
total=49995000
iteration 99 took 3072ns
total=49995000
iteration 100 took 2731ns
total=49995000
iteration 101 took 3072ns
total=49995000
iteration 102 took 3413ns
total=49995000
iteration 103 took 2390ns
total=49995000
iteration 104 took 3072ns
total=49995000
iteration 105 took 3072ns
total=49995000
iteration 106 took 3755ns
total=49995000
iteration 107 took 3414ns
total=49995000
iteration 108 took 3755ns
total=49995000
iteration 109 took 2048ns
total=49995000
iteration 110 took 2389ns
total=49995000
iteration 111 took 2731ns
total=49995000
iteration 112 took 3072ns
total=49995000
iteration 113 took 3072ns
total=49995000
iteration 114 took 3072ns
total=49995000
iteration 115 took 3072ns
total=49995000
iteration 116 took 2389ns
total=49995000
iteration 117 took 3072ns
total=49995000
iteration 118 took 3072ns
total=49995000
iteration 119 took 3072ns
total=49995000
iteration 120 took 2390ns
total=49995000
iteration 121 took 2389ns
total=49995000
iteration 122 took 3414ns
total=49995000
iteration 123 took 3413ns
total=49995000
iteration 124 took 3072ns
total=49995000
iteration 125 took 2730ns
total=49995000
iteration 126 took 2731ns
total=49995000
iteration 127 took 3755ns
total=49995000
iteration 128 took 3072ns
total=49995000
iteration 129 took 3072ns
total=49995000
iteration 130 took 2731ns
total=49995000
iteration 131 took 3413ns
total=49995000
iteration 132 took 2730ns
total=49995000
iteration 133 took 2731ns
total=49995000
iteration 134 took 4096ns
total=49995000
iteration 135 took 2389ns
total=49995000
iteration 136 took 3413ns
total=49995000
iteration 137 took 3072ns
total=49995000
iteration 138 took 3755ns
total=49995000
iteration 139 took 3754ns
total=49995000
iteration 140 took 2730ns
total=49995000
iteration 141 took 3072ns
total=49995000
iteration 142 took 2389ns
total=49995000
iteration 143 took 3413ns
total=49995000
iteration 144 took 2731ns
total=49995000
iteration 145 took 3413ns
total=49995000
iteration 146 took 3754ns
total=49995000
iteration 147 took 3072ns
total=49995000
iteration 148 took 3072ns
total=49995000
iteration 149 took 3414ns
total=49995000
iteration 150 took 3072ns
total=49995000
iteration 151 took 3755ns
total=49995000
iteration 152 took 3072ns
total=49995000
iteration 153 took 2389ns
total=49995000
iteration 154 took 3072ns
total=49995000
iteration 155 took 2731ns
total=49995000
iteration 156 took 2731ns
total=49995000
iteration 157 took 3072ns
total=49995000
iteration 158 took 3754ns
total=49995000
iteration 159 took 3755ns
total=49995000
iteration 160 took 3072ns
total=49995000
iteration 161 took 3072ns
total=49995000
iteration 162 took 3755ns
total=49995000
iteration 163 took 2731ns
total=49995000
iteration 164 took 2730ns
total=49995000
iteration 165 took 3072ns
total=49995000
iteration 166 took 3072ns
total=49995000
iteration 167 took 3072ns
total=49995000
iteration 168 took 3414ns
total=49995000
iteration 169 took 2390ns
total=49995000
iteration 170 took 3072ns
total=49995000
iteration 171 took 3072ns
total=49995000
iteration 172 took 3413ns
total=49995000
iteration 173 took 3755ns
total=49995000
iteration 174 took 3413ns
total=49995000
iteration 175 took 3414ns
total=49995000
iteration 176 took 3414ns
total=49995000
iteration 177 took 3072ns
total=49995000
iteration 178 took 3072ns
total=49995000
iteration 179 took 3072ns
total=49995000
iteration 180 took 3072ns
total=49995000
iteration 181 took 3072ns
total=49995000
iteration 182 took 3072ns
total=49995000
iteration 183 took 3072ns
total=49995000
iteration 184 took 3072ns
total=49995000
iteration 185 took 2730ns
total=49995000
iteration 186 took 3072ns
total=49995000
iteration 187 took 2389ns
total=49995000
iteration 188 took 3072ns
total=49995000
iteration 189 took 3072ns
total=49995000
iteration 190 took 3413ns
total=49995000
iteration 191 took 3413ns
total=49995000
iteration 192 took 3414ns
total=49995000
iteration 193 took 2730ns
total=49995000
iteration 194 took 3413ns
total=49995000
iteration 195 took 3072ns
total=49995000
iteration 196 took 3414ns
total=49995000
iteration 197 took 2731ns
total=49995000
iteration 198 took 3072ns
total=49995000
iteration 199 took 3072ns
total=49995000
iteration 200 took 3072ns
total=49995000
iteration 201 took 3072ns
total=49995000
iteration 202 took 2048ns
total=49995000
iteration 203 took 2389ns
total=49995000
iteration 204 took 3072ns
total=49995000
iteration 205 took 2731ns
total=49995000
iteration 206 took 2731ns
total=49995000
iteration 207 took 3072ns
total=49995000
iteration 208 took 2731ns
total=49995000
iteration 209 took 2731ns
total=49995000
iteration 210 took 3413ns
total=49995000
iteration 211 took 3072ns
total=49995000
iteration 212 took 2731ns
total=49995000
iteration 213 took 3072ns
total=49995000
iteration 214 took 3072ns
total=49995000
iteration 215 took 3414ns
total=49995000
iteration 216 took 2731ns
total=49995000
iteration 217 took 2389ns
total=49995000
iteration 218 took 2731ns
total=49995000
iteration 219 took 2389ns
total=49995000
iteration 220 took 2389ns
total=49995000
iteration 221 took 3754ns
total=49995000
iteration 222 took 2731ns
total=49995000
iteration 223 took 2390ns
total=49995000
iteration 224 took 3755ns
total=49995000
iteration 225 took 2730ns
total=49995000
iteration 226 took 2731ns
total=49995000
iteration 227 took 2390ns
total=49995000
iteration 228 took 2730ns
total=49995000
iteration 229 took 2731ns
total=49995000
iteration 230 took 3072ns
total=49995000
iteration 231 took 3072ns
total=49995000
iteration 232 took 3755ns
total=49995000
iteration 233 took 3072ns
total=49995000
iteration 234 took 3072ns
total=49995000
iteration 235 took 3072ns
total=49995000
iteration 236 took 3072ns
total=49995000
iteration 237 took 3072ns
total=49995000
iteration 238 took 2390ns
total=49995000
iteration 239 took 3072ns
total=49995000
iteration 240 took 3413ns
total=49995000
iteration 241 took 2389ns
total=49995000
iteration 242 took 3072ns
total=49995000
iteration 243 took 2731ns
total=49995000
iteration 244 took 3414ns
total=49995000
iteration 245 took 2389ns
total=49995000
iteration 246 took 2389ns
total=49995000
iteration 247 took 2731ns
total=49995000
iteration 248 took 3072ns
total=49995000
iteration 249 took 3072ns
total=49995000
iteration 250 took 3072ns
total=49995000
iteration 251 took 3755ns
total=49995000
iteration 252 took 2390ns
total=49995000
iteration 253 took 3072ns
total=49995000
iteration 254 took 3413ns
total=49995000
iteration 255 took 3413ns
total=49995000
iteration 256 took 3072ns
total=49995000
iteration 257 took 3413ns
total=49995000
iteration 258 took 2731ns
total=49995000
iteration 259 took 3413ns
total=49995000
iteration 260 took 3072ns
total=49995000
iteration 261 took 3072ns
total=49995000
iteration 262 took 3072ns
total=49995000
iteration 263 took 2390ns
total=49995000
iteration 264 took 3072ns
total=49995000
iteration 265 took 2731ns
total=49995000
iteration 266 took 3413ns
total=49995000
iteration 267 took 3072ns
total=49995000
iteration 268 took 3072ns
total=49995000
iteration 269 took 2730ns
total=49995000
iteration 270 took 2731ns
total=49995000
iteration 271 took 3072ns
total=49995000
iteration 272 took 3072ns
total=49995000
iteration 273 took 3414ns
total=49995000
iteration 274 took 2048ns
total=49995000
iteration 275 took 2730ns
total=49995000
iteration 276 took 2731ns
total=49995000
iteration 277 took 2389ns
total=49995000
iteration 278 took 2389ns
total=49995000
iteration 279 took 2731ns
total=49995000
iteration 280 took 3072ns
total=49995000
iteration 281 took 3413ns
total=49995000
iteration 282 took 3413ns
total=49995000
iteration 283 took 2731ns
total=49995000
iteration 284 took 3413ns
total=49995000
iteration 285 took 3072ns
total=49995000
iteration 286 took 3072ns
total=49995000
iteration 287 took 2390ns
total=49995000
iteration 288 took 3413ns
total=49995000
iteration 289 took 2731ns
total=49995000
iteration 290 took 3072ns
total=49995000
iteration 291 took 2731ns
total=49995000
iteration 292 took 2731ns
total=49995000
iteration 293 took 3072ns
total=49995000
iteration 294 took 2389ns
total=49995000
iteration 295 took 2731ns
total=49995000
iteration 296 took 3413ns
total=49995000
iteration 297 took 2730ns
total=49995000
iteration 298 took 2389ns
total=49995000
iteration 299 took 3413ns
total=49995000
iteration 300 took 2731ns
total=49995000
iteration 301 took 2730ns
total=49995000
iteration 302 took 3755ns
total=49995000
iteration 303 took 3413ns
total=49995000
iteration 304 took 2730ns
total=49995000
iteration 305 took 2730ns
total=49995000
iteration 306 took 3413ns
total=49995000
iteration 307 took 3072ns
total=49995000
iteration 308 took 4096ns
total=49995000
iteration 309 took 2390ns
total=49995000
iteration 310 took 3413ns
total=49995000
iteration 311 took 2389ns
total=49995000
iteration 312 took 3072ns
total=49995000
iteration 313 took 2731ns
total=49995000
iteration 314 took 2389ns
total=49995000
iteration 315 took 3072ns
total=49995000
iteration 316 took 2731ns
total=49995000
iteration 317 took 3072ns
total=49995000
iteration 318 took 2731ns
total=49995000
iteration 319 took 3071ns
total=49995000
iteration 320 took 2730ns
total=49995000
iteration 321 took 2730ns
total=49995000
iteration 322 took 2389ns
total=49995000
iteration 323 took 2389ns
total=49995000
iteration 324 took 3072ns
total=49995000
iteration 325 took 3072ns
total=49995000
iteration 326 took 2731ns
total=49995000
iteration 327 took 3072ns
total=49995000
iteration 328 took 3413ns
total=49995000
iteration 329 took 2731ns
total=49995000
iteration 330 took 3413ns
total=49995000
iteration 331 took 3413ns
total=49995000
iteration 332 took 3413ns
total=49995000
iteration 333 took 3072ns
total=49995000
iteration 334 took 3072ns
total=49995000
iteration 335 took 3072ns
total=49995000
iteration 336 took 3072ns
total=49995000
iteration 337 took 2389ns
total=49995000
iteration 338 took 2389ns
total=49995000
iteration 339 took 3072ns
total=49995000
iteration 340 took 3072ns
total=49995000
iteration 341 took 3072ns
total=49995000
iteration 342 took 2389ns
total=49995000
iteration 343 took 3072ns
total=49995000
iteration 344 took 3072ns
total=49995000
iteration 345 took 2048ns
total=49995000
iteration 346 took 3072ns
total=49995000
iteration 347 took 2731ns
total=49995000
iteration 348 took 3072ns
total=49995000
iteration 349 took 3072ns
total=49995000
iteration 350 took 3413ns
total=49995000
iteration 351 took 2730ns
total=49995000
iteration 352 took 3072ns
total=49995000
iteration 353 took 3072ns
total=49995000
iteration 354 took 3413ns
total=49995000
iteration 355 took 3413ns
total=49995000
iteration 356 took 2730ns
total=49995000
iteration 357 took 3072ns
total=49995000
iteration 358 took 3072ns
total=49995000
iteration 359 took 2731ns
total=49995000
iteration 360 took 3072ns
total=49995000
iteration 361 took 2048ns
total=49995000
iteration 362 took 3072ns
total=49995000
iteration 363 took 3072ns
total=49995000
iteration 364 took 2389ns
total=49995000
iteration 365 took 2389ns
total=49995000
iteration 366 took 3413ns
total=49995000
iteration 367 took 3072ns
total=49995000
iteration 368 took 3755ns
total=49995000
iteration 369 took 2730ns
total=49995000
iteration 370 took 3413ns
total=49995000
iteration 371 took 2731ns
total=49995000
iteration 372 took 2730ns
total=49995000
iteration 373 took 2730ns
total=49995000
iteration 374 took 3072ns
total=49995000
iteration 375 took 2389ns
total=49995000
iteration 376 took 2389ns
total=49995000
iteration 377 took 3413ns
total=49995000
iteration 378 took 2730ns
total=49995000
iteration 379 took 3414ns
total=49995000
iteration 380 took 3414ns
total=49995000
iteration 381 took 3072ns
total=49995000
iteration 382 took 2731ns
total=49995000
iteration 383 took 2389ns
total=49995000
iteration 384 took 2730ns
total=49995000
iteration 385 took 3413ns
total=49995000
iteration 386 took 3072ns
total=49995000
iteration 387 took 2389ns
total=49995000
iteration 388 took 3413ns
total=49995000
iteration 389 took 2730ns
total=49995000
iteration 390 took 2731ns
total=49995000
iteration 391 took 3072ns
total=49995000
iteration 392 took 3413ns
total=49995000
iteration 393 took 3072ns
total=49995000
iteration 394 took 3072ns
total=49995000
iteration 395 took 2389ns
total=49995000
iteration 396 took 3072ns
total=49995000
iteration 397 took 3072ns
total=49995000
iteration 398 took 2731ns
total=49995000
iteration 399 took 3072ns
total=49995000
iteration 400 took 2731ns
total=49995000
iteration 401 took 2730ns
total=49995000
iteration 402 took 3072ns
total=49995000
iteration 403 took 2731ns
total=49995000
iteration 404 took 2731ns
total=49995000
iteration 405 took 2048ns
total=49995000
iteration 406 took 3072ns
total=49995000
iteration 407 took 2389ns
total=49995000
iteration 408 took 2390ns
total=49995000
iteration 409 took 2731ns
total=49995000
iteration 410 took 2389ns
total=49995000
iteration 411 took 2730ns
total=49995000
iteration 412 took 2390ns
total=49995000
iteration 413 took 2731ns
total=49995000
iteration 414 took 3072ns
total=49995000
iteration 415 took 2390ns
total=49995000
iteration 416 took 3072ns
total=49995000
iteration 417 took 2389ns
total=49995000
iteration 418 took 3072ns
total=49995000
iteration 419 took 2731ns
total=49995000
iteration 420 took 3413ns
total=49995000
iteration 421 took 2731ns
total=49995000
iteration 422 took 2389ns
total=49995000
iteration 423 took 3072ns
total=49995000
iteration 424 took 3072ns
total=49995000
iteration 425 took 3072ns
total=49995000
iteration 426 took 2730ns
total=49995000
iteration 427 took 3072ns
total=49995000
iteration 428 took 3414ns
total=49995000
iteration 429 took 3072ns
total=49995000
iteration 430 took 2731ns
total=49995000
iteration 431 took 2731ns
total=49995000
iteration 432 took 2389ns
total=49995000
iteration 433 took 2731ns
total=49995000
iteration 434 took 2731ns
total=49995000
iteration 435 took 2731ns
total=49995000
iteration 436 took 2389ns
total=49995000
iteration 437 took 3072ns
total=49995000
iteration 438 took 3414ns
total=49995000
iteration 439 took 4096ns
total=49995000
iteration 440 took 3072ns
total=49995000
iteration 441 took 2731ns
total=49995000
iteration 442 took 2731ns
total=49995000
iteration 443 took 2731ns
total=49995000
iteration 444 took 3072ns
total=49995000
iteration 445 took 2731ns
total=49995000
iteration 446 took 3072ns
total=49995000
iteration 447 took 2730ns
total=49995000
iteration 448 took 3414ns
total=49995000
iteration 449 took 2731ns
total=49995000
iteration 450 took 2048ns
total=49995000
iteration 451 took 2048ns
total=49995000
iteration 452 took 2730ns
total=49995000
iteration 453 took 2048ns
total=49995000
iteration 454 took 2048ns
total=49995000
iteration 455 took 2730ns
total=49995000
iteration 456 took 2731ns
total=49995000
iteration 457 took 3754ns
total=49995000
iteration 458 took 3413ns
total=49995000
iteration 459 took 2731ns
total=49995000
iteration 460 took 2731ns
total=49995000
iteration 461 took 3072ns
total=49995000
iteration 462 took 2731ns
total=49995000
iteration 463 took 2389ns
total=49995000
iteration 464 took 2389ns
total=49995000
iteration 465 took 3072ns
total=49995000
iteration 466 took 2731ns
total=49995000
iteration 467 took 2390ns
total=49995000
iteration 468 took 3072ns
total=49995000
iteration 469 took 2731ns
total=49995000
iteration 470 took 2731ns
total=49995000
iteration 471 took 2730ns
total=49995000
iteration 472 took 2731ns
total=49995000
iteration 473 took 2389ns
total=49995000
iteration 474 took 2731ns
total=49995000
iteration 475 took 3413ns
total=49995000
iteration 476 took 2731ns
total=49995000
iteration 477 took 2048ns
total=49995000
iteration 478 took 2048ns
total=49995000
iteration 479 took 2048ns
total=49995000
iteration 480 took 2048ns
total=49995000
iteration 481 took 2048ns
total=49995000
iteration 482 took 2389ns
total=49995000
iteration 483 took 2048ns
total=49995000
iteration 484 took 2048ns
total=49995000
iteration 485 took 2048ns
total=49995000
iteration 486 took 2048ns
total=49995000
iteration 487 took 2048ns
total=49995000
iteration 488 took 2048ns
total=49995000
iteration 489 took 2730ns
total=49995000
iteration 490 took 2731ns
total=49995000
iteration 491 took 2731ns
total=49995000
iteration 492 took 2048ns
total=49995000
iteration 493 took 2048ns
total=49995000
iteration 494 took 2048ns
total=49995000
iteration 495 took 2048ns
total=49995000
iteration 496 took 2048ns
total=49995000
iteration 497 took 2048ns
total=49995000
iteration 498 took 2048ns
total=49995000
iteration 499 took 2048ns
total=49995000
iteration 500 took 2048ns
total=49995000
iteration 501 took 2048ns
total=49995000
iteration 502 took 2048ns
total=49995000
iteration 503 took 2389ns
total=49995000
iteration 504 took 2048ns
total=49995000
iteration 505 took 2389ns
total=49995000
iteration 506 took 2048ns
total=49995000
iteration 507 took 2048ns
total=49995000
iteration 508 took 2048ns
total=49995000
iteration 509 took 2048ns
total=49995000
iteration 510 took 2048ns
total=49995000
iteration 511 took 2048ns
total=49995000
iteration 512 took 2048ns
total=49995000
iteration 513 took 2048ns
total=49995000
iteration 514 took 2048ns
total=49995000
iteration 515 took 2048ns
total=49995000
iteration 516 took 2048ns
total=49995000
iteration 517 took 3413ns
total=49995000
iteration 518 took 2048ns
total=49995000
iteration 519 took 2048ns
total=49995000
iteration 520 took 2048ns
total=49995000
iteration 521 took 2048ns
total=49995000
iteration 522 took 2048ns
total=49995000
iteration 523 took 2048ns
total=49995000
iteration 524 took 2048ns
total=49995000
iteration 525 took 2048ns
total=49995000
iteration 526 took 2048ns
total=49995000
iteration 527 took 2048ns
total=49995000
iteration 528 took 2048ns
total=49995000
iteration 529 took 2048ns
total=49995000
iteration 530 took 2048ns
total=49995000
iteration 531 took 3414ns
total=49995000
iteration 532 took 2389ns
total=49995000
iteration 533 took 2048ns
total=49995000
iteration 534 took 2048ns
total=49995000
iteration 535 took 2048ns
total=49995000
iteration 536 took 2390ns
total=49995000
iteration 537 took 2048ns
total=49995000
iteration 538 took 2048ns
total=49995000
iteration 539 took 2048ns
total=49995000
iteration 540 took 2048ns
total=49995000
iteration 541 took 2048ns
total=49995000
iteration 542 took 2048ns
total=49995000
iteration 543 took 2048ns
total=49995000
iteration 544 took 2048ns
total=49995000
iteration 545 took 2048ns
total=49995000
iteration 546 took 2048ns
total=49995000
iteration 547 took 2048ns
total=49995000
iteration 548 took 2048ns
total=49995000
iteration 549 took 2048ns
total=49995000
iteration 550 took 2048ns
total=49995000
iteration 551 took 2048ns
total=49995000
iteration 552 took 2048ns
total=49995000
iteration 553 took 2048ns
total=49995000
iteration 554 took 2048ns
total=49995000
iteration 555 took 2048ns
total=49995000
iteration 556 took 2048ns
total=49995000
iteration 557 took 2048ns
total=49995000
iteration 558 took 2048ns
total=49995000
iteration 559 took 3072ns
total=49995000
iteration 560 took 3072ns
total=49995000
iteration 561 took 2730ns
total=49995000
iteration 562 took 3413ns
total=49995000
iteration 563 took 2048ns
total=49995000
iteration 564 took 2048ns
total=49995000
iteration 565 took 2048ns
total=49995000
iteration 566 took 2048ns
total=49995000
iteration 567 took 2048ns
total=49995000
iteration 568 took 2389ns
total=49995000
iteration 569 took 2048ns
total=49995000
iteration 570 took 2048ns
total=49995000
iteration 571 took 2048ns
total=49995000
iteration 572 took 3413ns
total=49995000
iteration 573 took 2731ns
total=49995000
iteration 574 took 2390ns
total=49995000
iteration 575 took 2731ns
total=49995000
iteration 576 took 2389ns
total=49995000
iteration 577 took 3414ns
total=49995000
iteration 578 took 2048ns
total=49995000
iteration 579 took 2048ns
total=49995000
iteration 580 took 2048ns
total=49995000
iteration 581 took 2048ns
total=49995000
iteration 582 took 2048ns
total=49995000
iteration 583 took 2048ns
total=49995000
iteration 584 took 2048ns
total=49995000
iteration 585 took 2389ns
total=49995000
iteration 586 took 2048ns
total=49995000
iteration 587 took 2048ns
total=49995000
iteration 588 took 2389ns
total=49995000
iteration 589 took 2048ns
total=49995000
iteration 590 took 2048ns
total=49995000
iteration 591 took 2048ns
total=49995000
iteration 592 took 2048ns
total=49995000
iteration 593 took 2048ns
total=49995000
iteration 594 took 2048ns
total=49995000
iteration 595 took 2048ns
total=49995000
iteration 596 took 2048ns
total=49995000
iteration 597 took 2048ns
total=49995000
iteration 598 took 2048ns
total=49995000
iteration 599 took 2048ns
total=49995000
iteration 600 took 2048ns
total=49995000
iteration 601 took 2048ns
total=49995000
iteration 602 took 2048ns
total=49995000
iteration 603 took 2730ns
total=49995000
iteration 604 took 3754ns
total=49995000
iteration 605 took 2048ns
total=49995000
iteration 606 took 2048ns
total=49995000
iteration 607 took 2048ns
total=49995000
iteration 608 took 2048ns
total=49995000
iteration 609 took 2048ns
total=49995000
iteration 610 took 2048ns
total=49995000
iteration 611 took 2048ns
total=49995000
iteration 612 took 2389ns
total=49995000
iteration 613 took 2048ns
total=49995000
iteration 614 took 2048ns
total=49995000
iteration 615 took 2048ns
total=49995000
iteration 616 took 2048ns
total=49995000
iteration 617 took 2048ns
total=49995000
iteration 618 took 2390ns
total=49995000
iteration 619 took 2389ns
total=49995000
iteration 620 took 2048ns
total=49995000
iteration 621 took 2048ns
total=49995000
iteration 622 took 2048ns
total=49995000
iteration 623 took 2048ns
total=49995000
iteration 624 took 2389ns
total=49995000
iteration 625 took 2390ns
total=49995000
iteration 626 took 2048ns
total=49995000
iteration 627 took 2048ns
total=49995000
iteration 628 took 2048ns
total=49995000
iteration 629 took 2048ns
total=49995000
iteration 630 took 2048ns
total=49995000
iteration 631 took 2048ns
total=49995000
iteration 632 took 2048ns
total=49995000
iteration 633 took 12629ns
total=49995000
iteration 634 took 3072ns
total=49995000
iteration 635 took 2048ns
total=49995000
iteration 636 took 2389ns
total=49995000
iteration 637 took 2048ns
total=49995000
iteration 638 took 3072ns
total=49995000
iteration 639 took 2048ns
total=49995000
iteration 640 took 2048ns
total=49995000
iteration 641 took 2048ns
total=49995000
iteration 642 took 2048ns
total=49995000
iteration 643 took 2048ns
total=49995000
iteration 644 took 2389ns
total=49995000
iteration 645 took 2389ns
total=49995000
iteration 646 took 2048ns
total=49995000
iteration 647 took 2730ns
total=49995000
iteration 648 took 3414ns
total=49995000
iteration 649 took 2048ns
total=49995000
iteration 650 took 2048ns
total=49995000
iteration 651 took 2048ns
total=49995000
iteration 652 took 2048ns
total=49995000
iteration 653 took 2048ns
total=49995000
iteration 654 took 2048ns
total=49995000
iteration 655 took 2048ns
total=49995000
iteration 656 took 2048ns
total=49995000
iteration 657 took 2048ns
total=49995000
iteration 658 took 2048ns
total=49995000
iteration 659 took 2048ns
total=49995000
iteration 660 took 2048ns
total=49995000
iteration 661 took 2048ns
total=49995000
iteration 662 took 2390ns
total=49995000
iteration 663 took 2730ns
total=49995000
iteration 664 took 2048ns
total=49995000
iteration 665 took 2048ns
total=49995000
iteration 666 took 2048ns
total=49995000
iteration 667 took 2048ns
total=49995000
iteration 668 took 2048ns
total=49995000
iteration 669 took 2389ns
total=49995000
iteration 670 took 2048ns
total=49995000
iteration 671 took 2390ns
total=49995000
iteration 672 took 2048ns
total=49995000
iteration 673 took 2048ns
total=49995000
iteration 674 took 2048ns
total=49995000
iteration 675 took 2048ns
total=49995000
iteration 676 took 2048ns
total=49995000
iteration 677 took 3072ns
total=49995000
iteration 678 took 2048ns
total=49995000
iteration 679 took 2048ns
total=49995000
iteration 680 took 2048ns
total=49995000
iteration 681 took 2048ns
total=49995000
iteration 682 took 2048ns
total=49995000
iteration 683 took 2048ns
total=49995000
iteration 684 took 2048ns
total=49995000
iteration 685 took 2048ns
total=49995000
iteration 686 took 2048ns
total=49995000
iteration 687 took 2048ns
total=49995000
iteration 688 took 2048ns
total=49995000
iteration 689 took 2390ns
total=49995000
iteration 690 took 2048ns
total=49995000
iteration 691 took 2389ns
total=49995000
iteration 692 took 2389ns
total=49995000
iteration 693 took 2048ns
total=49995000
iteration 694 took 2048ns
total=49995000
iteration 695 took 2390ns
total=49995000
iteration 696 took 2389ns
total=49995000
iteration 697 took 2389ns
total=49995000
iteration 698 took 2048ns
total=49995000
iteration 699 took 2048ns
total=49995000
iteration 700 took 2048ns
total=49995000
iteration 701 took 2048ns
total=49995000
iteration 702 took 2048ns
total=49995000
iteration 703 took 2048ns
total=49995000
iteration 704 took 2389ns
total=49995000
iteration 705 took 2389ns
total=49995000
iteration 706 took 2390ns
total=49995000
iteration 707 took 2048ns
total=49995000
iteration 708 took 2048ns
total=49995000
iteration 709 took 2389ns
total=49995000
iteration 710 took 2048ns
total=49995000
iteration 711 took 2389ns
total=49995000
iteration 712 took 2048ns
total=49995000
iteration 713 took 2048ns
total=49995000
iteration 714 took 2048ns
total=49995000
iteration 715 took 2048ns
total=49995000
iteration 716 took 2048ns
total=49995000
iteration 717 took 2048ns
total=49995000
iteration 718 took 2048ns
total=49995000
iteration 719 took 2048ns
total=49995000
iteration 720 took 2048ns
total=49995000
iteration 721 took 2048ns
total=49995000
iteration 722 took 2048ns
total=49995000
iteration 723 took 2048ns
total=49995000
iteration 724 took 2048ns
total=49995000
iteration 725 took 2048ns
total=49995000
iteration 726 took 2048ns
total=49995000
iteration 727 took 2048ns
total=49995000
iteration 728 took 2048ns
total=49995000
iteration 729 took 2389ns
total=49995000
iteration 730 took 2389ns
total=49995000
iteration 731 took 2389ns
total=49995000
iteration 732 took 2048ns
total=49995000
iteration 733 took 2048ns
total=49995000
iteration 734 took 2048ns
total=49995000
iteration 735 took 2048ns
total=49995000
iteration 736 took 2048ns
total=49995000
iteration 737 took 2048ns
total=49995000
iteration 738 took 2048ns
total=49995000
iteration 739 took 3072ns
total=49995000
iteration 740 took 2730ns
total=49995000
iteration 741 took 2731ns
total=49995000
iteration 742 took 2731ns
total=49995000
iteration 743 took 2048ns
total=49995000
iteration 744 took 2048ns
total=49995000
iteration 745 took 2048ns
total=49995000
iteration 746 took 2048ns
total=49995000
iteration 747 took 2048ns
total=49995000
iteration 748 took 2048ns
total=49995000
iteration 749 took 2390ns
total=49995000
iteration 750 took 2048ns
total=49995000
iteration 751 took 2048ns
total=49995000
iteration 752 took 2048ns
total=49995000
iteration 753 took 2048ns
total=49995000
iteration 754 took 2048ns
total=49995000
iteration 755 took 2048ns
total=49995000
iteration 756 took 2048ns
total=49995000
iteration 757 took 2048ns
total=49995000
iteration 758 took 2048ns
total=49995000
iteration 759 took 2048ns
total=49995000
iteration 760 took 2389ns
total=49995000
iteration 761 took 2048ns
total=49995000
iteration 762 took 2048ns
total=49995000
iteration 763 took 2048ns
total=49995000
iteration 764 took 2048ns
total=49995000
iteration 765 took 2048ns
total=49995000
iteration 766 took 2048ns
total=49995000
iteration 767 took 2048ns
total=49995000
iteration 768 took 2048ns
total=49995000
iteration 769 took 2048ns
total=49995000
iteration 770 took 2048ns
total=49995000
iteration 771 took 2389ns
total=49995000
iteration 772 took 2389ns
total=49995000
iteration 773 took 2389ns
total=49995000
iteration 774 took 2048ns
total=49995000
iteration 775 took 2048ns
total=49995000
iteration 776 took 2390ns
total=49995000
iteration 777 took 2390ns
total=49995000
iteration 778 took 2731ns
total=49995000
iteration 779 took 2390ns
total=49995000
iteration 780 took 2048ns
total=49995000
iteration 781 took 2389ns
total=49995000
iteration 782 took 2389ns
total=49995000
iteration 783 took 2389ns
total=49995000
iteration 784 took 2731ns
total=49995000
iteration 785 took 2389ns
total=49995000
iteration 786 took 2048ns
total=49995000
iteration 787 took 2389ns
total=49995000
iteration 788 took 3413ns
total=49995000
iteration 789 took 2731ns
total=49995000
iteration 790 took 3755ns
total=49995000
iteration 791 took 3414ns
total=49995000
iteration 792 took 2389ns
total=49995000
iteration 793 took 2389ns
total=49995000
iteration 794 took 2389ns
total=49995000
iteration 795 took 2389ns
total=49995000
iteration 796 took 2389ns
total=49995000
iteration 797 took 2389ns
total=49995000
iteration 798 took 2389ns
total=49995000
iteration 799 took 2390ns
total=49995000
iteration 800 took 2389ns
total=49995000
iteration 801 took 2390ns
total=49995000
iteration 802 took 3072ns
total=49995000
iteration 803 took 2389ns
total=49995000
iteration 804 took 2389ns
total=49995000
iteration 805 took 2390ns
total=49995000
iteration 806 took 15360ns
total=49995000
iteration 807 took 2389ns
total=49995000
iteration 808 took 2390ns
total=49995000
iteration 809 took 2389ns
total=49995000
iteration 810 took 2048ns
total=49995000
iteration 811 took 2390ns
total=49995000
iteration 812 took 2390ns
total=49995000
iteration 813 took 2389ns
total=49995000
iteration 814 took 2389ns
total=49995000
iteration 815 took 2390ns
total=49995000
iteration 816 took 2389ns
total=49995000
iteration 817 took 2389ns
total=49995000
iteration 818 took 2730ns
total=49995000
iteration 819 took 3072ns
total=49995000
iteration 820 took 2389ns
total=49995000
iteration 821 took 3413ns
total=49995000
iteration 822 took 3413ns
total=49995000
iteration 823 took 3072ns
total=49995000
iteration 824 took 3413ns
total=49995000
iteration 825 took 3072ns
total=49995000
iteration 826 took 3072ns
total=49995000
iteration 827 took 3413ns
total=49995000
iteration 828 took 3072ns
total=49995000
iteration 829 took 2048ns
total=49995000
iteration 830 took 2389ns
total=49995000
iteration 831 took 2390ns
total=49995000
iteration 832 took 2731ns
total=49995000
iteration 833 took 2389ns
total=49995000
iteration 834 took 2389ns
total=49995000
iteration 835 took 2389ns
total=49995000
iteration 836 took 3413ns
total=49995000
iteration 837 took 2389ns
total=49995000
iteration 838 took 2390ns
total=49995000
iteration 839 took 2731ns
total=49995000
iteration 840 took 3072ns
total=49995000
iteration 841 took 2389ns
total=49995000
iteration 842 took 2389ns
total=49995000
iteration 843 took 2390ns
total=49995000
iteration 844 took 3072ns
total=49995000
iteration 845 took 2389ns
total=49995000
iteration 846 took 2389ns
total=49995000
iteration 847 took 2389ns
total=49995000
iteration 848 took 3072ns
total=49995000
iteration 849 took 2389ns
total=49995000
iteration 850 took 2390ns
total=49995000
iteration 851 took 2389ns
total=49995000
iteration 852 took 3072ns
total=49995000
iteration 853 took 2389ns
total=49995000
iteration 854 took 2389ns
total=49995000
iteration 855 took 2390ns
total=49995000
iteration 856 took 3072ns
total=49995000
iteration 857 took 2389ns
total=49995000
iteration 858 took 2389ns
total=49995000
iteration 859 took 2390ns
total=49995000
iteration 860 took 2731ns
total=49995000
iteration 861 took 2389ns
total=49995000
iteration 862 took 2390ns
total=49995000
iteration 863 took 2390ns
total=49995000
iteration 864 took 2389ns
total=49995000
iteration 865 took 2390ns
total=49995000
iteration 866 took 2390ns
total=49995000
iteration 867 took 2389ns
total=49995000
iteration 868 took 2390ns
total=49995000
iteration 869 took 2389ns
total=49995000
iteration 870 took 2731ns
total=49995000
iteration 871 took 2731ns
total=49995000
iteration 872 took 2390ns
total=49995000
iteration 873 took 3072ns
total=49995000
iteration 874 took 2731ns
total=49995000
iteration 875 took 2730ns
total=49995000
iteration 876 took 2730ns
total=49995000
iteration 877 took 3072ns
total=49995000
iteration 878 took 2730ns
total=49995000
iteration 879 took 2731ns
total=49995000
iteration 880 took 2731ns
total=49995000
iteration 881 took 3072ns
total=49995000
iteration 882 took 2730ns
total=49995000
iteration 883 took 2731ns
total=49995000
iteration 884 took 2390ns
total=49995000
iteration 885 took 2731ns
total=49995000
iteration 886 took 2389ns
total=49995000
iteration 887 took 2390ns
total=49995000
iteration 888 took 2390ns
total=49995000
iteration 889 took 2730ns
total=49995000
iteration 890 took 2390ns
total=49995000
iteration 891 took 2390ns
total=49995000
iteration 892 took 2389ns
total=49995000
iteration 893 took 2389ns
total=49995000
iteration 894 took 2389ns
total=49995000
iteration 895 took 2390ns
total=49995000
iteration 896 took 2389ns
total=49995000
iteration 897 took 3072ns
total=49995000
iteration 898 took 2730ns
total=49995000
iteration 899 took 3413ns
total=49995000
iteration 900 took 3755ns
total=49995000
iteration 901 took 3414ns
total=49995000
iteration 902 took 3413ns
total=49995000
iteration 903 took 3072ns
total=49995000
iteration 904 took 2730ns
total=49995000
iteration 905 took 3414ns
total=49995000
iteration 906 took 3755ns
total=49995000
iteration 907 took 3413ns
total=49995000
iteration 908 took 3754ns
total=49995000
iteration 909 took 2731ns
total=49995000
iteration 910 took 3755ns
total=49995000
iteration 911 took 2389ns
total=49995000
iteration 912 took 2730ns
total=49995000
iteration 913 took 3413ns
total=49995000
iteration 914 took 3413ns
total=49995000
iteration 915 took 3755ns
total=49995000
iteration 916 took 3755ns
total=49995000
iteration 917 took 3072ns
total=49995000
iteration 918 took 3414ns
total=49995000
iteration 919 took 2731ns
total=49995000
iteration 920 took 3413ns
total=49995000
iteration 921 took 3754ns
total=49995000
iteration 922 took 3754ns
total=49995000
iteration 923 took 2048ns
total=49995000
iteration 924 took 3755ns
total=49995000
iteration 925 took 3754ns
total=49995000
iteration 926 took 3413ns
total=49995000
iteration 927 took 2389ns
total=49995000
iteration 928 took 2389ns
total=49995000
iteration 929 took 3072ns
total=49995000
iteration 930 took 2389ns
total=49995000
iteration 931 took 2389ns
total=49995000
iteration 932 took 2389ns
total=49995000
iteration 933 took 2731ns
total=49995000
iteration 934 took 2048ns
total=49995000
iteration 935 took 2389ns
total=49995000
iteration 936 took 2389ns
total=49995000
iteration 937 took 3072ns
total=49995000
iteration 938 took 2389ns
total=49995000
iteration 939 took 2390ns
total=49995000
iteration 940 took 2390ns
total=49995000
iteration 941 took 3072ns
total=49995000
iteration 942 took 2389ns
total=49995000
iteration 943 took 2389ns
total=49995000
iteration 944 took 2390ns
total=49995000
iteration 945 took 2730ns
total=49995000
iteration 946 took 2390ns
total=49995000
iteration 947 took 2731ns
total=49995000
iteration 948 took 3072ns
total=49995000
iteration 949 took 2390ns
total=49995000
iteration 950 took 3754ns
total=49995000
iteration 951 took 2390ns
total=49995000
iteration 952 took 2048ns
total=49995000
iteration 953 took 2731ns
total=49995000
iteration 954 took 2390ns
total=49995000
iteration 955 took 2389ns
total=49995000
iteration 956 took 2390ns
total=49995000
iteration 957 took 2390ns
total=49995000
iteration 958 took 2731ns
total=49995000
iteration 959 took 2389ns
total=49995000
iteration 960 took 2389ns
total=49995000
iteration 961 took 2048ns
total=49995000
iteration 962 took 3414ns
total=49995000
iteration 963 took 2389ns
total=49995000
iteration 964 took 2390ns
total=49995000
iteration 965 took 2390ns
total=49995000
iteration 966 took 2389ns
total=49995000
iteration 967 took 2731ns
total=49995000
iteration 968 took 2389ns
total=49995000
iteration 969 took 2389ns
total=49995000
iteration 970 took 2731ns
total=49995000
iteration 971 took 2390ns
total=49995000
iteration 972 took 2389ns
total=49995000
iteration 973 took 2389ns
total=49995000
iteration 974 took 2389ns
total=49995000
iteration 975 took 2048ns
total=49995000
iteration 976 took 2390ns
total=49995000
iteration 977 took 2390ns
total=49995000
iteration 978 took 2389ns
total=49995000
iteration 979 took 2389ns
total=49995000
iteration 980 took 2390ns
total=49995000
iteration 981 took 2389ns
total=49995000
iteration 982 took 2389ns
total=49995000
iteration 983 took 2731ns
total=49995000
iteration 984 took 2390ns
total=49995000
iteration 985 took 2390ns
total=49995000
iteration 986 took 2048ns
total=49995000
iteration 987 took 2730ns
total=49995000
iteration 988 took 2389ns
total=49995000
iteration 989 took 2389ns
total=49995000
iteration 990 took 2048ns
total=49995000
iteration 991 took 2389ns
total=49995000
iteration 992 took 2390ns
total=49995000
iteration 993 took 2389ns
total=49995000
iteration 994 took 2389ns
total=49995000
iteration 995 took 2389ns
total=49995000
iteration 996 took 2390ns
total=49995000
iteration 997 took 2390ns
total=49995000
iteration 998 took 2048ns
total=49995000
iteration 999 took 2389ns
```
