### 声明
<code>namespace Koishi;</code> 
<br/><code>└class NPKobject;</code>
<br/><code>　└PIClist PICcontent;</code>
### 描述
　　图片型索引表。
<br/>　　IMG对象中图片型索引项的列表，可以使用数组下标的方式访问它，但更建议使用GetPICInfo()函数去获得位于指定位置的图片型索引项。例如：
<br/>　　
<br/><code>PICinfo pi</code>
<br/><code>//以下两种方式等价，均为获得第i个位置的图片型索引项</code>
<br/><code>pi = myIMG.PICcontent[i];</code>
<br/><code>myIMG.GetPICInfo(i, pi); //该函数返回i是否越界，因此使用该方法更安全一些。</code>
<br/>
### 参见
　　[IMGobject类](IMGobject类)。