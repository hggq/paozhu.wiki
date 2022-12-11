# paozhu 框架hello world

主要是演示输出流程，熟悉框架架构

如果正确编译安装后我们要手动创建一个控制文件

# 1、到controller目录

include 创建 h头文件
src 创建 cpp文件

controller
   - include
      -  testhello.h
   - src
      -  testhello.cpp
        
大概这样子
         
testhello.h 文件内容
-----------------------
```c++
#pragma once
#include <chrono>
#include <thread>
#include "httppeer.h"

namespace http
{
    std::string testhello(std::shared_ptr<httppeer> peer);
}
```

#include "httppeer.h" 引入链接智能指针。

在http命名空间

testhello 是我们建一个函数，等会要注册到接入点。

返回值有用，以后高级应用讲到，现在先返回空。

定义完头文件。

testhello.cpp
-----------------

```c++
#include <chrono>
#include <thread>
#include "httppeer.h"
#include "testhello.h"
namespace http
{

      std::string testhello(std::shared_ptr<httppeer> peer)
      {
            httppeer &client = peer->getpeer();
            client << " Hello world! 🧨 Paozhu c++ web framework ";
            
            return "";
      }

}
```

头部我们引入 testhello.h 文件

然后还是在http空间

std::string testhello(std::shared_ptr<httppeer> peer)
函数实现。

httppeer &client = peer->getpeer();
语句是取得原始指针，用来重载用

client << " Hello world! 🧨 Paozhu c++ web framework ";

是重载输出，数据会存在client.output变量
跟直接

client.output=" Hello world! 🧨 Paozhu c++ web framework ";

peer->output=" Hello world! 🧨 Paozhu c++ web framework ";


一样。

最后返回空字符，函数结束，返回其它内容，高级应用会讲到。

这样我们创建完helloworld输出了

最后一步是注册到输出数组函数里面

这个函数是 url访问时候调用我们刚才建立的testhello函数。

# 2.注册函数

我们到common目录，没有pre结尾那个，因为不用验证、没有权限，我们这个helloworld任何人都可以用浏览器看的。

打开reghttpmethod.hpp 文件

```c++
#ifndef __HTTP_REGHTTPMETHOD_HPP
#define __HTTP_REGHTTPMETHOD_HPP

#if defined(_MSC_VER) && (_MSC_VER >= 1200)
#pragma once
#endif // defined(_MSC_VER) && (_MSC_VER >= 1200)

#include "httppeer.h"
#include "testhello.h"
namespace http
{
  void _inithttpmethodregto(std::map<std::string, regmethold_t> &methodcallback)
  {
    struct regmethold_t temp;
    temp.pre = nullptr;
    temp.regfun = testhello;
    methodcallback.emplace("hello", temp);
   }
}
#endif
```


_inithttpmethodregto 是框架运行时候调用这个函数，
然后url映射到注册函数执行。


regmethold_t 是一个结构体

struct regmethold_t
{
   pre;
   regfun;
}

两个成员都是回调变量

pre表示执行regfun之前会执行，我们只输出hello world，所以 pre 设置为空

temp.pre = nullptr;

temp.regfun = testhello;

regfun就是挂载刚才我们定义的函数 testhello

testhello，要和control里面文件的函数对得上。


methodcallback.emplace("hello", temp);

注册到回调变量上，"hello" 表示urlpath，

就是http://www.xxx.com/hello

回调到我们testhello函数。


现在所有工作准备完毕。

# 3、执行
开始编译了
在项目目录build里面

因为我们不用动态库，直接跟框架一起编译。

在build目录执行cmake ..
重新加载 testhello.h 和testhello.cpp文件。

如果不重新加载，编译会出错，找到不到testhello.cpp实现文件，但是testhello.h 是自动加上的

执行

cmake ..

后再重新

make

完成后

cd .. 

退回 根目录

sudo ./bin/paozhu

运行整个框架程序，linux 没有管理权限是用不了80端口

mac os 没有问题，当然，如果没有其它程序占用80 443端口
 
运行是成功的。如果要改端口 要在conf/server.conf
中修改，重新运行程序就可以了。
 
打开浏览器
http://localhost/hello
 
如果没有问题应该可以看到
testhello.cpp
里面的内容了
 

如果想测试https需要虚拟一个域名
框架提供一个www.869869.com
ssl 文件在conf目录，
如果你有正式域名，也有ssl文件
安照www.xxx.com.crt方式存放。

vi 编辑/etc/hosts
文件

加一行 指向本地

127.0.0.1 www.869869.com

退出。

然后浏览器打开
https://www.869869.com/hello
也可以看到
testhello.cpp
里面的内容了
 
 
