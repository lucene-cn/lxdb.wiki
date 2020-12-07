# 一文解读什么是录信全栈数据库
我们是南京录信软件技术有限公司，成立于2018年。业内的朋友可能仅从公司的名字就知道录信公司是做什么的，录信的发音其实是大名鼎鼎lucene的谐音，我们的核心开发人员出自国内数据最多的两家公司阿里与腾讯。他们在阿里期间开源了[mdrill](https://github.com/alibaba/mdrill)当时存储了将近5000亿的数据。我们还有一部分研发人员的是腾讯的[hermes](https://plus.tencent.com/bigdata/hermes)团队的核心研发人员，腾讯[hermes](https://plus.tencent.com/bigdata/hermes)目前每日的数据增量已经超越万亿（参见[微信支付万亿日志在Hermes中的实践](https://mp.weixin.qq.com/s/V4Oyp4LNyfKshpVGZ5XF3w)）。在创业之际我选择以此命名公司。这些年我一直在追求的目标是以lucene为基础打造一个心目中完美的数据库产品lxdb,这个数据库是出自中国的可以走向世界的基础软件产品，本文跟大家探讨的主要内容是这个数据库具体应该是什么样的以及我们在实现这个数据库的过程中运用的一些核心技术和方法？
## 这个完美的数据库产品应该是什么样的？
[一文解读什么是录信全栈数据库](intro)

[源码编译](./compile)

[安装部署](./install)

[原内网wiki地址](http://wiki.lucene.xin:1205/)

[索引分裂与合并](./split)