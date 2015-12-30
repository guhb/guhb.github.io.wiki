**Play framework 1 Groovy Template Engine**

*讨论内容：模板引擎*

*框架：Play framework 1*

*模板：Groovy*

**背景**

[Groovy Template](https://www.playframework.com/documentation/1.3.x/templates)是Play 1使用的模板引擎。功能强大，支持模板继承，自定义标签，多语言，甚至语法扩展。使用简单，使用render(arg1, arg2)这里的调用。就能自动映射到对应的模板。同时在模板中引用arg1,arg2参数。

**实现**

先上张图

![](http://guhb.github.io/image/play_groovy_tmpl.png)

本质上。这套引擎是把HTML模板转译为Groovy类代码。再借由Groovy Runtime执行。

Controller.render -> TemplateLoader.load(*.html) -> TemplateCompiler.compile -> *.groovy -> GroovyClass.run() -> result

[基础语法](https://www.playframework.com/documentation/1.3.x/templates#syntax)由GroovyInlineTags和FastTags一起实现。如if,else,list基本语法是GroovyInlineTags实现。include,extends,set标签是FastTags实现。

[JavaExtensions](https://www.playframework.com/documentation/1.3.x/templates#extensions)是Java类增强。提供一些日期格式化，字符串转化的方法。利用Groovy Use的方法引入。后面详细讲。