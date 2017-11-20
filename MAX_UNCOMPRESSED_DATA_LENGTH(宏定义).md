### 声明
<code>#define MAX_UNCOMPRESSED_DATA_LENGTH 0x1000000</code>
### 描述
　　尝试数据解压时使用的最大缓存空间，用作stream::uncompressData函数的最后一个参数的默认值，该值会影响读取IMG内图像数据时允许的最大尺寸；同时，若该值设定过高则会略微降低读取IMG图像数据的效率。
<br/>　　该值设定为0x1000000（长长整型数值为16777216Ui64），可以满足目前DNF内所有图像数据的解压需求。
<br/>　　参见[uncompressData](uncompressData(stream类成员函数))。