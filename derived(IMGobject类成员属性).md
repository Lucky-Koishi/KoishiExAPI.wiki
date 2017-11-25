### 声明
<code>namespace Koishi;</code> 
<br/><code>└class NPKobject;</code>
<br/><code>　└IMGindex *derived;</code>
### 描述
　　IMG对象对应的IMG索引项的指针。当该IMG对象由NPK对象通过IMGextract()提取出时，该指针指向NPK对象中该IMG对象对应的IMG索引项的地址。
<br/>　　若该IMG对象由LoadFile()等方式直接导入时，该指针值为NULL。
### 参见
　　[IMGobject类](IMGobject类)。