### 声明
<code>namespace Koishi;</code> 
<br/><code>└class NPKobject;</code>
<br/><code>　└Koishi::stream data2;</code>
### 描述
　　NPKobject对象中的第二缓冲区，用以存储NPK文件中IMG索引表数据。由若干个索引项数据构成，每个索引项对应一个IMG文件，包含该IMG文件在NPK文件内部的地址偏移量、大小、全路径名(经过加密)。其有效长度等于索引项的长度(IMG文件的个数)×264。
### 参见
　　[NPKobject类](NPKobject类)。