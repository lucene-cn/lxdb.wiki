# parquet on lucene的技术说明

嵌套格式的写入例子
<pre>
static void parquetwriter(string outpath,string inpath) throws ioexception{
    messagetype schema = messagetypeparser.parsemessagetype("message pair {\n" +
        " required binary city (utf8);\n" +
        " required binary ip (utf8);\n" +
        " repeated group time {\n"+
        　　" required int32 ttl;\n"+
        　　 " required binary ttl2;\n"+
        "}\n"+
       "}");
    groupfactory factory = new simplegroupfactory(schema);
    path path = new path(outpath);
    configuration configuration = new configuration();
    groupwritesupport writesupport = new groupwritesupport();
    writesupport.setschema(schema,configuration);
    parquetwriter<group> writer = new parquetwriter<group>(path,configuration,writesupport);
　　　　//把本地文件读取进去，用来生成parquet格式文件
    bufferedreader br =new bufferedreader(new filereader(new file(inpath)));
    string line="";
    random r=new random();
    while((line=br.readline())!=null){
      string[] strs=line.split("\\s+");
      if(strs.length==2) {
        group group = factory.newgroup()
            .append("city",strs[0])
            .append("ip",strs[1]);
        group tmpg =group.addgroup("time");
        tmpg.append("ttl", r.nextint(9)+1);
        tmpg.append("ttl2", r.nextint(9)+"_a");
        writer.write(group);
      }
    }
    system.out.println("write end");
    writer.close();
  }
}
</pre>