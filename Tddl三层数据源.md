<p><br /><br />&nbsp;&nbsp;&nbsp;&nbsp; TDDL5分为三层数据源结构</p>
<ol>
<li><a title="Matrix" href="https://github.com/tddl/tddl/wiki/Tddl_Matrix">Matrix</a>，主要负责数据的水平切分</li>
<li><a title="Group" href="https://github.com/tddl/tddl/wiki/Tddl_Group">Group</a>，主要负责主备与读写分离</li>
<li><a title="Atom" href="https://github.com/tddl/tddl/wiki/Tddl_Atom">Atom</a>，主要负责物理数据源的管理</li>
</ol>
<p>&nbsp;&nbsp;&nbsp; TDDL5中一个查询操作在三层数据源中的流程如下图：</p>
<p>&nbsp;<img src="http://dl2.iteye.com/upload/attachment/0093/5807/54242858-3a67-33e7-b760-a1ff6f67689d.jpg" alt="" /></p>
<p>&nbsp;&nbsp;&nbsp; 使用者通过JDBC，将SQL传递到TDDL5中，会按照以下流程进行执行：</p>
<ol>
<li>SQL Parser会将SQL解析并生成关系查询树；</li>
<li>Query Optimizer对关系查询树进行优化，生成由KV查询组成的执行计划；</li>
<li>在这个过程中，还将根据切分规则，对条件id=2与id=3进行计算，得出数据所在的节点。如在此例中，根据id % 3，得出id=2的数据在Group1上，id=3的数据在Group0上；</li>
<li>Client会将执行计划发送给Matrix层，Matrix层会按照执行计划中指定的Group，将执行计划发送给对应的Group，在Group层，由于非强一致的读请求，会将读操作随机分配到数据节点Atom上；</li>
<li>最终数据在Matrix上进行合并之后，结果返回给Client。</li>
</ol>
<p>&nbsp;</p>
<p>&nbsp;</p>