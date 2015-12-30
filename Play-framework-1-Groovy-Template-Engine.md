*讨论内容：模板引擎*

*框架：Play framework 1*

*模板：Groovy*

**背景**

[Groovy Template](https://www.playframework.com/documentation/1.3.x/templates)是Play 1使用的模板引擎。功能强大，支持模板继承，自定义标签，多语言，甚至语法扩展。使用简单，使用render(arg1, arg2)这样的调用。就能自动映射到对应的模板。同时在模板中引用arg1,arg2参数。

**实现**

先上张图

![](http://guhb.github.io/image/play_groovy_tmpl.png)

本质上。这套引擎是把HTML模板转译为Groovy类代码。再借由Groovy Runtime执行。

Controller.render -> TemplateLoader.load(*.html) -> TemplateCompiler.compile -> *.groovy -> GroovyClass.run() -> result

[基础语法](https://www.playframework.com/documentation/1.3.x/templates#syntax)由GroovyInlineTags和FastTags一起实现。如if,else,list基本语法是GroovyInlineTags实现。include,extends,set标签是FastTags实现。

[JavaExtensions](https://www.playframework.com/documentation/1.3.x/templates#extensions)是Java类增强。提供一些日期格式化，字符串转化的方法。利用Groovy Use的方法引入。后面详细讲。

**以Play自带的Sample Forum工程为例**

访问首页，生成以下的groovy代码。示例代码排版比较乱。但因为生成的代码与模板源码的行映射关系（用于生成模板错误报告）。所以暂不整理。

```
#{extends 'main.html' /}

<h1 id="title">Forums</h1>
<p class="light">
	<strong>
		#{pluralize size:postsCount, word:'post' /} in #{pluralize size:topicsCount, word:'topic' /}
	</strong>
</p>

<table id="forums-list">
	<thead>
		<tr>
			<th class="main">Forum</th>
			<th class="infos">Last post</th>
		</tr>
	</thead>
	#{list items:forums, as:'forum'}
		<tr>
			<td class="main">
				<a href="@{Forums.show(forum.id)}">${forum.name}</a>
				<p class="light">
					 #{pluralize size:forum.postsCount, word:'post' /} in #{pluralize size:forum.topicsCount, word:'topic' /}
				</p>
				${forum.description}
			</td>
			<td class="infos">
				#{if forum.lastPost}
					${forum.lastPost.postedAt.since()} <br /> 
					by <strong>${forum.lastPost.postedBy.name}</strong> 
					(<a href="@{Topics.show(forum.id, forum.lastPost.topic.id, forum.lastPost.topic.postsCount.page(pageSize))}">view</a>)
				#{/if}
				#{else}
					No post
				#{/else}
			</td>
		</tr>
	#{/list}
</table>

#{if connected?.admin}
	<div id="youreadmin">
		Administrator options
	</div>

	<div class="box">
		<h2>Create a new forum</h2>
		<form action="@{Forums.create}" method="POST">
			<input type="text" name="name" size="30" id="name" /> <span class="error">#{error 'name' /}</span>
			
			<label for="description">Set a description</label>
			<textarea name="description" rows="6" id="description">${flash.description}</textarea>
			<hr />
			<input type="submit" value="Add this forum" id="addForum" />
		</form>
	</div>
#{/if}
	


```


```
class Template_1000 extends play.templates.GroovyTemplate.ExecutableTemplate {
    public Object run() { use(play.templates.JavaExtensions) {
        out.print("");
        attrs1 = [arg:'main.html'];body1 = null;// line 1

        play.templates.TagContext.enterTag('extends');_('play.templates.FastTags')._extends(attrs1,body1, out, this, 1);play.templates.TagContext.exitTag();// line 1
        out.print("\n<h1 id=\"title\">Forums</h1>\n<p class=\"light\">\n    <strong>\n      ");
        attrs1 = [size:postsCount, word:'post'];body1 = null;// line 6

        invokeTag(6,'pluralize',attrs1,body1);// line 6
        out.print(" in ");
        attrs1 = [size:topicsCount, word:'topic'];body1 = null;// line 6

        invokeTag(6,'pluralize',attrs1,body1);// line 6
        out.print(" </strong>\n</p>\n\n<table id=\"forums-list\">\n <thead>\n       <tr>\n          <th class=\"main\">Forum</th>\n         <th class=\"infos\">Last post</th>\n        </tr>\n </thead>\n  ");
        attrs1 = [items:forums, as:'forum'];play.templates.TagContext.enterTag('list');if(!attrs1['as']) {attrs1['as'] = '';};if(!attrs1['items']) {attrs1['items'] = attrs1['arg'];};if(attrs1['items']) { play.templates.TagContext.parent().data.put('_executeNextElse', false);_iter1 = attrs1['items'].iterator();for (_1_i = 1; _iter1.hasNext(); _1_i++) {_item1 = _iter1.next();setProperty(attrs1['as'] ?: '_', _item1);setProperty(attrs1['as']+'_index', _1_i);setProperty(attrs1['as']+'_isLast', !_iter1.hasNext());setProperty(attrs1['as']+'_isFirst', _1_i == 1);setProperty(attrs1['as']+'_parity', _1_i%2==0?'even':'odd');// line 17
            out.print("     <tr>\n          <td class=\"main\">\n               <a href=\"");
            out.print(actionBridge.Forums.show(forum.id));// line 20
            out.print("\">");
            ;out.print(__safeFaster(forum.name))// line 20
            out.print("</a>\n               <p class=\"light\">\n                    ");
            attrs2 = [size:forum.postsCount, word:'post'];body2 = null;// line 22

            invokeTag(22,'pluralize',attrs2,body2);// line 22
            out.print(" in ");
            attrs2 = [size:forum.topicsCount, word:'topic'];body2 = null;// line 22

            invokeTag(22,'pluralize',attrs2,body2);// line 22
            out.print("             </p>\n              ");
            ;out.print(__safeFaster(forum.description))// line 24
            out.print("\n           </td>\n         <td class=\"infos\">\n              ");
            attrs2 = [arg:forum.lastPost];play.templates.TagContext.enterTag('if');if(attrs2['arg']) {// line 27
                out.print("                 ");
                ;out.print(__safeFaster(forum.lastPost.postedAt.since()))// line 28
                out.print(" <br /> \n                   by <strong>");
                ;out.print(__safeFaster(forum.lastPost.postedBy.name))// line 29
                out.print("</strong> \n                 (<a href=\"");
                out.print(actionBridge.Topics.show(forum.id, forum.lastPost.topic.id, forum.lastPost.topic.postsCount.page(pageSize)));// line 30
                out.print("\">view</a>)\n               ");

                play.templates.TagContext.parent().data.put('_executeNextElse', false);} else {play.templates.TagContext.parent().data.put('_executeNextElse', true);}
            play.templates.TagContext.exitTag();// line 27
            out.print("             ");
            attrs2 = [:];play.templates.TagContext.enterTag('else');if(play.templates.TagContext.parent().data.get('_executeNextElse')) {// line 32
                out.print("                 No post\n               ");

            };play.templates.TagContext.parent().data.remove('_executeNextElse');
            play.templates.TagContext.exitTag();// line 32
            out.print("         </td>\n     </tr>\n ");

        };} else { play.templates.TagContext.parent().data.put('_executeNextElse', true); }
        play.templates.TagContext.exitTag();// line 17
        out.print("</table>\n\n");
        attrs1 = [arg:connected?.admin];play.templates.TagContext.enterTag('if');if(attrs1['arg']) {// line 40
            out.print(" <div id=\"youreadmin\">\n       Administrator options\n </div>\n\n  <div class=\"box\">\n       <h2>Create a new forum</h2>\n       <form action=\"");
            out.print(actionBridge.Forums.create());// line 47
            out.print("\" method=\"POST\">\n            <input type=\"text\" name=\"name\" size=\"30\" id=\"name\" /> <span class=\"error\">");
            attrs2 = [arg:'name'];body2 = null;// line 48

            play.templates.TagContext.enterTag('error');_('play.templates.FastTags')._error(attrs2,body2, out, this, 48);play.templates.TagContext.exitTag();// line 48
            out.print("</span>\n            \n          <label for=\"description\">Set a description</label>\n          <textarea name=\"description\" rows=\"6\" id=\"description\">");
            ;out.print(__safeFaster(flash.description))// line 51
            out.print("</textarea>\n            <hr />\n            <input type=\"submit\" value=\"Add this forum\" id=\"addForum\" />\n        </form>\n   </div>\n");

            play.templates.TagContext.parent().data.put('_executeNextElse', false);} else {play.templates.TagContext.parent().data.put('_executeNextElse', true);}
        play.templates.TagContext.exitTag();// line 40
        out.print(" \n\n");
    } }
}
```

可以看到，生成Groovy模板为*play.templates.GroovyTemplate.ExecutableTemplate*的子类。后者是groovy.lang.Script的子类。包含一个虚拟的run方法。要完成模板渲染，就是调用这个run()方法（在GroovyTemplate的internalRender中调用）。

run方法内，主要代码都是向out输出流输出内容。如
```
out.print("\n<h1 id=\"title\">Forums</h1>\n<p class=\"light\">\n    <strong>\n      ");
```

复杂的，如扩展模板

```
// 参数声明
attrs1 = [arg:'main.html'];body1 = null;// line 1
// 记录tag上下文
play.templates.TagContext.enterTag('extends');
// 加载FastTags并执行_extends方法，扩展目录模板
_('play.templates.FastTags')._extends(attrs1,body1, out, this, 1);
// 更新tag上下文记录
play.templates.TagContext.exitTag();// line 1
```

使用自定标签

```
// 标签参数
attrs1 = [size:postsCount, word:'post'];body1 = null;// line 6
// 调用标签，ExecutableTemplate.invokeTag方法
invokeTag(6,'pluralize',attrs1,body1);// line 6
```

