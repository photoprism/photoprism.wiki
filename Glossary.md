#### Photo ####
A photo is a still image and may have multiple image representations (e.g. JPEG and RAW) as well as sidecar files (e.g. XMP).

#### Image ####
An image is a single file, either JPEG or RAW. We don't consider GIF or PNGs images in our sense as these formats are not used for photography, see [PNG not supported? #38](https://github.com/photoprism/photoprism/issues/38).

#### Import ####
The process of merging a set of images with the existing collection. Only images including their sidecar files should be imported as PhotoPrism is not a general file storage solution.

#### Indexing ####
The process of scanning through the existing collection and building a search index. See [[Indexing]]. Includes  [[Color Extraction]], [[Image Classification]], [[Face Detection]] as well as extracting [[Metadata]] from [[Sidecar Files]] or other sources.