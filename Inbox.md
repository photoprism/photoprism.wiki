Our clipboard for unsorted correspondence that contains good advice, interesting ideas or valuable feedback.

### Really helpful advice concerning photo indexing / facial recognition from Emmanuel Leroy ###

_Warning: Lots to read and understand. We keep it here until we are done._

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

---

Quick follow up on my experience with the image processing, that maybe useful fro your implementation:

* I run my processing on a machine but the pictures are on a NAS. I know in your setup you require people to load file into your folder, and you're looking at web upload, but it seems unrealistic to require the user to copy terrabytes of images over, so in my case I just point to the folder to scan.
In order to start showing the images in the UI right away, I scan file names first, and I can show the original image, then queue the filename to be processed, to gen the thumbnails and the rest.
Even that way it takes several minutes (like 10-15min) to scan my image set. Disk O/I being the killer.

* Processing is slow. It's especially slow because the various processing libraries used have APIs to read file from a filename, but not from a buffer, so I end up having to load the image from disk multiple times to go through the multiple steps. Not ideal.
To circumvent this and speed things up, I have been copying the images in batch to a RAMdisk on the processing machine, then run processing steps loading the files from RAMdisk.

* Regarding face recognition: I applied the face detection from dlib on my images (I test on ~100k images) and it works well... except that dlib find faces that may be super small on the picture, and the quality of the face thumbnail is very poor. So, there need to be a size thresholding to avoid processing faces that are too low quality.
After face recognition, I applied regular kMeans to the face encodings, and am getting pretty reasonable results. It's best to set a high number of clusters at first (like 1/10th of the number of faces found) and ask the user to label the clusters. Then once a cluster is labelled, take the mean face encoding of that cluster, and run a second pass across the other nearest clusters to see if they match closely enough. In my case, I had 15k faces or so. When clustering with large clusters (1/100th of the set) I ended up with a bunch of false positives. With smaller clusters, some clusters end up being of the same person, but it's easy to aggregate them on the second pass.

---

A few comments, and answers:

I know go is faster when it comes to serving web pages and processing, since it is compiled, but in your case all the processing is done with another framework anyway. 
You use TensorFlow, which is basically a python wrapper around another C++ interface, so Go has little to do with it. I use python as a wrapper around C++ libraries too.
The processing overhead is in loading the files over the network. 
Most of these interfaces use a file loader, which take a file name, not an image blob, as input, and that is the problem.
I certainly don't want to use any external REST API to do any processing; that'd be going against the privacy requirements, and going through an internal REST API makes no sense. I have a worker scanning for files and processing them, indexing and pushing the meta data to a DB, like you do.

dlib is the standard for face recognition, yes. There is a Go wrapper as you know. 
The trick I was saying is to make sure you filter out the faces that are too small to be of good quality, otherwise you end up with a lot of crappy faces that yield poor matching when clustering them.

As far as object recognition, I use Yolov3. Yolo is integrated in many frameworks, so it's easy to use, and it's also one of the faster object recognition engine out there, able to do real time video (with a beefy GPU though). You can use the engine with different datasets. You can also retrain Yolo on your own categories, but that means you need labeled data to feed to it.


> What is my best option when I want to find specific cats? Is there a
> way to "add training" to the imagenet inception model or would I use
> something like dlib facial recognition? How does dlib compare to
> TensorFlow?

I think you're confused about these frameworks, libraries, datasets and all, and I can understand that: it's a lot of names for various things that work together:

dlib is a framework for machine learning, but it's mostly known for its face detection capability. 
When people talk about dlib face detection, they mean using the engine that uses a pre-trained model, (some convolution neural net that was tuned for face detection). It detects faces, and locates them so you can extract the face out of a picture. You can also convert a face to a vector so it can be compared to another face, and therefore you can do face recognition using known faces. 
To define the known faces, you first need to cluster the faces into groups and label them (and you would usually use the centroid vector of the group of faces as the reference for this person). 
Then dlib can help you recognize a face from an unknown picture by comparing to the known (labeled) faces you detected to the unknown picture.

TensorFlow, like Torch (and PyTorch) is a framework to build, train and test machine learning and deep learning models. It comes with a server to serve trained models as well. 
You can use dlib as well to build models, but TensorFlow and PyTorch have picked up in popularity because of their ability to be used on cloud CPU/GPU clusters. 
Actually TensorFlow was originally designed to work on TPU, (Tensor Processing Unit), special hardware designed by Google, that is now becoming available on cloud providers like AWS.
With TensorFlow or PyTorch, you can do whatever you want, and build your own neural network. However to build and train a network, you need labelled data. ImageNet is a dataset of labelled images, that can be used to train a neural net. Inceptionv2/v3 is a neural net model. Inception ImageNet would refer to a pre-trained Inception model, trained on the ImageNet dataset.
When you're saying you're using TensorFlow Inception ImageNet, I assume you mean you use the TensorFlow server to serve the Inception model trained on the ImageNet dataset; but you haven't actually trained a deep learning model.

So when you ask about 'adding training' to a model, there are various things to consider:
Training a complex model from scratch can take days, if not weeks on a cluster of GPU machines. It usually requires millions of labelled images to get good accuracy.
What's much more cost effective, is typically to use a trained model, and extend the training with a new set of images: i.e. the model has already learned to recognize features from millions of images, and you can now feed it a smaller set of labelled images with different labels and it will learn from where it was to identify the new classes. Deep learning models recognize 'shapes' (features), and a set of shapes form an object. Using a pre-trained model, you take advantage of the set of 'shapes' the model knows already and extend its ability to recognize object from those 'shapes'. You still need a set of labelled data.

Of course you can just use a model that is pre-trained, and it will detect whatever it has been trained to detect. 
Yolov3 detects 80 classes of objects. Yolo OpenImage has 600 classes i think.

I used yolo to find people, then use dlib to find faces. That's why it's a multi step process and files need to be opened multiple times...

In my own case, I don't even intend on trying to train a model: first it is very long and CPU/GPU intensive, but I'd need labelled images. The public image sets are out there, but then models have already been trained on them, so unless you are trying to expand a model in some novel way, there is no need to spend time training an existing model (like Inception or something else)

Let's say you have a model that detects 600 objects. When you'll search for photos with those exact object keywords, you'll get matches. You can extends this greatly by using NLP (natural language processing) to pick up similar words. For example if the classes detected include beach, you might want 'ocean', 'sand', 'water' to also match those... 
Again, it's a pretty simple clustering task: you now need to convert words into vectors, and there is cool tools for that like Word2Vec, and then compare the obtained vector to the classes your model detects: convert the recognized class names to vectors too, and use simple euclidian distance as used in kNN clustering to compute the class closest to the search word(s) used in the search, then pull out the images that match the class found. You might even use multiple class comparison and pull images matching a set of classes.

It's not perfect. It wont find anything and everything, but it's already way better than having to browse all your pictures to find stuff.

I hope this helps.

---

>Ok, sounds like TensorFlow is not the standard for this and better
>don't use it. I would like to reduce the dependencies as much as
>possible.

dlib for face recognition, opencv for color clustering, opencv + yolo for o=
bject detections, caffe for the NSFW stuff...
each task you might want to do will require a different model.
I'm trying to use SOTA models for each, but they are not all under the same=
 framework. That is one of the big problems here.

> How do I know faces are too small? Or do you mean photos too small? I
> only find the faces after detection...

you find images, and then face recognize.
found faces need to be big enough to be of decent quality.
I haven't set a threshold, but 50x50 pixels is a bare minimum I think.


I'm mainly confused about interoperability and what library is best
for which task. For example, I noticed that people do convert models
from one library to another, but there doesn't seem to be a standard
like HTML for Web pages. One of the reasons why we had the idea to
stick with TensorFlow. From what you write, it seems like it's common
to build a model with TensorFlow as it's best for "building, training
and testing" and then use it with dlib at the end?

Well, welcome to the world of research where everyone likes to build tools =
and then try to get it adopted by others:
TensorFlow, PyTorch, Caffe, Keras... they all do the same things, just a li=
ttle differently, have different hardware support, different way to deploy =
etc...
it's all about preference.
but yes, people try to adapt the models between platforms, because what win=
s in the end is the accuracy of your model.
So, Inception is the best model for image recognition at some point, and it=
 was built on TensorFlow? Well someone who works on PyTorch will want to tr=
y it there and re-write the model code to run it on PyTorch.
Same 'model', i.e. same layers composition, order etc... but different code=
 structure in different frameworks
In the end, a trained model is just a bunch of matrices with numbers, so th=
e trained model tends to be useable in other frameworks, yet sometimes need=
s to be adapted so you can extract the right params out of it.


Ok, perfect. That's what I thought. Still wasn't sure if some models
(those that are "free"?) are read-only or not suitable for this for
some reason. The devil is in the details.

Trained models are a bunch of numbers: the 'weights' of the coefficients of=
 the network.
So there is no 'read-only' model. There are coefficients for a model.
Then you need to code of the model, load the coefficients from the trained =
model into the model initial matrices (i.e. take the trained model as the i=
nitial state)
and then run training again, feeding it new images as input and new labels =
as outputs.

> Of course you can just use a model that is pre-trained, and it will detec=
t
> whatever it has been trained to detect.
> Yolov3 detects 80 classes of objects. Yolo OpenImage has 600 classes i
> think.
>
> I used yolo to find people, then use dlib to find faces. That's why it's =
a
> multi step process and files need to be opened multiple times...

This is why I though it might be good for performance to use the same
library e.g. TensorFlow for everything so that the input tensor can be
reused and also some of the code. Of course a good result is more
important.
understood, and that's good thinking, but that's a lot of work to aggregate=
 a bunch of models together to do this.

The thing is that this kind of research tends to be very specific: some gro=
ups focus on face detection, some groups focus on object detection,
the push has been from the self driving car industry to recognize a bunch o=
f stuff as fast as possible; from Google mapping group to recognize house n=
umbers, from YouTube to detect
specific branded objects in videos so they can place ads etc...
Deep Learning solves very specific problems, so if you want to solve a bunc=
h of problems in one box, you end up having to load a bunch of different de=
pendencies.
but hey, maybe there are models for face detection in TensorFlow. Maybe som=
eone ported the dlib model to TF. I don't know, worth looking into it.
On my side I've used what was most popular and recognized, because it's sup=
ported. There is enough details to figure out without trying to dig into so=
mething that is not maintained/supported.
Things change quickly too in this field. TF was the #1 framework like a yea=
r or so ago, but PyTorch is becoming the next big thing because it's more f=
lexible to train mutable networks.
Who knows what will be the standard in a couple years!

> We will have labeled images of specific cats. Maybe not enough. We
> also do this to experiment and TensorFlow seems to have great tools
> for this.

for sure, TF has a great tool suite.
However, you don't necessarily need specific cats as you need to know `is a=
 cat / is not a cat` so the model learn about the features of a cat.
the key is detecting cats, then using the features detected as an input vec=
tor for a clustering task.

---
E-mail from Basti S. (sorry, in German, but contains some good ideas):

Habe einen Bilderbestand von rund 100.000 Bilder. Wäre cool die Software kann das ab.

Wünschenswert wären folgende Funktionen in Zukunft:
- die Möglichkeit ein Album per ZIP herunterzuladen
- ganz einfaches Tagging von Favoriten
- Anzeige von Metadaten mit einem Knopfdruck zum ein und ausblenden
- ein Zeitstrahl mit dem ich sehe wann Bilder entstanden sind und gezielt ein Datum oder auch z.b. mehrere Tage auswählen kann.
- wie ich schon gelesen habe, ein Read only Zugriff zum gucken
- ein shortcut mit dem ich Bilder als "abgelehnt" bewerten kann. Diese sollen allerdings nicht direkt gelöscht werden sondern in einer Kategorie "abgelehnt" erscheinen wo ich die Möglichkeit habe mich anders zu entscheiden oder endgültig zu löschen
- eine Möglichkeit Bilder direkt im Bildbearbeitungsprogramm zu öffnen

---

See also **[[Ideas]]**, **[[Related]]**, **[[Love]]**, **[[Concerns]]**, **[[Research]]** and **[[Privacy]]**.