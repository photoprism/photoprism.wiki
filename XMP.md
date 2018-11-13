XMP (Extensible Metadata Platform) is the standard sidecar file format supported by Adobe Lightroom. While YAML files might be easier to understand, read and edit for humans, using the XML-based XMP format would simplify migrating from Lightroom a lot and we could leverage the documented standard.

## Todo ##
- Experiment with Adobe Lightroom to see how it uses sidecar files
- Create a matrix showing what fields are used/supported by which application/tool (Photoshop, Lightroom, Darktable and others, see [[Converting RAW to JPEG]]

## Issues ## 
- [Store metadata in the filesystem #4](https://github.com/photoprism/photoprism/issues/4)
- [Compare the quality and XMP compatibility of different RAW converters #65](https://github.com/photoprism/photoprism/issues/65)

## Links ##
- [XMP Specification](http://archimedespalimpsest.net/Documents/External/XMP/XMPSpecificationPart2.pdf)