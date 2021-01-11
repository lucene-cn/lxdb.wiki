# 基本功能

## 数据类型

## 基本数据类型

|HSQL 类型|对应 Hive 类型|描述|
|:-:|:-:|:-:|
|string|string|字符串类型，该类型不分词，通常用来存储比较短的字符串，如类目|
|int|int|整型32位-适合大范围的range过滤查询|
|long|bigint|整型64位，适合存储比较大的整数|
|short|smallint|整型16位，可以节省空间|
|double|double|双精度浮点数64位|
|float|float|单精度浮点数32位|
|boolean|boolean|布尔类型true/false|
|byte|tinyint|字节类型|
|date|-|日期|
|geopoint|-|地理位置信息类型|
|text|-|字符串类型，标准分词|
|textik|-|字符串类型，IK分词|

## 字段类型

|仅索引|仅列存|仅行存|索引且列存储|索引且行存储|行列存储|索引且多值|行存且多值|索引且行存且多值|索引且行存储（简写）|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|string_i| string_d|string_s|string_id|string_is|string_ids|string_im|string_sm|string_ism|string|
|int_i|int_d|int_s|int_id|int_is|int_ids|int_im|int_sm|int_ism|int|
|long_i|long_d|long_s|long_id|long_is|long_ids|long_im|long_sm|long_ism|long|
|short_i|short_d|short_s|short_id|short_is|short_ids|short_im|short_sm|short_ism|short|
|double_i|double_d|double_s|double_id|double_is|double_ids|double_im|double_sm|double_ism|double|
|float_i|float_d|float_s|float_id|float_is|float_ids|float_im|float_sm|float_ism|float|
|boolean_i|boolean_d|boolean_s|boolean_id|boolean_is|boolean_ids|boolean_im|boolean_sm|boolean_ism|boolean|
|byte_i|byte_d|byte_s|byte_id|byte_is|byte_ids|byte_im|byte_sm|byte_ism|byte|
|date_i|date_d|date_s|date_id|date_is|date_ids|date_im|date_sm|date_ism|date|
|-|-|-|-|-|-|-|-|geopoint_ism|无|
|text_i|-|text_s|-|text_is|-|-|-|-|text|
|textik_i|-|textik_s|-|texikt_is|-|-|-|-|textik|

## 运算符

### lower

lower(str) - Returns str with all characters changed to lowercase.

Examples:

```sql
> SELECT lower('SparkSql');
sparksql
```

### upper

upper(str) - Returns str with all characters changed to uppercase.

Examples:

```sql
> SELECT upper('SparkSql');
SPARKSQL
```

### left

left(str, len) - Returns the leftmost len(len can be string type) characters from the string str,if len is less or equal than 0 the result is an empty string.

Examples:

```sql
> SELECT left('Spark SQL', 3);
Spa
```

###  base64

base64(bin) - Converts the argument from a binary bin to a base 64 string.

Examples:

```sql
> SELECT base64('Spark SQL');
U3BhcmsgU1FM
```

### ltrim

ltrim(str) - Removes the leading space characters from str.

ltrim(trimStr, str) - Removes the leading string contains the characters from the trim string

Arguments:

- str - a string expression
- trimStr - the trim string characters to trim, the default value is a single space

Examples:

```sql
> SELECT ltrim('    SparkSQL   ');
SparkSQL
> SELECT ltrim('Sp', 'SSparkSQLS');
arkSQLS
```

### length

length(expr) - Returns the character length of string data or number of bytes of binary data. The length of string data includes the trailing spaces. The length of binary data includes binary zeros.

Examples:

```sql
> SELECT length('Spark SQL ');
10
> SELECT CHAR_LENGTH('Spark SQL ');
10
> SELECT CHARACTER_LENGTH('Spark SQL ');
10
```