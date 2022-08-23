c++ quick development of web applications

This framework uses the MVC pattern

view directory html file template 

controller directory, controller files process url request method  （register for common/reghttpmethod.hpp ）

models directory, orm files at there ,These files are created by cli,database to files， Currently supports mysql database

How to:

begining config files 
1. config/cppcms.sql import to mysql
2. config/mysqlorm.conf setting mysql link info
3. config/server.conf setting your framework directory path
4. run clihttp
5. select m 
6. select cppcms database,input 1 and 2 this two tables,create orm files to models

next curl program 
1. create controller/testcurd.hpp file
2. register method to common/reghttpmethod.hpp

next view part，  all curd html template in cms directory,compile paths html->cpp->so
1. run clihttp
2. select v
3. select view files front number,create so file
4. check so file is ok,see module/view/cms directory

all pass steps

compile your program

compile command method in controller/testcurd.hpp

g++ vendor/httpserver/example/testfork.cpp vendor/httpserver/src/server.cpp vendor/httpserver/src/request.cpp vendor/httpserver/src/unicode.cpp  -std=c++20 -lboost_filesystem -lssl -lcrypto -ldl -lssl -lcrypto -ldl -lz -Ivendor/httpserver/include -I/usr/local/opt/openssl/include -L/usr/local/opt/openssl/lib  -lmysqlcppconn8 models/sms/News.cpp  -Imodels -I models/include  models/Moduleauth.cpp vendor/httpserver/src/Clientpeer.cpp vendor/httpserver/src/WebSocketparse.cpp -Iwebsockets vendor/httpserver/src/gzip.cpp vendor/httpserver/src/datetime.cpp vendor/httpserver/src/urlcode.cpp -Icontroller -Icommon vendor/httpserver/src/mysqlpool.cpp vendor/httpserver/src/httpparse.cpp vendor/httpserver/src/httpsocommonapi.cpp vendor/httpserver/src/threadlocalvariable.cpp vendor/httpserver/src/threadpool.cpp vendor/httpserver/src/qrcode.cpp -lgd -lpng -lz -ljpeg -lfreetype -lm -lqrencode vendor/httpserver/src/send_email.cpp vendor/httpserver/src/base64.cpp models/cms/User.cpp models/cms/Article.cpp

Add or delete according to your needs，this compile command for mac os  



