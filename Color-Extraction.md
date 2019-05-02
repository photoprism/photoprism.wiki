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
| 7  | Cyan     | #00BCD4  | <img src="https://dummyimage.com/50x12/E91E63/E91E63.png" /> |
|    |          | #37474F  | <img src="https://dummyimage.com/50x12/37474F/37474F.png" /> |
|    |          | #37474F  | <img src="https://dummyimage.com/50x12/37474F/37474F.png" /> |
|    |          | #37474F  | <img src="https://dummyimage.com/50x12/37474F/37474F.png" /> |
| F  | Pink     | #E91E63  | <img src="https://dummyimage.com/50x12/E91E63/E91E63.png" /> |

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
