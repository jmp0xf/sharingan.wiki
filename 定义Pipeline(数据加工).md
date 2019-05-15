定义Pipeline
==

定义一个继承自```sharingan.pipelines.FragmentPipeline```的```Pipeline```
<br>
像这样
```python
from sharingan.pipelines import FragmentPipeline

class TestPipeline(FragmentItem):

    def <receiver_fragment1_query_string>(fragment1_query_string, fragment2_query_string, ...)
        .
        .
        .

    def <receiver_fragment2_query_string>(fragment1_query_string, fragment2_query_string, ...)
        .
        .
        .

    .
    .
    .
```

在```Pipeline```中可定义数据加工的方法，方法返回的值为输出，方法名表示存储输出结果的接收字段，传入参数名表示此字段需要的数据原料(Fragment)是哪些字段。

### 原理说明
* 按输入规格打包参数，保留相应的结构和层次信息
* 对打包好的参数一一应用加工方法，得到新的数据值而结构层次信息不变
* 将得到的带有结构层次信息的数据填充到接收字段中去

## Query String
输出字段和输入字段都使用Query String进行描述。每个Query String都直接对应一个```Item```中的字段。
使用类似Django中[Lookups that span relationships](https://docs.djangoproject.com/en/1.10/topics/db/queries/#lookups-that-span-relationships)的方式，用双下划线"\_\_"表示层级切分，因此**```FragmentItem```的字段名称中不能有双下划线"\_\_"，同时不能以下划线"_"开头或结尾。**
<br>

例如若根```Item```下```a```字段中的子```Item```中有字段```b```，则```a__b```作为输入时可用以访问此```b```字段，作为输出时表示将结果存储至此```b```字段，若根```Item```下无此字段，则动态创建，必要时自动创建相应的子```Item```，以此类推。

### 粒度说明
使用Query String描述的输入传参具体在使用时得到的值根据情况有变化。
* **第一个输入字段将作为接收数据结构的基准参照**，也就是说，每个处理方法中第一个输入拿到的一定是基于最小粒度原则迭代的数值
* 若输入字段与基准路径层次一致，则其拿到的值同样是按最小粒度迭代
* 若输入字段为基准路径父路径，则其拿到的值按基准结构父路径的不同进行分化，同样为最小粒度迭代
* 若基准路径为输入字段父路径或输入字段与基准路径有分歧，则其拿到的值为俩路径相异部分用```list```表示嵌套的结构数据

### 通配符
可以在某Query String最后再加上一份双下划线"\_\_"，意为"\_\_*"通配符（省略"*"是因为变量名不能有"*"），表示在最后一个字段粒度的基础上，再前进一个```Item```的粒度。
<br>

使用场景为在子字段中有元素为若干个```Item```的```list```的情况进行```Item```粒度的迭代。比如说使用```a```拿到的值为```Item```的```list```，而```a__b```表示在字段```b```上迭代，拿到的值为```b```字段的值。此时若```a```字段下的```Item```有大量或全部字段需要被在加工方法中被使用，直接的方式是将这些字段一一写入到输入中去，而更简单的方式是使用通配符直接以```Item```粒度取值，即```a__```。

### 数据接收
* 接收层次和输入层次一致，则在基准层次中的某字段中填充返回数据
* 接收层次少于输入层次，则先由左至右进行字段名匹配，然后由右向左进行层次匹配，同时返回数据进行相应的数据平坦化，以符合接收字段层次的要求
* 接收层次多于输入层次为非法操作

### DropItem
如果处理方法中抛出```scrapy.exceptions.DropItem```，则只要装配出的```Item```直接包含此字段，则该```Item```将被抛弃。

### DropFragment
如果处理方法中抛出```sharingan.exceptions.DropFragment```，则表示抛弃此次的处理，减少此字段的装配数量。

## 常见使用模式
### Refine
```python
def a(self, a):
    # do sth on a
    return a
```

```python
def a__b__c(self, a__b__c):
    # do sth on a__b__c
    return a__b__c
```

### Mirror
```python
def a__e__f(self, a__c__d):
    return a__c__d
```

### Squeeze
```python
def a__d(self, a__b__c__d):
    return a__b__c__d
```

```python
def c__d(self, a__b__c__d):
    return a__b__c__d
```

### Intersect
```python
def e__b(self, a__b):
    return a__b

def e__d(self, c__d):
    return c__d
```

### Merge
```python
def c(self, a, b):
    return a + b
```

### Split
```python
def a__b(self, a__b):
    yield a__b
    if <condition>:
        yield <new_value>
```