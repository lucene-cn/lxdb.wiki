# 1.通过mysql jdbc连接lxdb
## 1.1在当前工程中引入mysql jdbc驱动包，当前版本支持5.1.4x的mysql驱动
## 2.2示例如下
表结构：<br>
<table>
<tr><th>col_name</th> <th>data_type</th> <th>col_type</th> <th>comment</th> </tr>
<tr><td>id</td> <td>string_is</td> <td>NULL</td> <td>NULL</td> </tr>
<tr><td>age</td> <td>int_is</td> <td>NULL</td> <td>NULL</td> </tr>
<tr><td>primarykey</td> <td>string_is</td> <td>random</td> <td>NULL</td> </tr>
</table>
代码样例：<br>

### 1.查询

````java
import java.sql.*;

public class Test1 {

    static final String USER = "root";
    static final String PASS = "123456";
    static final String JDBC_DRIVER = "com.mysql.jdbc.Driver";
    //&characterEncoding=utf-8
    static final String DB_URL = "jdbc:mysql://ip:5077?useSSL=false&characterEncoding=utf-8";
    static String sql = "select database()";
    public static void main(String[] args) throws Exception {
        Class.forName(JDBC_DRIVER);
        Connection conn = null;

        conn = DriverManager.getConnection(DB_URL,USER,PASS);

        Statement statement = conn.createStatement();

        ResultSet use_default = statement.executeQuery("select * from test");

        System.out.println("id\tage");

        while(use_default.next()){
            System.out.println(use_default.getString(1)+"\t"+use_default.getString(2));
        }

        conn.close();
    }
}
````

运行结果：<br>
````
------------
|id	age|
|Petter	24 |
|Janny	25 |
|Jimmy	18 |
|Paul	45 |
|Jee	23 |
------------
````
### 2.插入数据

````java
public class Test2 {

    static final String USER = "root";
    static final String PASS = "123456";
    static final String JDBC_DRIVER = "com.mysql.jdbc.Driver";
    //&characterEncoding=utf-8
    static final String DB_URL = "jdbc:mysql://192.168.2.83:5077?useSSL=false&characterEncoding=utf-8";
    static String sql = "select database()";
    public static void main(String[] args) throws Exception {
        Class.forName(JDBC_DRIVER);
        Connection conn = null;

        conn = DriverManager.getConnection(DB_URL,USER,PASS);


        Statement statement = conn.createStatement();
        //批量插入可以通过insert into tablename(col1,col2...) values(col1,col2...)插入一条
        //或者通过insert into tablename(col1,col2...) values(col1,col2...),(col1,col2...),(col1,col2...)插入多条
        for(int i =0;i<1000;i++){
            int affectRows = statement.executeUpdate("insert into test(id,name) values("+i+",'test')"+","+"("+i+",'test')"+","+"("+i+",'test')");
        }

        conn.close();
    }
}
````
# 2. 通过mysql client连接
  示例：mysql -u root -p123456 -h ip地址 -P 5077 -D default