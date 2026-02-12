### 这篇文章教你如何编译 TTKMusicplayer。

好消息：依赖的三方库以及编译好的成品库已经在[持续集成](https://github.com/Greedysky/TTKMusicPlayer/releases/tag/continuous-build)中更新了。

首先你需要下载插件从我的云盘（http://pan.baidu.com/s/1bv4iSY ），并且找到与自己qt版本对应的版本进行下载即可。当然你也可以自己编译，源码我已经放置在plugins分支上了。

把项目导入到qt中进行qmake,在生成的目录下面找到bin文件夹并进入，把下载好的插件复制到当前的版本文件夹内（这里我在强调下注意分区qt的版本和运行模式，Debug or Release）。这个做完后就可以在qt中进行构建了。
![](https://github.com/Greedysky/Resource/blob/master/1.jpg)

示例图(on windows, linux 类似)

当前版本目录下：

![](https://github.com/Greedysky/Resource/blob/master/7.jpg)

Downloads目录：

![](https://github.com/Greedysky/Resource/blob/master/6.jpg)

AppData目录：

![](https://github.com/Greedysky/Resource/blob/master/8.jpg)

如果编译中还遇到问题的请私聊我，或者发邮件给我(greedysky@163.com).

祝各位编译成功！

更多详情 请移至 （http://pan.baidu.com/s/1jJz9SLw ）