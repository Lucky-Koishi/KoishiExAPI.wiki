### 声明
<code>namespace Koishi;</code> 
<br/><code>└class NPKobject;</code>
<br/><code>　└IMGversion version;</code>
### 描述
　　IMG文件的版本号，为VUEDF、V2、V4、V5或V6中的一个值，一般用于判定一个IMG文件的版本。
<br/>　　该值在IMG对象执行Load()、LoadFile()的时候通过解析而自动被赋值；或者在Create()的时候手动赋值（通过参数）。由于版本号的不同，IMG对象中各函数的执行方式也不同、IMG对象中的其他属性的含义也不同，因此将其赋值后不应该通过左值赋值的方式进行修改，否则会产生难以预料到的错误。
### 参见
　　[IMGobject类](IMGobject类)。