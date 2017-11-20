### 声明
<code>Koishi::str IMGheaderStr = "Neople Img File"：</code>
### 描述
　　IMG文件的文件标识符，位于每个NPK文件的前16字节，包括字符串中的15字节外加'\0'字符。
<br/>　　该标识符适用于V2、V4、V5、V6版本的IMG文件，可以通过读取某个文件的前16字节后与该常数字符串做对比，来初步判定该文件是否为IMG文件，例如：
<br/>
<br/><code>stream st;</code>
<br/><code>str s;</code>
<br/><code>st.loadFile("demoV2.IMG");</code>
<br/><code>if(IMGheaderStr == (s = st.readString(16)))</code>
<br/><code>　　printf("This is an IMG file.");</code>
<br/><code>else</code>
<br/><code>　　printf("This is NOT an IMG file.");</code>
<br/>
<br/>　　该标识符不适用于V1，若尝试解析V1的IMG文件，应使用IMGheaderStr2（但本代码库不支持解析V1）。
<br/>　　参见[IMGheaderStr](IMGheaderStr(全局常数)), [IMGheaderStr2](IMGheaderStr2(全局常数)) 