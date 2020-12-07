# 一文解读什么是录信全栈数据库
我们是南京录信软件技术有限公司，成立于2018年。业内的朋友可能仅从公司的名字就知道录信公司是做什么的，录信的发音其实是大名鼎鼎lucene的谐音，作为一群lucene的粉丝在创业之际我们选择以此命名公司。我们的项目最初起源于阿里的开源项目[Mdrill](https://github.com/alibaba/mdrill),我们现在的开发人员是该项目的主要开发人员，Mdrill早在2012年的时候就已经存储了将近5000亿的数据。我们还得益于在腾讯的[Hermes](https://plus.tencent.com/bigdata/hermes)团队的的这份工作经验，最初作为Hermes项目核心研发人员，使得我们积累了丰富的经验，腾讯[Hermes]目前每日的数据增量已经超越万亿（参见[微信支付万亿日志在Hermes中的实践](https://mp.weixin.qq.com/s/V4Oyp4LNyfKshpVGZ5XF3w)）。录信数据（简称lxdb）的目标是以lucene为基础打造一个万亿级规模的全栈数据库产品。<br>

[录信全栈数据库的设计目标](./intro)

[录信全栈数据库的核心实现原理](./intro)

[源码编译](./compile)

[安装部署](./install)

[原内网wiki地址](http://wiki.lucene.xin:1205/)

[索引分裂与合并](./split)