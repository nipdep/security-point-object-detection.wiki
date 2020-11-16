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

       1. COCO (Common Object in COntext) : in COCO format there are 5 types -> { object detection, keypoint detection, stuff segmentation, panoptic segmentation, image captioning}
          here, we use .json file for annotate whole dataset. [can create seperate .json files to train, validation & test]
 ![COCO json format](https://miro.medium.com/max/390/1*riunJYd6HKeAlNeI2X-6Mg.png)
          
          Terminology description in COCO format
![template of info](https://miro.medium.com/max/875/1*uRKijcUYNpmqc9ISDLbUzg.png)
          ## info : this is used for distinguished separate versions of same dateset.
![template for  data set licenses](https://miro.medium.com/max/875/1*fM2jBHNOQexKlO1hLrlr7A.png)
          ## Licenses : generally, use creative common license in there.
[for more info](https://www.cessda.eu/Training/Training-Resources/Library/Data-Management-Expert-Guide/6.-Archive-Publish/Publishing-with-CESSDA-archives/Licensing-your-data) &
[for apply a license ](http://ufal.github.io/public-license-selector/)
          
          ![template of defining labels](https://miro.medium.com/max/875/1*AWtU8t_YOoyfnqenhNSZmg.png)
           
          ## Categories : id must be an unique value. we can use super categories to interact with data set in more generalized manner.

![template of defining each image properties](https://miro.medium.com/max/875/1*MzOK-eQMb0R2OuM7FdZFhg.png)

          ## Images : id must be an unique values over the data set. flickr_url, coco_url & data_captured are optinal.

![template of  object annotation](https://miro.medium.com/max/875/1*-X2_9_vgQorX6J9BF8webQ.png)

        