### 声明
<code>namespace Koishi;</code> 
<br/><code>└class NPKobject;</code>
<br/><code>　└bool IMGinsert(i32 pos, const IMGobject &obj, const str &imgName);</code>
### 参数
　　i32 pos：待插入的位置。
<br/>　　const IMGobject &obj：待插入的IMGobject对象。
<br/>　　const str &imgName：IMGobject对象位于NPK文件内的全路径名。
### 返回
　　bool：返回操作是否成功。
### 描述
　　将给定IMG对象对应的IMG文件插入到NPK文件中指定位置pos处，并为该IMG文件对应的索引项设置全路径名。位置的合理取值范围为0至NPK对象的原索引表长度，当取原索引表长度时，则自动调用IMGpush()函数。
### 参见
　　[NPKobject类](NPKobject类)。