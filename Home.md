Welcome to the OpticalFlow wiki!

### A solution for calculating optical flow and convert it into image.

这是opencv自带的光流算法的实现代码，我把相关的资料，依赖项整理了一下，记录了构建项目的步骤并放上一些结果，有兴趣的朋友自取，有疑问的也可以在评论留言哦~

### Papers
* SimpleFlow: A Non-iterative, Sublinear Optical Flow Algorithm
* A Database and Evaluation Methodology for Optical Flow

### Webpages
* [opencv 2.4.10 document](http://docs.opencv.org/2.4.10/modules/video/doc/motion_analysis_and_object_tracking.html?highlight=opticalflow#calcopticalflowsf)
* [SimpleFlow](http://graphics.berkeley.edu/papers/Tao-SAN-2012-05/)
* [Optical Flow Database and Evaluation](http://vision.middlebury.edu/flow/)
* [zlib](http://zlib.net/)
* [libpng](http://www.libpng.org/pub/png/libpng.html)

### Building and Compling
1. 在opencv的源码目录opencv\opencv\sources\samples\cpp中有一个SimpleFlow光流算法的[demo](https://github.com/Hunger720/OpticalFlow/blob/master/OpticalFlow/simpleflow_demo.cpp)。这个demo有三个命令模式run、eval和help（默认模式）：run模式计算两张输入图片的光流，eval模式比较两个幅光流图的差异。使用run模式的命令行参数为run frame1.png frame2.png flow.flo<br>