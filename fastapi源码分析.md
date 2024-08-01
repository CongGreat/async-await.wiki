### WEB 框架的核心组成

- 需要区分 web 框架和 web 框架服务器，比如 fastAPI 和 uvicorn, tornado.web和 tornado.httpserver
- web框架核心工作就是: 构建路由，查找路由，运行路由函数(以及钩子)，生产响应内容
- 包含结果: HTTServer 包含 Application，Application 包含Router，Router包含 Route

```mermaid
flowchart LR
  subgraph HTTPServer
      subgraph on_startup
    end
    subgraph Application

      subgraph middleware_n_pre
      end
        subgraph Router
        subgraph Routes
        end
        end
        subgraph middleware_n_post
      end
      middleware_n_pre --> Router
      Router --> middleware_n_post
    end
    subgraph on_shutdown
    end
       on_startup --> Application
       Application --> on_shutdown
       style on_startup fill:#dcffee
       style on_shutdown fill:#dcffee
  end
```

### web 框架模型鸟瞰

| 要点                                          | FastAPI                                                                   | tornado                                                        | Gin                                                        |
| ------------------------------------------- | ------------------------------------------------------------------------- | -------------------------------------------------------------- | ---------------------------------------------------------- |
| 路由容器                                        | FastAPI.routes:List[APIRoute]                                             | Application.default_router:List[Rule]                          | Engine.trees                                               |
| 路由查找接口                                      | APIRoute.matches                                                          | Matcher.match                                                  | Treeroot.getValue                                          |
| 路由函数形式                                      | 任意(由参数注解来进行参数注入)                                                          | `def get(request)`                                             | `func(c *gin.Context)`                                     |
| TCP 连接处理                                    | IO 多路复用                                                                   | IO 多路复用                                                        | IO 多路复用                                                    |
| HTTP1.1协议处理                                 | h11                                                                       | http1connection                                                | net/http<br />server.conn                                  |
| 处理流程                                        | 读取请求行和请求头，<br />路由查找，<br />读取 body，<br />查找路由函数以及执行，<br />生成响应            | 读取请求行和请求头，<br />路由查找，<br />读取 body，<br />查找路由函数以及执行，<br />生成响应 | 读取请求行和请求头<br /><br />设置 body 读取器<br />查找路由函数以及执行<br />生产响应 |
| 框架处理钩子<br />初始化钩子<br />请求前处理钩子<br />请求后处理钩子 | on_startup/on_shutdown<br />dependencies/middlerware<br />background_task | prepare<br />on_finish                                         | middleware(路由函数一致)                                         |

### FastAPI 模块鸟瞰

```mermaid
flowchart LR
    A((Fastapi)) --> B(路由) & C(Request) & D(Response) & E(钩子) & K(其他)
    B --> F(添加和管理路由) & G(路由组) & H(查找路由) & I(运行路由函数)
    C -->C1(URL) & C2(Header) & C3(Body)
    D -->D1(http_status) & D2(content)
    E -->E1(框架启动和关闭钩子) & E2(每个请求前后钩子) & E3(其他钩子)
    K -->K1(并发) & K2(utils) & K3(uvicorn)
```

### FastAPI代码目录结构

![FastAPI 目录结构](/Users/linsg/Documents/word_data/源码分析/FastAPI目录结构.png)

![FastAPI 代码行数](/Users/linsg/Documents/word_data/源码分析/FastAPI 代码行数.png)

### ASGI和日志

- 想深入理解FastAPI，就需要了解一下 ASGI 协议，下面是 ASGI 协议实现的关键数据类型
  
  ```python
  # starlette.types
  import typing
  
  Scope = typing.MutableMapping[str, typing.Any]
  Message = typing.MutableMapping[str, typing.Any]
  
  Receive = typing.Callable[[], typing.Awaitable[Message]]
  Send = typing.Callable[[Message], typing.Awaitable[None]]
  
  ASGIApp = typing.Callable[[Scope, Receive, Send], typing.Awaitable[None]]
  ```

- 通过配置日志来观察框架和三方库的运行情况(适合所有使用 logging 的库/包)
  
  - [将fastapi框架日志写入文件](http://wiki.al.com/pages/viewpage.action?pageId=117251847)

### Router

#### 如何添加和组织路由

> 路由组织就是一个路由函数列表，先来先得

```python
class Router:
  def __init__(*, prefix="prefix"):
        self.routes = []
    self.prefix=prefix

  # 单路由
  def add_api_route(self,path, endpoint):
    self.routes.append(Route(path, endpoint))

  #路由组
  def include_router(self, router):
    for route in router.routes:
      self.add_api_route(self.prefix+route.path,route.endpoint)

  async def __call__(self, scope,receive,send):
    for route in self.routes:
      match, children_scope = route.matches(scope)
      if match == Match.FULL:
        scope.update(children_scope)
        await route.handle(scope, receive,send)
        return
      # 省略了部分匹配的情况,部分匹配是指，URL匹配但method不匹配，返回405
      # URL 找不到,返回404
     await self.default(scope, receive,send)
```

- 单路由
- 路由组

#### 如何查找路由

- HTTP 方法匹配
- 静态路由匹配
- 动态路由匹配

#### 如何运行路由函数

### Request

#### Request 的构成

#### Request 的生命周期

### Response

#### Response 的构成

#### Response 的生命周期

#### Response 类与 JSON 是如何转化的

### 框架钩子

#### Django/Flask/Torando/FastAPI 框架钩子对比

#### 全局初始化钩子- on_startup

#### 全局结束钩子-on_shutdown

#### 每个请求开始前钩子-MiddleWare/depend

#### 每个请求结束后钩子-MiddleWare/background/depend

### 其他

#### concurrentcy

#### utils

#### json_encoder

#### 简易版的 FastAPI_core

#### uvicorn

#### socket

#### HTTP 协议解析

#### 优雅重启

#### uvicorn 运行 FastAPI_core

### 参考资料

#### [FastAPI 源码阅读系列-Gascognya](https://www.jianshu.com/p/3a8675ee2285)

#### [FastAPI文档 (tiangolo.com)](https://fastapi.tiangolo.com/)

#### [Introduction — ASGI 3.0 documentation](https://asgi.readthedocs.io/en/latest/introduction.html)

#### [Python ASGI协议文档中文翻译（一） - 知乎 (zhihu.com)](https://zhuanlan.zhihu.com/p/385838919)

#### [Python ASGI协议文档中文翻译（二） - 知乎 (zhihu.com)](https://zhuanlan.zhihu.com/p/386518410)

#### [typing — Support for type hints — Python 3.8.14 documentation](https://docs.python.org/3.8/library/typing.html?hint#module-typing)

#### [手把手带你写一个 Web 框架 (geekbang.org)](https://time.geekbang.org/column/intro/100090601)

#### [将fastapi框架日志写入文件](http://wiki.al.com/pages/viewpage.action?pageId=117251847)

#### [fastapi源码解析](https://www.jianshu.com/c/41c0359b1863)

##### [协程是如何实现的](https://mp.weixin.qq.com/s?__biz=MzUyOTk2MTcwNg==&mid=2247495975&idx=1&sn=759954903224068cbb58ee6886b774d8&chksm=fa5bb6a2cd2c3fb40b62ccb0c2b377eac4db3f0817114ac54f808b7b8a2481fea421db96ce99&mpshare=1&scene=1&srcid=0517sIhTa3NIhJrz6aNYvTCv&sharer_sharetime=1652781772852&sharer_shareid=a799a88f437dc3bb5f4b42869b3b08e8&version=4.1.22.90918&platform=mac&nwr_flag=1#wechat_redirect)