### 声明
<code>namespace Koishi;</code> 
<br/><code>└class NPKobject;</code>
<br/><code>　└bool IMGfind(const str &keyword, b32 &pos);</code>
<br/><code>　└bool IMGfind(const str &keyword, const str &nonkeyword, b32 &pos);</code>
### 参数
　　const str &keyword：检索关键字；
<br/>　　const str &nonkeyword：过滤关键字；
<br/>　　b32 &pos：存储检索结果。
### 返回
　　若存在符合要求的全路径名，则返回true。
### 描述
　　在IMG索引表中，检索含有keyword(且不含有nonkeyword)的全路径名，若存在匹配项，则将该项的位置存储在pos中并返回true；若不存在匹配项，则返回false。
### 参见
　　[NPKobject类](NPKobject类)。