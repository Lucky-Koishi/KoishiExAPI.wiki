### 声明
<code>namespace Koishi;</code> 
<br/><code>└class NPKobject;</code>
<br/><code>　└bool make(stream &_s);</code>
### 参数
　　stream &s：用于存储生成的数据流s。
### 返回
　　bool：返回是否制作成功。
### 描述
　　将四个缓冲区合成一个数据流并存储到s中。该函数会使s自动分配内存，因此执行该函数**要求s必须为未被分配内存状态**。
### 参见
　　[NPKobject类](NPKobject类)。