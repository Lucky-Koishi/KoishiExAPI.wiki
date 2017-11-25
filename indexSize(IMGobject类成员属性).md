### 声明
<code>namespace Koishi;</code> 
<br/><code>└class NPKobject;</code>
<br/><code>　└b32 indexSize;</code>
### 描述
　　IMG对象包含的图片性索引表的所占空间大小。
<br/>　　应避免对该值进行左值赋值。该值并不常用，主要用作快速寻找第一个图像数据在IMG文件内的偏移量。
### 参见
　　[IMGobject类](IMGobject类)。