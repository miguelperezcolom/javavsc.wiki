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
  
I did not expected java to win so soon, but there it is.


## Full c++ output

```
iteration 0 took 18709ns
iteration 1 took 18550ns
iteration 2 took 18241ns
iteration 3 took 18502ns
iteration 4 took 18463ns
iteration 5 took 18594ns
iteration 6 took 18651ns
iteration 7 took 18704ns
iteration 8 took 18572ns
iteration 9 took 17913ns
iteration 10 took 18387ns
iteration 11 took 18172ns
iteration 12 took 18341ns
iteration 13 took 18933ns
iteration 14 took 18543ns
iteration 15 took 18562ns
iteration 16 took 18634ns
iteration 17 took 18442ns
iteration 18 took 18639ns
iteration 19 took 18757ns
iteration 20 took 18470ns
iteration 21 took 18322ns
iteration 22 took 18349ns
iteration 23 took 18481ns
iteration 24 took 18667ns
iteration 25 took 18487ns
iteration 26 took 18698ns
iteration 27 took 18596ns
iteration 28 took 18452ns
iteration 29 took 18401ns
iteration 30 took 18408ns
iteration 31 took 18357ns
iteration 32 took 18465ns
iteration 33 took 18387ns
iteration 34 took 18367ns
iteration 35 took 18452ns
iteration 36 took 18495ns
iteration 37 took 18337ns
iteration 38 took 19269ns
iteration 39 took 19311ns
iteration 40 took 19349ns
iteration 41 took 18939ns
iteration 42 took 19357ns
iteration 43 took 18404ns
iteration 44 took 17868ns
iteration 45 took 17867ns
iteration 46 took 20531ns
iteration 47 took 17870ns
iteration 48 took 21952ns
iteration 49 took 17867ns
iteration 50 took 17906ns
iteration 51 took 18101ns
iteration 52 took 21990ns
iteration 53 took 21989ns
iteration 54 took 17872ns
iteration 55 took 17875ns
iteration 56 took 17865ns
iteration 57 took 21990ns
iteration 58 took 21953ns
iteration 59 took 18316ns
iteration 60 took 21695ns
iteration 61 took 17856ns
iteration 62 took 21909ns
iteration 63 took 17867ns
iteration 64 took 29983ns
iteration 65 took 19573ns
iteration 66 took 20099ns
iteration 67 took 20418ns
iteration 68 took 20192ns
iteration 69 took 20451ns
iteration 70 took 19531ns
iteration 71 took 19346ns
iteration 72 took 19739ns
iteration 73 took 20059ns
iteration 74 took 19587ns
iteration 75 took 19099ns
iteration 76 took 18526ns
iteration 77 took 18491ns
iteration 78 took 18637ns
iteration 79 took 18435ns
iteration 80 took 18576ns
iteration 81 took 18577ns
iteration 82 took 18449ns
iteration 83 took 19321ns
iteration 84 took 19505ns
iteration 85 took 19599ns
iteration 86 took 19645ns
iteration 87 took 19302ns
iteration 88 took 19308ns
iteration 89 took 19674ns
iteration 90 took 19526ns
iteration 91 took 19419ns
iteration 92 took 19077ns
iteration 93 took 20030ns
iteration 94 took 18561ns
iteration 95 took 18588ns
iteration 96 took 18610ns
iteration 97 took 18481ns
iteration 98 took 27098ns
iteration 99 took 19738ns
iteration 100 took 20189ns
iteration 101 took 35873ns
iteration 102 took 20241ns
iteration 103 took 28997ns
iteration 104 took 27706ns
iteration 105 took 19640ns
iteration 106 took 19494ns
iteration 107 took 29275ns
iteration 108 took 28983ns
iteration 109 took 19138ns
iteration 110 took 18989ns
iteration 111 took 19118ns
iteration 112 took 19102ns
iteration 113 took 19068ns
iteration 114 took 19205ns
iteration 115 took 19094ns
iteration 116 took 19209ns
iteration 117 took 19722ns
iteration 118 took 19782ns
iteration 119 took 20130ns
iteration 120 took 20157ns
iteration 121 took 20079ns
iteration 122 took 19958ns
iteration 123 took 19558ns
iteration 124 took 19617ns
iteration 125 took 20049ns
iteration 126 took 20307ns
iteration 127 took 19780ns
iteration 128 took 19570ns
iteration 129 took 19967ns
iteration 130 took 19891ns
iteration 131 took 19618ns
iteration 132 took 19902ns
iteration 133 took 19912ns
iteration 134 took 19786ns
iteration 135 took 20033ns
iteration 136 took 19640ns
iteration 137 took 19904ns
iteration 138 took 19833ns
iteration 139 took 19709ns
iteration 140 took 19865ns
iteration 141 took 19633ns
iteration 142 took 19914ns
iteration 143 took 19973ns
iteration 144 took 19733ns
iteration 145 took 19955ns
iteration 146 took 19101ns
iteration 147 took 19247ns
iteration 148 took 19673ns
iteration 149 took 20161ns
iteration 150 took 20172ns
iteration 151 took 19632ns
iteration 152 took 19824ns
iteration 153 took 20141ns
iteration 154 took 19585ns
iteration 155 took 20091ns
iteration 156 took 19971ns
iteration 157 took 19914ns
iteration 158 took 20000ns
iteration 159 took 19755ns
iteration 160 took 20177ns
iteration 161 took 19679ns
iteration 162 took 19633ns
iteration 163 took 19973ns
iteration 164 took 19561ns
iteration 165 took 19818ns
iteration 166 took 19472ns
iteration 167 took 19969ns
iteration 168 took 20141ns
iteration 169 took 19716ns
iteration 170 took 20188ns
iteration 171 took 19731ns
iteration 172 took 19581ns
iteration 173 took 19912ns
iteration 174 took 19758ns
iteration 175 took 20079ns
iteration 176 took 19620ns
iteration 177 took 20002ns
iteration 178 took 19761ns
iteration 179 took 19813ns
iteration 180 took 20034ns
iteration 181 took 19605ns
iteration 182 took 20155ns
iteration 183 took 19682ns
iteration 184 took 19868ns
iteration 185 took 19742ns
iteration 186 took 19836ns
iteration 187 took 19938ns
iteration 188 took 19506ns
iteration 189 took 20136ns
iteration 190 took 19685ns
iteration 191 took 20002ns
iteration 192 took 19606ns
iteration 193 took 19750ns
iteration 194 took 19827ns
iteration 195 took 19493ns
iteration 196 took 20092ns
iteration 197 took 19543ns
iteration 198 took 20107ns
iteration 199 took 19782ns
iteration 200 took 20043ns
iteration 201 took 19887ns
iteration 202 took 19797ns
iteration 203 took 19994ns
iteration 204 took 19922ns
iteration 205 took 19694ns
iteration 206 took 19927ns
iteration 207 took 19672ns
iteration 208 took 19879ns
iteration 209 took 19675ns
iteration 210 took 20130ns
iteration 211 took 19648ns
iteration 212 took 19917ns
iteration 213 took 19784ns
iteration 214 took 19665ns
iteration 215 took 19913ns
iteration 216 took 19465ns
iteration 217 took 19832ns
iteration 218 took 19911ns
iteration 219 took 19826ns
iteration 220 took 20048ns
iteration 221 took 19335ns
iteration 222 took 19875ns
iteration 223 took 19463ns
iteration 224 took 19910ns
iteration 225 took 19986ns
iteration 226 took 19855ns
iteration 227 took 20001ns
iteration 228 took 19648ns
iteration 229 took 20122ns
iteration 230 took 19583ns
iteration 231 took 19976ns
iteration 232 took 19694ns
iteration 233 took 19862ns
iteration 234 took 20040ns
iteration 235 took 19692ns
iteration 236 took 20126ns
iteration 237 took 19449ns
iteration 238 took 20087ns
iteration 239 took 19241ns
iteration 240 took 19510ns
iteration 241 took 19881ns
iteration 242 took 20124ns
iteration 243 took 19428ns
iteration 244 took 19724ns
iteration 245 took 20355ns
iteration 246 took 19470ns
iteration 247 took 19911ns
iteration 248 took 19868ns
iteration 249 took 19779ns
iteration 250 took 19918ns
iteration 251 took 19706ns
iteration 252 took 20145ns
iteration 253 took 19799ns
iteration 254 took 19998ns
iteration 255 took 19528ns
iteration 256 took 20278ns
iteration 257 took 19925ns
iteration 258 took 19890ns
iteration 259 took 19907ns
iteration 260 took 19669ns
iteration 261 took 19958ns
iteration 262 took 19572ns
iteration 263 took 20078ns
iteration 264 took 19551ns
iteration 265 took 19993ns
iteration 266 took 19903ns
iteration 267 took 19146ns
iteration 268 took 19802ns
iteration 269 took 20128ns
iteration 270 took 19784ns
iteration 271 took 19680ns
iteration 272 took 20299ns
iteration 273 took 19523ns
iteration 274 took 20221ns
iteration 275 took 19741ns
iteration 276 took 19650ns
iteration 277 took 19775ns
iteration 278 took 19641ns
iteration 279 took 19883ns
iteration 280 took 19655ns
iteration 281 took 20033ns
iteration 282 took 19515ns
iteration 283 took 19771ns
iteration 284 took 19611ns
iteration 285 took 19075ns
iteration 286 took 19902ns
iteration 287 took 20017ns
iteration 288 took 19680ns
iteration 289 took 20043ns
iteration 290 took 20023ns
iteration 291 took 19713ns
iteration 292 took 20030ns
iteration 293 took 19542ns
iteration 294 took 19982ns
iteration 295 took 19725ns
iteration 296 took 19914ns
iteration 297 took 19946ns
iteration 298 took 19482ns
iteration 299 took 20015ns
iteration 300 took 19895ns
iteration 301 took 19788ns
iteration 302 took 19619ns
iteration 303 took 19466ns
iteration 304 took 19900ns
iteration 305 took 19786ns
iteration 306 took 19867ns
iteration 307 took 20098ns
iteration 308 took 19611ns
iteration 309 took 20107ns
iteration 310 took 19503ns
iteration 311 took 19885ns
iteration 312 took 19846ns
iteration 313 took 19809ns
iteration 314 took 19950ns
iteration 315 took 19980ns
iteration 316 took 19936ns
iteration 317 took 19544ns
iteration 318 took 20111ns
iteration 319 took 19143ns
iteration 320 took 19748ns
iteration 321 took 20004ns
iteration 322 took 19505ns
iteration 323 took 19851ns
iteration 324 took 19488ns
iteration 325 took 20108ns
iteration 326 took 20053ns
iteration 327 took 19560ns
iteration 328 took 19754ns
iteration 329 took 19621ns
iteration 330 took 20187ns
iteration 331 took 19594ns
iteration 332 took 20335ns
iteration 333 took 19857ns
iteration 334 took 19915ns
iteration 335 took 19575ns
iteration 336 took 19263ns
iteration 337 took 19822ns
iteration 338 took 19731ns
iteration 339 took 20149ns
iteration 340 took 19507ns
iteration 341 took 19864ns
iteration 342 took 19980ns
iteration 343 took 19550ns
iteration 344 took 20082ns
iteration 345 took 19666ns
iteration 346 took 20092ns
iteration 347 took 19657ns
iteration 348 took 19848ns
iteration 349 took 20018ns
iteration 350 took 19614ns
iteration 351 took 20096ns
iteration 352 took 19550ns
iteration 353 took 19835ns
iteration 354 took 19964ns
iteration 355 took 19651ns
iteration 356 took 19702ns
iteration 357 took 19131ns
iteration 358 took 19282ns
iteration 359 took 19612ns
iteration 360 took 19986ns
iteration 361 took 20239ns
iteration 362 took 19432ns
iteration 363 took 20007ns
iteration 364 took 19795ns
iteration 365 took 19741ns
iteration 366 took 20056ns
iteration 367 took 19701ns
iteration 368 took 20112ns
iteration 369 took 19790ns
iteration 370 took 19417ns
iteration 371 took 18957ns
iteration 372 took 29876ns
iteration 373 took 66087ns
iteration 374 took 19795ns
iteration 375 took 19952ns
iteration 376 took 19630ns
iteration 377 took 19725ns
iteration 378 took 19740ns
iteration 379 took 19717ns
iteration 380 took 20082ns
iteration 381 took 19558ns
iteration 382 took 34193ns
iteration 383 took 19593ns
iteration 384 took 19479ns
iteration 385 took 19017ns
iteration 386 took 19092ns
iteration 387 took 19782ns
iteration 388 took 19811ns
iteration 389 took 19992ns
iteration 390 took 19223ns
iteration 391 took 19299ns
iteration 392 took 19365ns
iteration 393 took 19843ns
iteration 394 took 19160ns
iteration 395 took 19413ns
iteration 396 took 19459ns
iteration 397 took 19623ns
iteration 398 took 19881ns
iteration 399 took 20042ns
iteration 400 took 19762ns
iteration 401 took 20305ns
iteration 402 took 19609ns
iteration 403 took 19391ns
iteration 404 took 19379ns
iteration 405 took 20328ns
iteration 406 took 20351ns
iteration 407 took 19517ns
iteration 408 took 19565ns
iteration 409 took 19885ns
iteration 410 took 22015ns
iteration 411 took 19771ns
iteration 412 took 19634ns
iteration 413 took 19527ns
iteration 414 took 19939ns
iteration 415 took 19425ns
iteration 416 took 20205ns
iteration 417 took 19885ns
iteration 418 took 19604ns
iteration 419 took 19771ns
iteration 420 took 19539ns
iteration 421 took 19883ns
iteration 422 took 20885ns
iteration 423 took 20009ns
iteration 424 took 20953ns
iteration 425 took 20633ns
iteration 426 took 20240ns
iteration 427 took 19887ns
iteration 428 took 20439ns
iteration 429 took 19433ns
iteration 430 took 20099ns
iteration 431 took 19693ns
iteration 432 took 19073ns
iteration 433 took 20273ns
iteration 434 took 19772ns
iteration 435 took 22238ns
iteration 436 took 19562ns
iteration 437 took 20248ns
iteration 438 took 20353ns
iteration 439 took 19665ns
iteration 440 took 19792ns
iteration 441 took 19369ns
iteration 442 took 19627ns
iteration 443 took 19690ns
iteration 444 took 18954ns
iteration 445 took 19394ns
iteration 446 took 19196ns
iteration 447 took 19081ns
iteration 448 took 19002ns
iteration 449 took 18983ns
iteration 450 took 19415ns
iteration 451 took 19877ns
iteration 452 took 18937ns
iteration 453 took 18696ns
iteration 454 took 19486ns
iteration 455 took 19670ns
iteration 456 took 19361ns
iteration 457 took 19689ns
iteration 458 took 19330ns
iteration 459 took 19709ns
iteration 460 took 28453ns
iteration 461 took 18893ns
iteration 462 took 18625ns
iteration 463 took 19011ns
iteration 464 took 18902ns
iteration 465 took 18919ns
iteration 466 took 18877ns
iteration 467 took 19045ns
iteration 468 took 18922ns
iteration 469 took 18647ns
iteration 470 took 18911ns
iteration 471 took 18965ns
iteration 472 took 19128ns
iteration 473 took 18757ns
iteration 474 took 18917ns
iteration 475 took 18775ns
iteration 476 took 18943ns
iteration 477 took 18827ns
iteration 478 took 18966ns
iteration 479 took 18689ns
iteration 480 took 20705ns
iteration 481 took 20687ns
iteration 482 took 20499ns
iteration 483 took 125513ns
iteration 484 took 20180ns
iteration 485 took 20319ns
iteration 486 took 20366ns
iteration 487 took 20076ns
iteration 488 took 19941ns
iteration 489 took 20353ns
iteration 490 took 20530ns
iteration 491 took 20286ns
iteration 492 took 20012ns
iteration 493 took 19717ns
iteration 494 took 19681ns
iteration 495 took 19593ns
iteration 496 took 20402ns
iteration 497 took 19898ns
iteration 498 took 20030ns
iteration 499 took 19958ns
iteration 500 took 20193ns
iteration 501 took 21039ns
iteration 502 took 20123ns
iteration 503 took 21007ns
iteration 504 took 20452ns
iteration 505 took 20086ns
iteration 506 took 21238ns
iteration 507 took 20703ns
iteration 508 took 22300ns
iteration 509 took 21374ns
iteration 510 took 21565ns
iteration 511 took 21314ns
iteration 512 took 21356ns
iteration 513 took 21496ns
iteration 514 took 21487ns
iteration 515 took 20125ns
iteration 516 took 21516ns
iteration 517 took 20582ns
iteration 518 took 20691ns
iteration 519 took 20386ns
iteration 520 took 20113ns
iteration 521 took 20436ns
iteration 522 took 20307ns
iteration 523 took 20163ns
iteration 524 took 20092ns
iteration 525 took 20202ns
iteration 526 took 20304ns
iteration 527 took 20180ns
iteration 528 took 20191ns
iteration 529 took 20143ns
iteration 530 took 20084ns
iteration 531 took 20092ns
iteration 532 took 20175ns
iteration 533 took 20294ns
iteration 534 took 19708ns
iteration 535 took 20374ns
iteration 536 took 19695ns
iteration 537 took 19725ns
iteration 538 took 19764ns
iteration 539 took 19927ns
iteration 540 took 19620ns
iteration 541 took 19690ns
iteration 542 took 19683ns
iteration 543 took 19292ns
iteration 544 took 19576ns
iteration 545 took 19367ns
iteration 546 took 19713ns
iteration 547 took 19475ns
iteration 548 took 19792ns
iteration 549 took 19911ns
iteration 550 took 19779ns
iteration 551 took 19710ns
iteration 552 took 19255ns
iteration 553 took 30005ns
iteration 554 took 19436ns
iteration 555 took 20058ns
iteration 556 took 19702ns
iteration 557 took 19369ns
iteration 558 took 19405ns
iteration 559 took 19800ns
iteration 560 took 19771ns
iteration 561 took 20045ns
iteration 562 took 20127ns
iteration 563 took 19732ns
iteration 564 took 19627ns
iteration 565 took 19384ns
iteration 566 took 19641ns
iteration 567 took 19510ns
iteration 568 took 19571ns
iteration 569 took 19485ns
iteration 570 took 19511ns
iteration 571 took 20074ns
iteration 572 took 20649ns
iteration 573 took 19585ns
iteration 574 took 19823ns
iteration 575 took 19509ns
iteration 576 took 19898ns
iteration 577 took 19793ns
iteration 578 took 19493ns
iteration 579 took 19749ns
iteration 580 took 19077ns
iteration 581 took 19940ns
iteration 582 took 20073ns
iteration 583 took 19659ns
iteration 584 took 19867ns
iteration 585 took 20035ns
iteration 586 took 19403ns
iteration 587 took 19797ns
iteration 588 took 19756ns
iteration 589 took 19304ns
iteration 590 took 20119ns
iteration 591 took 19802ns
iteration 592 took 19880ns
iteration 593 took 19787ns
iteration 594 took 19768ns
iteration 595 took 19947ns
iteration 596 took 19445ns
iteration 597 took 19978ns
iteration 598 took 19575ns
iteration 599 took 19252ns
iteration 600 took 19879ns
iteration 601 took 19520ns
iteration 602 took 19366ns
iteration 603 took 19815ns
iteration 604 took 19917ns
iteration 605 took 19552ns
iteration 606 took 19536ns
iteration 607 took 19662ns
iteration 608 took 19935ns
iteration 609 took 19654ns
iteration 610 took 19997ns
iteration 611 took 20474ns
iteration 612 took 19718ns
iteration 613 took 19642ns
iteration 614 took 19840ns
iteration 615 took 19368ns
iteration 616 took 19778ns
iteration 617 took 19562ns
iteration 618 took 19608ns
iteration 619 took 19572ns
iteration 620 took 19297ns
iteration 621 took 19662ns
iteration 622 took 19693ns
iteration 623 took 19762ns
iteration 624 took 19450ns
iteration 625 took 19546ns
iteration 626 took 19436ns
iteration 627 took 19387ns
iteration 628 took 19667ns
iteration 629 took 19498ns
iteration 630 took 19616ns
iteration 631 took 20131ns
iteration 632 took 19520ns
iteration 633 took 19761ns
iteration 634 took 19533ns
iteration 635 took 19720ns
iteration 636 took 19305ns
iteration 637 took 19857ns
iteration 638 took 19893ns
iteration 639 took 19886ns
iteration 640 took 19578ns
iteration 641 took 19409ns
iteration 642 took 20541ns
iteration 643 took 19383ns
iteration 644 took 19532ns
iteration 645 took 19982ns
iteration 646 took 19578ns
iteration 647 took 19845ns
iteration 648 took 20138ns
iteration 649 took 19972ns
iteration 650 took 19269ns
iteration 651 took 19908ns
iteration 652 took 19446ns
iteration 653 took 19323ns
iteration 654 took 19725ns
iteration 655 took 19678ns
iteration 656 took 20353ns
iteration 657 took 19957ns
iteration 658 took 19022ns
iteration 659 took 19276ns
iteration 660 took 34039ns
iteration 661 took 20897ns
iteration 662 took 19233ns
iteration 663 took 19719ns
iteration 664 took 19548ns
iteration 665 took 19014ns
iteration 666 took 19825ns
iteration 667 took 20315ns
iteration 668 took 19506ns
iteration 669 took 19157ns
iteration 670 took 19108ns
iteration 671 took 19181ns
iteration 672 took 20245ns
iteration 673 took 19807ns
iteration 674 took 20739ns
iteration 675 took 19555ns
iteration 676 took 19519ns
iteration 677 took 20288ns
iteration 678 took 19497ns
iteration 679 took 19713ns
iteration 680 took 20129ns
iteration 681 took 19102ns
iteration 682 took 19523ns
iteration 683 took 19811ns
iteration 684 took 19483ns
iteration 685 took 19936ns
iteration 686 took 19778ns
iteration 687 took 19652ns
iteration 688 took 19591ns
iteration 689 took 20441ns
iteration 690 took 19453ns
iteration 691 took 19701ns
iteration 692 took 19986ns
iteration 693 took 19453ns
iteration 694 took 19720ns
iteration 695 took 18933ns
iteration 696 took 19947ns
iteration 697 took 19137ns
iteration 698 took 19398ns
iteration 699 took 19647ns
iteration 700 took 19165ns
iteration 701 took 19762ns
iteration 702 took 18972ns
iteration 703 took 19328ns
iteration 704 took 19032ns
iteration 705 took 19958ns
iteration 706 took 19489ns
iteration 707 took 19774ns
iteration 708 took 19680ns
iteration 709 took 19456ns
iteration 710 took 19298ns
iteration 711 took 19805ns
iteration 712 took 59580ns
iteration 713 took 29275ns
iteration 714 took 19092ns
iteration 715 took 18958ns
iteration 716 took 18853ns
iteration 717 took 19106ns
iteration 718 took 19015ns
iteration 719 took 18966ns
iteration 720 took 19547ns
iteration 721 took 19265ns
iteration 722 took 19092ns
iteration 723 took 19089ns
iteration 724 took 19204ns
iteration 725 took 19185ns
iteration 726 took 19096ns
iteration 727 took 18598ns
iteration 728 took 19236ns
iteration 729 took 19148ns
iteration 730 took 19041ns
iteration 731 took 19103ns
iteration 732 took 19057ns
iteration 733 took 19321ns
iteration 734 took 19071ns
iteration 735 took 19276ns
iteration 736 took 19039ns
iteration 737 took 19266ns
iteration 738 took 19191ns
iteration 739 took 19156ns
iteration 740 took 19127ns
iteration 741 took 18846ns
iteration 742 took 18959ns
iteration 743 took 19173ns
iteration 744 took 19724ns
iteration 745 took 18941ns
iteration 746 took 18862ns
iteration 747 took 18828ns
iteration 748 took 19289ns
iteration 749 took 19138ns
iteration 750 took 18983ns
iteration 751 took 19132ns
iteration 752 took 19070ns
iteration 753 took 18855ns
iteration 754 took 19192ns
iteration 755 took 19201ns
iteration 756 took 19127ns
iteration 757 took 19661ns
iteration 758 took 19037ns
iteration 759 took 19148ns
iteration 760 took 19192ns
iteration 761 took 19324ns
iteration 762 took 19102ns
iteration 763 took 19253ns
iteration 764 took 19402ns
iteration 765 took 19218ns
iteration 766 took 19297ns
iteration 767 took 19348ns
iteration 768 took 19176ns
iteration 769 took 19297ns
iteration 770 took 19171ns
iteration 771 took 19005ns
iteration 772 took 19385ns
iteration 773 took 19288ns
iteration 774 took 19487ns
iteration 775 took 20276ns
iteration 776 took 19342ns
iteration 777 took 19864ns
iteration 778 took 19833ns
iteration 779 took 19590ns
iteration 780 took 19206ns
iteration 781 took 19163ns
iteration 782 took 19399ns
iteration 783 took 19642ns
iteration 784 took 19237ns
iteration 785 took 19298ns
iteration 786 took 19254ns
iteration 787 took 19266ns
iteration 788 took 19140ns
iteration 789 took 19352ns
iteration 790 took 19565ns
iteration 791 took 19137ns
iteration 792 took 19556ns
iteration 793 took 19409ns
iteration 794 took 19222ns
iteration 795 took 19299ns
iteration 796 took 19372ns
iteration 797 took 19102ns
iteration 798 took 19279ns
iteration 799 took 19057ns
iteration 800 took 18790ns
iteration 801 took 19494ns
iteration 802 took 20317ns
iteration 803 took 20302ns
iteration 804 took 19987ns
iteration 805 took 20512ns
iteration 806 took 20603ns
iteration 807 took 20603ns
iteration 808 took 20740ns
iteration 809 took 20718ns
iteration 810 took 20596ns
iteration 811 took 20756ns
iteration 812 took 20806ns
iteration 813 took 21367ns
iteration 814 took 20524ns
iteration 815 took 20141ns
iteration 816 took 20538ns
iteration 817 took 20389ns
iteration 818 took 20756ns
iteration 819 took 20315ns
iteration 820 took 21043ns
iteration 821 took 21136ns
iteration 822 took 21109ns
iteration 823 took 20389ns
iteration 824 took 20429ns
iteration 825 took 20727ns
iteration 826 took 20674ns
iteration 827 took 20502ns
iteration 828 took 20831ns
iteration 829 took 20009ns
iteration 830 took 20072ns
iteration 831 took 20567ns
iteration 832 took 20271ns
iteration 833 took 20514ns
iteration 834 took 19981ns
iteration 835 took 20178ns
iteration 836 took 20460ns
iteration 837 took 21001ns
iteration 838 took 20431ns
iteration 839 took 20198ns
iteration 840 took 20061ns
iteration 841 took 20065ns
iteration 842 took 20012ns
iteration 843 took 19326ns
iteration 844 took 19009ns
iteration 845 took 19637ns
iteration 846 took 19634ns
iteration 847 took 19611ns
iteration 848 took 19531ns
iteration 849 took 19923ns
iteration 850 took 19568ns
iteration 851 took 19304ns
iteration 852 took 19465ns
iteration 853 took 19190ns
iteration 854 took 20249ns
iteration 855 took 19861ns
iteration 856 took 19939ns
iteration 857 took 19482ns
iteration 858 took 19956ns
iteration 859 took 20073ns
iteration 860 took 20239ns
iteration 861 took 20112ns
iteration 862 took 19807ns
iteration 863 took 20067ns
iteration 864 took 20038ns
iteration 865 took 20172ns
iteration 866 took 19907ns
iteration 867 took 19318ns
iteration 868 took 19712ns
iteration 869 took 19784ns
iteration 870 took 19884ns
iteration 871 took 19814ns
iteration 872 took 20108ns
iteration 873 took 29011ns
iteration 874 took 19026ns
iteration 875 took 18955ns
iteration 876 took 19193ns
iteration 877 took 19130ns
iteration 878 took 19006ns
iteration 879 took 19289ns
iteration 880 took 19029ns
iteration 881 took 19253ns
iteration 882 took 19253ns
iteration 883 took 19167ns
iteration 884 took 19351ns
iteration 885 took 19180ns
iteration 886 took 19438ns
iteration 887 took 19266ns
iteration 888 took 19437ns
iteration 889 took 19536ns
iteration 890 took 19453ns
iteration 891 took 19404ns
iteration 892 took 19457ns
iteration 893 took 19360ns
iteration 894 took 19351ns
iteration 895 took 19520ns
iteration 896 took 19361ns
iteration 897 took 19353ns
iteration 898 took 19223ns
iteration 899 took 19108ns
iteration 900 took 19078ns
iteration 901 took 19255ns
iteration 902 took 19325ns
iteration 903 took 19357ns
iteration 904 took 19248ns
iteration 905 took 18906ns
iteration 906 took 19057ns
iteration 907 took 19155ns
iteration 908 took 19091ns
iteration 909 took 19041ns
iteration 910 took 19094ns
iteration 911 took 19325ns
iteration 912 took 19301ns
iteration 913 took 19183ns
iteration 914 took 19063ns
iteration 915 took 18950ns
iteration 916 took 19220ns
iteration 917 took 18967ns
iteration 918 took 19194ns
iteration 919 took 19016ns
iteration 920 took 19188ns
iteration 921 took 19076ns
iteration 922 took 19231ns
iteration 923 took 18970ns
iteration 924 took 19052ns
iteration 925 took 18926ns
iteration 926 took 19239ns
iteration 927 took 19311ns
iteration 928 took 20745ns
iteration 929 took 19821ns
iteration 930 took 18902ns
iteration 931 took 20801ns
iteration 932 took 20169ns
iteration 933 took 19187ns
iteration 934 took 20898ns
iteration 935 took 19117ns
iteration 936 took 19061ns
iteration 937 took 19407ns
iteration 938 took 19855ns
iteration 939 took 19383ns
iteration 940 took 20723ns
iteration 941 took 19835ns
iteration 942 took 19921ns
iteration 943 took 19946ns
iteration 944 took 19959ns
iteration 945 took 19131ns
iteration 946 took 19890ns
iteration 947 took 19986ns
iteration 948 took 19848ns
iteration 949 took 20015ns
iteration 950 took 20012ns
iteration 951 took 19921ns
iteration 952 took 20034ns
iteration 953 took 20004ns
iteration 954 took 19886ns
iteration 955 took 19844ns
iteration 956 took 19731ns
iteration 957 took 19974ns
iteration 958 took 19048ns
iteration 959 took 18807ns
iteration 960 took 19156ns
iteration 961 took 19697ns
iteration 962 took 19093ns
iteration 963 took 19477ns
iteration 964 took 19645ns
iteration 965 took 19637ns
iteration 966 took 19450ns
iteration 967 took 18670ns
iteration 968 took 19327ns
iteration 969 took 20650ns
iteration 970 took 20317ns
iteration 971 took 19055ns
iteration 972 took 19064ns
iteration 973 took 18867ns
iteration 974 took 18952ns
iteration 975 took 18934ns
iteration 976 took 18895ns
iteration 977 took 19039ns
iteration 978 took 19013ns
iteration 979 took 18968ns
iteration 980 took 19004ns
iteration 981 took 19058ns
iteration 982 took 19017ns
iteration 983 took 21861ns
iteration 984 took 20514ns
iteration 985 took 19348ns
iteration 986 took 19464ns
iteration 987 took 19809ns
iteration 988 took 20128ns
iteration 989 took 20010ns
iteration 990 took 19985ns
iteration 991 took 19853ns
iteration 992 took 20253ns
iteration 993 took 19815ns
iteration 994 took 20004ns
iteration 995 took 19956ns
iteration 996 took 19967ns
iteration 997 took 19947ns
iteration 998 took 20079ns
iteration 999 took 20169ns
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
