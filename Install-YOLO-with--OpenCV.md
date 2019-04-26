1. [get `cmake`](https://cmake.org/download/)
2. get [opencv](https://github.com/opencv/opencv/releases) and [opencv-contrib](https://github.com/opencv/opencv_contrib/releases)
3. [read how to configure opencv with cmake](https://stackoverflow.com/questions/46448682/cmake-error-the-source-does-not-appear-to-contain-cmakelists-txt/52068568) and [here at pyimagesearch](https://www.pyimagesearch.com/2018/05/28/ubuntu-18-04-how-to-install-opencv/)
4. remember to configure cmake with extra options:
  * Add `OPENCV_ENABLE_NONFREE=ON`
  * Add `OPENCV_EXTRA_MODULES_PATH=<your contrib/modules folder>`
  * (if you run into problems: delete cache, regenerate, reconfigure)
5. follow instructions to build yolo with opencv support
https://www.learnopencv.com/deep-learning-based-object-detection-using-yolov3-with-opencv-python-c/
https://www.pyimagesearch.com/2018/11/12/yolo-object-detection-with-opencv/
