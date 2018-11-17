We use the [disintegration/imaging](https://github.com/disintegration/imaging) package to create thumbnails using a high-quality resampling filter (Lanczos).

## Resampling filters comparison ##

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