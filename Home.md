# Intel® RealSense™ Wrapper to OpenCV
**Author**: Piotr Parysek


# About
It is a simple wrapper of Intel® RealSense™ (tested on F200 camera) to OpenCV.


# Preparing Visual Studio
1. Download Intel® RealSense™ drivers and OpenCV.
2. Set environment variables: OPENCV_DIR and RSSDK_DIR, and add them to the system path 
3. In Visual Studio (tested in VS 2015) in `Project Properties >  C/C++ > Additional Include Directories` add:
   * `$(OPENCV_DIR)/../../include`
   * `$(RSSDK_DIR)/include`
   * `$(RSSDK_DIR)/sample/common/include`
4. Then in `Linker > Additional Library Directories` add:
   * `$(OPENCV_DIR)/lib`
   * `$(RSSDK_DIR)/lib/$(PlatformName)`
   * `$(RSSDK_DIR)/sample/common/lib/$(PlatformName)/$(PlatformToolset)`
5. Next in `Linker > Input > Additional Dependencies` add:
   * `libpxc_d.lib` `libpxcutils_d.lib`
   * all your OpenCV `*.lib` files form `$(OPENCV_DIR)/lib` in tested case it was: 
`opencv_calib3d310d.lib` `opencv_core310d.lib` `opencv_features2d310d.lib` `opencv_flann310d.lib` `opencv_highgui310d.lib` `opencv_imgcodecs310d.lib` `opencv_imgproc310d.lib` `opencv_ml310d.lib` `opencv_objdetect310d.lib` `opencv_photo310d.lib` `opencv_shape310d.lib` `opencv_stitching310d.lib` `opencv_superres310d.lib` `opencv_ts310d.lib` `opencv_video310d.lib` `opencv_videoio310d.lib` `opencv_videostab310d.lib`


# Example usage
```
IntelRealSense *irs = new IntelRealSense();
irs->setStreamType(Variables::STREAM_TYPE_IR | Variables::STREAM_TYPE_HAND);
irs->start();
cv::Mat color;
std::string gest;
while (true) 
{
	irs->retrive(color, Variables::STREAM_TYPE_COLOR);
	irs->retrive(gest, Variables::STREAM_TYPE_HAND);
    /*
    display color cv::Mat.
    actions with gest std::string.
    */
}
irs->stop();

while (!irs->isStopped());

delete irs;

return EXIT_SUCCESS;
```

More examples are in main.cpp