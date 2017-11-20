### 声明
<code>namespace Koishi;</code> 
<br/><code>└class NPKobject;</code>
<br/><code>　└Koishi::IMGcontent content;</code>
### 描述
　　NPKobject对象的IMG索引表，包含NPK文件里各IMG文件在NPK文件里的起始偏移量、长度以及IMG文件的全路径字符串(已经过IMG全路径解密)。由于该属性本身属于IMGindex对象的数组，因此可以像其他std::vector那样去调用它，也支持使用[]数组来访问其中的IMG索引项。
<br/>　　content的长度等于count。
### 参见
　　[NPKobject类](NPKobject类)、[count](count(NPKobject类成员属性))、[data2](data2(NPKobject类成员属性))。