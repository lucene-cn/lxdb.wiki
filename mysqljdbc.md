# 1.通过mysql jdbc连接lxdb
## 1.1在当前工程中引入mysql jdbc驱动包，当前版本支持5.1.4x的mysql驱动
## 2.2示例如下
表结构：<br>
+------------+-----------+----------+---------+<br>
|&nbsp;col_name&nbsp;&nbsp;&nbsp;|&nbsp;data_type&nbsp;|&nbsp;col_type&nbsp;|&nbsp;comment&nbsp;|<br>
+------------+-----------+----------+---------+<br>
|&nbsp;id&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;string_is&nbsp;|&nbsp;NULL&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;NULL&nbsp;&nbsp;&nbsp;&nbsp;|<br>
|&nbsp;age&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;int_is&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;NULL&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;NULL&nbsp;&nbsp;&nbsp;&nbsp;|<br>
|&nbsp;primarykey&nbsp;|&nbsp;string_is&nbsp;|&nbsp;random&nbsp;&nbsp;&nbsp;|&nbsp;NULL&nbsp;&nbsp;&nbsp;&nbsp;|<br>
代码样例：<br>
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
        Statement stmt = null;

        System.out.println("hgs--begin");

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
------------<br>
|id	age|<br>
|Petter	24 |<br>
|Janny	25 |<br>
|Jimmy	18 |<br>
|Paul	45 |<br>
|Jee	23 |<br>
------------<br>
# 2. 通过msyql client连接
  示例：mysql -u root -p123456 -h ip地址 -P 5077 -D default