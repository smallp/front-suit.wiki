# ajax分页控件
## 使用说明
使用ajax获取数据，渲染到页面中。适用于后台数据分页展现，可以渲染到table、li等多种标签中，有很强的灵活性。尤其适用于筛选项多的情况。此为2.0版本，使用es6重写了1.0版本，加入了排序和多表格支持。如果要考虑兼容性，请使用bable转换后使用。

在id等符合规范的情况下，一句`Pager.init();`即可完成所有工作。详情请参阅[参数说明](#参数说明)。

服务器端返回的数据结构为`{"total":1,"data":[]}`。其中`totol`为数据总数，`data`为数据数组。在不需要分页的场合，也可以直接返回`data`，即`[]`。
## DEMO
    <table class="pager-table" data-sort="id" data-sortType="desc">
        <thead>
        <tr>
            <th>序号</th>
            <th class="pager-sort" data-sort="id">ID</th>
            <th>手机号</th>
            <th>昵称</th>
        </tr>
        </thead>
        <tbody>
        </tbody>
    </table>
    <div class="row pager-foot">
	<div class="col-lg-6">
		<div class="dataTables_info">共<span class="pager-total"></span>条数据</div>
		</div>
	<div class="col-lg-6">
		<ul class="pagination pager-page" style="float: right;">
		</ul>
	</div>
    </div>
对应的模板可以为：

    <template id="item">
    <tr>
        <td>{index}</td>
        <td>{id}</td>
        <td>{phone}</td>
        <td>{name}</td>
    </tr>
    </template>

如果要兼容旧版浏览器，那么建议使用下面的方法：

    <script id="item" type="text/template">
    <tr>
        <td>{index}</td>
        <td>{id}</td>
        <td>{phone}</td>
        <td>{name}</td>
    </tr>
    </script>

初始化如下：

	$(function(){
		Pager.init(function() {
		Pager.instance[0].fun=function(data) {
			return data.map(function(i) {
				i.status=i.status==0?'正常':'冻结';
				return i;
			});
		}
	});
	});

其中fun是一个函数，函数返回处理完成之后的数据。

实例中添加了序号一栏，那么在模板字符串中指定index的位置，在fun中给数据添加上index属性即可。所以添加、修改字段等都可以通过此方法来实现，解决此控件模板没有控制功能的缺陷。（**这是由于此控件没有依赖模板引擎所引起的。**相对引入模板引擎所带来的开销，这种方式更为干净一些，而且大多数情况下都可以轻松解决问题，少数情况通过hack的方法也能解决。故而没有采用模板引擎。）

如果要实现排序功能，在需要排序的地方加`pager-sort`类，指定排序字段`data-sort`即可。

详情请参见参数说明。
## 参数说明

可以在html中设置的，即在`table`标签中可以使用`data-`来定义。
* url:数据获取的路径，默认为当前路径。
* tpl:模板字符串。默认情况下会读取ID为item的标签下的内容，在html中设置的话指定id，在js中`init`方法设置需要传入对应字符串。

建议将模板内容放在`<template>`标签中（此为HTML5标签，只适用于现代浏览器）。如要考虑兼容性请使用`<script type="text/template">`。渲染数据请使用大括号，如服务器端传的单条数据为`{"id":1,"name":"hello"}`，那么模板字符串为`<tr><td>{id}</td><td>{name}</td></tr>`，则最后渲染出来的字符串为`<tr><td>1</td><td>hello</td></tr>`。
* foot:表格底部容器，在html中设置的话指定id，在js中`init`方法设置需要传入jq对象。默认情况下会在表格的父元素中找`pager-foot`类，如果foot与表格不在一个层级，那么可设置此值来指定。foot结构如demo，`pager-foot`下有`pager-total`和`pager-page`，分别代表数据总条数和页码。HTML结构可以根据实际情况来定义。
* size:每页条数。默认为10，但是不指定的话不会传在参数中。为了避免出错，建议指定此参数。js中设置此值必须用`setSize`方法。**调用此方法不会刷新表格，如果要刷新需要手动调用`reload`方法**
* sort:初始排序字段。此参数只能在html中指定。
* sortType:初始排序顺序，只能为'asc'或者'desc'。默认为'asc'。此参数只能在html中指定。

    <table class="pager-table" data-url="/foo/bar" data-tpl="tpl" data-foot="foot" data-size=10>
等价于
    Pager.init(function() {
        Pager.instance[0].url="/foo/bar";
        Pager.instance[0].tpl=$('#tpl').html;
        Pager.instance[0].foot=$('#foot');
        Pager.instance[0].setSize(10);
    });

***
只能在js中设置的
* fun：渲染数据前的处理函数。默认为null。由于没有使用模板引擎，所以不支持在模板内进行判断，需要在此函数中对数据进行处理。处理完成后需要将数据return出来，交给控件渲染数据。
* staticParam: 恒定参数，每次请求必定需要传的常量可以放在这里。**注：不可以直接赋值，只能用`obj.staticParam.foo=bar`这种方式赋值，否则控件会出错！**

## 函数列表
### Pager工厂类
为全局变量`Pager`的属性和方法。

* `instance`:table类数组，存了所有的table类实例。如果页面只有一个表格实例，那么可以直接用`Pager.instance[0]`来获取实例。
* `getObj:function(id)`，根据`id`获取对应实例。如果页面有多个实例时建议使用此方法。
* `jump:function(page,index=0)` 指定实例跳转到对应页码。其中index默认是0，为实例序号，可以根据实例的`index`属性获得，下同。
* `reload:(reset:bool,index=0)` reset是可选参数，如果reset为true，会直接跳转到第一页。在筛选项有改动的情况下，建议使用此参数。否则为单纯刷新数据。
* `next:(index=0)` 下一页
* `pre:(index=0)` 上一页

***
Pager子类，页码渲染类pager(Pager.pager)
此类下有属性tpl，可以通过修改此tpl对象修改页码的样式。
* `omi:'<li class="paginate_button"><a>……</a></li>'`，页码比较多时中间的省略符号。
* `jump:'<li class="paginate_button"><a href="{href}">{page}</a></li>'`，可点击的页码样式。
* `active:'<li class="paginate_button active"><a href="javascript:;">{page}</a></li>'`，当前页码样式。
* `before:''`，加在页码前面的HTML，可添加 上一页 按钮。可以用`{index}`来表示对应实例的序号。
* `after:''`，加在页码后面的HTML，可添加 下一页 按钮。可以用`{index}`来表示对应实例的序号。
***
表格类 _Table
* `reload:(reset:bool)` reset是可选参数，如果reset为true，会直接跳转到第一页。在筛选项有改动的情况下，建议使用此参数。否则为单纯刷新数据。
* `addParam:(key:string,value:any)` 添加请求参数，不会自动刷新数据。
* `delParam:(key:string)` 删除请求参数，不会自动刷新数据。
* `getRow:(key:string,value:any)` 根据唯一键值对搜索数据。如请求回来的数据有`{"id":1,"name":"hello"}`，那么`obj.getRow('id',1)`可以返回此条数据。
* `setSize(size)` 设置一页的数量，会作为参数传到服务器。当需要动态修改每页显示的数量时可以调用此方法。不会自动刷新表格，需要调用`reload`方法才行。
**注：目前只能返回唯一数据，不支持返回多条数据**