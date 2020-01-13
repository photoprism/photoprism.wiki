We use the [disintegration/imaging](https://github.com/disintegration/imaging) package to create thumbnails.

For best results, you should (at least) set jpeg quality to 95 and use the "lanczos" filter. Obviously this will require significantly more storage and CPU time.

## Config Options ##

`--thumb-quality value, -q value`

jpeg quality of thumbnails (25-100) (default: 90) [$PHOTOPRISM_THUMB_QUALITY]

`--thumb-size value, -s value`

pre-render size limit in pixels (720-3840) (default: 2048) [$PHOTOPRISM_THUMB_SIZE]

`--thumb-limit value, -x value`

on-demand size limit in pixels (720-3840) (default: 3840) [$PHOTOPRISM_THUMB_LIMIT]

`--thumb-filter value, -f value`

resample filter (blackman, lanczos, cubic or linear) (default: "cubic") [$PHOTOPRISM_THUMB_FILTER]

## Example ##

You can limit the size of JPEG thumbnails using the `-s` parameter when you run commands:

```
photoprism -s 720 start
```

The minimum size is 720px. This will render the following images:

![Screenshot 2020-01-08 at 22 10 30](https://user-images.githubusercontent.com/301686/72016344-e5fdfb80-3263-11ea-95b3-00564156140f.png)

500px is used for tiles in search results, the others are mostly needed for classification.

Size is still ~550kb with high quality (95). With lower JPEG quality (80), you'll get it down to ~100kb:

```
photoprism -s 720 -q 80 start
```

This page demonstrates and discusses the effects of JPEG compression: http://fotoforensics.com/tutorial-estq.php

Image classification obviously works better with sharp images, so it's possible you'll get less accurate labels with higher compression. Please share your experience.

If size limit is exceeded, for example because you use a large screen, originals will be used for displaying images in the frontend. This might result in the image displayed with wrong rotation if the browser doesn't rotate it automatically.

## Resampling Filters ##

Original image:

![srcImage](https://github.com/disintegration/imaging/blob/master/testdata/branches.png)

The same image resized from 600x400px to 150x100px using different resampling filters.
From faster (lower quality) to slower (higher quality):

Filter                    | Resize result
--------------------------|---------------------------------------------
Nearest Neighbor          | ![dstImage](https://github.com/disintegration/imaging/blob/master/testdata/out_resize_nearest.png) 
Bilinear                  | ![dstImage](https://github.com/disintegration/imaging/blob/master/testdata/out_resize_linear.png)
Sharp Bicubic             | ![dstImage](https://github.com/disintegration/imaging/blob/master/testdata/out_resize_catrom.png)
Lanczos                   | ![dstImage](https://github.com/disintegration/imaging/blob/master/testdata/out_resize_lanczos.png)

## Links ##
- https://en.wikipedia.org/wiki/Comparison_gallery_of_image_scaling_algorithms
- https://en.wikipedia.org/wiki/Lanczos_resampling
- https://en.wikipedia.org/wiki/Image_scaling

Back to: **[[Photo-Library]]**