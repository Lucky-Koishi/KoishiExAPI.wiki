### 声明
<code>namespace Koishi;</code> 
<br/><code>└class NPKobject;</code>
<br/><code>　└bool IMGextract(b32 pos, IMGobject &obj);</code>
### 参数
　　b32 pos：待提取IMG对象的位置；
<br/>　　IMGobject &obj：存储待提取IMG对象。
### 返回
　　若提取成功，则返回true。
### 描述
　　该函数作为从NPK对象中提取IMG对象的主要方式。
<br/>　　该函数用于从NPK对象中，根据IMG索引表提取指定位置pos处的IMG文件，并将其按照IMG文件解析方式赋予给IMG对象的引用obj。与extractIMGFile()不同，该函数会对IMG文件的合法性做检测；若解析失败，该函数也会返回false。
<br/>　　该函数要求IMG对象obj处于未分配内存的状态，因此执行该函数前的obj必须处于声明之后的状态或者obj执行过一次Release()操作。
### 参见
　　[NPKobject类](NPKobject类)。