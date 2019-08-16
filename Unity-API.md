导入MR一体机Unity的SDK。

<img src="https://github.com/daixian/InnoPack/raw/master/assets/images/external/wiki/MRSample/unityapi/1_0.png" alt="Camera3D" height="200"> 

其中FSPace.dll包含两个脚本，使用时需要将他们加入到场景中，MRSystem是整个系统在unity场景中的锚点，Camera3D脚本是用来实现VR的3D效果渲染。SimpleDrag脚本是一个简单拖拽功能的示例。这些所有的实现其实都是基于最简单的3d眼镜坐标和操控笔坐标。

### 1. 创建MRSystem物体
在场景中创建一个空物体，命名为MRSystem，找到FSpace中的MRSystem脚本，将它附加到这个物体上。则能看到场景中出现了一个红框，如下图。
这个红框表示的是当前虚拟的一体机的屏幕在unity场景中的位置。之所以要展示出这个屏幕范围，是因为用户的触控笔操作大致是被限制在这个区域，我们给用户的提供的可操作物体都应该处于这个红框范围附近。可以拖动MRSystem物体，将它放置到你实际项目场景中需要的位置去，也可以改变它的缩放大小，让它适应你的场景物体大小，但是需要保证在x,y,z三个轴方向上的缩放一致，否则u3d渲染出来的图像会和实际空间中不符。

 <img src="https://github.com/daixian/InnoPack/raw/master/assets/images/external/wiki/MRSample/unityapi/1_1.jpg" alt="MRSystem" height="280"> 

### 2. 创建眼镜物体
眼镜物体是一个左右眼的双摄像机物体。在场景中创建一个名为glass的空物体，给这个空物体加上Camera3D脚本。

<img src="https://github.com/daixian/InnoPack/raw/master/assets/images/external/wiki/MRSample/unityapi/2_2.jpg" alt="Camera3D" height="150"> 

然后将主摄像机名字改为cam_c，拖到glass的子节点，然后分别创建两个摄像机，命名为cam_l和cam_r，它们分别代表人的左眼和右眼。然后运行。可以在编辑器中看到左右眼摄像机的视场，它们都是保持看向屏幕的。此时这两个摄像机渲染出来的结果图像就已经具有vr效果了。要注意的是，此时摄像机的位置会保持和现实一致，即摄像机应该不再受其他代码设置。

<img src="https://github.com/daixian/InnoPack/raw/master/assets/images/external/wiki/MRSample/unityapi/2_1.jpg" alt="MRSystem" height="320"> 

### 3. 在场景中画出操控笔射线
将SimpleDrag脚本附加到场景中的任意一个物体，运行即可。SimpleDrag脚本中包含了对操控笔按键事件的响应，并且它创建了一个penRay物体来表示操控笔方向的射线。这个射线的位置和方向基于设备对笔的检测结果，它相对于unity场景中的表示显示屏的红框的位置，和现实中操控笔相对于一体机的屏幕位置一致。

<img src="https://github.com/daixian/InnoPack/raw/master/assets/images/external/wiki/MRSample/unityapi/3_1.jpg" alt="MRSystem" height="320"> 
