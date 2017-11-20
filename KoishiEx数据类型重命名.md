### 变量类型重命名列表
|Koishi变量名|基础变量名|描述|
|-|:-:|:-:|
|str|[std::string](http://www.cplusplus.com/reference/string/string/)|<p align="left">字符串</p>|
|b8|unsigned char|<p align="left">字节型，等同于BYTE。</p>|
|i8|signed char|<p align="left">有符号字节型，用于某些错误码。</p>|
|pb8|unsigned char *|<p align="left">字节型指针。</p>|
|pi8|signed char *|<p align="left">有符号字节型指针。</p>|
|lb8|std::vector&lt;unsigned char&gt;|<p align="left">字节数组，但不建议使用该数据类型存储数据流，会极大影响运算速度。</p>|
|li8|std::vector&lt;signed char&gt;|<p align="left">有符号字节数组。</p>|
|b16|unsigned short|<p align="left">字型，等同于WORD，RGB565、ARGB4444和ARGB1555的原始类型。</p>|
|i16|short|<p align="left">短整型。</p>|
|pb16|unsigned short *|<p align="left">字型指针。</p>|
|pi16|short *|<p align="left">短整型指针。</p>|
|lb16|std::vector&lt;unsigned short&gt;|<p align="left">字型数组。</p>|
|li16|std::vector&lt;short&gt;|<p align="left">短整型数组。</p>|
|b32|unsigned long|<p align="left">双字型，等同于DWORD，ARGB8888的原始类型，大部分结构（例如地址）也是以双字型存储。</p>|
|i32|long|<p align="left">（长）整型，也等同于int。</p>|
|pb32|unsigned long *|<p align="left">双字型指针。</p>|
|pi32|long *|<p align="left">（长）整型指针。</p>|
|lb32|std::vector&lt;unsigned long&gt;|<p align="left">双字型数组。</p>|
|li32|std::vector&lt;long&gt;|<p align="left">（长）整型数组。</p>|
|b64|unsigned long long|<p align="left">无符号长长整型，四字型，一般用于表示文件长度或文件内的游标地址。</p>|
|i64|long long|<p align="left">长长整型，一般用于表示文件内的地址偏移量。</p>|
|pb64|unsigned long long *|<p align="left">无符号长长整型指针。</p>|
|pi64|long long *|<p align="left">长长整型指针。</p>|
|lb64|std::vector&lt;unsigned long long&gt;|<p align="left">无符号长长整型数组。</p>|
|li64|std::vector&lt;long long&gt;|<p align="left">长长整型数组。</p>|
|fl1|float|<p align="left">单精度型。</p>|
|fl2|double|<p align="left">双精度型，一般用于颜色运算等小数运算。</p>|