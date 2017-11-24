### 声明
<code>namespace Koishi;</code> 
<br/><code>└class NPKobject;</code>
<br/><code>　└bool extractIMGFile(i32 pos, str fileName);</code>
### 参数
　　i32 pos：待提取IMG文件的位置；
<br/>　　str fileName：待提取IMG文件所存储的文件名。
### 返回
　　若提取并保存成功，则返回true。
### 描述
　　提取索引表中位置为pos处索引项对应的IMG文件。该函数不会检查IMG文件的有效性。
### 参见
　　[NPKobject类](NPKobject类)。