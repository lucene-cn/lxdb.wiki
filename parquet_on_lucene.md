# parquet on lucene的技术说明
- 类型
基本类型：
```
INT64, INT32, BOOLEAN, BINARY, FLOAT, DOUBLE, INT96, FIXED_LEN_BYTE_ARRAY
```
复杂类型：
```
group
```
原始数据类型：

```JAVA
MAP,
LIST,
UTF8,
MAP_KEY_VALUE,
ENUM,
DECIMAL,
DATE,
TIME_MILLIS,
TIME_MICROS,
TIMESTAMP_MILLIS,
TIMESTAMP_MICROS,
UINT_8,
UINT_16,
UINT_32,
UINT_64,
INT_8,
INT_16,
INT_32,
INT_64,
JSON,
BSON,
INTERVAL
```

- 属性

```
required 唯一标示
repeated 可重复的
optional 0个或一个
group 支持复杂类型
```
- parquet message示例

demo.xml: 

```java
<demo>	
<message name="book">
        message Book {
        required binary bookName (UTF8);
        repeated boolean market;
        required double price;
        repeated group author {
                required binary name (UTF8);
                required int32 age;
                repeated binary nick (UTF8);
            }
        }
    </message>
    <message name="book2">
        message Book {
        required binary bookName (UTF8);
        repeated boolean market;
        required double price;
        required group author {
            required binary name (UTF8);
            required int32 age;
            required binary nick (UTF8);
            optional binary remark (UTF8);
            }
        }
	</message>
</demo>
```



- 定义messageType

```JAVA
//示例1:
 //获取demo.xml中book2的schema内容
 String message = ReadXMLUtil.getProperty("queryxml/demo.xml", MessageName);
 //解析schema字符串为MessageType
 MessageType schema = MessageTypeParser.parseMessageType(message);
 
//示例2:
MessageType type = Types.buildMessage()
        .required(INT64).named("id")
        .required(BINARY).as(UTF8).named("data")  //字段名、编码、属性、类型
        .named("test");   //message 的名称

//示例3:
MessageType schema =
  new MessageType("Document",
          new PrimitiveType(REQUIRED, INT64, "DocId"),
          new GroupType(OPTIONAL, "Links",
              new PrimitiveType(REPEATED, INT64, "Backward"),
              new PrimitiveType(REPEATED, INT64, "Forward")
              ),
          new GroupType(REPEATED, "Name",
              new GroupType(REPEATED, "Language",
                  new PrimitiveType(REQUIRED, BINARY, "Code"),
                  new PrimitiveType(OPTIONAL, BINARY, "Country")),
              new PrimitiveType(OPTIONAL, BINARY, "Url")));
```



- Parser MessageType  示例：

```JAVA
 @Test
    public void testPaperExample() {
        String example =
                "message Document {\n" +
                        "  required int64 DocId;\n" +
                        "  optional group Links {\n" +
                        "    repeated int64 Backward;\n" +
                        "    repeated int64 Forward; }\n" +
                        "  repeated group Name {\n" +
                        "    repeated group Language {\n" +
                        "      required binary Code;\n" +
                        "      required binary Country; }\n" +
                        "    optional binary Url; }}";
        MessageType parsed = parseMessageType(example);
        MessageType manuallyMade =
                new MessageType("Document",
                        new PrimitiveType(REQUIRED, INT64, "DocId"),
                        new GroupType(OPTIONAL, "Links",
                                new PrimitiveType(REPEATED, INT64, "Backward"),
                                new PrimitiveType(REPEATED, INT64, "Forward")),
                        new GroupType(REPEATED, "Name",
                                new GroupType(REPEATED, "Language",
                                        new PrimitiveType(REQUIRED, BINARY, "Code"),
                                        new PrimitiveType(REQUIRED, BINARY, "Country")),
                                new PrimitiveType(OPTIONAL, BINARY, "Url")));

        System.out.println("manuallyMade == parsed：" + (manuallyMade.equals(parsed)));
        MessageType parsedThenReparsed = parseMessageType(parsed.toString());

        System.out.println("manuallyMade== parsedThenReparsed:" + (manuallyMade.equals(parsedThenReparsed)));

        parsed = parseMessageType("message m { required group a {required binary b;} required group c { required int64 d; }}");
        manuallyMade =
                new MessageType("m",
                        new GroupType(REQUIRED, "a",
                                new PrimitiveType(REQUIRED, BINARY, "b")),
                        new GroupType(REQUIRED, "c",
                                new PrimitiveType(REQUIRED, INT64, "d")));

        System.out.println("manuallyMade == parsed：" + (manuallyMade.equals(parsed)));
        parsedThenReparsed = parseMessageType(parsed.toString());
        System.out.println("manuallyMade== parsedThenReparsed:" + (manuallyMade.equals(parsedThenReparsed)));
    }

    @Test
    public void testEachPrimitiveType() {
        Types.MessageTypeBuilder builder = buildMessage();
        StringBuilder schema = new StringBuilder();
        schema.append("message EachType {\n");
        for (PrimitiveType.PrimitiveTypeName type : PrimitiveType.PrimitiveTypeName.values()) {
            // add a schema entry, e.g., "  required int32 int32_;\n"
            if (type == FIXED_LEN_BYTE_ARRAY) {
                schema.append("  required fixed_len_byte_array(3) fixed_;");
                builder.required(FIXED_LEN_BYTE_ARRAY).length(3).named("fixed_");
            } else {
                schema.append("  required ").append(type)
                        .append(" ").append(type).append("_;\n");
                builder.required(type).named(type.toString() + "_");
            }
        }
        schema.append("}\n");
        MessageType expected = builder.named("EachType");

        MessageType parsed = parseMessageType(schema.toString());

        System.out.println("expected == parsed:" + expected.equals(parsed));

        MessageType reparsed = parseMessageType(parsed.toString());

        System.out.println("expected == reparsed:" + expected.equals(reparsed));

        System.out.println(reparsed.toString());
    }

    @Test
    public void testSTRINGAnnotation() {
        String message =
                "message StringMessage {\n" +
                        "  required binary string (STRING);\n" +
                        "}\n";

        MessageType parsed = parseMessageType(message);
        MessageType expected = buildMessage()
                .required(BINARY).as(stringType()).named("string")
                .named("StringMessage");

        System.out.println("expected == parsed:" + expected.equals(parsed));
        MessageType reparsed = parseMessageType(parsed.toString());
        System.out.println("expected == reparsed:" + expected.equals(reparsed));
    }

    @Test
    public void testUTF8Annotation() {
        String message =
                "message StringMessage {\n" +
                        "  required binary string (UTF8);\n" +
                        "}\n";

        MessageType parsed = parseMessageType(message);
        MessageType expected = buildMessage()
                .required(BINARY).as(UTF8).named("string")
                .named("StringMessage");

        System.out.println("expected == parsed:" + expected.equals(parsed));
        MessageType reparsed = parseMessageType(parsed.toString());
        System.out.println("expected == reparsed:" + expected.equals(reparsed));
    }

    @Test
    public void testIDs() {
        String message =
                "message Message {\n" +
                        "  required binary string (UTF8) = 6;\n" +
                        "  required int32 i=1;\n" +
                        "  required binary s2= 3;\n" +
                        "  required binary s3 =4;\n" +
                        "}\n";

        MessageType parsed = parseMessageType(message);
        MessageType expected = buildMessage()
                .required(BINARY).as(OriginalType.UTF8).id(6).named("string")
                .required(INT32).id(1).named("i")
                .required(BINARY).id(3).named("s2")
                .required(BINARY).id(4).named("s3")
                .named("Message");

        System.out.println("expected == parsed:" + expected.equals(parsed));
        MessageType reparsed = parseMessageType(parsed.toString());
        System.out.println("expected == reparsed:" + expected.equals(reparsed));
    }

    @Test
    public void testMAPAnnotations() {
        // 测试map注释
        String message =
                "message Message {\n" +
                        "  optional group aMap (MAP) {\n" +
                        "    repeated group map (MAP_KEY_VALUE) {\n" +
                        "      required binary key (UTF8);\n" +
                        "      required int32 value;\n" +
                        "    }\n" +
                        "  }\n" +
                        "}\n";

        MessageType parsed = parseMessageType(message);
        MessageType expected = buildMessage()
                .optionalGroup().as(MAP)
                .repeatedGroup().as(MAP_KEY_VALUE)
                .required(BINARY).as(UTF8).named("key")
                .required(INT32).named("value")
                .named("map")
                .named("aMap")
                .named("Message");

        System.out.println("expected == parsed:" + expected.equals(parsed));
        MessageType reparsed = parseMessageType(parsed.toString());
        System.out.println("expected == reparsed:" + expected.equals(reparsed));
    }

    @Test
    public void testLISTAnnotation() {
        //测试list注释
        String message =
                "message Message {\n" +
                        "  required group aList (LIST) {\n" +
                        "    repeated binary string (UTF8);\n" +
                        "  }\n" +
                        "}\n";

        MessageType parsed = parseMessageType(message);
        MessageType expected = buildMessage()
                .requiredGroup().as(LIST)
                .repeated(BINARY).as(UTF8).named("string")
                .named("aList")
                .named("Message");

        System.out.println("expected == parsed:" + expected.equals(parsed));
        MessageType reparsed = parseMessageType(parsed.toString());
        System.out.println("expected == reparsed:" + expected.equals(reparsed));
    }

    @Test
    public void testDecimalFixedAnnotation() {
        String message =
                "message DecimalMessage {\n" +
                        "  required FIXED_LEN_BYTE_ARRAY(4) aDecimal (DECIMAL(9,2));\n" +
                        "}\n";

        MessageType parsed = parseMessageType(message);
        MessageType expected = buildMessage()
                .required(FIXED_LEN_BYTE_ARRAY).length(4)
                .as(DECIMAL).precision(9).scale(2)
                .named("aDecimal")
                .named("DecimalMessage");

        assertEquals(expected, parsed);
        MessageType reparsed = parseMessageType(parsed.toString());
        assertEquals(expected, reparsed);
    }

    @Test
    public void testDecimalBinaryAnnotation() {
        String message =
                "message DecimalMessage {\n" +
                        "  required binary aDecimal (DECIMAL(9,2));\n" +
                        "}\n";

        MessageType parsed = parseMessageType(message);
        MessageType expected = buildMessage()
                .required(BINARY).as(DECIMAL).precision(9).scale(2)
                .named("aDecimal")
                .named("DecimalMessage");

        System.out.println("expected == parsed:" + expected.equals(parsed));
        MessageType reparsed = parseMessageType(parsed.toString());
        System.out.println("expected == reparsed:" + expected.equals(reparsed));
    }

    /**
     * 日期类注释
     */
    @Test
    public void testTimeAnnotations() {
        String message = "message TimeMessage {" +
                "  required int32 date (DATE);" +
                "  required int32 time (TIME_MILLIS);" +
                "  required int64 timestamp (TIMESTAMP_MILLIS);" +
                "  required FIXED_LEN_BYTE_ARRAY(12) interval (INTERVAL);" +
                "  required int32 newTime (TIME(MILLIS,true));" +
                "  required int64 nanoTime (TIME(NANOS,true));" +
                "  required int64 newTimestamp (TIMESTAMP(MILLIS,false));" +
                "  required int64 nanoTimestamp (TIMESTAMP(NANOS,false));" +
                "}\n";

        MessageType parsed = MessageTypeParser.parseMessageType(message);
        MessageType expected = Types.buildMessage()
                .required(INT32).as(DATE).named("date")
                .required(INT32).as(TIME_MILLIS).named("time")
                .required(INT64).as(TIMESTAMP_MILLIS).named("timestamp")
                .required(FIXED_LEN_BYTE_ARRAY).length(12).as(INTERVAL).named("interval")
                .required(INT32).as(timeType(true, MILLIS)).named("newTime")
                .required(INT64).as(timeType(true, NANOS)).named("nanoTime")
                .required(INT64).as(timestampType(false, MILLIS)).named("newTimestamp")
                .required(INT64).as(timestampType(false, NANOS)).named("nanoTimestamp")
                .named("TimeMessage");

        System.out.println("expected == parsed:" + expected.equals(parsed));
        MessageType reparsed = parseMessageType(parsed.toString());
        System.out.println("expected == reparsed:" + expected.equals(reparsed));
    }

    /**
     * 无符号、有符号整型注释
     */
    @Test
    public void testIntAnnotations() {
        String message = "message IntMessage {" +
                "  required int32 i8 (INT_8);" +
                "  required int32 i16 (INT_16);" +
                "  required int32 i32 (INT_32);" +
                "  required int64 i64 (INT_64);" +
                "  required int32 u8 (UINT_8);" +
                "  required int32 u16 (UINT_16);" +
                "  required int32 u32 (UINT_32);" +
                "  required int64 u64 (UINT_64);" +
                "}\n";

        MessageType parsed = MessageTypeParser.parseMessageType(message);
        MessageType expected = Types.buildMessage()
                .required(INT32).as(INT_8).named("i8")
                .required(INT32).as(INT_16).named("i16")
                .required(INT32).as(INT_32).named("i32")
                .required(INT64).as(INT_64).named("i64")
                .required(INT32).as(UINT_8).named("u8")
                .required(INT32).as(UINT_16).named("u16")
                .required(INT32).as(UINT_32).named("u32")
                .required(INT64).as(UINT_64).named("u64")
                .named("IntMessage");

        System.out.println("expected == parsed:" + expected.equals(parsed));
        MessageType reparsed = parseMessageType(parsed.toString());
        System.out.println("expected == reparsed:" + expected.equals(reparsed));
    }

    @Test
    public void testIntegerAnnotations() {
        String message = "message IntMessage {" +
                "  required int32 i8 (INTEGER(8,true));" +
                "  required int32 i16 (INTEGER(16,true));" +
                "  required int32 i32 (INTEGER(32,true));" +
                "  required int64 i64 (INTEGER(64,true));" +
                "  required int32 u8 (INTEGER(8,false));" +
                "  required int32 u16 (INTEGER(16,false));" +
                "  required int32 u32 (INTEGER(32,false));" +
                "  required int64 u64 (INTEGER(64,false));" +
                "}\n";

        MessageType parsed = MessageTypeParser.parseMessageType(message);
        MessageType expected = Types.buildMessage()
                .required(INT32).as(intType(8, true)).named("i8")
                .required(INT32).as(intType(16, true)).named("i16")
                .required(INT32).as(intType(32, true)).named("i32")
                .required(INT64).as(intType(64, true)).named("i64")
                .required(INT32).as(intType(8, false)).named("u8")
                .required(INT32).as(intType(16, false)).named("u16")
                .required(INT32).as(intType(32, false)).named("u32")
                .required(INT64).as(intType(64, false)).named("u64")
                .named("IntMessage");

        System.out.println("expected == parsed:" + expected.equals(parsed));
        MessageType reparsed = parseMessageType(parsed.toString());
        System.out.println("expected == reparsed:" + expected.equals(reparsed));
    }

    /**
     * json、bsosn类型
     */
    @Test
    public void testEmbeddedAnnotations() {
        String message = "message EmbeddedMessage {" +
                "  required binary json (JSON);" +
                "  required binary bson (BSON);" +
                "}\n";

        MessageType parsed = MessageTypeParser.parseMessageType(message);
        MessageType expected = Types.buildMessage()
                .required(BINARY).as(JSON).named("json")
                .required(BINARY).as(BSON).named("bson")
                .named("EmbeddedMessage");

        System.out.println("expected == parsed:" + expected.equals(parsed));
        MessageType reparsed = parseMessageType(parsed.toString());
        System.out.println("expected == reparsed:" + expected.equals(reparsed));
    }
```


- 写文件示例：


```Java
parquetWriter2("test/parquet-book3.parquet", "book2");


//示例1，旧版new ParquetWriter()
static void parquetWriter2(String outPath, String MessageName) throws IOException {
        File file = new File(outPath);
        if (file.exists()) {
            file.delete();
        }
				//获取book2的schema内容
        String message = ReadXMLUtil.getProperty("queryxml/demo.xml", MessageName);
  			//解析schema字符串为MessageType
        MessageType schema = MessageTypeParser.parseMessageType(message);
        GroupFactory factory = new SimpleGroupFactory(schema);
 
        Path path = new Path(outPath);
        Configuration configuration = new Configuration();
        GroupWriteSupport writeSupport = new GroupWriteSupport();
        GroupWriteSupport.setSchema(schema, configuration);
        ParquetWriter<Group> writer = new ParquetWriter<Group>(path, configuration, writeSupport);
        Random r = new Random();
        for (int i = 0; i < 2; i++) {
            Group group = factory.newGroup()
                    .append("bookName", "青山")
                    .append("market", true)
                    .append("price", 10d);

            Group tmpG = group.addGroup("author");
            tmpG.add("name", "风之子");
            tmpG.add("age", 20+i);
            tmpG.add("nick", "zero");

            writer.write(group);
        }
		writer.close();
        System.out.println("write end");
        
    }


//示例2:新版ParquetWriter.builder

static void createDataFile() throws Exception {
    File file = temp.newFile("test.parquet");
    this.path = new Path(file.toString());

    MessageType type = Types.buildMessage()
        .required(INT64).named("id")
        .required(BINARY).as(UTF8).named("data")  //字段名、编码、属性、类型
        .named("test");   //message 的名称

    SimpleGroupFactory factory = new SimpleGroupFactory(type);

        /**
      更多的ParquetWriter设置，详见ParquetWriter.Builder 抽象类
      
      ParquetFileWriter.Mode: 2种创建文件模式 CREATE,OVERWRITE
      ParquetProperties.WriterVersion：2种写入构造器版本 PARQUET_1_0，PARQUET_2_0
      CompressionCodecName：7种方式
          UNCOMPRESSED, 不压缩
          SNAPPY    (".snappy")
          GZIP      (".gz")
          LZO       (".lzo")
          BROTLI    (".br"),
          LZ4       (".lz4"),
          ZSTD      (".zstd"); 
         */
     ParquetWriter<Group> writer = ExampleParquetWriter.builder(path)
                .withWriteMode(ParquetFileWriter.Mode.OVERWRITE)   //创建文件的模式
                .withWriterVersion(ParquetProperties.WriterVersion.PARQUET_2_0)  //设置构造器版本
                .withCompressionCodec(CompressionCodecName.LZ4)   //指定压缩编码器
//                .withRowGroupSize(102400)  //指定行组大小(以字节为单位)
//                .withPageSize(1024)     //设置page页数据大小
//                .withPageRowCountLimit(1024)   //设置page页中行数大小
//                .withDictionaryPageSize(1024)   //设置字典页大小
                .withConf(configuration) //指定配置
                .withType(schema) //指定schema
                .build();
    
    try {
      for (long i = 0; i < 1000; i += 1) {
        Group g = factory.newGroup();
        g.add(0, i);
        g.add(1, "data-" + i);
        writer.write(g);
      }
    } finally {
      writer.close();
    }
  }
```

目前一些测试结果：

```java
1、required 属性定义的字段，写入时必须定义有值，否则出错
2、repeated group 属性定义的author字段，追加多个group.addGroup("author")，在一行数据中 author字段内容可以重复
例如：
bookName: 青山
market: true
price: 10.0
author
  name: 风之子
  age: 20
  nick: 
author
  name: 风之子
  age: 20
  nick: zero
    
required group属性定义的复杂字段，当追加多个group.addGroup("author")时，重复的数据会另占一行，数据结构如下：
    
bookName: 青山
market: true
price: 10.0
author
  name: 风之子
  age: 20
  nick: 
 
bookName: 青山
market: true
price: 10.0
author
  name: 风之子
  age: 20
  nick: 
```

压缩数据文件大小示例：
```
原始数据json: 275 MB
gzip.parquet: 7.17 MB
Lz4.parquet: 21.6 MB
lzo.parquet: 17.1 MB
snappy.parquet: 20.0 MB
UNCOMPRESSED.parquet: 85.3 MB
```

- 读取文件示例：

```java
 //旧版：构造方法弃用
 static void parquetReader(String inPath) throws Exception {
        GroupReadSupport readSupport = new GroupReadSupport();
        ParquetReader<Group> reader = new ParquetReader<Group>(new Path(inPath), readSupport);
        Group line = null;
        while ((line = reader.read()) != null) {
            System.out.println(line.toString());
        }
        reader.close();
        System.out.println("读取结束");
    }

 //新版：使用 ParquetReader.builder 构建，
 //GroupReadSupport是parquet-hadoop的一个example类，后期自定义实现ReadSupport
  static void parquetReaderV2(String inPath) throws Exception {
        GroupReadSupport readSupport = new GroupReadSupport();
        Builder<Group> reader = ParquetReader.builder(readSupport, new Path(inPath));
        ParquetReader<Group> build = reader.build();

        Group line = null;
        while ((line = build.read()) != null) {
            System.out.println(line.toString());
        }
        build.close();
        System.out.println("读取结束");
    }
```

- 获取文件MessageType

```JAVA
 //获取schema
   public static void getSchema(String inpath) throws IOException {
        Configuration hdfsConfiguration = new Configuration();
      	//默认读本地路径
				//hdfsConfiguration.set(FileSystem.FS_DEFAULT_NAME_KEY, "hdfs://127.0.0.1:9000");
        MessageType newMessageType = getMessageType(new Path(inpath), hdfsConfiguration);
        System.out.println(newMessageType);
    }


    //hdfs  获取文件的message type
    public static MessageType getMessageType(Path path, Configuration configuration) throws IOException {
        HadoopInputFile hadoopInputFile = HadoopInputFile.fromPath(path, configuration);
        ParquetFileReader parquetFileReader = ParquetFileReader.open(hadoopInputFile, ParquetReadOptions.builder().build());
        ParquetMetadata metaData = parquetFileReader.getFooter();
        MessageType schema = metaData.getFileMetaData().getSchema();
        //记得关闭
        parquetFileReader.close();
        return schema;
    }
```

- 数据结构展开：

```java
public static void printGroup(Group group, GroupType schema) {
        //group 相当于parquet中的一行
        //GroupType 其实就是 parquet message
        //GroupType schema = group.getType();
        //获取此schema的字段数
        int columnNumber = schema.getFieldCount();
        for (int columnIndex = 0; columnIndex < columnNumber; columnIndex++) {
            //获取column的类型
            Type columnType = schema.getType(columnIndex);
            //获取columnName
            String cloumnName = columnType.getName();
            //获取重复的字段数
            int ColumnCount = group.getFieldRepetitionCount(cloumnName);
            if (ColumnCount > 0) {
                //判断属性
                //columnType.isRepetition(Type.Repetition.REPEATED)
                System.out.println(columnType.getRepetition() + "   " + columnType.getName() + ":");
                //基本类型
                if(columnType.isPrimitive()){
                    for (int valueIndex = 0; valueIndex < ColumnCount; valueIndex++) {

                        PrimitiveTypeName columnCType = columnType.asPrimitiveType().getPrimitiveTypeName();
                        if (columnCType.javaType.equals(PrimitiveTypeName.BINARY.javaType)) {
                            System.out.println(group.getString(columnType.getName(), valueIndex));

                        } else if (columnCType.javaType.equals(PrimitiveTypeName.INT64.javaType)) {
                            System.out.println(group.getLong(columnType.getName(), valueIndex));

                        } else if (columnCType.javaType.equals(PrimitiveTypeName.INT32.javaType)) {
                            System.out.println(group.getInteger(columnType.getName(), valueIndex));

                        } else if (columnCType.javaType.equals(PrimitiveTypeName.FIXED_LEN_BYTE_ARRAY.javaType)) {
                            //待测
                            System.out.println(group.getDouble(columnType.getName(), valueIndex));

                        } else if (columnCType.javaType.equals(PrimitiveTypeName.DOUBLE.javaType)) {
                            System.out.println(group.getDouble(columnType.getName(), valueIndex));

                        } else if (columnCType.javaType.equals(PrimitiveTypeName.INT96.javaType)) {
                            System.out.println(group.getInt96(columnType.getName(), valueIndex));

                        } else if (columnCType.javaType.equals(PrimitiveTypeName.BOOLEAN.javaType)) {
                            System.out.println(group.getBoolean(columnType.getName(), valueIndex));

                        } else if (columnCType.javaType.equals(PrimitiveTypeName.FLOAT.javaType)) {
                            System.out.println(group.getFloat(columnType.getName(), valueIndex));
                        }

                    }
                }else{
                    //group类型
                    GroupType childGroupSchema = columnType.asGroupType();
                    for (int index = 0; index < ColumnCount; index++) {
                        //嵌套
                        Group childGroup = group.getGroup(columnType.getName(), index);
                        printGroup(childGroup, childGroupSchema);
                    }
                }
            }
        }
    }
```



- 谓词下推

```
!!!注意!!!
被repeated 标时的属性字段（基本类型和group类型），不支持过滤：
 FilterPredicates do not currently support repeated columns. Column XXX is repeated.
```

示例：

```
schema：
<message name="message2">
        message Pair {
        required binary city (UTF8);
        required binary ip (UTF8);
        optional binary area (UTF8);
        optional group time {
            required int32 ttl;
            repeated binary ttl2;
            optional group tmp{
                required int32 ty;
                required int64 phone;
                required boolean tp;
            }
          }
  }
```



```JAVA
//普通过滤
/**
     * 测试，映射和筛选
     */
    public static void testFilter(String inPath, String MessageName) throws IOException {
        Configuration conf = new Configuration();
        GroupReadSupport readSupport = new GroupReadSupport();
        Builder<Group> reader = ParquetReader.builder(readSupport, new Path(inPath));

        String message = ReadXMLUtil.getProperty("queryxml/demo.xml", MessageName);
        MessageType schema = MessageTypeParser.parseMessageType(message);

        /**
         * 测试效果：不支持repated属性
         */
        BinaryColumn city = FilterApi.binaryColumn("city");
        IntColumn time_ttl = FilterApi.intColumn("time.ttl");
        IntColumn time_tmp_ty = FilterApi.intColumn("time.tmp.ty");
        LongColumn time_tmp_phone = FilterApi.longColumn("time.tmp.phone");
        BooleanColumn time_tmp_tp = FilterApi.booleanColumn("time.tmp.tp");
        BinaryColumn area = FilterApi.binaryColumn("area");

        //等于
        FilterPredicate predicateCity = eq(city, Binary.fromString("南京"));
        FilterPredicate predicateTtl = eq(time_ttl, 6);
        FilterPredicate predicateTy = eq(time_tmp_ty, 7);
        FilterPredicate predicatePhone = eq(time_tmp_phone, 100000l);
        FilterPredicate predicateTpEq = eq(time_tmp_tp, true);

        //不等于
        FilterPredicate predicateAreaNotEq = notEq(area, null);

      	//非
        FilterPredicate predicateAreaNot = not(predicateTpEq);

        //大于&&大于等于
        FilterPredicate predicatePhoneGt = gt(time_tmp_phone, 100000l);
        FilterPredicate predicatePhoneGtEq = gtEq(time_tmp_phone, 100000l);

        //小于&&小于等于
        FilterPredicate predicateTylt = lt(time_tmp_ty, 6);
        FilterPredicate predicateTyltEq = ltEq(time_tmp_ty, 6);

        //and、or连接
        FilterPredicate predicateAnd = and(predicatePhoneGt, predicateTylt);
        FilterPredicate predicateAndTp = and(predicateTpEq, predicateAnd);

        FilterPredicate predicateOr = or(predicateCity, predicateTtl);

        //获取左右连接
        FilterPredicate left = ((And) predicateAnd).getLeft();
        FilterPredicate right = ((And) predicateAnd).getLeft();
//        System.out.println(left instanceof Eq);


        //自定义过滤
        //城市以 "南" 作为开头的
        FilterPredicate predicateCityStatWithN = FilterApi.userDefined(city, StartWithN.class);

        HashSet<Long> filterSet = new HashSet<Long>();
        filterSet.add(100006l);
        filterSet.add(100010l);
        filterSet.add(100016l);

        FilterPredicate predicatePhoneSetInfilter = FilterApi.userDefined(time_tmp_phone, new SetInFilter(filterSet));

        //获取filter，方式一
        Filter filter1 = FilterCompat.NOOP;
        Filter filter2 = FilterCompat.get(predicateCityStatWithN);
        //获取filter，方式二
        ParquetInputFormat.setFilterPredicate(conf, predicateCityStatWithN);
        Filter filter = ParquetInputFormat.getFilter(conf);

        //添加过滤条件
        ParquetReader<Group> build = reader.withConf(conf)
                .withFilter(filter)
                .build();

        //输出，全部or部分模式
        Group line = null;
        while ((line = build.read()) != null) {
            System.out.println("\n\n---------------");
            printGroup(line, schema);
        }
        build.close();
    }
```



```JAVA
//自定义过滤1
public class StartWithN extends UserDefinedPredicate<Binary> {

    /* 返回true保留该值的记录，返回false删除它。
     该方法将处理返回该用户定义谓词是否满足 自定义的值
     */
    @Override
    public boolean keep(Binary value) {
        if (value == null) {
            return false;
        }
        return value.toStringUsingUTF8().startsWith("南");
    }


    /**
     给定关于一组记录的信息(例如，最小值和最大值)，返回true以删除该组中的所有记录，返回false以保留它们以供进一步检查。
     在这里返回false将导致记录被加载，每个值将被传递给{@link #keep}以做出最终决定。

     如果只想通过{keep}方法访问每条记录，那么总返回false，
  
     statistics用于列的统计信息
     如果统计信息描述的值都不能与谓词匹配，则返回true
     */
    @Override
    public boolean canDrop(Statistics<Binary> statistics) {
        return false;
    }


    /**
     与{@link #canDrop}相同，除了这个方法描述了这个谓词的逻辑逆行为。
     如果这个谓词被传递给not()操作符，
     然后这个方法将被调用，而不是{@link #canDrop}在这里总是返回false是安全的，
     如果你只是想通过{@link #keep}方法访问每条记录，
     如果可以的话，在这里删除整块的记录会更有效率。
     它可能是有效的，简单地返回!canDrop(统计)，但并不总是这样的情况。
     */
    @Override
    public boolean inverseCanDrop(Statistics<Binary> statistics) {
        return false;
    }

}

```



```JAVA
/**
	 自定义过滤2
 * UserDefinedPredicate<Long>：其中的Long 为过滤的字段类型
 */
public class SetInFilter extends UserDefinedPredicate<Long> implements Serializable {

    private HashSet<Long> hSet;

    public SetInFilter(HashSet<Long> phSet) {
        hSet = phSet;
    }

    //如果value在hset中，则返回
    @Override
    public boolean keep(Long value) {
        if (value == null) {
            return false;
        }
        return hSet.contains(value);
    }

    @Override
    public boolean canDrop(Statistics<Long> statistics) {
        return false;
    }

    @Override
    public boolean inverseCanDrop(Statistics<Long> statistics) {
        return false;
    }
}
```



- 读取部分模式


```JAVA
//完整schema
<message name="message2">
        message Pair {
        required binary city (UTF8);
        required binary ip (UTF8);
        optional binary area (UTF8);
        optional group time {
            required int32 ttl;
            repeated binary ttl2;
            optional group tmp{
                required int32 ty;
                required int64 phone;
                required boolean tp;
            }
          }
        }
</message>

//部分
<message name="message3">
        message Pair {
        required binary city (UTF8);
        optional binary area (UTF8);
        optional group time {
            required int32 ttl;
            optional group tmp{
                required int32 ty;
                }
            }
        }
</message>

public static void parquetReaderV2AndSchema(String inPath, String MessageName) throws Exception {
        GroupReadSupport readSupport = new GroupReadSupport();
        Builder<Group> reader = ParquetReader.builder(readSupport, new Path(inPath));
        ParquetReader<Group> build = reader.build();

        String message = ReadXMLUtil.getProperty("queryxml/demo.xml", MessageName);
        MessageType schema = MessageTypeParser.parseMessageType(message);
        Group line = null;
        while ((line = build.read()) != null) {
            System.out.println("\n\n---------------");
            printGroup(line, schema);
        }
        build.close();
        System.out.println("读取结束");

 }

//调用示例：
parquetReaderV2AndSchema("test/parquet-out2.parquet", "message3");
```



- parquet文件合并示例


```JAVA
private static void mergeParquet(String dir) throws Exception {
        MessageType messageType = checkSchemaSame(dir);
        //文件目录中的文件MessageType不一致
        if (messageType == null) {
            return;
        }

        List<Path> parquetPaths = getParquetPaths(dir);

        String dest = dir + "/merge-" + System.currentTimeMillis() + ".parquet";
        Path destPath = new Path(dest);
        ParquetWriter parquetWriter = getParquetWriter(messageType, destPath);
        ParquetReader<Group> parquetReader;
        Group group;
        for (Path path : parquetPaths) {
            parquetReader = getParquetReader(path);
            while ((group = parquetReader.read()) != null) {
                parquetWriter.write(group);
            }
        }
        parquetWriter.close();
        if (fileSystem.exists(destPath)) {
            FileStatus fileStatus = fileSystem.getFileStatus(destPath);
            if (fileStatus.getLen() <= 1024) {
                System.err.println(dir + "文件内容小于1024字节");
            } else {
                for (Path path : parquetPaths) {
                    fileSystem.delete(path, false);
                }
            }
        }
    }
```


