### 这篇文章教你如何编译 qmmp插件。

好消息：依赖的三方库以及编译好的成品库已经在[持续集成](https://github.com/Greedysky/TTKMusicPlayer/releases/tag/continuous-build)中更新了。

首先你从github上下载plugin分支至本地。大概长这样子。
![](https://github.com/Greedysky/Resource/blob/master/3.jpg)

其次你需要下载需要的所有第三方库。如下图。
![](https://github.com/Greedysky/Resource/blob/master/2.jpg)

以上的这些库在sourceforge上都能搜索到，或者在github上也应该有。
当然这个依赖包我已经传到网盘上了（http://pan.baidu.com/s/1bv4iSY ）

在plugin分支的extra目录里创建gcc目录(注：这个表示插件是以gcc编译的，如果是msvc编译器请创建msvc目录)
![](https://github.com/Greedysky/Resource/blob/master/4.jpg)

下面是我编译好插件的样子目录
![](https://github.com/Greedysky/Resource/blob/master/5.jpg)

另外 如果在编译第三方库出错的时候，可以先google。基本上都能解决问题，是在不行就问我吧。
我在编译以上插件的时候用的是MinGW-MSYS环境，因为很多软件都是基于linux，在windows上编译要交叉编译的。