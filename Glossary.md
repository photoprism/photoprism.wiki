#### Photo ####
A photo is a still image and may have multiple concrete representations (e.g. JPEG, RAW, color, monochrome,...) as well as sidecar files (e.g. XMP).

#### Image ####
An image is a single file, either JPEG or RAW. We don't consider GIF or PNGs images in our sense as these formats are not used for photography, see [PNG not supported? #38](https://github.com/photoprism/photoprism/issues/38).

#### Sidecar File ####
Sidecar files store metadata which is not supported by the format of a source file or created later. There may be one or more sidecar files for each source file.

#### JPEG ####
Images that are encoded according to JPEG File Interchange Format (JFIF ISO/IEC 10918-5:2013) - a commonly used method of lossy compression for digital images, particularly for images produced by digital photography. JPEG files are relatively small and can be displayed by most devices. They often contain EXIF metadata, whereas PNG or GIF files typically don't.

#### TIFF ####
Tagged Image File Format, abbreviated TIFF or TIF, is a file format for storing images. It uses lossless compression and is supported on most devices and operating systems. Like JPEG and RAW, it can contain EXIF information. TIFF files are usually very large, similar to RAW.

#### RAW ####
RAW image files contain minimally processed data from the image sensor of a digital camera or film scanner. They usually can not be displayed directly by most devices, although some operating systems added support for displaying a preview. RAWs are meant to be processed by a RAW converter where precise adjustments can be made before conversion to a standard file format like JPEG for storage, printing, or sharing. There are dozens, if not hundreds, of RAW formats in use by different models of digital equipment.

#### XMP ####
[Extensible Metadata Platform](http://www.adobe.com/devnet/xmp.html) (XMP) is a common sidecar file format for metadata. It is defined by the Adobe XMP Specification [Part 1](http://wwwimages.adobe.com/content/dam/Adobe/en/devnet/xmp/pdfs/XMP%20SDK%20Release%20cc-2016-08/XMPSpecificationPart1.pdf), [Part 2](http://wwwimages.adobe.com/content/dam/Adobe/en/devnet/xmp/pdfs/XMP%20SDK%20Release%20cc-2016-08/XMPSpecificationPart2.pdf) and [Part 3](http://wwwimages.adobe.com/content/dam/Adobe/en/devnet/xmp/pdfs/XMP%20SDK%20Release%20cc-2016-08/XMPSpecificationPart3.pdf).

#### EXIF ####
Exchangeable image file format ([[EXIF]]) is a standard that specifies the metadata for images created by digital cameras and smartphones. EXIF data is usually embedded within a RAW, JPEG or TIFF but can also be used in XMP sidecar files. It can contain information about the camera, lens, date, time and location.

#### Import ####
The process of merging a set of images with the existing collection. Only images including their sidecar files should be imported as PhotoPrism is not a general file storage solution.

#### Indexing ####
The process of scanning through the existing collection and building a search index. See [[Indexing]]. Includes  [[Color Extraction]], [[Image Classification]], [[Face Detection]] as well as extracting [[Metadata]] from [[XMP]] files or other sources.

#### Collection ####
All photos that belong to one person or organization.

#### Library ####
The specific folder or storage location where originals are after they were imported.

#### Originals ####
Files that were created by a camera (e.g. RAW or JPEG) or derived by conversion (e.g. a JPEG with the same resolution plus optional sidecar files).

#### Thumbnails ####
Files that were created from a JPEG original for the purpose of displaying it in a browser or uploading it to external sites or services. They typically have a lower resolution, a higher compression or a different aspect ratio than originals.