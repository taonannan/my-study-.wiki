* 1.定义属性
* var person1={
*   name:"tao"
* }
* var person2=new Object();
* person2.name="tao"
* person1.age=26;//person1.age 是新增一个属性，调用了put方法进行新增
* person2.age=26;
* person1.name="nannan";//person1.name 是原有属性,这里调用的set的方法修改值
* 2.属性探测 
* 检测一个属性名在对象里是否存在，如果使用person1.age判断，当age=0的时候，返回也是false,所以会存在问题
* 有一个更可靠判断属性的存在的方法是in
* ("age" in person)//true 
* ("sex" in person)//false 
* 这里注意哦，属性名需要加引号哦~
* in操作符是探测对象中属性是否存在最好的途径，他不会评估属性的值，in操作符会检测自有属性和原型属性，如果只是希望对象中属性是否存在的话，可以用hasOwnProerty()的方法
* 在项目，又遇到一个问题，接口返给我值得时候，正常返回值应该是{"arry":[1,2,3,4,5],"page"::"10"}类似这样的，但是当没有数据的时候，返回是{}一个空对象，我需要判断一个对象是否为空，查了一些办法，最后选择用Object.key(data).length>0说明对象不是为空;今天看书的时候，发现可以用data.hasOwnProerty("arry")检测这个属性是否存在对象中判断;
* 3.删除属性
* 删除对象里的属性 用delete 用法：delete person1.name
* 4.属性枚举
* 检测属性是否是枚举的方法是person1.propertyIsEnumerable("name") 
* 获取某一对象的可枚举属性Object.keys();
* for in 同事会遍历原型属性  而Object.keys()只返回自有属性
* 5.定义多重属性
* Object.defineProperties(person1,{
*  name:{
*    value:""
*    ...
* },
* age{
*   value:"",
*   ...
* }
* })
* 6.获取属性特征
*  获取属性特性的方法是Object.getOwnPropertyDesciptor()方法
* 例如:var isObject=Object.getOwnPropertyDesciript("person1","name")
*     console.log(isObject.enumerable)//检测出来的值
* 7.禁止修改对象 extendsiable  false为不能修改
* 待续更新。。。。。