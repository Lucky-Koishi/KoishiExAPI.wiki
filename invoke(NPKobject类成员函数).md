### 声明
<code>namespace Koishi;</code> 
<br/><code>└class NPKobject;</code>
<br/><code>　└bool invoke(b16 command, void *para1 = NULL, void *para2 = NULL, void *para3 = NULL);</code>
### 参数
　　b16 command：指令码；
<br/>　　void *para1：参数传递指针1；
<br/>　　void *para2：参数传递指针2；
<br/>　　void *para3：参数传递指针3。
### 返回
　　函数是否执行成功。
### 描述
　　根据指令码和传入参数地址来执行某些操作。不建议使用该函数进行NPK操作，因为该函数是不安全的。
### 参见
　　[NPKobject类](NPKobject类)。