# 定义FragmentItem

定义一个继承自```sharingan.item.FragmentItem```的```Item```
<br>
像这样
```python
from scrapy.item import Field
from sharingan.item import FragmentItem

class TestItem(FragmentItem):
    fragment_field1 = Field(arg1=..., arg2=..., ...)
    fragment_field2 = Field(arg1=..., arg2=..., ...)
    .
    .
    .
```

> 每个```FragmentItem```都对应一个文档，每个```Field```代表一块文档的碎片(Fragment)，同时```FragmentItem```可以通过```Field```参数```item_cls```进行嵌套。

## ```Field```可接受的参数

### 选择器参数

> 提供了选择器参数后，```sharingan.loader.FragmentItemLoader```会自动根据选择器参数对字段填充相应的值。
> 当选择器取不到值时，对应的字段值为```None```。

#### xpath
* 值为[XPath](https://www.w3.org/TR/xpath/)选择器字符串
* 适用于HTML文档

#### css
* 值为[PyQuery](https://pythonhosted.org/pyquery/)支持的jQuery形式[CSS选择器](https://www.w3.org/TR/CSS21/selector.html%23id-selectors)字符串
* 结尾使用"@"符号进行值提取
    * ```@<attr_name>``` 提取选择元素属性```<attr_name>```的值
    * ```@text()``` 提取元素文本内容
    * 不使用"@"则表示提取元素的HTML源码
* 适用于HTML文档

#### jsonpath
* 值为[JSONPath](http://goessner.net/articles/JsonPath/)选择器字符串
* 适用于JSON文档

#### regex
* 值为[正则表达式](https://docs.python.org/2/library/re.html)字符串
* 适用于文本文档
* 若与xpath/css/jsonpath同时使用，则regex选择器优先级更低

#### sel
* 用于自定义选择器函数，该函数接收一个参数```doc```，参数值为当前```Item```对应文档的文本内容，返回值为选择器对文档进行选择后的内容
* 值可为自定义函数
* 值为字符串，需在当前```Item```下定义同名方法为自定义选择器函数。

### item_cls
* 值为```FragmentItem```，表示此字段的值为子```Item```
* 如果该字段选择器加载的值被识别为文档，则此文档为子```Item```对应的子文档
* 如果该字段选择器加载的值被识别为URL，则请求URL以获得子```Item```对应的子文档
* 如果使用了```url```或```urls```参数，则表示此字段的值被直接设置成为URL

#### url/urls
* 值为URL字符串或其组成的```list```
* 若设置此参数表示此子```Item```对应的子文档由此参数中的URL请求后得到

### load_list
* 可选参数
* 默认值为```True```表示根据选择器载入的字段值将装在```list```中
* 值为```False```时表示根据选择器载入的值为一个孤立值，倘若选择器载入原值为一个```list```，则取```list```中第一个元素