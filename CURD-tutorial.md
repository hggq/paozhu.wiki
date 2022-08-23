c++ quick development of web applications

This framework uses the MVC pattern

The view directory stores the html template

The controller directory, controller files process url request method  （register for common/reghttpmethod.hpp ）

The models directory, orm files at there ,These files are created by cli,database to files， Currently supports mysql database

How to:

begining config files 
1. config/cppcms.sql import to mysql
2. config/mysqlorm.conf setting mysql link info
3. config/server.conf setting your framework directory path
4. run clihttp
5. select m 
6. select cppcms database,input 1 and 2 this two tables,create orm files to models

next CURD program 
1. create controller/testcurd.hpp file
2. register method to common/reghttpmethod.hpp

next view part，  all curd html template in cms directory,compile paths html->cpp->so
1. run clihttp
2. select v
3. select view files front number,create so file
4. check so file is ok,see module/view/cms directory

all pass steps

compile your program

The compile command method is in controller/testcurd.hpp

g++ vendor/httpserver/example/testfork.cpp vendor/httpserver/src/server.cpp vendor/httpserver/src/request.cpp vendor/httpserver/src/unicode.cpp  -std=c++20 -lboost_filesystem -lssl -lcrypto -ldl -lssl -lcrypto -ldl -lz -Ivendor/httpserver/include -I/usr/local/opt/openssl/include -L/usr/local/opt/openssl/lib  -lmysqlcppconn8 models/sms/News.cpp  -Imodels -I models/include  models/Moduleauth.cpp vendor/httpserver/src/Clientpeer.cpp vendor/httpserver/src/WebSocketparse.cpp -Iwebsockets vendor/httpserver/src/gzip.cpp vendor/httpserver/src/datetime.cpp vendor/httpserver/src/urlcode.cpp -Icontroller -Icommon vendor/httpserver/src/mysqlpool.cpp vendor/httpserver/src/httpparse.cpp vendor/httpserver/src/httpsocommonapi.cpp vendor/httpserver/src/threadlocalvariable.cpp vendor/httpserver/src/threadpool.cpp vendor/httpserver/src/qrcode.cpp -lgd -lpng -lz -ljpeg -lfreetype -lm -lqrencode vendor/httpserver/src/send_email.cpp vendor/httpserver/src/base64.cpp models/cms/User.cpp models/cms/Article.cpp

Add or delete according to your needs，this compile command for mac os  



controller/testcurd.hpp source
-------------------------------

```c++
#include "orm.h"
#include <chrono>
#include <thread>

namespace http {

std::string articlelogin(clientpeer& client){
   //step1  show login page 
   viewshow("login/login"); 
   return "";
}
std::string articleloginpost(clientpeer& client){
   //step2 
   //get login/login post field
   std::string username=client.header->post["username"].to_string();
   std::string password=client.header->post["password"].to_string();

   auto users=orm::cms::User();
   std::string md5string;
   MD5 md5obj;
   try{
      md5string=md5obj.encode(password);
      users.where("name=",username).whereAnd("password=",md5string).limit(1).fetch();
      //view orm create sql
      //client<<"<p>"<<users.sqlstring<<"</p>";
      if(users.getUserid()>0){
            //save session,other page get  int userid= client.session["userid"].to_int();
            client.session["userid"]=users.getUserid();
            client.save_session();
            client.goto_url("/cms/list");
            return "";
      }else{
            client.goto_url("/cms/login");
            return "";
      }
    } catch (std::exception& e) {
            client<<"<p>"<<e.what()<<"</p>";
            return "";
    }

   return "";
}
std::string articlelist(clientpeer& client){
   //step3 content list 
   int userid= client.session["userid"].to_int();
   if(userid==0){
        // client.goto_url("/cms/login");
        client.vobj["msg"]="<a href=\"/cms/login\">Please login </a>";
   }

   auto articles=orm::cms::Article();

   int page=client.header->get["page"].to_int();
      if(page<0){
         page=0;
      }
   page=page*20;
   articles.where("isopen=1").order(" aid desc ").limit(page,20).fetch();
   //也可以直接返回OBJ_VALUE 对象; 不过正常业务会要处理下结果集
   //You can also return the OBJ_VALUE object directly; but normal business process will need to process the result set
    client.vobj["list"].set_array();
    if(articles.size()>0){
         for(auto &bb:articles){
            
            OBJ_ARRAY item;
            item["aid"]= bb.aid;
            item["title"]= bb.title;
            item["createtime"]= bb.createtime;
            item["summary"]= bb.summary;
            // client<<"<p><a href=\"/cms/show?id="<<bb.aid<<"\">"<<bb.title<<"</a>  "<<bb.createtime<<" </p>";
            client.vobj["list"].push(std::move(item)); 
       }

    }
   
   viewshow("cms/list"); 
   return "";
} 
std::string articleshow(clientpeer& client){
   //step4
   auto articles=orm::cms::Article();
   int aid=client.header->get["id"].to_int();

   articles.where("isopen=1").where(" aid=",aid).limit(1).fetch();

   client.vobj["title"]= articles.getTitle();
   client.vobj["content"]= articles.getContent();

   viewshow("cms/show"); 
   return "";
} 
std::string articleedit(clientpeer& client){
   //same the show content
   auto articles=orm::cms::Article();
   int aid=client.header->get["id"].to_int();

   articles.where("isopen=1").where(" aid=",aid).limit(1).fetch();

   client.vobj["title"]= articles.getTitle();
   client.vobj["content"]=client.htmlchars_encode(articles.getRefContent());
   client.vobj["aid"]= articles.getAid();
   viewshow("cms/edit"); 
   return "";
} 

std::string articleeditpost(clientpeer& client){

    std::string title   =  client.header->post["title"].to_string();
    std::string content =  client.header->post["content"].to_string();
    unsigned int aid = client.header->post["aid"].to_int();
   
    auto articles=orm::cms::Article();
     // articles.where("isopen=1").where(" aid=",aid).limit(1).fetch(); 
     // articles.data.aid=aid;
     // articles.data.title=title;
      //articles.setAid(aid);
      articles.setTitle(title);
      //articles.setTitle("直接标题");
      articles.setContent(content);

      articles.where(" aid=",aid);
      int effectnum=0;
     try{
          effectnum = articles.update("title,content");
     } catch (std::exception& e) {
            client<<"<p>"<<articles.sqlstring<<"</p>";
            client<<"<p>"<<e.what()<<"</p>";
            return "";
     }
     if(effectnum>0){

            client.goto_url("/cms/list",3,"内容已经更新");
            return "";
      }else{
            client.goto_url("/cms/list",3,"更新出错(error)");
            return "";
      }

   return "";
}


std::string articleadd(clientpeer& client){

   viewshow("cms/add"); 
   return "";
} 
std::string articleaddpost(clientpeer& client){

   std::string title  =client.header->post["title"].to_string();
   std::string content=client.header->post["content"].to_string();
   unsigned int aid=0;
   
    auto articles=orm::cms::Article();
 
     // articles.data.aid=aid;
     // articles.data.title=title;
      //articles.setAid(aid);
      articles.setIsopen(1);
      articles.setCreatetime(date("%Y-%m-%d %X"));//Y-m-d H:i:s
      articles.setAddtime(timeid());               //unix timestamp
      articles.setAddip(client.get_remoteip());    //client ip
      articles.setTitle(title);
      //articles.setTitle("直接标题");                
      articles.setContent(content);

      int effectnum=0;
     try{
          effectnum = articles.save();
          aid =  articles.getAid();
          client<<"<p>新(new)id "<<aid<<" 或 新(new)id "<<effectnum<<"</p>";
     } catch (std::exception& e) {
            client<<"<p>"<<articles.sqlstring<<"</p>";
            client<<"<p>"<<e.what()<<"</p>";
            return "";
     }
     if(effectnum>0){

            client.goto_url("/cms/list",3,"内容已经添加");
            return "";
      }else{
            client.goto_url("/cms/list",3,"添加出错(error)");
            return "";
      }


   return "";
} 
std::string articledelete(clientpeer& client){

    unsigned int aid=client.header->get["id"].to_int();
   
     auto articles=orm::cms::Article();
     //  可以先查询是否存在或有权限之类
     //articles.where("isopen=1").where(" aid=",aid).limit(1).fetch(); 
    
     int effectnum=0;
     try{
          effectnum = articles.remove(aid);
     } catch (std::exception& e) {
            client<<"<p>"<<articles.sqlstring<<"</p>";
            client<<"<p>"<<e.what()<<"</p>";
            return "";
     }
     if(effectnum>0){

            client.goto_url("/cms/list",3,"内容已经删除");
            return "";
      }else{
            client.goto_url("/cms/list",3,"删除出错(error)");
            return "";
      }

   return "";
} 
}
```