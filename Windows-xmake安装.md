先下载 xmake 
```
Invoke-Expression (Invoke-Webrequest 'https://xmake.io/psget.text' -UseBasicParsing).Content
```
直接下载程序安装也行
```
https://github.com/xmake-io/xmake/releases/download/v2.9.7/xmake-bundle-v2.9.7.win64.exe
```
下载v1.7.3, 1.8.0版后不用MySql客户端，自带mysql客户端
```
https://github.com/hggq/paozhu/releases/tag/v1.7.3
```
解压目录  
安装好MySql8 在MySql安装目录下把include和lib目录拷到项目根目录  
把include 改为mysql 然后创建一个include目录 把mysql目录拖进去，这个配置可以看xmake.lua里面提示为什么要这样。  

在根目录下运行
```
xmake f -m debug
xmake

```

然后会安装需要的包，需要可以访问github.com  

安装完成后会提示，需要拷贝asan文件

把clang_rt.asan_dynamic-x86_64.dll文件. 
拷到项目 
```
build/windows/x64/debug
```

去MySql安装目录bin 里面
拷
```
libcrypto-3-x64.dll
libssl-3-x64.dll
```
也拷贝到 build/windows/x64/debug

然后 在项目根目录
执行
```
build/windows/x64/debug/paozhu.exe
```
可以看到调试信息

打开浏览器
http://localhost




