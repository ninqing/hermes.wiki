<div class="iteye-blog-content-contain" style="font-size: 14px;">
<h1>执行器概况</h1>
<p>&nbsp;&nbsp;&nbsp; TDDL的执行器，根据执行计划，到指定的数据节点进行查询操作，并在指定节点上完成相应的聚合操作，最终返回一个ResultSet给用户。</p>
<p>&nbsp;&nbsp;&nbsp;</p>
<h1>执行器架构</h1>
<p><br /><img src="http://dl2.iteye.com/upload/attachment/0093/4882/5ce11e03-9c40-3907-a240-b14f666f367f.png" alt="" /><br />&nbsp;<br /><br /></p>
<p>&nbsp;&nbsp;&nbsp; 执行器分为两个部分，Cursor和Handler。</p>
<p>&nbsp;&nbsp;&nbsp; Cusor是一种装饰器，主要方法为next()，每一种Cursor只完成单一的一项功能。例如，Limit Cursor用于从底层Cursor取出指定条数的记录，Column Alias Cursor用于将从底层取出来的数据进行别名替换。Cursor以Cursor树的形式存在。</p>
<p>&nbsp;&nbsp;&nbsp; Handler用于将执行计划翻译成Cursor树。对应于执行计划中的节点类型，用于查询的Handler也分为三种</p>
<ul>
<li>MergeHandler</li>
<li>JoinHandler</li>
<li>QueryHandler</li>
</ul>
<h1>Handler</h1>
<p><br /><img src="http://dl2.iteye.com/upload/attachment/0093/4888/fb54acf2-f86d-3f3a-b1a0-5758e3ce6e22.jpg" alt="" width="616" height="406" /><br />&nbsp;</p>
<h2>QueryHandlerCommon</h2>
<p>&nbsp;&nbsp;&nbsp; 此为所有用于查询的Handler的基类，包含各个Handler在完成各自特有的查询功能后的一些共用的后续处理操作，这些操作包括并按照以下<strong>顺序</strong>进行：</p>
<ol>
<li>调用子类的doQuery()，方法，生成该执行计划节点的基础Cursor，如Join节点会生成相应策略的JoinCursor，Merge节点会生成MergeCursor，Query节点会生成对应存储的QueryCursor。</li>
<li>对result filter进行处理，生成一个ResultFilterCursor，在next过程中，过滤掉不符合result filter的数据。</li>
<li>对聚合函数和group进行处理，如果数据对于group by无序，则先调用order by逻辑，生成相应策略的OrderByCursor对数据进行排序，最终生成AggregateCursor进行group by和聚合函数的操作。</li>
<li>处理having filter，在聚合之后对数据进行过滤，逻辑与对result filter的处理相同。</li>
<li>处理distinct，如果数据对于distinct列无序，则先调用order by逻辑，生成相应策略的OrderByCursor对数据进行排序，最终生成DistinctCursor进行去重操作。</li>
<li>处理执行计划中显式指定的order by，生成相应策略的OrderByCursor对数据进行排序。</li>
<li>处理执行计划中的limit条件，生成LimitCursor，过滤掉前面不符合要求的数据，并在返回要求的数据条数后停止。</li>
<li>处理列的投影与别名，将select中不存在的列过滤掉，并完成结果中列的名字替换为别名，表的名字替换为别名，生成ColumnAliasCursor。</li>
</ol>
<h2>QueryHandler</h2>
<p>&nbsp;&nbsp;&nbsp; QueryHandler用于执行计划中Query节点的翻译。</p>
<p>&nbsp;&nbsp;&nbsp; QueryHandler按照以下逻辑对Query节点进行翻译：</p>
<ol>
<li>如果Query节点包含子节点，则先调用执行器中的其他Handler对子节点进行处理。</li>
<li>判断Query中的KeyFilter是等值查询还是范围查询，如果是等值查询，则生成对应存储的QueryCursor，如果是范围查询，则生成对应存储的RangeCursor。</li>
<li>调用QueryHandlerCommon中的逻辑对生成的Cursor进行进一步的包装。</li>
</ol>
<h2>JoinHandler</h2>
<h3>IndexNestedLoopJoinHandler/NestedLoopJoinHandler</h3>
<p>&nbsp;&nbsp;&nbsp; 这两种Join策略对底层数据无要求，因此直接调用执行器，对左右子节点进行处理，生成两个子Cursor，然后将两个子Cursor包装成IndexNestedLoopJoinCursor或者NestedLoopJoinCursor。</p>
<p>&nbsp;&nbsp;&nbsp; 最后调用QueryHandlerCommon中的逻辑对生成的Cursor进行进一步包装。</p>
<h3>SortMergeJoinHandler</h3>
<p>&nbsp;&nbsp;&nbsp; SortMergeJoin要求左右两边的数据均按照Join列有序，因此可能需要对底层的数据进行二次处理后才能进行Join。按照以下顺序进行操作：</p>
<ol>
<li>调用执行器，对左右子节点进行处理，并生成两个子Cursor</li>
<li>判断两个子Cursor的数据是否按照Join列有序，如果无序，则调用order by逻辑，对子Cursor进行包装，使其数据按照Join列有序</li>
<li>将符合要求的两个子Cursor生成一个SortMergeJoinCursor</li>
<li>调用QueryHandlerCommon中的逻辑对生成的Cursor进行进一步的包装。</li>
</ol>
<h2>MergeHandler</h2>
<p>&nbsp;&nbsp;&nbsp; MergeHandler对执行计划中的Merge节点进行翻译，操作如下：</p>
<ol>
<li>调用执行器，将子节点生成多个子Cursor。<strong>这里MergeHandler会根据执行计划的要求，选择串行执行，或者并行执行。</strong></li>
<li>如果子节点为insert/delete/update/replace，则生成一个AffectRowsCursor，将各个子节点的affect rows进行合并。</li>
<li>如果Merge为一个Union操作，则调用order by逻辑，保证数据有序，并进行去重操作。</li>
<li>生成一个MergeCursor，对子Cursor的数据进行一个简单的合并。</li>
<li>调用QueryHandlerCommon中的逻辑对生成的Cursor进行进一步的包装。</li>
</ol>
<p>&nbsp;&nbsp;&nbsp; 在并行执行时，用户可以选择每个查询单独使用一个线程池，或者一个Datasource公用一个线程池。</p>
<br />
<h1>Order By</h1>
<p>&nbsp;&nbsp;&nbsp; 在目前的TDDL5版本中，排序操作被大量使用，如Group By，Distinct，Join等操作中。排序是TDDL5的一个核心组件。</p>
<p>&nbsp;&nbsp;&nbsp; 在TDDL5的执行器中，会根据底层Cursor数据的顺序来确定所使用的排序策略，这些策略包括</p>
<ol>
<li>当所要求的顺序和已有的顺序完全一致时，直接返回底层Cursor。</li>
<li>当所要求的顺序和已有的顺序完全相反时，使用ReverseCursor对底层数据进行反转（前提是底层存储支持prev操作）。</li>
<li>当底层为多个Cursor的Merge，并且每一个子Cursor的数据顺序都与所要求的顺序一致时，使用MergeSortedCursors进行归并排序。</li>
<li>若非上述三种情况，则使用临时表对数据进行排序。</li>
</ol>&nbsp;&nbsp;&nbsp; 1、2两种策略比较简单，不再赘述。这里主要说明下3、4两种策略。</div>
<div class="iteye-blog-content-contain" style="font-size: 14px;">
<h2>Merge Sorted</h2>
<p>&nbsp;&nbsp;&nbsp; 当子Cursor的顺序均为所需要的顺序，则使用<strong>MergeSortedCursor</strong>对子Cursor的数据进行有序归并。</p>
<p>&nbsp;&nbsp;&nbsp; Merge Sorted是TDDL5最为推荐的排序逻辑。由于order by条件多数情况下可以下推到存储上执行，所以客户端仅需要对数据做一个有序归并即可，开销很小，并且不占用内存。</p>
<p>&nbsp;</p>
<h3>&nbsp;&nbsp; 数据的比较</h3>
<p>&nbsp;&nbsp;&nbsp; 在Merge Sorted中，核心是对不同数据类型的数据进行比较。</p>
<p>&nbsp;&nbsp;&nbsp; 在TDDL5中，数据类型被抽象为了DataType类，数据在进行比较时，会调用相应类型的DataType接口的compare方法进行比较，对于不同的数据类型，比较的方式有所不同：</p>
<ol>
<li>数值类型，例如integer，long之类的，直接进行数值的比较。</li>
<li>日期类型，如datetime，time，timestamp等，转换成long之后进行比较。</li>
<li>string类型，进行忽略大小写的比较。注意，不同存储在对string进行order by操作时，依据可能不同。例如，MySQL中，对string类型进行order by，默认是不区分大小写的，但是可以同过配置，使之区分大小写。如果MySQL中区分了大小写，那么它的排序结果会和TDDL5期待的结果不一致，最终可能会导致结果的错误。目前版本的TDDL5还无法识别这种情况，因此在TDDL5中，如果需要对string字段进行order by操作，请务必让MySQL不区分大小写。</li>
<li>byte[]类型，byte数组的比较参考了MySQL的比较方式，详细请见数据类型相关章节。</li>
</ol>
<p>&nbsp;&nbsp;&nbsp;</p>
<h2>临时表</h2>
<p>&nbsp;&nbsp;&nbsp; 在TDDL5中，如果出现了order by无法下推，也无法做有序归并的情况时，会使用临时表来对数据进行排序。</p>
<p>&nbsp;&nbsp;&nbsp; TDDL5使用Berkeley DB JAVA Edition（以下简称BDB）来作为临时表。BDB是一个嵌入式Key-Value数据库，使用B树作为存储，因此只要将要排序的数据按照排序字段作为key，存到BDB的表中，取出的数据即按照排序字段有序。</p>
<p>&nbsp;&nbsp;&nbsp; 在TDDL5中，临时表在<strong>TempTableCursor</strong>中实现。这个Cursor会将底层的Cursor中的数据全部取出，并存在一个BDB临时表中。在调用该Cursor的next()方法时，数据会从临时表中依次取出。</p>
<p>&nbsp;&nbsp;&nbsp; 使用BDB作为临时表有以下好处：</p>
<ol>
<li>无需自行实现复杂的B树结构，BDB久经验证，更为安全</li>
<li>BDB可以自己管理内存，当数据量较小的情况下，数据会全部保存在内存中，当数据量比较大的时候，数据会自动被写到磁盘上，进行外部排序，不至于将内存撑爆。</li>
<li>数据量亦可以通过参数进行限制，如临时表最大存储多少数据，多大的数据会被写到磁盘等。</li>
<li>临时表的创建删除均有BDB管理。</li>
</ol>&nbsp;&nbsp;&nbsp; TDDL5亦留有临时表的接口，用户可以自由选择其他存储来作为临时表。</div>
<div class="iteye-blog-content-contain" style="font-size: 14px;">&nbsp;&nbsp;&nbsp; <strong>注意，由于在数据量比较大的情况下，临时表还是有不小的开销的，因此默认情况下TDDL5是关闭了临时表，在需要临时表的时候，TDDL5会抛出异常进行提示，请检查您的SQL，确定该查询使用临时表是否符合您的预期，若符合预期，可以通过添加hint的方式，或者设置Datasource的connection properties来开启临时表（方式详见admin guide）</strong>。
<h1>Group By</h1>
<h1>函数</h1>
<p>&nbsp;&nbsp;&nbsp; 函数分为两类：</p>
<ol>
<li>scalar函数，例如数学运算，日期计算，now等函数，特点是有多少数据，就会生成多少记录</li>
<li>aggregate函数，例如count，sum，max，min等，特点是在一个group内，只会生成一条记录</li>
</ol>&nbsp;&nbsp;&nbsp; 这两种函数在执行上是不同的。</div>
<div class="iteye-blog-content-contain" style="font-size: 14px;">&nbsp;&nbsp;&nbsp; TDDL5中，对函数做了如下的抽象。</div>
<div class="iteye-blog-content-contain" style="font-size: 14px;">&nbsp;&nbsp;&nbsp;<br /><img src="http://dl2.iteye.com/upload/attachment/0093/5116/a884b4e4-eb6b-3ef8-bae0-30d6df648333.jpg" alt="" width="642" height="520" /></div>
<div class="iteye-blog-content-contain" style="font-size: 14px;">&nbsp;&nbsp;&nbsp; 其中最为重要的两个接口：</div>
<div class="iteye-blog-content-contain" style="font-size: 14px;"><ol>
<li>serverMap，此接口用于数据节点上的运算，例如，Count函数的serverMap实现就是简单的加1操作。</li>
<li>serverReduce，此接口由于Merge节点上的运算，例如，Count函数的serverReduce实现就是将serverMap的结果进行相加。</li>
</ol>&nbsp;&nbsp;&nbsp; 同时，函数可以指定serverMap与serverReduce所需要的参数，类型，返回值的类型等信息。&nbsp;&nbsp;&nbsp; 函数的计算在<strong>AggregateCursor</strong>中完成。</div>
<div class="iteye-blog-content-contain" style="font-size: 14px;">
<h2>Scalar函数</h2>
<p>&nbsp;&nbsp;&nbsp; 对于每一条记录，scalar函数都会返回一条结果。由于scalar函数不涉及聚合逻辑，因此scalar函数的serverMap和serverReduce函数功能相同。实现一个scalar函数，只要实现ScalarFunction的compute接口即可。</p>
<h2>Aggregate函数</h2>
<p>&nbsp;&nbsp;&nbsp; 对于每一个group by分组，aggregate函数只会返回一个结果。因此aggregate函数的处理与group by的处理在一起。</p>
<p>&nbsp;&nbsp;&nbsp; AggregateCursor会将底层数据进行分组，然后将一个分组的每条数据依次传给每一个Aggregate函数。</p>
<p>&nbsp;&nbsp;&nbsp; 如果当前节点为数据节点，则将记录传给aggregate函数的serverMap接口，如count函数，对于每一条记录在serverMap中进行+1操作，当本组数据全部处理完毕，AggregateCursor将每个聚合函数的结果写到结果集中，返回给Merge节点继续处理。</p>
<p>&nbsp;&nbsp;&nbsp; 如果当前节点为Merge节点，则将数据节点返回的记录传给aggregate函数的serverReduce接口，如count函数，将每个数据节点返回的结果再一次进行汇总，同一个group的数据汇总完成后，将最后的结果写入结果集返回。</p>
<p>&nbsp;&nbsp;&nbsp; 对于avg函数，会做一个特殊处理，会将数据节点的avg展开为count/sum，在merge节点的时候合并为avg。</p>
<p>&nbsp;</p>
<p>&nbsp;&nbsp;&nbsp; TDDL5目前支持的聚合函数列表：</p>
<ul>
<li><strong>count</strong></li>
<li><strong>sum</strong></li>
<li><strong>max</strong></li>
<li><strong>min</strong></li>
<li><strong>avg</strong></li>
</ul>
<h1>Distinct</h1>
<p>&nbsp;&nbsp;&nbsp; TDDL5中目前distinct的处理方式为排序。</p>
<p>&nbsp;&nbsp;&nbsp; 对于底层的数据，handler会调用order by逻辑保证底层数据对于distinct逻辑有序。<strong>DistinctCursor</strong>会对有序的数据进行去重操作。</p>
<h1>Having</h1>
<p>&nbsp;&nbsp;&nbsp; having的处理在group by聚合之后。</p>
<p>&nbsp;&nbsp;&nbsp; 处理方式很简单，在AggregateCursor之上用ValueFilterCursor包装一下即可。</p>
<h1>Limit</h1>
<p>&nbsp;&nbsp;&nbsp; limit由<strong>LimitFromToCursor</strong>实现。</p>
<p>&nbsp;&nbsp;&nbsp; 简单的跳过一定数目的数据，并在返回需要条数的数据之后，丢弃剩余的数据。</p>
<h1>Join</h1>
<h2>Index Nested Loop Join</h2>
<p>&nbsp;&nbsp;&nbsp; 由<strong>IndexNestedLoopJoinMgetImplCursor</strong>完成。</p>
<p>&nbsp;&nbsp;&nbsp; 传统IndexNestedLoopJoin算法如下：</p>
<p>&nbsp;</p>
<pre name="code" class="java">function indexNestedLoop(relation left, relation right, attribute a)
    var relation output<br />    var row left_row<br />    var list right_matched_rows<br />    var attribute key<br />    foreach left_row in left<br />        key := left_row.a<br />        right_matched_rows := right.skipTo(key)    //right cursor use index to find the matched set<br />        add cross product of left_row and right_matched_rows to output<br />    return output</pre>
&nbsp; &nbsp; 算法的思路简单说，就是以左表为驱动表，遍历左表的每一条数据，从中拿出join列的值，然后用该值到右表去做一个索引查询，由此得到join的结果。</div>
<div class="iteye-blog-content-contain" style="font-size: 14px;">&nbsp; &nbsp; 具体几个存储的例子：</div>
<div class="iteye-blog-content-contain" style="font-size: 14px;">&nbsp; &nbsp; 如果右表是以HBase为代表的Key-Value存储，则join列需要为右表的row key，对于左表的每一个值，需要到hbase中做按照row key的查询。</div>
<div class="iteye-blog-content-contain" style="font-size: 14px;">&nbsp; &nbsp; 如果右表是MySQL、OceanBase等支持SQL的存储，则没有右表join列是否为索引的限制，因为右表的skipTo操作时以SQL的形式完成的，具体如何来查到相应的数据，底层的存储可以独立完成。当然，右表如果没有索引，Join的效率会比较低下。</div>
<div class="iteye-blog-content-contain" style="font-size: 14px;">&nbsp;&nbsp;&nbsp; 不过传统的Index Nested Loop Join在跨机join中存在一个缺陷，因为对于左表的每条记录，都要到右表去查，会导致网络交互过多。因此在TDDL5中，我们对Index Nested Loop Join做了一点改进。</div>
<div class="iteye-blog-content-contain" style="font-size: 14px;">&nbsp;&nbsp;&nbsp; 在TDDL5中，我们不再一条一条的去右表查数据，而是从左表读出一批数据，然后再到右表去批量的查询，这一批数据中，落到同一分库上的数据会被同时发往右表。这样可以极大的减少网络交互的次数，提升效率。改进后的算法如下：</div>
<div class="iteye-blog-content-contain" style="font-size: 14px;">
<pre name="code" class="java">function indexNestedLoop(relation left, relation right, attribute a)
    var relation output<br />    var row left_row
    var list left_sub_rows
    var map right_matched_rows    //a map ,which key is value of join columns and value is the row
    var set keys
    foreach left_row in left<br />        left_sub_rows.add(left_row)
        keys.add(left_row.a)<br /><br />        if left_sub_rows.size &gt; buffer_size<br />            right_matched_rows := right.mget(keys)    //right cursor use index to find the matched set<br />            do a normal hash join between left_sub_rows and right_matched_rows, and add result to output<br />            left_sub_rows.clear()<br />            keys.clear()
    return output</pre>
&nbsp; &nbsp; 以右表为MySQL举例说明改进后的Index Nested Loop Join的执行方式：</div>
<div class="iteye-blog-content-contain" style="font-size: 14px;">&nbsp;&nbsp;&nbsp; 查询为：select * from left join right on id=id and left.c1=10</div>
<div class="iteye-blog-content-contain" style="font-size: 14px;">&nbsp;&nbsp;&nbsp; 在左表执行一个查询语句，如select * from left where c1=10；</div>
<div class="iteye-blog-content-contain" style="font-size: 14px;">&nbsp;&nbsp;&nbsp; 遍历左表的结果集，从中取出若干条记录来，如3条记录（目前实际默认为20条，用户可以通过配置修改此数值）：</div>
<div class="iteye-blog-content-contain" style="font-size: 14px;">&nbsp;&nbsp;&nbsp;
<table class="bbcode" style="table-layout: fixed; min-width: 400px; max-width: 650px;">
<tbody>
<tr>
<td><strong>id</strong></td>
<td><strong>c1</strong></td>
<td><strong>c2</strong></td>
</tr>
<tr>
<td>1</td>
<td>10</td>
<td>100</td>
</tr>
<tr>
<td>2</td>
<td>10</td>
<td>110</td>
</tr>
<tr>
<td>3</td>
<td>10</td>
<td>120</td>
</tr>
</tbody>
</table>
&nbsp;&nbsp;&nbsp; 然后收集这一个子集中join列的值为一个set，{1，2，3}；</div>
<div class="iteye-blog-content-contain" style="font-size: 14px;">&nbsp;&nbsp;&nbsp; 把这一个join列的值的set发往右表左一个批量查询，假设{1}，{2，3}分别发往两个分库db1和db2，则MySQL的实现是，在两个分库上分别执行如下sql：</div>
<pre name="code" class="sql">    db1：select * from right where id=1；
    db2：select * from right where id in (2，3)；</pre>
<p>&nbsp;</p>
<div class="iteye-blog-content-contain" style="font-size: 14px;">&nbsp;&nbsp;&nbsp; 遍历右边的结果集，以join列的值为key，转换成一个map，假设如下：</div>
<div class="iteye-blog-content-contain" style="font-size: 14px;">
<table class="bbcode" style="table-layout: fixed; min-width: 400px; max-width: 650px;">
<tbody>
<tr>
<td><strong>id</strong></td>
<td><strong>id</strong></td>
<td><strong>c3</strong></td>
<td><strong>c4</strong></td>
</tr>
<tr>
<td rowspan="2">2</td>
<td>2</td>
<td>20</td>
<td>210</td>
</tr>
<tr>
<td>2</td>
<td>20</td>
<td>240</td>
</tr>
<tr>
<td>3</td>
<td>3</td>
<td>30</td>
<td>111</td>
</tr>
<tr>
<td rowspan="2">1</td>
<td>1</td>
<td>10</td>
<td>333</td>
</tr>
<tr>
<td>1</td>
<td>10</td>
<td>222</td>
</tr>
</tbody>
</table>
&nbsp;&nbsp;&nbsp; 最后将左表的子集和右表的map做一个简单的Hash Join，就能很容易的得出join结果。</div>
<div class="iteye-blog-content-contain" style="font-size: 14px;">&nbsp;&nbsp;&nbsp; 值得注意的是，由于Index Nested Loop Join是左表驱动，因此它只能完成inner join与left outter join，无法实现right outter join。同时，Index Nested Loop Join的结果继承了左表的顺序。</div>
<div class="iteye-blog-content-contain" style="font-size: 14px;">
<p>&nbsp;</p>
<h2>Nested Loop Join</h2>
<p>&nbsp;&nbsp;&nbsp; 在一些情况下，比如右表是一个很复杂但最终结果很少的查询，如果还使用Index Nested Loop Join，会导致右表的查询被反复计算，导致开销增大，因此，在有些情况下，Optimizer会选择使用Nested Loop Join。</p>
<p>&nbsp;&nbsp;&nbsp; Nested Loop Join的思路在于，右表的数据较小，可以缓存在内存中，每次遍历左表的同时去遍历内存中的右表，最终得出结果。</p>
<p>&nbsp;&nbsp;&nbsp; Nested Loop Join算法如下：</p>
<p>&nbsp;&nbsp;&nbsp;</p>
<pre name="code" class="java">  For each tuple r in R
     For each tuple s in S
        If r and s satisfy the join condition
           Then output the tuple &lt;r,s&gt;</pre>
&nbsp;&nbsp;&nbsp; 在TDDL5中，Nested Loop Join由<strong>BlockNestedLoopJoinCursor</strong>实现。
<p>&nbsp;</p>
<p>&nbsp;&nbsp;&nbsp; 出于和Index Nested Loop Join同样的左表驱动的原因，Nested Loop Join也无法实现right outter join，同时，结果的顺序也继承了左表的顺序。</p>
<p>&nbsp;</p>
<h2>Sort Merge Join</h2>
<p>&nbsp;&nbsp;&nbsp; Nested Loop Join/Index Nested Loop Join由于是左表驱动的，因此无法做right outter join和full outter join。并且，如果左右表有一定的顺序，这两种join策略也无法利用这个顺序使join性能提升，因此TDDL5还实现了Sort Merge Join。</p>
<p>&nbsp;</p>
<p>&nbsp;&nbsp;&nbsp; Sort Merge Join的算法如下，可参考wiki <a title="SortMergeJoin" href="http://en.wikipedia.org/wiki/Sort-merge_join" target="_blank">http://en.wikipedia.org/wiki/Sort-merge_join：</a></p>
<pre name="code" class="python"> function sortMerge(relation left, relation right, attribute a)
     var relation output
     var list left_sorted := sort(left, a) // Relation left sorted on attribute a
     var list right_sorted := sort(right, a)
     var attribute left_key, right_key
     var set left_subset, right_subset // These sets discarded except where join predicate is satisfied
     advance(left_subset, left_sorted, left_key, a)
     advance(right_subset, right_sorted, right_key, a)
     while not empty(left_subset) and not empty(right_subset)
         if left_key = right_key // Join predicate satisfied
             add cross product of left_subset and right_subset to output
             advance(left_subset, left_sorted, left_key, a)
             advance(right_subset, right_sorted, right_key, a)
         else if left_key &lt; right_key
            advance(left_subset, left_sorted, left_key, a)
         else // left_key &gt; right_key
            advance(right_subset, right_sorted, right_key, a)
     return output</pre>
&nbsp;
<pre name="code" class="java"> // Remove tuples from sorted to subset until the sorted[1].a value changes
 function advance(subset out, sorted inout, key out, a in)
     key := sorted[1].a
     subset := emptySet
     while not empty(sorted) and sorted[1].a = key
         insert sorted[1] into subset
         remove sorted[1]</pre>
&nbsp;&nbsp;&nbsp; Sort Merge Join的核心在于左右两表均按照join列有序，Join的过程就是一个有序的归并过程。如果下面存储支持流式，那么数据是一个流式的返回，Sort Merge Join的过程客户端几乎不会缓存任何数据，能够极大的节省内存空间。同时，Sort Merge Join在底层数据天然有序的情况下，无需对数据进行二次排序，效率非常高。</div>
<div class="iteye-blog-content-contain" style="font-size: 14px;">&nbsp;&nbsp;&nbsp; 当然，如果底层数据存储时并非是所期望的顺序，但是优化器又因为某些原因（如right join等）指定了Sort Merge Join，那么TDDL5的执行器在执行时，会先对数据进行排序，然后再执行Join操作。</div>
<div class="iteye-blog-content-contain" style="font-size: 14px;">&nbsp;&nbsp;&nbsp; <strong>Sort Merge Join支持left/right/full outter join。</strong></div>
<div class="iteye-blog-content-contain" style="font-size: 14px;">&nbsp;&nbsp;&nbsp; Sort Merge Join在TDDL5中由<strong>SortMergeJoinCursor</strong>实现。</div>
<div class="iteye-blog-content-contain" style="font-size: 14px;">&nbsp;</div>
<div class="iteye-blog-content-contain" style="font-size: 14px;">&nbsp;</div>
<div class="iteye-blog-content-contain" style="font-size: 14px;">
<p>&nbsp;</p>
<p>&nbsp;</p>
</div>