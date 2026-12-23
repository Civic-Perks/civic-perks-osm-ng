# Nigeria — OpenStreetMap places and cities

The named places and the cities of **Nigeria** (NG), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 91,333 places in 7 part(s) of this repository
- 22,965 cities, towns, villages and hamlets in 2 file(s) under `cities/`
- 1,538 transport stops and 14 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **77 cities**, **893 towns** and 21,995 smaller settlements, 22,965 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Aba | city | 5.1128 | 7.3651 |
| Abakaliki | city | 6.3209 | 8.1133 |
| Abeokuta | city | 7.1610 | 3.3480 |
| Abuja | city | 9.0643 | 7.4893 |
| Ado Ekiti | city | 7.6232 | 5.2227 |
| Afikpo | city | 5.8838 | 7.9372 |
| Akure | city | 7.2526 | 5.1933 |
| Asaba | city | 6.1859 | 6.7297 |
| Awe | city | 8.1118 | 9.1464 |
| Awka | city | 6.2190 | 7.0774 |
| Badagry | city | 6.4167 | 2.8846 |
| Bauchi | city | 10.3148 | 9.8454 |
| Benin City | city | 6.3331 | 5.6221 |
| Bida | city | 9.0833 | 6.0167 |
| Biu | city | 10.6146 | 12.1910 |
| Calabar | city | 4.9796 | 8.3374 |
| Doma | city | 8.3923 | 8.3566 |
| Dungass | city | 13.0635 | 9.3406 |
| Effurun | city | 5.5555 | 5.7850 |
| Ejigbo | city | 7.9000 | 4.3167 |
| Ekwulobia | city | 6.0238 | 7.0824 |
| Enugu | city | 6.4497 | 7.5137 |
| Epe | city | 6.5857 | 3.9757 |
| Gashua | city | 12.8728 | 11.0388 |
| Geidam | city | 12.8952 | 11.9265 |
| Guri | city | 12.7284 | 10.4198 |
| Hadejia | city | 12.4526 | 10.0419 |
| Ifẹ̀ | city | 7.4828 | 4.5605 |
| Ihiala | city | 5.8553 | 6.8601 |
| Ijagbo Offa | city | 8.1560 | 4.7227 |
| Ijebu-Ode | city | 6.8140 | 3.9152 |
| Ikeja | city | 6.6016 | 3.3516 |
| Ikorodu | city | 6.6191 | 3.5041 |
| Ikot Ekpene | city | 5.1820 | 7.7132 |
| Iléṣà | city | 7.6246 | 4.7415 |
| Ise - Ekiti | city | 7.4632 | 5.4281 |
| Jakusko | city | 12.3691 | 10.7745 |
| Jalingo | city | 8.8950 | 11.3600 |
| Jimeta | city | 9.2781 | 12.4528 |
| Jos | city | 9.9175 | 8.8979 |
| Kaduna | city | 10.5183 | 7.4360 |
| Kano | city | 11.9940 | 8.5220 |
| Katsina | city | 12.9894 | 7.6006 |
| Lafia | city | 8.4961 | 8.5148 |
| Lafia | city | 9.6519 | 11.8177 |
| Lagos | city | 6.4551 | 3.3942 |
| Lokoja | city | 7.8023 | 6.7430 |
| Maiduguri | city | 11.8395 | 13.1536 |
| Makurdi | city | 7.7313 | 8.5384 |
| Minna | city | 9.6187 | 6.5476 |
| Mubi | city | 10.2676 | 13.2644 |
| New Enugu Smart City | city | 6.4284 | 7.6375 |
| Nnewi | city | 6.0195 | 6.9172 |
| Nsukka | city | 6.8561 | 7.3927 |
| Ogbomosho | city | 8.1330 | 4.2500 |
| Oka-Akoko | city | 7.4586 | 5.8031 |
| Onitsha | city | 6.1462 | 6.8019 |
| Otukpa | city | 7.1365 | 7.6638 |
| Otukpo | city | 7.1913 | 8.1329 |
| Owerri | city | 5.4897 | 7.0342 |
| Owo | city | 7.1962 | 5.5868 |
| Port Harcourt | city | 4.7677 | 7.0188 |
| Potiskum | city | 11.7123 | 11.0763 |
| Sagamu | city | 6.8477 | 3.6441 |
| Sapele | city | 5.8948 | 5.6796 |
| Sokoto | city | 13.0611 | 5.2373 |
| Umuahia | city | 5.5324 | 7.4924 |
| Uyo | city | 5.0322 | 7.9248 |
| Warri | city | 5.5186 | 5.7480 |
| Wukari | city | 7.8705 | 9.7775 |
| Yenagoa | city | 4.9335 | 6.2748 |
| Yola | city | 9.2089 | 12.4802 |
| Zaria | city | 11.1135 | 7.7188 |
| Ìbàdàn | city | 7.3784 | 3.8972 |
| Ìlọrin | city | 8.4964 | 4.5480 |
| Òṣogbo | city | 7.7792 | 4.5539 |
| Ọ̀yọ́ | city | 7.8411 | 3.9315 |
| Aato | town | 7.8262 | 4.3423 |
| Aato | town | 7.8270 | 4.3427 |
| Abadam | town | 13.6175 | 13.2663 |
| Abaji | town | 8.4738 | 6.9440 |
| Abajikolo | town | 7.8681 | 7.5091 |
| Abajukolo | town | 7.8681 | 7.5091 |
| Abak | town | 4.9817 | 7.7904 |
| Abat | town | 4.6176 | 7.8637 |
| Abbi | town | 5.6733 | 6.2121 |
| Abeere | town | 7.7346 | 4.5088 |
| Abejukolo | town | 7.8681 | 7.5091 |
| Abeokuta | town | 7.1377 | 3.3657 |
| Abereke | town | 6.2448 | 4.6328 |
| Abigi | town | 6.4861 | 4.3960 |
| Abobo | town | 7.6367 | 6.3292 |
| Aboh | town | 5.4770 | 7.2712 |
| Aboh | town | 5.5485 | 6.5265 |
| Abonnema | town | 4.7243 | 6.7739 |
| Abraka | town | 5.7836 | 6.1005 |
| Abua | town | 4.8559 | 6.6458 |
| Abudu | town | 6.2949 | 6.0297 |
| Abule Egba | town | 6.6479 | 3.3046 |
| Abuochiche | town | 6.6991 | 8.9125 |
| Achalla | town | 6.3329 | 6.9899 |
| Achi | town | 6.1431 | 7.3673 |
| Achida | town | 13.1657 | 5.3945 |
| Adani | town | 6.7353 | 7.0156 |
| Adankolo | town | 7.8032 | 6.6963 |
| Adazi Nnukwu | town | 6.1066 | 7.0274 |
| Adefisan | town | 6.8060 | 3.9041 |
| Ado | town | 9.0122 | 7.6333 |
| Adoka | town | 7.4537 | 7.9785 |
| Afa | town | 6.6019 | 7.3235 |
| Afaha Ikot Ebak | town | 5.1271 | 7.6589 |
| Afaha Offiong | town | 4.8706 | 7.9080 |
| Afuze | town | 6.9691 | 6.0430 |
| Agaie | town | 9.0103 | 6.3178 |
| Agbani | town | 6.3111 | 7.5511 |
| Agbara | town | 6.5047 | 3.1005 |
| Agbarho | town | 5.5881 | 5.8664 |
| Agbele Town | town | 8.1641 | 4.9141 |
| Agbor | town | 6.2578 | 6.1822 |
| Agenebode | town | 7.1056 | 6.6969 |
| Ago Palace | town | 6.5030 | 3.3060 |
| Agoi Ibami | town | 5.7239 | 8.1761 |
| Agosa | town | 6.6721 | 2.7629 |
| Aguleri | town | 6.3323 | 6.8780 |
| Aguluzigbo | town | 6.0487 | 7.0337 |
| Ahoada | town | 5.0852 | 6.6470 |
| Aiyepe | town | 7.2631 | 4.6356 |
| Aiyetoro | town | 6.1048 | 4.7776 |
| Ajagba | town | 6.4236 | 4.9232 |
| Ajah | town | 6.4695 | 3.5624 |
| Ajalli | town | 6.0445 | 7.2107 |
| Ajaokuta | town | 7.5640 | 6.6291 |
| Ajasse Ipo | town | 8.2417 | 4.8110 |
| Aji | town | 5.7615 | 6.9165 |
| Ajingi | town | 11.9678 | 9.0366 |
| Ajio | town | 6.8056 | 9.2156 |
| Akabuka | town | 5.2353 | 6.6451 |
| Akankpa | town | 5.3123 | 8.3550 |
| Akassa | town | 4.3254 | 6.0660 |
| Akeze | town | 5.9175 | 7.6751 |
| Akinima | town | 5.0884 | 6.4699 |
| Akobo | town | 7.4344 | 3.9497 |
| Akokwa | town | 5.9087 | 7.1106 |
| Akpet Central | town | 5.6197 | 8.1018 |
| Akpugo | town | 6.3349 | 7.5827 |
| Akpuru | town | 5.9167 | 7.0833 |
| Aku Diewa | town | 6.6955 | 7.3392 |
| Akugba | town | 7.4617 | 5.7331 |
| Akwa Etiti | town | 6.0337 | 6.9656 |
| Akwanga | town | 8.9113 | 8.4080 |
| Akwete | town | 4.8866 | 7.3575 |
| Akwukwu Igbo | town | 6.3569 | 6.5912 |
| Ala | town | 6.7533 | 3.8787 |
| Alamoji | town | 7.6646 | 5.2480 |
| Alaro City | town | 6.5559 | 3.9564 |
| Alaro City | town | 6.5588 | 3.9450 |
| Alesa | town | 4.7856 | 7.1172 |
| Aliero | town | 12.2883 | 4.4707 |
| Alkamu | town | 13.1367 | 5.3731 |
| Alor | town | 6.0802 | 6.9651 |
| Amafuo | town | 5.8173 | 6.8977 |
| Amagunze | town | 6.3303 | 7.6517 |
| Amaigbo | town | 5.7292 | 7.1165 |
| Amaseri | town | 5.9139 | 7.8835 |
| Amassoma | town | 4.9699 | 6.1091 |
| Ambursa | town | 12.5078 | 4.3371 |
| Ammanawa | town | 12.9085 | 5.3108 |
| Amorka | town | 5.7556 | 6.8766 |
| Amukpe | town | 5.8608 | 5.7155 |
| Amurie | town | 5.6712 | 7.0145 |
| Anantigha | town | 4.9180 | 8.3253 |
| Anguwan Audu | town | 10.3439 | 11.9255 |
| Anguwan Gotogoto | town | 10.1003 | 12.0281 |
| Anguwar Babeto | town | 10.2194 | 12.0616 |
| Angwa A D | town | 10.4922 | 12.4166 |
| Anka | town | 12.1138 | 5.9243 |
| Ankpa | town | 7.4064 | 7.6280 |
| Apapa | town | 6.4469 | 3.3622 |
| ARAROMI OBO EKITI | town | 7.6885 | 5.3151 |
| Argungu | town | 12.7477 | 4.5267 |
| Armatawa | town | 11.6364 | 8.4044 |
| Arochukwu | town | 5.3876 | 7.9065 |
| Arogbo | town | 6.2600 | 4.9973 |
| Ashaka | town | 5.6339 | 6.4004 |
| Ashaka | town | 10.8853 | 11.5155 |
| Ashigashiya | town | 11.1356 | 13.8744 |
| Askira | town | 10.6517 | 12.9132 |
| Ata | town | 5.6136 | 7.1284 |
| Atan | town | 6.6605 | 3.0903 |
| Atanda | town | 8.3192 | 4.7352 |
| Atani | town | 6.0150 | 6.7472 |
| Atiba | town | 6.7909 | 3.8926 |
| Auchi | town | 7.0675 | 6.2677 |
| Awdan Ibola | town | 6.7790 | 2.7900 |
| Awgu | town | 6.0722 | 7.4777 |
| Awkuzu | town | 6.2320 | 6.9424 |
| Awoyaya | town | 6.4697 | 3.7046 |
| Awoye | town | 5.9241 | 4.9660 |
| Ayale | town | 7.6344 | 7.3191 |
| Ayangba | town | 7.5056 | 7.1764 |
| Ayegbaju | town | 7.7928 | 5.2947 |
| Azare | town | 11.6729 | 10.1918 |
| Azumini | town | 4.9453 | 7.4829 |
| Babana | town | 10.4337 | 3.8182 |
| Babura | town | 12.7726 | 9.0172 |
| Bacita | town | 9.0660 | 4.9577 |
| Baga | town | 13.0963 | 13.8216 |
| Bagudo | town | 11.4040 | 4.2278 |
| Bagwai | town | 12.1576 | 8.1357 |
| Baiomari | town | 12.7697 | 11.5100 |
| Baissa | town | 7.2318 | 10.6254 |
| Bajoga | town | 10.8522 | 11.4318 |
| Bakaji | town | 12.1304 | 7.8726 |
| Bakin Dogo | town | 11.8962 | 8.4573 |
| Bakin Ruwa | town | 11.9151 | 8.4625 |
| Balchumbi | town | 9.2315 | 10.8135 |
| Bama | town | 11.5235 | 13.6912 |
| Bambur | town | 9.3471 | 11.0395 |
| Banki | town | 11.2514 | 14.1482 |
| Bara | town | 10.4089 | 10.6040 |
| Bariga | town | 6.5407 | 3.3880 |
| Baro | town | 8.6148 | 6.4187 |
| Bauchi | town | 10.3169 | 9.8410 |
| Baure | town | 10.0491 | 11.9193 |
| Beli | town | 11.4423 | 7.8393 |
| Bende | town | 5.5593 | 7.6327 |
| Benisheikh | town | 11.8092 | 12.4915 |
| Bila Nkeki | town | 10.7742 | 12.8770 |
| Biliri | town | 9.8920 | 11.2158 |
| Bille | town | 4.5764 | 6.8879 |
| Birnin Gwari | town | 10.6624 | 6.5437 |
| Birnin Kebbi | town | 12.4573 | 4.2006 |
| Birnin Kudu | town | 11.4514 | 9.4774 |
| Bodinga | town | 12.8443 | 5.1464 |
| Bodo | town | 4.6266 | 7.2705 |
| Boi | town | 9.5683 | 9.4953 |
| Boje | town | 6.2728 | 8.9193 |
| Boju-Ega | town | 7.3482 | 8.0447 |
| Bolorunduro | town | 7.1662 | 4.9641 |
| Bomadi | town | 5.1586 | 5.9235 |
| Bonny | town | 4.4341 | 7.1754 |
| Bori | town | 4.6748 | 7.3656 |
| Boria | town | 9.4145 | 3.1591 |
| Bosso | town | 13.7001 | 13.3112 |
| Boudjouma | town | 10.1048 | 13.3182 |
| Brass | town | 4.3105 | 6.2411 |
| Buari | town | 8.2986 | 4.8552 |
| Buguma | town | 4.7349 | 6.8634 |
| Bula Bul (Tumbun Gini) | town | 13.4651 | 13.6585 |
| Bungudu | town | 12.2682 | 6.5540 |
| Buni Yadi | town | 11.2761 | 12.0077 |
| Bunza | town | 12.0874 | 4.0181 |
| Burari | town | 11.4699 | 13.7579 |
| Bure | town | 10.5238 | 10.3285 |
| Buruku | town | 10.6180 | 7.2331 |
| Burun Burun | town | 11.3908 | 8.7247 |
| Burutu | town | 5.3523 | 5.5079 |
| Bwala | town | 10.4599 | 12.1630 |
| Chaka Baba | town | 12.0917 | 8.6582 |
| Chibok | town | 10.8690 | 12.8480 |
| Chokocho | town | 4.9890 | 7.0510 |
| Chum | town | 9.7073 | 11.7172 |
| Creek Town | town | 4.9899 | 8.2754 |
| Dadin Kowa | town | 10.6988 | 8.6276 |
| Daga | town | 9.2739 | 6.9915 |
| Dakingari | town | 11.6450 | 4.0615 |
| Damasak | town | 13.1040 | 12.5106 |
| Damaturu | town | 11.7470 | 11.9608 |
| Dambatta | town | 12.4339 | 8.5151 |
| Damboa | town | 11.1507 | 12.7596 |
| Dandalama Cikin Gari | town | 12.1448 | 8.4631 |
| Dangar | town | 10.2731 | 11.3471 |
| Dange | town | 12.8522 | 5.3458 |
| Danladi Nasidi | town | 11.9349 | 8.6206 |
| Daura | town | 13.0359 | 8.3194 |
| Dawa | town | 12.6509 | 10.3752 |
| Dawakiji | town | 11.8655 | 8.7017 |
| Dawasa | town | 11.9781 | 10.9494 |
| Deba Fulani | town | 10.4247 | 11.3818 |
| Deba Kowa | town | 10.2881 | 11.5002 |
| Debasco | town | 6.7889 | 3.8913 |
| Degema | town | 4.7580 | 6.7680 |
| Dere | town | 4.6643 | 7.2721 |
| Difa | town | 10.3576 | 11.4292 |
| Dikenafai | town | 5.7702 | 7.1544 |
| Dikwa | town | 12.0348 | 13.9187 |
| Dilpurtu | town | 10.2300 | 12.9291 |
| Dirinbaji | town | 11.2462 | 5.4674 |
| Disina | town | 11.4823 | 9.9175 |
| Doguwa | town | 10.7332 | 8.5871 |
| Doho | town | 10.4331 | 11.2264 |
| Dong | town | 9.9512 | 11.6904 |
| Donga | town | 7.7197 | 10.0441 |
| Doro Gowon | town | 13.1173 | 13.8604 |
| Duke Town | town | 4.9667 | 8.3167 |
| Dukku | town | 10.8238 | 10.7722 |
| Dukul | town | 10.6052 | 11.3743 |
| Dumbulwa | town | 11.1247 | 11.4768 |
| Dundewa | town | 8.3910 | 10.5134 |
| Dutse | town | 11.6910 | 9.3391 |
| Dutsen Alhaji | town | 9.1400 | 7.3727 |
| Dutsin Ma | town | 12.4547 | 7.4958 |
| Eban | town | 9.6621 | 4.9067 |
| Eberi | town | 5.0895 | 7.2328 |
| Ebiaji Town | town | 6.2222 | 7.9945 |
| Ebocha | town | 5.4729 | 6.7207 |
| Edor-Abangork | town | 6.1971 | 8.6322 |
| Efferaya | town | 5.8647 | 8.7318 |
| Effium | town | 6.6308 | 8.0573 |
| Egbe | town | 6.7953 | 3.8949 |
| Egbe | town | 8.2168 | 5.5087 |
| Egede | town | 6.5479 | 7.3621 |
| Eggan | town | 8.7081 | 6.2990 |
| Egume | town | 7.4732 | 7.2490 |
| Egwa | town | 5.4819 | 5.7331 |
| Egwema | town | 4.3055 | 6.1910 |
| Eha Amufu | town | 6.6522 | 7.7684 |
| Ehor | town | 6.6154 | 5.9854 |
| Eika -Adagu | town | 7.6140 | 6.2737 |
| Eika-Adagu New Layout | town | 7.6107 | 6.2407 |
| Ejule | town | 7.3588 | 7.0994 |
| Ekeremor | town | 5.0552 | 5.7799 |
| Eket | town | 4.6421 | 7.9264 |
| ekiti state government territory | town | 7.6226 | 5.2131 |
| Eko Atlantic | town | 6.4131 | 3.4181 |
| Ekpoma | town | 6.7421 | 6.1390 |
| Eku | town | 5.7444 | 5.9891 |
| Ekuri | town | 5.8846 | 8.1213 |
| Eleh | town | 5.7588 | 6.9278 |
| Eleko | town | 6.4752 | 3.8457 |
| Elele | town | 5.1017 | 6.8142 |
| Elelenwo | town | 4.8499 | 7.0667 |
| Elile | town | 4.5365 | 7.7059 |
| Emohua | town | 4.8839 | 6.8610 |
| Enugu-Ezike | town | 6.9825 | 7.4570 |
| Enugwu-Ukwu | town | 6.1709 | 7.0045 |
| Enwang | town | 4.6545 | 8.2521 |
| Erin Ile | town | 8.1048 | 4.7016 |
| Erin-Ijesa | town | 7.5645 | 4.8901 |
| Erin-Ijesa | town | 7.5667 | 4.8833 |
| Erin-osun | town | 7.8278 | 4.4837 |
| Eriwe | town | 6.7754 | 3.8828 |
| Eruwa | town | 7.5333 | 3.4167 |
| Eruwa Titun | town | 7.5500 | 3.4500 |
| Etinan | town | 4.8426 | 7.8525 |
| Ezeagu | town | 6.3848 | 7.2907 |
| Ezillo | town | 6.4292 | 7.8179 |
| Ezzamgbo | town | 6.3966 | 7.9727 |
| Falgore | town | 11.1222 | 8.5756 |
| Fanda Sabon Gari | town | 11.6001 | 9.0429 |
| Festac | town | 6.4683 | 3.2839 |
| Fika | town | 11.2850 | 11.3122 |
| Fikhayel | town | 10.5539 | 11.6180 |
| Filiya | town | 9.5814 | 11.1006 |
| Fokku | town | 11.6530 | 4.4942 |
| Forupa | town | 4.5997 | 5.6511 |
| Fufore | town | 9.2211 | 12.6504 |
| Fugar | town | 7.0872 | 6.4971 |
| Fuloti | town | 11.5605 | 9.1055 |
| Funtua | town | 11.5232 | 7.3075 |
| Furu Awa | town | 6.9177 | 10.1902 |
| Futuk | town | 9.8360 | 10.8983 |
| Fuye | town | 12.2715 | 14.1669 |
| Gada | town | 13.7542 | 5.6575 |
| Gadaka | town | 11.2852 | 11.2206 |
| Gajigana | town | 12.2569 | 13.1083 |
| Gajiram | town | 12.4911 | 13.2122 |
| Galadanci | town | 12.2387 | 7.8933 |
| Galengu | town | 9.9627 | 11.6359 |
| Gamawa | town | 12.1336 | 10.5373 |
| Gamboru | town | 12.3704 | 14.2129 |
| Gano | town | 11.8322 | 8.7306 |
| Gantsa | town | 11.6629 | 9.7260 |
| Garandoili | town | 12.8027 | 11.2238 |
| Garbe Shege | town | 8.4497 | 11.1116 |
| Garin Shanono | town | 12.0507 | 7.9919 |
| Garin Yarima Musa | town | 10.2488 | 11.3433 |
| Gashigar | town | 13.3729 | 12.7922 |
| Gassol | town | 8.5354 | 10.4461 |
| Gayri | town | 12.1232 | 4.9024 |
| Gbagada | town | 6.5581 | 3.3836 |
| Gboko | town | 7.3253 | 9.0010 |
| Gembu | town | 6.7164 | 11.2535 |
| Getso | town | 11.8746 | 7.9719 |
| Ghumma | town | 10.5244 | 12.2549 |
| Gindiri | town | 9.5984 | 9.2289 |
| Girei | town | 9.3628 | 12.5451 |
| Gombe | town | 10.3830 | 11.2066 |
| Gombi | town | 10.1661 | 12.7369 |
| Gorondutse Cikin Gari | town | 12.1598 | 7.8700 |
| Goronyo | town | 13.4401 | 5.6738 |
| Grim Damchoba | town | 10.5861 | 12.0515 |
| Gubindari I | town | 12.2397 | 4.4671 |
| Gubio | town | 12.4979 | 12.7822 |
| Gudumbali | town | 12.9436 | 13.1770 |
| Gujungu | town | 12.3626 | 9.5821 |
| Gulak | town | 10.8059 | 13.4575 |
| Gulbin Boka | town | 10.8000 | 5.3624 |
| Gumel | town | 12.6278 | 9.3893 |
| Gurbin Baure | town | 12.9851 | 7.0501 |
| Gurin | town | 9.1117 | 12.8851 |
| Gusau | town | 12.1658 | 6.6606 |
| Guyuk | town | 9.9092 | 11.9338 |
| Gwadabawa | town | 13.3561 | 5.2366 |
| Gwagwalada | town | 8.9360 | 7.0859 |
| Gwallameji | town | 10.2573 | 9.7756 |
| Gwarinpa | town | 9.0994 | 7.4081 |
| Gwarzo | town | 11.9155 | 7.9338 |
| Gwoza | town | 11.0831 | 13.6942 |
| Hotoro | town | 11.9560 | 8.5886 |
| Iba | town | 7.9681 | 4.7028 |
| Ibafo | town | 6.7424 | 3.4219 |
| Ibeju-Lekki | town | 6.4706 | 3.8082 |
| Ibeto | town | 10.4906 | 5.1454 |
| Ibi | town | 8.1822 | 9.7473 |
| Ibiade | town | 6.5399 | 4.3334 |
| Ibiaku Ntok Okpo | town | 5.2971 | 7.7111 |
| Ibiasogbe | town | 5.7819 | 6.9067 |
| Ibido, omu ijebu | town | 6.7112 | 3.8675 |
| Ibili | town | 10.5468 | 5.3213 |
| Ibillo | town | 7.4366 | 6.0766 |
| Iboko | town | 6.4055 | 8.2272 |
| Ibrahim Baidu | town | 10.5035 | 11.8427 |
| Ibusa | town | 6.1759 | 6.6238 |
| Idah | town | 7.1100 | 6.7340 |
| Idi-Iroko | town | 6.6363 | 2.7479 |
| Ido Ekiti | town | 7.8467 | 5.1813 |
| Idogbo | town | 6.2667 | 5.7167 |
| Idu | town | 5.0299 | 8.0168 |
| Ifetedo | town | 7.1837 | 4.6994 |
| Ifo | town | 6.8145 | 3.1958 |
| Ifon | town | 6.9280 | 5.7746 |
| Igando | town | 6.5487 | 3.2310 |
| Iganna | town | 7.9749 | 3.2435 |
| Igbara-Oke | town | 7.4098 | 5.0587 |
| Igbariam | town | 6.3913 | 6.9482 |
| Igbekebo | town | 6.3546 | 4.8627 |
| Igbematoru | town | 4.5523 | 6.0336 |
| Igbeti | town | 8.7533 | 4.1297 |
| Igbo Ora | town | 7.4333 | 3.2833 |
| Igbo-Ekhe | town | 4.9490 | 7.0841 |
| Igbo-Ukwu | town | 6.0161 | 7.0263 |
| Igbokoda | town | 6.3539 | 4.8008 |
| Igede-Ekiti | town | 7.6676 | 5.1264 |
| Igueben | town | 6.6019 | 6.2424 |
| Igumale | town | 6.8024 | 7.9714 |
| Iguobazuwa | town | 6.5631 | 5.3548 |
| Igwuruta | town | 4.9544 | 7.0127 |
| Ihiagwa | town | 5.4011 | 7.0123 |
| Ihuo | town | 5.5773 | 7.0964 |
| Ijan | town | 7.6220 | 5.3919 |
| Ikang | town | 4.7913 | 8.5312 |
| Ikare | town | 7.5233 | 5.7546 |
| Ikem | town | 6.7751 | 7.7126 |
| Ikere Ekiti | town | 7.4929 | 5.2346 |
| Ikire | town | 7.3500 | 4.1833 |
| Ikoga | town | 6.5169 | 2.9516 |
| Ikoga | town | 6.5172 | 2.9518 |
| Ikole | town | 7.7889 | 5.5050 |
| Ikom | town | 5.9628 | 8.7240 |
| Ikot Aba | town | 4.5689 | 7.5569 |
| Ikot Akpa Nkuk | town | 4.8755 | 7.5609 |
| Ikot Edibon | town | 4.7693 | 7.9307 |
| Ikot Ibritam | town | 4.8085 | 7.6159 |
| Ikot Nakanda | town | 4.8863 | 8.4800 |
| Ikotun | town | 6.5523 | 3.2683 |
| Ikoyi | town | 6.4523 | 3.4280 |
| Ila Orangun | town | 8.0155 | 4.9049 |
| Ilala | town | 8.3238 | 4.8261 |
| Ilaro | town | 6.8865 | 3.0205 |
| Ilawe-Ekiti | town | 7.5989 | 5.1057 |
| Ile Ijoun | town | 7.1459 | 2.8571 |
| Ile Oluji | town | 7.2075 | 4.8700 |
| Ilie | town | 7.9679 | 4.5418 |
| Ilishan | town | 6.8946 | 3.7126 |
| Illo | town | 11.5514 | 3.7010 |
| Ilobu | town | 7.8408 | 4.4854 |
| Imepe | town | 6.8132 | 3.9137 |
| Inana | town | 10.9857 | 5.3978 |
| Inisa | town | 7.9851 | 4.6455 |
| Ipapo | town | 8.1313 | 3.5104 |
| Iperu | town | 6.9117 | 3.6644 |
| Ipetumodu | town | 7.5206 | 4.4446 |
| Ipokia | town | 6.6495 | 2.7534 |
| Irele | town | 6.4894 | 4.8700 |
| Irete | town | 5.5206 | 6.9900 |
| Irete, omu ijebu | town | 6.7014 | 3.8636 |
| Irrua | town | 6.7390 | 6.2223 |
| Isa | town | 13.2028 | 6.4057 |
| Isanlu Isin | town | 8.2300 | 5.0840 |
| Iseyin | town | 7.9710 | 3.5956 |
| Ishara | town | 6.9923 | 3.6809 |
| Ishiagu | town | 5.9500 | 7.5667 |
| Isi-Ikwuato | town | 5.7365 | 7.5027 |
| Isiaka Obilago | town | 5.8678 | 7.5455 |
| Isieke | town | 6.3801 | 8.0361 |
| Isiokpo | town | 5.0013 | 6.8732 |
| Islokolo | town | 5.5946 | 5.9996 |
| Isolo | town | 6.5285 | 3.3188 |
| Issele Uku | town | 6.3155 | 6.4768 |
| Isu Okpu | town | 5.9000 | 7.2000 |
| Ita Egbe | town | 6.6475 | 2.8324 |
| Ita-Ogbolu | town | 7.3678 | 5.2470 |
| Itigidi | town | 5.8921 | 8.0215 |
| Itu | town | 5.2009 | 7.9782 |
| Iware | town | 8.8258 | 11.1060 |
| Iwere Ile | town | 7.9989 | 3.0889 |
| Iwo | town | 7.6333 | 4.1833 |
| Iwollo-Oye | town | 6.4423 | 7.2847 |
| Iyale | town | 7.6344 | 7.3191 |
| Jada | town | 8.7571 | 12.1547 |
| Jahun | town | 12.0754 | 9.6258 |
| Jakande | town | 6.4344 | 3.5080 |
| James Town | town | 4.6502 | 8.3071 |
| Jaudiri | town | 11.4926 | 13.7178 |
| Jebba | town | 9.1205 | 4.8238 |
| Jega | town | 12.2250 | 4.3776 |
| Jema'a | town | 9.4655 | 8.3850 |
| Jerikom | town | 10.3657 | 11.2751 |
| Jesse | town | 5.8714 | 5.7527 |
| Jobore, Omu Ijebu | town | 6.7099 | 3.8665 |
| Jurara | town | 10.4937 | 11.3908 |
| Kachia | town | 9.8714 | 7.9565 |
| Kafanchan | town | 9.5852 | 8.2926 |
| Kagara | town | 10.1844 | 6.2534 |
| Kaiama | town | 5.1187 | 6.3021 |
| Kaiama | town | 9.6099 | 3.9414 |
| Kaingiwa | town | 12.5534 | 3.8175 |
| Kaita | town | 13.0844 | 7.7410 |
| Kajiji | town | 12.5373 | 4.9362 |
| Kalgo | town | 12.3316 | 4.2017 |
| Kaltungo | town | 9.8198 | 11.3118 |
| Kamba | town | 11.8544 | 3.6550 |
| Kanya Babba | town | 12.4341 | 8.8473 |
| Kari | town | 11.2435 | 10.5590 |
| Karim Lamido | town | 9.3135 | 11.1926 |
| Kasugula Bama | town | 11.5190 | 13.6887 |
| Katabu | town | 10.6948 | 7.5116 |
| Katcha | town | 8.7617 | 6.3117 |
| Katsina Ala | town | 7.1667 | 9.2833 |
| Kauji Kura | town | 11.0398 | 12.7041 |
| Kaura | town | 12.2928 | 4.4627 |
| Kaura-Namoda | town | 12.5941 | 6.5861 |
| Kautikari | town | 10.8200 | 12.9898 |
| Kaya Lawan Abogu | town | 11.0189 | 12.8965 |
| Kazaure | town | 12.6538 | 8.4148 |
| Kebbe | town | 12.1288 | 4.7351 |
| Keffi | town | 8.8453 | 7.8768 |
| Ketu | town | 6.5928 | 3.3918 |
| Kinsha | town | 12.3185 | 10.6937 |
| Kiri | town | 9.6852 | 11.9987 |
| Kirkatha | town | 10.0882 | 11.9573 |
| Kiru | town | 11.7021 | 8.1348 |
| Kishi | town | 9.0833 | 3.8500 |
| Kofar Kudu Dumbulum | town | 12.1842 | 8.0186 |
| Kogin Lamido | town | 9.3118 | 11.1919 |
| Koko | town | 6.0027 | 5.4654 |
| Koko | town | 11.4259 | 4.5154 |
| Kokori | town | 5.6314 | 6.0337 |
| Komi | town | 11.8089 | 8.8446 |
| KOMU | town | 8.2333 | 3.2000 |
| Kontagora | town | 10.3999 | 5.4695 |
| Kontcha | town | 7.9737 | 12.2366 |
| Kornya | town | 6.9154 | 8.9222 |
| Kosubosu | town | 9.5507 | 3.2281 |
| Kpor | town | 4.6522 | 7.2877 |
| Kubwa | town | 9.1527 | 7.3411 |
| Kudu | town | 9.2677 | 5.3475 |
| Kujama | town | 10.4784 | 7.6382 |
| Kuje | town | 8.8796 | 7.2272 |
| Kukawa | town | 12.9247 | 13.5662 |
| Kula | town | 4.3417 | 6.6448 |
| Kumo | town | 10.0490 | 11.2105 |
| Kunini | town | 9.2333 | 11.4130 |
| Kunya | town | 12.2230 | 8.5307 |
| Kurjelli | town | 10.1561 | 11.5580 |
| Kurugu | town | 10.4943 | 11.3099 |
| Kuta | town | 9.8703 | 6.7079 |
| Kwa | town | 12.1508 | 8.3712 |
| Kwakwasa | town | 9.1876 | 8.1686 |
| Kwale | town | 5.6966 | 6.4265 |
| Kwali | town | 8.8206 | 7.0372 |
| Kware | town | 13.2180 | 5.2658 |
| Kwoi | town | 9.4536 | 8.0106 |
| Lade | town | 8.7589 | 5.6174 |
| Lafiagi | town | 8.8537 | 5.4189 |
| Lagos Island | town | 6.4546 | 3.3897 |
| Lano | town | 10.1725 | 11.4715 |
| Laro | town | 9.8094 | 12.3327 |
| Lassa | town | 10.6804 | 13.2732 |
| Lau | town | 9.2075 | 11.2758 |
| Lekki Peninsula II | town | 6.4398 | 3.5198 |
| Lekki Phase I | town | 6.4414 | 3.4705 |
| Lobia | town | 4.6543 | 5.8115 |
| Loko | town | 7.9980 | 7.8412 |
| Lokoja | town | 7.8024 | 6.7430 |
| Lollo | town | 11.6519 | 3.6091 |
| Luma | town | 10.3205 | 4.2594 |
| Luma | town | 10.5229 | 4.3592 |
| Machina | town | 13.1366 | 10.0492 |
| Madachi | town | 12.5787 | 10.2054 |
| Madalla | town | 9.0964 | 7.2128 |
| Mafa | town | 11.9239 | 13.6002 |
| Mafara | town | 12.5661 | 6.0583 |
| Maiha | town | 10.0619 | 13.1836 |
| Maikaho | town | 10.0962 | 11.6902 |
| Mainuk | town | 11.8299 | 12.6310 |
| Malabu | town | 9.5600 | 12.7808 |
| Maleri | town | 10.5418 | 11.4234 |
| Mallam Fatori | town | 13.6746 | 13.3395 |
| Mallam Sidi | town | 10.4682 | 11.2936 |
| Malumfashi | town | 11.7853 | 7.6217 |
| Malummaduri | town | 12.5645 | 9.8815 |
| Manchok | town | 9.6690 | 8.5144 |
| Mandate Estate, Ilorin, Nigeria | town | 8.4722 | 4.5553 |
| Mangu Town | town | 9.4857 | 9.1410 |
| Mararaba | town | 7.4975 | 10.3557 |
| Mariri | town | 11.9486 | 8.6174 |
| Marma | town | 12.6573 | 10.3427 |
| Marraraba | town | 10.3122 | 13.1616 |
| Maru | town | 12.3342 | 6.4057 |
| Masaka | town | 9.0050 | 7.6736 |
| Maya Belwa | town | 9.0498 | 12.0597 |
| Mayo Lope | town | 9.2421 | 11.6797 |
| Mberichi | town | 5.3511 | 6.9500 |
| Mbiama | town | 5.0652 | 6.4423 |
| Meko | town | 7.4489 | 2.8432 |
| Mfamosing | town | 5.1118 | 8.5254 |
| Mgbidi | town | 5.7329 | 6.8876 |
| Michika | town | 10.6205 | 13.3888 |
| Mile 12 | town | 6.6059 | 3.3953 |
| Mile 2 | town | 6.4588 | 3.3134 |
| Minjibir | town | 12.1771 | 8.6587 |
| Miringa | town | 10.7321 | 12.1448 |
| Mkpani | town | 5.8235 | 8.1573 |
| Mkpat Enin | town | 4.7339 | 7.7486 |
| Mmahu-Egbema | town | 5.5239 | 6.7526 |
| Mokwa | town | 9.2957 | 5.0544 |
| Monguno | town | 12.6713 | 13.6167 |
| Mowe | town | 6.7778 | 3.4209 |
| Muna Dalti | town | 11.8684 | 13.2445 |
| Mutum Biyu | town | 8.6410 | 10.7751 |
| Mutum Daya | town | 9.3632 | 11.0787 |
| Nachi | town | 6.2848 | 7.3386 |
| Nagazi | town | 7.5981 | 6.2317 |
| Nahuta | town | 8.0582 | 11.0135 |
| Naman Goma | town | 12.4950 | 4.8027 |
| Nassarawa | town | 8.5338 | 7.7055 |
| Nassarawa | town | 12.1020 | 8.3310 |
| Nassarawa | town | 12.1908 | 8.0191 |
| NAWFIJA | town | 6.0308 | 7.2211 |
| Naze | town | 5.4520 | 7.0567 |
| Ndaba | town | 11.2407 | 13.9483 |
| Ndoni | town | 5.5489 | 6.5865 |
| Nembe | town | 4.5358 | 6.4020 |
| Nempi | town | 5.7751 | 6.9279 |
| Neni | town | 6.0827 | 7.0047 |
| Nenwe | town | 6.1254 | 7.5292 |
| New Bussa | town | 9.8832 | 4.5095 |
| Ngadarma Bila Yahi | town | 10.7222 | 12.8843 |
| Ngelzarma | town | 11.6852 | 11.6213 |
| Ngo | town | 4.4833 | 7.4146 |
| Ngodo | town | 5.9653 | 7.3856 |
| Nguroje | town | 6.9578 | 11.1167 |
| Nguru | town | 12.8756 | 10.4540 |
| Nguzu Edda | town | 5.7542 | 7.8162 |
| Ngwo | town | 6.4310 | 7.4279 |
| Nibo | town | 6.1725 | 7.0670 |
| Niima Yamma | town | 11.8002 | 9.0243 |
| Ningi | town | 11.0753 | 9.5689 |
| Nkanu, Enugu State | town | 5.8624 | 7.9486 |
| Nko | town | 5.8756 | 8.1894 |
| Nkwerre | town | 5.7591 | 7.1038 |
| Nkwoagu Isuochi | town | 5.9902 | 7.4009 |
| Nmiata | town | 6.4196 | 6.7878 |
| Nnarambia | town | 5.5248 | 7.2666 |
| Nnenasa | town | 5.7340 | 7.0128 |
| Nnobi | town | 6.0482 | 6.9485 |
| Nokaram Ndiyam | town | 10.3478 | 11.6099 |
| Nsugbe | town | 6.2231 | 6.8048 |
| Nteje | town | 6.2637 | 6.9244 |
| Nto Edino | town | 5.2570 | 7.5763 |
| Numan | town | 9.4598 | 12.0359 |
| Nung Udoe | town | 4.9173 | 7.9640 |
| Nungu | town | 9.3500 | 8.2333 |
| Nwaorieubi | town | 5.5885 | 7.0153 |
| Nyuar | town | 9.7799 | 11.7527 |
| Nzam | town | 6.4532 | 6.7280 |
| Oba | town | 6.0701 | 6.8401 |
| Oba | town | 7.3730 | 5.7250 |
| Obaagun | town | 7.9563 | 4.7020 |
| Oban | town | 5.3179 | 8.5799 |
| Obehie | town | 4.9459 | 7.2598 |
| Obiaruku | town | 5.8414 | 6.1534 |
| Obiozara | town | 6.0452 | 7.7594 |
| Obodo | town | 5.8995 | 7.0757 |
| Obosi | town | 6.1160 | 6.8336 |
| Obubra | town | 6.0685 | 8.3348 |
| Obudi-Agwa | town | 5.5578 | 6.8868 |
| Obudu | town | 6.6682 | 9.1685 |
| Odi | town | 5.1764 | 6.2975 |
| Odolu | town | 6.9766 | 7.1627 |
| Odoni | town | 5.2441 | 6.3795 |
| Odoro Ikpe | town | 5.3569 | 7.7505 |
| Odot | town | 4.8295 | 8.0384 |
| Odukpani | town | 5.1319 | 8.3392 |
| Offa, Nigeria | town | 8.1393 | 4.7174 |
| Ogale | town | 4.7874 | 7.1262 |
| Ogbagba | town | 7.7041 | 4.2527 |
| Ogbere | town | 6.7393 | 4.1610 |
| Ogbia | town | 4.6868 | 6.3166 |
| Ogbogbo | town | 7.1071 | 6.8139 |
| Ogboja | town | 6.6304 | 8.7826 |
| Ogidi | town | 6.1527 | 6.8668 |
| Ogodu | town | 7.5984 | 7.4781 |
| Ogoja | town | 6.6575 | 8.8018 |
| Ogu | town | 4.7245 | 7.1986 |
| Ogulagha | town | 5.3584 | 5.3473 |
| Ogume | town | 7.4732 | 7.2490 |
| Oguta | town | 5.7104 | 6.8094 |
| Ogwashi-Uku | town | 6.1818 | 6.5329 |
| Ohafia | town | 5.6335 | 7.8285 |
| Oja Oba, Oko Erin, Nigeria | town | 8.4882 | 4.5341 |
| Oja Odan | town | 6.8948 | 2.8444 |
| Oja Tuntun, Oko Erin, Nigeria | town | 8.4878 | 4.5380 |
| Oja Tutun, Oko Erin, Nigeria | town | 8.4898 | 4.5331 |
| Oji River | town | 6.2545 | 7.2693 |
| Ojo | town | 6.4643 | 3.1902 |
| Ojoto | town | 6.0579 | 6.8626 |
| Oju | town | 6.8709 | 8.4218 |
| Okada | town | 6.7327 | 5.3899 |
| Oke Agbe | town | 7.6416 | 5.7610 |
| Oke Igbira | town | 7.8133 | 5.5641 |
| Oke Iho | town | 8.0335 | 3.3485 |
| Oke Ikpe | town | 4.9124 | 7.3197 |
| Okehi | town | 5.1368 | 7.1384 |
| Okeigbo | town | 7.1666 | 4.7239 |
| Okha | town | 6.2094 | 5.6371 |
| Okigwe | town | 5.8221 | 7.3392 |
| Okija | town | 5.9000 | 6.8333 |
| Okinni | town | 7.8306 | 4.5163 |
| Okitipupa | town | 6.5047 | 4.7839 |
| Oko Ita | town | 5.1895 | 7.8948 |
| Oko Town | town | 6.0407 | 7.1045 |
| Okokpon | town | 6.6360 | 5.3330 |
| Okopedi | town | 4.8479 | 8.1260 |
| Okoroete | town | 4.5415 | 7.7472 |
| Okpalla | town | 5.3124 | 7.2581 |
| Okpanam | town | 6.2370 | 6.6488 |
| Okpoma | town | 4.3028 | 6.2933 |
| Okpoma | town | 6.5931 | 8.6335 |
| Okrika | town | 4.7416 | 7.0849 |
| Okwagbe | town | 5.3642 | 5.7932 |
| Oleh | town | 5.4591 | 6.2036 |
| Oluku | town | 6.4497 | 5.5970 |
| Omagwa | town | 4.9892 | 6.9156 |
| Omoku | town | 5.3452 | 6.6570 |
| Omor | town | 6.5192 | 6.9574 |
| Omu Aran | town | 8.1386 | 5.1013 |
| Omuma | town | 5.7566 | 6.9457 |
| Omuo-Obadore | town | 7.7300 | 5.7238 |
| Omupo | town | 8.2756 | 4.7965 |
| Ondo | town | 7.1000 | 4.8333 |
| Onicha | town | 6.1162 | 7.8349 |
| Onne | town | 4.7250 | 7.1524 |
| Onuebonyi Echara | town | 6.1159 | 8.1663 |
| Onueke | town | 6.1670 | 8.0279 |
| Onyadega | town | 6.8805 | 6.6764 |
| Opi | town | 6.7835 | 7.4339 |
| Opobo Town | town | 4.5129 | 7.5382 |
| Ora-Eri | town | 6.0337 | 7.0100 |
| Ore | town | 6.7457 | 4.8775 |
| Orerokpe | town | 5.6378 | 5.8897 |
| Orie Uratta | town | 5.4965 | 7.0744 |
| Orifite | town | 6.0060 | 6.8502 |
| Orlu | town | 5.7958 | 7.0335 |
| Oro | town | 8.2338 | 4.8847 |
| Orogun | town | 5.6412 | 6.1569 |
| Oron | town | 4.8169 | 8.2370 |
| Oruko | town | 4.7150 | 8.1783 |
| Orun Ekiti | town | 7.4575 | 5.4332 |
| Oshodi | town | 6.5570 | 3.3494 |
| Osina | town | 5.8833 | 7.1000 |
| Ota | town | 6.6845 | 3.2330 |
| Otan Ayegbaju | town | 7.9475 | 4.7871 |
| Otite | town | 7.6056 | 6.2573 |
| Otun | town | 7.9866 | 5.1256 |
| Otuoke | town | 4.7885 | 6.3134 |
| Owa Oyiebu | town | 6.1837 | 6.1986 |
| Owode | town | 6.6980 | 2.9827 |
| Owu-Obalayan | town | 8.3015 | 4.8052 |
| Oyigbo | town | 4.8814 | 7.1334 |
| Ozoro | town | 5.5422 | 6.2268 |
| Ozubulu | town | 5.9570 | 6.8535 |
| Ozuri | town | 7.5840 | 6.2161 |
| Pambeguwa | town | 10.6811 | 8.2806 |
| Pangri | town | 8.1296 | 10.9854 |
| Patani | town | 5.2281 | 6.1922 |
| Pategi | town | 8.7282 | 5.7576 |
| Pindiga | town | 9.9843 | 10.9526 |
| Pulka | town | 11.2250 | 13.7813 |
| Qua Iboe | town | 4.5447 | 7.9947 |
| Queens Town | town | 4.4878 | 7.5684 |
| Rabah | town | 13.1213 | 5.5074 |
| Rafin Kada | town | 7.7103 | 9.8903 |
| Ramfashi | town | 12.0483 | 5.6653 |
| random town | town | 12.6408 | 6.8052 |
| Ribadu | town | 10.6497 | 11.3300 |
| Riban Garmu | town | 10.5247 | 10.4551 |
| Rimi | town | 11.3853 | 8.9988 |
| Rimin Daddo | town | 11.7677 | 8.4286 |
| Rogo Sabon Gari | town | 11.5496 | 7.8242 |
| Rumuodumaya | town | 4.8779 | 7.0046 |
| Sabon Birni | town | 12.1829 | 7.9330 |
| Sabon Birni | town | 13.5610 | 6.3250 |
| Sabon Gari | town | 7.9879 | 10.9943 |
| Sabon Gari | town | 11.3995 | 7.8121 |
| Sabon Gari Gana | town | 10.8094 | 12.4556 |
| Sabongidda Ora | town | 6.9048 | 5.9336 |
| Sabuwar Abuja | town | 11.4600 | 8.1994 |
| Sabuwar Anguwa | town | 11.9546 | 8.1037 |
| Sagbama | town | 5.1558 | 6.1948 |
| Sakaba | town | 11.0657 | 5.5957 |
| Saki | town | 8.6742 | 3.3972 |
| Salame | town | 13.3745 | 5.4097 |
| Salka | town | 10.3135 | 4.9728 |
| Saminaka | town | 10.4140 | 8.6828 |
| Sangasumi | town | 8.4395 | 12.0519 |
| Sangotedo | town | 6.4710 | 3.6356 |
| Sankwala | town | 6.6064 | 9.2518 |
| Sansani | town | 8.1160 | 10.9844 |
| Sassoumbouroum | town | 13.1173 | 8.4886 |
| Saye | town | 12.2805 | 8.3981 |
| Shagari | town | 12.6276 | 4.9927 |
| Shana | town | 11.5460 | 10.9896 |
| Shangunu | town | 10.3408 | 4.4693 |
| Shellem | town | 9.8954 | 12.0073 |
| Sifawa | town | 12.8177 | 5.1281 |
| Silame | town | 13.0384 | 4.8446 |
| Sitti Kudu | town | 11.2843 | 8.7833 |
| Song | town | 9.7700 | 12.5853 |
| Sunawa | town | 8.4138 | 6.4326 |
| Sunkani | town | 8.7040 | 11.2583 |
| Suru | town | 11.9240 | 4.1822 |
| Surulere | town | 6.5008 | 3.3571 |
| Suya | town | 9.4689 | 3.1824 |
| Tabu | town | 8.9689 | 8.4304 |
| Tabuli | town | 11.7724 | 8.9349 |
| Tafawa-Balewa | town | 9.7605 | 9.5535 |
| Tahade | town | 12.1792 | 8.9125 |
| Takum | town | 7.2549 | 9.9853 |
| Talasse | town | 9.9689 | 11.6795 |
| Tambawal | town | 12.4039 | 4.6469 |
| Tamburawa | town | 11.8700 | 8.5328 |
| Tangaza | town | 13.3684 | 4.9382 |
| Tede | town | 8.5500 | 3.4500 |
| Tegina | town | 10.0674 | 6.1851 |
| Teshegwa | town | 12.5478 | 10.1419 |
| Tignon | town | 9.5467 | 11.6943 |
| Toru-Ndoro | town | 5.0388 | 5.5980 |
| Toto | town | 8.3862 | 7.0798 |
| Toungo | town | 8.1175 | 12.0470 |
| Tsakuwa Babban Gari | town | 11.7927 | 8.6442 |
| Tsamoni | town | 12.0791 | 8.5409 |
| Tsanyawa | town | 12.2950 | 7.9856 |
| Tse-Agberagba | town | 7.0772 | 8.6657 |
| Tudun Wada | town | 11.2485 | 8.4011 |
| Tumfafi Kanawa | town | 12.1015 | 8.4456 |
| Tunbun Madayi | town | 13.4118 | 13.7957 |
| Tunbun Rago | town | 13.4805 | 13.4847 |
| Tungan Bakere | town | 10.6298 | 4.4043 |
| Tureta | town | 12.5936 | 5.5444 |
| Uba | town | 10.4531 | 13.2214 |
| Ubiaja | town | 6.6497 | 6.3890 |
| Ubomiri | town | 5.5381 | 7.0154 |
| Ubulu | town | 5.7989 | 6.9196 |
| Udi | town | 6.3227 | 7.3979 |
| Udo | town | 6.4766 | 5.3559 |
| Uduma | town | 6.1012 | 7.6081 |
| Udung Uko | town | 4.7597 | 8.2441 |
| Ugbo | town | 6.1526 | 4.7939 |
| Ugbodo | town | 6.5080 | 8.1347 |
| Ugborodo | town | 5.6002 | 5.1882 |
| Ugep | town | 5.8086 | 8.0812 |
| Ughelli | town | 5.4942 | 5.9953 |
| Ugwolawo | town | 7.2335 | 6.9208 |
| Uhuodo | town | 7.5920 | 6.2016 |
| Ukpata | town | 6.6400 | 7.1707 |
| Ukpor | town | 5.9427 | 6.9289 |
| Umudioka | town | 6.1850 | 6.9209 |
| Umuguma | town | 5.4679 | 6.9659 |
| Umulokpa | town | 6.5079 | 7.0971 |
| Umundugba | town | 5.6920 | 7.0673 |
| Umunede | town | 6.2646 | 6.3100 |
| Umuneke Ngor | town | 5.3348 | 7.1518 |
| Umunze | town | 5.9661 | 7.2368 |
| Umuoji | town | 6.1047 | 6.8865 |
| Ungogo Arewa | town | 12.0916 | 8.4953 |
| Unguwar Arewa | town | 11.7909 | 8.8349 |
| Unguwar Fari | town | 11.7838 | 8.0159 |
| Unguwar Fawa | town | 11.6157 | 9.2201 |
| Unguwar Findi | town | 11.5581 | 8.5819 |
| Unguwar Kudu | town | 12.3439 | 7.9761 |
| Unguwar Mahaukci | town | 11.8571 | 9.0036 |
| Unguwar Mahauta | town | 12.1005 | 8.7510 |
| Unguwar Nazara | town | 11.6423 | 8.6480 |
| Unguwar Tsamiya | town | 11.5398 | 9.2614 |
| Unguwar Zubairu | town | 12.4204 | 8.4318 |
| Unwana | town | 5.7958 | 7.9323 |
| Upenekang | town | 4.5704 | 7.9756 |
| Uquo | town | 4.6579 | 8.0591 |
| Uromi | town | 6.7086 | 6.3297 |
| Urua Inyang | town | 5.0233 | 7.5400 |
| Urualla | town | 5.8540 | 7.0991 |
| Urue Offong | town | 4.7522 | 8.1663 |
| Uselu | town | 6.3834 | 5.6107 |
| Utachu | town | 10.3864 | 5.3464 |
| Utai Gabas | town | 11.7462 | 8.8847 |
| Utu Etim Ekpo | town | 5.0038 | 7.6115 |
| Uturu | town | 5.8266 | 7.4240 |
| Uzere | town | 5.3417 | 6.2286 |
| Vandeikya Town | town | 6.7883 | 9.0621 |
| Victoria Island | town | 6.4300 | 3.4260 |
| W B Sule | town | 10.5674 | 11.9555 |
| Wal Adiya | town | 11.6685 | 8.2619 |
| Wamako | town | 13.0300 | 5.1062 |
| Wanka town | town | 11.0407 | 7.8857 |
| Wawa | town | 9.9037 | 4.4101 |
| Wawa | town | 10.7948 | 11.1284 |
| Wazagal | town | 12.8236 | 10.5285 |
| Wurno | town | 13.2878 | 5.4233 |
| Wuro Bokki | town | 9.3878 | 12.7951 |
| Wuro Dole | town | 10.3833 | 11.2556 |
| Wuya | town | 9.1393 | 5.8228 |
| Yakoba | town | 10.3135 | 9.8501 |
| Yakubu | town | 10.3059 | 9.8403 |
| Yambade | town | 11.5759 | 9.1085 |
| Yamma | town | 11.6739 | 9.1408 |
| Yammawa | town | 12.0928 | 7.8746 |
| Yamusawa | town | 11.5366 | 9.2266 |
| Yanbarau | town | 11.8377 | 8.5957 |
| Yankaji | town | 11.5855 | 8.9222 |
| Yar Dole | town | 11.9297 | 13.2428 |
| Yar Kasuwa | town | 12.0578 | 8.2733 |
| Yarako | town | 12.0250 | 8.7003 |
| Yelwa | town | 10.8332 | 4.7435 |
| Yimirshika 1 | town | 10.5273 | 12.2414 |
| Zadawa Yama | town | 10.6495 | 12.9030 |
| Zakiri Maigari | town | 12.1007 | 8.8854 |
| Zakowan | town | 9.6694 | 11.8285 |
| Zambuk | town | 10.3205 | 11.3563 |
| Zango | town | 11.5295 | 8.6594 |
| Zango | town | 11.5297 | 8.9564 |
| Zango | town | 11.6492 | 8.8033 |
| Zango | town | 11.6960 | 8.7027 |
| Zango | town | 13.0541 | 8.4864 |
| Zango Bichi | town | 12.2334 | 8.2403 |
| Zango Layin Gidan Mai Unguwar | town | 11.8644 | 9.0009 |
| Zango Waje | town | 12.1531 | 8.0675 |
| Zangon Baure | town | 11.6987 | 8.5397 |
| Zaranda | town | 10.2339 | 9.5147 |
| Zariagi | town | 7.8123 | 6.6393 |
| Zaure Bakwai | town | 11.6859 | 8.3700 |
| Zauro | town | 12.5010 | 4.3064 |
| Zinna | town | 8.9916 | 11.7482 |
| Zogarawa | town | 12.0925 | 8.4293 |
| Zuru | town | 11.4334 | 5.2389 |
| Àgọ́-Ìwòyè | town | 6.9388 | 3.9194 |
| Ìdànrè | town | 7.1098 | 5.1164 |
| Ìjẹ̀bú-Ìgbò | town | 6.9703 | 4.0005 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
