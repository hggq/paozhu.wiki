Welcome to the cpphttp wiki!

cpphttp is quick development web application 


cpphttp framework includes httpsever httpclient ORM mudule.

How to begin
-------------------------------
first config cli tool

1. git clone https://github.com/hggq/cpphttp.git
2. cd cpphttp
3. compiler cli command tool 
4. mkdir tmp ,mkdir log directory
5. Configure project information,config/server.conf and config/mysqlorm.conf file,set to your server path info 
6. config/gcc.conf set your default compiler,This command compiles the template view and control file default compiler
6. Your must install mysql8.0.X and mysql-connector-c++-8.0.X,
   mac os: 

   brew install mysql 

   brew install mysql-connector-c++

   brew install boost (ubuntu sudo apt install libboost-all-dev)

   brew install asio ,asio version >1.21.x(on ubuntu https://launchpad.net/ubuntu/+source/asio download last)

   brew install openssl@3 (ubuntu sudo apt install openssl libssl-dev)

   (e.g use qr brew install gd qrencode,ubuntu sudo apt install  libgd-dev libqrencode-dev)   

5. g++ vendor/httpserver/cli/http_cli.cpp -o clihttp -std=c++20 -Ivendor/httpserver/include -lmysqlcppconn8

two compiler httpserver 
-------------------------------
1. config/server.conf and config/mysqlorm.conf config all right 
2. http url path map to c++ function on common/reghttpmethod.hpp file
3. control method files on controller directory
4. compiler httpserver program

   g++ vendor/httpserver/example/testfork.cpp vendor/httpserver/src/server.cpp vendor/httpserver/src/request.cpp vendor/httpserver/src/unicode.cpp  -std=c++20 -lboost_filesystem -lssl -lcrypto -ldl -lssl -lcrypto -ldl -lz -Ivendor/httpserver/include -I/usr/local/opt/openssl/include -L/usr/local/opt/openssl/lib  -lmysqlcppconn8 models/sms/News.cpp  -Imodels -I models/include  models/Moduleauth.cpp vendor/httpserver/src/Clientpeer.cpp vendor/httpserver/src/WebSocketparse.cpp -Iwebsockets vendor/httpserver/src/gzip.cpp vendor/httpserver/src/datetime.cpp vendor/httpserver/src/urlcode.cpp -Icontroller -Icommon vendor/httpserver/src/mysqlpool.cpp vendor/httpserver/src/httpparse.cpp vendor/httpserver/src/httpsocommonapi.cpp vendor/httpserver/src/threadlocalvariable.cpp vendor/httpserver/src/threadpool.cpp vendor/httpserver/src/qrcode.cpp -lgd -lpng -lz -ljpeg -lfreetype -lm -lqrencode vendor/httpserver/src/send_email.cpp vendor/httpserver/src/base64.cpp models/cms/User.cpp models/cms/Article.cpp

5. run ./a.out 
6. Open browser http://localhost:4444

Welcome to cpphttp framework to bring you joy and good work

Good luck！

See   [CRUD demo tutorial](https://github.com/hggq/cpphttp/wiki/c---web-freamework)  