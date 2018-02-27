导入MR一体机Unity的SDK。
（略）

### 1. 创建MRSystem物体
在场景中创建一个空物体，命名为MRSystem，找到FSpace中的MRSystem脚本，将它附加到这个物体上。则能看到场景中出现了一个红框，如下图。
这个红框表示的是当前虚拟的一体机的屏幕在unity场景中的位置。之所以要展示出这个屏幕范围，是因为用户的触控笔操作大致是被限制在这个区域，我们给用户的提供的可操作物体都应该处于这个红框范围附近。可以拖动MRSystem物体，将它放置到你实际项目场景中需要的位置去，也可以改变它的缩放大小，让它适应你的场景物体大小，但是需要保证在x,y,z三个轴方向上的缩放一致，否则u3d渲染出来的图像会和实际空间中不符。

 <img src="http://mr.xuexuesoft.com:8010/wiki/unityapi/1_1.jpg" alt="MRSystem" height="320"> 

### 2. 创建眼镜物体
眼镜物体是一个左右眼的双摄像机物体。在场景中创建一个名为glass的空物体，给这个空物体加上Camera3D脚本。
<img src="http://mr.xuexuesoft.com:8010/wiki/unityapi/2_2.jpg" alt="Camera3D" height="150"> 

然后将主摄像机名字改为cam_c，拖到glass的子节点，然后分别创建两个摄像机，命名为cam_l和cam_r，它们分别代表人的左眼和右眼。然后运行。可以在编辑器中看到左右眼摄像机的视场，它们都是保持看向屏幕的。此时这两个摄像机渲染出来的结果图像就已经具有vr效果了。
<img src="http://mr.xuexuesoft.com:8010/wiki/unityapi/2_1.jpg" alt="MRSystem" height="320"> 

