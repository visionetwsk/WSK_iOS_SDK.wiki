# iOS集成常见问题
#### 1、无法用 CocoaPods 下载到最新的 SDK。有可能是使用了淘宝源，尝试使用默认源。


#### 2、使用 CocoaPods 采用动态库的方式加载第三方库（PodFile语法use_frameworks!）,出现找不到第三库头文件或者框架没有找到。   
在 Build Settings -> Framework Search Paths 中添加 $(inherited)