Welcome to the paozhu c++ web framework wiki!

cpphttp is quick development web application 


cpphttp framework includes httpsever httpclient ORM mudule.

How to begin
-------------------------------
first config cli tool

1. git clone https://github.com/hggq/paozhu.git
2. cd paozhu
3. compiler cli command tool 
4. mkdir tmp ,mkdir log directory
5. Configure project information,config/server.conf and config/mysqlorm.conf file,set to your server path info 

   mac os: 

   brew install mysql 

   brew install mysql-connector-c++

   brew install boost (ubuntu sudo apt install libboost-all-dev)

   brew install asio ,asio version >1.21.x(on ubuntu https://launchpad.net/ubuntu/+source/asio download last)

   brew install openssl@3 (ubuntu sudo apt install openssl libssl-dev)

   (e.g use qr brew install gd qrencode,ubuntu sudo apt install  libgd-dev libqrencode-dev)   

6 mkdir build ,cd build, cmake .. ,make
two compiler httpserver 
-------------------------------
1. config/server.conf and config/mysqlorm.conf config all right 
2. http url path map to c++ function on common/reghttpmethod.hpp file
3. control method files on controller directory
4. compiler httpserver program
5. run ./bin/paozhu

6. Open browser http://localhost

Welcome to cpphttp framework to bring you joy and good work

Good luck！

See   [CRUD demo tutorial](https://github.com/hggq/paozhu/wiki/c---web-freamework)  