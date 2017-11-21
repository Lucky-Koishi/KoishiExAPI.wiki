### 声明
<code>namespace Koishi;</code> 
<br/><code>└class NPKobject;</code>
<br/><code>　└Koishi::b32 count;</code>
### 描述
　　NPKobject对象中包含IMG文件的个数，其值也等于IMG索引表的长度。
<br/>　　虽然该值可以直接作为左值修改，但是我们强烈不建议你这么做，因为这会破坏NPKobject对象中的属性值和数据流的一致性。在您对NPKobject对象进行IMG插入删除等操作时，该值会随操作自动变化。
<br/>　　在对NPK进行IMG相关操作时，往往需要一个输入值表示操作位置，这个时候可以将输入值与该值比较，来确定输入值是否合理（位于IMG文件个数范围之内），例如：
<br/>
<br/><code>if(inputNum < 0 || inputNum >= myNPK.count)</code>
<br/><code>　　printf("Out of range!");</code>
<br/>
### 参见
　　[NPKobject类](NPKobject类)、[content](content(NPKobject类成员属性))、[data1](data1(NPKobject类成员属性))。