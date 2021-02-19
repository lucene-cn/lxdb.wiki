# 异常编码

## Common Error

常见错误及描述信息

| ErrorCode | ErrorDescription| ErrorMessage |
| :-: | :-: | :-: |
| 10010 | USER_NAMRE_ERROR | 用户名错误 |
| 10011 | USER_PASSWORD_ERROR | 密码错误 |
| 10012 | SQL_ERROR | SQL语法错误 |

## Database Error

数据库相关错误及描述信息

| ErrorCode | ErrorDescription| ErrorMessage |
| :-: | :-: | :-: |
| 11010 | OPERATION_DATABASE_NOT_EXISTS | 数据库不存在 |
| 11011 | DROP_DATABASE_TABLE_NOT_NULL | 数据库中仍有其他表 |

## Table Error

表相关错误及描述信息

| ErrorCode | ErrorDescription| ErrorMessage |
| :-: | :-: | :-: |
| 12010 | OPERATION_TABLE_NOT_EXISTS | 数据表不存在 |
| 12011 | TRUNCATE_TABLE_FAILURE | 表数据清空失败 |
| 12012 | CREATE_TABLE_FIELDS_NULL_ERROR | 建表字段不能为空 |
| 12013 | DISABLE_TABLE_BEFORE_OPERATION | 数据表未禁用 |
| 12014 | TABLE_FIELD_DUPLICATES | 字段重复 |
| 12015 | FIELD_KEYWORD_ERROR | 关键字用在字段名称 |
| 12016 | PRIMARY_KEY_DUPLICATE | 主键不唯一 |
| 12017 | UNION_PRIMARY_KEY_ONLY | 联合主键至少指定两列 |
| 12018 | PRIMARY_KEY_IS_NULL | 主键值不允许为空 |
| 12019 | ENABLE_TABLE_BEFORE_OPERATION | 操作时确保表是 Enable 状态 |
| 12020 | UPDATE_COLUMNS_INCLUDE_PRIMARY_KEY | 更新的列不能包含主键 |
| 12021 | UPDATE_CONDITION_COLUMN_NOT_PRIMARY_KEY | 更新的条件的列不是主键 |
| 12022 | UPDATE_COLUMNS_INCLUDE_OTHER_COLUMNS | 更新的列包含不属于表的列 |
| 12023 | UPDATE_PRIMARY_KEY_IS_NULL | 更新的列的主键不能为 NULL |
| 12025 | UPDATE_JOINT_PRIMARY_KEY_AS_COLUMN | 更新时联合主键的列不能作为被更新列 |
| 12026 | PRIMARY_KEY_IS_MULTIVALUED_COLUMN | 主键类型不能是多值列 |
| 12027 | UPDATE_COLUMNS_IS_MULTIVALUED_COLUMN | 更新的列的类型不能是多值列 |
| 12028 | INSERT_ATLEAST_ONE_COMMON_KEY | 插入时至少指定一列非主键列 |
| 12029 | COLUMN_NOT_BELONG_TABLE | 字段不属于表 |
| 12031 | COLUMN_COUNT_DOST_NOT_MATCH_VALUE_COUNT | 列的个数和值的个数不匹配 |
| 12032 | PRIMARY_KEY_ONLY_TABLE| 表不能只包含主键 |
## Lucene Index Error

Lucene 索引相关错误及描述信息

| ErrorCode | ErrorDescription| ErrorMessage |
| :-: | :-: | :-: |
| 13010 | CREATE_NULL_INDEX_FAILURE | 空索引文件创建失败 |

## HDFS Error

HDFS 操作相关错误及描述信息

| ErrorCode | ErrorDescription| ErrorMessage |
| :-: | :-: | :-: |
| 14010 | DELETE_HDFS_LUCECE_FILE_FAILURE | HDFS上Lucene索引文件删除失败 |

## Select Error

 查询操作相关错误及描述信息

| ErrorCode | ErrorDescription| ErrorMessage |
| :-: | :-: | :-: |
| 15010 | SELECT_FIELD_TABLE_NOT_EXIST | 查询表中不存在相对应的字段 |
