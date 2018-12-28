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
* 简书 huachao1001 博客(http://www.jianshu.com/u/0a7e42698e4b )
* 极客头条(http://geek.csdn.net/mobile)
* 移动周刊(http://geek.csdn.net/news/detail/195749)
* java类搜索地址 (http://www.javased.com/?action=example-search)
* 加快apk的构建速度，如何把编译时间从130秒降到17秒 (http://www.jianshu.com/p/53923d8f241c)
* git reset revert 回退回滚取消提交返回上一版本  区别 (http://yijiebuyi.com/blog/8f985d539566d0bf3b804df6be4e0c90.html)
* 三石的博客 (http://blog.csdn.net/lanxingfeifei/article/list/1)
* Android应用开发编译框架流程与IDE及Gradle概要 (http://blog.csdn.net/yanbober/article/details/49408489/)
* 自定义Gradle 插件 Debug调试  (http://www.voidcn.com/blog/ceabie/article/p-6401477.html)
* Markdown 语法 (http://yijiebuyi.com/blog/13e48c8ddb2af014d2d2885a4418c4b7.html)
* 在Android项目中使用 Protocol Buffers (http://www.jianshu.com/p/e8712962f0e9)
* apktool 安装 (https://ibotpeaches.github.io/Apktool/)
* android build 资源下载 (http://mirrors.neusoft.edu.cn/android/repository/)
* android 开发使用工具 (http://www.androiddevtools.cn/)
* android 技术周报(http://www.androidweekly.cn/tag/androiddevweekly/)
* 利用AspectJ实现Android端非侵入式埋点 (http://blog.csdn.net/cmder1000/article/details/70193988)
* Android AOP之字节码插桩 采用ASM库处理(http://www.jianshu.com/p/c202853059b4)
* 使用AspectJ在Android中实现Aop  实现hugo日志输出(http://blog.csdn.net/crazy__chen/article/details/52014672)
* HermesEventBus 饿了么开源的Android跨进程事件分发框架 (http://lrd.ele.me/2016/07/13/HermesEventBus-%E4%B8%80%E7%A7%8D%E6%96%B0%E7%9A%84Android%E8%B7%A8%E8%BF%9B%E7%A8%8B%E4%BA%8B%E4%BB%B6%E5%88%86%E5%8F%91%E6%A1%86%E6%9E%B6/)
* Retrofit网络请求库 简解(http://www.jianshu.com/p/63723f593695)
* Protobuffer和json深度对比 (http://cxshun.iteye.com/blog/1974498)
* 在Android Studio配置google protobuf (http://www.cnblogs.com/angrycode/p/6238058.html)
* 【Android Studio】入门系列6.1.打包 - 详解build.gradle (http://www.jianshu.com/p/7e3a69dbd20e)
* APK瘦身记，如何实现高达53%的压缩效果(http://www.th7.cn/Program/Android/201607/902234.shtml)
* 头条APK瘦身之路 (https://techblog.toutiao.com/2017/05/16/apk/)
* 基于Facebook Buck改造Android构建系统之初体验 (http://www.jianshu.com/p/1e990aac7836)
* maven repository maven仓库地址(http://mvnrepository.com/tags/maven)
* 加快androidStudio gradle 构建(http://blog.isming.me/2015/03/18/android-build-speed-up/)
* 安卓AOP三剑客:APT,AspectJ,Javassist (http://www.jianshu.com/p/dca3e2c8608a?from=timeline)
* 如何用Android Studio查看build.gradle源码 (http://www.cnblogs.com/dasusu/p/6650782.html?utm_source=tuicool&utm_medium=referral)
* 1.2.32 fastjson 与 realm 同样使用了apt注解处理
* android-apt 官方已不再维护(http://www.jianshu.com/p/2494825183c5)AndroidGradle 插件2.2 Android Gradle 插件提供了名为 annotationProcessor 功能来完全代替 android-apt
* 利用jekins 自动打包 包含多渠道(http://blog.csdn.net/mabeijianxi/article/details/52680283)
* 利用APT实现Android编译时注解 (http://blog.csdn.net/mcryeasy/article/details/52740041)
* cordova 架构原理(http://blog.csdn.net/lifeshow/article/details/51028948)
* Android应用apk文件二次打包步骤(http://www.jianshu.com/p/6bcc42542997)
* 用两张图告诉你，为什么你的App会卡顿(https://my.oschina.net/coorchice/blog/907697)
* 通过自定义Gradle插件修改编译后的class文件(http://www.jianshu.com/p/417589a561da)
* JVM理解其实并不难(http://www.jianshu.com/p/864fc0a49bbb)
* 简单明了，彻底地理解Binder(http://www.jianshu.com/p/04a034cbbc27)
* Android APK 安装过程详解(https://mp.weixin.qq.com/s/37wjSQs1HWVfX0xL27NjBg)
* android大牛开发工具支持(http://www.jcodecraeer.com/a/anzhuokaifa/androidkaifa/2017/0526/7973.html)
* Android开源库V - Layout：淘宝、天猫都在用的UI框架(http://blog.csdn.net/carson_ho/article/details/71077193) (https://github.com/yangbo524/vlayout)
* Android 新一代多渠道打包神器(https://www.qcloud.com/community/article/146038)
* Android 减包 － 减少APK大小(https://mp.weixin.qq.com/s/u7qZp7ifUZoty8d8McH5QA)
* 美团点评技术团队(http://tech.meituan.com/)
* 浅谈Android自定义Lint规则的实现 (http://www.tuicool.com/articles/nY3Ary)
* Multidex加载三部曲(http://www.jianshu.com/p/e164ee033928)
* 双十二技术哥 (http://www.jianshu.com/u/fdb392adfbed)
* ubuntu 官网(http://cn.ubuntu.com/?_ga=1.127623629.1589445120.1465646782)
* 真正从零开始，TensorFlow详细安装入门图文教程(https://www.leiphone.com/news/201606/ORlQ7uK3TIW8xVGF.html)
* 机器语言博客TensorFlow(http://blog.sina.com.cn/u/1682287953)
* 小米开发平台(https://my.oschina.net/u/3168816/blog)
* MNIST 机器学习入门（TensorFlow）(https://my.oschina.net/chkui/blog/888346)
* ASM byteCode Plugin 地址 (https://plugins.jetbrains.com/plugin/5918-asm-bytecode-outline)
* ASM Opcodes 定义(http://cooldatabase.iteye.com/blog/637797)
* 云栖社区 (https://yq.aliyun.com/)
* 腾讯github(https://github.com/Tencent)
* 阿里github(https://github.com/alibaba/)
* zip格式介绍(http://blog.csdn.net/a200710716/article/details/51644421)
* AndroidGradle 文档翻译(https://github.com/rujews/android-tech-docs/tree/master/new-build-system/user-guide)
* Gradle配置最佳实践(http://blog.csdn.net/maxtung14/article/details/53288846?utm_source=itdadao&utm_medium=referral)
* atlas docs (http://atlas.taobao.org/docs/)
* Android 开源组件和第三方库汇总(http://www.jianshu.com/p/634f18d74ab0)
* Android 知识体系(http://liuwangshu.cn/system/)
* Tencent/VasSonic 轻量级Hybird框架 (https://github.com/Tencent/VasSonic/tree/master)
* Weishu's Notes (阿里大牛notes http://weishu.me/)
* HTTPS研究(http://www.jianshu.com/p/15703d8c34e9,http://www.jianshu.com/p/a766bbf31417)
* 通过自定义Gradle插件修改编译后的class文件(http://www.jianshu.com/p/417589a561da)
* mac 上使用跳板机的端口转发 访问外网服务器 (http://www.jianshu.com/p/acb767822789)
* 搞定讨厌的.DS_store(http://www.ituring.com.cn/article/128651)
* alibaba java开发规约插件 (https://github.com/alibaba/p3c)
* alibaba LuaViewSDK 强大轻巧灵活的客户端动态化解决方案(https://github.com/alibaba/LuaViewSDK)
* QTAF 腾讯跨平台自动化测试工具(https://github.com/Tencent/QTAF)
* 亚马逊服务器创建linux服务器(https://jingyan.baidu.com/article/e4511cf37680c72b845eaf1e.html)
* Linux下vsftpd安装以及配置FTP虚拟用户实践(http://os.51cto.com/art/201508/489349.htm)
* centos安装nginx 报错：cp: `conf/koi-win' and `/usr/local/nginx/conf/koi-win' are the same file(http://blog.csdn.net/loseleo/article/details/45742237)
* linux环境下安装nginx教程(https://jingyan.baidu.com/album/1974b2898f5eadf4b1f774de.html?picindex=5)
* AWS EC2搭建web服务器(LNMP)(http://www.jianshu.com/p/a43c3e0f0127)
* AWS EC2设置安全组开放端口(https://jingyan.baidu.com/article/aa6a2c14e8b5080d4c19c4e1.html)
* Linux下使用Nexus搭建Maven私服(http://www.linuxidc.com/Linux/2016-08/134617.htm)
* centos nginx和tomcat 通过反向代理生成想要的nexus网址(http://www.it165.net/admin/html/201409/3700.html)
* Linux下安装Jenkins (https://jingyan.baidu.com/article/36d6ed1f6928b51bcf4883ee.html)
* Phabricator code review facebook路径(https://github.com/phacility),(https://secure.phabricator.com/source/phabricator/browse/master/scripts/install/install_rhel-derivs.sh)
* Intellij的PSI Viewer工具(http://blog.iderzheng.com/psi-viewer-in-intellij/)
* 如何在 Windows 上通过 Kitematic 使用 Docker(http://www.linuxidc.com/Linux/2015-09/122601.htm)
* 连接到AWS实例(http://blog.csdn.net/topbean/article/details/46455185)
* Mac OS X 安装 Docker
(https://github.com/widuu/chinese_docker/blob/master/installation/mac.md)
* gerrit使用总结
(http://blog.csdn.net/benkaoya/article/details/8680886)
* mac安装brew 软件包管理工具Homebrew(http://blog.csdn.net/aaawqqq/article/details/44088141)
* Linux入门教程(http://www.92csz.com/study/linux/)
* Android官方技术文档翻译——Gradle 插件用户指南（7） (http://blog.csdn.net/maosidiaoxian/article/details/42417779)
* Java思维导图(https://mp.weixin.qq.com/s?__biz=MzI2OTQ4OTQ1NQ==&mid=2247483823&idx=1&sn=4588a874055e8ca54f2bbe1ede12cff4&chksm=eadec5efdda94cf902eb12624e0b2fec81e1232e1c93c5a5ef2dc54b1a66b106f9b46e024b80#rd)
* mac 开发工具系列（https://www.jianshu.com/p/ce3742275279）
* 新瓶旧酒）谷歌官方MVP项目学习--浅入源码 (https://juejin.im/entry/59cf2e3bf265da066d336d25)
* kotlin教程(https://www.yiibai.com/kotlin/)
* 自定义一个List排序规则，然后对另一个List按照该规则排序(https://blog.csdn.net/u012854870/article/details/78052159)
* android 多aar上传私人maven服务器(https://www.colabug.com/1865687.html)
* springboot maven 多模块引用不到依赖的类(http://www.lizhe.name/node/237)
* Maven中classifier 多包处理引用(https://blog.csdn.net/qiumengchen12/article/details/71688395)
* Gradle Android Plugin 中文手册(https://chaosleong.gitbooks.io/gradle-for-android/content/introduction/)
* Android源代码(https://android.googlesource.com/)
* (grade tools 源码)(https://android.googlesource.com/platform/tools/)
* gitlab project项目迁移(https://blog.csdn.net/lcyaiym/article/details/77678467)
* Charles 在线破解工具(https://www.zzzmode.com/mytools/charles/)
* tensorflow 几个android demo源码环境搭建(https://blog.csdn.net/cxq234843654/article/details/70861155)
* tensor flow在mac下的编译与安装 (https://blog.csdn.net/muwesky/article/details/51603874)
* 使用自己的数据集进行一次完整的TensorFlow训练 (https://zhuanlan.zhihu.com/p/32490882)
* android tensorflow lean (http://wossoneri.github.io/2017/12/12/[Tensorflow]Train-model-with-SSD-MobileNet/)
* 神经网络的直观解释(http://www.hackcv.com/index.php/archives/104/?hmsr=toutiao.io&utm_medium=toutiao.io&utm_source=toutiao.io)
* 3D可视化卷积层，池化层(http://scs.ryerson.ca/~aharley/vis/conv/)
* android视频秒拍录制、压缩处理(https://github.com/mabeijianxi/small-video-record)
* android本地视频压缩上传(https://www.jianshu.com/p/4f82b058c8ec)
* idea激活码生成器(http://idea.lanyus.com/)
* infer静态代码分析工具(https://github.com/facebook/infer)
* AppIcon 动态图标条数显示 (https://github.com/leolin310148/ShortcutBadger)
* android aapt 32位编译库环境处理(https://blog.csdn.net/ouyang_peng/article/details/75146841)
* 微信小程序合集(https://blog.csdn.net/sinat_17775997/article/details/54375127)
* 神测埋码处理(https://sensorsdata.cn/manual/sdk_manual.html)
* 史上最全的Android studio 的快捷键 MAC 和Win版本(https://blog.csdn.net/zq019/article/details/54618185)
* Mac搭建sublimeText Nodejs环境(https://www.jianshu.com/p/032a9867b3cb)
* Navicat连接MySQL，出现2059 - authentication plugin 'caching_sha2_password'的解决方案(http://www.cnblogs.com/PatrickLiu/p/9626558.html)
* 构建v8 engine指南(https://cstsinghua.github.io/2018/04/04/%E6%9E%84%E5%BB%BAv8%20engine%E6%8C%87%E5%8D%97/)
* hostus搭建vpn(http://xeworld.com/post/setup-shadowsocks-vpn/)
* 搭建梯子(https://www.banpie.info/shadowsocks-pac-gfw/)
* Centos7 && shadowsocks-manager 安装(https://www.smwenku.com/a/5b99e4ba2b71773ebacda2ff/zh-cn/)
* shadowsocks-manager一键安装脚本(https://la4ji.blogspot.com/2017/08/shadowsocks-manager.html)
* CentOS下shadowsocks-libev一键安装脚本(https://teddysun.com/357.html)
* 使用LVS实现负载均衡原理及安装配置详解(https://www.cnblogs.com/liwei0526vip/p/6370103.html)

* TensorFlow学习笔记（一）安装、配置、基本用法(https://blog.csdn.net/qq_36330643/article/details/74998274)
* TensorFlow学习笔记（二）MNIST入门(https://blog.csdn.net/qq_36330643/article/details/75094424)
* TensorFlow学习笔记（三）模型的基本步骤(https://blog.csdn.net/qq_36330643/article/details/75331435)
* TensorFlow学习笔记（四）自己动手求Weights和biases (https://blog.csdn.net/qq_36330643/article/details/76208937)
* TensorFlow学习笔记（五）Session的2种用法 (https://blog.csdn.net/qq_36330643/article/details/76213305)
* TensorFlow学习笔记（六）Variable变量(https://blog.csdn.net/qq_36330643/article/details/76228558)
* TensorFlow学习笔记（七）feeds操作(https://blog.csdn.net/qq_36330643/article/details/76236661)
* TensorFlow学习笔记（八）add_layer操作,添加一层网络(https://blog.csdn.net/qq_36330643/article/details/76252331)
* TensorFlow学习笔记（九）tf搭建神经网络基本流程(https://blog.csdn.net/qq_36330643/article/details/76254858)
* TensorFlow学习笔记（十）tf搭建神经网络可视化结果(https://blog.csdn.net/qq_36330643/article/details/76257285)
* TensorFlow学习笔记（十一）读取自己的数据进行训练(https://blog.csdn.net/qq_36330643/article/details/76269357)
* TensorFlow学习笔记（十二）TensorFLow tensorBoard 总结(https://blog.csdn.net/qq_36330643/article/details/76709531)
* TensorFlow学习笔记（十三）TensorFLow 常用Optimizer 总结(https://blog.csdn.net/qq_36330643/article/details/76711581)
* TensorFlow学习笔记（十四）TensorFLow 用mnist数据做classification (https://blog.csdn.net/qq_36330643/article/details/76713859)
* TensorFlow学习笔记（十五）TensorFLow 用mnist数据做CNN(https://blog.csdn.net/qq_36330643/article/details/76715918)
* TensorFlow学习笔记（十六）tf.random_normal(https://blog.csdn.net/qq_36330643/article/details/77322649)
* TensorFlow学习笔记（十七）tf.nn.conv2d(https://blog.csdn.net/qq_36330643/article/details/77322966)
* TensorFlow学习笔记（十八）tf.reshape矩阵变形(https://blog.csdn.net/qq_36330643/article/details/77323554)
* TensorFlow学习笔记（十九） 基本算术运算和Reduction归约计算(https://blog.csdn.net/qq_36330643/article/details/77323635)
* TensorFlow学习笔记（二十） tensorflow实现简单三层网络(https://blog.csdn.net/qq_36330643/article/details/77326396)
* TensorFlow学习笔记（二十一） tensorflow机器学习模型(https://blog.csdn.net/qq_36330643/article/details/77333974)
* TensorFlow学习笔记（二十二） tensorflow数据读取方法总结(https://blog.csdn.net/qq_36330643/article/details/77334260)
* TensorFlow学习笔记（二十三）四种Cross Entropy交叉熵算法实现和应用(https://blog.csdn.net/qq_36330643/article/details/77336527)
* TensorFlow学习笔记（二十四）自制TFRecord数据集 读取、显示及代码详解(https://blog.csdn.net/qq_36330643/article/details/77366083)
* TensorFlow学习笔记（二十五）CNN的9大模型(https://blog.csdn.net/qq_36330643/article/details/77367709)
* TensorFlow学习笔记（二十六）CNN的9大模型之LeNet5的原理讲解(https://blog.csdn.net/qq_36330643/article/details/77370754)
* TensorFlow学习笔记（二十七）CNN的9大模型之Dan CiresanNet(https://blog.csdn.net/qq_36330643/article/details/77427242)
* TensorFlow学习笔记（二十八）CNN的9大模型之AlexNet(https://blog.csdn.net/qq_36330643/article/details/77427535)
* 欠拟合、过拟合及其解决方法(https://blog.csdn.net/qq_36330643/article/details/77451760)


* Tensorflow深度学习之一 (https://blog.csdn.net/davincil/article/details/74979652)
* Tensorflow深度学习之二：简单卷积神经网络CNN (https://blog.csdn.net/davincil/article/details/75210552)
* Tensorflow深度学习之三：基础概念篇（矩阵相乘）(https://blog.csdn.net/davincil/article/details/75292714)
* Tensorflow深度学习之四：placeholder和Session(https://blog.csdn.net/davincil/article/details/75304298)
* Tensorflow深度学习之五：激活函数(https://blog.csdn.net/davincil/article/details/75313391)
* Tensorflow深度学习之六：基础函数简介（持续更新中)(https://blog.csdn.net/davincil/article/details/75349240)
* Tensorflow深度学习之七：再谈mnist手写数字识别程序 (https://blog.csdn.net/davincil/article/details/75635267)
* Tensorflow深度学习之八：再探CNN解决mnist手写数字识别问题(https://blog.csdn.net/davincil/article/details/75764205)
* Tensorflow深度学习之九：滑动平均模型(https://blog.csdn.net/davincil/article/details/75939466)
* Tensorflow深度学习之十：Tensorflow实现经典卷积神经网络AlexNet(https://blog.csdn.net/davincil/article/details/76301820)
* Tensorflow深度学习之十一：基础图像处理 (https://blog.csdn.net/davincil/article/details/76596139)
* Tensorflow深度学习之十二：基础图像处理之二 (https://blog.csdn.net/davincil/article/details/76598474)
* Tensorflow深度学习之十三：基础图像处理之三 (https://blog.csdn.net/davincil/article/details/76944428)
* Tensorflow深度学习之十四：Tensorflow变量管理(https://blog.csdn.net/davincil/article/details/76973949)
* Tensorflow深度学习之十五：VGG16模型的简单自主实现(https://blog.csdn.net/davincil/article/details/77259417)
* Tensorflow深度学习之十六：placeholder的注解和reshape函数(https://blog.csdn.net/davincil/article/details/77281021)
* Tensorflow深度学习之十七：队列与多线程(https://blog.csdn.net/davincil/article/details/77342027)
* Tensorflow深度学习之十八：多GPU并行(https://blog.csdn.net/davincil/article/details/77748336)
* Tensorflow深度学习之十九：矩阵切片与链接(https://blog.csdn.net/davincil/article/details/77893185)
* Tensorflow深度学习之二十：CIFAR-10数据集介绍(https://blog.csdn.net/davincil/article/details/78793067)
* Tensorflow深度学习之二十一：LeNet的实现（CIFAR-10数据集）(https://blog.csdn.net/davincil/article/details/78794044)
* Tensorflow深度学习之二十二：AlexNet的实现（CIFAR-10数据集）(https://blog.csdn.net/davincil/article/details/78888605)
* Tensorflow深度学习之二十三：图像风格迁移 VGG19模型(https://blog.csdn.net/davincil/article/details/79095139)


*
* keras系列 Sequential与Model模型、keras基本结构功能（一）(https://blog.csdn.net/sinat_26917383/article/details/72857454)
* keras系列 Application中五款已训练模型、VGG16框架（Sequential式、Model式）解读（二）(https://blog.csdn.net/sinat_26917383/article/details/72859145)
* keras系列图像多分类训练与利用bottleneck features进行微调（三）(https://blog.csdn.net/sinat_26917383/article/details/72861152)
* keras系列︱人脸表情分类与识别：opencv人脸检测+Keras情绪分类（四）(https://blog.csdn.net/sinat_26917383/article/details/72885715)
* keras系列︱迁移学习：利用InceptionV3进行fine-tuning及预测、完美案例(五)(https://blog.csdn.net/sinat_26917383/article/details/72982230)
* 【Keras】从两个实际任务掌握图像分类(https://www.cnblogs.com/skyfsm/p/8051705.html)
* 大白话讲解BP算法(https://blog.csdn.net/zhaomengszu/article/details/77834845)

####
外部依赖
通常用group:name:version:classifier@ext的形式表示。其中group通常用包名，name表示实际的名字，version表示版本，classifier在Android中是ProductFlavor和BuildType的组合（后面会介绍），ext则表示扩展名。
~~~java
compile "org.gradle.test.classifiers:service:1.0:jdk15@jar"

compile group: 'org.gradle.test.classifiers', name: 'service', version: '1.0', classifier: 'jdk15'
~~~


=====后端开发============

* spring boot 实战（干货）（https://blog.csdn.net/qq_27384769/article/details/79439844）


###### 技术支持：

* [marked.js](https://github.com/chjj/marked) by [Christopher Jeffrey (JJ)](https://github.com/chjj) 这是一个很不错的 Markdown 转化 Html 的工具，JavaScript 书写， Node.js 和本地都可以使用.
* [highlight.js](https://github.com/isagalaev/highlight.js) by [Ivan Sagalaev](https://github.com/isagalaev) 一个真心好用的代码高亮工具，支持 118 种代码高亮。爽得一塌糊涂，记得去他的官网下载，我就是傻乎乎的在 Github 下载的，然后被坑的好爽……
* [TOC.js](https://github.com/jgallen23/toc) by [Greg Allen](https://github.com/jgallen23) 生成页内标题目录的工具，自定义性很好，只是默认设置对中文……很不友好。不过改个设置就好。
