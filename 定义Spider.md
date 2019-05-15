定义Spider
==
定义一个继承自```sharingan.spiders.FragmentSpider```的```Spider```
<br>
像这样
```python
from sharingan.spiders import FragmentSpider

class TestSpider(FragmentSpider):
    name = "test"
    start_url = ...
    start_item = TestItem
    fragment_pipeline = 'test.pipelines.TestPipeline'
    .
    .
    .
```

## 类变量

### start_url/start_urls
* 值为URL字符串或其组成的```list```，请求此URL获得的文档作为起始根文档
* 也可以不在此指定起始URL，由根```Item```中的某字段的[```url/urls```](https://github.com/dolphinfafa/sharingan/wiki/%E5%AE%9A%E4%B9%89FragmentItem(%E6%95%B0%E6%8D%AE%E9%80%89%E6%8B%A9)#urlurls)参数指定起始URL

### start_item
* 值为```FragmentItem```子类，表示起始文档所对应的```FragmentItem```

### fragment_pipeline
* 值为该爬虫所使用的```FragmentPipeline```子类

### 预登录
默认登录请求的方式为POST

#### login_url
* 值为URL字符串，登录时所请求的URL

#### login_form
* 值为```dict```，表示登录时构造请求所用的参数

### 自定义cookie

#### cookies
* 值为```dict```

#### get_cookies
* 值为函数，表示自定义获取cookies的方法，返回值为```dict```