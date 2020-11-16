Welcome to the security-point-object-detection wiki!

# Phase-1 : data annotation types

  Image annotation methods suitable for the object detection.

       1. Bounding boxes : set a rectangle covering the selected objects. mainly there are two types
               (x1,y1,x2,y2) -> in this format refers to coordinates of lower left corner & upper right corner. [KITTI format]( this is the format support by cv2 & open VOC format.)

               (x,y,w,h) -> in this format (x,y) is the center of image and w & h refers to width and height. [normalized YOLO format]( this is the format that must feed to YOLO algorithm.)

       2. Polygonal segmentation : define complex polygonal shape near the object boundaries.
   
       3. Semantic Segmentation : define a label at every pixel , saying if there is an object what would be the its' type. [Used for masked-RCNN / YOLO-COCO models ]
       
       Here, method 2. & 3. are actually masking formats for object detection.

# Phase-2 : Training data storing types.

## 1. COCO (Common Object in COntext) : in COCO format there are 5 types -> { object detection, keypoint detection, stuff segmentation, panoptic segmentation, image captioning}
          here, we use .json file for annotate whole dataset. [can create seperate .json files to train, validation & test]
 ![COCO json format](https://miro.medium.com/max/390/1*riunJYd6HKeAlNeI2X-6Mg.png)
          
          **Terminology description in COCO format**
![template of info](https://miro.medium.com/max/875/1*uRKijcUYNpmqc9ISDLbUzg.png)
**info :** this is used for distinguished separate versions of same dateset.
![template for  data set licenses](https://miro.medium.com/max/875/1*fM2jBHNOQexKlO1hLrlr7A.png)
**Licenses :** generally, use creative common license in there.
[for more info](https://www.cessda.eu/Training/Training-Resources/Library/Data-Management-Expert-Guide/6.-Archive-Publish/Publishing-with-CESSDA-archives/Licensing-your-data) &
[for apply a license ](http://ufal.github.io/public-license-selector/)
          
![template of defining labels](https://miro.medium.com/max/875/1*AWtU8t_YOoyfnqenhNSZmg.png)
           
**Categories :** id must be an unique value. we can use super categories to interact with data set in more generalized manner.

![template of defining each image properties](https://miro.medium.com/max/875/1*MzOK-eQMb0R2OuM7FdZFhg.png)

**Images :** id must be an unique values over the data set. flickr_url, coco_url & data_captured are optinal.

![template of  object annotation](https://miro.medium.com/max/875/1*-X2_9_vgQorX6J9BF8webQ.png)

**Annotation :** there must be a separate annotation **for every object in the image** regardless of how many objects in the same image.


_id :_ unique to the object annotation.
_image_id :_ id of the given image.
_category_id :_ integer value related to the object category.
_segmentation :_ useful only if you feed data into model with segmentation algorithm.
                  there two format to enter segmentation to the object.you have to compress the vector you have to input. Because of it carries integer value for every pixel in the original image.

                  1. RLE (Run Length Encoding) : provides two facilities mainly,
                                                 > store mask compactly & make easy to operate on mask level. [intersection, union, etc.]

                  2. polygon : sake of simplicity it like defining boundaries of mask as coordinates. but algorithm wise it's more complex.

_area :_ number of pixels covered by **bounding box**
_bbox :_ box attributes in normalized COCO format.
_iscrowd :_ boolean value. if it's 0 then there is an object in the image. else there are several objects in the image.

## 2.Pascal VOC [ Pascal Visual Object Classes ] : this is specific version of format for store data for object detection [other than segmentation]. pascal VOC saves XML file **each individual image** in the data-set.

![general template of a open VOC file](https://miro.medium.com/max/706/1*J84PBv70HWVW_tJ2zQwd4g.png)


   **Terminology description in COCO format**
_Folder :_ Folder that contains the image.A lot useful to separate data-set to train, validation & test by directory.
_Filename :_ image file name in general context, this must be an unique value by default.
_path :_ folder directory toward the current image.
_Size :_ in pixel size, not in memory size. there are two common formats
      > <width> and <height> only , use for gray scaled images.
      > <width>, <height> and <depth> for **RGB images**.
 _segmented :_ value for this property is most likely to be 0, because of pascal VOC forces on boundary boxes.
_object :_ there are number of this attributed same the the number of objects in the image [ either they are same class or not ]
   _name :_ class of the object in text format
   _pose :_ weather the object is left oriented or right mainly. [but there may be more orientations.]
   _truncated :_ boolean value, use 1 if only a part of object appear in the image, else 0.
   _difficult :_ boolean value, use 1 is it's hard to identify. this is kind of assign higher confidence value to a object that will not get in the training.[you can get more idea from here.](https://www.researchgate.net/figure/Example-of-the-difficult-annotation-Objects-shown-dashed-have-been-marked-difficult_fig2_220659463)
   _bndbox :_ boundary box value in KITTI format.
 
# Phase-3 : Data annotation tools

there are variety of tool for data annotation. websites, offline application( commercial & open source), SDKs, APIs and even whole firms are specialized to data annotation  

**commercial tools**
[https://lionbridge.ai/](Lionbridge AI)
[https://www.mturk.com/](Amazon Mechanical Turk / MTruk)
[https://github.com/opencv/cvat](Computer Vision Annotation Tool (CVAT))
[https://dataturks.com/](Dataturks)

**online tools**_[ kind of a free]_
[MakeSense AI](https://www.makesense.ai/)
[https://gitlab.com/vgg/via](VGG image annotator)
[https://scalabel.ai/](Scalable)
[https://github.com/tzutalin/labelImg](LableImg)

**free APIs**
[https://github.com/opencv/cvat](Docker compatible - [video / image ])
[https://github.com/AlexeyAB/Yolo_mark](Windows & Linux compatible - [ image ])
[https://github.com/tzutalin/labelImg](Windows, Linux & Mac compatible - [ image ])



References :
https://towardsdatascience.com/image-data-labelling-and-annotation-everything-you-need-to-know-86ede6c684b1
https://towardsdatascience.com/coco-data-format-for-object-detection-a4c5eaf518c5
https://blog.goodaudience.com/part-1-preparing-data-before-training-yolo-v2-and-v3-deepfashion-dataset-3122cd7dd884








        