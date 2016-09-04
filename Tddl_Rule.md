<div class="iteye-blog-content-contain">
<div>
<ul>
<li><a href="#tddl_Rule-%E8%83%8C%E6%99%AF">背景</a></li>
<li><a href="#tddl_Rule-%E5%B7%A5%E4%BD%9C%E5%8E%9F%E7%90%86">工作原理</a></li>
<li><a href="#tddl_Rule-%E6%9E%84%E5%BB%BA%E8%AF%AD%E6%B3%95%E6%A0%91">构建语法树</a></li>
<ul>
<li><a href="#tddl_Rule-%E5%85%83%E6%95%B0%E6%8D%AE%26nbsp%3B">元数据&nbsp;</a></li>
<li><a href="#tddl_Rule-%E5%9F%BA%E4%BA%8Estring%E6%96%87%E6%9C%AC%E8%A7%A3%E6%9E%90">基于string文本解析</a></li>
</ul>
<li><a href="#tddl_Rule-%E8%A7%84%E5%88%99%E5%BA%93">规则库</a></li>
<ul>
<li><a href="#tddl_Rule-%E8%A7%84%E5%88%99">规则定义</a></li>
<li><a href="#tddl_Rule-%E8%A7%84%E5%88%99%E7%AE%A1%E7%90%86">规则管理</a></li>
</ul>
<li><a href="#tddl_Rule-%E8%A7%84%E5%88%99%E8%AE%A1%E7%AE%97">规则计算</a></li>
<ul>
<li><a href="#tddl_Rule-%E5%B7%A5%E4%BD%9C%E5%8E%9F%E7%90%86">工作原理</a></li>
<li><a href="#tddl_Rule-%E5%88%86%E5%BA%93%2F%E5%88%86%E8%A1%A8%E5%90%8C%E6%97%B6%E5%AD%98%E5%9C%A8">分库/分表同时存在</a></li>
<li><a href="#tddl_Rule-%E5%A4%9A%E4%B8%AA%E5%88%86%E5%BA%93%E5%88%86%E8%A1%A8%E5%AD%97%E6%AE%B5">多个分库分表字段</a></li>
<li><a href="#tddl_Rule-%E5%8F%AF%E9%80%89%E5%88%86%E5%BA%93%E5%88%86%E8%A1%A8%E5%AD%97%E6%AE%B5">可选分库分表字段</a></li>
<li><a href="#tddl_Rule-in%E5%88%86%E5%BA%93%E5%88%86%E8%A1%A8%E6%9E%9A%E4%B8%BE%E5%80%BC%E8%BF%BD%E8%B8%AA">in分库分表枚举值追踪</a></li>
<li><a href="#tddl_Rule-%E8%87%AA%E5%AE%9A%E4%B9%89groovy%E8%A7%84%E5%88%99">自定义groovy规则</a></li>
</ul>
<li><a href="#tddl_Rule-%E8%A7%84%E5%88%99%E9%85%8D%E7%BD%AE%E8%AF%A6%E8%A7%A3">规则配置详解</a></li>
<ul>
<li><a href="#tddl_Rule-%E5%90%AF%E5%8A%A8tddl%E8%A7%84%E5%88%99">启动tddl规则</a></li>
<li><a href="#tddl_Rule-%E8%A7%84%E5%88%99%E6%96%87%E4%BB%B6%E9%85%8D%E7%BD%AE">规则文件配置</a></li>
<li><a href="#tddl_Rule-%E8%A1%A8%E8%A7%84%E5%88%99%E5%AE%9A%E4%B9%89">表规则定义</a></li>
<li><a href="#tddl_Rule-%E5%B8%B8%E7%94%A8%E8%A7%84%E5%88%99%E7%A4%BA%E4%BE%8B">常用规则示例</a></li>
</ul>
<li><a href="#tddl_Rule-%E4%BD%BF%E7%94%A8%E4%BE%8B%E5%AD%90">使用例子</a></li>
</ul>
</div>
<h1><a name="tddl_Rule-%E8%83%8C%E6%99%AF"></a>背景</h1>
<p>&nbsp; 规则属于TDDL5核心组件之一，其主要用于解决数据的路由问题，将用户SQL定义中的对于一张逻辑表的操作，经过规则计算，可返回需要操作的一张或者多张物理表.&nbsp;</p>
<h1><a name="tddl_Rule-%E5%B7%A5%E4%BD%9C%E5%8E%9F%E7%90%86"></a>工作原理</h1>
<p><img src="http://dl2.iteye.com/upload/attachment/0093/5529/54a21fbc-251d-3faa-b92b-3a596f73332f.jpg" alt="" width="683" height="299" /></p>
<p>整个流程主要分为三步：</p>
<ol>
<li>构造语法树 【主要为[[Tddl_Optimizer]]生成的语法树，经过特定的转化]】</li>
<li>基于语法树查找匹配的规则</li>
<li>基于规则计算出分库分表的结果</li>
</ol>
<h1><a name="tddl_Rule-%E6%9E%84%E5%BB%BA%E8%AF%AD%E6%B3%95%E6%A0%91"></a>构建语法树</h1>
<h2><a name="tddl_Rule-%E5%85%83%E6%95%B0%E6%8D%AE%26nbsp%3B"></a>元数据&nbsp;</h2>
<p><img src="http://dl2.iteye.com/upload/attachment/0093/5532/8ee4964c-dcf2-30d7-84f3-a387a380de2e.jpg" alt="" width="747" height="207" /></p>
<p>说明：</p>
<ul>
<li>元数据结构比较简单，主要是针对语法树中where条件的处理，每个条件都可以抽象为一组(And/Or)的Comparative组合.&nbsp;</li>
<li>做为通用组件，抽象了Comparative语法树构造器，允许tddl optimizer基于ASTNode实现，也允许外部用户基于自己特定的结构进行生成. &nbsp;</li>
</ul>
<p>默认支持的构造器：</p>
<ol>
<li>基于TDDL5 Optimizer的ASTNode，可查看：OptimizerRule相关使用Tddl-Rule组件的代码</li>
<li>基于string文本解析</li>
</ol>
<h2>基于string文本解析</h2>
<p>简单语法： KEY CMP VALUE [:TYPE]</p>
<ul>
<li>KEY： 类似字段名字，用户随意定义</li>
<li>CMP： 链接符，比如&lt; = &gt; 等，具体可查看Comparative中的定义</li>
<li>VALUE：对应的值，比如1</li>
<li>TYPE: 描述VALUE的类型，可选型，如果不填默认为Long类型。支持: int/long/string/date，可以使用首字母做为缩写，比如i/l/s/d</li>
</ul>
<p>几个例子：</p>
<ol>
<li>id = 1</li>
<li>id = 1 : long</li>
<li>id &gt; 1 and id &lt; 1 : long</li>
<li>gmt_create = 2011-11-11 : date</li>
<li>id in (1,2,3,4) : long</li>
</ol>
<h1><a name="tddl_Rule-%E8%A7%84%E5%88%99%E5%BA%93"></a>规则库</h1>
<p><img src="http://dl2.iteye.com/upload/attachment/0093/5556/c38e4271-2e5e-3790-8ec2-9e22615293a7.jpg" alt="" width="790" height="341" /></p>
<p>说明：</p>
<ul>
<li>TddlRuleConfig做为tddl-rule组件的整个上下文，允许同时存在多个版本. &nbsp;(比如配合数据做迁移时，动态切换规则的那一段状态)</li>
<li>每个Tddl规则库，都是一个VirtablTableRoot，其管理着多个VirtualTableRule.&nbsp;</li>
<li>每个VirtualTableRule对应一张逻辑表的规则定义，库规则和表规则，都可以进行定义，定义通过Rule对象来描述.&nbsp;</li>
<li>每个Rule对象，包含多个RuleColumn，也就是一个分库分表规则可以支持多个字段.&nbsp;</li>
<li>默认的Rule是先是基于Groovy动态脚本定义，以及支持按照多种类型的分库实现。默认支持按照id做hash，或者按照时间做滚动(多种时间纬度，比如按小时，天，月，年等)</li>
</ul>
<h2><a name="tddl_Rule-%E8%A7%84%E5%88%99"></a>规则定义</h2>
<p>规则的定义是整个tddl-rule中最难理解的一部分，所以单独展开来介绍，帮助大家更快理解和上手. &nbsp;</p>
<p>在介绍之前，首先需要思考几个问题：</p>
<ol>
<li>规则中配置都是基于xml，字符串解析后，如何来描述数据的类型，比如这个字段是date类型，需要按照时间对象进行处理.&nbsp;</li>
<li>sql查询中会有全库扫描的需求，如何通过规则来进行描述整个数据库的分库分表的拓扑结构. &nbsp;</li>
</ol>
<p>tddl中会解决这两个问题，特殊设计了一种表达式：#user_id,1_number,4#&nbsp;</p>
<p>解释一下：</p>
<p>a. &nbsp;整个表达式通过前后两个#来区分不同的字符串表达式，表达式解析中，会通过#(.*)#进行正则匹配提取.&nbsp;</p>
<p>b. &nbsp;表达式中的一个分为3个部分：</p>
<ol>
<li>user_id表示分表字段名</li>
<li>1_number标示当前的数据自增步长和类型(下划线_做为分隔符)，number对应于AtomIncreaseType中的类型. &nbsp;(支持number,hour,date,month,year)这几类. &nbsp;如果是1_hour，那代表是按1小时进行自增.&nbsp;</li>
<li>最后一个数字4，可以理解代表整个分表的总数，比如需要做全库扫描时，需要进行遍历的表数. &nbsp; 【针对按照字符串hash时，这个数字会大于分表的总数，这个后面会介绍下】</li>
</ol>
<p>举几个例子说明第2,3个参数的实际意义：</p>
<p>例子1:</p>
<p>数据表：admin_{00}表，按user_id取模分为4张表. &nbsp;对应的Rule定义为：#user_id,1_number,4# % 4</p>
<p>SQL : &nbsp;select * from admin where user_id &gt; 2，对于这样一条sql，tddl为了要知道的是它需要在哪些表上执行</p>
<ol>
<li>通过解析sql之后的到的参数名是'user_id',并且comparative参数值是'&gt; 2'</li>
<li>因为&gt;2是一个范围查询，TDDL开始进行参数枚举： 【#user_id,1,4# % 4 中第二个字段表示枚举的步长，这里配置的值是1, 起始给定的参数值是2】<br />(1).&nbsp;user_id = (2+1=3)%4 运算得到&nbsp;admin_03,枚举次数1<br />(2). user_id = (3+1=4)%4&nbsp;运算得到&nbsp;admin_00,枚举次数2<br />(3). user_id = (4+1=5)%4&nbsp;运算得到&nbsp;admin_01,枚举次数3<br />(4). user_id = (5+1=6)%4&nbsp;运算得到&nbsp;admin_02,枚举次数4<br />到此，TDDL发现枚举次数达到了4次，也就是 #user_id,1,4#中第三个参数的值，那么停止枚举.&nbsp;</li>
<li>经过枚举，最终得到的表为：admin_03,admin_00,admin_01,admin_01,admin_02，也就是执行了一次全表扫描 【对比sql：select * from admin where user_id &gt; 2，我们的意图也就是进行一次全表扫描】</li>
</ol>
<p>例子2:</p>
<p>数据表：log_{00}表，按照gmt_create日期做滚动，并且只保留一个月的数据，对应的Rule定义为：#gmt_create,1_date,31# % 32</p>
<p>SQL : &nbsp;select * from log where gmt_create &gt; '2013-12-24' and gmt_create &lt;= '2013-12-27'，对于这样的一条sql，tddl为了要知道的是它需要在哪些表上执行</p>
<ol>
<li>通过解析sql之后的到的参数名是'gmt_create',并且comparative参数值为'&gt;2013-12-24 and&nbsp;gmt_create &lt;= 2013-12-31'&nbsp;</li>
<li>因为'&gt;2013-12-24 and&nbsp;gmt_create &lt;&nbsp;2013-12-26' 是个范围查询，TDDL开始进行参数枚举：【#gmt_create,1_date,31# % 31 中第二个字段表示枚举的步长，配置的值是1_date，表式按天滚动】<br />(1). gmt_create = (2013-12-24 &nbsp;+ 1 day) % 32 运算得到 log_25　【&gt;2013-12-24，是开区间】<br />(2). gmt_create =&nbsp;(2013-12-25 &nbsp;+ 1 day) % 32&nbsp;运算得到 log_26<br />(3).&nbsp;gmt_create =&nbsp;(2013-12-26 &nbsp;+ 1 day) % 32&nbsp;运算得到 log_27&nbsp; 【&lt;=2013-12-27，是闭区间】<br />到此，TDDL发现枚举次数达到了３次，而不是默认定义中的31次，在枚举遍历的时候会和当前的comparative中的范围值进行判断.&nbsp;</li>
<li>经过枚举，最终得到的表为：log_25,log_26,log_27，也就是查询这三个日期内对应表的数据.&nbsp;&nbsp;</li>
</ol>
<h2><a name="tddl_Rule-%E8%A7%84%E5%88%99%E7%AE%A1%E7%90%86"></a>规则管理</h2>
<p>规则目前是通过spring bean xml来定义Rule，选择spring主要的考虑是减少大家熟悉成本，没有特别的因素.</p>
<p>目前spring只管理Rule对象的创建和销毁，规则计算过程中，不会涉及和spring的相关调用.&nbsp;</p>
<p>规则的配置方式：</p>
<ul>
<li>本地规则</li>
<li>远程规则 【建议使用，支持diamond运行时推送，客户端可即时生效，可解决数据扩容时对应用的无缝切换，远程更新规则，客户端不需要发布和重启】</li>
</ul>
</div>
<div class="iteye-blog-content-contain">
<h1><a name="tddl_Rule-%E8%A7%84%E5%88%99%E8%AE%A1%E7%AE%97"></a>规则计算</h1>
<h2><a name="tddl_Rule-%E5%B7%A5%E4%BD%9C%E5%8E%9F%E7%90%86"></a>工作原理</h2>
<p>规则计算主要是针对VirtualTableRule对象，获取其定义的DbRules和TbRules，根据当前Comparative语法树中的参数进行组合计算.&nbsp;</p>
<p>通过规则定义的章节，已经向大家展示了基本的规则的用法，但实际规则计算中涉及的会相对复杂，复杂度增加的几个因素：</p>
<ol>
<li>分库/分表同时存在</li>
<li>多个分库字段</li>
<li>可选分库分表字段【比如一个表是按照两个字段进行分库分表，如果只提供一个字段时，需要进行部分表的扫描】</li>
<li>in分库分表枚举值追踪 【需要记录产生这个分库分表结果的枚举值，比如可通过user_id = 1，计算出表在admin_01上，那id in (1,2)，会根据计算出表的不同，发到admin_01上的条件就会变为id in (1)，admin_02上的条件就会变为id in (2)，这样的优化在对于id in的条件数比较多时非常有效】&nbsp;</li>
<li>自定义groovy规则</li>
</ol>
<p>在介绍规则计算之前，首先要了解规则计算中一个最重要的概念：Samples(枚举值或称描点). &nbsp;&nbsp;</p>
<p>Samples可以理解为一个排列组合枚举中的一种组合的记录，遍历完整个排列组合后，可以得到一组Samples.&nbsp;</p>
<p>比如：id in (1,2) and name in ('ljh','hlh')， &nbsp;id = 1 and name = 'ljh' &nbsp;就是一个排列组合的值，就是一个Samples.&nbsp;</p>
<p>了解了基本概念，再来看一下规则计算的流程：</p>
<ol>
<li>首先根据ComparativeMapChoicer和当前VirtualTableRule中的Rule定义，找到匹配的分库和分表的Rule. &nbsp;【一个表允许同时存在多份Rule，根据对应的参数进行自动匹配Rule，运行时选择】</li>
<li>生成分库分表字段的枚举值列表. &nbsp;【比如分库字段A的枚举值，分库字段B的枚举值，最终的A,B一起的枚举值就是A * B组合的一个笛卡尔积】</li>
<li>遍历枚举值列表，调用Rule.calculate()进行计算. &nbsp;【目前Rule计算的实现使用Groovy】<br />比如分表Rule定义： #id,1_number,1024# % 4 ，会被编译编译为Groovy的脚本，对应的#id,1_number,1024#会被替换为map.get("id")的调用. 而对应的map就是枚举值对象。所以每个枚举值对象都会计算出一个结果，遍历完所有的枚举值后进行去重，所得的结果就是分库分表的结果.&nbsp;</li>
</ol>
<p>目前支持规则计算的操作符：</p>
<ol>
<li>GreaterThan(&gt;)</li>
<li>GreaterThanOrEqual(&gt;=)</li>
<li>Equivalent(=)</li>
<li>NotEquivalent(!=)</li>
<li>LessThan(&lt;)</li>
<li>LessThanOrEqual(&lt;=)</li>
</ol>
<p>sql例子：</p>
<ol>
<li>where id = 1 &nbsp;【直接hash计算】</li>
<li>where id &gt; 1 &nbsp;【半开区间，会是个全库扫描】</li>
<li>where id &gt;= 1 【半开区间，会是个全库扫描】</li>
<li>where id &lt; 5&nbsp;【半开区间，会是个全库扫描】</li>
<li>where id &lt;=5 &nbsp;【半开区间，会是个全库扫描】</li>
<li>where id &gt; 1 and id &lt; 4 【部分区间枚举】</li>
<li>where id &gt;=1 and id &lt;=4 【部分区间枚举，between 1 and 4可转化为此模式】</li>
<li>where id = 1 or id = 2 or id =3 【批量hash计算，id in (1,2,3)可转化为此模式】</li>
<li>where id &gt; 1 and id &lt; 10 &nbsp;and ( id = 2 or id =11) &nbsp;【目前不支持，限制：同一个字段上and操作只允许为两个简单对象，不能出现嵌套and/or，需要进行条件merge处理】</li>
</ol>
<p>下面具体介绍一下，不同条件下枚举值生成的实现.&nbsp;</p>
<h2><a name="tddl_Rule-%E5%88%86%E5%BA%93%2F%E5%88%86%E8%A1%A8%E5%90%8C%E6%97%B6%E5%AD%98%E5%9C%A8"></a>分库/分表同时存在</h2>
<p>例子：</p>
<ul>
<li>分库&nbsp;(#user_id,1,64#.longValue() % 64).intdiv(32)</li>
<li>分表(#user_id,1,64#.longValue() % 64</li>
</ul>
<p>比如user表希望进行即分库又分表，比如按照user_id取模划分64张表,表明具体为'user_0000'-'user_0063'</p>
<ul>
<li>'user_0000'-'user_0031' 在'TDDL_0000_GROUP'中</li>
<li>'user_0032'-'user_0063' 在'TDDL_0001_GROUP'中</li>
</ul>
<p>此时的枚举逻辑会有所变化，枚举算法：</p>
<ol>
<li>首先按照分库的Rule规则进行计算，同时记录每个分库的计算结果对应的枚举值　【比如计算出TDDL_0000_GROUP，对应的枚举值为0~31.】</li>
<li>然后基于每个分库的计算结果对应的枚举值，再按照分表的Rule规则进行枚举计算，最后得出整个的分库分表规则</li>
</ol>
<p>总结需要额外考虑问题：</p>
<ol>
<li>分库分表有无公共字段　【无影响，各自算各自的】</li>
<li>分库分表有公共字段　【有影响，先算库规则，基于库规则的枚举值，再算表规则】<br />a. 库规则和表规则的步长，类型，范围值都一样<br />b.&nbsp;库规则和表规则的步长，类型，范围值存在不一样【比如库规则是1_month，按照月进行分库，表规则是1_date，按照天进行分表】</li>
</ol>
<h2><a name="tddl_Rule-%E5%A4%9A%E4%B8%AA%E5%88%86%E5%BA%93%E5%88%86%E8%A1%A8%E5%AD%97%E6%AE%B5"></a>多个分库分表字段</h2>
<p>相关需求：</p>
<ol>
<li>日志按照天进行划分，数据量还过大，需要再按照id进行hash分表. &nbsp; 对应的规则可能就是&nbsp;#gmt_create,1_date,31#&nbsp;% 32 + "_" +&nbsp;#id,1_number,4#&nbsp;% 4.&nbsp;</li>
</ol>
<p>此时的枚举逻辑会有所变化，枚举算法：</p>
<ol>
<li>各自计算出单个字段的枚举值列表</li>
<li>将多个字段的枚举值列表进行全排列算法，得出每一种组合的可能性. 核心代码类Samples.java</li>
<li>按照分库/分表枚举算法，得出枚举值列表.</li>
</ol>
<h2><a name="tddl_Rule-%E5%8F%AF%E9%80%89%E5%88%86%E5%BA%93%E5%88%86%E8%A1%A8%E5%AD%97%E6%AE%B5"></a>可选分库分表字段</h2>
<p>相关需求：</p>
<ul>
<li>全库扫描 【不提供分库字段的条件】</li>
<li>多字段部分表扫描 【比如日志按照时间＋id hash进行分库分表，如果用户需要查询每条id的记录时，需要对时间范围进行枚举遍历】</li>
</ul>
<p>可选配置：(字段信息后加个?代表optional)</p>
<pre name="code" class="java">#column?,1_number,1024</pre>
&nbsp;
<p>此时的枚举逻辑会有所变化，枚举算法：</p>
<ul>
<li>计算出存在字段条件的枚举值列表</li>
<li>针对不存在字段条件的，按照Rule定义中的值进行枚举. 定义：#gmt_create,1_date,31#</li>
<li>按照多个分库字段的枚举算法，得出最终的枚举值列表.&nbsp;</li>
</ul>
<h2><a name="tddl_Rule-in%E5%88%86%E5%BA%93%E5%88%86%E8%A1%A8%E6%9E%9A%E4%B8%BE%E5%80%BC%E8%BF%BD%E8%B8%AA"></a>in分库分表枚举值追踪</h2>
<p>相关需求：</p>
<ul>
<li>in的批量查询</li>
<li>tddl5中join模式的Index Loop Join</li>
</ul>
<p>目前tddl中对于in的支持是转化为OR模式，比如id in (1,2,3) 会转化为 id = 1 or id = 2 or id = 3.&nbsp;</p>
<p>此时的枚举逻辑会有所变化，枚举算法：</p>
<ol>
<li>计算出条件的枚举值列表</li>
<li>调用rule进行运算得出分库分表值，同时记录当前的枚举值做为Field对象，返回. &nbsp;</li>
</ol>
<h2><a name="tddl_Rule-%E8%87%AA%E5%AE%9A%E4%B9%89groovy%E8%A7%84%E5%88%99"></a>自定义groovy规则</h2>
<p>整个规则的执行是通过groovy脚本的方式，目前实现了一些常见方法做为static method，方便客户端调用. &nbsp;</p>
<p>可参见：&nbsp;com.taobao.tddl.rule.impl.groovy.GroovyStaticMethod</p>
<p>如果用户需要引入自定义的扩展类，可设置extraPackages属性：</p>
<pre name="code" class="java">&lt;property name="extraPackages"&gt;
          &lt;list&gt;
             &lt;value&gt;com.taobao.tddl.rule.extrapackage.AppUtils&lt;/value&gt;
          &lt;/list&gt;
&lt;/property&gt;</pre>
</div>
<h1><a name="tddl_Rule-%E8%A7%84%E5%88%99%E9%85%8D%E7%BD%AE%E8%AF%A6%E8%A7%A3"></a>规则配置详解</h1>
<div class="iteye-blog-content-contain">
<h2><a name="tddl_Rule-%E5%90%AF%E5%8A%A8tddl%E8%A7%84%E5%88%99"></a>启动tddl规则</h2>
<p>spring启动</p>
<pre name="code" class="java">&lt;bean id="rule" class="com.taobao.tddl.rule.TddlRule" init-method="init"&gt;
   &lt;!-- 
      默认为远程规则，如果要强制使用本地规则，可通过设置appRuleFile属性，指向本地的rule定义文件即可
   --&gt;
   &lt;!--
   &lt;property name="appRuleFile" value="V0#classpath:app/tddl-rule.xml"/&gt;
   --&gt;
   &lt;property name="appName" value="TDDL_SAMPLE"/&gt;
&lt;/bean&gt;</pre>
</div>
<div class="iteye-blog-content-contain">编程启动</div>
<div class="iteye-blog-content-contain">
<pre name="code" class="java">TddlRule rule = new TddlRule();
rule.setAppName("tddl_sample");
// 默认为远程规则，如果要强制使用本地规则，可通过设置appRuleFile属性，指向本地的rule定义文件即可
// rule.setAppRuleFile("V0#classpath:app/tddl-rule.xml");
rule.init();&nbsp;</pre>
</div>
<div class="iteye-blog-content-contain">
<p>说明</p>
<ol style="font-size: 14px;">
<li>TddlRule默认为使用远程规则</li>
<li>如果要启用本地规则，需要设置appRuleFile为本地文件<br />文件的加载方式支持spring风格的classpath，加载代码使用spring的实现：&nbsp;org.springframework.core.io.support.PathMatchingResourcePatternResolver</li>
</ol>
<h2><a name="tddl_Rule-%E8%A7%84%E5%88%99%E6%96%87%E4%BB%B6%E9%85%8D%E7%BD%AE"></a>规则文件配置</h2>
</div>
<div class="iteye-blog-content-contain">
<pre name="code" class="xml">&lt;?xml version="1.0" encoding="utf-8"?&gt;
&lt;!DOCTYPE beans PUBLIC "-//SPRING//DTD BEAN//EN" "http://www.springframework.org/dtd/spring-beans.dtd"&gt;
&lt;beans&gt;
  &lt;!-- 这个bean配置为TDDL规则总配置 --&gt;
  &lt;bean id="vtabroot" class="com.taobao.tddl.rule.VirtualTableRoot" init-method="init"&gt;
    &lt;!-- 没有被配置在tableRules的逻辑表都将在这个group里，以单表形式执行 --&gt;
    &lt;property name="defaultDbIndex" value="TDDL_DEFAULT_GROUP"/&gt;  
    &lt;!-- 数据库类型,默认是mysql --&gt;
    &lt;property name="dbType" value="MYSQL"&gt;&lt;/property&gt; 
    &lt;!-- 该map配置有分表的逻辑表，有几个表有分表就配置几个键值对(该事例表示只有三个表需要分表)--&gt;
    &lt;property name="tableRules"&gt;
      &lt;map&gt; 
        &lt;!-- key是逻辑表名，value指的是对应具体配置的id --&gt;
        &lt;entry key="user" value-ref="user_bean"&gt;&lt;/entry&gt; 
        &lt;!-- 逻辑表名为admin，具体的分表规则在id="admin_bean"的配置中 --&gt;
        &lt;entry key="admin" value-ref="admin_bean"&gt;&lt;/entry&gt; 
        &lt;!-- 这张表是单表，可以配置在这，不配置的话默认走defaultDbIndex --&gt;
        &lt;entry key="picture" value-ref="picture_bean"&gt;&lt;/entry&gt; 
      &lt;/map&gt;
    &lt;/property&gt;
  &lt;/bean&gt;

  &lt;!-- 按照user_id取模划分64张表,表明具体为'user_0000'-'user_0063'，
  'user_0000'-'user_0031' 在'TDDL_0000_GROUP'中，
  'user_0032'-'user_0063' 在'TDDL_0001_GROUP'中 --&gt;
  &lt;bean id="user_bean" class="com.taobao.tddl.rule.TableRule"&gt;
    &lt;!-- groupKey格式框架，{}中的数将会被dbRuleArray的值替代，并保持位数 --&gt;
    &lt;property name="dbNamePattern" value="TDDL_{0000}_GROUP"/&gt; 
    &lt;!-- 具体的分库规则 --&gt;
    &lt;property name="dbRuleArray"&gt; 
      &lt;!-- 按照user_id取模划分64张表，结果除以32后分到两个库中 --&gt;
      &lt;value&gt;(#user_id,1,64#.longValue() % 64).intdiv(32)&lt;/value&gt; 
    &lt;/property&gt;
    &lt;!-- 具体表名格式框架，{}中的数将会被tbRuleArray的值替代，并保持位数 --&gt;
    &lt;property name="tbNamePattern" value="user_{0000}"&gt;&lt;/property&gt; 
    &lt;!-- 具体的分表规则 --&gt;
    &lt;property name="tbRuleArray"&gt; 
      &lt;!-- 按照user_id取模划分64张表 --&gt;
      &lt;value&gt;#user_id,1,64#.longValue() % 64&lt;/value&gt; 
    &lt;/property&gt;
    &lt;!-- 全表扫描开关，默认关闭，是否允许应用端在没有给定分表键值的情况下查询全表 --&gt;
    &lt;property name="allowFullTableScan" value="true"/&gt; 
  &lt;/bean&gt;

  &lt;!-- 按照user_id取模划分4张表,表名具体为'admin_00'-'admin_03'，
  所有表都在'TDDL_DEFAULT_GROUP'中 --&gt;
  &lt;bean id="admin_bean" class="com.taobao.tddl.rule.TableRule"&gt;
    &lt;!-- 分库规则，该表没有分库，所有表都在这个group上 --&gt;
    &lt;property name="dbNamePattern" value="TDDL_DEFAULT_GROUP"/&gt; 
    &lt;property name="tbNamePattern" value="admin_{00}"&gt;&lt;/property&gt;
    &lt;property name="tbRuleArray"&gt;
      &lt;value&gt;#user_id,1,4#.longValue() % 4&lt;/value&gt;
    &lt;/property&gt;
  &lt;/bean&gt;

  &lt;!-- 即不分库也不分表 --&gt;
  &lt;bean id="picture_bean" class="com.taobao.tddl.rule.TableRule"&gt;
    &lt;property name="dbNamePattern" value="TDDL_DEFAULT_GROUP"/&gt; 
    &lt;property name="tbNamePattern" value="picture"&gt;&lt;/property&gt;
  &lt;/bean&gt;
&lt;/beans&gt;    </pre>
</div>
<div class="iteye-blog-content-contain">
<p>说明：</p>
<ul>
<li>需要定义一个VirtualTableRoot，对应bean id="vtabroot，同时声明init-method="init"</li>
<li>每个逻辑表需要单独定义一个TableRule，每个逻辑表都可以定义自己的分库分表条件. &nbsp;</li>
<li>每张逻辑表定义需要正式被启用，需要在VirtualTableRoot中的tableRules，定义逻辑表名和规则的映射.&nbsp;<br />比如&lt;entry key="user" value-ref="user_bean"&gt;&lt;/entry&gt;，这里对外的逻辑表名为user，用户可通过select * from user进行操作.&nbsp;</li>
</ul>
</div>
<h2><a name="tddl_Rule-%E8%A1%A8%E8%A7%84%E5%88%99%E5%AE%9A%E4%B9%89"></a>表规则定义</h2>
<p>每张表规则都需要单独定义TableRule对象，配置如下：</p>
<pre name="code" class="java">&lt;bean id="admin_bean" class="com.taobao.tddl.rule.TableRule"&gt;
//....
&lt;/bean&gt;</pre>
<p>常用参数列表：</p>
<table class="bbcode" style="table-layout: fixed; min-width: 400px; max-width: 650px;">
<tbody>
<tr>
<td>属性名</td>
<td>说明</td>
<td>默认值</td>
</tr>
<tr>
<td>dbNamePattern</td>
<td>定义库名：<br />1. TDDL_SAMPLE_GROUP_{0000} 占位表达式，dbRules计算结果替换{000}<br />2. TDDL_SAMPLE_GROUP_0 &nbsp;直接库名，不需要替换</td>
<td>无</td>
</tr>
<tr>
<td>dbRules</td>
<td>
<p>定义分库规则：</p>
<p>例子：&nbsp;<br />1. &nbsp;(#user_id,1,1024#.longValue() % 1024).intdiv(32)</p>
</td>
<td>无</td>
</tr>
<tr>
<td>tbNamePattern</td>
<td>
<p>定义表名：</p>
<p>1.&nbsp;TDDL_SAMPLE_{0000}&nbsp;占位表达式，tbRules计算结果替换{000}</p>
<p>2. TDDL_SAMPLE_0 &nbsp;直接库名，不需要替换</p>
</td>
<td>无</td>
</tr>
<tr>
<td>tbRules</td>
<td>定义分表规则：<br />例子：&nbsp;<br />1. &nbsp;#user_id,1,1024#.longValue() % 1024</td>
<td>无</td>
</tr>
<tr>
<td>allowFullTableScan</td>
<td>是否允许进行全表扫描</td>
<td>false</td>
</tr>
<tr>
<td>broadcast</td>
<td>是否为广播表或者全局表</td>
<td>false</td>
</tr>
<tr>
<td>joinGroup</td>
<td>
<p>一个特殊标识<br />用途：<br />两张有分库的表进行join时，尝试下推到每个数据库分库上执行join<br />a.如果有定义joinGroup并且值不同，认为不是同一个join group，不可下推</p>
<p>b.如果未定义joinGroup，则自动通过分库分表结果判断，相同则下推join.</p>
</td>
<td>null值</td>
</tr>
<tr>
<td>extraPackages</td>
<td>groovy rule计算的扩展代码，定义后，static方法可在rule中直接引用</td>
<td>无</td>
</tr>
<tr>
<td>dbType</td>
<td>数据库类型，目前暂没用，后续引入其他存储时会启用</td>
<td>MYSQL</td>
</tr>
</tbody>
</table>
<h2><a name="tddl_Rule-%E5%B8%B8%E7%94%A8%E8%A7%84%E5%88%99%E7%A4%BA%E4%BE%8B"></a>常用规则示例</h2>
<p>Groovy javaodc :</p>
<ul>
<li>number &nbsp;<a style="font-size: 12px; line-height: 1.5;" href="http://groovy.codehaus.org/groovy-jdk/java/lang/Number.html">http://groovy.codehaus.org/groovy-jdk/java/lang/Number.html</a></li>
<li>string&nbsp;<a href="http://groovy.codehaus.org/groovy-jdk/java/lang/String.html">http://groovy.codehaus.org/groovy-jdk/java/lang/String.html</a></li>
</ul>
<p>例子：</p>
<ol>
<li>分区字段为Long类型<br />分库：&nbsp;&nbsp;(#user_id,1,1024#.longValue() % 1024).intdiv(32) &nbsp; &nbsp;// intdiv为groovy中的number的方法<br />分表：&nbsp;&nbsp;#user_id,1,1024#.longValue() % 1024</li>
<li>分区字段为String类型<br />分库： (#user_name,1,10000#.hashcode().abs()&nbsp;% 1024).intdiv(32) &nbsp;// 注意枚举范围为10000，因为hashcode值会有碰撞，如果只是1024次无法枚举所有的分库分表.<br />分表：#user_name,1,10000#.hashcode().abs()&nbsp;% 1024</li>
<li>分区字段为date类型<br />按年天分区：&nbsp;getCalendar(#gmt_create,1_date,366#).get(Calendar.DAY_OF_YEAR)<br />按年分区: &nbsp; yyyy(#gmt_create,1_year,12#)<br />按月分区: &nbsp; mm(#gmt_create,1_month,12#)</li>
</ol>
<div class="iteye-blog-content-contain">
<h1><a name="tddl_Rule-%E4%BD%BF%E7%94%A8%E4%BE%8B%E5%AD%90"></a>使用例子</h1>
<p>1. &nbsp;首先定义rule，可参考规则管理中的配置示例.&nbsp;</p>
<p>如果需要更多复杂的规则，可参考：[[ComplexRule]]</p>
<p>2. &nbsp;客户端代码</p>
<pre name="code" class="java">TddlRule rule = new TddlRule();
rule.setAppName("tddl_sample");
rule.init();
// ....
// 计算分库分表
MatcherResult result = rule.route("nserch", "message_id = 1");
//MatcherResult result = rule.route("nserch", "message_id in (996,997,998,999,1000,1001,1002,1003,1004):long");
List&lt;TargetDB&gt; dbs = result.getCalculationResult();
for (TargetDB db : dbs) {
    // 分库遍历
    for (String table : db.getTableNames()) {
        // 分表遍历
        System.out.println(table);
    }
}</pre>
</div>