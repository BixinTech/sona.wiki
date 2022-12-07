sona-server 一共包含7个模块
*  sona-common 是基础模块，包含全链路日志、dubbo 的filter 等功能，被其他模块依赖
*  sona-gateway 是长连接网关，基于 Netty 开发，使用 mercury 二进制协议
*  sona-service 是sona的核心处理服务，包括房间管理、房间IM、实时音视频等
*  sona-session 是在线状态服务，提供用户的长连在线状态信息
*  sona-web 是给客户端提供的web服务，以及即构、腾讯云等云商回调接口
*  sona-console 是控制台页面的后台服务，包含消息全链路查询、长连事件查询、云商热切等功能
*  sona-demo-web 是一个简单的聊天室 demo，可以基于它快速体验聊天室基本的语音、消息、打赏等功能

因为sona-server是一套完整的语音房系统，依赖比较多，包括：
springboot/dubbo/zookeeper/apollo/cat/redis/rocketmq/kafka/mysql/elasticsearch/hbase

每个模块都可单独打包，可以在 pom.xml 文件中配置自己公司的maven仓库，方便服务部署。

![Architecture](https://github.com/BixinTech/sona-server/blob/v1.0/doc/Sona%20%E6%9E%B6%E6%9E%84.jpg?raw=true)

