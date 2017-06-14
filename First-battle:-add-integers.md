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
iteration 0 took 182ns
iteration 1 took 40ns
iteration 2 took 45ns
iteration 3 took 48ns
iteration 4 took 41ns
iteration 5 took 44ns
iteration 6 took 50ns
iteration 7 took 39ns
iteration 8 took 46ns
iteration 9 took 49ns
iteration 10 took 52ns
iteration 11 took 54ns
iteration 12 took 53ns
iteration 13 took 39ns
iteration 14 took 49ns
iteration 15 took 44ns
iteration 16 took 57ns
iteration 17 took 53ns
iteration 18 took 40ns
iteration 19 took 59ns
iteration 20 took 48ns
iteration 21 took 50ns
iteration 22 took 47ns
iteration 23 took 52ns
iteration 24 took 39ns
iteration 25 took 59ns
iteration 26 took 50ns
iteration 27 took 51ns
iteration 28 took 46ns
iteration 29 took 56ns
iteration 30 took 48ns
iteration 31 took 39ns
iteration 32 took 38ns
iteration 33 took 53ns
iteration 34 took 47ns
iteration 35 took 48ns
iteration 36 took 51ns
iteration 37 took 51ns
iteration 38 took 44ns
iteration 39 took 39ns
iteration 40 took 56ns
iteration 41 took 39ns
iteration 42 took 39ns
iteration 43 took 184ns
iteration 44 took 49ns
iteration 45 took 39ns
iteration 46 took 53ns
iteration 47 took 44ns
iteration 48 took 53ns
iteration 49 took 50ns
iteration 50 took 55ns
iteration 51 took 59ns
iteration 52 took 53ns
iteration 53 took 47ns
iteration 54 took 49ns
iteration 55 took 50ns
iteration 56 took 48ns
iteration 57 took 54ns
iteration 58 took 49ns
iteration 59 took 54ns
iteration 60 took 51ns
iteration 61 took 40ns
iteration 62 took 44ns
iteration 63 took 39ns
iteration 64 took 40ns
iteration 65 took 49ns
iteration 66 took 54ns
iteration 67 took 52ns
iteration 68 took 45ns
iteration 69 took 44ns
iteration 70 took 40ns
iteration 71 took 52ns
iteration 72 took 54ns
iteration 73 took 54ns
iteration 74 took 50ns
iteration 75 took 42ns
iteration 76 took 47ns
iteration 77 took 47ns
iteration 78 took 50ns
iteration 79 took 52ns
iteration 80 took 52ns
iteration 81 took 47ns
iteration 82 took 50ns
iteration 83 took 49ns
iteration 84 took 53ns
iteration 85 took 47ns
iteration 86 took 78ns
iteration 87 took 50ns
iteration 88 took 50ns
iteration 89 took 48ns
iteration 90 took 44ns
iteration 91 took 46ns
iteration 92 took 45ns
iteration 93 took 42ns
iteration 94 took 49ns
iteration 95 took 53ns
iteration 96 took 55ns
iteration 97 took 44ns
iteration 98 took 48ns
iteration 99 took 48ns
iteration 100 took 48ns
iteration 101 took 56ns
iteration 102 took 52ns
iteration 103 took 48ns
iteration 104 took 53ns
iteration 105 took 40ns
iteration 106 took 46ns
iteration 107 took 47ns
iteration 108 took 44ns
iteration 109 took 40ns
iteration 110 took 41ns
iteration 111 took 44ns
iteration 112 took 53ns
iteration 113 took 47ns
iteration 114 took 54ns
iteration 115 took 48ns
iteration 116 took 55ns
iteration 117 took 51ns
iteration 118 took 44ns
iteration 119 took 48ns
iteration 120 took 54ns
iteration 121 took 47ns
iteration 122 took 53ns
iteration 123 took 42ns
iteration 124 took 40ns
iteration 125 took 41ns
iteration 126 took 55ns
iteration 127 took 62ns
iteration 128 took 55ns
iteration 129 took 48ns
iteration 130 took 54ns
iteration 131 took 45ns
iteration 132 took 49ns
iteration 133 took 57ns
iteration 134 took 50ns
iteration 135 took 46ns
iteration 136 took 41ns
iteration 137 took 51ns
iteration 138 took 46ns
iteration 139 took 46ns
iteration 140 took 56ns
iteration 141 took 47ns
iteration 142 took 55ns
iteration 143 took 54ns
iteration 144 took 51ns
iteration 145 took 56ns
iteration 146 took 56ns
iteration 147 took 46ns
iteration 148 took 40ns
iteration 149 took 56ns
iteration 150 took 49ns
iteration 151 took 53ns
iteration 152 took 49ns
iteration 153 took 44ns
iteration 154 took 52ns
iteration 155 took 49ns
iteration 156 took 57ns
iteration 157 took 44ns
iteration 158 took 54ns
iteration 159 took 51ns
iteration 160 took 42ns
iteration 161 took 47ns
iteration 162 took 43ns
iteration 163 took 44ns
iteration 164 took 40ns
iteration 165 took 44ns
iteration 166 took 48ns
iteration 167 took 49ns
iteration 168 took 47ns
iteration 169 took 40ns
iteration 170 took 39ns
iteration 171 took 39ns
iteration 172 took 40ns
iteration 173 took 39ns
iteration 174 took 39ns
iteration 175 took 40ns
iteration 176 took 36ns
iteration 177 took 39ns
iteration 178 took 39ns
iteration 179 took 39ns
iteration 180 took 39ns
iteration 181 took 39ns
iteration 182 took 39ns
iteration 183 took 40ns
iteration 184 took 36ns
iteration 185 took 40ns
iteration 186 took 39ns
iteration 187 took 40ns
iteration 188 took 39ns
iteration 189 took 39ns
iteration 190 took 39ns
iteration 191 took 39ns
iteration 192 took 39ns
iteration 193 took 39ns
iteration 194 took 40ns
iteration 195 took 40ns
iteration 196 took 39ns
iteration 197 took 39ns
iteration 198 took 40ns
iteration 199 took 39ns
iteration 200 took 40ns
iteration 201 took 39ns
iteration 202 took 40ns
iteration 203 took 40ns
iteration 204 took 36ns
iteration 205 took 40ns
iteration 206 took 39ns
iteration 207 took 40ns
iteration 208 took 39ns
iteration 209 took 110ns
iteration 210 took 63ns
iteration 211 took 55ns
iteration 212 took 42ns
iteration 213 took 57ns
iteration 214 took 56ns
iteration 215 took 48ns
iteration 216 took 52ns
iteration 217 took 51ns
iteration 218 took 48ns
iteration 219 took 55ns
iteration 220 took 57ns
iteration 221 took 53ns
iteration 222 took 55ns
iteration 223 took 55ns
iteration 224 took 47ns
iteration 225 took 40ns
iteration 226 took 40ns
iteration 227 took 41ns
iteration 228 took 49ns
iteration 229 took 52ns
iteration 230 took 51ns
iteration 231 took 58ns
iteration 232 took 53ns
iteration 233 took 42ns
iteration 234 took 52ns
iteration 235 took 41ns
iteration 236 took 39ns
iteration 237 took 52ns
iteration 238 took 46ns
iteration 239 took 49ns
iteration 240 took 51ns
iteration 241 took 51ns
iteration 242 took 47ns
iteration 243 took 45ns
iteration 244 took 42ns
iteration 245 took 52ns
iteration 246 took 41ns
iteration 247 took 52ns
iteration 248 took 54ns
iteration 249 took 41ns
iteration 250 took 54ns
iteration 251 took 40ns
iteration 252 took 39ns
iteration 253 took 39ns
iteration 254 took 40ns
iteration 255 took 39ns
iteration 256 took 39ns
iteration 257 took 40ns
iteration 258 took 39ns
iteration 259 took 39ns
iteration 260 took 39ns
iteration 261 took 36ns
iteration 262 took 39ns
iteration 263 took 39ns
iteration 264 took 39ns
iteration 265 took 39ns
iteration 266 took 39ns
iteration 267 took 40ns
iteration 268 took 39ns
iteration 269 took 40ns
iteration 270 took 39ns
iteration 271 took 39ns
iteration 272 took 40ns
iteration 273 took 40ns
iteration 274 took 40ns
iteration 275 took 36ns
iteration 276 took 39ns
iteration 277 took 39ns
iteration 278 took 40ns
iteration 279 took 39ns
iteration 280 took 40ns
iteration 281 took 40ns
iteration 282 took 39ns
iteration 283 took 40ns
iteration 284 took 40ns
iteration 285 took 39ns
iteration 286 took 39ns
iteration 287 took 40ns
iteration 288 took 40ns
iteration 289 took 39ns
iteration 290 took 39ns
iteration 291 took 52ns
iteration 292 took 51ns
iteration 293 took 48ns
iteration 294 took 46ns
iteration 295 took 36ns
iteration 296 took 45ns
iteration 297 took 50ns
iteration 298 took 42ns
iteration 299 took 43ns
iteration 300 took 48ns
iteration 301 took 54ns
iteration 302 took 41ns
iteration 303 took 41ns
iteration 304 took 50ns
iteration 305 took 58ns
iteration 306 took 41ns
iteration 307 took 54ns
iteration 308 took 40ns
iteration 309 took 45ns
iteration 310 took 56ns
iteration 311 took 41ns
iteration 312 took 42ns
iteration 313 took 48ns
iteration 314 took 51ns
iteration 315 took 45ns
iteration 316 took 51ns
iteration 317 took 51ns
iteration 318 took 40ns
iteration 319 took 42ns
iteration 320 took 44ns
iteration 321 took 53ns
iteration 322 took 56ns
iteration 323 took 48ns
iteration 324 took 49ns
iteration 325 took 51ns
iteration 326 took 44ns
iteration 327 took 51ns
iteration 328 took 42ns
iteration 329 took 43ns
iteration 330 took 52ns
iteration 331 took 56ns
iteration 332 took 62ns
iteration 333 took 46ns
iteration 334 took 44ns
iteration 335 took 47ns
iteration 336 took 41ns
iteration 337 took 44ns
iteration 338 took 45ns
iteration 339 took 40ns
iteration 340 took 44ns
iteration 341 took 40ns
iteration 342 took 55ns
iteration 343 took 46ns
iteration 344 took 40ns
iteration 345 took 54ns
iteration 346 took 49ns
iteration 347 took 41ns
iteration 348 took 53ns
iteration 349 took 44ns
iteration 350 took 51ns
iteration 351 took 51ns
iteration 352 took 45ns
iteration 353 took 52ns
iteration 354 took 50ns
iteration 355 took 50ns
iteration 356 took 49ns
iteration 357 took 50ns
iteration 358 took 45ns
iteration 359 took 51ns
iteration 360 took 42ns
iteration 361 took 55ns
iteration 362 took 48ns
iteration 363 took 47ns
iteration 364 took 59ns
iteration 365 took 44ns
iteration 366 took 50ns
iteration 367 took 44ns
iteration 368 took 48ns
iteration 369 took 56ns
iteration 370 took 53ns
iteration 371 took 53ns
iteration 372 took 56ns
iteration 373 took 68ns
iteration 374 took 63ns
iteration 375 took 49ns
iteration 376 took 44ns
iteration 377 took 56ns
iteration 378 took 55ns
iteration 379 took 46ns
iteration 380 took 44ns
iteration 381 took 48ns
iteration 382 took 43ns
iteration 383 took 45ns
iteration 384 took 46ns
iteration 385 took 44ns
iteration 386 took 44ns
iteration 387 took 56ns
iteration 388 took 42ns
iteration 389 took 48ns
iteration 390 took 51ns
iteration 391 took 46ns
iteration 392 took 47ns
iteration 393 took 49ns
iteration 394 took 49ns
iteration 395 took 44ns
iteration 396 took 53ns
iteration 397 took 49ns
iteration 398 took 50ns
iteration 399 took 48ns
iteration 400 took 39ns
iteration 401 took 56ns
iteration 402 took 55ns
iteration 403 took 51ns
iteration 404 took 50ns
iteration 405 took 53ns
iteration 406 took 50ns
iteration 407 took 44ns
iteration 408 took 45ns
iteration 409 took 41ns
iteration 410 took 54ns
iteration 411 took 49ns
iteration 412 took 48ns
iteration 413 took 40ns
iteration 414 took 52ns
iteration 415 took 53ns
iteration 416 took 47ns
iteration 417 took 40ns
iteration 418 took 53ns
iteration 419 took 55ns
iteration 420 took 57ns
iteration 421 took 46ns
iteration 422 took 41ns
iteration 423 took 46ns
iteration 424 took 59ns
iteration 425 took 48ns
iteration 426 took 57ns
iteration 427 took 46ns
iteration 428 took 42ns
iteration 429 took 51ns
iteration 430 took 52ns
iteration 431 took 55ns
iteration 432 took 48ns
iteration 433 took 39ns
iteration 434 took 53ns
iteration 435 took 52ns
iteration 436 took 51ns
iteration 437 took 52ns
iteration 438 took 49ns
iteration 439 took 50ns
iteration 440 took 53ns
iteration 441 took 53ns
iteration 442 took 46ns
iteration 443 took 49ns
iteration 444 took 49ns
iteration 445 took 54ns
iteration 446 took 48ns
iteration 447 took 52ns
iteration 448 took 48ns
iteration 449 took 41ns
iteration 450 took 39ns
iteration 451 took 55ns
iteration 452 took 45ns
iteration 453 took 41ns
iteration 454 took 48ns
iteration 455 took 61ns
iteration 456 took 67ns
iteration 457 took 52ns
iteration 458 took 47ns
iteration 459 took 52ns
iteration 460 took 51ns
iteration 461 took 45ns
iteration 462 took 48ns
iteration 463 took 51ns
iteration 464 took 48ns
iteration 465 took 49ns
iteration 466 took 49ns
iteration 467 took 47ns
iteration 468 took 48ns
iteration 469 took 43ns
iteration 470 took 51ns
iteration 471 took 50ns
iteration 472 took 58ns
iteration 473 took 42ns
iteration 474 took 51ns
iteration 475 took 49ns
iteration 476 took 53ns
iteration 477 took 57ns
iteration 478 took 50ns
iteration 479 took 56ns
iteration 480 took 54ns
iteration 481 took 42ns
iteration 482 took 47ns
iteration 483 took 49ns
iteration 484 took 54ns
iteration 485 took 54ns
iteration 486 took 48ns
iteration 487 took 51ns
iteration 488 took 44ns
iteration 489 took 53ns
iteration 490 took 47ns
iteration 491 took 56ns
iteration 492 took 46ns
iteration 493 took 48ns
iteration 494 took 53ns
iteration 495 took 52ns
iteration 496 took 60ns
iteration 497 took 45ns
iteration 498 took 47ns
iteration 499 took 48ns
iteration 500 took 59ns
iteration 501 took 46ns
iteration 502 took 49ns
iteration 503 took 46ns
iteration 504 took 44ns
iteration 505 took 48ns
iteration 506 took 52ns
iteration 507 took 46ns
iteration 508 took 50ns
iteration 509 took 48ns
iteration 510 took 53ns
iteration 511 took 52ns
iteration 512 took 50ns
iteration 513 took 47ns
iteration 514 took 49ns
iteration 515 took 45ns
iteration 516 took 55ns
iteration 517 took 49ns
iteration 518 took 49ns
iteration 519 took 50ns
iteration 520 took 45ns
iteration 521 took 46ns
iteration 522 took 52ns
iteration 523 took 56ns
iteration 524 took 51ns
iteration 525 took 57ns
iteration 526 took 55ns
iteration 527 took 46ns
iteration 528 took 44ns
iteration 529 took 55ns
iteration 530 took 59ns
iteration 531 took 60ns
iteration 532 took 49ns
iteration 533 took 48ns
iteration 534 took 51ns
iteration 535 took 53ns
iteration 536 took 54ns
iteration 537 took 61ns
iteration 538 took 59ns
iteration 539 took 59ns
iteration 540 took 52ns
iteration 541 took 42ns
iteration 542 took 58ns
iteration 543 took 42ns
iteration 544 took 53ns
iteration 545 took 57ns
iteration 546 took 43ns
iteration 547 took 57ns
iteration 548 took 43ns
iteration 549 took 51ns
iteration 550 took 46ns
iteration 551 took 46ns
iteration 552 took 42ns
iteration 553 took 44ns
iteration 554 took 46ns
iteration 555 took 47ns
iteration 556 took 49ns
iteration 557 took 44ns
iteration 558 took 48ns
iteration 559 took 45ns
iteration 560 took 42ns
iteration 561 took 44ns
iteration 562 took 57ns
iteration 563 took 51ns
iteration 564 took 59ns
iteration 565 took 55ns
iteration 566 took 56ns
iteration 567 took 47ns
iteration 568 took 59ns
iteration 569 took 56ns
iteration 570 took 47ns
iteration 571 took 45ns
iteration 572 took 42ns
iteration 573 took 56ns
iteration 574 took 42ns
iteration 575 took 57ns
iteration 576 took 50ns
iteration 577 took 55ns
iteration 578 took 228ns
iteration 579 took 84ns
iteration 580 took 53ns
iteration 581 took 63ns
iteration 582 took 41ns
iteration 583 took 47ns
iteration 584 took 44ns
iteration 585 took 63ns
iteration 586 took 40ns
iteration 587 took 41ns
iteration 588 took 47ns
iteration 589 took 51ns
iteration 590 took 40ns
iteration 591 took 40ns
iteration 592 took 41ns
iteration 593 took 50ns
iteration 594 took 40ns
iteration 595 took 47ns
iteration 596 took 46ns
iteration 597 took 54ns
iteration 598 took 41ns
iteration 599 took 41ns
iteration 600 took 53ns
iteration 601 took 56ns
iteration 602 took 41ns
iteration 603 took 44ns
iteration 604 took 47ns
iteration 605 took 41ns
iteration 606 took 43ns
iteration 607 took 43ns
iteration 608 took 49ns
iteration 609 took 41ns
iteration 610 took 41ns
iteration 611 took 41ns
iteration 612 took 40ns
iteration 613 took 42ns
iteration 614 took 46ns
iteration 615 took 42ns
iteration 616 took 47ns
iteration 617 took 55ns
iteration 618 took 44ns
iteration 619 took 153ns
iteration 620 took 48ns
iteration 621 took 47ns
iteration 622 took 50ns
iteration 623 took 41ns
iteration 624 took 41ns
iteration 625 took 41ns
iteration 626 took 45ns
iteration 627 took 41ns
iteration 628 took 61ns
iteration 629 took 44ns
iteration 630 took 59ns
iteration 631 took 52ns
iteration 632 took 59ns
iteration 633 took 51ns
iteration 634 took 52ns
iteration 635 took 50ns
iteration 636 took 59ns
iteration 637 took 58ns
iteration 638 took 58ns
iteration 639 took 50ns
iteration 640 took 44ns
iteration 641 took 43ns
iteration 642 took 42ns
iteration 643 took 49ns
iteration 644 took 59ns
iteration 645 took 42ns
iteration 646 took 53ns
iteration 647 took 54ns
iteration 648 took 57ns
iteration 649 took 49ns
iteration 650 took 61ns
iteration 651 took 41ns
iteration 652 took 40ns
iteration 653 took 50ns
iteration 654 took 41ns
iteration 655 took 53ns
iteration 656 took 51ns
iteration 657 took 52ns
iteration 658 took 50ns
iteration 659 took 69ns
iteration 660 took 43ns
iteration 661 took 52ns
iteration 662 took 43ns
iteration 663 took 42ns
iteration 664 took 51ns
iteration 665 took 51ns
iteration 666 took 57ns
iteration 667 took 47ns
iteration 668 took 60ns
iteration 669 took 51ns
iteration 670 took 61ns
iteration 671 took 50ns
iteration 672 took 47ns
iteration 673 took 54ns
iteration 674 took 43ns
iteration 675 took 40ns
iteration 676 took 55ns
iteration 677 took 51ns
iteration 678 took 52ns
iteration 679 took 50ns
iteration 680 took 51ns
iteration 681 took 78ns
iteration 682 took 55ns
iteration 683 took 58ns
iteration 684 took 42ns
iteration 685 took 51ns
iteration 686 took 53ns
iteration 687 took 60ns
iteration 688 took 42ns
iteration 689 took 54ns
iteration 690 took 51ns
iteration 691 took 54ns
iteration 692 took 57ns
iteration 693 took 56ns
iteration 694 took 58ns
iteration 695 took 45ns
iteration 696 took 58ns
iteration 697 took 50ns
iteration 698 took 44ns
iteration 699 took 44ns
iteration 700 took 134ns
iteration 701 took 68ns
iteration 702 took 54ns
iteration 703 took 42ns
iteration 704 took 51ns
iteration 705 took 52ns
iteration 706 took 46ns
iteration 707 took 44ns
iteration 708 took 45ns
iteration 709 took 43ns
iteration 710 took 56ns
iteration 711 took 60ns
iteration 712 took 59ns
iteration 713 took 42ns
iteration 714 took 60ns
iteration 715 took 57ns
iteration 716 took 42ns
iteration 717 took 56ns
iteration 718 took 59ns
iteration 719 took 58ns
iteration 720 took 59ns
iteration 721 took 59ns
iteration 722 took 58ns
iteration 723 took 52ns
iteration 724 took 59ns
iteration 725 took 59ns
iteration 726 took 59ns
iteration 727 took 59ns
iteration 728 took 60ns
iteration 729 took 58ns
iteration 730 took 56ns
iteration 731 took 59ns
iteration 732 took 62ns
iteration 733 took 62ns
iteration 734 took 51ns
iteration 735 took 55ns
iteration 736 took 53ns
iteration 737 took 59ns
iteration 738 took 58ns
iteration 739 took 54ns
iteration 740 took 50ns
iteration 741 took 69ns
iteration 742 took 46ns
iteration 743 took 39ns
iteration 744 took 39ns
iteration 745 took 43ns
iteration 746 took 46ns
iteration 747 took 48ns
iteration 748 took 44ns
iteration 749 took 56ns
iteration 750 took 43ns
iteration 751 took 41ns
iteration 752 took 45ns
iteration 753 took 41ns
iteration 754 took 41ns
iteration 755 took 41ns
iteration 756 took 41ns
iteration 757 took 45ns
iteration 758 took 49ns
iteration 759 took 44ns
iteration 760 took 44ns
iteration 761 took 40ns
iteration 762 took 55ns
iteration 763 took 52ns
iteration 764 took 40ns
iteration 765 took 55ns
iteration 766 took 52ns
iteration 767 took 50ns
iteration 768 took 40ns
iteration 769 took 40ns
iteration 770 took 43ns
iteration 771 took 40ns
iteration 772 took 40ns
iteration 773 took 42ns
iteration 774 took 47ns
iteration 775 took 40ns
iteration 776 took 41ns
iteration 777 took 55ns
iteration 778 took 41ns
iteration 779 took 51ns
iteration 780 took 40ns
iteration 781 took 46ns
iteration 782 took 88ns
iteration 783 took 41ns
iteration 784 took 44ns
iteration 785 took 47ns
iteration 786 took 43ns
iteration 787 took 52ns
iteration 788 took 53ns
iteration 789 took 49ns
iteration 790 took 44ns
iteration 791 took 53ns
iteration 792 took 48ns
iteration 793 took 39ns
iteration 794 took 44ns
iteration 795 took 40ns
iteration 796 took 42ns
iteration 797 took 41ns
iteration 798 took 42ns
iteration 799 took 52ns
iteration 800 took 49ns
iteration 801 took 51ns
iteration 802 took 51ns
iteration 803 took 50ns
iteration 804 took 47ns
iteration 805 took 54ns
iteration 806 took 45ns
iteration 807 took 48ns
iteration 808 took 49ns
iteration 809 took 50ns
iteration 810 took 49ns
iteration 811 took 40ns
iteration 812 took 51ns
iteration 813 took 52ns
iteration 814 took 52ns
iteration 815 took 40ns
iteration 816 took 56ns
iteration 817 took 48ns
iteration 818 took 52ns
iteration 819 took 41ns
iteration 820 took 41ns
iteration 821 took 41ns
iteration 822 took 42ns
iteration 823 took 110ns
iteration 824 took 68ns
iteration 825 took 50ns
iteration 826 took 49ns
iteration 827 took 52ns
iteration 828 took 50ns
iteration 829 took 54ns
iteration 830 took 50ns
iteration 831 took 51ns
iteration 832 took 50ns
iteration 833 took 49ns
iteration 834 took 48ns
iteration 835 took 51ns
iteration 836 took 54ns
iteration 837 took 52ns
iteration 838 took 55ns
iteration 839 took 51ns
iteration 840 took 52ns
iteration 841 took 49ns
iteration 842 took 49ns
iteration 843 took 56ns
iteration 844 took 55ns
iteration 845 took 55ns
iteration 846 took 53ns
iteration 847 took 56ns
iteration 848 took 48ns
iteration 849 took 55ns
iteration 850 took 43ns
iteration 851 took 48ns
iteration 852 took 52ns
iteration 853 took 54ns
iteration 854 took 51ns
iteration 855 took 50ns
iteration 856 took 51ns
iteration 857 took 53ns
iteration 858 took 49ns
iteration 859 took 55ns
iteration 860 took 51ns
iteration 861 took 55ns
iteration 862 took 51ns
iteration 863 took 47ns
iteration 864 took 96ns
iteration 865 took 60ns
iteration 866 took 56ns
iteration 867 took 56ns
iteration 868 took 41ns
iteration 869 took 49ns
iteration 870 took 40ns
iteration 871 took 45ns
iteration 872 took 42ns
iteration 873 took 40ns
iteration 874 took 41ns
iteration 875 took 54ns
iteration 876 took 53ns
iteration 877 took 51ns
iteration 878 took 40ns
iteration 879 took 56ns
iteration 880 took 51ns
iteration 881 took 50ns
iteration 882 took 42ns
iteration 883 took 41ns
iteration 884 took 55ns
iteration 885 took 49ns
iteration 886 took 56ns
iteration 887 took 41ns
iteration 888 took 52ns
iteration 889 took 51ns
iteration 890 took 54ns
iteration 891 took 59ns
iteration 892 took 54ns
iteration 893 took 52ns
iteration 894 took 53ns
iteration 895 took 59ns
iteration 896 took 53ns
iteration 897 took 45ns
iteration 898 took 39ns
iteration 899 took 49ns
iteration 900 took 54ns
iteration 901 took 54ns
iteration 902 took 49ns
iteration 903 took 44ns
iteration 904 took 49ns
iteration 905 took 55ns
iteration 906 took 52ns
iteration 907 took 40ns
iteration 908 took 49ns
iteration 909 took 47ns
iteration 910 took 56ns
iteration 911 took 47ns
iteration 912 took 42ns
iteration 913 took 51ns
iteration 914 took 41ns
iteration 915 took 54ns
iteration 916 took 42ns
iteration 917 took 48ns
iteration 918 took 42ns
iteration 919 took 57ns
iteration 920 took 43ns
iteration 921 took 45ns
iteration 922 took 40ns
iteration 923 took 54ns
iteration 924 took 60ns
iteration 925 took 49ns
iteration 926 took 58ns
iteration 927 took 50ns
iteration 928 took 57ns
iteration 929 took 50ns
iteration 930 took 52ns
iteration 931 took 43ns
iteration 932 took 53ns
iteration 933 took 50ns
iteration 934 took 40ns
iteration 935 took 41ns
iteration 936 took 40ns
iteration 937 took 40ns
iteration 938 took 48ns
iteration 939 took 52ns
iteration 940 took 52ns
iteration 941 took 46ns
iteration 942 took 56ns
iteration 943 took 57ns
iteration 944 took 43ns
iteration 945 took 57ns
iteration 946 took 105ns
iteration 947 took 72ns
iteration 948 took 61ns
iteration 949 took 54ns
iteration 950 took 53ns
iteration 951 took 51ns
iteration 952 took 54ns
iteration 953 took 53ns
iteration 954 took 52ns
iteration 955 took 48ns
iteration 956 took 56ns
iteration 957 took 47ns
iteration 958 took 48ns
iteration 959 took 50ns
iteration 960 took 52ns
iteration 961 took 50ns
iteration 962 took 55ns
iteration 963 took 45ns
iteration 964 took 56ns
iteration 965 took 44ns
iteration 966 took 56ns
iteration 967 took 57ns
iteration 968 took 54ns
iteration 969 took 55ns
iteration 970 took 53ns
iteration 971 took 56ns
iteration 972 took 54ns
iteration 973 took 57ns
iteration 974 took 51ns
iteration 975 took 47ns
iteration 976 took 54ns
iteration 977 took 53ns
iteration 978 took 54ns
iteration 979 took 50ns
iteration 980 took 52ns
iteration 981 took 53ns
iteration 982 took 55ns
iteration 983 took 49ns
iteration 984 took 47ns
iteration 985 took 54ns
iteration 986 took 49ns
iteration 987 took 93ns
iteration 988 took 59ns
iteration 989 took 49ns
iteration 990 took 53ns
iteration 991 took 53ns
iteration 992 took 56ns
iteration 993 took 53ns
iteration 994 took 48ns
iteration 995 took 41ns
iteration 996 took 48ns
iteration 997 took 56ns
iteration 998 took 56ns
iteration 999 took 56ns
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

When run on windows, the response times are quite different:

```
iteration 0 took 0ns
iteration 1 took 0ns
iteration 2 took 0ns
iteration 3 took 0ns
iteration 4 took 0ns
iteration 5 took 0ns
iteration 6 took 0ns
iteration 7 took 0ns
iteration 8 took 0ns
iteration 9 took 0ns
iteration 10 took 0ns
iteration 11 took 0ns
iteration 12 took 0ns
iteration 13 took 0ns
iteration 14 took 0ns
iteration 15 took 0ns
iteration 16 took 0ns
iteration 17 took 0ns
iteration 18 took 342ns
iteration 19 took 0ns
iteration 20 took 0ns
iteration 21 took 0ns
iteration 22 took 0ns
iteration 23 took 0ns
iteration 24 took 342ns
iteration 25 took 0ns
iteration 26 took 0ns
iteration 27 took 0ns
iteration 28 took 0ns
iteration 29 took 0ns
iteration 30 took 0ns
iteration 31 took 0ns
iteration 32 took 341ns
iteration 33 took 0ns
iteration 34 took 0ns
iteration 35 took 0ns
iteration 36 took 0ns
iteration 37 took 0ns
iteration 38 took 0ns
iteration 39 took 342ns
iteration 40 took 0ns
iteration 41 took 341ns
iteration 42 took 341ns
iteration 43 took 341ns
iteration 44 took 0ns
iteration 45 took 342ns
iteration 46 took 0ns
iteration 47 took 342ns
iteration 48 took 0ns
iteration 49 took 0ns
iteration 50 took 0ns
iteration 51 took 0ns
iteration 52 took 342ns
iteration 53 took 0ns
iteration 54 took 0ns
iteration 55 took 0ns
iteration 56 took 0ns
iteration 57 took 0ns
iteration 58 took 0ns
iteration 59 took 0ns
iteration 60 took 0ns
iteration 61 took 0ns
iteration 62 took 0ns
iteration 63 took 341ns
iteration 64 took 0ns
iteration 65 took 341ns
iteration 66 took 0ns
iteration 67 took 0ns
iteration 68 took 0ns
iteration 69 took 341ns
iteration 70 took 341ns
iteration 71 took 0ns
iteration 72 took 0ns
iteration 73 took 0ns
iteration 74 took 0ns
iteration 75 took 0ns
iteration 76 took 0ns
iteration 77 took 0ns
iteration 78 took 341ns
iteration 79 took 341ns
iteration 80 took 0ns
iteration 81 took 0ns
iteration 82 took 342ns
iteration 83 took 0ns
iteration 84 took 342ns
iteration 85 took 0ns
iteration 86 took 0ns
iteration 87 took 341ns
iteration 88 took 0ns
iteration 89 took 0ns
iteration 90 took 0ns
iteration 91 took 0ns
iteration 92 took 0ns
iteration 93 took 0ns
iteration 94 took 0ns
iteration 95 took 0ns
iteration 96 took 0ns
iteration 97 took 0ns
iteration 98 took 0ns
iteration 99 took 341ns
iteration 100 took 341ns
iteration 101 took 0ns
iteration 102 took 0ns
iteration 103 took 0ns
iteration 104 took 0ns
iteration 105 took 0ns
iteration 106 took 0ns
iteration 107 took 0ns
iteration 108 took 0ns
iteration 109 took 0ns
iteration 110 took 0ns
iteration 111 took 0ns
iteration 112 took 0ns
iteration 113 took 0ns
iteration 114 took 341ns
iteration 115 took 0ns
iteration 116 took 341ns
iteration 117 took 0ns
iteration 118 took 0ns
iteration 119 took 0ns
iteration 120 took 0ns
iteration 121 took 0ns
iteration 122 took 0ns
iteration 123 took 0ns
iteration 124 took 0ns
iteration 125 took 341ns
iteration 126 took 341ns
iteration 127 took 0ns
iteration 128 took 0ns
iteration 129 took 0ns
iteration 130 took 0ns
iteration 131 took 0ns
iteration 132 took 342ns
iteration 133 took 341ns
iteration 134 took 0ns
iteration 135 took 0ns
iteration 136 took 0ns
iteration 137 took 0ns
iteration 138 took 341ns
iteration 139 took 0ns
iteration 140 took 0ns
iteration 141 took 0ns
iteration 142 took 0ns
iteration 143 took 0ns
iteration 144 took 0ns
iteration 145 took 341ns
iteration 146 took 0ns
iteration 147 took 0ns
iteration 148 took 0ns
iteration 149 took 0ns
iteration 150 took 0ns
iteration 151 took 0ns
iteration 152 took 0ns
iteration 153 took 0ns
iteration 154 took 0ns
iteration 155 took 341ns
iteration 156 took 341ns
iteration 157 took 342ns
iteration 158 took 0ns
iteration 159 took 0ns
iteration 160 took 341ns
iteration 161 took 0ns
iteration 162 took 0ns
iteration 163 took 341ns
iteration 164 took 0ns
iteration 165 took 0ns
iteration 166 took 0ns
iteration 167 took 0ns
iteration 168 took 341ns
iteration 169 took 0ns
iteration 170 took 0ns
iteration 171 took 0ns
iteration 172 took 0ns
iteration 173 took 0ns
iteration 174 took 0ns
iteration 175 took 0ns
iteration 176 took 0ns
iteration 177 took 0ns
iteration 178 took 0ns
iteration 179 took 0ns
iteration 180 took 342ns
iteration 181 took 0ns
iteration 182 took 0ns
iteration 183 took 0ns
iteration 184 took 342ns
iteration 185 took 0ns
iteration 186 took 0ns
iteration 187 took 0ns
iteration 188 took 0ns
iteration 189 took 0ns
iteration 190 took 342ns
iteration 191 took 0ns
iteration 192 took 341ns
iteration 193 took 0ns
iteration 194 took 341ns
iteration 195 took 0ns
iteration 196 took 0ns
iteration 197 took 0ns
iteration 198 took 0ns
iteration 199 took 0ns
iteration 200 took 0ns
iteration 201 took 0ns
iteration 202 took 0ns
iteration 203 took 0ns
iteration 204 took 0ns
iteration 205 took 0ns
iteration 206 took 341ns
iteration 207 took 0ns
iteration 208 took 0ns
iteration 209 took 0ns
iteration 210 took 0ns
iteration 211 took 342ns
iteration 212 took 0ns
iteration 213 took 0ns
iteration 214 took 0ns
iteration 215 took 0ns
iteration 216 took 0ns
iteration 217 took 0ns
iteration 218 took 0ns
iteration 219 took 0ns
iteration 220 took 0ns
iteration 221 took 341ns
iteration 222 took 0ns
iteration 223 took 341ns
iteration 224 took 342ns
iteration 225 took 0ns
iteration 226 took 0ns
iteration 227 took 0ns
iteration 228 took 0ns
iteration 229 took 0ns
iteration 230 took 0ns
iteration 231 took 0ns
iteration 232 took 0ns
iteration 233 took 0ns
iteration 234 took 0ns
iteration 235 took 0ns
iteration 236 took 0ns
iteration 237 took 0ns
iteration 238 took 0ns
iteration 239 took 342ns
iteration 240 took 0ns
iteration 241 took 0ns
iteration 242 took 0ns
iteration 243 took 0ns
iteration 244 took 0ns
iteration 245 took 341ns
iteration 246 took 0ns
iteration 247 took 0ns
iteration 248 took 0ns
iteration 249 took 0ns
iteration 250 took 342ns
iteration 251 took 0ns
iteration 252 took 0ns
iteration 253 took 0ns
iteration 254 took 341ns
iteration 255 took 341ns
iteration 256 took 0ns
iteration 257 took 0ns
iteration 258 took 0ns
iteration 259 took 341ns
iteration 260 took 0ns
iteration 261 took 0ns
iteration 262 took 0ns
iteration 263 took 0ns
iteration 264 took 0ns
iteration 265 took 0ns
iteration 266 took 0ns
iteration 267 took 0ns
iteration 268 took 0ns
iteration 269 took 0ns
iteration 270 took 342ns
iteration 271 took 0ns
iteration 272 took 342ns
iteration 273 took 0ns
iteration 274 took 0ns
iteration 275 took 0ns
iteration 276 took 0ns
iteration 277 took 0ns
iteration 278 took 0ns
iteration 279 took 0ns
iteration 280 took 0ns
iteration 281 took 0ns
iteration 282 took 0ns
iteration 283 took 341ns
iteration 284 took 0ns
iteration 285 took 0ns
iteration 286 took 0ns
iteration 287 took 0ns
iteration 288 took 0ns
iteration 289 took 0ns
iteration 290 took 0ns
iteration 291 took 0ns
iteration 292 took 0ns
iteration 293 took 0ns
iteration 294 took 0ns
iteration 295 took 0ns
iteration 296 took 0ns
iteration 297 took 0ns
iteration 298 took 0ns
iteration 299 took 0ns
iteration 300 took 0ns
iteration 301 took 0ns
iteration 302 took 0ns
iteration 303 took 0ns
iteration 304 took 341ns
iteration 305 took 0ns
iteration 306 took 0ns
iteration 307 took 0ns
iteration 308 took 0ns
iteration 309 took 0ns
iteration 310 took 0ns
iteration 311 took 0ns
iteration 312 took 342ns
iteration 313 took 342ns
iteration 314 took 0ns
iteration 315 took 0ns
iteration 316 took 342ns
iteration 317 took 0ns
iteration 318 took 0ns
iteration 319 took 341ns
iteration 320 took 341ns
iteration 321 took 0ns
iteration 322 took 0ns
iteration 323 took 0ns
iteration 324 took 0ns
iteration 325 took 341ns
iteration 326 took 0ns
iteration 327 took 0ns
iteration 328 took 0ns
iteration 329 took 0ns
iteration 330 took 341ns
iteration 331 took 0ns
iteration 332 took 0ns
iteration 333 took 0ns
iteration 334 took 0ns
iteration 335 took 0ns
iteration 336 took 341ns
iteration 337 took 0ns
iteration 338 took 0ns
iteration 339 took 0ns
iteration 340 took 0ns
iteration 341 took 341ns
iteration 342 took 0ns
iteration 343 took 0ns
iteration 344 took 0ns
iteration 345 took 0ns
iteration 346 took 0ns
iteration 347 took 342ns
iteration 348 took 0ns
iteration 349 took 0ns
iteration 350 took 0ns
iteration 351 took 0ns
iteration 352 took 0ns
iteration 353 took 0ns
iteration 354 took 341ns
iteration 355 took 0ns
iteration 356 took 0ns
iteration 357 took 0ns
iteration 358 took 0ns
iteration 359 took 0ns
iteration 360 took 0ns
iteration 361 took 0ns
iteration 362 took 0ns
iteration 363 took 0ns
iteration 364 took 0ns
iteration 365 took 0ns
iteration 366 took 0ns
iteration 367 took 341ns
iteration 368 took 0ns
iteration 369 took 0ns
iteration 370 took 0ns
iteration 371 took 342ns
iteration 372 took 0ns
iteration 373 took 0ns
iteration 374 took 0ns
iteration 375 took 0ns
iteration 376 took 0ns
iteration 377 took 0ns
iteration 378 took 0ns
iteration 379 took 0ns
iteration 380 took 0ns
iteration 381 took 0ns
iteration 382 took 0ns
iteration 383 took 0ns
iteration 384 took 0ns
iteration 385 took 0ns
iteration 386 took 341ns
iteration 387 took 341ns
iteration 388 took 342ns
iteration 389 took 0ns
iteration 390 took 341ns
iteration 391 took 0ns
iteration 392 took 0ns
iteration 393 took 342ns
iteration 394 took 0ns
iteration 395 took 0ns
iteration 396 took 0ns
iteration 397 took 341ns
iteration 398 took 0ns
iteration 399 took 341ns
iteration 400 took 0ns
iteration 401 took 0ns
iteration 402 took 0ns
iteration 403 took 0ns
iteration 404 took 0ns
iteration 405 took 0ns
iteration 406 took 0ns
iteration 407 took 0ns
iteration 408 took 341ns
iteration 409 took 341ns
iteration 410 took 0ns
iteration 411 took 0ns
iteration 412 took 0ns
iteration 413 took 0ns
iteration 414 took 341ns
iteration 415 took 0ns
iteration 416 took 0ns
iteration 417 took 0ns
iteration 418 took 0ns
iteration 419 took 0ns
iteration 420 took 342ns
iteration 421 took 0ns
iteration 422 took 0ns
iteration 423 took 341ns
iteration 424 took 0ns
iteration 425 took 0ns
iteration 426 took 0ns
iteration 427 took 0ns
iteration 428 took 341ns
iteration 429 took 0ns
iteration 430 took 341ns
iteration 431 took 0ns
iteration 432 took 342ns
iteration 433 took 0ns
iteration 434 took 0ns
iteration 435 took 0ns
iteration 436 took 0ns
iteration 437 took 0ns
iteration 438 took 0ns
iteration 439 took 0ns
iteration 440 took 0ns
iteration 441 took 0ns
iteration 442 took 0ns
iteration 443 took 0ns
iteration 444 took 0ns
iteration 445 took 0ns
iteration 446 took 0ns
iteration 447 took 0ns
iteration 448 took 0ns
iteration 449 took 0ns
iteration 450 took 0ns
iteration 451 took 342ns
iteration 452 took 0ns
iteration 453 took 342ns
iteration 454 took 0ns
iteration 455 took 0ns
iteration 456 took 0ns
iteration 457 took 0ns
iteration 458 took 0ns
iteration 459 took 0ns
iteration 460 took 341ns
iteration 461 took 0ns
iteration 462 took 0ns
iteration 463 took 341ns
iteration 464 took 0ns
iteration 465 took 0ns
iteration 466 took 0ns
iteration 467 took 0ns
iteration 468 took 0ns
iteration 469 took 0ns
iteration 470 took 0ns
iteration 471 took 0ns
iteration 472 took 0ns
iteration 473 took 341ns
iteration 474 took 0ns
iteration 475 took 0ns
iteration 476 took 0ns
iteration 477 took 0ns
iteration 478 took 0ns
iteration 479 took 0ns
iteration 480 took 0ns
iteration 481 took 0ns
iteration 482 took 0ns
iteration 483 took 0ns
iteration 484 took 0ns
iteration 485 took 0ns
iteration 486 took 0ns
iteration 487 took 0ns
iteration 488 took 0ns
iteration 489 took 0ns
iteration 490 took 342ns
iteration 491 took 0ns
iteration 492 took 341ns
iteration 493 took 0ns
iteration 494 took 0ns
iteration 495 took 0ns
iteration 496 took 0ns
iteration 497 took 0ns
iteration 498 took 0ns
iteration 499 took 342ns
iteration 500 took 0ns
iteration 501 took 0ns
iteration 502 took 0ns
iteration 503 took 0ns
iteration 504 took 0ns
iteration 505 took 0ns
iteration 506 took 0ns
iteration 507 took 0ns
iteration 508 took 0ns
iteration 509 took 0ns
iteration 510 took 0ns
iteration 511 took 0ns
iteration 512 took 0ns
iteration 513 took 341ns
iteration 514 took 0ns
iteration 515 took 341ns
iteration 516 took 0ns
iteration 517 took 0ns
iteration 518 took 0ns
iteration 519 took 0ns
iteration 520 took 0ns
iteration 521 took 0ns
iteration 522 took 342ns
iteration 523 took 0ns
iteration 524 took 0ns
iteration 525 took 0ns
iteration 526 took 0ns
iteration 527 took 341ns
iteration 528 took 0ns
iteration 529 took 341ns
iteration 530 took 0ns
iteration 531 took 0ns
iteration 532 took 0ns
iteration 533 took 0ns
iteration 534 took 0ns
iteration 535 took 0ns
iteration 536 took 0ns
iteration 537 took 0ns
iteration 538 took 0ns
iteration 539 took 0ns
iteration 540 took 342ns
iteration 541 took 341ns
iteration 542 took 0ns
iteration 543 took 0ns
iteration 544 took 0ns
iteration 545 took 0ns
iteration 546 took 0ns
iteration 547 took 0ns
iteration 548 took 342ns
iteration 549 took 0ns
iteration 550 took 0ns
iteration 551 took 0ns
iteration 552 took 341ns
iteration 553 took 0ns
iteration 554 took 0ns
iteration 555 took 0ns
iteration 556 took 0ns
iteration 557 took 0ns
iteration 558 took 0ns
iteration 559 took 0ns
iteration 560 took 0ns
iteration 561 took 0ns
iteration 562 took 0ns
iteration 563 took 0ns
iteration 564 took 0ns
iteration 565 took 0ns
iteration 566 took 0ns
iteration 567 took 0ns
iteration 568 took 341ns
iteration 569 took 0ns
iteration 570 took 0ns
iteration 571 took 0ns
iteration 572 took 341ns
iteration 573 took 0ns
iteration 574 took 341ns
iteration 575 took 341ns
iteration 576 took 0ns
iteration 577 took 0ns
iteration 578 took 341ns
iteration 579 took 0ns
iteration 580 took 0ns
iteration 581 took 0ns
iteration 582 took 0ns
iteration 583 took 0ns
iteration 584 took 0ns
iteration 585 took 0ns
iteration 586 took 0ns
iteration 587 took 0ns
iteration 588 took 0ns
iteration 589 took 0ns
iteration 590 took 0ns
iteration 591 took 341ns
iteration 592 took 0ns
iteration 593 took 0ns
iteration 594 took 0ns
iteration 595 took 0ns
iteration 596 took 0ns
iteration 597 took 0ns
iteration 598 took 0ns
iteration 599 took 0ns
iteration 600 took 0ns
iteration 601 took 0ns
iteration 602 took 341ns
iteration 603 took 0ns
iteration 604 took 0ns
iteration 605 took 0ns
iteration 606 took 0ns
iteration 607 took 0ns
iteration 608 took 341ns
iteration 609 took 0ns
iteration 610 took 342ns
iteration 611 took 341ns
iteration 612 took 0ns
iteration 613 took 0ns
iteration 614 took 0ns
iteration 615 took 341ns
iteration 616 took 0ns
iteration 617 took 0ns
iteration 618 took 342ns
iteration 619 took 0ns
iteration 620 took 0ns
iteration 621 took 341ns
iteration 622 took 0ns
iteration 623 took 0ns
iteration 624 took 342ns
iteration 625 took 0ns
iteration 626 took 0ns
iteration 627 took 0ns
iteration 628 took 0ns
iteration 629 took 342ns
iteration 630 took 0ns
iteration 631 took 0ns
iteration 632 took 0ns
iteration 633 took 342ns
iteration 634 took 342ns
iteration 635 took 0ns
iteration 636 took 0ns
iteration 637 took 0ns
iteration 638 took 0ns
iteration 639 took 0ns
iteration 640 took 0ns
iteration 641 took 0ns
iteration 642 took 0ns
iteration 643 took 0ns
iteration 644 took 0ns
iteration 645 took 0ns
iteration 646 took 0ns
iteration 647 took 0ns
iteration 648 took 0ns
iteration 649 took 0ns
iteration 650 took 0ns
iteration 651 took 341ns
iteration 652 took 0ns
iteration 653 took 0ns
iteration 654 took 0ns
iteration 655 took 0ns
iteration 656 took 0ns
iteration 657 took 0ns
iteration 658 took 0ns
iteration 659 took 0ns
iteration 660 took 0ns
iteration 661 took 0ns
iteration 662 took 0ns
iteration 663 took 0ns
iteration 664 took 0ns
iteration 665 took 0ns
iteration 666 took 0ns
iteration 667 took 0ns
iteration 668 took 0ns
iteration 669 took 0ns
iteration 670 took 341ns
iteration 671 took 0ns
iteration 672 took 0ns
iteration 673 took 0ns
iteration 674 took 0ns
iteration 675 took 0ns
iteration 676 took 0ns
iteration 677 took 0ns
iteration 678 took 341ns
iteration 679 took 341ns
iteration 680 took 0ns
iteration 681 took 0ns
iteration 682 took 0ns
iteration 683 took 0ns
iteration 684 took 0ns
iteration 685 took 0ns
iteration 686 took 0ns
iteration 687 took 341ns
iteration 688 took 342ns
iteration 689 took 0ns
iteration 690 took 0ns
iteration 691 took 342ns
iteration 692 took 0ns
iteration 693 took 0ns
iteration 694 took 341ns
iteration 695 took 0ns
iteration 696 took 0ns
iteration 697 took 0ns
iteration 698 took 0ns
iteration 699 took 0ns
iteration 700 took 0ns
iteration 701 took 0ns
iteration 702 took 341ns
iteration 703 took 0ns
iteration 704 took 0ns
iteration 705 took 0ns
iteration 706 took 0ns
iteration 707 took 0ns
iteration 708 took 0ns
iteration 709 took 0ns
iteration 710 took 0ns
iteration 711 took 0ns
iteration 712 took 0ns
iteration 713 took 342ns
iteration 714 took 0ns
iteration 715 took 0ns
iteration 716 took 0ns
iteration 717 took 0ns
iteration 718 took 0ns
iteration 719 took 0ns
iteration 720 took 342ns
iteration 721 took 0ns
iteration 722 took 0ns
iteration 723 took 0ns
iteration 724 took 0ns
iteration 725 took 0ns
iteration 726 took 0ns
iteration 727 took 341ns
iteration 728 took 0ns
iteration 729 took 0ns
iteration 730 took 341ns
iteration 731 took 0ns
iteration 732 took 0ns
iteration 733 took 0ns
iteration 734 took 341ns
iteration 735 took 0ns
iteration 736 took 0ns
iteration 737 took 341ns
iteration 738 took 0ns
iteration 739 took 0ns
iteration 740 took 0ns
iteration 741 took 341ns
iteration 742 took 0ns
iteration 743 took 0ns
iteration 744 took 0ns
iteration 745 took 341ns
iteration 746 took 0ns
iteration 747 took 0ns
iteration 748 took 342ns
iteration 749 took 0ns
iteration 750 took 0ns
iteration 751 took 0ns
iteration 752 took 0ns
iteration 753 took 0ns
iteration 754 took 342ns
iteration 755 took 0ns
iteration 756 took 0ns
iteration 757 took 0ns
iteration 758 took 0ns
iteration 759 took 0ns
iteration 760 took 342ns
iteration 761 took 0ns
iteration 762 took 0ns
iteration 763 took 342ns
iteration 764 took 0ns
iteration 765 took 0ns
iteration 766 took 0ns
iteration 767 took 0ns
iteration 768 took 0ns
iteration 769 took 0ns
iteration 770 took 0ns
iteration 771 took 0ns
iteration 772 took 341ns
iteration 773 took 0ns
iteration 774 took 0ns
iteration 775 took 0ns
iteration 776 took 341ns
iteration 777 took 0ns
iteration 778 took 0ns
iteration 779 took 0ns
iteration 780 took 0ns
iteration 781 took 0ns
iteration 782 took 0ns
iteration 783 took 0ns
iteration 784 took 0ns
iteration 785 took 0ns
iteration 786 took 341ns
iteration 787 took 342ns
iteration 788 took 0ns
iteration 789 took 0ns
iteration 790 took 342ns
iteration 791 took 0ns
iteration 792 took 0ns
iteration 793 took 0ns
iteration 794 took 341ns
iteration 795 took 0ns
iteration 796 took 0ns
iteration 797 took 0ns
iteration 798 took 0ns
iteration 799 took 0ns
iteration 800 took 0ns
iteration 801 took 0ns
iteration 802 took 0ns
iteration 803 took 0ns
iteration 804 took 0ns
iteration 805 took 341ns
iteration 806 took 0ns
iteration 807 took 0ns
iteration 808 took 341ns
iteration 809 took 342ns
iteration 810 took 0ns
iteration 811 took 0ns
iteration 812 took 0ns
iteration 813 took 0ns
iteration 814 took 0ns
iteration 815 took 342ns
iteration 816 took 341ns
iteration 817 took 0ns
iteration 818 took 0ns
iteration 819 took 341ns
iteration 820 took 0ns
iteration 821 took 341ns
iteration 822 took 342ns
iteration 823 took 0ns
iteration 824 took 342ns
iteration 825 took 0ns
iteration 826 took 0ns
iteration 827 took 0ns
iteration 828 took 342ns
iteration 829 took 0ns
iteration 830 took 0ns
iteration 831 took 0ns
iteration 832 took 0ns
iteration 833 took 0ns
iteration 834 took 0ns
iteration 835 took 0ns
iteration 836 took 0ns
iteration 837 took 0ns
iteration 838 took 0ns
iteration 839 took 342ns
iteration 840 took 0ns
iteration 841 took 0ns
iteration 842 took 341ns
iteration 843 took 0ns
iteration 844 took 0ns
iteration 845 took 0ns
iteration 846 took 0ns
iteration 847 took 342ns
iteration 848 took 0ns
iteration 849 took 341ns
iteration 850 took 0ns
iteration 851 took 0ns
iteration 852 took 341ns
iteration 853 took 342ns
iteration 854 took 0ns
iteration 855 took 0ns
iteration 856 took 0ns
iteration 857 took 0ns
iteration 858 took 341ns
iteration 859 took 0ns
iteration 860 took 0ns
iteration 861 took 0ns
iteration 862 took 0ns
iteration 863 took 0ns
iteration 864 took 0ns
iteration 865 took 0ns
iteration 866 took 0ns
iteration 867 took 0ns
iteration 868 took 0ns
iteration 869 took 0ns
iteration 870 took 0ns
iteration 871 took 0ns
iteration 872 took 0ns
iteration 873 took 342ns
iteration 874 took 0ns
iteration 875 took 0ns
iteration 876 took 0ns
iteration 877 took 341ns
iteration 878 took 0ns
iteration 879 took 341ns
iteration 880 took 0ns
iteration 881 took 342ns
iteration 882 took 0ns
iteration 883 took 0ns
iteration 884 took 0ns
iteration 885 took 0ns
iteration 886 took 341ns
iteration 887 took 0ns
iteration 888 took 0ns
iteration 889 took 0ns
iteration 890 took 0ns
iteration 891 took 341ns
iteration 892 took 0ns
iteration 893 took 341ns
iteration 894 took 0ns
iteration 895 took 342ns
iteration 896 took 0ns
iteration 897 took 0ns
iteration 898 took 0ns
iteration 899 took 0ns
iteration 900 took 0ns
iteration 901 took 0ns
iteration 902 took 342ns
iteration 903 took 0ns
iteration 904 took 0ns
iteration 905 took 341ns
iteration 906 took 0ns
iteration 907 took 0ns
iteration 908 took 341ns
iteration 909 took 0ns
iteration 910 took 341ns
iteration 911 took 0ns
iteration 912 took 0ns
iteration 913 took 0ns
iteration 914 took 0ns
iteration 915 took 342ns
iteration 916 took 0ns
iteration 917 took 0ns
iteration 918 took 0ns
iteration 919 took 0ns
iteration 920 took 341ns
iteration 921 took 0ns
iteration 922 took 0ns
iteration 923 took 341ns
iteration 924 took 0ns
iteration 925 took 0ns
iteration 926 took 0ns
iteration 927 took 341ns
iteration 928 took 0ns
iteration 929 took 0ns
iteration 930 took 0ns
iteration 931 took 0ns
iteration 932 took 0ns
iteration 933 took 342ns
iteration 934 took 0ns
iteration 935 took 0ns
iteration 936 took 0ns
iteration 937 took 0ns
iteration 938 took 0ns
iteration 939 took 0ns
iteration 940 took 342ns
iteration 941 took 0ns
iteration 942 took 0ns
iteration 943 took 0ns
iteration 944 took 0ns
iteration 945 took 0ns
iteration 946 took 0ns
iteration 947 took 0ns
iteration 948 took 0ns
iteration 949 took 341ns
iteration 950 took 0ns
iteration 951 took 0ns
iteration 952 took 0ns
iteration 953 took 0ns
iteration 954 took 0ns
iteration 955 took 0ns
iteration 956 took 0ns
iteration 957 took 0ns
iteration 958 took 0ns
iteration 959 took 0ns
iteration 960 took 0ns
iteration 961 took 0ns
iteration 962 took 341ns
iteration 963 took 342ns
iteration 964 took 0ns
iteration 965 took 0ns
iteration 966 took 0ns
iteration 967 took 0ns
iteration 968 took 0ns
iteration 969 took 0ns
iteration 970 took 0ns
iteration 971 took 0ns
iteration 972 took 341ns
iteration 973 took 0ns
iteration 974 took 0ns
iteration 975 took 0ns
iteration 976 took 0ns
iteration 977 took 342ns
iteration 978 took 341ns
iteration 979 took 342ns
iteration 980 took 0ns
iteration 981 took 0ns
iteration 982 took 341ns
iteration 983 took 342ns
iteration 984 took 0ns
iteration 985 took 0ns
iteration 986 took 0ns
iteration 987 took 0ns
iteration 988 took 0ns
iteration 989 took 0ns
iteration 990 took 0ns
iteration 991 took 0ns
iteration 992 took 0ns
iteration 993 took 342ns
iteration 994 took 0ns
iteration 995 took 0ns
iteration 996 took 0ns
iteration 997 took 0ns
iteration 998 took 0ns
iteration 999 took 0ns
```
