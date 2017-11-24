### 声明
<code>namespace Koishi;</code> 
<br/><code>└class NPKobject;</code>
<br/><code>　└bool IMGrename(i32 pos, const str& newName);</code>
### 参数
　　i32 pos：待修改路径名的IMG文件的位置；
<br/>　　const str &newName：新的路径名。
### 返回
　　若修改成功，则返回true。
### 描述
　　修改指定位置pos处IMG文件对应的索引中的全路径名，该函数对目标IMG文件没有任何影响。
### 参见
　　[NPKobject类](NPKobject类)。