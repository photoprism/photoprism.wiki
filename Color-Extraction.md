We've reimplemented color indexing using a 3x3 thumbnail. It enables us to search specific parts of an image. Our previous algorithm was not deterministic, so search would have returned different results every time.

Demo: https://demo.photoprism.org/photos?q=green

## Colors ##

See https://vuetifyjs.com/en/framework/colors

TODO: Complete table with ID, Color Name, HTML Code and Sample

| ID | Name     | Code     | Sample                                                       |
| -- | -------- | -------- | ------------------------------------------------------------ |
| 0  | Black    | #000000  | <img src="https://dummyimage.com/50x12/000000/000000.png" /> |
| 1  | Brown    | #795548  | <img src="https://dummyimage.com/50x12/795548/795548.png" /> |
| F  | Pink     | #E91E63  | <img src="https://dummyimage.com/50x12/E91E63/E91E63.png" /> |

```
        Black:  "black",  // 0
	Brown:  "brown",  // 1
	Grey:   "grey",   // 2
	White:  "white",  // 3
	Purple: "purple", // 4
	Indigo: "indigo", // 5
	Blue:   "blue",   // 6
	Cyan:   "cyan",   // 7
	Teal:   "teal",   // 8
	Green:  "green",  // 9
	Lime:   "lime",   // A
	Yellow: "yellow", // B
	Amber:  "amber",  // C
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
