### 声明
<code>namespace Koishi;</code> 
<br/><code>└class NPKobject;</code>
<br/><code>　├NPKobject();</code>
<br/><code>　├NPKobject(const Koishi::stream &s);</code>
<br/><code>　└NPKobject(const Koishi::str &fileName);</code>
### 输入
　　const Koishi::stream &s：在创建NPKobject对象时尝试解析数据流s的数据为NPKobject对象里的信息。
<br/>　　const Koishi::str &fileName：在创建NPKobject对象时尝试解析本地硬盘上文件名为fileName里的内容为NPKobject对象里的信息。
### 描述
　　创建一个NPKobject对象。例如下列代码创建一个NPKobject对象并解析NPK文件"sprite.NPK"的数据到NPKobject对象中。
<br/><code>NPKobject myNPK("sprite.NPK");</code>
### 参见
　　[NPKobject类](NPKobject类)。