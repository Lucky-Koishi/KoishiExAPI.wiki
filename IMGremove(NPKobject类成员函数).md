### 声明
<code>namespace Koishi;</code> 
<br/><code>└class NPKobject;</code>
<br/><code>　└bool IMGremove(i32 pos);</code>
### 参数
　　i32 pos：待删除IMG文件的位置。
### 返回
　　若删除成功，则返回true。
### 描述
　　删除NPK对象内指定位置pos的IMG文件。pos的合理取值范围为0至NPK对象原索引长度-1。
### 参见
　　[NPKobject类](NPKobject类)。