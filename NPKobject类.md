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

|访问权限|修饰符|函数名|说明|
|-|-|-|-|
|公开|[NPKobject(...)](NPKobject(NPKobject类构造函数))|构造函数。|
|公开|bool [load(...)](load(NPKobject类成员函数))|尝试从数据流中按NPK文件格式解析，为缓冲区申请内存并植入数据流。|
|公开|bool [make(...)](make(NPKobject类成员函数))|将对象中4个缓冲区重新整合成一个数据流。|
|公开|bool [loadFile(...)](loadFile(NPKobject类成员函数))|尝试从文件中按NPK文件格式解析，为缓冲区申请内存并植入数据流。|
|公开|bool [saveFile(...)](saveFile(NPKobject类成员函数))|根据自身属性和缓冲区整合成一个数据流并存储为文件。|
|公开|bool [create(...)](create(NPKobject类成员函数))|建立一个空的NPK文件，并更新缓冲区。|
|公开|bool [release(...)](release(NPKobject类成员函数))|清除自身数据，释放缓冲区内存。|
|公开|bool [loadIndex(...)](loadIndex(NPKobject类成员函数))|尝试从文件中按NPK文件格式解析，但不会更新缓冲区，同时将各解析出的IMG文件的版本存入一个数组中。|
|公开|bool [IMGpush(...)](IMGpush(NPKobject类成员函数))|尝试在IMG列表最后插入一个IMG文件。|
|公开|bool [IMGinsert(...)](IMGinsert(NPKobject类成员函数))|尝试在IMG列表指定位置插入一个IMG文件。|
|公开|bool [IMGremove(...)](IMGremove(NPKobject类成员函数))|尝试删除IMG列表中指定位置的IMG文件。|
|公开|bool [IMGreplace(...)](IMGreplace(NPKobject类成员函数))|尝试将IMG列表中指定位置的IMG文件替换为其他IMG文件。|
|公开|bool [IMGrename(...)](IMGrename(NPKobject类成员函数))|尝试将IMG列表中指定位置的IMG文件的全路径进行重命名。|
|公开|pstream [getData(...)](getData(NPKobject类成员函数))|获取缓冲区指针。|
|公开|b64 [getSize(...)](getSize(NPKobject类成员函数)) const|获取NPK文件的大小。|
|公开|bool [IMGextract(...)](IMGextract(NPKobject类成员函数))|尝试将IMG列表中指定位置的IMG进行重解析并赋给一个IMGobject对象。|
|公开|bool [IMGfind(...)](IMGfind(NPKobject类成员函数))|尝试查找IMG索引表中第一个全路径中包含给定关键字的IMG文件。|
|公开|bool [extractIMGFile(...)](extractIMGFile(NPKobject类成员函数))|尝试将IMG列表中指定位置的IMG提取出一个单独的文件，该函数不会解析该IMG文件是否有效。|
|保护|bool [invoke(...)](invoke(NPKobject类成员函数))|(不建议使用)通过命令码对NPK进行操作。|