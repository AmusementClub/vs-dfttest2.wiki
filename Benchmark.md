## v2
`dfttest(gray16_1080p, slocation=[0.0, 1.0, 1.0, 10.0], backend=Backend.NVRTC())`, [AmusementClub Tools 2022H2b3p](https://github.com/AmusementClub/tools/releases/tag/2022H2b3p)

data format: fps / memory

### single stream
Comparing to v1 (`backend=Backend.cuFFT(in_place=False)`):
| ID  |       tbsize=1      |       tbsize=3      |       tbsize=5       |       tbsize=7      |    device   |
|:---:|:-------------------:|:-------------------:|:--------------------:|:-------------------:|:-----------:|
|  1  | 651/848 -> 1133/552 | 196/1693 -> 423/821 | 120/2537 -> 246/1089 | 86/3380 -> 118/1356 |  A100 80GB  |
|  2  | 214/682 ->  661/386 |  60/1527 -> 304/655 |  36/2371 -> 186/ 923 | 26/3214 ->  44/1190 |     A10G    |
|  3  | 293/740 ->  709/444 |  86/1585 -> 276/713 |  53/2429 -> 151/ 981 | 38/3272 ->  35/1248 |  V100 32GB  |
|  4  | 297/689 ->  395/306 |  83/1546 -> 195/674 |  52/2390 -> 122/1101 | 39/3232 ->  44/1361 |    3090*    |
|  5  | 104/535 ->  359/238 |  28/1379 -> 134/507 |  17/2223 ->  74/ 775 | 12/3066 ->  20/1042 |      T4     |
|  6  |  82/583 ->  437/291 |  24/1428 -> 105/560 |  14/2272 ->  45/ 828 | 10/3115 ->  11/1095 |     P40     |

(*) limited by PCI-E bandwidth

### multiple streams
| ID  |  tbsize=1  |   tbsize=3  |  tbsize=5  |  tbsize=7  |         device        |
|:---:|:----------:|:-----------:|:----------:|:----------:|:---------------------:|
|  1  |  1995/824  |   636/1629  |  349/2433  |  135/3232  | A100 80GB (3 streams) |
|  2  |  1654/688  |   596/1225  |  331/1761  |  130/2294  | A100 80GB (2 streams) |
|  3  |   970/522  |   448/1059  |  258/1595  |   40/2128  |    A10G (2 streams)   |
|  4  |  1041/580  |   371/1117  |  208/1653  |   37/2186  | V100 80GB (2 streams) |
|  5  |   445/374  |   170/ 911  |   82/1447  |   21/1980  |     T4 (2 streams)    |
|  6  |   631/437  |   119/ 964  |   48/1150  |   11/2033  |    P40 (2 streams)    |

### config
1. NVIDIA A100-SXM4-80GB, driver 516.94, windows server 2022, dfttest2 v2 `NVRTC`
2. NVIDIA V100-SXM2-32GB, driver 516.94, windows server 2022, dfttest2 v2 `NVRTC`
3. NVIDIA RTX 3090, driver 516.59, windows 10 ltsc 2021, dfttest2 v2 `NVRTC`
4. NVIDIA A10G, driver 516.94, windows server 2022, dfttest2 v2 `NVRTC`
5. NVIDIA T4, driver 516.94, windows server 2022, dfttest2 v2 `NVRTC`
6. NVIDIA P40, driver 516.94, windows server 2019, dfttest2 v2 `NVRTC`

## v1
`dfttest(gray16_1080p, slocation=[0.0, 1.0, 1.0, 10.0])`, [AmusementClub Tools 2022H2b3p](https://github.com/AmusementClub/tools/releases/tag/2022H2b3p)

data format: (`out-of-place` fps / memory (`in-place` fps / memory))
| ID  |      tbsize=1      |      tbsize=3       |      tbsize=5       |      tbsize=7      |    device   |
|:---:|:------------------:|:-------------------:|:-------------------:|:------------------:|:-----------:|
|  1  | 651/ 848 (587/718) | 196/1693 (177/1303) | 120/2537 (107/1887) |  86/3380 (77/2472) |  A100 80GB  |
|  2  | 317/ 658 (297/528) |  95/1503 ( 89/1113) |  58/2347 ( 54/1697) |  42/3190 (39/2282) |     A30     |
|  3  | 293/ 740 (272/610) |  86/1585 ( 80/1195) |  53/2429 ( 47/1779) |  38/3272 (34/2364) |  V100 32GB  |
|  4  | 297/ 689 (253/572) |  83/1546 ( 83/1156) |  52/2390 ( 53/1740) |  39/3232 (39/2324) |     3090    |
|  5  | 257/ 698 (230/568) |  78/1542 ( 73/1152) |  48/2386 ( 45/1736) |  35/3228 (32/2320) |    A6000    |
|  6  | 251/ 639 (235/511) |  76/1485 ( 76/1095) |  47/2227 ( 47/1679) |  35/3171 (34/2263) |    A5000    |
|  7  | 237/ 694 (212/564) |  68/1539 ( 62/1149) |  41/2383 ( 37/1733) |  30/3226 (27/2318) |     A40     |
|  8  | 214/ 682 (193/552) |  60/1527 ( 55/1137) |  36/2371 ( 33/1721) |  26/3214 (23/2306) |     A10G    |
|  9  | 184/ 589 (162/458) |  54/1433 ( 50/1042) |  33/2276 ( 31/1626) |  24/3018 (22/2210) |   2080 Ti   |
| 10  | 113/ 578 ( 97/447) |  36/1422 ( 29/1021) |  22/2266 ( 18/1605) |  16/3107 (13/2199) |   1080 Ti   |
| 11  | 104/ 535 (100/404) |  28/1379 ( 27/ 989) |  17/2223 ( 16/1573) |  12/3066 (12/2158) |      T4     |
| 12  | 276/3980           |  87/3854            |  53/4513            |  38/4919           |     Zen3    |
| 13  | 251/1615           |  72/2157            |  47/2705            |  33/3317           |     Zen3    |
| 14  | 234/1593           |  70/2175            |  40/2791            |  29/3322           |   IceLake   |
| 15  | 218/3194           |  61/3805            |  39/4411            |  27/4974           |   IceLake   |
| 16  | 180/1170           |  56/1626            |  30/2059            |  21/2521           |  CooperLake |
| 17  | 180/2554           |  53/2849            |  32/3263            |  23/3716           |  CooperLake |

### config
1. NVIDIA A100-SXM4-80GB, driver 516.31, windows server 2022, dfttest2 v1
2. NVIDIA A30, driver 516.31, windows 10 ltsc 2021, dfttest2 v1
3. NVIDIA V100-SXM2-32GB, driver 516.31, windows server 2022, dfttest2 v1
4. NVIDIA RTX 3090, driver 516.59, windows 10 ltsc 2021, dfttest2 v1
5. NVIDIA A40, driver 516.31, windows 10 ltsc 2021, dfttest2 v1
6. NVIDIA A6000, driver 516.59, windows 10 ltsc 2021, dfttest2 v1
6. NVIDIA A5000, driver 516.59, windows 10 ltsc 2021, dfttest2 v1
7. NVIDIA A10G, driver 516.31, windows server 2022, dfttest2 v1
8. NVIDIA RTX 2080 Ti, driver 516.59, windows 10 ltsc 2021, dfttest2 v1
9. NVIDIA GTX 1080 Ti, driver 516.59, windows 10 ltsc 2021, dfttest2 v1
10. NVIDIA T4, driver 516.31, windows server 2022, dfttest2 v1
11. AMD EPYC Zen3 32C, windows server 2022, [neo_DFTTest r7](https://github.com/HomeOfAviSynthPlusEvolution/neo_DFTTest/releases/tag/r7)
12. AMD EPYC Zen3 32C, windows server 2022, [VapourSynth DFTTest v7](https://github.com/AmusementClub/VapourSynth-DFTTest/releases/tag/r7.AC)
13. Intel Ice Lake 32C, windows server 2022, [VapourSynth DFTTest v7](https://github.com/AmusementClub/VapourSynth-DFTTest/releases/tag/r7.AC)
14. Intel Ice Lake 32C, windows server 2022, [neo_DFTTest r7](https://github.com/HomeOfAviSynthPlusEvolution/neo_DFTTest/releases/tag/r7)
15. Intel Cooper Lake 24C, windows server 2022, [VapourSynth DFTTest v7](https://github.com/AmusementClub/VapourSynth-DFTTest/releases/tag/r7.AC)
16. Intel Cooper Lake 24C, windows server 2022, [neo_DFTTest r7](https://github.com/HomeOfAviSynthPlusEvolution/neo_DFTTest/releases/tag/r7)