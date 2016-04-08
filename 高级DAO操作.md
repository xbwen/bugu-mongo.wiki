AdvancedDao是BuguDao的子类，它主要提供：

(1) 统计功能。

(2) Aggregation功能。

(3) MapReduce功能。

## 统计
AdvancedDao提供如下常用的统计功能，它们都是基于Aggregation实现的。
```
public double max(String key)

public double max(String key, BuguQuery query)

public double min(String key)

public double min(String key, BuguQuery query)

public double sum(String key)

public double sum(String key, BuguQuery query)

public double average(String key)

public double average(String key, BuguQuery query)
```
示例代码：
```
//继承自AdvancedDao
public class FooDao extends AdvancedDao<Foo>{
    public FooDao(){
        super(Foo.class);
    }
}

FooDao dao = new FooDao();
double d = dao.max("embed.x");
```


## Aggregation
bugu-mongo框架使用BuguAggregation类来实现aggregate的功能，其用法与BuguQuery类似。

得到一个BuguAggregation实例：
```
AdvancedDao<MockEntity> dao = ...
BuguAggregation agg = dao.aggregate();
```
BuguAggregation包括如下方法：
```
/*pipeline方法*/

public BuguAggregation lookup(DBObject dbo)

public BuguAggregation lookup(String jsonString)

public BuguAggregation lookup(Lookup lookup)

public BuguAggregation project(DBObject dbo)

public BuguAggregation project(String jsonString)

public BuguAggregation projectInclude(String... fields)

public BuguAggregation project(String key, Object val)

public BuguAggregation match(String key, Object value)

public BuguAggregation match(DBObject dbo)

public BuguAggregation match(BuguQuery query)

public BuguAggregation limit(int n)

public BuguAggregation skip(int n)

public BuguAggregation unwind(String field)

public BuguAggregation geoNear(DBObject dbo)

public BuguAggregation geoNear(String jsonString)

public BuguAggregation geoNear(GeoNearOptions options)

public BuguAggregation group(DBObject dbo)

public BuguAggregation group(String jsonString)

public BuguAggregation sort(String jsonString)

public BuguAggregation sort(DBObject dbo)

public BuguAggregation out(String target)

/*返回结果*/

public Iterable<DBObject> results()
```
一段代码示例如下：
```
AdvancedDao<MockEntity> dao = new AdvancedDao<MockEntity>(MockEntity.class);
DBObject match = dao.query().greaterThanEquals("score", 60).getCondition();
DBObject group = new BasicDBObject();
group.put("_id", null);
group.put("average", new BasicDBObject("$avg", "$score"));
Iterable<DBObject> results = dao.aggregate().match(match).group(group).results();
DBObject dbo = results[0];
System.out.println(dbo.get("average"));
```
project和group等方法，其参数不仅支持DBObject，而且还支持JSON字符串。例如：
```
BuguAggregation agg = dao.aggregate();
agg.group("{_id:'$author', count:{$sum:1}}");
agg.sort("{count:-1}");
Iterable<DBObject> it = agg.results();
```
### ExpressionBuilder
为了方便编写聚合代码，bugu-mongo提供了ExpressionBuilder类，用于创建不同的expression表达式。最常用的2个是BooleanBuilder和CondBuilder。

例如，我们需要把图书的价格进行阶梯统计，1-10为一个阶梯，10-20为一个阶梯，20-30为一个阶梯，然后计算出每个阶梯的图书数量：
```
BookDao dao = new BookDao();
        
BuguAggregation agg = dao.aggregate();
        
DBObject cond1 = ExpressionBuilder.cond().ifCondition("{'$lte':['$price', 10]}").thenValue(10).elseValue("$price").build();
        
DBObject bool2 = ExpressionBuilder.bool().and("{'$gt':['$price', 10]}", "{'$lte':['$price', 20]}").build();
DBObject cond2 = ExpressionBuilder.cond().ifCondition(bool2).thenValue(20).elseValue("$price").build();
        
DBObject bool3 = ExpressionBuilder.bool().and("{'$gt':['$price', 20]}", "{'$lte':['$price', 30]}").build();
DBObject cond3 = ExpressionBuilder.cond().ifCondition(bool3).thenValue(30).elseValue("$price").build();
        
agg.project("price", cond1);
agg.project("price", cond2);
agg.project("price", cond3);
        
agg.group("{_id:'$price', count:{$sum:1}}");
        
Iterable<DBObject> it = agg.results();
for(DBObject dbo : it){
    System.out.print(dbo.get("_id"));
    System.out.print(" : ");
    System.out.println(dbo.get("count"));
}
```
更多的BuguAggregation的使用示例，请参考项目源代码中的单元测试部分。

## MapReduce

AdvancedDao提供了对MapReduce的支持。但鉴于MongoDB的MapReduce性能不是很理想，如果您的数据量非常庞大，请谨慎使用。

AdvancedDao中MapReduce相关的方法包括：
```
public Iterable<DBObject> mapReduce(MapReduceCommand cmd)

public Iterable<DBObject> mapReduce(String map, String reduce)

public Iterable<DBObject> mapReduce(String map, String reduce, DBObject query) 

public Iterable<DBObject> mapReduce(String map, String reduce, String outputTarget, MapReduceCommand.OutputType outputType, DBObject sort, DBObject query)

public Iterable<DBObject> mapReduce(String map, String reduce, String outputTarget, MapReduceCommand.OutputType outputType, DBObject sort, int pageNum, int pageSize, DBObject query)
```