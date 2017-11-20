### 声明
<code>str KoishiEx::NPKheaderStr = "NeoplePack_Bill"</code>
### 介绍
　　NPK文件的文件标识符，位于每个NPK文件的前16字节。
<br/>　　可以通过读取某个文件的前16字节后与该常数字符串做对比，来**初步**判定该文件是否为NPK文件，例如：
<br/>
<br/><code>stream st;</code>
<br/><code>str s;</code>
<br/><code>st.loadFile("demo.NPK");</code>
<br/><code>if(NPKheaderStr == (s = st.readString(16)))</code>
<br/><code>　　printf("This is an NPK file.");</code>
<br/><code>else</code>
<br/><code>　　printf("This is NOT an NPK file.")</code>
<br/>
<br/>参见[IMGheaderStr](KoishiEx::IMGheaderStr(全局常数)), [IMGheaderStr2](Koishi::Ex::IMGheaderStr2(全局常数))