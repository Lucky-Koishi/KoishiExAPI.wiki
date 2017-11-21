### 声明
<code>namespace Koishi;</code>
<br/><code>└enum colorMethod;</code>
### 描述
　　该枚举表示颜色(或像素矩阵)进行混合的算法。混合模式即Photoshop里所列出的混合模式，详情可以参照维基百科[Blend Mode](https://en.wikipedia.org/wiki/Blend_modes)。
<br/>　　colorMethod对象通常用于执行两个像素矩阵进行叠加(或拼合)的方式。例如：以下代码用于将图层1铺在图层2上，使用线性减淡混合模式：
<br/><br/><code>matrix layer1, layer2;</code>
<br/><code>layer1.loadPNG("OBJ.PNG");</code>
<br/><code>layer2.loadPNG("BKG.PNG");</code>
<br/><code>layer2.putFore(layer1, LINEARDODGE);</code>
<br/><code>layer2.savePNG("OBJ on BGK.PNG");</code>
<br/><br/>　　colorFormat枚举中包含的值如下表所示：

|元素|整型值|描述|
|-|-|-|
|LAY|0|覆盖，混合方式:m(a,b)=a。|
|DARKEN|1|变暗，混合方式:m(a,b)=MIN(a,b)。|
|MULTIPLY|2|正片叠底，混合方式:m(a,b)=ab。|
|COLORBURN|3|颜色加深，混合方式:m(a,b)=(a+b-1)/b。|
|LINEARBURN|4|线性加深，混合方式:m(a,b)=a+b-1。|
|LIGHTEN|5|变亮，混合方式:m(a,b)=MAX(a,b)。|
|SCREEN|6|滤色，混合方式:m(a,b)=a+b-ab。|
|COLORDODGE|7|颜色减淡，混合方式:m(a,b)=a/(1-b)。|
|LINEARDODGE|8|线性减淡，混合方式:m(a,b)=a+b。|
|OVERLAY|9|叠加，混合方式:a<0.5时，m(a,b)=2ab；否则m(a,b)=2(a+b-ab)-1。|
|HARDLIGHT|10|强光，混合方式:b<0.5时，m(a,b)=2ab；否则m(a,b)=2(a+b-ab)-1。|
|SOFTLIGHT|11|柔光，混合方式:b<0.5时，m(a,b)=2ab+a²(1-2b)；否则m(a,b)=2a(1-b)+√a(2b-1)。|
|VIVIDLIGHT|12|亮光，混合方式:b<0.5时，m(a,b)=(a-1)/2b+1；否则m(a,b)=a/2(1-b)。|
|LINEARLIGHT|13|线性光，混合方式:m(a,b)=a+2b-1。|
|PINLIGHT|14|点光，混合方式:b<0.5时，m(a,b)=MIN(a,2b)；否则m(a,b)=MIN(a,2b-1)。|
|HARDMIX|15|实色混合，混合方式:a+b≥1时，m(a,b)=1，否则为0。|
|DIFFER|16|差值，混合方式:m(a,b)=│a-b│。|
|EXCLUSION|17|排除，混合方式:m(a,b)=a+b-2ab。|

### 参见
　　[color类](color类)、[matrix类](matrix类)、[mixMethod()](mixMethod(color类成员函数))、[putFore()](putFore(matrix类成员函数))、[putBack()](putBack(matrix类成员函数))。