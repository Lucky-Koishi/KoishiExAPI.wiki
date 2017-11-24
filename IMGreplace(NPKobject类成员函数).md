### 声明
<code>namespace Koishi;</code> 
<br/><code>└class NPKobject;</code>
<br/><code>　└bool IMGreplace(i32 pos, const IMGobject &obj);</code>
### 参数
　　i32 pos：待替换的IMG文件的位置；
<br/>　　const IMGobject &obj：用于替换的IMG对象。
### 返回
　　若替换成功，则返回true。
### 描述
　　使用指定IMG对象obj替换NPK文件内指定位置pos处的IMG文件，但路径名不变。pos的合理取值范围为0-NPK对象的索引表长度-1。
### 参见
　　[NPKobject类](NPKobject类)。