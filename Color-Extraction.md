We've reimplemented color indexing using a 3x3 thumbnail. It enables us to search specific parts of an image. Our previous algorithm was not deterministic, so search would have returned different results every time.

Demo: https://demo.photoprism.org/photos?q=green

## Colors ##

See https://vuetifyjs.com/en/framework/colors

TODO: Complete table with ID, Color Name, HTML Code and Sample

| ID | Name     | Code     | Sample                                                       |
| -- | -------- | -------- | ------------------------------------------------------------ |
| 0  | Black    | #000000  | <img src="https://dummyimage.com/50x12/000000/000000.png" /> |
| 1  | Brown    | #795548  | <img src="https://dummyimage.com/50x12/795548/795548.png" /> |
|    |          | #BCAAA4  | <img src="https://dummyimage.com/50x12/BCAAA4/BCAAA4.png" /> |
|    |          | #A1887F  | <img src="https://dummyimage.com/50x12/A1887F/A1887F.png" /> |
|    |          | #8D6E63  | <img src="https://dummyimage.com/50x12/8D6E63/8D6E63.png" /> |
|    |          | #6D4C41  | <img src="https://dummyimage.com/50x12/6D4C41/6D4C41.png" /> |
|    |          | #5D4037  | <img src="https://dummyimage.com/50x12/5D4037/5D4037.png" /> |
|    |          | #4E342E  | <img src="https://dummyimage.com/50x12/4E342E/4E342E.png" /> |
|    |          | #3E2723  | <img src="https://dummyimage.com/50x12/3E2723/3E2723.png" /> |
| 2  |  Grey    | #9E9E9E  | <img src="https://dummyimage.com/50x12/9E9E9E/9E9E9E.png" /> |
|    |          | #E0E0E0  | <img src="https://dummyimage.com/50x12/E0E0E0/E0E0E0.png" /> |
|    |          | #BDBDBD  | <img src="https://dummyimage.com/50x12/BDBDBD/BDBDBD.png" /> |
|    |          | #757575  | <img src="https://dummyimage.com/50x12/757575/757575.png" /> |
|    |          | #616161  | <img src="https://dummyimage.com/50x12/616161/616161.png" /> |
|    |          | #424242  | <img src="https://dummyimage.com/50x12/424242/424242.png" /> |
| 3  |  White   | #FFFFFF  | <img src="https://dummyimage.com/50x12/FFFFFF/FFFFFF.png" /> |
| 4  |  Purple  | #9C27B0  | <img src="https://dummyimage.com/50x12/9C27B0/9C27B0.png" /> |
|    |          | #F3E5F5  | <img src="https://dummyimage.com/50x12/F3E5F5/F3E5F5.png" /> |
|    |          | #E1BEE7  | <img src="https://dummyimage.com/50x12/E1BEE7/E1BEE7.png" /> |
|    |          | #CE93D8  | <img src="https://dummyimage.com/50x12/CE93D8/CE93D8.png" /> |
|    |          | #BA68C8  | <img src="https://dummyimage.com/50x12/BA68C8/BA68C8.png" /> |
|    |          | #AB47BC  | <img src="https://dummyimage.com/50x12/AB47BC/AB47BC.png" /> |
|    |          | #8E24AA  | <img src="https://dummyimage.com/50x12/8E24AA/8E24AA.png" /> |
|    |          | #7B1FA2  | <img src="https://dummyimage.com/50x12/7B1FA2/7B1FA2.png" /> |
|    |          | #6A1B9A  | <img src="https://dummyimage.com/50x12/6A1B9A/6A1B9A.png" /> |
|    |          | #4A148C  | <img src="https://dummyimage.com/50x12/4A148C/4A148C.png" /> |
|    |          | #EA80FC  | <img src="https://dummyimage.com/50x12/EA80FC/EA80FC.png" /> |
|    |          | #E040FB  | <img src="https://dummyimage.com/50x12/E040FB/E040FB.png" /> |
|    |          | #D500F9  | <img src="https://dummyimage.com/50x12/D500F9/D500F9.png" /> |
|    |          | #AA00FF  | <img src="https://dummyimage.com/50x12/AA00FF/AA00FF.png" /> |
|    |          | #673AB7  | <img src="https://dummyimage.com/50x12/673AB7/673AB7.png" /> |
|    |          | #EDE7F6  | <img src="https://dummyimage.com/50x12/EDE7F6/EDE7F6.png" /> |
|    |          | #D1C4E9  | <img src="https://dummyimage.com/50x12/D1C4E9/D1C4E9.png" /> |
|    |          | #B39DDB  | <img src="https://dummyimage.com/50x12/B39DDB/B39DDB.png" /> |
|    |          | #9575CD  | <img src="https://dummyimage.com/50x12/9575CD/9575CD.png" /> |
|    |          | #7E57C2  | <img src="https://dummyimage.com/50x12/7E57C2/7E57C2.png" /> |
|    |          | #5E35B1  | <img src="https://dummyimage.com/50x12/5E35B1/5E35B1.png" /> |
|    |          | #512DA8  | <img src="https://dummyimage.com/50x12/512DA8/512DA8.png" /> |
|    |          | #4527A0  | <img src="https://dummyimage.com/50x12/4527A0/4527A0.png" /> |
|    |          | #311B92  | <img src="https://dummyimage.com/50x12/311B92/311B92.png" /> |
|    |          | #B388FF  | <img src="https://dummyimage.com/50x12/B388FF/B388FF.png" /> |
|    |          | #7C4DFF  | <img src="https://dummyimage.com/50x12/7C4DFF/7C4DFF.png" /> |
| 5  | Gold     | #FFDF00  | <img src="https://dummyimage.com/50x12/FFDF00/FFDF00.png" /> |
|    |          | #D4AF37  | <img src="https://dummyimage.com/50x12/D4AF37/D4AF37.png" /> |
|    |          | #CFB53B  | <img src="https://dummyimage.com/50x12/CFB53B/CFB53B.png" /> |
|    |          | #C5B358  | <img src="https://dummyimage.com/50x12/C5B358/C5B358.png" /> |
|    |          | #BF9B30  | <img src="https://dummyimage.com/50x12/BF9B30/BF9B30.png" /> |
|    |          | #E5C100  | <img src="https://dummyimage.com/50x12/E5C100/E5C100.png" /> |
|    |          | #CCAC00  | <img src="https://dummyimage.com/50x12/CCAC00/CCAC00.png" /> |
|    |          | #B29600  | <img src="https://dummyimage.com/50x12/B29600/B29600.png" /> |
|    |          | #998100  | <img src="https://dummyimage.com/50x12/998100/998100.png" /> |
|    |          | #7F6B00  | <img src="https://dummyimage.com/50x12/7F6B00/7F6B00.png" /> |
| 6  | Blue     | #3F51B5  | <img src="https://dummyimage.com/50x12/3F51B5/3F51B5.png" /> |
|    |          | #C5CAE9  | <img src="https://dummyimage.com/50x12/C5CAE9/C5CAE9.png" /> |
|    |          | #5C6BC0  | <img src="https://dummyimage.com/50x12/5C6BC0/5C6BC0.png" /> |
|    |          | #3949AB  | <img src="https://dummyimage.com/50x12/3949AB/3949AB.png" /> |
|    |          | #303F9F  | <img src="https://dummyimage.com/50x12/303F9F/303F9F.png" /> |
|    |          | #283593  | <img src="https://dummyimage.com/50x12/283593/283593.png" /> |
|    |          | #1A237E  | <img src="https://dummyimage.com/50x12/1A237E/1A237E.png" /> |
|    |          | #536DFE  | <img src="https://dummyimage.com/50x12/536DFE/536DFE.png" /> |
|    |          | #3D5AFE  | <img src="https://dummyimage.com/50x12/3D5AFE/3D5AFE.png" /> |
|    |          | #304FFE  | <img src="https://dummyimage.com/50x12/304FFE/304FFE.png" /> |
|    |          | #2196F3  | <img src="https://dummyimage.com/50x12/2196F3/2196F3.png" /> |
|    |          | #E3F2FD  | <img src="https://dummyimage.com/50x12/E3F2FD/E3F2FD.png" /> |
|    |          | #BBDEFB  | <img src="https://dummyimage.com/50x12/BBDEFB/BBDEFB.png" /> |
|    |          | #90CAF9  | <img src="https://dummyimage.com/50x12/90CAF9/90CAF9.png" /> |
|    |          | #64B5F6  | <img src="https://dummyimage.com/50x12/64B5F6/64B5F6.png" /> |
|    |          | #42A5F5  | <img src="https://dummyimage.com/50x12/42A5F5/42A5F5.png" /> |
|    |          | #1E88E5  | <img src="https://dummyimage.com/50x12/1E88E5/1E88E5.png" /> |
|    |          | #1976D2  | <img src="https://dummyimage.com/50x12/1976D2/1976D2.png" /> |
|    |          | #1565C0  | <img src="https://dummyimage.com/50x12/1565C0/1565C0.png" /> |
|    |          | #0D47A1  | <img src="https://dummyimage.com/50x12/0D47A1/0D47A1.png" /> |
|    |          | #82B1FF  | <img src="https://dummyimage.com/50x12/82B1FF/82B1FF.png" /> |
|    |          | #448AFF  | <img src="https://dummyimage.com/50x12/448AFF/448AFF.png" /> |
|    |          | #2979FF  | <img src="https://dummyimage.com/50x12/2979FF/2979FF.png" /> |
|    |          | #03A9F6  | <img src="https://dummyimage.com/50x12/03A9F6/03A9F6.png" /> |
|    |          | #E1F5FE  | <img src="https://dummyimage.com/50x12/E1F5FE/E1F5FE.png" /> |
|    |          | #B3E5FC  | <img src="https://dummyimage.com/50x12/B3E5FC/B3E5FC.png" /> |
|    |          | #81D4FA  | <img src="https://dummyimage.com/50x12/81D4FA/81D4FA.png" /> |
|    |          | #4FC3F7  | <img src="https://dummyimage.com/50x12/4FC3F7/4FC3F7.png" /> |
|    |          | #29B6F6  | <img src="https://dummyimage.com/50x12/29B6F6/29B6F6.png" /> |
|    |          | #039BE5  | <img src="https://dummyimage.com/50x12/039BE5/039BE5.png" /> |
|    |          | #0288D1  | <img src="https://dummyimage.com/50x12/0288D1/0288D1.png" /> |
|    |          | #0277BD  | <img src="https://dummyimage.com/50x12/0277BD/0277BD.png" /> |
|    |          | #01579B  | <img src="https://dummyimage.com/50x12/01579B/01579B.png" /> |
|    |          | #80D8FF  | <img src="https://dummyimage.com/50x12/80D8FF/80D8FF.png" /> |
|    |          | #40C4FF  | <img src="https://dummyimage.com/50x12/40C4FF/40C4FF.png" /> |
|    |          | #00B0FF  | <img src="https://dummyimage.com/50x12/00B0FF/00B0FF.png" /> |
|    |          | #0091EA  | <img src="https://dummyimage.com/50x12/0091EA/0091EA.png" /> |
|    |          | #607D8B  | <img src="https://dummyimage.com/50x12/607D8B/607D8B.png" /> |
|    |          | #CFD8DC  | <img src="https://dummyimage.com/50x12/CFD8DC/CFD8DC.png" /> |
|    |          | #B0BEC5  | <img src="https://dummyimage.com/50x12/B0BEC5/B0BEC5.png" /> |
|    |          | #90A4AE  | <img src="https://dummyimage.com/50x12/90A4AE/90A4AE.png" /> |
|    |          | #78909C  | <img src="https://dummyimage.com/50x12/78909C/78909C.png" /> |
|    |          | #546E7A  | <img src="https://dummyimage.com/50x12/546E7A/546E7A.png" /> |
|    |          | #455A64  | <img src="https://dummyimage.com/50x12/455A64/455A64.png" /> |
|    |          | #37474F  | <img src="https://dummyimage.com/50x12/37474F/37474F.png" /> |
| 7  | Cyan     | #00BCD4  | <img src="https://dummyimage.com/50x12/00BCD4/00BCD4.png" /> |
|    |          | #E0F7FA  | <img src="https://dummyimage.com/50x12/E0F7FA/E0F7FA.png" /> |
|    |          | #B2EBF2  | <img src="https://dummyimage.com/50x12/B2EBF2/B2EBF2.png" /> |
|    |          | #80DEEA  | <img src="https://dummyimage.com/50x12/80DEEA/80DEEA.png" /> |
|    |          | #4DD0E1  | <img src="https://dummyimage.com/50x12/4DD0E1/4DD0E1.png" /> |
|    |          | #26C6DA  | <img src="https://dummyimage.com/50x12/26C6DA/26C6DA.png" /> |
|    |          | #00ACC1  | <img src="https://dummyimage.com/50x12/00ACC1/00ACC1.png" /> |
|    |          | #0097A7  | <img src="https://dummyimage.com/50x12/0097A7/0097A7.png" /> |
|    |          | #00838F  | <img src="https://dummyimage.com/50x12/00838F/00838F.png" /> |
|    |          | #006064  | <img src="https://dummyimage.com/50x12/006064/006064.png" /> |
|    |          | #84FFFF  | <img src="https://dummyimage.com/50x12/84FFFF/84FFFF.png" /> |
|    |          | #18FFFF  | <img src="https://dummyimage.com/50x12/18FFFF/18FFFF.png" /> |
|    |          | #00E5FF  | <img src="https://dummyimage.com/50x12/00E5FF/00E5FF.png" /> |
|    |          | #00B8D4  | <img src="https://dummyimage.com/50x12/00B8D4/00B8D4.png" /> |
| 8  | Teal     | #009688  | <img src="https://dummyimage.com/50x12/009688/009688.png" /> |
|    |          | #E0F2F1  | <img src="https://dummyimage.com/50x12/E0F2F1/E0F2F1.png" /> |
|    |          | #B2DFDB  | <img src="https://dummyimage.com/50x12/B2DFDB/B2DFDB.png" /> |
|    |          | #80CBC4  | <img src="https://dummyimage.com/50x12/80CBC4/80CBC4.png" /> |
|    |          | #4DB6AC  | <img src="https://dummyimage.com/50x12/4DB6AC/4DB6AC.png" /> |
|    |          | #26A69A  | <img src="https://dummyimage.com/50x12/26A69A/26A69A.png" /> |
|    |          | #00897B  | <img src="https://dummyimage.com/50x12/00897B/00897B.png" /> |
|    |          | #00796B  | <img src="https://dummyimage.com/50x12/00796B/00796B.png" /> |
|    |          | #00695C  | <img src="https://dummyimage.com/50x12/00695C/00695C.png" /> |
|    |          | #004D40  | <img src="https://dummyimage.com/50x12/004D40/004D40.png" /> |
|    |          | #A7FFEB  | <img src="https://dummyimage.com/50x12/A7FFEB/A7FFEB.png" /> |
|    |          | #64FFDA  | <img src="https://dummyimage.com/50x12/64FFDA/64FFDA.png" /> |
|    |          | #1DE9B6  | <img src="https://dummyimage.com/50x12/1DE9B6/1DE9B6.png" /> |
| 9  | Green    | #4CAF50  | <img src="https://dummyimage.com/50x12/4CAF50/4CAF50.png" /> |
|    |          | #E8F5E9  | <img src="https://dummyimage.com/50x12/E8F5E9/E8F5E9.png" /> |
|    |          | #C8E6C9  | <img src="https://dummyimage.com/50x12/C8E6C9/C8E6C9.png" /> |
|    |          | #A5D6A7  | <img src="https://dummyimage.com/50x12/A5D6A7/A5D6A7.png" /> |
|    |          | #81C784  | <img src="https://dummyimage.com/50x12/81C784/81C784.png" /> |
|    |          | #66BB6A  | <img src="https://dummyimage.com/50x12/66BB6A/66BB6A.png" /> |
|    |          | #43A047  | <img src="https://dummyimage.com/50x12/43A047/43A047.png" /> |
|    |          | #388E3C  | <img src="https://dummyimage.com/50x12/388E3C/388E3C.png" /> |
|    |          | #2E7D32  | <img src="https://dummyimage.com/50x12/2E7D32/2E7D32.png" /> |
|    |          | #1B5E20  | <img src="https://dummyimage.com/50x12/1B5E20/1B5E20.png" /> |
|    |          | #B9F6CA  | <img src="https://dummyimage.com/50x12/B9F6CA/B9F6CA.png" /> |
|    |          | #69F0AE  | <img src="https://dummyimage.com/50x12/69F0AE/69F0AE.png" /> |
|    |          | #00E676  | <img src="https://dummyimage.com/50x12/00E676/00E676.png" /> |
|    |          | #00C853  | <img src="https://dummyimage.com/50x12/00C853/00C853.png" /> |
|    |          | #8BC34A  | <img src="https://dummyimage.com/50x12/8BC34A/8BC34A.png" /> |
|    |          | #F1F8E9  | <img src="https://dummyimage.com/50x12/F1F8E9/F1F8E9.png" /> |
|    |          | #DCEDC8  | <img src="https://dummyimage.com/50x12/DCEDC8/DCEDC8.png" /> |
|    |          | #C5E1A5  | <img src="https://dummyimage.com/50x12/C5E1A5/C5E1A5.png" /> |
|    |          | #AED581  | <img src="https://dummyimage.com/50x12/AED581/AED581.png" /> |
|    |          | #9CCC65  | <img src="https://dummyimage.com/50x12/9CCC65/9CCC65.png" /> |
|    |          | #7CB342  | <img src="https://dummyimage.com/50x12/7CB342/7CB342.png" /> |
|    |          | #689F38  | <img src="https://dummyimage.com/50x12/689F38/689F38.png" /> |
|    |          | #558B2F  | <img src="https://dummyimage.com/50x12/558B2F/558B2F.png" /> |
|    |          | #33691E  | <img src="https://dummyimage.com/50x12/33691E/33691E.png" /> |
|    |          | #CCFF90  | <img src="https://dummyimage.com/50x12/CCFF90/CCFF90.png" /> |
|    |          | #B2FF59  | <img src="https://dummyimage.com/50x12/B2FF59/B2FF59.png" /> |
|    |          | #76FF03  | <img src="https://dummyimage.com/50x12/76FF03/76FF03.png" /> |
|    |          | #64DD17  | <img src="https://dummyimage.com/50x12/64DD17/64DD17.png" /> |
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
