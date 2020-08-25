# Major
- Only specific versions of opencv-contrib-python (4.0.0.21) work. QObject::MoveToThread gets confused because OpenCV comes prerolled with it's own Qt namespace, read more [here](https://github.com/skvark/opencv-python/issues/46). 
- YOLOV1 framework is buggy, particularly with flattened layers Tensorflow complains about incompatible shapes
- Annotator doesn't batch images for Tensorflow which creates a bottleneck at return_predict()
- Checkpoints stop working spontaneously in Tensorflow 2.0.0b
- Hyperparameter tuning is trial and error with very frustrating start-and-stop behavior
- **FIXED!** ~~The parser for darknet config files is a spaghetti nightmare - a custom config parser that can handle identically named sections is needed.~~

# Minor
- Learning rate is not reported as a range in logfiles, only the minimum.

