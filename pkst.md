### 说明：
  主从功能主要是为了查询资源隔离实现的。为了避免在主上的查询的sql阻塞整个hsql，可以把sql的查询放到从上面。  
  在从上面只允许查询，其他操作被禁用。  
### 主要配置说明
   相关文件：hydrogen-env.sh  
   参数：  
    SPARK_HYDROGEN_ROLE：启动的角色，primary或者standby  
    HYDROGEN_STANDBY_PORT：standby角色jdbc的端口号  
    
   
### 启动方式说明：
  在添加了上述配置后，启动方式与之前没有什么不同，通过start-all.sh启动，通过stop-all.sh停止。