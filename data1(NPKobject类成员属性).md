### 声明
<code>namespace Koishi;</code> 
<br/><code>└class NPKobject;</code>
<br/><code>　└Koishi::stream data1;</code>
### 描述
　　NPKobject对象中的第一缓冲区，用以存储NPKobject的文件首部资源。在NPKobject对象创建NPK文件或成功解析一个NPK文件时，该缓冲区会被分配内存，并存储文件头的标识字符“NeoplePack_Bill”以及一个双字（存储包含IMG的个数，数值上等于NPKobject::count）。
<br/>　　data1是受保护的属性，在使用KoishiEx库时不需要对该属性进行访问和操作。
### 参见
　　[NPKobject类](NPKobject类)、[count](count(NPKobject类成员属性))。