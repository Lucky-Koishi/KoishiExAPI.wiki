### 声明
<code>#define declare_basefun(_member,_type) protected:_type _member;public:inline _type get_##_member() const{return _member;}inline _type * getPtr_##_member(){return &_member;}inline void set_##_member(_type val){_member=val;}</code>
### 描述
　　此宏用于为一个类声明一个较为简单的成员属性，以及三个内联函数set_XXX, get_XXX, getPtr_XXX分别用于修改变量，获得变量值以及变量指针。例如：
<br/>
<br/><code>declare_basefun(a,int);</code>
<br/>
<br/>　　等价于：
<br/>
<br/><code>protected:</code>
<br/><code>　　int a;</code>
<br/><code>public:</code>
<br/><code>　　inline int get_a() const{</code>
<br/><code>　　　　return a;</code>
<br/><code>　　}</code>
<br/><code>　　inline int * getPtr_a(){</code>
<br/><code>　　　　return &a;</code>
<br/><code>　　}</code>
<br/><code>　　inline void set_a(const int &val){</code>
<br/><code>　　　　a = val;</code>
<br/><code>　　}</code>
<br/>
<br/>　　注意，该声明方法不适用于未进行重命名的指针，例如char*，若需要用该声明方法声明一个指针，则应该先用typedef将指针重命名，例如：
<br/>
<br/><code>typedef char *pchar;</code>
<br/><code>declare_basefun(a,pchar);{</code>
<br/>
<br/>　　KoishiEx库中较为简单的辅助类都以这种方式进行成员属性的声明，包括[color](color类)、[point](point类)、[size](size类)、[IMGindex](IMGindex类)、[PICinfo](PICinfo类)和[DDSinfo](DDSinfo类)。