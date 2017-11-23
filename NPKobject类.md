### 声明
<code>namespace Koishi;</code>
<br/><code>└class NPKobject;</code>
### 描述
　　NPKobject对象允许您将本地NPK文件进行解析和修改，解析后的结果会保存在NPKobject的结构中，您可以根据需要对其包含的IMG文件进行提取、插入、删除、替换以及对IMG全路径的重命名，您也可以将NPK里的IMG文件通过一个IMGobject对象进行再解析。
<br/>　　NPKobject类的各函数在执行过程中同时会修改属性值和缓冲区的数据，因此不建议直接对NPKobject对象的属性进行左值赋值。
### 成员属性

|访问权限|变量名|说明|
|-|-|-|
|公开|b32 [count](count(NPKobject类成员属性))|包含的IMG文件数目。|
|公开|IMGcontent [content](content(NPKobject类成员属性))|包含的IMG索引表。|
|保护|stream [data1](data1(NPKobject类成员属性))|缓冲区1，存储NPK文件数据流属于文件头的部分。|
|保护|stream [data2](data2(NPKobject类成员属性))|缓冲区2，存储NPK文件数据流属于IMG索引表的部分。|
|保护|stream [data3](data3(NPKobject类成员属性))|缓冲区3，存储NPK文件数据流属于NPK校验位的部分。|
|保护|stream [data4](data4(NPKobject类成员属性))|缓冲区4，存储NPK文件数据流的其他部分(IMG文件本体的集合)。|
### 成员函数

|访问权限|函数名|说明|
|-|-|-|
|公开|[NPKobject(...)](NPKobject(NPKobject类构造函数))|构造函数。|
|公开|bool　[load(...)](load(NPKobject类成员函数))|从数据流中读取NPK数据。|
|公开|bool　[make(...)](make(NPKobject类成员函数))|将缓冲区的数据制作成数据流。|
|公开|bool　[loadFile(...)](loadFile(NPKobject类成员函数))|从外部文件中读取NPK数据。|
|公开|bool　[saveFile(...)](saveFile(NPKobject类成员函数))|存储为外部文件。|
|公开|bool　[create(...)](create(NPKobject类成员函数))|创建空的NPK数据。|
|公开|bool　[release(...)](release(NPKobject类成员函数))|释放NPK数据。|
|公开|bool　[loadIndex(...)](loadIndex(NPKobject类成员函数))|从外部文件中读取NPK数据，并读取每个IMG的版本，但不更新缓冲区。|
|公开|bool　[IMGpush(...)](IMGpush(NPKobject类成员函数))|向NPK末端插入IMG数据。|
|公开|bool　[IMGinsert(...)](IMGinsert(NPKobject类成员函数))|在NPK指定位置插入IMG数据。|
|公开|bool　[IMGremove(...)](IMGremove(NPKobject类成员函数))|删除NPK指定位置的IMG数据。|
|公开|bool　[IMGreplace(...)](IMGreplace(NPKobject类成员函数))|将NPK指定位置的IMG数据替换为其他IMG数据。|
|公开|bool　[IMGrename(...)](IMGrename(NPKobject类成员函数))|将指定位置的IMG文件的全路径进行重设。|
|公开|pstream　[getData(...)](getData(NPKobject类成员函数))|获取缓冲区指针。|
|公开|b64　[getSize(...)](getSize(NPKobject类成员函数))　const|获取NPK文件的大小。|
|公开|bool　[IMGextract(...)](IMGextract(NPKobject类成员函数))|将指定位置的IMG数据赋予一个IMGobject对象。|
|公开|bool　[IMGfind(...)](IMGfind(NPKobject类成员函数))|查找IMG索引表中第一个全路径中包含给定关键字的IMG文件。|
|公开|bool　[extractIMGFile(...)](extractIMGFile(NPKobject类成员函数))|将IMG列表中指定位置的IMG提取出一个单独的文件。|
|保护|bool [invoke(...)](invoke(NPKobject类成员函数))|(不建议使用)通过命令码对NPK进行操作。|