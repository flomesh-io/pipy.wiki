# PipyJS 编码规范

## 代码格式化

### 空格

适当利用空格来增加代码可读性。

* 在运算符前后增添空格，例如：`y = 1 + 2 * x`
* 逗号、冒号与之前内容紧靠，与其后内容之间以空格隔开，例如：`protocol: 'udp', timeout: 60, `
* 如果花括号与其所包含的内容在同一行上，那么花括号与其内容之间应以空格隔开。例如：`{ name: 'login', type: 'service' }`
* 方括号和圆括号与其所包含的内容之间无需使用空格，例如：`headers['content-type']` `['a', 'b', 'c']` `onStart(new Data)`
* 代码行内部一般不应出现连续多个空格，除非以增强可读性为目的而在行与行之间对齐某些内容时
* 代码行结尾不应留有多余空格
* 空行不应包含任何空格字符

### 空行

利用空行来显式分割代码块，类似文章段落，把意义相关联的代码行组合在一起。

特别的，针对一个包含全局变量定义、上下文变量定义、管道定义等多项定义的 Pipy 模块，每一项定义应该与其他定义之间以空行隔开。例如：

``` js
pipy()

.listen(8080)
.serveHTTP(new Message('hi!'))

.listen(8000)
.demuxHTTP().to($=>$
  .muxHTTP().to($=>$
    .connect('localhost:8080')
  )
)
```

### 缩进

代码应保持严谨的缩进，以体现代码块之间的嵌套关系。缩进以 “两个空格” 为单位，禁止使用 Tab 进行缩进。

### 行尾分隔符

保留参数列表以及对象属性列表中最后一项的行尾分隔符，例如：

``` js
foo(
  'hello',
  {
    name: 'user',
    type: 'service', // 保留逗号
  },
  (err) => console.log(err),
  true, // 保留逗号
)
```

### 引号

在可能的情况下，尽量选择使用单引号而避免使用双引号。

在对象属性列表里，如果属性名称为合法标识符，尽量避免使用引号，除非以可读性为目的而故意与该对象其他属性保持统一，例如：

``` js
{
  type: 'prefix',
  path: '/api/v1/user',
  host: 'example.com',
}

{
  'Host': 'example.com', // 本可以不用引号，但为了与下面一行保持统一
  'Accept-Encoding': 'gzip',
}
```

访问对象属性时，如果属性名称为合法标识符，则避免使用方括号，优先考虑使用圆点符号（.），例如：

``` js
config['services'] // Bad
config.service // Good
```

### 局部变量

PipyJS 不支持语句写法，所以不能像标准 JavaScript 那样通过花括号来定义局部范围，也不能通过 var 或者 let 来声明局部变量，但可以通过原地调用的匿名函数来定义局部范围，此时，该函数的参数就是该局部范围内的局部变量。比如：

``` js
pipy()

.pipeline()
.handleMessage(
  (msg) => (
    (
      foo = msg.head,
      bar = foo.headers,
    ) => (
      console.log(bar.host)
    )
  )()
)
```

采用这种写法时，每一个局部变量应独自占用一行，局部变量列表和函数体之间以一行 `) => (` 隔开。最后，将整个匿名函数嵌入在一个函数调用操作内，即 `(...)()`。

### pipy.solve()

通过 pipy.solve() 引入的文件严格来说并不是一个 Pipy 模块，因为 Pipy 模块特指那些求解后得到一个 Configuration 对象的表达式，只有 Configuration 对象才能提供描述一个模块所需要的定义（上下文变量定义和管道定义等），而 pipy.solve() 可以引入求解出任何类型结果的表达式，因此无法满足模块定义需求。提供 pipy.solve() 的目的是为了能把多个模块共享的数据和函数统一写在一个文件里，并且这个文件仅在被第一个模块 solve 时求解一次。

被 solve 的文件可以返回任意类型的值，所以，在仅需返回一个对象或者函数的场合，没有必要把它再包装在一个对象中返回。例如：

``` js
// Bad
({ config: JSON.decode(pipy.load('config.json')) })

// Good
JSON.decode(pipy.load('config.json'))
```

在需要返回多个对象或者函数的场合，有两个选择：

1. 如果多个对象和函数之间不存在显著关联，那么可以分成多个 js 文件来分别 solve
2. 如果多个对象和函数之间存在必要的关联，那么组合成一个对象返回

对于第二条，如果整个文件只有一个包含在一对花括号内的对象，那么整个对象应该再次用圆括号包围，以兼容各种标准 JavaScript 编辑器。

### 匿名子管道

匿名子管道通过调用 to() 来定义，此时，匿名子管道开头的函数参数定义 `$=>$` 应放置于 `to(` 之后，跟 to() 的调用位于同一行上，然后，子管道上的 filter 定义应该另起一行并且缩进。例如：

```
pipy()

.listen(8000)
.demuxHTTP().to($=>$
  .muxHTTP().to($=>$
    .connect('localhost:8080')
  )
)
```

### 代码框架

一个 Pipy 模块的主要组成部分包括：

* 全局变量声明和初始化（即最外层函数的参数）
* 仅本模块可见的上下文变量声明和初始化（即调用 pipy() 函数时作为函数入参而给定的上下文对象原型）
* 在本模块声明和初始化，并且对其他模块也可见的导出上下文变量（通过调用 export() 来定义）
* 在其他模块声明和初始化，并且导入到本模块的上下文变量（通过 import() 来定义）
* 管道定义（通过调用 listen(), task(), pipeline() 等来定义）

包含以上组成部分的代码框架如下：

``` js
((
  // Global variables
  foo = 'foo init value',
  bar = 'bar init value',

) => pipy({
  // Context variables
  _foo: '_foo init value',
  _bar: '_bar init value',
})

// Exported context variables
.export('my-namespace', {
  __exportedFoo: '__exportedFoo init value',
  __exportedBar: '__exportedBar init value',
})

// Imported context variables
.import({
  __importedFoo: 'foo-namespace',
  __importedBar: 'bar-namespace',
})

// Module default pipeline
.pipeline()
.dump()
.dummy()

// Other (named) pipelines
.pipeline('foo')
.dump()
.dummy()

)()
```

## 命名风格

变量（以及函数）名称应采用 “小写字母开头、后续各单词首字母大写” 的形式，名称里不应包含下划线（_）和美元符号（$）。名称里尽量不包含数字，除非数字具有明确意义，例如：用于 “HTTP/2” 里的数字 “2” 等。

Pipy 在标准 JavaScript 基础上引入了 “上下文变量” 的概念，其特点是：可见范围类似全局变量，但其值在不同 “上下文” 里不一样。这有点像 “线程局部存储” 里的变量：对于一个特定线程，它表现为全局变量，但每个线程看到的只是自己的实例，跟其他线程之间是完全隔离的。为了显著区分上下文变量，我们要求用下划线作为上下文变量名的前缀。同时，禁止普通变量采用以下划线起始的名称。

更进一步，Pipy 里的上下文变量可以通过 export/import 在多个模块之间共享，以此实现在不同模块之间传递信息。我们要求对这些 “被导出” 的上下文变量采用双下划线开头的名称。

