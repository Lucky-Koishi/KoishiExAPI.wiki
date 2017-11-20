### 声明
<code>namespace Koishi;</code> 
<br/><code>└class NPKobject;</code>
<br/><code>　└Koishi::b32 count;</code>
### 描述
　　NPKobject对象中包含IMG文件的个数。
<br/>　　其值等于NPK文件中头文件的第17字节起4个字节构成的整型数据；也等于IMG索引表的长度。
<br/>　　参见[NPKobject类](NPKobject类)、[content](content(NPKobject类成员属性))、[data1](data1(NPKobject类成员属性))。