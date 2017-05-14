Welcome to the OpticalFlow wiki!

### A solution for calculating optical flow and convert it into image.

这是opencv自带的光流算法的实现代码，我把相关的资料，依赖项整理了一下，记录了构建项目的步骤并放上一些结果，有兴趣的朋友自取，有疑问的也可以在评论留言哦~
<br>
<br>
<br>
### Papers
* SimpleFlow: A Non-iterative, Sublinear Optical Flow Algorithm
* A Database and Evaluation Methodology for Optical Flow
<br>
<br>

### Webpages
* [opencv 2.4.10 document](http://docs.opencv.org/2.4.10/modules/video/doc/motion_analysis_and_object_tracking.html?highlight=opticalflow#calcopticalflowsf)
* [SimpleFlow](http://graphics.berkeley.edu/papers/Tao-SAN-2012-05/)
* [Optical Flow Database and Evaluation](http://vision.middlebury.edu/flow/)
* [zlib](http://zlib.net/)
* [libpng](http://www.libpng.org/pub/png/libpng.html)
<br>
<br>

### Building and Compling
1. 在opencv的源码目录opencv\opencv\sources\samples\cpp中有一个SimpleFlow光流算法的[demo](https://github.com/Hunger720/OpticalFlow/blob/master/OpticalFlow/simpleflow_demo.cpp)。这个demo有三个命令模式run、eval和help（默认模式）：run模式计算两张输入图片的光流，eval模式比较两个幅光流图的差异。使用run模式的命令行参数为<br>run  frame1.png  frame2.png  flow.flo<br>
2. 将上述的光流数据（.flo）可视化，上述链接[Optical Flow Database and Evaluation](http://vision.middlebury.edu/flow/)提供了源码，但在此之前，要先[安装](http://www.cnblogs.com/lvrcbl/p/3962463.html)两个依赖库[zlib](http://zlib.net/)和[libpng](http://www.libpng.org/pub/png/libpng.html)。
<br>
<br>

### ChangeLog
* [flowIO.cpp](https://github.com/Hunger720/OpticalFlow/blob/master/flow_io/flowIO.cpp)中的isnan改成了_isnan
* 注释了整个[colortest.pp](https://github.com/Hunger720/OpticalFlow/blob/master/flow_io/colortest.cpp)文件
* [colorcode.cpp](https://github.com/Hunger720/OpticalFlow/blob/master/flow_io/colorcode.cpp)中的M_PI未定义，需要在项目属性中添加预处理器定义_USE_MATH_DEFINES
* 在flow_io文件夹中添加libpng16d.dll和zlib.dll（debug模式）
<br>
<br>

### Results
**optical_flow**
* Input<br>
[tsukuba_l.png](https://github.com/Hunger720/OpticalFlow/blob/master/OpticalFlow/tsukuba_l.png)<br>
![tsukuba_l.png](https://github.com/Hunger720/OpticalFlow/blob/master/OpticalFlow/tsukuba_l.png)<br>
[tsukuba_r.png](https://github.com/Hunger720/OpticalFlow/blob/master/OpticalFlow/tsukuba_r.png)<br>
![tsukuba_r.png](https://github.com/Hunger720/OpticalFlow/blob/master/OpticalFlow/tsukuba_r.png)<br>
* output<br>
[tsukuba.flo](https://github.com/Hunger720/OpticalFlow/blob/master/flow_io/tsukuba.flo)
>
**flow_io**
* Input<br>
[tsukuba.flo](https://github.com/Hunger720/OpticalFlow/blob/master/flow_io/tsukuba.flo)
* Output<br>
[tsukuba_flow.png](https://github.com/Hunger720/OpticalFlow/blob/master/flow_io/tsukuba_flow.png)<br>
![tsukuba_flow.png](https://github.com/Hunger720/OpticalFlow/blob/master/flow_io/tsukuba_flow.png)