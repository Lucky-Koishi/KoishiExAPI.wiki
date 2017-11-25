### 声明
<code>namespace Koishi;</code> 
<br/><code>└class NPKobject;</code>
<br/><code>　└b32 indexCount;</code>
### 描述
　　IMG对象包含的图片性索引表的长度。该值也等于IMG对象内包含的图片性索引项的个数（包括指向型索引项、普通图片型索引项和DDS图片型索引项），也就是该IMG对象内包含的贴图帧数。
<br/>　　应避免对该值进行左值赋值。该值常用于作为对IMG对象中图片帧位置的合理取值范围。
### 参见
　　[IMGobject类](IMGobject类)。