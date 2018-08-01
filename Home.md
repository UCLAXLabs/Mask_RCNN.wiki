Some tips and tricks:

### Environment setup
* It was necessary to clone the repo at https://github.com/philferriere/cocoapi.git in a separate folder and then build the code in PythonAPI via 'make' and 'make install' in order for the Mask-RCNN package to work
* **Important**: the code only builds and runs in Python 3, so I had to edit the Makefile in cocoapi/PythonAPI to use python3 -- and the cutout.py script below needs to be run with $ python3 cutout.py

### Cutout code
* New code for saving detected objects as individual files is in the cut_out_masks branch
* The new cut_out_masks() function in mrcnn/visualize.py implements the "cutout" functionality: slicing the image down to a single ROI box, then masking out the pixels within the ROI box that aren't part of the detected object mask, then saving this image to a file (in the 'samples/cutouts/' folder). Note that it does the masking via the image's alpha channel, so the non-masked parts are transparent in the resulting PNG.
* The new script samples/cutout.py runs the cut_out_masks() function on all images in a folder. Note that it converts grayscale images to RGB before processing them -- the Mask-RCNN code seems to fail on grayscale.