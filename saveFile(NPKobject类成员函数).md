### 声明
<code>namespace Koishi;</code> 
<br/><code>└class NPKobject;</code>
<br/><code>　└bool saveFile(const str &fileName);</code>
### 参数
　　const str &fileName：用于保存的文件名s。
### 返回
　　bool：返回是否保存成功。
### 描述
　　将四个缓冲区合成一个数据流并保存为一个文件（一般为NPK文件），该函数是用于保存/另存NPK文件的主要方式。
### 参见
　　[NPKobject类](NPKobject类)。