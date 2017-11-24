### 声明
<code>namespace Koishi;</code> 
<br/><code>└class NPKobject;</code>
<br/><code>　└bool release();</code>
### 参数
　　无。
### 返回
　　bool：返回是否释放成功。
### 描述
　　释放当前NPKobject对象，将其索引表长度置零且释放缓冲区所占用的内存。
<br/>　　释放完毕的NPKobject对象再调用release不会报错，因此在进行create、load或者loadFile之前，建议都要执行一次release以保证NPKobject对象正确地释放。
### 参见
　　[NPKobject类](NPKobject类)、[create()](create(NPKobject类成员函数))、[load()](load(NPKobject类成员函数))、[loadFile()](loadFile(NPKobject类成员函数))。