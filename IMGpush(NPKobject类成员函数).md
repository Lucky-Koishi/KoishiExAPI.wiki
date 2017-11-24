### 声明
<code>namespace Koishi;</code> 
<br/><code>└class NPKobject;</code>
<br/><code>　└bool IMGpush(const IMGobject &obj, const str &imgName);</code>
### 参数
　　const IMGobject &obj：待插入的IMGobject对象。
<br/>　　const str &imgName：IMGobject对象位于NPK文件内的全路径名。
### 返回
　　bool：返回操作是否成功。
### 描述
　　将给定IMGobject对象对应的IMG文件插入到NPK文件末尾，并为该IMG文件对应的索引项设置全路径名。
### 参见
　　[NPKobject类](NPKobject类)。