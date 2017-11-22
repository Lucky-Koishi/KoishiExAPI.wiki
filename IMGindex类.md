### 声明
<code>namespace Koishi;</code>
<br/><code>└class IMGindex;</code>
### 描述
　　IMGindex类即IMG索引项，是包含NPK文件内用于搜寻和指示IMG文件信息的数据结构。包含了与IMG本身无关，但可以反映IMG文件的外部性质的信息：包括IMG文件在NPK文件的起始位置和大小、以及IMG文件的全路径。
<br/>　　每个NPKobject对象均包含一个IMGindex对象的数组：NPKobject::content，它依次存储了该NPKobject对象对应的IMG文件的索引项，您可以根据索引项来很方便地提取到对应的IMG文件数据，例如：
<br/>　
<br/><code>stream strNPK, strIMG;</code>
<br/><code>NPKobject myNPK;</code>
<br/><code>IMGobject myIMG;</code>
<br/><code>strNPK.loadFile("demo.npk");</code>
<br/><code>myNPK.load(strNPK);</code>
<br/><code>IMGindex ii = myNPK.content[0]; //提取第一项</code>
<br/><code>strNPK.ptMoveTo(ii.get_imgoffset());</code>
<br/><code>strNPK.readStream(strIMG, ii.get_imgsize()); //提取第一个IMG文件</code>
<br/><code>myIMG.Load(strIMG);</code>
<br/>　

### 成员属性

|访问权限|修饰符|变量名|说明|
|-|-|-|-|
|保护||Koishi::b32 [IMGindex::imgoffset](imgoffset(IMGindex类成员属性))|索引项对应的IMG文件的在NPK文件内部的地址偏移量，该属性使用[declare_basefun宏](declare_basefun(宏定义))声明。|
|保护||Koishi::b32 [IMGindex::imgsize](imgsize(IMGindex类成员属性))|索引项对应的IMG文件大小，该属性使用declare_basefun宏声明。|
|保护||Koishi::str [IMGindex::imgname](imgname(IMGindex类成员属性))|索引项对应的IMG文件全路径(已进行解密)，该属性使用declare_basefun宏声明。|

### 成员函数

|访问权限|修饰符|函数名|说明|
|-|-|-|-|
|公开||[IMGindex::IMGindex(...)](IMGindex(IMGindex类构造函数))|构造函数。|

### 参见
　　[NPKobject类](NPKobject类)、[IMGobject类](IMGobject类)、[content](content(NPKobject类成员属性))。