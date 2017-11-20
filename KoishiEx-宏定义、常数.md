# KoishiEx 宏定义
|宏定义|描述|
|--|:-----------:|
|[KOISHI_EX_VER](KOISHI_EX_VER(宏定义))|KOISHIEX版本号，1.1|
|[MAX_UNCOMPRESSED_DATA_LENGTH](MAX_UNCOMPRESSED_DATA_LENGTH(宏定义))|进行数据解压的最大尝试长度，0x1000000|
|[declare_base(y,x)](declare_base(宏定义))|一种简易声明类成员属性的宏，包括声明类成员，一个set函数，一个get和gePtr函数见下文。|
|[unclare](unclare(宏定义))|表示尚未定义的函数。|

# KoishiEx 常数

|常数名|常数类型|描述|
|--|:--:|:---------:|
|[NPKheaderStr](https://github.com/Lucky-Koishi/KoishiExAPI/wiki/KoishiEx::NPKheaderStr(%E5%85%A8%E5%B1%80%E5%B8%B8%E6%95%B0))|Koishi::str|NPK文件头16字节字符串"NeoplePack_Bill"|
|[IMGheaderStr](Koishi::IMGheaderStr(全局常数))|Koishi::str|IMG文件头16字节字符串"Neople Img File"，用于版本1之外|
|[IMGheaderStr2](Koishi::IMGheaderStr2(全局常数))|Koishi::str|IMG文件头20字节字符串"Neople Image File"，用于版本1|
|[NPKext](Koishi::NPKext(全局常数))|Koishi::str|NPK文件扩展名".npk"|
|[IMGext](Koishi::IMGext(全局常数))|Koishi::str|IMG文件扩展名".img"|
|[IMGnameMask](Koishi::IMGnameMask(全局常数))|Koishi::str|IMG文件名加密解密字符串，详见[NPK文件结构](NPK文件结构)|