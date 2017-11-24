### 声明
<code>namespace Koishi;</code> 
<br/><code>└class NPKobject;</code>
<br/><code>　└bool loadIndex(const str &fileName, std::vector<IMGversion> &versionList);</code>
### 参数
　　const str &fileName：待解析的外部NPK文件名;
<br/>　　std::vector<IMGversion> &versionList：解析后存储所包含的各IMG文件版本号的数组。
### 返回
　　若函数解析成功则返回true。
### 描述
　　解析外部NPK文件但仅填充属性值和分析提取所包含的IMG文件的版本号，但不会使用缓冲区存储NPK文件的数据。
<br/>　　因为没有缓冲区支持，该函数执行完毕后的NPK对象不能使用除了create()、load()、loadFile()、loadIndex()和release()之外的所有函数，但是可以通过对其属性的直接访问来获取IMG索引信息。
### 参见
　　[NPKobject类](NPKobject类)。