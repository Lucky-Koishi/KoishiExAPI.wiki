|<p align="left">目录<br/>一 KoishiEx 介绍<br/>二 KoishiEx WIKI介绍<br/>三 KoishiEx 数据类型重命名<br/>四 KoishiEx 宏定义、常数<br/>五 KoishiEx 基础类<br/>六 KoishiEx 枚举<br/>七 KoishiEx 辅助类<br/>八 范例列表</p>|
|-|
# 介绍
　　KoishiEx是用于解析和修改NPK、IMG文件的代码库，目前版本为1。
<br/>　　完成于2017年11月15日，作者：乘着歌声的翅膀（恋恋）
### 简介
　　KoishiEx用于解析DNF下的ImagePack2文件夹下的NPK文件以及衍生出的IMG文件，并允许对其进行修改等操作。
<br/>　　NPK文件是DNF用于存储贴图的文件包，它由若干个IMG文件构成，而IMG文件又由若干个图片集构成。IMG文件根据包含图片的格式和读取方式，分为1-6的6个版本，KoishiEx支持对其中的2、4、5、6版本进行分析、操作和互相转换，并支持图片、IMG包的拆解、打包、替换等操作。
<br/>　　KoishiEx不能用于解析音频NPK包，但是可以将NPK包内的音频文件名解析出来，但无法提取；KoishiEx同样不能用于解析其他不符合文件格式的其他文件，在使用KoishiEx制作EX或其他工具时，原则上应对解析是否成功进行判断，以增强工具的健壮性（虽然极特殊情况下，依然会解析成功但实际上是解析错误，从而仍然会导致程序崩溃）。
<br/>　　KoishiEx无法对敏感操作进行识别，例如将一个指向型索引项指向自己等，在制作EX等其他工具时，也需要务必注意到这一点，根据输出来确定您是否应该允许这么做。
### 主要功能
* 读取并解析NPK文件、IMG文件(限2、4、5、6版本)到指定的NPK对象、IMG对象中。
* 将NPK对象、IMG对象的内容存储为NPK文件、IMG文件。
* IMG文件内部图片提取为像素矩阵。
* IMG文件内贴图的插入、删除和替换。
* IMG文件版本转换（2、4、5、6互转）。
* IMG文件内部其他数据的编辑，例如调色板，DDS贴图，索引项等。
* 数据流编辑和控制，导入导出为二进制文件。
* 颜色编辑和控制，导入导出为act文件。
* 像素矩阵的编辑、控制、剪切、扩充、拼合、导入导出为png文件。
### 其他其他需要知悉的内容
* 代码库版权声明。
* 代码库的使用前设置。
# KoishiEx WIKI 介绍
　　这个WIKI暂时由原作者编写和维护，待全部写好后会开放全体用户来维护，姑且把它当成使用手册来看待吧。
# KoishiEx 数据类型重命名
|Koishi变量名|基础变量名|描述|
|-|:-:|:-:|
|str|[std::string](http://www.cplusplus.com/reference/string/string/)|字符串|
|b8|unsigned char|字节型|
|i8|signed char|有符号字节型|
|pb8|unsigned char *|字节型指针|
|pi8|signed char *|有符号字节型指针|
|lb8|std::vector<unsigned char>|字节数组，不建议使用该数据类型存储文件流，会极大影响运算速度|
|li8|std::vector<signed char>|有符号字节数组|
|b16|unsigned short|字型，RGB565、ARGB4444和ARGB1555的原始类型|
|i16|short|短整型|
|pb16|unsigned short *|字型指针|
|pi16|short *|短整型指针|
|lb16|std::vector<unsigned short>|字型数组|
|li16|std::vector<short>|短整型数组|
|b32|unsigned long|双字型，ARGB8888的原始类型，大部分结构（例如地址）也是以双字型存储|
|i32|long|（长）整型，也等同于int|
|pb32|unsigned long *|双字型指针|
|pi32|long *|（长）整型指针|
|lb32|std::vector<unsigned long>|双字型数组|
|li32|std::vector<long>|（长）整型数组|
|b64|unsigned long long|无符号长长整型，一般用于表示文件内的游标地址|
|i64|long long|长长整型，一般用于表示文件内的地址偏移量|
|pb64|unsigned long long *|无符号长长整型指针|
|pi64|long long *|长长整型指针|
|lb64|std::vector<unsigned long long>|无符号长长整型数组|
|li64|std::vector<long long>|长长整型数组|
|fl1|float|单精度型|
|fl2|double|双精度型，一般用于颜色运算|

# KoishiEx 宏定义、常数
|宏定义|描述|
|--|:-----------:|
|KOISHI_EX_VER|KOISHIEX版本号，1.1|
|MAX_UNCOMPRESSED_DATA_LENGTH|进行数据解压的最大尝试长度，0x1000000|
|declare_base(y,x)|一种简易声明类成员属性的宏，包括声明类成员，一个set函数，一个get和gePtr函数见下文。|
|unclare|表示尚未定义的函数。|

declare(x,y)等价于：
<br/><code>protected:</code>
<br/><code>  y x;</code>
<br/><code>public:</code>
<br/><code>inline void set_x(const y &val)</code>
<br/><code>  x = val;</code>
<br/><code>inline y get_x() const</code>
<br/><code>  return x;</code>
<br/><code>inline y *getPtr_x() const</code>
<br/><code>  return &x;</code>

|常数名|常数类型|描述|
|--|:--:|:---------:|
|NPKheaderStr|Koishi::str|NPK文件头16字节字符串"NeoplePack_Bill"|
|IMGheaderStr|Koishi::str|IMG文件头16字节字符串"Neople Img File"，用于版本1之外|
|IMGheaderStr2|Koishi::str|IMG文件头20字节字符串"Neople Image File"，用于版本1|
|NPKext|Koishi::str|NPK文件扩展名".npk"|
|IMGext|Koishi::str|IMG文件扩展名".img"|
|IMGnameMask|Koishi::str|IMG文件名加密解密字符串，详见[NPK文件结构](www.baidu.com)|

# KoishiEx 基础类
|类名|描述|
|-|:-:|
|Koishi::NPKobject|NPK对象类，封装了对NPK文件相关操作|
|Koishi::IMGobject|IMG对象类，封装了对IMG文件相关操作|

# KoishiEx 枚举
|枚举名|描述|
|-|:-:|
|Koishi::IMGversion|IMG文件的版本，例如V2等|
|Koishi::colorFormat|颜色格式，例如ARGB1555等|
|Koishi::colorMethod|颜色(像素矩阵)混合方式，例如覆盖、变亮、正片叠底等|
|Koishi::compressType|压缩方式、例如ZLIB等|
|Koishi::DDSPixelFormatID|DDS像素压缩类型、DXT1\3\5|
|Koishi::picChangablePara|图片帧可修改参数、例如帧域、基准点|
|Koishi::command|命令代码(不建议使用)|
|Koishi::channelFlag|通道号，A、R、G、B|
|Koishi::layerMethod|颜色(像素矩阵)混合顺序，即上和下|

# KoishiEx 辅助类和衍生类
|类名|描述|
|-|:-:|
|Koishi::stream|数据流类或字节流类，KoishiEx处理数据流的基本类|
|Koishi::color|颜色类，KoishiEx处理颜色的基本类，包含A\R\G\B四个分量|
|Koishi::colorHSV|颜色HSV分量结构，用于实现明度、对比度和色调的调整|
|Koishi::point|坐标点类，包含x,y两个分量|
|Koishi::size|尺寸类，包含宽和高两个分量|
|Koishi::pstream|数据流指针，等价于*Koishi::stream|
|Koishi::pcolor|颜色指针，等价于*Koishi::color|
|Koishi::lcolor|颜色列表，等价于std::vector<Koishi::color>|
|Koishi::llcolor|颜色表，等价于std::vector<Koishi::lcolor>|
|Koishi::ppoint|坐标点指针，等价于*Koishi::point|
|Koishi::psize|尺寸指针，等价于*Koishi::size|
|Koishi::matrix|像素矩阵类，KoishiEx处理图片和画布的基本类，包含一个颜色数组的首地址和颜色数，以及画布长和宽|
|Koishi::palette|调色板类，KoishiEx处理含有调色板数据的IMG时使用的类，包含一个颜色表|
|Koishi::IMGindex|IMG索引项类，IMG文件位于NPK头部、与IMG本身无关信息（包括IMG在NPK的位置，大小以及路径名）|
|Koishi::PICinfo|图片帧索引项类，IMG文件内部图片帧信息|
|Koishi::DDSinfo|DDS图片索引项类，版本V5的IMG文件内部的DDS图片信息|
|Koishi::IMGcontent|IMG索引项列表，等价于vector<Koishi::IMGindex>，每个NPK均含有一个IMG索引项列表|
|Koishi::IMGlist|IMG对象列表，等价于vector<Koishi::IMGobject>，不建议使用|
|Koishi::PIClist|图片帧索引列表，等价于vector<Koishi::PICinfo>，每个IMG均包含一个图片帧索引列表|
|Koishi::DDSlist|DDS图片索引列表，等价于vector<Koishi::DDSinfo>，每个V5的IMG均包含一个图片帧索引列表|

# 范例列表