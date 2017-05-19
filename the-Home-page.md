### 技术存档

* Android开发之在Windows上Protocol Buffer的接入 (http://www.jianshu.com/p/47cd56f5e915)
  > protocol Buffer  git 地址(https://github.com/google/protobuf)
  > 网上安装地址：(http://www.aboutyun.com/thread-8212-1-1.html)


  安装说明

  1. 安装maven 下载后解压 ，配置 maven环境变量 maven 下载地址(http://maven.apache.org/download.cgi)
    cmd 执行 mvn --version 检测
  2. git clone protocol 源码  
  3. 下载编译好的protoc.exe 压缩包(可自行通过源码编译c++代码)，配置protoc环境变量。下载地址(https://github.com/google/protobuf/releases)  
  cmd 执行protoc --version 检测
  4. 将prococ.ext拷贝到 protocol源码中的src目录下
  5. 执行 mvn text， mvn install
  6. 进入相关java/python/javanano/php 目录 执行 mvn package
     在target 打出 The .jar will be placed in the "target" directory

     执行 protoc -I=D:\ --javanano_out=E:\ D:\message.proto 可将proto生产java文件

* 简书博客地址 (http://www.jianshu.com/)
* java类搜索地址 (http://www.javased.com/?action=example-search)
* 加快apk的构建速度，如何把编译时间从130秒降到17秒 (http://www.jianshu.com/p/53923d8f241c)
* git reset revert 回退回滚取消提交返回上一版本  区别 (http://yijiebuyi.com/blog/8f985d539566d0bf3b804df6be4e0c90.html)
*


###### 技术支持：

* [marked.js](https://github.com/chjj/marked) by [Christopher Jeffrey (JJ)](https://github.com/chjj) 这是一个很不错的 Markdown 转化 Html 的工具，JavaScript 书写， Node.js 和本地都可以使用.
* [highlight.js](https://github.com/isagalaev/highlight.js) by [Ivan Sagalaev](https://github.com/isagalaev) 一个真心好用的代码高亮工具，支持 118 种代码高亮。爽得一塌糊涂，记得去他的官网下载，我就是傻乎乎的在 Github 下载的，然后被坑的好爽……
* [TOC.js](https://github.com/jgallen23/toc) by [Greg Allen](https://github.com/jgallen23) 生成页内标题目录的工具，自定义性很好，只是默认设置对中文……很不友好。不过改个设置就好。
