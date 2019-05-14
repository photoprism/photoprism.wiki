We've reimplemented color indexing using a 3x3 thumbnail. It enables us to search specific parts of an image. Our previous algorithm was not deterministic, so search would have returned different results every time.

Demo: https://demo.photoprism.org/photos?q=green

## Colors ##

See https://vuetifyjs.com/en/framework/colors

TODO: Complete table with ID, Color Name, HTML Code and Sample

| ID | Name     | Code     | Sample                                                       |
| -- | -------- | -------- | ------------------------------------------------------------ |
| 0  | Black    | #000000  | <img src="https://dummyimage.com/50x12/000000/000000.png" /> |
| 1  | Brown    | #795548  | <img src="https://dl.photoprism.org/assets/img/brown.png" width="512">|
| 2  |  Grey    | #9E9E9E  | <img src="https://dl.photoprism.org/assets/img/grey.png" width="512">|
| 3  |  White   | #FFFFFF  | <img src="https://dummyimage.com/50x12/FFFFFF/FFFFFF.png" /> |
| 4  |  Purple  | #9C27B0  | <img src="https://dl.photoprism.org/assets/img/purple.png" width="512"> |
| 5  | Gold     | #FFDF00  | <img src="https://dl.photoprism.org/assets/img/gold.png" width="512">|
| 6  | Blue     | #3F51B5  | <img src="https://dl.photoprism.org/assets/img/blue.png" width="512"> |
| 7  | Cyan     | #00BCD4  | <img src="https://dl.photoprism.org/assets/img/cyan.png" width="512"> |
| 8  | Teal     | #009688  | <img src="https://dl.photoprism.org/assets/img/teal.png" width="512"> |
| 9  | Green    | #4CAF50  | <img src="https://dl.photoprism.org/assets/img/green.png" width="512"> |
| A  | Lime     | #CDDC39  | <img src="https://dummyimage.com/50x12/CDDC39/CDDC39.png" /> |
| B  | Yellow   | #FFEB3B  | <img src="https://dl.photoprism.org/assets/img/yellow.png" width="512"> |
| C  | Magenta  | #FF00FF  | <img src="https://dl.photoprism.org/assets/img/magenta.png" width="512"> |
| D  | Orange   | #FF9800  |<img src="https://dl.photoprism.org/assets/img/orange.png" width="512"> |
| E  | Red      | #F44336  | <img src="https://dl.photoprism.org/assets/img/red.png" width="512"> |
| F  | Pink     | #E91E63  | <img src="https://dl.photoprism.org/assets/img/pink.png" width="512"> |


| ID | Name     | Code     | Sample                                                       |
| -- | -------- | -------- | ------------------------------------------------------------ |
| 0  | Black    | #000000  | <img src="https://dummyimage.com/50x12/000000/000000.png" /> |
| 1  | Brown    | #795548 #A1887F #8D6E63 #6D4C41 #5D4037 #A07F6C #170F0C #9B7B5B #75645B| <img src="https://dummyimage.com/50x12/795548/795548.png" />  <img src="https://dummyimage.com/50x12/A1887F/A1887F.png" /> <img src="https://dummyimage.com/50x12/8D6E63/8D6E63.png" /> <img src="https://dummyimage.com/50x12/6D4C41/6D4C41.png" /> <img src="https://dummyimage.com/50x12/5D4037/5D4037.png" /> <img src="https://dummyimage.com/50x12/A07F6C/A07F6C.png" /> <img src="https://dummyimage.com/50x12/170F0C/170F0C.png" /> <img src="https://dummyimage.com/50x12/9B7B5B/9B7B5B.png" /> <img src="https://dummyimage.com/50x12/75645B/75645B.png" />|
| 2  |  Grey    | #E0E0E0 #9E9E9E #757575 #616161 #424242 | <img src="https://dummyimage.com/50x12/E0E0E0/E0E0E0.png" /> <img src="https://dummyimage.com/50x12/9E9E9E/9E9E9E.png" /> <img src="https://dummyimage.com/50x12/757575/757575.png" /> <img src="https://dummyimage.com/50x12/616161/616161.png" /> <img src="https://dummyimage.com/50x12/424242/424242.png" />|
| 3  |  White   | #FFFFFF  | <img src="https://dummyimage.com/50x12/FFFFFF/FFFFFF.png" /> |
| 4  |  Purple  | #9C27B0 #F3E5F5 #E1BEE7 #CE93D8 #BA68C8 #AB47BC #8E24AA #7B1FA2 #6A1B9A #4A148C #EA80FC #E040FB #D500F9 #AA00FF #673AB7 #EDE7F6 #D1C4E9 #B39DDB #9575CD #7E57C2 #5E35B1 #512DA8 #4527A0 #311B92 #B388FF #7C4DFF #5E3A5E #331333 #8E6493 #9B318F #86007E | <img src="https://dummyimage.com/50x12/9C27B0/9C27B0.png" /> <img src="https://dummyimage.com/50x12/F3E5F5/F3E5F5.png" /> <img src="https://dummyimage.com/50x12/E1BEE7/E1BEE7.png" /> <img src="https://dummyimage.com/50x12/CE93D8/CE93D8.png" /> <img src="https://dummyimage.com/50x12/BA68C8/BA68C8.png" /> <img src="https://dummyimage.com/50x12/AB47BC/AB47BC.png" /> <img src="https://dummyimage.com/50x12/8E24AA/8E24AA.png" /> <img src="https://dummyimage.com/50x12/7B1FA2/7B1FA2.png" /> <img src="https://dummyimage.com/50x12/6A1B9A/6A1B9A.png" /> <img src="https://dummyimage.com/50x12/4A148C/4A148C.png" /> <img src="https://dummyimage.com/50x12/EA80FC/EA80FC.png" /> <img src="https://dummyimage.com/50x12/E040FB/E040FB.png" /> <img src="https://dummyimage.com/50x12/D500F9/D500F9.png" /> <img src="https://dummyimage.com/50x12/AA00FF/AA00FF.png" /> <img src="https://dummyimage.com/50x12/673AB7/673AB7.png" /> <img src="https://dummyimage.com/50x12/EDE7F6/EDE7F6.png" /> <img src="https://dummyimage.com/50x12/D1C4E9/D1C4E9.png" /> <img src="https://dummyimage.com/50x12/B39DDB/B39DDB.png" /> <img src="https://dummyimage.com/50x12/9575CD/9575CD.png" /> <img src="https://dummyimage.com/50x12/7E57C2/7E57C2.png" /> <img src="https://dummyimage.com/50x12/5E35B1/5E35B1.png" /> <img src="https://dummyimage.com/50x12/512DA8/512DA8.png" /> <img src="https://dummyimage.com/50x12/4527A0/4527A0.png" /> <img src="https://dummyimage.com/50x12/311B92/311B92.png" /> <img src="https://dummyimage.com/50x12/B388FF/B388FF.png" /> <img src="https://dummyimage.com/50x12/7C4DFF/7C4DFF.png" /> <img src="https://dummyimage.com/50x12/5E3A5E/5E3A5E.png" /> <img src="https://dummyimage.com/50x12/331333/331333.png" /> <img src="https://dummyimage.com/50x12/8E6493/8E6493.png" /> <img src="https://dummyimage.com/50x12/9B318F/9B318F.png" /> <img src="https://dummyimage.com/50x12/86007E/86007E.png" /> |
| 5  | Gold     | #A27D4b #755531 #A68040 #E1D19E #D4AF37 #DDBF5D #EDDEAC #E9D697 #E4CC7D #D4AF37 #B48012 #BF9B30 #E5C100 #CCAC00 #C08A3E #E8B451 #EF9A1D #E5AA54 #D5B98A #C49044  | <img src="https://dummyimage.com/50x12/A27D4b/A27D4b.png" /> <img src="https://dummyimage.com/50x12/755531/755531.png" /> <img src="https://dummyimage.com/50x12/A68040/A68040.png" /> <img src="https://dummyimage.com/50x12/E1D19E/E1D19E.png" /> <img src="https://dummyimage.com/50x12/D4AF37/D4AF37.png" /> <img src="https://dummyimage.com/50x12/DDBF5D/DDBF5D.png" /> <img src="https://dummyimage.com/50x12/EDDEAC/EDDEAC.png" /> <img src="https://dummyimage.com/50x12/E9D697/E9D697.png" /> <img src="https://dummyimage.com/50x12/E4CC7D/E4CC7D.png" /> <img src="https://dummyimage.com/50x12/D4AF37/D4AF37.png" /> <img src="https://dummyimage.com/50x12/B48012/B48012.png" /> <img src="https://dummyimage.com/50x12/BF9B30/BF9B30.png" /> <img src="https://dummyimage.com/50x12/E5C100/E5C100.png" /> <img src="https://dummyimage.com/50x12/CCAC00/CCAC00.png" /> <img src="https://dummyimage.com/50x12/C08A3E/C08A3E.png" /> <img src="https://dummyimage.com/50x12/E8B451/E8B451.png" /> <img src="https://dummyimage.com/50x12/EF9A1D/EF9A1D.png" /> <img src="https://dummyimage.com/50x12/E5AA54/E5AA54.png" /> <img src="https://dummyimage.com/50x12/D5B98A/D5B98A.png" /> <img src="https://dummyimage.com/50x12/C49044/C49044.png" /> |
| 6  | Blue     | #3F51B5 #C5CAE9 #5C6BC0 #3949AB #303F9F #283593 #1A237E #536DFE #3D5AFE #304FFE #2196F3 #BBDEFB #90CAF9 #64B5F6 #42A5F5 #1E88E5 #1976D2 #1565C0 #0D47A1 #82B1FF #448AFF #2979FF #2962FF #03A9F6 #B3E5FC #81D4FA #4FC3F7 #29B6F6 #039BE5 #0288D1 #0277BD #01579B #80D8FF #40C4FF #00B0FF #0091EA #607D8B #78909C #546E7A #455A64 #37474F #E4EBFD #080F14 #7DD3EA #061A2B #076399 #28446B #4AC8F5 #0800F4| <img src="https://dummyimage.com/50x12/3F51B5/3F51B5.png" /> <img src="https://dummyimage.com/50x12/C5CAE9/C5CAE9.png" /> <img src="https://dummyimage.com/50x12/5C6BC0/5C6BC0.png" /> <img src="https://dummyimage.com/50x12/3949AB/3949AB.png" /> <img src="https://dummyimage.com/50x12/303F9F/303F9F.png" /> <img src="https://dummyimage.com/50x12/283593/283593.png" /> <img src="https://dummyimage.com/50x12/1A237E/1A237E.png" /> <img src="https://dummyimage.com/50x12/536DFE/536DFE.png" /> <img src="https://dummyimage.com/50x12/3D5AFE/3D5AFE.png" /> <img src="https://dummyimage.com/50x12/304FFE/304FFE.png" /> <img src="https://dummyimage.com/50x12/2196F3/2196F3.png" /> <img src="https://dummyimage.com/50x12/BBDEFB/BBDEFB.png" /> <img src="https://dummyimage.com/50x12/90CAF9/90CAF9.png" /> <img src="https://dummyimage.com/50x12/64B5F6/64B5F6.png" /> <img src="https://dummyimage.com/50x12/42A5F5/42A5F5.png" /> <img src="https://dummyimage.com/50x12/1E88E5/1E88E5.png" /> <img src="https://dummyimage.com/50x12/1976D2/1976D2.png" /> <img src="https://dummyimage.com/50x12/1565C0/1565C0.png" /> <img src="https://dummyimage.com/50x12/0D47A1/0D47A1.png" /> <img src="https://dummyimage.com/50x12/82B1FF/82B1FF.png" /> <img src="https://dummyimage.com/50x12/448AFF/448AFF.png" /> <img src="https://dummyimage.com/50x12/2979FF/2979FF.png" /> <img src="https://dummyimage.com/50x12/2962FF/2962FF.png" /> <img src="https://dummyimage.com/50x12/03A9F6/03A9F6.png" /> <img src="https://dummyimage.com/50x12/B3E5FC/B3E5FC.png" /> <img src="https://dummyimage.com/50x12/81D4FA/81D4FA.png" /> <img src="https://dummyimage.com/50x12/4FC3F7/4FC3F7.png" /> <img src="https://dummyimage.com/50x12/29B6F6/29B6F6.png" /> <img src="https://dummyimage.com/50x12/039BE5/039BE5.png" /> <img src="https://dummyimage.com/50x12/0288D1/0288D1.png" /> <img src="https://dummyimage.com/50x12/0277BD/0277BD.png" /> <img src="https://dummyimage.com/50x12/01579B/01579B.png" /> <img src="https://dummyimage.com/50x12/80D8FF/80D8FF.png" /> <img src="https://dummyimage.com/50x12/40C4FF/40C4FF.png" /> <img src="https://dummyimage.com/50x12/00B0FF/00B0FF.png" /> <img src="https://dummyimage.com/50x12/0091EA/0091EA.png" /> <img src="https://dummyimage.com/50x12/607D8B/607D8B.png" /> <img src="https://dummyimage.com/50x12/78909C/78909C.png" /> <img src="https://dummyimage.com/50x12/546E7A/546E7A.png" /> <img src="https://dummyimage.com/50x12/455A64/455A64.png" /> <img src="https://dummyimage.com/50x12/37474F/37474F.png" /> <img src="https://dummyimage.com/50x12/E4EBFD/E4EBFD.png" /> <img src="https://dummyimage.com/50x12/080F14/080F14.png" /> <img src="https://dummyimage.com/50x12/7DD3EA/7DD3EA.png" /> <img src="https://dummyimage.com/50x12/061A2B/061A2B.png" /> <img src="https://dummyimage.com/50x12/076399/076399.png" /> <img src="https://dummyimage.com/50x12/28446B/28446B.png" /> <img src="https://dummyimage.com/50x12/4AC8F5/4AC8F5.png" /> <img src="https://dummyimage.com/50x12/0800F4/0800F4.png" />|
| 7  | Cyan     | #00BCD4 #E0F7FA #B2EBF2 #80DEEA #4DD0E1 #26C6DA #00ACC1 #0097A7 #00838F #006064 #84FFFF #18FFFF #00E5FF #00B8D4 | <img src="https://dummyimage.com/50x12/00BCD4/00BCD4.png" /> <img src="https://dummyimage.com/50x12/E0F7FA/E0F7FA.png" /> <img src="https://dummyimage.com/50x12/B2EBF2/B2EBF2.png" /> <img src="https://dummyimage.com/50x12/80DEEA/80DEEA.png" /> <img src="https://dummyimage.com/50x12/4DD0E1/4DD0E1.png" /> <img src="https://dummyimage.com/50x12/26C6DA/26C6DA.png" /> <img src="https://dummyimage.com/50x12/00ACC1/00ACC1.png" /> <img src="https://dummyimage.com/50x12/0097A7/0097A7.png" /> <img src="https://dummyimage.com/50x12/00838F/00838F.png" /> <img src="https://dummyimage.com/50x12/006064/006064.png" /> <img src="https://dummyimage.com/50x12/84FFFF/84FFFF.png" /> <img src="https://dummyimage.com/50x12/18FFFF/18FFFF.png" /> <img src="https://dummyimage.com/50x12/00E5FF/00E5FF.png" /> <img src="https://dummyimage.com/50x12/00B8D4/00B8D4.png" /> |
| 8  | Teal     | #009688 #00897B #00796B #00695C #004D40 #0A4E47 #045D5C #245A5F #03454F #2C545E #073C3D #114741 #174741 #185361 #2A464C #01282F | <img src="https://dummyimage.com/50x12/009688/009688.png" /> <img src="https://dummyimage.com/50x12/00897B/00897B.png" /> <img src="https://dummyimage.com/50x12/00796B/00796B.png" /> <img src="https://dummyimage.com/50x12/00695C/00695C.png" /> <img src="https://dummyimage.com/50x12/004D40/004D40.png" /> <img src="https://dummyimage.com/50x12/0A4E47/0A4E47.png" /> <img src="https://dummyimage.com/50x12/045D5C/045D5C.png" /> <img src="https://dummyimage.com/50x12/245A5F/245A5F.png" /> <img src="https://dummyimage.com/50x12/03454F/03454F.png" /> <img src="https://dummyimage.com/50x12/2C545E/2C545E.png" /> <img src="https://dummyimage.com/50x12/073C3D/073C3D.png" /> <img src="https://dummyimage.com/50x12/114741/114741.png" /> <img src="https://dummyimage.com/50x12/174741/174741.png" /> <img src="https://dummyimage.com/50x12/185361/185361.png" /> <img src="https://dummyimage.com/50x12/2A464C/2A464C.png" /> <img src="https://dummyimage.com/50x12/01282F/01282F.png" /> |
| 9  | Green    | #4CAF50 #E8F5E9 #C8E6C9 #A5D6A7 #81C784 #66BB6A #43A047 #388E3C #2E7D32 #1B5E20 #B9F6CA #69F0AE #00E676 #00C853 #8BC34A #F1F8E9 #DCEDC8 #C5E1A5 #AED581 #9CCC65 #7CB342 #689F38 #558B2F #33691E #CCFF90 #B2FF59 #76FF03 #64DD17 #DDD579 #EEECA2 #ABC7B0 #244E3B | <img src="https://dummyimage.com/50x12/4CAF50/4CAF50.png" /> <img src="https://dummyimage.com/50x12/E8F5E9/E8F5E9.png" /> <img src="https://dummyimage.com/50x12/C8E6C9/C8E6C9.png" /> <img src="https://dummyimage.com/50x12/A5D6A7/A5D6A7.png" /> <img src="https://dummyimage.com/50x12/81C784/81C784.png" /> <img src="https://dummyimage.com/50x12/66BB6A/66BB6A.png" /> <img src="https://dummyimage.com/50x12/43A047/43A047.png" /> <img src="https://dummyimage.com/50x12/388E3C/388E3C.png" /> <img src="https://dummyimage.com/50x12/2E7D32/2E7D32.png" /> <img src="https://dummyimage.com/50x12/1B5E20/1B5E20.png" /> <img src="https://dummyimage.com/50x12/B9F6CA/B9F6CA.png" /> <img src="https://dummyimage.com/50x12/69F0AE/69F0AE.png" /> <img src="https://dummyimage.com/50x12/00E676/00E676.png" /> <img src="https://dummyimage.com/50x12/00C853/00C853.png" /> <img src="https://dummyimage.com/50x12/8BC34A/8BC34A.png" /> <img src="https://dummyimage.com/50x12/F1F8E9/F1F8E9.png" /> <img src="https://dummyimage.com/50x12/DCEDC8/DCEDC8.png" /> <img src="https://dummyimage.com/50x12/C5E1A5/C5E1A5.png" /> <img src="https://dummyimage.com/50x12/AED581/AED581.png" /> <img src="https://dummyimage.com/50x12/9CCC65/9CCC65.png" /> <img src="https://dummyimage.com/50x12/7CB342/7CB342.png" /> <img src="https://dummyimage.com/50x12/689F38/689F38.png" /> <img src="https://dummyimage.com/50x12/558B2F/558B2F.png" /> <img src="https://dummyimage.com/50x12/33691E/33691E.png" /> <img src="https://dummyimage.com/50x12/CCFF90/CCFF90.png" /> <img src="https://dummyimage.com/50x12/B2FF59/B2FF59.png" /> <img src="https://dummyimage.com/50x12/76FF03/76FF03.png" /> <img src="https://dummyimage.com/50x12/64DD17/64DD17.png" /> <img src="https://dummyimage.com/50x12/DDD579/DDD579.png" /> <img src="https://dummyimage.com/50x12/EEECA2/EEECA2.png" /> <img src="https://dummyimage.com/50x12/ABC7B0/ABC7B0.png" /> <img src="https://dummyimage.com/50x12/244E3B/244E3B.png" />|
| A  | Lime     | #CDDC39  | <img src="https://dummyimage.com/50x12/CDDC39/CDDC39.png" /> |
|    |          | #F0F4C3  | <img src="https://dummyimage.com/50x12/F0F4C3/F0F4C3.png" /> |
|    |          | #E6EE9C  | <img src="https://dummyimage.com/50x12/E6EE9C/E6EE9C.png" /> |
|    |          | #DCE775  | <img src="https://dummyimage.com/50x12/DCE775/DCE775.png" /> |
|    |          | #D4E157  | <img src="https://dummyimage.com/50x12/D4E157/D4E157.png" /> |
|    |          | #C0CA33  | <img src="https://dummyimage.com/50x12/C0CA33/C0CA33.png" /> |
|    |          | #AFB42B  | <img src="https://dummyimage.com/50x12/AFB42B/AFB42B.png" /> |
|    |          | #EEFF41  | <img src="https://dummyimage.com/50x12/EEFF41/EEFF41.png" /> |
|    |          | #C6FF00  | <img src="https://dummyimage.com/50x12/C6FF00/C6FF00.png" /> |
|    |          | #AEEA00  | <img src="https://dummyimage.com/50x12/AEEA00/AEEA00.png" /> |
| B  | Yellow   | #FFEB3B  | <img src="https://dummyimage.com/50x12/FFEB3B/FFEB3B.png" /> |
|    |          | #FFFDE7  | <img src="https://dummyimage.com/50x12/FFFDE7/FFFDE7.png" /> |
|    |          | #FFF9C4  | <img src="https://dummyimage.com/50x12/FFF9C4/FFF9C4.png" /> |
|    |          | #FFF59D  | <img src="https://dummyimage.com/50x12/FFF59D/FFF59D.png" /> |
|    |          | #FFF176  | <img src="https://dummyimage.com/50x12/FFF176/FFF176.png" /> |
|    |          | #FFEE58  | <img src="https://dummyimage.com/50x12/FFEE58/FFEE58.png" /> |
|    |          | #FDD835  | <img src="https://dummyimage.com/50x12/FDD835/FDD835.png" /> |
|    |          | #FBC02D  | <img src="https://dummyimage.com/50x12/FBC02D/FBC02D.png" /> |
|    |          | #F9A825  | <img src="https://dummyimage.com/50x12/F9A825/F9A825.png" /> |
|    |          | #FFFF8D  | <img src="https://dummyimage.com/50x12/FFFF8D/FFFF8D.png" /> |
|    |          | #FFFF00  | <img src="https://dummyimage.com/50x12/FFFF00/FFFF00.png" /> |
|    |          | #FFEA00  | <img src="https://dummyimage.com/50x12/FFEA00/FFEA00.png" /> |
|    |          | #FFD600  | <img src="https://dummyimage.com/50x12/FFD600/FFD600.png" /> |
|    |          | #FFC107  | <img src="https://dummyimage.com/50x12/FFC107/FFC107.png" /> |
|    |          | #FFF8E1  | <img src="https://dummyimage.com/50x12/FFF8E1/FFF8E1.png" /> |
|    |          | #FFECB3  | <img src="https://dummyimage.com/50x12/FFECB3/FFECB3.png" /> |
|    |          | #FFE082  | <img src="https://dummyimage.com/50x12/FFE082/FFE082.png" /> |
|    |          | #FFD54F  | <img src="https://dummyimage.com/50x12/FFD54F/FFD54F.png" /> |
|    |          | #FFCA28  | <img src="https://dummyimage.com/50x12/FFCA28/FFCA28.png" /> |
|    |          | #FFE57F  | <img src="https://dummyimage.com/50x12/FFE57F/FFE57F.png" /> |
|    |          | #FFD740  | <img src="https://dummyimage.com/50x12/FFD740/FFD740.png" /> |
|    |          | #FFC400  | <img src="https://dummyimage.com/50x12/FFC400/FFC400.png" /> |
| C  | Magenta  | #FF00FF  | <img src="https://dummyimage.com/50x12/FF00FF/FF00FF.png" /> |
|    |          | #E500E5  | <img src="https://dummyimage.com/50x12/E500E5/E500E5.png" /> |
|    |          | #CC00CC  | <img src="https://dummyimage.com/50x12/CC00CC/CC00CC.png" /> |
|    |          | #B200B2  | <img src="https://dummyimage.com/50x12/B200B2/B200B2.png" /> |
|    |          | #990099  | <img src="https://dummyimage.com/50x12/990099/990099.png" /> |
|    |          | #7F007F  | <img src="https://dummyimage.com/50x12/7F007F/7F007F.png" /> |
|    |          | #660066  | <img src="https://dummyimage.com/50x12/660066/660066.png" /> |
|    |          | #740058  | <img src="https://dummyimage.com/50x12/740058/740058.png" /> |
|    |          | #8D006B  | <img src="https://dummyimage.com/50x12/8D006B/8D006B.png" /> |
|    |          | #B00085  | <img src="https://dummyimage.com/50x12/B00085/B00085.png" /> |
|    |          | #CE009B  | <img src="https://dummyimage.com/50x12/CE009B/CE009B.png" /> |
|    |          | #F000B5  | <img src="https://dummyimage.com/50x12/F000B5/F000B5.png" /> |
| D  | Orange   | #FF9800  | <img src="https://dummyimage.com/50x12/FF9800/FF9800.png" /> |
|    |          | #FFF3E0  | <img src="https://dummyimage.com/50x12/FFF3E0/FFF3E0.png" /> |
|    |          | #FFE0B2  | <img src="https://dummyimage.com/50x12/FFE0B2/FFE0B2.png" /> |
|    |          | #FFCC80  | <img src="https://dummyimage.com/50x12/FFCC80/FFCC80.png" /> |
|    |          | #FFB74D  | <img src="https://dummyimage.com/50x12/FFB74D/FFB74D.png" /> |
|    |          | #FFA726  | <img src="https://dummyimage.com/50x12/FFA726/FFA726.png" /> |
|    |          | #FB8C00  | <img src="https://dummyimage.com/50x12/FB8C00/FB8C00.png" /> |
|    |          | #F57C00  | <img src="https://dummyimage.com/50x12/F57C00/F57C00.png" /> |
|    |          | #EF6C00  | <img src="https://dummyimage.com/50x12/EF6C00/EF6C00.png" /> |
|    |          | #E65100  | <img src="https://dummyimage.com/50x12/E65100/E65100.png" /> |
|    |          | #FFD180  | <img src="https://dummyimage.com/50x12/FFD180/FFD180.png" /> |
|    |          | #FFAB40  | <img src="https://dummyimage.com/50x12/FFAB40/FFAB40.png" /> |
|    |          | #FF9100  | <img src="https://dummyimage.com/50x12/FF9100/FF9100.png" /> |
|    |          | #FF6D00  | <img src="https://dummyimage.com/50x12/FF6D00/FF6D00.png" /> |
|    |          | #FF5722  | <img src="https://dummyimage.com/50x12/FF5722/FF5722.png" /> |
|    |          | #FBE9E7  | <img src="https://dummyimage.com/50x12/FBE9E7/FBE9E7.png" /> |
|    |          | #FFCCBC  | <img src="https://dummyimage.com/50x12/FFCCBC/FFCCBC.png" /> |
|    |          | #FFAB91  | <img src="https://dummyimage.com/50x12/FFAB91/FFAB91.png" /> |
|    |          | #FF8A65  | <img src="https://dummyimage.com/50x12/FF8A65/FF8A65.png" /> |
|    |          | #FF7043  | <img src="https://dummyimage.com/50x12/FF7043/FF7043.png" /> |
|    |          | #F4511E  | <img src="https://dummyimage.com/50x12/F4511E/F4511E.png" /> |
|    |          | #E64A19  | <img src="https://dummyimage.com/50x12/E64A19/E64A19.png" /> |
|    |          | #D84315  | <img src="https://dummyimage.com/50x12/D84315/D84315.png" /> |
|    |          | #FF9E80  | <img src="https://dummyimage.com/50x12/FF9E80/FF9E80.png" /> |
|    |          | #FF6E40  | <img src="https://dummyimage.com/50x12/FF6E40/FF6E40.png" /> |
|    |          | #FF3D00  | <img src="https://dummyimage.com/50x12/FF3D00/FF3D00.png" /> |
| E  | Red      | #F44336  | <img src="https://dummyimage.com/50x12/F44336/F44336.png" /> |
|    |          | #EF9A9A  | <img src="https://dummyimage.com/50x12/EF9A9A/EF9A9A.png" /> |
|    |          | #E57373  | <img src="https://dummyimage.com/50x12/E57373/E57373.png" /> |
|    |          | #EF5350  | <img src="https://dummyimage.com/50x12/EF5350/EF5350.png" /> |
|    |          | #E53935  | <img src="https://dummyimage.com/50x12/E53935/E53935.png" /> |
|    |          | #D32F2F  | <img src="https://dummyimage.com/50x12/D32F2F/D32F2F.png" /> |
|    |          | #C62828  | <img src="https://dummyimage.com/50x12/C62828/C62828.png" /> |
|    |          | #B71C1C  | <img src="https://dummyimage.com/50x12/B71C1C/B71C1C.png" /> |
|    |          | #FF5252  | <img src="https://dummyimage.com/50x12/FF5252/FF5252.png" /> |
|    |          | #D50000  | <img src="https://dummyimage.com/50x12/D50000/D50000.png" /> |
| F  | Pink     | #E91E63  | <img src="https://dummyimage.com/50x12/E91E63/E91E63.png" /> |
|    |          | #FCE4EC  | <img src="https://dummyimage.com/50x12/FCE4EC/FCE4EC.png" /> |
|    |          | #F8BBD0  | <img src="https://dummyimage.com/50x12/F8BBD0/F8BBD0.png" /> |
|    |          | #F48FB1  | <img src="https://dummyimage.com/50x12/F48FB1/F48FB1.png" /> |
|    |          | #F06292  | <img src="https://dummyimage.com/50x12/F06292/F06292.png" /> |
|    |          | #EC407A  | <img src="https://dummyimage.com/50x12/EC407A/EC407A.png" /> |
|    |          | #D81B60  | <img src="https://dummyimage.com/50x12/D81B60/D81B60.png" /> |
|    |          | #C2185B  | <img src="https://dummyimage.com/50x12/C2185B/C2185B.png" /> |
|    |          | #FF80AB  | <img src="https://dummyimage.com/50x12/FF80AB/FF80AB.png" /> |
|    |          | #FF4081  | <img src="https://dummyimage.com/50x12/FF4081/FF4081.png" /> |
|    |          | #F50057  | <img src="https://dummyimage.com/50x12/F50057/F50057.png" /> |

```
        Black:  "black",  // 0
	Brown:  "brown",  // 1
	Grey:   "grey",   // 2
	White:  "white",  // 3
	Purple: "purple", // 4
	Gold: "gold",     // 5
	Blue:   "blue",   // 6
	Cyan:   "cyan",   // 7
	Teal:   "teal",   // 8
	Green:  "green",  // 9
	Lime:   "lime",   // A
	Yellow: "yellow", // B
	Magenta: "magenta",  // C
	Orange: "orange", // D
	Red:    "red",    // E
	Pink:   "pink",   // F
```

## Issues ##
- ~~[Improved color indexing #7](https://github.com/photoprism/photoprism/issues/7)~~

## Links ##
- https://opencv.org/
- https://github.com/RobCherry/vibrant

**[[Back to Metadata| Metadata]]** - see also: [[Image Classification]], [[Face Recognition]], [[Geocoding]]
