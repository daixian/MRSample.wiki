## UI示例
这是在sample1示例的基础上，加上操控笔对UGUI操作的示例。

### UGUI交互的实现


* 设置Canvas上的组件。

![Canvas上的设置及组件](https://github.com/HappinessBrother/HappinessBrother.github.io/blob/master/Pictures/UIClick.png?raw=true)

  设置 Canvas 的 Render Mode 为 World Space，为了让UGUI放置到世界场景中；

  指定场景中的一个相机为Event Camera，为了UGUI的交互响应；

  添加GraphicRaycaster和GCSeriesRaycaster组件。GraphicRaycaster为2D的时候Camera与UGUI交互的组件，GCSeriesRaycaster为3D的时候Camera与UGUI交互的组件。

  Force On Center 组件，让Canvas适配当前MRSystem红框的大小尺寸

* 添加UGUI事件交互监听组件
  
  ![2D交互](https://github.com/HappinessBrother/HappinessBrother.github.io/blob/master/Pictures/2D.png?raw=true)
![3D交互](https://github.com/HappinessBrother/HappinessBrother.github.io/blob/master/Pictures/3D.png?raw=true)
