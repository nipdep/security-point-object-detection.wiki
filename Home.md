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

       1. 

        