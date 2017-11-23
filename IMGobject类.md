### 声明
<code>namespace Koishi;</code>
<br/><code>└class IMGobject;</code>
### 描述
　　IMGobject对象允许您将本地IMG文件进行解析和修改，目前支持的版本有2、4、5和6，解析后的结果会保存在IMGobject的结构中。通过IMGobject对象，您可以得知其包含的图片信息（图片型索引项）以及提取图像数据；若IMG的版本是4或6，您也可以得知其调色板相关信息；若IMG的版本是5，您也可以得知其包含的DDS索引信息和图片信息；您还可以使用已有的贴图数据等信息，对IMG文件进行更改。
<br/>　　例如，以下代码用于提取已知IMG文件内的贴图为PNG图像：
<br/>
<br/><code>IMGobject io("demo.img");</code>
<br/><code>matrix mat;</code>
<br/><code>if(io.indexCount > 4){</code>
<br/><code>　　io.PICextract(4, mat); // 提取IMG的第四帧贴图</code>
<br/><code>　　mat.makePNG("4th_frame_of_demo.png"); //将贴图保存为PNG文件</code>
<br/><code>}</code>
<br/>
<br/>　　又例如，以下代码用于新建一个V4版本的IMG文件，并尝试向其中插入一个PNG贴图；值得注意的是V4版本的IMG在进行贴图插入操作时，需要进行预处理工作，例如扩充调色板容量等：
<br/>
<br/><code>IMGobject io;</code>
<br/><code>matrix mat;</code>
<br/><code>stream s; //插入贴图操作需要的数据流</code>
<br/><code>PICinfo pi; //插入贴图操作需要的图片型索引项</code>
<br/><code>io.Create(V4);</code>
<br/><code>mat.loadPNG("bunny.png");</code>
<br/><code>if(!io.PICprogress(mat, s, pi)) //图像预处理，并生成贴图需要的索引项和数据流</code>
<br/><code>　　printf("Not enough size for palette.");</code>
<br/><code>else{</code>
<br/><code>　　io.PICpush(pi, s); //将贴图插入到IMG中</code>
<br/><code>　　io.SaveFile("myBunny.img");//保存IMG文件</code>
<br/><code>}</code>
<br/>
<br/>　　IMG文件是整个EX系统的核心，具有最为复杂的结构和操作方式，其操作方式严格依赖于IMG文件的版本；所幸，IMGobject类的大部分函数都可以对当前的IMG文件的版本进行识别并根据版本的不同进行不同的工作，但**函数执行不一定全部成功，因此在调用该类大部分函数时，应尽量对函数返回值进行判断，确保函数执行成功时再进行后续工作。**
<br/>　　IMGobject类包含多种属性，有的属性只有在特定的版本有意义并被赋值，而在其他版本没有意义————尽管该属性仍然可以被有意义地赋值，例如IMGobject::V5_totalLength属性，在V5中表示该IMG的总长度，在其他版本没有意义（但是依然可以使用“总长度”来对其进行赋值，所以为了声明其仅在V5有效，才在标识符前加上V5_的前缀）。**对IMGobject类内部的所有属性，均不应该使用左值赋值的方式去修改它，否则会破坏属性值与缓冲区内数据的一致性。**
<br/>　　每个IMGobject对象均包含6个缓冲区（类似于NPKobject对象的4个缓冲区），分别用于存储IMG首部数据、调色板数据、DDS索引项数据、图片型索引项数据、DDS图像数据、普通图像数据。**IMGobject对象内的函数在执行时，会对缓冲区内的数据进行同步的修改。**值得注意的是根据IMG文件版本不同，所用到的缓冲区也是不同的，例如只有V5版本才能调用DDS索引项数据和DDS图像数据，因此如果您在处理非V5的IMG图像时试图访问这些缓冲区，运行时就会报错（因为没有为它们分配内存）。
### 成员属性

|访问权限|修饰符|变量名|说明|
|-|-|-|-|
|公开||Koishi::IMGversion [IMGobject::version](version(IMGobject类成员属性))|IMG文件的版本。|
|公开||Koishi::IMGindex *[IMGobject::derived](derived(IMGobject类成员属性))|当该IMGobject对象由NPKobject对象进行IMG提取得到，该指针指向NPKobject对象内该IMG对应的索引项；否则为NULL。|
|公开||Koishi::b32 [IMGobject::indexCount](indexCount(IMGobject类成员属性))|包含图像型索引项的个数(帧数)。|
|公开||Koishi::b32 [IMGobject::indexSize](indexSize(IMGobject类成员属性))|包含图像型索引表的大小。|
|公开||Koishi::palette [IMGobject::paletteData](paletteData(IMGobject类成员属性))|V4、V5、V6有效，调色板数据。|
|公开||Koishi::b32 [IMGobject::V5_totalLength](V5_totalLength(IMGobject类成员属性))|V5有效，IMG文件的大小。|
|公开||Koishi::b32 [IMGobject::V5_DDSCount](V5_DDSCount(IMGobject类成员属性))|V5有效，包含的DDS索引项的个数。|
|公开||Koishi::DDSlist [IMGobject::DDScontent](DDScontent(IMGobject类成员属性))|V5有效，DDS索引表(DDS索引项构成的数组)。|
|公开||Koishi::PIClist [IMGobject::PICcontent](PICcontent(IMGobject类成员属性))|图像型索引表(图像型索引项构成的数组)。|
|保护||Koishi::stream [IMGobject::data1](data1(IMGobject类成员属性))|第一缓冲区，存储IMG文件的头部数据，包括头部表示、版本、图像型索引项的个数和图像型索引项的大小。|
|保护||Koishi::stream [IMGobject::data2](data2(IMGobject类成员属性))|第二缓冲区，V4、V5、V6有效，存储调色板数据。|
|保护||Koishi::stream [IMGobject::data3](data3(IMGobject类成员属性))|第三缓冲区，V5有效，存储DDS索引表数据。|
|保护||Koishi::stream [IMGobject::data4](data4(IMGobject类成员属性))|第四缓冲区，存储图片型索引表的数据。|
|保护||Koishi::stream [IMGobject::data5](data5(IMGobject类成员属性))|第五缓冲区，V5有效，存储DDS图像数据。|
|保护||Koishi::stream [IMGobject::data6](data6(IMGobject类成员属性))|第六缓冲区，V5有效，存储普通图像(包括位图和索引图)数据。|
### 成员函数

|访问权限|修饰符|函数名|说明|
|-|-|-|-|
|公开||[IMGobject::IMGobject(...)](IMGobject(IMGobject类构造函数))|构造函数。|
|公开||[IMGobject::~IMGobject(...)](~IMGobject(IMGobject类析构函数))|析构函数。|
|公开||bool [IMGobject::LoadFile(...)](LoadFile(IMGobject类成员函数))|从外部文件读取IMG数据。|
|公开||bool [IMGobject::SaveFile(...)](SaveFile(IMGobject类成员函数))|存储为外部文件。|
|公开||bool [IMGobject::Load(...)](Load(IMGobject类成员函数))|从数据流读取IMG数据。|
|公开||bool [IMGobject::Make(...)](Make(IMGobject类成员函数))|将缓冲区的数据制作成数据流。|
|公开||bool [IMGobject::Create(...)](Create(IMGobject类成员函数))|创建基于指定版本的空IMG数据。|
|公开||bool [IMGobject::Release(...)](Release(IMGobject类成员函数))|释放当前IMG数据。|
|公开||bool [IMGobject::GetPICInfo(...)](GetPICInfo(IMGobject类成员函数))|获得指定位置的图片型索引项。|
|公开||bool [IMGobject::GetPICInfoOffset(...)](GetPICInfoOffset(IMGobject类成员函数))|获得指定位置的图像型索引项数据在第四缓冲区的起始位置。|
|公开||bool [IMGobject::GetPICData(...)](GetPICData(IMGobject类成员函数))|获得指定位置的图片型索引项对应的图像数据。|
|公开||bool [IMGobject::GetPICDataOffset(...)](GetPICDataOffset(IMGobject类成员函数))|获得指定位置的图片型索引项对应的图像数据在第六缓冲区的起始位置。|
|公开||bool [IMGobject::GetDDSInfo(...)](GetDDSInfo(IMGobject类成员函数))|仅V5有效，获取指定位置的DDS索引项。|
|公开||bool [IMGobject::GetDDSInfoOffset(...)](GetDDSInfoOffset(IMGobject类成员函数))|仅V5有效，获得指定位置的DDS索引项数据在第三缓冲区的起始位置。|
|公开||bool [IMGobject::GetDDSData(...)](GetDDSData(IMGobject类成员函数))|仅V5有效，获得指定位置的DDS索引项对应的DDS贴图数据。|
|公开||bool [IMGobject::GetDDSDataOffset(...)](GetDDSDataOffset(IMGobject类成员函数))|仅V5有效，获得指定位置的DDS索引项对应的DDS贴图数据在第五缓冲区的起始位置。|
|公开||bool [IMGobject::SetPICInfoPara(...)](SetPICInfoPara(IMGobject类成员函数))|对指定图片型索引项中的某些数据进行设定。|
|公开||bool [IMGobject::PICpush(...)](PICpush(IMGobject类成员函数))|给定图片型索引项和图片数据流，尝试向IMG文件末端插入该贴图。|
|公开||bool [IMGobject::PICinsert(...)](PICinsert(IMGobject类成员函数))|给定图片型索引项和图片数据流，尝试向IMG文件中指定位置插入该贴图。|
|公开||bool [IMGobject::PICremove(...)](PICremove(IMGobject类成员函数))|删除IMG文件中指定位置的贴图。|
|公开||bool [IMGobject::PICreplace(...)](PICreplace(IMGobject类成员函数))|给定图片型索引项和图片数据流，尝试替换IMG文件中指定位置的贴图。|
|公开||bool [IMGobject::PICextract(...)](PICextract(IMGobject类成员函数))|提取指定位置的贴图数据并将其转换为像素矩阵。|
|公开||bool [IMGobject::PICpreprocess(...)](PICpreprocess(IMGobject类成员函数))|给定像素矩阵对IMG进行预处理，并生成适配该像素矩阵的图片型索引项和图片数据流。|
|公开||bool [IMGobject::PICempty(...)](PICempty(IMGobject类成员函数))|隐藏指定位置的贴图。|
|公开||bool [IMGobject::DDSpush(...)](DDSpush(IMGobject类成员函数))|仅V5有效，给定DDS索引项和DDS贴图数据流，尝试向IMG文件末端插入该DDS贴图。|
|公开||bool [IMGobject::DDSinsert(...)](DDSinsert(IMGobject类成员函数))|仅V5有效，给定DDS索引项和DDS贴图数据流，尝试向IMG文件指定位置插入该DDS贴图。|
|公开||bool [IMGobject::DDSremove(...)](DDSremove(IMGobject类成员函数))|仅V5有效，删除IMG文件中指定位置的DDS贴图。|
|公开||bool [IMGobject::DDSreplace(...)](DDSreplace(IMGobject类成员函数))|仅V5有效，给定DDS索引项和DDS贴图数据流，尝试替换IMG文件中指定位置的DDS贴图。|
|公开||bool [IMGobject::DDSextract(...)](DDSextract(IMGobject类成员函数))|仅V5有效，提取指定位置的DDS贴图数据并将其转换为像素矩阵。|
|公开||bool [IMGobject::DDSpreprocess(...)](DDSpreprocess(IMGobject类成员函数))|给定像素矩阵对IMG进行预处理，并生成适配该像素矩阵的DDS索引项和DDS贴图数据流。|
|公开||bool [IMGobject::CLRpush(...)](CLRpush(IMGobject类成员函数))|仅V4、V5、V6有效，向指定颜色方案(V4、V5默认为#0)末尾插入一个颜色数据。|
|公开||bool [IMGobject::CLRinsert(...)](CLRinsert(IMGobject类成员函数))|仅V4、V5、V6有效，向指定颜色方案(V4、V5默认为#0)中指定位置插入一个颜色数据。|
|公开||bool [IMGobject::CLRremove(...)](CLRremove(IMGobject类成员函数))|仅V4、V5、V6有效，删除指定颜色方案(V4、V5默认为#0)中指定位置的颜色数据。|
|公开||bool [IMGobject::CLRreplace(...)](CLRreplace(IMGobject类成员函数))|仅V4、V5、V6有效，将指定颜色方案(V4、V5默认为#0)中指定位置的颜色数据替换为给定颜色数据。|
|公开||bool [IMGobject::CLRnewPalette(...)](CLRnewPalette(IMGobject类成员函数))|仅V6有效，新增加一个颜色方案。|
|公开||bool [IMGobject::ConvertTo(...)](ConvertTo(IMGobject类成员函数))|将当前IMG文件版本转换为其他版本。|
|公开||Koishi::i32 [IMGobject::linkFind(...)](linkFind(IMGobject类成员函数))|寻找指向型索引项最终指向的帧号。|
|公开||Koishi::b64 [IMGobject::getSize(...)](getSize(IMGobject类成员函数))|返回当期IMG文件的大小(六个缓冲区大小之和)。|
|保护||Koishi::stream *[IMGobject::getData(...)](getData(IMGobject类成员函数))|根据标号返回缓冲区的地址。|
