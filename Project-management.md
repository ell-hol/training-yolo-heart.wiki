Welcome to the training-yolo-heart wiki!

_Current Results for one image from data/ref_


**Achieved for now:**
The script in the notebook (only for exploration and test purposes) is able to
 * Load .png images from data/img (600 images) and data/ref (600 corresponding png label masks segmenting the left and right ventricle from all the rest)
 * Take an arbitrary label mask image from data/ref, deleting all white pixels (white area corresponds to right ventricle which we're not interested in), leaving the processed image with only the mask (segmentation really) corresponding to the left ventricle
 * find the 4 extreme points of the left ventricle mask using opencv
 * Deduce the 2 diagonal points (left up and right bottom) defining the corresponding BBox for openCV
 * Display the Bbox
 * Do all the above for all mask/label images in data/ref
 * Using pandas, save the 2 BBox points of each image in data/ref inside csv file: data/labels_bbox.csv 

***
  _What this means :_ 
    * Input directory of CNN : 'data/img' ;
    * Labels corresponding to the Inputs : [data/Labels_bbox.csv](https://github.com/ell-hol/training-yolo-heart/blob/master/data/labels_bbox.csv) ;

***
**TODO:**
 * Load and augment the dataset with rotations, translations and noise (use imageaug library ?)
 * Load and separate the dataset into train(90%)/test(5%)/dev(5%)
 * Train YOLO on the png images with X being the images in data/img and Y being [data/Labels_bbox.csv](https://github.com/ell-hol/training-yolo-heart/blob/master/data/labels_bbox.csv)
 * Save all training history in csv format
 * Save the trained (up to a certain point) weights in h5 format
 * Test the inference of the trained YOLO model on test/dev dataset

**Goal:**
 * Successfully detect and locate left ventricle with a BBox on video stream of a beating heart
 * BBox should be able to resize itself as the heart beats and not blink to the naked eye
 
**Ideas for the future maybe?**  
 * Fully segment the left ventricle from live/video stream of heart
 ->Inference of blood volume and flow (heart pressure maybe?)

***
