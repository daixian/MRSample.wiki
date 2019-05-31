## UI示例
这是在sample1示例的基础上，加上操控笔对UGUI操作的示例。

### UGUI交互的实现


**1. 设置Canvas上的组件**

![Canvas上的设置及组件](https://github.com/HappinessBrother/HappinessBrother.github.io/blob/master/Pictures/UIClick.png?raw=true)

    > 设置 Canvas 的 Render Mode 为 World Space，为了让UGUI放置到世界场景中；                                                    
    > 指定场景中的一个相机为Event Camera，为了UGUI的交互响应；                                                                    
    > 添加GraphicRaycaster和GCSeriesRaycaster组件。GraphicRaycaster为2D的时候Camera与UGUI交互的组件，GCSeriesRaycaster为3D的时候Camera与UGUI交互的组件。
    > Force On Center 组件，让Canvas适配当前MRSystem红框的大小尺寸

**2. 添加UGUI事件交互监听组件**
  
  ![2D交互](https://github.com/HappinessBrother/HappinessBrother.github.io/blob/master/Pictures/2D.png?raw=true)
![3D交互](https://github.com/HappinessBrother/HappinessBrother.github.io/blob/master/Pictures/3D.png?raw=true)

    > 右键Hierarchy面板，选择UI，选择EventSystem。用于鼠标与UGUI交互事件监听。
    > 新建一个空物体，并命名为EventSystem GCSeries，然后添加上GCSeriesInputModule 和 EventSystem组件，用于操控笔的UGUI交互事件的监听。

**3. 鼠标或者操控笔与UGUI交互的切换**

    > 新建一个空物体，并命名为SwitchUIEventMode，添加上UIEventModeSwitch脚本组件。通过控制UIEventModeSwitch脚本中的UseEventGCSeries属性，来控制鼠标或者操控笔与UGUI交互的切换。


