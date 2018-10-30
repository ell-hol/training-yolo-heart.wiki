Welcome to the training-yolo-heart wiki!

_Current Results for one image fron data/ref_


**Achieved for now:**
The script in the notebook (only for exploration and test purposes) is able to
 * Load .png images from data/img (600 images) and data/ref (600 corresponding png label masks segmenting the left and right ventricle from all the rest)
 * Take an arbitrary label mask image from data/ref, deleting all white pixels (white area corresponds to right ventricle which we're not interested in), leaving the processed image with only the mask (segmentation really) corresponding to the left ventricle
 * find the 4 extreme points of the left ventricle mask using opencv
 * Deduce the 2 diagonal points (left up and right bottom) defining the corresponding BBox for openCV
 * Display the Bbox

**Goal -> Prepare labeled data for the CNN**
 * Do all the above for all mask/label images in data/ref
 * Using pandas, save the 2 BBox points of each image in data/ref inside csv file: data/labels.csv 

***

  _What this means :_ 
    * Input directory of CNN : 'data/img' ;
    * Labels corresponding to the Inputs : 'data/Labels.csv' ;


