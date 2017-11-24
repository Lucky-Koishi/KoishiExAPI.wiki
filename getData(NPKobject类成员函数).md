### 声明
<code>namespace Koishi;</code> 
<br/><code>└class NPKobject;</code>
<br/><code>　└pstream getData(b8 part);</code>
### 参数
　　b8 part：缓冲区标号。
### 返回
　　根据标号参数返回缓冲区的地址，标号为0时返回第一缓冲区，标号为1时返回第二缓冲区，以此类推。
### 描述
　　根据标号参数返回缓冲区的地址。该函数在编写对NPK操作的算法中才能用到，在NPKobject类各函数的实现过程中均有用到，但在使用该类制作EX工具的时候一般不会用到。
### 参见
　　[NPKobject类](NPKobject类)。