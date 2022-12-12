# paozhu 框架view 视图入门

paozhu 做为 c++ web framework 框架 就是MVC 模式，现在就是说v 这个视图功能


# 1、视图说明

就是给浏览器显示的内容，其实就是html内容，脚本语言就是操作这个，那我们c++怎么操作呢，也是在html里面放c++ 代码，但是我们说把html代码编译成c++代码。常驻内存，这样速度也很快，几百个视图文件只要几M内存，一个公司项目也就是1000左右页面。估计不到10M内存，如果用脚本语言还要大量io读取文件。 paozhu  c++ web framework 直接编译为程序，不用io读取了，速度极快。

# 2、创建视图

我们在view目录

创建 login 目录 然后再创建一个login.html文件在login目录里面

view
- login
  - login.html


大概这样子

login.html 文件内容
--------

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <meta name="description" content="">
    <meta name="author" content="Mark Otto, Jacob Thornton, and Bootstrap contributors">
    <meta name="generator" content="Hugo 0.101.0">
    <title>Content Management System</title>

    <link href="/assets/dist/css/bootstrap.min.css" rel="stylesheet">
  </head>
  <body class="text-center">
    <%c include_sub("home/header",obj); %>
    <div class="container text-center">
      <div class="row">
        <div class="col-3"></div>  
        <div class="col-6">
          <h2 id="horizontal-form">CMS Admin </h2>
          <form action="/cms/loginpost" method="post">
            <div class="row mb-3">
              <label for="username" class="col-sm-2 col-form-label">Username</label>
              <div class="col-sm-10">
                <input type="text" class="form-control" id="username" name="username" value="admin">
              </div>
            </div>
            <div class="row mb-3">
              <label for="password" class="col-sm-2 col-form-label">Password</label>
              <div class="col-sm-10">
                <input type="password" class="form-control" id="password" name="password" value="123456">
              </div>
            </div>

            <button type="submit" class="btn btn-primary">Sign in</button>
          </form>
      
        </div>
 
      </div>
    </div>

  </body>
  </html>


```

include_sub("home/header",obj); 

说明还包括一个字页面，我们再在view创建一个字页面目录home 

view
- home
  - header.html
- login
  - login.html


大概这样子

header.html 内容其实就是网页头部信息
--------------------

```html

<style>
  ul {
      list-style-type: none;
      margin: 0;
      padding: 0;
      overflow: hidden;
      background-color: #333;
  }
  
  li {
      float: left;
      border-right:1px solid #bbb;
  }
  
  li:last-child {
      border-right: none;
  }
  
  li a {
      display: block;
      color: white;
      text-align: center;
      padding: 14px 16px;
      text-decoration: none;
  }
  
  li a:hover:not(.active) {
      background-color: #111;
  }
  
  .active {
      background-color: #4CAF50;
  }
  </style>
<ul>
  <li><a class="active" href="/">主页</a></li>
  <li><a href="#news">新闻</a></li>
  <li><a href="#contact">联系</a></li>
  <li style="float:right"><a href="#about">关于</a></li>
</ul>

<h3>子页面页面include_sub("home/header")导航测试 |<%c echo<<vinfo.get["aa"].to_string(); %>| </h3>
     
 
```


echo<<vinfo.get["aa"].to_string();

这个就是 视图标签 c++ 代码用<%c包括起来

echo 是缓冲区，就是跟外面html一起拼起来

变成c++代码

是这样子

echo<<"导航测试 |";

echo<<vinfo.get["aa"].to_string();

echo<<"| < /h3 >";


具体可以看viewsrc/view/home/header.cpp代码。


# 3、 编译视图到cpp文件

```c++

./bin/paozhu_cli
./bin/paozhu_cli  model ｜ view | viewtocpp | control   
 🎉 Welcome to use cli to manage your MVC files。
(m)model (v)view (f)viewtocpp or (c)control,x or q to exit[input m|v|f|c|]:f
 🍄 current path: /Users/hzq/paozhu
1 [+] view/home/header.html 	 time: 2022-12-12 13:1:41
2 [+] view/login/login.html 	 time: 2022-12-12 13:1:26
 please input number to parse to cpp file.
 a update all , example: 1 3 4 5 enter key, q or x to exit,r reload 
 input number:a

```

在网站根目录下运行

./bin/paozhu_cli

选择f 生成文件，选择v生成so动态库文件

我们先用f,直接跟框架一起编译的方法。


然后选择a,所有修改或新建的视图文件都转化为cpp文件

文件保存在 viewsrc目录

viewsrc
- view
  - login
    - login.cpp
  - home
    - header.cpp

- include
  - viewsrc.h
  - regviewmethod.hpp


大概这样

我们两个 login.html header.html已经转为cpp文件

include 目录里面两个文件

viewsrc.h 是所有视图文件函数的定义，以后可能会分开，一个视图文件对一个头文件。

regviewmethod.hpp 是视图注册函数，框架调用这个注册到框架

viewsrc.h 文件内容
----------------

```c++

#ifndef __HTTP_VIEWSRC_ALL_METHOD_H
#define __HTTP_VIEWSRC_ALL_METHOD_H

#if defined(_MSC_VER) && (_MSC_VER >= 1200)
#pragma once
#endif // defined(_MSC_VER) && (_MSC_VER >= 1200)

#include<string>
#include<map>
#include<functional>
#include "request.h"
#include "viewso_param.h"

namespace http { 
namespace view { 

namespace home{ 

	std::string header(const struct view_param &vinfo,http::OBJ_VALUE &obj);
}

namespace login{ 

	std::string login(const struct view_param &vinfo,http::OBJ_VALUE &obj);
}


}

}
#endif

```

可以看到视图都放在命名空间里面，这样，一个目录里面和其它目录里面视图文件重名也没有冲突。


regviewmethod.hpp 注册函数文件
--------------------------

```c++

#ifndef __HTTP_REG_VIEW_METHOD_HPP
#define __HTTP_REG_VIEW_METHOD_HPP

#if defined(_MSC_VER) && (_MSC_VER >= 1200)
#pragma once
#endif // defined(_MSC_VER) && (_MSC_VER >= 1200)

#include<string>
#include<map>
#include<functional>
#include "request.h"
#include "viewso_param.h"
#include "viewmethold_reg.h"
#include "viewsrc.h"

namespace http
{
  void _initview_method_regto(VIEW_REG  &_viewmetholdreg)
  {
            	 //create time: Mon, 12 Dec 2022 05:01:53 GMT

	_viewmetholdreg.emplace("home/header",http::view::home::header);
	_viewmetholdreg.emplace("login/login",http::view::login::login);

	} 
}
#endif

```

两个函数注册到回调函数上，就是一个视图文件是一个函数

目录名和文件名 组成一个注册点

login/login 是一个注册点

控制器 peer->view("login/login"); 调用方法


# 3、 视图测试

我们创建完视图，现在测试一下


我安照hello world入门那章 

controller 目录创建include src文件 就是.h .cpp文件

controller

- src
  - testview.cpp
- include
  - testview.h


大概这样子

testview.h
------------------

```c++
#pragma once
#include <chrono>
#include <thread>
#include "httppeer.h"

namespace http
{

      std::string testloginview(std::shared_ptr<httppeer> peer);
}
```

testview.cpp
-----------------

```c++
#include <chrono>
#include <thread>
#include "httppeer.h"
#include "testview.h"
namespace http
{

      std::string testloginview(std::shared_ptr<httppeer> peer)
      {
            httppeer &client = peer->getpeer();
            client << " 视图测试 ";
            // client << client.gethosturl();
            // client<<"<p><a href=\""<<client.gethosturl()<<"/showcookie\">show</a></p>";

            peer->view("login/login");
            return "";
      }

}

```

内容也是比较简单
就是一个 peer->view("login/login"); 调用视图

别忘了，我们要做一个urlpath映射挂载

我们编辑挂载文件

common/reghttpmethod.hpp
--------------------------

```c++

#ifndef __HTTP_REGHTTPMETHOD_HPP
#define __HTTP_REGHTTPMETHOD_HPP

#if defined(_MSC_VER) && (_MSC_VER >= 1200)
#pragma once
#endif // defined(_MSC_VER) && (_MSC_VER >= 1200)

#include "httppeer.h"

#include "testview.h"

namespace http
{
  void _inithttpmethodregto(std::map<std::string, regmethold_t> &methodcallback)
  {
    struct regmethold_t temp;
    temp.pre = nullptr;

    temp.regfun = testloginview;
    methodcallback.emplace("testview", temp); 


  }

}
#endif

````

记得包含文件
#include "testview.h"

把 testview 映射到 testloginview 上，两个名字可以不一样。

就是http://localhost/testview 可以访问我们的testloginview函数

# 4、编译

一切准备就绪了，我们开始编译

回到项目根目录进入build目录

cmake ..

make

然后在回到根目录，或打开新的命令窗口

执行 

./bin/paozhu


用浏览器打开

http://localhost/testview 

可以看到视图内容了


