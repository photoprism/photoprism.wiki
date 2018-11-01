Collection of links, ideas and feedback. Only keep what is (still) relevant.

## Links ##
* https://www.reddit.com/r/golang/comments/9nwjpf/photoprism_personal_photo_management_powered_by/
* https://www.reddit.com/r/selfhosted/comments/9op2kn/photoprism_new_selfhosted_free_software_photo/
* https://news.ycombinator.com/item?id=18211972
* https://softwarerecs.stackexchange.com/questions/47756/digital-asset-management-for-photography
* https://www.kickstarter.com/projects/monument/the-worlds-smartest-photo-storage-and-management-d - similar idea, but as a device and not open-source

## Helpful write-up concerning photo indexing / facial recognition from Emmanuel Leroy ##

I used MongoDB right now to index stuff, just because it's easy to dump a bunch of JSON into it and sort it out later. I'd prefer something like SQLLite later one for a desktop app, but I'm open.

for the ingestion, I run multiple passes.
* Generate thumbnails and hash. I name the thumbnails with the hash, so I avoid generating multiple thumbnails for the same exact match. Generating thumbnails is fairly fast and gets you seeing something quickly. The other taks tend to take some time, so no need for the user to wait to 'see' the pictures.
* generate color histograms. I have this working but I'm not quite sure it's so useful afterall. My goal was to eventually try to classify images by 'type' like city vs landscape vs people etc... but clustering by color is actually a bit complicated
* generate quality score. I use the BRISQUE algorithm. It's the fastest thing that's dosn't require a reference. https://ieeexplore.ieee.org/document/6272356 
It's somewhat useful, but mostly identify images that are noisy or out of focus. It also tends to find my pictures that have a lot of patterns to be 'low quality.' 
* generate object tags. I used Yolov3, which classifies with 80 classes. It's fairly fast even on CPU (1-3fps depending on CPU). Not the greatest to differentiate things like different animals for example. I looked at Yolo9000 but there is no OpenCV implementation, and would need to tap into the C++ API directly. Now testing Yolov3 with openimage set which has 601 classes.
* generate face encodings from filtering the yolo tagged images based in having found a 'person' class. I use dlib, and it's literally 3 lines of code in python with the 'face_detection' package
Beside that, I have also implemented a simple clustering by date range (i.e. pictures taken within a day, a week or month) so it's easy to show pictures that were taken around the same time. (like if you search in one way, then you might want to find 'similar' pictures, or pictures taken around the same time. 

Not implemented yet:
* I want to do face clustering to group similar faces, and prompt the user to tag them, then it can do face recognition across the full set and future pictures. That is also literally 5 lines of code in python with dlib.
* I mentioned NSFW, it's a bit more involved since it runs on Caffe, yet another DL framework, but I think it would be useful to filter out / identify nudity in pics (yeah, i have some of those, and I'd want to filter them out when I want to demo the 'product'). The idea is to use Yahoo open source model https://github.com/yahoo/open_nsfw
* For a search to work well, it would need to search for similar word and map them to the classes detected by Yolo or your object detection framework of choice, so I'd use NLP tools like WordVec to convert search terms to vectors and compare by KNN clustering to the classes on hand. That should also be pretty trivial.

I hope that helps in your project. If I can help with the code, I'm happy to, but it seems to me that doing all this in Go is a lot of overhead in building bindings for those projects. 
Maybe it's been done before and there are packages for these. I know there is GoCV for OpenCV, not sure how complete it is. 
I can find a few Go packages for dlib, so you might be good there too...

Quick follow up on my experience with the image processing, that maybe useful fro your implementation:

* I run my processing on a machine but the pictures are on a NAS. I know in your setup you require people to load file into your folder, and you're looking at web upload, but it seems unrealistic to require the user to copy terrabytes of images over, so in my case I just point to the folder to scan.
In order to start showing the images in the UI right away, I scan file names first, and I can show the original image, then queue the filename to be processed, to gen the thumbnails and the rest.
Even that way it takes several minutes (like 10-15min) to scan my image set. Disk O/I being the killer.

* Processing is slow. It's especially slow because the various processing libraries used have APIs to read file from a filename, but not from a buffer, so I end up having to load the image from disk multiple times to go through the multiple steps. Not ideal.
To circumvent this and speed things up, I have been copying the images in batch to a RAMdisk on the processing machine, then run processing steps loading the files from RAMdisk.

* Regarding face recognition: I applied the face detection from dlib on my images (I test on ~100k images) and it works well... except that dlib find faces that may be super small on the picture, and the quality of the face thumbnail is very poor. So, there need to be a size thresholding to avoid processing faces that are too low quality.
After face recognition, I applied regular kMeans to the face encodings, and am getting pretty reasonable results. It's best to set a high number of clusters at first (like 1/10th of the number of faces found) and ask the user to label the clusters. Then once a cluster is labelled, take the mean face encoding of that cluster, and run a second pass across the other nearest clusters to see if they match closely enough. In my case, I had 15k faces or so. When clustering with large clusters (1/100th of the set) I ended up with a bunch of false positives. With smaller clusters, some clusters end up being of the same person, but it's easy to aggregate them on the second pass.