PhotoPrism aims at providing excellent support for [RAW images](https://en.wikipedia.org/wiki/Raw_image_format) of all camera brands and models. Most photographers don't use JPEG as the primary file format when shooting with a DSLR, sometimes there's not even a JPEG version of a photo yet. 

Since we need JPEGs to create smaller [[thumbnails]] and browsers only support JPEG, a JPEG version should be created for every RAW during import (keep both files and avoid showing duplicates in the UI). While there are many tools for that, not all of them provide the same image quality and support [XMP sidecar](https://en.wikipedia.org/wiki/Extensible_Metadata_Platform) files:

- [darktable](https://www.darktable.org/) - popular open-source photography app and raw developer; available for Mac, Linux and Windows; supports XMP (compatible with photoshop/lightroom?)
- Mac OS X ships with [sips](https://coderwall.com/p/nhp7mq/convert-raw-photos-to-jpg-in-the-mac-os-terminal): `sips -s format jpeg IMAGE.RAW --out IMAGE.JPG`
- [Photivo](http://photivo.org/) - open-source photo processor; available for Mac, Linux and Windows; no XMP support?
- [RawTherapee](https://rawtherapee.com/) - open-source RAW image processing app; available for Mac, Linux and Windows; no XMP support?
- [digiKam](https://www.digikam.org/about/) - open-source digital photo management application based on Qt (KDE); available for Mac, Linux and Windows; supports XMP (compatible with photoshop/lightroom?)
- [UFRaw](http://ufraw.sourceforge.net/) - Unidentified Flying Raw is a utility to read and manipulate raw images from digital cameras

## Adobe Photoshop / Lightroom ##

Ideally we can convert images directly with Photoshop or Lightroom, if installed. It seems like Photoshop comes with some sort of command-line automation tool based on NodeJS:
https://github.com/adobe-photoshop/generator-core

See https://photo.stackexchange.com/questions/39532/command-line-approach-to-develop-raw-images-with-adobe-xmp-sidecars

## Using darktable as a library ##

We had the idea to use [cgo](https://golang.org/cmd/cgo/) and link directly against `libdarktable.so` to convert RAW images to JPEG, see [darktable-dev mailing list](https://www.mail-archive.com/darktable-dev@lists.darktable.org/msg03608.html). However this requires calling/wrapping a large number of C functions and also has other [disadvantages](https://dave.cheney.net/2016/01/18/cgo-is-not-go). The idea is postponed until a clear benefit becomes visible. Running `darktable-cli` or any other binary that does the job (see above) seems to be the way to go.

## Todo / Reading List ##
- [Compare the quality and XMP compatibility of different RAW converters #65](https://github.com/photoprism/photoprism/issues/65)
- Investigate if PhotoShop or Lightroom can be used to convert images on the command line
- Collect example RAW files of common camera brands and models
- Figure out how we can implement "auto-enhance" (automatically fix exposure and write XMP file while converting to JPEG)
- https://howtogimp.com/raw-photos-in-gimp/ - RAW converters to use with GIMP

Next: **[[High-Efficiency-Image-File-Format]]**

Back to: **[[Photo-Library]]**