### 资源下载
* 开源资源[链接](https://github.com/Lucky-Koishi/KoishiEx)。
* 闭源资源[链接](https://github.com/Lucky-Koishi/KoishiExAPI)。
### 开源资源的编译
* 注：如果您使用的VS版本高于2012，您需要对ZLIB.LIB和LIBPNG.LIB进行重新编译，用生成的LIB文件替换资源中对应的LIB文件后，才可以继续编译成功。
* 打开下载开源资源的根目录的KoishiEx.sln文件，然后生成所有项目（3个项目的debug和release版本）总共6个项目（操作方式：选择生成菜单，选择批生成，全选，重新生成）。
<br/>　　生成结束后，在根目录下的debug文件夹、release文件夹里找到koishiex.lib，将debug文件夹里的koishiex.lib改名为koishiexd.lib，然后在根目录下的koishiex目录下找到zlib.lib、libpng15.lib和koishiex.h总计五个文件，这5个文件就是闭源资源里的资源文件。
### 配置库以及开始使用
* 将这5个文件拷贝到您的项目的代码文件夹里。
* 打开您的项目属性，选择配置属性>连接器>输入，在debug配置下，附加依赖项添加“koishiexd.lib”，忽略特定默认库中添加“libcmt.lib”；在release配置下，附加依赖项添加“koishiex.lib”，忽略特定默认库中添加“libcmt.lib”，然后保存设置，如图所示：
<br/>![项目设置](https://lucky-koishi.github.io/WIKI_PIC/1.png)
* 然后在您的头文件中添加以下语句：
<br/><code>#include “koishiex.h”</code>
* 由于KoishiEx所有类型都带有命名空间，为了简洁，也可以加上：
<br/><code>using namespace Koishi;</code>
<br/>![实例](https://lucky-koishi.github.io/WIKI_PIC/2.png)

