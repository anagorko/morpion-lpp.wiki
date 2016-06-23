# Solving Morpion 5D. Status

The 28 mixed integer problems are corresponding to bounding boxes listed in Table 1 in the Morpion 5D paper. We aim to prove the 82 bound or find a new record of 83 or 84. The bound 82 will be established once in the column "Bound" all cases will be marked as "82". The following list summarizes the current status of the computation. 

| # | Box | Status | Date | Bound | Comments | Log |
| :---: | :-------: | :---------: | :-------: | :-------: | :-------: | :-------: |
| 1. | (4,3,1,1) | DONE | Dec 2015 | **82** | | |
| 2. | (4,3,1,2) |  DONE | 22 Jun 2016 | **82** | 6 threads, 1562216 s | [log](https://github.com/anagorko/morpion-lpp/blob/master/src/solving5d/hard_cases/rect_4_3_1_2.log) |
| 3. | (4,3,1,3) |  DONE | 30/12/2015 | **82** | | |
| 4. | (4,2,1,2) |  DONE | Apr 2016 | **82** | | |
| 5. | (4,2,2,2) |  not started yet | - | 84 | | |
| 6. | (5,2,2,1) |  DONE | Apr 2016 | **82** | | |
| 7. | (5,2,1,2) |  DONE | Apr 2016 | **82** | | |
| 8. | (5,2,2,2) |  not started yet | - | 84 | | |
| 9. | (3,3,2,1) |  partial | 31/12/2015 | 83 | | |
| 10. | (3,3,2,2) |  not started yet | - | 84 | | |
| 11. | (4,3,2,1) |  not started yet | - | 84 | | |
| 12. | (4,3,3,1) |  not started yet | - | 84 | | |
| 13. | (4,3,2,2) |  not started yet | - | 84 | | |
| 14. | (4,3,2,3) |  DONE | 29 Apr 2016 | **82** | 6 threads, 150000 s| [log](https://github.com/anagorko/morpion-lpp/blob/master/src/solving5d/hard_cases/rect_4_3_2_3.log)|
| 15. | (4,3,0,2) |  DONE | Apr 2016 | **82** | | |
| 16. | (3,2,1,2) |  DONE | Dec 2015 | **82** | | |
| 17. | (3,2,2,2) |  interrupted | - | 83 | | |
| 18. | (5,2,1,1) |  DONE | 27 Apr 2016 | **82** | 6 threads, 3138 s | [log](https://github.com/anagorko/morpion-lpp/blob/master/src/solving5d/hard_cases/rect_5_2_1_1.log)|
| 19. | (3,3,3,1) |  not started yet | - | 83 | | |
| 20. | (4,3,3,2) |  DONE | 23 Jun 2016 | **82** | 6 threads, 59525 s | [log](https://github.com/anagorko/morpion-lpp/blob/master/src/solving5d/hard_cases/rect_4_3_3_2.log) |
| 21. | (5,3,1,1) |  DONE | 3 Jun 2016 | **82** | 6 threads, 2178 s | [log](https://github.com/anagorko/morpion-lpp/blob/master/src/solving5d/hard_cases/rect_5_3_1_1.log)|
| 22. | (5,3,1,2) |  DONE | 3 Jun 2016 | **82** | 6 threads, 30980 s | [log](https://github.com/anagorko/morpion-lpp/blob/master/src/solving5d/hard_cases/rect_5_3_1_2.log)|
| 23. | (4,3,0,3) |  DONE | 3 Jun 2016 | **82** | 6 threads, 21630 s | [log](https://github.com/anagorko/morpion-lpp/blob/master/src/solving5d/hard_cases/rect_4_3_0_3.log)|
| 24. | (4,4,1,0) |  DONE | 27 Apr 2016 | **82** | 6 threads, 1603 s | [log](https://github.com/anagorko/morpion-lpp/blob/master/src/solving5d/hard_cases/rect_4_4_1_0.log)|
| 25. | (4,4,2,0) |  DONE | 3 Jun 2016 | **82** | 6 threads, 3005 s | [log](https://github.com/anagorko/morpion-lpp/blob/master/src/solving5d/hard_cases/rect_4_4_2_0.log)|
| 26. | (4,4,1,1) |  DONE | 3 Jun 2016 | **82** | 6 threads, 14545 s | [log](https://github.com/anagorko/morpion-lpp/blob/master/src/solving5d/hard_cases/rect_4_4_1_1.log) |
| 27. | (4,4,2,1) |  DONE | 2 Jun 2016 | **82** | 6 threads, 20305 s | [log](https://github.com/anagorko/morpion-lpp/blob/master/src/solving5d/hard_cases/rect_4_4_2_1.log) |
| 28. | (4,4,3,1) |  DONE | 27 Apr 2016 | **82** | 6 threads, 24610 s | [log](https://github.com/anagorko/morpion-lpp/blob/master/src/solving5d/hard_cases/rect_4_4_3_1.log)|