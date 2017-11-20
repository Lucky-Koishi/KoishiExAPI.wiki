### KoishiEx辅助类
　　KoishiEx辅助类是对[NPKobject](NPKobject类)和[IMGobject](IMGobject类)对象进行操作时进行辅助作用的数据类型，但不意味着再进行这些操作时完全不会用到这些类。KoishiEx辅助类如下表所示。

|类名|描述|
|-|:-:|
|[Koishi::stream](stream类)|<p align="left">数据流类或字节流类，KoishiEx处理数据流的基本类</p>|
|[Koishi::color](color类)|<p align="left">颜色类，KoishiEx处理颜色的基本类，包含A\R\G\B四个分量</p>|
|[Koishi::colorHSV](colorHSV类)|<p align="left">颜色HSV分量结构，用于实现明度、对比度和色调的调整</p>|
|[Koishi::point](point类)|<p align="left">坐标点类，包含x,y两个分量</p>|
|[Koishi::size](size类)|<p align="left">尺寸类，包含宽和高两个分量</p>|
|[Koishi::matrix](matrix类)|<p align="left">像素矩阵类，KoishiEx处理图片和画布的基本类，包含一个颜色数组的首地址和颜色数，以及画布长和宽</p>|
|[Koishi::palette](palette类)|<p align="left">调色板类，KoishiEx处理含有调色板数据的IMG时使用的类，包含一个颜色表</p>|
|[Koishi::IMGindex](IMGindex类)|<p align="left">IMG索引项类，IMG文件位于NPK头部、与IMG本身无关信息（包括IMG在NPK的位置，大小以及路径名）</p>|
|[Koishi::PICinfo](PICinfo类)|<p align="left">图片帧索引项类，IMG文件内部图片帧信息</p>|
|[Koishi::DDSinfo](DDSinfo类)|<p align="left">DDS图片索引项类，版本V5的IMG文件内部的DDS图片信息</p>|

### KoishiEx衍生类
　　KoishiEx衍生类是通过辅助类以及其他符号（例如指针、泛型等）构成的数据类型。KoishiEx衍生类如下表所示：

|类名|描述|
|-|:-:|
|Koishi::pstream|<p align="left">数据流指针，等价于*Koishi::stream</p>|
|Koishi::pcolor|<p align="left">颜色指针，等价于*Koishi::color</p>|
|Koishi::lcolor|<p align="left">颜色列表，等价于std::vector&lt;Koishi::color&gt;</p>|
|Koishi::llcolor|<p align="left">颜色表，等价于std::vector&lt;Koishi::lcolor&gt;</p>|
|Koishi::ppoint|<p align="left">坐标点指针，等价于*Koishi::point</p>|
|Koishi::psize|<p align="left">尺寸指针，等价于*Koishi::size</p>|
|Koishi::IMGcontent|<p align="left">IMG索引项列表，等价于vector&lt;Koishi::IMGinde&gt;，每个NPK均含有一个IMG索引项列表</p>|
|Koishi::IMGlist|<p align="left">IMG对象列表，等价于vector&lt;Koishi::IMGobject&gt;，不建议使用</p>|
|Koishi::PIClist|<p align="left">图片帧索引列表，等价于vector&lt;Koishi::PICinfo&gt;，每个IMG均包含一个图片帧索引列表</p>|
|Koishi::DDSlist|<p align="left">DDS图片索引列表，等价于vector&lt;Koishi::DDSinfo&gt;，每个V5的IMG均包含一个图片帧索引列表</p>|

### 其他库中的类
　　这些类并不在"Koishiex.h"中，在闭源版本看不到这些类型。

|类名|描述|
|-|:-:|
|KoishiSHA256::SHA256|<p align="left">SHA256算法实现</p>|
|KoishiDDS::DDSPixelFormat|<p align="left">DDS数据格式</p>|
|KoishiDDS::DDS|<p align="left">DDS数据，包括与像素矩阵的转换算法</p>|
|KoishiTitle::avatar|<p align="left">DNF时装信息</p>|
|KoishiTitle::mixSeqElem|<p align="left">简化的时装信息，用于时装图层拼合排序</p>|


