<div class="iteye-blog-content-contain">
<div>
<ul>
<li><a href="#Tddl_Optimizer-%E8%83%8C%E6%99%AF">背景</a></li>
<li><a href="#Tddl_Optimizer-%E5%B7%A5%E4%BD%9C%E5%8E%9F%E7%90%86">工作原理</a></li>
<li><a href="#Tddl_Optimizer-%E6%9E%84%E5%BB%BA%E8%AF%AD%E6%B3%95%E6%A0%91">构建语法树</a></li>
<ul>
<li><a href="#Tddl_Optimizer-%E5%85%83%E6%95%B0%E6%8D%AE">元数据</a></li>
<li><a href="#Tddl_Optimizer-%E6%8A%BD%E8%B1%A1%E8%AF%AD%E6%B3%95%E6%A0%91">抽象语法树</a></li>
<ul>
<li><a href="#Tddl_Optimizer-Sql%E4%BE%8B%E5%AD%90">Sql例子</a></li>
</ul>
</ul>
<li><a href="#Tddl_Optimizer-%E4%BC%98%E5%8C%96%E9%80%BB%E8%BE%91">优化逻辑</a></li>
<ul>
<li><a href="#Tddl_Optimizer-%E9%A2%84%E5%A4%84%E7%90%86%E4%BC%98%E5%8C%96">预处理优化</a></li>
<ul>
<li><a href="#Tddl_Optimizer-Join%E9%A2%84%E5%A4%84%E7%90%86%26nbsp%3B">Join预处理&nbsp;</a></li>
<li><a href="#Tddl_Optimizer-Filter%E9%A2%84%E5%A4%84%E7%90%86">Filter预处理</a></li>
</ul>
<li><a href="#Tddl_Optimizer-%E4%B8%8B%E6%8E%A8%E4%BC%98%E5%8C%96%26nbsp%3B">下推优化&nbsp;</a></li>
<ul>
<li><a href="#Tddl_Optimizer-Filter%E4%B8%8B%E6%8E%A8">Filter下推</a></li>
<li><a href="#Tddl_Optimizer-Order%E4%B8%8B%E6%8E%A8">Order下推</a></li>
<li><a href="#Tddl_Optimizer-%E5%85%83%E6%95%B0%E6%8D%AE%E4%B8%8B%E6%8E%A8">元数据下推</a></li>
</ul>
<li><a href="#Tddl_Optimizer-%E7%B4%A2%E5%BC%95%E4%BC%98%E5%8C%96%26nbsp%3B">索引优化&nbsp;</a></li>
<ul>
<li><a href="#Tddl_Optimizer-%E4%BA%8C%E7%BA%A7%E7%B4%A2%E5%BC%95">二级索引</a></li>
<li><a href="#Tddl_Optimizer-%E7%B4%A2%E5%BC%95%E9%80%89%E6%8B%A9">索引选择</a></li>
<li><a href="#Tddl_Optimizer-Filter%E6%8B%86%E5%88%86">Filter拆分</a></li>
</ul>
<li><a href="#Tddl_Optimizer-Join%E4%BC%98%E5%8C%96">Join优化</a></li>
<ul>
<li><a href="#Tddl_Optimizer-Join%E7%AD%96%E7%95%A5%E9%80%89%E6%8B%A9">Join策略选择</a></li>
<li><a href="#Tddl_Optimizer-%E4%BA%8C%E7%BA%A7%E7%B4%A2%E5%BC%95join%E4%BC%98%E5%8C%96">二级索引join优化</a></li>
<li><a href="#Tddl_Optimizer-Join%E9%A1%BA%E5%BA%8F%E9%80%89%E6%8B%A9">Join顺序选择</a></li>
</ul>
<li><a href="#Tddl_Optimizer-Shard%E8%AE%A1%E7%AE%97%28%E5%88%86%E5%BA%93%E5%88%86%E8%A1%A8%29%26nbsp%3B">Shard计算(分库分表)&nbsp;</a></li>
<ul>
<li><a href="#Tddl_Optimizer-MergeNode%E6%9E%84%E9%80%A0">MergeNode构造</a></li>
<li><a href="#Tddl_Optimizer-%E8%8A%82%E7%82%B9%E4%B8%8B%E6%8E%A8">节点下推</a></li>
</ul>
<li><a href="#Tddl_Optimizer-%E7%89%B9%E6%AE%8A%E5%9C%BA%E6%99%AF%E4%BC%98%E5%8C%96%26nbsp%3B">特殊场景优化&nbsp;</a></li>
<ul>
<li><a href="#Tddl_Optimizer-%E5%88%86%E5%BA%93limit">分库limit</a></li>
<li><a href="#Tddl_Optimizer-%E5%88%86%E5%BA%93Avg">分库Avg</a></li>
<li><a href="#Tddl_Optimizer-%E5%88%86%E5%BA%93sum%28id1%29%26nbsp%3Bsum%28id2%29">分库sum(id1) + &nbsp;sum(id2)</a></li>
<li><a href="#Tddl_Optimizer-%E5%88%86%E5%BA%93distinct%28name%29">分库distinct(name)</a></li>
<li><a href="#Tddl_Optimizer-%E5%88%86%E5%BA%93count%28distinctname%29">分库count(distinct name)</a></li>
</ul>
</ul>
<li><a href="#Tddl_Optimizer-%E7%94%9F%E6%88%90%E6%89%A7%E8%A1%8C%E8%AE%A1%E5%88%92">生成执行计划</a></li>
<li><a href="#Tddl_Optimizer-%E5%AE%9E%E4%BE%8B%E5%88%86%E6%9E%90">实例分析</a></li>
</ul>
</div>
<h1><a name="Tddl_Optimizer-%E8%83%8C%E6%99%AF"></a>背景</h1>
<p style="font-size: 14px;">&nbsp; &nbsp;优化器是做为数据库中相对比较核心的一个组件，其主要作用就是根据当前数据的一些特性，调整用户提交的sql，期望以最小成本完成用户提交sql相同语义的操作. &nbsp;</p>
<p style="font-size: 14px;">其他数据库优化器相关文档</p>
<ul>
<li>mysql &nbsp;: &nbsp;&nbsp;<a href="http://dev.mysql.com/doc/refman/5.6/en/optimization.html">http://dev.mysql.com/doc/refman/5.6/en/optimization.html</a></li>
<li>derby &nbsp;: &nbsp;&nbsp;<a href="http://db.apache.org/derby/docs/10.0/manuals/tuning/perf45.html">http://db.apache.org/derby/docs/10.0/manuals/tuning/perf45.html</a></li>
</ul>
<h1><a name="Tddl_Optimizer-%E5%B7%A5%E4%BD%9C%E5%8E%9F%E7%90%86"></a>工作原理</h1>
<p><img src="http://dl2.iteye.com/upload/attachment/0093/4511/02d4cb2d-f02e-33ff-8dac-3a0c684d79ce.jpg" alt="" width="710" height="256" /><br />&nbsp;</p>
<p>整个流程分为4步：</p>
<ol>
<li>根据用户输入的sql进行解析</li>
<li>基于sql解析结果构建抽象语法树</li>
<li>基于语法树结果，进行逻辑优化处理</li>
<li>基于优化后的语法树，构建出执行计划</li>
</ol>
<p>后续内容针对这几个步骤，分别展开介绍。目前sql解析使用现成的parser组件，不在本文的介绍范围.&nbsp;</p>
<p>&nbsp;</p>
<h1><a name="Tddl_Optimizer-%E6%9E%84%E5%BB%BA%E8%AF%AD%E6%B3%95%E6%A0%91"></a>构建语法树</h1>
<h2><a name="Tddl_Optimizer-%E5%85%83%E6%95%B0%E6%8D%AE"></a>元数据</h2>
<p><img src="http://dl2.iteye.com/upload/attachment/0093/4473/7d1a1b74-42da-35bf-ad85-3af47d518473.jpg" alt="" width="778" height="321" /><br />说明：</p>
<ul>
<li>所有sql中的expression都抽象为ISelectable对象，比如函数，select a from xxx , &nbsp;select (1+1)</li>
<li>所有条件表达式都抽象为IFunction对象，比如常量，二元比较操作符，函数等，select (1&gt;0), select 1 , &nbsp;select count(*) from xxx<br />aggregate : 聚合函数，输入一批记录，只输出一条记录。比如count , max , min , avg , sum<br />scalar : 标量函数，输入一条记录就会输出一条记录。比如常见的substring，length , add 等</li>
<li>IFilter用于标示一些二元比较操作符号，比如 a &gt; b , &nbsp;a &lt; &nbsp;b， a is null , a is true等 (目前常量也是做为一种IFilter)<br />column/value : &nbsp;左右操作列. &nbsp;operate: 操作符. &nbsp; &nbsp;<br />比如a &gt; b，此时column = a , &nbsp;value = b. &nbsp;operate = '&gt;'</li>
</ul>
<h2><a name="Tddl_Optimizer-%E6%8A%BD%E8%B1%A1%E8%AF%AD%E6%B3%95%E6%A0%91"></a>抽象语法树</h2>
<p><img src="http://dl2.iteye.com/upload/attachment/0093/4471/71f48cda-4a5c-3b43-a681-7104e68cb6c2.jpg" alt="" width="795" height="341" /></p>
<p>说明：</p>
<ul>
<li>DMLNode ： 标示常见的insert/update/delete/replace的相关操作</li>
<li>QueryTreeNode : &nbsp;标示query操作. &nbsp;</li>
</ul>
<p>query节点：</p>
<ul>
<li>TableNode : &nbsp; 一张物理数据表上的query操作</li>
<li>KVIndexNode : &nbsp;一张索引表上的query操作，任何一个TableNode都会转化为基于KVIndex的查询.&nbsp;</li>
<li>QueryNode : &nbsp;一张子查询的记录上的query操作，可以理解为子查询</li>
<li>JoinNode : &nbsp;两张表上的join query操作，包括inner join/left join/right join/outer join/cross join.&nbsp;</li>
<li>MergeNode : &nbsp; 多张相同表上的聚合查询，一般用于分库分表查询的结果聚合，tddl特有。注意：不是对应于sql中的union，目前不支持union操作</li>
</ul>
<h3><a name="Tddl_Optimizer-Sql%E4%BE%8B%E5%AD%90"></a>Sql例子</h3>
<p>例子1：</p>
<p>&nbsp;</p>
<pre name="code" class="java">SELECT T.ID , LENGTH(NAME) AS LEN FROM TABLE1 T  WHERE ID=1</pre>
对应的抽象语法树：(TableNode)
<pre name="code" class="java">Query from TABLE1 as T
    whereFilter:TABLE1.ID = 1
    columns:[TABLE1.ID, LENGTH(NAME) as LEN]
</pre>
<p>&nbsp;</p>
<p>例子2:&nbsp;</p>
<pre name="code" class="java">SELECT * FROM TABLE1 A JOIN TABLE2 B ON A.ID=B.ID WHERE A.NAME=1</pre>
<p>对应的抽象语法树：(JoinNode)</p>
<pre name="code" class="java">Join
    joinFilter::[A.ID = B.ID]
    type:inner join
    whereFilter:A.NAME = 1
    columns:[A.ID, A.NAME, A.SCHOOL, B.ID, B.NAME, B.SCHOOL]
    strategy:NEST_LOOP_JOIN
    left:
        Query from TABLE1 as A
            columns:[TABLE1.ID, TABLE1.NAME, TABLE1.SCHOOL]
    right:
        Query from TABLE2 as B
            columns:[TABLE2.ID, TABLE2.NAME, TABLE2.SCHOOL]
</pre>
<p>&nbsp;</p>
<p>例子3:&nbsp;</p>
<pre name="code" class="java">SELECT NAME FROM (SELECT * FROM TABLE1 A WHERE A.ID=1) B ORDER BY NAME LIMIT 10</pre>
<p>对应的抽象语法树：(QueryNode)</p>
<pre name="code" class="java">SubQuery as B
    limitFrom:0
    limitTo:10
    orderBy:[OrderBy [columnName=B.NAME, direction=true]]
    columns:[B.NAME]
    from:
        Query from TABLE1 as B
            whereFilter:TABLE1.ID = 1
            isSubQuery:true
            columns:[TABLE1.ID, TABLE1.NAME, TABLE1.SCHOOL]
</pre>
<p>&nbsp;</p>
<h1><a name="Tddl_Optimizer-%E4%BC%98%E5%8C%96%E9%80%BB%E8%BE%91"></a>优化逻辑</h1>
<p>核心关键词：pushdown(下推)</p>
<p>尽可能让请求在底下执行，比如数据过滤和排序下推到存储上执行，这样在上层做聚合和计算操作代价相对会小. &nbsp;</p>
<p>&nbsp;</p>
<p>整个优化流程大致分为：</p>
<ol>
<li>预处理优化<br />a. &nbsp;join关系<br />b. &nbsp;filter条件</li>
<li>下推优化<br />a. &nbsp;filter下推<br />b. &nbsp;order下推<br />c. &nbsp;元数据下推</li>
<li>索引优化<br />a. &nbsp;二级索引&nbsp;<br />b, &nbsp;索引选择<br />c. &nbsp;filter拆分&nbsp;&nbsp;</li>
<li>join优化<br />a. &nbsp;join策略选择<br />b. &nbsp;二级索引join优化<br />c. &nbsp;join顺序调整</li>
<li>shard计算(分库分表)<br />a. &nbsp;MergeNode构造<br />b. &nbsp;节点下推</li>
<li>特殊场景</li>
</ol>
<h2><a name="Tddl_Optimizer-%E9%A2%84%E5%A4%84%E7%90%86%E4%BC%98%E5%8C%96"></a>预处理优化</h2>
<h3><a name="Tddl_Optimizer-Join%E9%A2%84%E5%A4%84%E7%90%86%26nbsp%3B"></a>Join预处理&nbsp;</h3>
<p>1. &nbsp;right join调整为left join</p>
<p>&nbsp; &nbsp;可以将左表做为驱动表，下推order请求，方便做跨库join.</p>
<p>2. &nbsp;子查询转化为join</p>
<p>sql :</p>
<pre name="code" class="java">SELECT * FROM TABLE1 WHERE ID = (SELECT ID FROM TABLE2)</pre>
转化为：
<pre name="code" class="java">SELECT TABLE1.* FROM TABLE1 INNER JOIN TABLE2 ON TABLE1.ID = TABLE2.ID</pre>
<p>&nbsp;</p>
<p>sql:</p>
<pre name="code" class="java">SELECT * FROM TABLE1 WHERE ID IN (SELECT ID FROM TABLE2)</pre>
转华为：
<pre name="code" class="java">SELECT TABLE1.* FROM TABLE1 INNER JOIN TABLE2 ON TABLE1.ID = TABLE2.ID</pre>
<p>&nbsp;</p>
<h3><a name="Tddl_Optimizer-Filter%E9%A2%84%E5%A4%84%E7%90%86"></a>Filter预处理</h3>
<p>1. &nbsp;函数提前计算</p>
<ul>
<li>SELECT 1 + 1 , &nbsp;优化为SELECT 2</li>
<li>SELECT 1 = 1 , &nbsp;优化为SELECT 1</li>
<li>SELECT 0 = 1 , &nbsp;优化为SELECT 0&nbsp;</li>
</ul>
<p>2. &nbsp;判断永真/永假式,短化路径</p>
<p>比如:</p>
<ul>
<li>false or a = 1，优化为 a = 1</li>
<li>true or a = 1，优化为true</li>
<li>false and a =1 , 优化为EmptyResultFilterException异常</li>
<li>true and a = 1 , 优化为 a = 1</li>
<li>1 &nbsp;and a = 1， 优化为a = 1 &nbsp;(非0的常量值代表true，0值代表为false)</li>
</ul>
<p>3. &nbsp;调整下1 = id的列信息，优化为id = 1</p>
<p>几种case:&nbsp;</p>
<ul>
<li>1 &lt; a，优化为&nbsp;a &gt; 1&nbsp;</li>
<li>1 &lt;= a，优化为&nbsp;a &gt;= 1</li>
<li>1 &gt; a，优化为&nbsp;a &lt; 1</li>
<li>1 &gt;= a，优化为&nbsp;a &lt;= 1</li>
<li>其他情况，仅仅是交换下column/value的位置</li>
</ul>
<p>4. &nbsp;类型转化</p>
<p>几种case :&nbsp;</p>
<ul>
<li>a = '1' , &nbsp;如果a为bigint类型，会将'1'调整为Long.valueof(1)</li>
<li>a='2014-01-22 12:12:12'，如果a为Timestamp类型，会解析为时间类型</li>
</ul>
<p>ps. &nbsp;字段的类型信息，会通过加载数据库中的表结构进行获取，并转化为自己的模型：ColumnMeta中的DataType</p>
<p>&nbsp;</p>
<p>4. &nbsp;智能合并and/or的范围查询</p>
<p>几种case :&nbsp;</p>
<ul>
<li>1 &lt; A &lt;= 10 &nbsp;AND 2 &lt;= A &lt; 11, &nbsp;优化为&nbsp;2 &lt;= A &lt;= 10</li>
<li>1 &lt; A &nbsp;AND A &lt; 0 &nbsp;, &nbsp;优化为EmptyResultFilterException异常，(不可能有结果)</li>
<li>A &gt; 1 OR A &lt; 3，优化为true，永真式</li>
<li>A &gt; 1 OR A &gt; 3，优化为A &gt; 1</li>
<li>A &gt; 1 or A = 5， 优化为A &gt; 1</li>
</ul>
<p>ps. &nbsp;合并范围查询，可以减少规则计算的复杂度，尽可能优化为一个区间的范围查询. &nbsp;</p>
<p>&nbsp;</p>
<h2><a name="Tddl_Optimizer-%E4%B8%8B%E6%8E%A8%E4%BC%98%E5%8C%96%26nbsp%3B"></a>下推优化&nbsp;</h2>
<h3><a name="Tddl_Optimizer-Filter%E4%B8%8B%E6%8E%A8"></a>Filter下推</h3>
<p>主要是将节点中的where条件尽可能提前到叶子节点，同时提取出joinFilter</p>
<p>主要处理的类型为：JoinNode/QueryNode&nbsp;</p>
<p>&nbsp;</p>
<p>几个原则：</p>
<ul>
<li>如果条件中包含||条件则暂不优化，下推时会导致语义不正确</li>
<li>如果条件中的column/value包含function，也不做下推 (比较麻烦，需要递归处理函数中的字段信息，同时检查是否符合下推条件，先简单处理)</li>
<li>如果条件中的column/value中的字段来自于子节点的函数查询，也不做下推</li>
<li>JoinNode如果是outter节点，则不能继续下推，条件传递也不可以传递到outter节点 (outter条件可以传递到非outter的节点)&nbsp;</li>
</ul>
<p>几种case:</p>
<ul>
<li>where条件尽可能提前到叶子节点，根据字段属于的表，下推到叶子节点的where条件中<br />sql : &nbsp;
<pre name="code" class="java">tabl1.join(table2).query("table1.id&gt;5 &amp;&amp; table2.id&lt;10 &amp;&amp; table1.name = table2.name")</pre>
&nbsp;优化为：
<pre name="code" class="java">table1.query("table1.id&gt;5").join(table2.query("table2.id&lt;10").on("table1.name = table2.name")</pre>
解释：将table1.id&gt;5和table2.id&lt;10下推到各自的叶子节点，将table1.name = table2.name抽取为join的链接条件.&nbsp;</li>
<li>join中的非字段列条件，比如on id = id and column = 1的join条件，会将column=1提前到叶子节点<br />sql:&nbsp;
<pre name="code" class="java">tabl1.join(table2).on("table1.id&gt;5&amp;&amp;table2.id&lt;10")</pre>
&nbsp;优化为：<br />
<pre name="code" class="java">table1.query("table1.id&gt;5").join(table2.query("table2.id&lt;10"))</pre>
&nbsp;解释：将table1.id&gt;5和table2.id&lt;10下推到各自的叶子节点</li>
<li>join中的where条件进行条件推导到左/右的叶子节点上，在第1和第2步优化中同时处理<br />sql :&nbsp;
<pre name="code" class="java">table.join(table2).on("table1.id = table2.id and table1.id&gt;5 &amp;&amp; table2.id&lt;10")</pre>
优化为：
<pre name="code" class="java">table1.query("table1.id&gt;5 &amp;&amp; table1.id&lt;10").join(table2.query("table2.id&gt;5 &amp;&amp; table2.id&lt;10"))</pre>
&nbsp;解释：table.id &gt; 5通过 table1.id = table2.id条件，传递为table2.id &gt; 5. &nbsp;table2.id &lt; 10同理可传递为table1.id &lt; 10.&nbsp;</li>
</ul>
<h3><a name="Tddl_Optimizer-Order%E4%B8%8B%E6%8E%A8"></a>Order下推</h3>
<p>主要是将MergeNode/JoinNode/QueryNode中的order by条件下推，包括隐式的order by条件，比如将groupBy转化为orderBy.&nbsp;</p>
<p>&nbsp;</p>
<p>需要orderby的条件：(按照优先级)</p>
<ol>
<li>join列 &nbsp;(Join策略为SortMergeJoin时有效，其他Join策略不需要Join列排序)</li>
<li>distinct列</li>
<li>groupby列</li>
<li>orderby列 (不可调整顺序)</li>
</ol>
<p>上述几个排序条件中，只有orderby不可调整顺序，其他的可以按照当前显示orderby中的列信息进行调整. &nbsp;</p>
<p>举个例子：</p>
<pre name="code" class="java">order by c1,c2 group by c3,c2,c1</pre>
可优化为：
<pre name="code" class="java">order by c1,c2,c3 group by c1,c2,c3</pre>
<p>&nbsp;</p>
<p>几个case:&nbsp;</p>
<ul>
<li>order by c1,c2 group by c3,c2,c1， 优化为 &nbsp;order by c1,c2,c3 group by c1,c2,c3 (要点：group列调整顺序)</li>
<li>select distinct c2,c1,c3... order by c1,c2 , &nbsp;优化为 order by c1,c2,c3&nbsp;&nbsp;(要点：distinct列调整顺序)</li>
<li>a join b on a.c2 = b.c2 and a.c1 = b.c1 order by c1,c2, &nbsp;优化为order by c1,c2 &nbsp;(要点：join列调整顺序)</li>
<li>select distinct c2,c1,c3... group by c2,c3 order by c1,c2 , &nbsp;优化为 order by c2,c3,c1，再使用临时表解决order by c1,c2 &nbsp;(要点：按照优先级，先满足distinct/group的排序)</li>
<li>a join b on a.c2 = b.c2 and a.c1 = b.c1 and a.c3 = b.c3 group by c2,c3&nbsp;order by c1,c2， 优化为order by c2,c3,c1，再使用临时表解决order by c1,c2&nbsp;(要点：按照优先级，先满足join/group的排序)</li>
<li>a join b on a.c1 = b.c1 &nbsp;group by c2 order by c3，优化为order by c1，再使用临时表解决order by c2，再使用临时表解决order by c3&nbsp;(要点：按照优先级，先满足join/group/order的排序)</li>
</ul>
<p>总结：前面介绍了如何优化join/distinct/groupby/orderby列的，尽可能使用少的排序次数完成结果计算，如果不能一次排序完成，就需要借助于临时表做二次排序.&nbsp;</p>
<p>-------</p>
<p>完成了当前节点的order优化后，需要将调整后的第一次order排序条件进行下推，下推需要遵守几条原则：</p>
<ol>
<li>子节点存在limit，不可下推</li>
<li>子节点存在order by，强制下推覆盖(前提：条件1不能出现)</li>
<li>orderby是当前节点或者叶子节点的函数或者函数列，不可下推 &nbsp;(目前简化处理，后续会有调整)</li>
</ol>
<p>几个case :&nbsp;</p>
<ul>
<li>父节点：order by c1 ,c2 ,c3，子节点：order by c1, c2. &nbsp; ==&gt; &nbsp; &nbsp;子节点优化：order by c1,c2,c3</li>
<li>父节点：order by c2 ,c3，子节点：order by c1,c2 &nbsp;&nbsp;==&gt;&nbsp;&nbsp; &nbsp;&nbsp;子节点优化：order by c2,c3</li>
<li>父节点：order by c2 ,c3，子节点：order by c1, c2 limit 10 &nbsp;&nbsp;==&gt;&nbsp;&nbsp; &nbsp;&nbsp;子节点不做调整，条件1</li>
<li>父节点：order by c1, c2 ,c3，子节点: 无 &nbsp; &nbsp;==&gt;&nbsp;子节点优化：order by c1,c2,c3</li>
<li>父节点：order by count(*) &nbsp;&nbsp;子节点: 无 &nbsp;==&gt;&nbsp;&nbsp;子节点不做调整，条件3</li>
</ul>
<p>条件3限制的优化：(规划中)</p>
<ul>
<li>orderby列是当前节点的函数，比如order by count(*)，不可下推</li>
<li>orderby列是当前节点的函数列，比如select length(name) as c ordey c ， 如果是scalar函数，并且函数的参数为单表中的列，此情况可下推参数的order或者下推整个元数据</li>
<li>orderby列是叶子节点的函数列，可下推order.&nbsp;</li>
</ul>
<h3><a name="Tddl_Optimizer-%E5%85%83%E6%95%B0%E6%8D%AE%E4%B8%8B%E6%8E%A8"></a>元数据下推</h3>
<p>主要是针对JoinNode/MergeNode中使用的order by/group by/having中的列或者函数等元数据信息，下推到叶子节点，然后上层节点可基于元数据，进行二次计算.&nbsp;</p>
<p>需要下推的元数据：</p>
<ul>
<li>orderby列</li>
<li>groupby列</li>
<li>having条件</li>
<li>function列或者其所有参数&nbsp;</li>
<li>跨机join条件</li>
<li>部分不可下推到存储的where条件</li>
</ul>
<p>几点注意：</p>
<ul>
<li>function列需要根据不同存储进行区别对待，比如mysql可下推整个function函数列，如果是hbase，只能下推function中的参数</li>
<li>where条件中需要根据不同存储的支持程度进行下推，比如传统的kv查询引擎，只支持主键的条件，针对非主键的条件，需要下推列，然后由上层来计算非主键的条件</li>
<li>join条件中，如果不满足Join下推的条件，则需要下推join列，然后由上层进行join列的处理. &nbsp;(join列的函数目前不支持)</li>
</ul>
<p>几个case：</p>
<p>sql : (JoinNode)</p>
<pre name="code" class="java">SELECT A.NAME FROM A JOIN B ON A.ID = B.ID ORDER BY B.NAME</pre>
下推结果：
<pre name="code" class="java">A表：SELECT A.ID , A.NAME
B表：SELECT B.ID , B.NAME</pre>
<p>&nbsp;</p>
<p>sql: (MergeNode存在分库分表)</p>
<pre name="code" class="java">SELECT A.ID, LENGHT(NAME) FROM A WHERE A.NAME &gt; 100 ORDER BY A.SCHOOL</pre>
下推结果：
<pre name="code" class="java">A表：SELECT A.ID, A.NAME, A.SCHOOL</pre>
</div>
<div class="iteye-blog-content-contain">
<h2><a name="Tddl_Optimizer-%E7%B4%A2%E5%BC%95%E4%BC%98%E5%8C%96%26nbsp%3B"></a>索引优化&nbsp;</h2>
<h3><a name="Tddl_Optimizer-%E4%BA%8C%E7%BA%A7%E7%B4%A2%E5%BC%95"></a>二级索引</h3>
<p>引入二级索引概念，主要解决两类应用场景：</p>
<ol>
<li>分库分表后，不带分库键的其他字段的查询</li>
<li>KV存储引擎，不带主键的其他字段查询</li>
</ol>
<p>tddl这里的二级索引概念和mysql/oracle数据库自带的二级索引不同，mysql数据库的二级索引信息和数据表算一个整体，而tddl这里的二级索引可以理解为另一张数据表。</p>
<p>一次查询请求，可能会是先查二级索引表，拿到主键后做再回主表进行查询. &nbsp;</p>
<p>举个例子：(tddl5中中支持定义二级索引表结构)</p>
<pre name="code" class="java">&lt;table name="student"&gt;
       &lt;columns&gt;
                 &lt;column name="id" type="long" /&gt;
                 &lt;column name="name" type="string" /&gt;
                 &lt;column name="school" type="string" /&gt;
		&lt;/columns&gt;
        &lt;primaryKey&gt;id&lt;/primaryKey&gt;
        &lt;secondaryIndexes&gt;
			&lt;indexMeta name="second_index" type="btree"&gt;
                                  &lt;keys&gt;name&lt;/keys&gt;
                                  &lt;values&gt;id&lt;/values&gt;
			&lt;/indexMeta&gt;
         &lt;/secondaryIndexes&gt;
&lt;/table&gt;</pre>
<p>说明：这个配置文件中描述了一张student表，主键为id，同时存在一个二级索引为name -&gt; id的关系. &nbsp;</p>
<p>&nbsp;</p>
<h3><a name="Tddl_Optimizer-%E7%B4%A2%E5%BC%95%E9%80%89%E6%8B%A9"></a>索引选择</h3>
<p>主要是存在tddl的二级索引时，可以根据filter条件选择一个合适的索引进行操作. &nbsp;</p>
<p>选择策略：</p>
<ul>
<li>cost模型</li>
<li>经验模型</li>
</ul>
cost模型
<p>&nbsp; 需要收集数据库上表数据的统计信息，比如总的记录数，列的选择度等，目前tddl5暂未支持</p>
<p>经验模型</p>
<p>&nbsp; 根据一些经验值，进行预估cost，得出结果. &nbsp; 可参考：&nbsp;<a style="font-size: 12px; line-height: 1.5;" href="http://db.apache.org/derby/docs/10.0/manuals/tuning/perf56.html#Selectivity+From+Hard-Wired+Assumptions">http://db.apache.org/derby/docs/10.0/manuals/tuning/perf56.html#Selectivity+From+Hard-Wired+Assumptions</a></p>
<p>&nbsp;</p>
<h3><a name="Tddl_Optimizer-Filter%E6%8B%86%E5%88%86"></a>Filter拆分</h3>
<p>tddl5认为所有的sql查询请求都可以通过二级索引转化为基于KV的处理模型，为支持所有通用的存储引擎而设计，所以衍生出了两类filter:&nbsp;</p>
<ul>
<li>keyFilter &nbsp; (索引表上主键值的filter)</li>
<li>valueFilter &nbsp; (索引表上索引值对应value的filter)</li>
</ul>
<p>基于keyFilter/valueFilter的模型和二级索引模型，针对索引的选择结果拆分原本where中的filter条件，可拆分为三类条件：</p>
<ul>
<li>IndexQueryKeyFilter &nbsp;(如果有索引，就是索引上的keyFilter，如果没索引，就是主表上的KeyFilter)</li>
<li>IndexQueryValueFilter &nbsp;(在索引表上的ValueFilter)</li>
<li>ResultFilter &nbsp;(在主表上的ValueFilter)</li>
</ul>
<p>tddl5认为所有的sql查询请求都可以转化为基于KV的处理模型，为支持所有通用的存储引擎而设计，所以衍生出了这几类的filter</p>
<p>举个例子来说明下这几类条件的区别：</p>
<p>假定存在一个数据表，存在三个列：ID , NAME , SCORE</p>
<p>同时存在两个索引：</p>
<ol>
<li>ID -&gt; 物理地址，主键索引</li>
<li>NAME -&gt; ID ，二级索引</li>
</ol>
<p>给定一个sql: &nbsp;</p>
<pre name="code" class="java">WHERE ID &gt; 100 AND NAME = 'LJH' AND SCORE &gt; 100;</pre>
<p>1. &nbsp;因为NAME=&rsquo;LJH&lsquo;是一个等值索引，选择度比ID&gt;100更好，所以选择NAME-&gt;ID的二级索引 ，此时　IndexQueryKeyFilter = (NAME = 'LJH')</p>
<p>2. &nbsp;然后ID &gt; 100可做为二级索引上的valueFilter (ID是做为NAME二级索引的value)，此时 IndexQueryValueFilter = (ID &gt; 100)</p>
<p>3. &nbsp;SCORE因为不存在于NAME的二级索引中，所以需要会主表查询，此时 ResultFilter = (SCORE &gt; 100)</p>
<p>&nbsp;</p>
<p>最后优化结果就是: &nbsp; <strong>二级索引表 &nbsp;AS A Join &nbsp;主键表 AS B on &nbsp;A.id = B.id &nbsp;WHERE A.NAME = 'LJH' AND A.ID &gt; 100 AND B.SCORE &gt; 100</strong></p>
<p>二级索引表：　</p>
<ul>
<li>keyFilter = &nbsp;(NAME = 'LJH')</li>
<li>valueFilter = (ID &gt; 100)</li>
</ul>
<p>主键表：</p>
<ul>
<li>keyFilter = (ID IN 来自于二级索引表的查询结果)</li>
<li>valueFilter = (SCORE &gt; 100)&nbsp;</li>
</ul>
<h2><a name="Tddl_Optimizer-Join%E4%BC%98%E5%8C%96"></a>Join优化</h2>
<h3><a name="Tddl_Optimizer-Join%E7%AD%96%E7%95%A5%E9%80%89%E6%8B%A9"></a>Join策略选择</h3>
<p>主要基于各种因素(比如索引选择，join列，left/right join, 子查询，数据量等)选择不同的Join策略，用于提升Join的效率.&nbsp;</p>
<p>传统数据库几种Join策略算法：</p>
<ul>
<li>Nest Loop Join</li>
<li>Sort Merge Join</li>
<li>Hash Join&nbsp;</li>
</ul>
<p>具体描述可参见：<a href="http://blog.csdn.net/panzhaobo775/article/details/7327896">http://blog.csdn.net/panzhaobo775/article/details/7327896</a></p>
<p>目前tddl5基于分库分表的特点，实现了几种Join策略算法：</p>
<ul>
<li>Block Loop Join</li>
<li>Index Loop Join</li>
<li>Sort Merge Join</li>
<li>Hash Join (后续规划中)</li>
</ul>
<p>针对传统数据库的Nest Loop Join，tddl5演变为两种具体的Loop Join算法，下面具体介绍下Join策略的选择.&nbsp;</p>
<p>1. &nbsp;Block Loop Join</p>
<p>主要原理是：将右表提前执行得出结果，数据全部cache到内存中，实现内存物化表，然后遍历左表数据，与右表数据据(纯内存)进行join计算.&nbsp;</p>
<p>几点注意：</p>
<ul>
<li>右表是子查询会强制选择该Join策略</li>
<li>只支持inner/left/right这几种join</li>
<li>右表无顺序性要求，Join的order顺序可下推至左表.&nbsp;</li>
</ul>
<p>限制： 右表返回的记录数要足够少，不然会出现内存溢出的情况. &nbsp;(后期需优化，数据换出到硬盘或者提前估算大小，选择其他Join策略)</p>
<p>&nbsp;</p>
<p>2. &nbsp;Index Loop Join</p>
<p>主要原理是：循环遍历左表，缓存一定的记录后，根据join列构造右表的In查询，批量获取结果后完成Join计算. &nbsp;</p>
<p>几点注意：</p>
<ul>
<li>只支持inner/left/right这几种join</li>
<li>右表无顺序性要求，Join的order顺序可下推至左表.&nbsp;</li>
</ul>
<p>限制：右表需支持join列的in查询 (比如join列是右表的主键或者索引字段，如果是mysql等关系型数据库，即使非主键或者索引条件查询，也可以采用此Join策略)</p>
<p>&nbsp;</p>
<p>3. Sort Merge Join</p>
<p>主要原理是： 左/右表都按照join列的order顺序进行返回，然后在内存中进行归并排序</p>
<p>几点注意：</p>
<ul>
<li>目前唯一支持outer join的实现，也就是outter join默认选择该join策略，同时也支持inner/left/right/outer这几种join</li>
<li>left/right outer join的outer表如果存在order by/group by等条件时，默认选择该join策略</li>
<li>其余情况，不选择该Join策略</li>
</ul>
<p>限制：左/右表都有顺序性要求，必须下推join列的order排序.&nbsp;</p>
<p>&nbsp;</p>
<p>4. &nbsp;Hash Join</p>
<p>目前暂不支持，后续完善.&nbsp;</p>
<p>----</p>
<p>总结：&nbsp;</p>
<ul>
<li>mysql等关系型数据库，支持任何条件的sql查询，所以Index Loop Join需要右表需支持join列的in查询，对于mysql来说无限制. &nbsp;所以目前针对右表是mysql库的，并且是非子查询，使用Index Loop Join替换Block Loop Join的实现.&nbsp;</li>
<li>目前Join策略选择，优先级为&nbsp;Index Loop Join &gt; &nbsp;Sort Merge Join &gt; Block Loop Join&nbsp;</li>
</ul>
<h3><a name="Tddl_Optimizer-%E4%BA%8C%E7%BA%A7%E7%B4%A2%E5%BC%95join%E4%BC%98%E5%8C%96"></a>二级索引join优化</h3>
<p>主要是解决基于数据表选择二级索引后，调整为左子树，右节点尽可能是简单的叶子节点. &nbsp;&nbsp;</p>
<p>优化策略：</p>
<ol>
<li>递归左序遍历，从叶子节点开始调整.&nbsp;</li>
<li>当前节点为TableNode，索引选择中最终选择了二级索引，会将当前TableNode裂变为 [KvIndexNode Join &nbsp;KvIndexNode]，对应join条件即为主键列.&nbsp;</li>
<li>当前节点为JoinNode，如果右表也是个JoinNode (可推断此JoinNode一定为步骤2中裂变产生)， 此时的节点状态可能为 &nbsp;A &nbsp;join (B join C) ，这样的join结构只能选择Block Loop Join，如果需要选择Index Loop Join，需要优化为 ： &nbsp;( A join B ) join C. &nbsp;</li>
</ol>
<p>示意图：</p>
<p><img src="http://dl2.iteye.com/upload/attachment/0093/5029/881fe027-d9a8-31a1-bee5-2db7bb3397da.jpg" alt="" width="1012" height="296" /><br />&nbsp;</p>
<p>&nbsp;</p>
<h3><a name="Tddl_Optimizer-Join%E9%A1%BA%E5%BA%8F%E9%80%89%E6%8B%A9"></a>Join顺序选择</h3>
<p>主要基于cost模型，计算各节点的join顺序，来优化join查询效率。 比如表查询结果数据越小的表，需要提前进行join.&nbsp;</p>
<p>调整的策略：</p>
<ul>
<li>主要针对inner join，(left/right/outer join不做调整，既然用户指定了outer表，就意味着选定了驱动表，所以不做调整，而且调整后比较难保证SQL语义)</li>
<li>优先调整子查询，然后子查询做为一个整体参与join调整 &nbsp;(子查询内部的inner join的表，需要和外部inner join表做隔离，不能放一起做递归枚举调整)</li>
</ul>
<p>调整的算法：</p>
<ol>
<li>收集可调整的节点，比如 A inner Join B &nbsp;inner Join (C left Join D)，可调整的节点即为 ( A , B , (C left join D)一个整体 )</li>
<li>收集所有节点之间的join条件</li>
<li>枚举可调整节点的排列组合，并且尝试重组join条件，如果join条件重组成功，则返回，否则跳过，继续获取下一组排列 &nbsp; (比如存在A inner join b，不代表A和(C left join D)有对应的join关系，不满足join关系的排列需要跳过)</li>
<li>针对步骤3返回的join排列，进行join策略选择，然后各自计算cost模型</li>
<li>排列组合全部枚举完成后，选出最小的cost对应的排列组合，即为最佳的Join顺序，返回</li>
</ol>
<p>何时会开启Join顺序调整：</p>
<ol>
<li>设置ChooseJoin为true，默认为false</li>
<li>隐式join，不存在join条件.<br />sql :&nbsp;
<pre name="code" class="java">SELECT * FROM A , B , C WHERE A.ID = C.ID AND C.ID = B.ID </pre>
&nbsp;如果按照正常的顺序构造了 (A inner join B) inner join C , 此时会出现 A inner join B不存在join条件，目前的策略就是通过join顺序调整来优化为 (A inner join C) inner join B</li>
<li>inner join右表存在order排序信息&nbsp;<br />sql :&nbsp;
<pre name="code" class="java">SELECT * FROM A, B WHERE A.ID = B.ID ORDER BY B.ID</pre>
因为Block Loop Join / Index Loop Join，是不会下推右表的order排序，这样会导致出现一次临时排序，目前的策略就是跳过join顺序调整来优化为 (B inner Join A) order by B.ID</li>
</ol>
<p>&nbsp;</p>
<h2><a name="Tddl_Optimizer-Shard%E8%AE%A1%E7%AE%97%28%E5%88%86%E5%BA%93%E5%88%86%E8%A1%A8%29%26nbsp%3B"></a>Shard计算(分库分表)&nbsp;</h2>
<h3><a name="Tddl_Optimizer-MergeNode%E6%9E%84%E9%80%A0"></a>MergeNode构造</h3>
<p>主要基于tddl-rule进行分库分表计算，将原本对一张逻辑表的操作，映射到物理上的对应的分库分表操作. &nbsp; 比如SELECT * FROM TABLE，如果TABLE分了16个表，那将会拆分为16个表的查询. &nbsp;</p>
<p>更多关于分库分表的规则计算请点击：[[Tddl_rule]]，这里不展开介绍. &nbsp;</p>
<p>整个构造流程是基于语法树进行递归遍历，主要是针对叶子节点进行处理，再递归处理过程中，优化节点下推(下一章将详细展开).&nbsp;</p>
<p>&nbsp;</p>
<p>几点注意：</p>
<ul>
<li>在shard计算过程中，会通过规则计算得出一个group名字，对应于物理上的一个数据存储，并记录到ASTNode.executeOn()中 ，(执行器会根据该结果到目标存储上执行并获取数据)</li>
<li>对于二级索引表和主表，分别都会通过规则进行计算，并构造各自的MergeNode. &nbsp;(也就是说，二级索引可以是一张表，或者是分库分表，或者是其他异构的kv存储来实现).&nbsp;</li>
<li>特殊子查询，比如WHERE ID &gt; (SubQuery)，目前暂未支持，后续同样需要对其进行展开为Merge处理.&nbsp;</li>
</ul>
<h3><a name="Tddl_Optimizer-%E8%8A%82%E7%82%B9%E4%B8%8B%E6%8E%A8"></a>节点下推</h3>
<p>主要是针对MergeNode的构造结果，尽可能进行下推优化，将原本的JoinNode / QueryNode进行下推，然后对结果进行聚合Merge. &nbsp;</p>
<p>针对节点下推，主要是针对带子节点的优化：QueryNode 和 &nbsp;JoinNode. &nbsp;</p>
<p>在介绍下推优化之前，需要先了解几个概念：</p>
<p>1. &nbsp;节点是否存在聚合操作(比如出现limit/group by/count/max等)&nbsp;</p>
<p>例：一旦子节点是个MergeNode，并且存在limit的操作，一定需要将MergeNode数据计算完成后，才可以与右表进行join.&nbsp;</p>
<p>----</p>
<p>QueryNode下推优化：</p>
<ol>
<li>如果节点不存在聚合操作，原本[Query -&gt; Merge -&gt;(KvIndex)&nbsp;* n个节点]的节点树，将优化为[Merge -&gt; (Query -&gt; KvIndex) * n个节点]&nbsp;<br />在优化中，会复制和kvindex相同数量Query节点，每个Query节点和对应的KvIndex建立关系，并设置Query节点的executeOn()为KvIndex的物理位置。<br />如果底册存储支持整个Query -&gt; KvIndex的查询，可直接下推到存储上完成执行，同时多个Query-&gt;KvIndex的查询，可以采取并行策略，最后Merge即为一个简单的数据归并.&nbsp;</li>
<li>如果节点存在聚合操作，还是保持[Query -&gt; Merge -&gt;(KvIndex)&nbsp;* n个节点]的节点树，不做任何优化</li>
</ol>
<p>----</p>
<p>JoinNode下推优化：</p>
<p>在正式介绍之前，首先了解下tddl5做的两个join优化：</p>
<ul>
<li>全局表或称广播表.&nbsp;</li>
<li>ER分片策略.&nbsp;</li>
</ul>
<p>全局表：可以理解为将一张小表的数据，在所有数据分库中都存在，每次对全局表的记录修改，都会反映到所有分库上。&nbsp;</p>
<p>方案：</p>
<ul>
<li>同步. &nbsp; 对全局表的insert/update/delete/replace操作，全部构造为[Merge -&gt; put * 所有分库]的操作，采用分布式事务保证数据同步提交. &nbsp;</li>
<li>异步. &nbsp; 对全局表的insert/update/delete/replace操作，只构造为对任意一个表的Put操作，然后采用数据库日志异步复制到所有其他分库分表.&nbsp;</li>
</ul>
<p>ER分片策略：可以简单理解为相关表都按照同一个纬度进行数据切分，比如用户，商品，商品表中冗余一个用户ID，然后用户和山品都按照用户id这一个纬度进行切分。&nbsp;</p>
<p>优点：如果对用户和商品进行join查询，join条件为用户id时，不管是inner join/left join/right join/outer join，都可以用相同分库上的用户和商品做join来实现merge join merge的语义，结果是等价的.&nbsp;</p>
<p>缺点：如果进行join查询时，同时存在对二级索引表的依赖，此时可能会打破ER分片的相同分库分表的策略，此时需要做权衡。(查询所有分库分表+valueFilter &nbsp;vs &nbsp;二级索引表 join 主表 ).&nbsp;</p>
<p>&nbsp;</p>
<p>整个JoinNode下推优化第一步，就是判断是否满足ER分片(即相同的分库分表)，整个判断逻辑如下：</p>
<ol>
<li>对语法树进行左序遍历，优先从Join节点左边叶子节点开始判断是满足ER分片(进入流程2)，然后再判断右叶子节点是否满足ER分片(进入流程2)</li>
<li>如果叶子还是JoinNode节点，继续走流程1，否则进入流程3</li>
<li>如果当前节点为QueryNode，进入流程4</li>
<li>如果当前节点为KvIndexQuery<br />a. 如果当前为全局表，返回true，回到上一层判断.&nbsp;<br />b. 提取当前的分库分表键，判断是否和当前父节点的JoinNode的Join条件是否属于被包含关系，如果不是，则返回false，并退出整个判断流程.&nbsp;</li>
</ol>
<p>总结一下：</p>
<ul>
<li>如果是全局表，直接认为满足ER分片</li>
<li>多层语法树，采用左序遍历，从叶子节点逐层判断是否满足ER分区 (整个JoinNode的下推优化是从叶子节点开始处理，所以如果叶子节点部分满足ER分区，在处理叶子节点时已经得到优化，上层可不需要考虑)</li>
</ul>
<p>----</p>
<p>特殊case： (假定member和item满足ER分片，同时分库键就是m.id和t.id)</p>
<ol>
<li>select * from &nbsp;memeber m &nbsp;left join item t on m.id = t.id &nbsp;where t.id = 1 &nbsp; &nbsp; &nbsp; &nbsp;(不可下推)</li>
<li>select * from &nbsp;memeber m &nbsp;left join item t on m.id = t.id &nbsp;where m.id = 1 &nbsp; &nbsp; &nbsp;(可下推)</li>
</ol>
<p>看上这两个case都没啥问题，满足ER分片，可优化为[Merge -&gt; &nbsp;Join * n]，但实际上是有问题，问题点就在于执行的物理数据库节点上.&nbsp;</p>
<p>case 1: &nbsp;存在outter右表的t.id条件，那是否可计算出item表只需要在1个分表上进行查询，那对应的member表是否也只需要在1这个分片上做？ <strong>答案是错误的</strong>，member表需要做所有分库分表的查询，然后再于item表做join. &nbsp;也就是只能是 Merge Join Merge的情况，左右表的分区数不一致.&nbsp;</p>
<p>case 2: 存在左驱动表上有m.id条件，可以计算出member表只要在1个分表上进行查询，那对应的member表是否也只需要在1这个分片上做？<strong>答案是正确的</strong>，因为左驱动表的m.id=1的条件，可经过条件推导，生成t.id = 1的条件，所以最后会是一个可下推的join.&nbsp;</p>
<p>总结一下：&nbsp;</p>
<ul>
<li>如果left / right join的outer表，存在分库条件，不可推导到驱动表，反过来驱动表的条件可以推导到outer表. &nbsp;所以就有了case 1和2的不同结果.&nbsp;</li>
</ul>
<p>&nbsp;</p>
<p>----</p>
<p>整个MergeNode构造，节点下推示意图：<br /><img src="http://dl2.iteye.com/upload/attachment/0093/5053/e145b6c2-de97-397b-9150-cf825ca5d9bc.jpg" alt="" width="1000" height="230" /><br />&nbsp;</p>
<p>&nbsp;</p>
<h2><a name="Tddl_Optimizer-%E7%89%B9%E6%AE%8A%E5%9C%BA%E6%99%AF%E4%BC%98%E5%8C%96%26nbsp%3B"></a>特殊场景优化&nbsp;</h2>
<h3><a name="Tddl_Optimizer-%E5%88%86%E5%BA%93limit"></a>分库limit</h3>
<p>采用的是业界常用的分库limit处理思路.&nbsp;</p>
<p>给定SQL ：&nbsp;</p>
<pre name="code" class="java">ORDER BY ID LIMIT 10,20</pre>
<p>优化思路：</p>
<ol>
<li>首先通过shard计算，尝试构造为MergeNode<br />a. 如果是KvIndexNode，则代表为可在单库单表上进行执行，此时limit不做任何优化，直接下推到存储上执行<br />b.&nbsp;如果是MergeNode，进入步骤2<br />c. 如果是JoinNode，进入步骤3<br />d. 如果是QueryNode，进入步骤4</li>
<li>当前为MergeNode，MergeNode上设置LIMIT 10,20，遍历所有子节点，设置LIMIT 0,30&nbsp;</li>
<li>当前为JoinNode，JoinNode上设置LIMIT 10,20，不对子节点做处理, &nbsp;直接在JoinNode上执行limit操作，不可下推.&nbsp;</li>
<li>当前为QueryNode，QueryNode上设置LIMIT 10,20，针对子节点是否处理，需要分情况 &nbsp;&nbsp;(目前简化处理，默认不做下推LIMIT操作)<br />a. &nbsp;QueryNode节点只是一个简单的SELECT * FROM (Subquery) LIMIT 10,20，不带其他任何条件，此情况可下推LIMIT<br />b. &nbsp;QueryNode节点存在order by /group by / distinct / where条件等，不可下推LIMIT 10，20</li>
</ol>
<p>注意：MergeNode子节点的LIMIT计算是Start = 0, Number = 10+20 = 30.&nbsp;</p>
<p>因为MergeNode上需要的LIMIT 10,20的数据，可能全部来自于第一个子节点。</p>
<p>&nbsp;</p>
<h3><a name="Tddl_Optimizer-%E5%88%86%E5%BA%93Avg"></a>分库Avg</h3>
<p>给定SQL ：&nbsp;</p>
<pre name="code" class="java">SELECT AVG(SCORE) FROM TABLE</pre>
<p>优化思路：</p>
<ol>
<li>首先通过shard计算，尝试构造为MergeNode<br />a.&nbsp;如果是KvIndexNode，则代表为可在单库单表上进行执行，此时avg不做任何优化，直接下推到存储上执行<br />b.&nbsp;如果是MergeNode，进入步骤2<br />c. 如果是JoinNode，进入步骤3<br />d. 如果是QueryNode，进入步骤4</li>
<li>当前为MergeNode，MergeNode上设置查询列为SUM(SCORE)/COUNT(SCORE) AS&nbsp;AVG(SCORE), 遍历所有子节点，每个子节点上设置查询列为&nbsp;SUM(SCORE) ，COUNT(SCORE). &nbsp;&nbsp;【需要使用reduce函数进行计算，map的计算由对应的子节点完成】</li>
<li>当前为JoinNode，JoinNode上设置查询列为AVG(SCORE), 不对左/右子节点做任何处理. &nbsp;&nbsp;【直接使用map函数进行计算】</li>
<li>当前为QueryNode，JoinNode上设置查询列为AVG(SCORE)，不对子节点做任何处理&nbsp; &nbsp;【直接使用map函数进行计算】</li>
</ol>
<p>注意： Merge节点上的AVG操作不能只是简单的对底下AVG结果的再次AVG计算，而是需要收集所有库的SUM(SCORE)和COUNT(SCORE)的数据，这样计算的AVG才是一个正确的值. &nbsp;目前TDDL5中抽象了map/reduce方法来解决. &nbsp; map对应于子节点的数据局部计算，reduce对应于父节点在子节点的局部计算基础上再次进行计算，得出最终结果。</p>
<p>&nbsp;</p>
<h3><a name="Tddl_Optimizer-%E5%88%86%E5%BA%93sum%28id1%29%26nbsp%3Bsum%28id2%29"></a>分库sum(id1) + &nbsp;sum(id2)</h3>
<p>给定SQL ：&nbsp;</p>
<pre name="code" class="java">SELECT SUM(SCORE1) + SUM(SCORE2) FROM TABLE</pre>
<p>优化思路：</p>
<ol style="font-size: 14px;">
<li>首先通过shard计算，尝试构造为MergeNode<br />a.&nbsp;如果是KvIndexNode，则代表为可在单库单表上进行执行，此时不做任何优化，直接下推到存储上执行<br />b.&nbsp;如果是MergeNode，进入步骤2<br />c. 如果是JoinNode，进入步骤3<br />d. 如果是QueryNode，进入步骤4</li>
<li>当前为MergeNode，MergeNode上设置查询列为SUM(SCORE1)+SUM(SCORE2)，遍历所有子节点，删除子节点上的SUM(SCORE1)+SUM(SCORE2)的函数列，然后为每个子节点上设置查询列为&nbsp;SUM(SCORE1),SUM(SCORE2).&nbsp;</li>
<li>当前为JoinNode，JoinNode上设置查询列为SUM(SCORE1)+SUM(SCORE2)， 不对左/右子节点做任何处理. 直接在JoinNode上进行计算&nbsp;</li>
<li>当前为QueryNode，需要分情况进行处理<br />a.&nbsp;QueryNode节点只是一个简单的SELECT xx FROM (Subquery)，此情况可SUM(SCORE1)+SUM(SCORE2)下推到子节点，做为函数列返回，&nbsp;QueryNode修改为对subquery的函数列的引用.&nbsp;<br />b.&nbsp;QueryNode节点存在order by /group by / distinct / where条件等，此情况上设置QueryNode查询列为SUM(SCORE1)+SUM(SCORE2)，不对子查询做任何处理.&nbsp;</li>
</ol>
<p>注意： 这个例子的一个特点 Scalar + Aggregate函数的一个组合. &nbsp;&nbsp;</p>
<ul>
<li>Aggregate函数的参数里包含一个Scalar函数计算，比如max(subString(NAME,0,20))，此时的优化需要借助于元数据下推.<br />a. &nbsp;将substring(NAME,0,20)下推到子节点，子节点返回scalar函数计算后，由父节点进行max()计算. &nbsp;<br />b. &nbsp;如果子节点不可下推substring函数，那只能下推NAME列，由父节点进行substring计算，然后再进行max计算.</li>
<li>Sclar函数的参数里包含一个Aggregate计算，比如substring(max(name) , 0, 20)，此时的优化需要借助于元数据下推.&nbsp;<br />a. &nbsp;将max(name)下推到子节点，子节点返回后，再次计算一次max(name)。 (可以理解为，先让子节点计算一次max(name)，每个子节点返回一条记录，然后在父节点内存中再次计算一次max(name)).&nbsp;<br />b. &nbsp;如果子节点不可下推max(name)函数，那只能下推name列，由父节点进行max(name)计算，然后再进行substring计算.&nbsp;</li>
<li>Sclar函数的参数里包含一个scalar计算，比如substring(alias,0,20) + substring(name,0,20)，此时的优化同样需要借助于元数据下推. &nbsp;<br />a. &nbsp;将substring(alias,0,20) + substring(name,0,20)下推到子节点，父节点不做任何处理，直接返回子节点返回的数据<br />b. &nbsp;如果子节点不支持这些函数，只能下推alias,name等列数据，由父节点进行函数计算</li>
<li>Aggregate函数里包含Aggregate函数，这种情况不存在. &nbsp;</li>
</ul>
<h3><a name="Tddl_Optimizer-%E5%88%86%E5%BA%93distinct%28name%29"></a>分库distinct(name)</h3>
<p>给定SQL ：</p>
<pre name="code" class="java">SELECT DISTINCT(NAME) FROM TABLE</pre>
<p>优化思路：</p>
<ol style="font-size: 14px;">
<li>首先通过shard计算，尝试构造为MergeNode<br />a.&nbsp;如果是KvIndexNode，则代表为可在单库单表上进行执行，此时不做任何优化，直接下推到存储上执行<br />b.&nbsp;如果是MergeNode，进入步骤2<br />c. 如果是JoinNode，进入步骤3<br />d. 如果是QueryNode，进入步骤4</li>
<li>当前为MergeNode，MergeNode上设置查询列为DISTINCT(NAME)，遍历所有子节点，设置查询列为DISTINCT(NAME)，同时需要下推distinct的order信息.&nbsp;</li>
<li>当前为JoinNode，JoinNode上设置查询列为DISTINCT(NAME)，&nbsp;同时需要下推distinct的order信息. 直接在JoinNode上进行计算&nbsp;</li>
<li>当前为QueryNode，QueryNode查询列为DISTINCT(NAME)，同时可下推子查询进行DISTINCT(NAME)操作. &nbsp;</li>
</ol>
<p>注意：Merge节点的distinct(name)的处理思路，先底下子节点做一次distinct，同时所有子节点按照统一的order顺序进行返回，然后上层merge节点再做一次有序归并，计算出distinct结果</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<h3><a name="Tddl_Optimizer-%E5%88%86%E5%BA%93count%28distinctname%29"></a>分库count(distinct name)</h3>
<p>给定SQL：</p>
<pre name="code" class="java">SELECT COUNT(DISTINCT NAME) FROM TABLE</pre>
优化思路：<ol style="font-size: 14px;">
<li>首先通过shard计算，尝试构造为MergeNode<br />a.&nbsp;如果是KvIndexNode，则代表为可在单库单表上进行执行，此时不做任何优化，直接下推到存储上执行<br />b.&nbsp;如果是MergeNode，进入步骤2<br />c. 如果是JoinNode，进入步骤3<br />d. 如果是QueryNode，进入步骤4</li>
<li>当前为MergeNode，MergeNode上设置查询列为COUNT(DISTINCT NAME)，遍历所有子节点，设置查询列为DISTINCT(NAME)，同时需要下推distinct的order信息.&nbsp;</li>
<li>当前为JoinNode，JoinNode上设置查询列为COUNT(DISTINCT NAME)，&nbsp;下推distinct的order信息，在JoinNode上进行COUNT(DISTINCT NAME)计算.&nbsp;</li>
<li>当前为QueryNode，QueryNode查询列为COUNT (DISTINCT NAME)，同时可下推子查询进行DISTINCT(NAME)操作，在QueryNode计算COUNT. &nbsp;</li>
</ol>
<p>注意： 目前mysql语法支持DISTINCT和Aggregate函数的组合，MergeNode下推的时候，只能下推DISTINCT(NAME)函数，merge节点上首先进行一次有序归并，计算出distinct结果后，再进行count函数计算.&nbsp;</p>
<p>&nbsp;</p>
<h1><a name="Tddl_Optimizer-%E7%94%9F%E6%88%90%E6%89%A7%E8%A1%8C%E8%AE%A1%E5%88%92"></a>生成执行计划</h1>
<p>类结构图：</p>
<p><img src="http://dl2.iteye.com/upload/attachment/0093/5077/74df61c0-d3f3-3fef-b2ad-6bdce44b45bc.jpg" alt="" width="776" height="339" /></p>
<p>说明：</p>
<ul>
<li>执行计划类图基本和抽象语法树的类结构图一致，每个语法树节点都会对应于执行计划中的一个节点.&nbsp;</li>
<li>执行计划中依赖的元数据(column,function)等，和语法树共享对象，不做单独定义.&nbsp;</li>
</ul>
<p>执行计划实现类：</p>
<ul>
<li>普通java bean ： 单机客户端运行模式，优化器和执行器部署于同一个jvm中，不存在跨jvm调用。</li>
<li>protobuf &nbsp;bean： 优化器和执行器存在跨机执行，执行计划会按照protobuf进行序列化，传输至远程进行执行. &nbsp;</li>
</ul>
<h1><a name="Tddl_Optimizer-%E5%AE%9E%E4%BE%8B%E5%88%86%E6%9E%90"></a>实例分析</h1>
<pre name="code" class="sql">SELECT 
               b.thedate, (sum(b.click)/sum(b.impression)) as ctr, (sum(b.cost) / sum(b.click)) as ppc,
               a.name, a.onlinestatus, a.reason
FROM
               tableA a left join <span style="font-size: 1em; line-height: 1.5;">tableB</span><span style="font-size: 1em; line-height: 1.5;"> b on a.id=b.adgroupid</span>
WHERE
               a.name like &lsquo;%连衣裙%&rsquo;
               AND a.onlinestatue in (1,2,3)
               AND b.impression&gt;10
               AND b.thedate between &lsquo;2013-12-12&rsquo;AND &lsquo;2013-12-31&rsquo;
GROUP BY
               b.thedate, b.memberid, b.campaignid, b.productlineid, b.adgroupid
HAVING
               ppc&gt;1
ORDER BY 
               ppc DESC
LIMIT 
               1，100；
</pre>
<p>背景说明：</p>
<ol>
<li>SQL中为表<span style="font-size: 1em; line-height: 1.5; font-family: monospace;">tableA</span><span style="font-size: 1em; font-family: monospace; line-height: 21px;">和表</span><span style="font-size: 1em; font-family: monospace; line-height: 21px;"><span style="font-size: 1em;"><span style="font-size: 1em; line-height: 1.5;">tableB</span><span style="font-size: 1em;">的一个left join</span></span></span></li>
<li>包含order by / &nbsp;group by / having / limit / &nbsp;<span style="line-height: 21px;">Aggregate函数 / Scalar函数&nbsp;</span></li>
</ol>
<p>如果tableA和tableB，属于一个ER分片，tableA按照id进行分库分表，tableB按照<span style="font-size: 1em; line-height: 1.5; font-family: monospace;">adgroupid进行分库分表，两表都划分了4个库，每个库上8张表.&nbsp;</span></p>
<p><span style="font-family: monospace;">这样的条件，优化结果为：</span></p>
<ul>
<li><span style="font-family: monospace;">整体为一个join merge join的树结构</span></li>
<li><span style="font-family: monospace;">merge节点上<br />a. limit=1,100<br />b. 存在group by&nbsp;</span><span style="font-family: monospace; font-size: 1em; line-height: 1.5;">b.adgroupid,&nbsp;b.thedate, b.memberid, b.campaignid, b.productlineid 【注意：将groupby中的adgroupid提到最前，和join列保持相同的orderby】<br />c. 存在having ppc&gt;1<br />d. 存在order by ppc desc. &nbsp;【注意：因为存在groupby，并且groupby和orderby并不是一个包含的关系，所以此处需要一次临时表二次排序】</span></li>
<li>join节点上<br />a. 根据where条件，不存在对应的分库条件，所以会是拆分为对32个表的查询操作，所以这里会是32个join子节点，同时因为不满足节点下推中的特殊case1，所以还是可以继续走ER分片，下推join节点，所以整体结构为join merge join<br />b. limit = 0,101. 【注意：参考特殊场景优化1】<br />c. 不存在having条件<br />d. 存在group by和order by，均为b.adgroupid,&nbsp;b.thedate, b.memberid, b.campaignid, b.productlineid<br />e. 存在where条件，&nbsp;b.impression&gt;10 and&nbsp; b.thedate between &lsquo;2013-12-12&rsquo;AND &lsquo;2013-12-31&rsquo; 【a表的条件会下推到左表上】<br />f. 因为outer表存在orderby条件，join策略选择Sort Merge Join<br />g. 存在列信息：b.thedate, (sum(b.click)/sum(b.impression)) as ctr, (sum(b.cost) / sum(b.click)) as ppc, a.name, a.onlinestatus, a.reason</li>
<li><span style="font-family: monospace;" data-mce-mark="1">join左节点<br />a. 不存在limit,group by和having条件<br />b. 存在order by a.id&nbsp;<br />c. 存在where条件，&nbsp;</span><span style="font-family: monospace; font-size: 1em; line-height: 1.5;" data-mce-mark="1">a.name like &lsquo;%连衣裙%&rsquo; and&nbsp;</span><span style="font-family: monospace; font-size: 1em; line-height: 1.5;" data-mce-mark="1">a.onlinestatue in (1,2,3)<br />d. 存在列信息：</span><span style="font-family: monospace; font-size: 1em; line-height: 1.5;" data-mce-mark="1">a.name, a.onlinestatus, a.reason</span></li>
<li>join右节点<br />a.&nbsp;不存在limit,group by和having条件<br />b. 存在order by&nbsp;b.adgroupid,&nbsp;b.thedate, b.memberid, b.campaignid, b.productlineid<br />c. &nbsp; 不存在where条件<br />d. &nbsp;存在列信息：b.thedate,&nbsp;b.click,&nbsp;b.impression,&nbsp;b.cost , b.click 【对应的sum函数计算，都在join节点进行】</li>
</ul>
</div>