### 声明
<code>namespace Koishi;</code> 
<br/><code>└class NPKobject;</code>
<br/><code>　└Koishi::stream data3;</code>
### 描述
　　NPKobject对象中的第三缓冲区，用以存储NPK文件校验码。第三缓冲区长度固定为32字节，其值等于第一缓冲区和第二缓冲区的前17整数倍字节的SHA256哈希码。若该区域数据不正确，则NPK校验不通过，该NPK文件将不能被DNF游戏读取。
### 参见
　　[NPKobject类](NPKobject类)。