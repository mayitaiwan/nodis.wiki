Welcome to the nodis wiki!  
一个与java中mybatis类似的工具，使用方法与mybatis大致一样。区别如下：  
需要一个全局配置文件，nodisconf.json，放在项目根目录下  
{  
  "configpath": "databaseconf",  
  "namespace": true,  
  "printsql": true  
}  
各参数意思是configpath为sql的xml配置文件目录，namespace是否使用namespace，namespace与mybatis一样，不同的是不用什么包路径  
printsql就是打印sql，目前就这么多  
所有sql配置文件，都是query，没有mybatis中的insert  update select delete这样的标签  
在if或when标签中，mybatis直接用的属性，这里需要用#{}括起来  
这里没有mybatis中的一个参数的概念，mybatis中可以直接传一个string或者int参数，这里也可以，不过要用{"key":value}的方式传入，  
在sql配置中用#{key}获取  
这里有if where  choose when foreach otherwise set标签，与mybatis中使用方法几乎一模一样  
这里也有${}直接写sql语句，跟mybatis中一样  
这里没有trim标签  
需要说明的是这里的xml2js是我改动过的，与官方的xml2js是不同的