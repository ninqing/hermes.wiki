<p>&nbsp;</p>
<h1>Maven依赖</h1>
<p>&nbsp;</p>
<pre name="code" class="xml">    &lt;dependency&gt;
        &lt;groupId&gt;com.taobao.tddl&lt;/groupId&gt;
        &lt;artifactId&gt;tddl-matrix&lt;/artifactId&gt;
        &lt;version&gt;5.0.0-SNAPSHOT&lt;/version&gt;
    &lt;/dependency&gt;
</pre>
<p>&nbsp;</p>
<h1>远程配置模式</h1>
<h2>例程</h2>
<p>&nbsp;</p>
<pre name="code" class="java">    //初始化DataSource，只需要一个appname，我们会帮您配好
    TDataSource ds = new TDataSource();
    ds.setAppName("app_name");
    ds.init();

    //其余的just jdbc
    Connection con = null;
    con = us.getConnection();

    PreparedStatement ps = con.prepareStatement("select * from auction_auctions limit 10");

    ResultSet rs = ps.executeQuery();

    while (rs.next()) {
        System.out.println(rs.getObject(1));
        System.out.println(rs.getObject(2));
        System.out.println(rs.getString(3));
        System.out.println(rs.getObject(4));
    }</pre>
<p>&nbsp;</p>
<h2>Spring数据源</h2>
<p>&nbsp;</p>
<pre name="code" class="xml">    &lt;bean id="ds" class="com.taobao.tddl.matrix.jdbc.TDataSource" init-method="init"&gt;
        &lt;property name="appName" value="app_name" /&gt;
    &lt;/bean&gt;
</pre>
<p>&nbsp;</p>
<h1>本地配置模式</h1>
<p>&nbsp;拓扑文件</p>
<p>&nbsp;&nbsp;&nbsp; topology.xml</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<pre name="code" class="xml">&lt;?xml version="1.0" encoding="UTF-8"?&gt;
&lt;matrix name="test_matrix" xmlns="https://github.com/tddl/tddl/schema/matrix"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="https://github.com/tddl/tddl/schema/matrix https://raw.github.com/tddl/tddl/master/tddl-common/src/main/resources/META-INF/matrix.xsd"&gt;

	&lt;group name="andor_show_group0" type="MYSQL_JDBC"&gt;
		&lt;properties&gt;
			&lt;property name="com.taobao.tddl.jdbc.group_V2.4.1_andor_show_group0"&gt;
				&lt;value&gt;andor_show_group0_atom0:r10w10p0&lt;/value&gt;
			&lt;/property&gt;
		&lt;/properties&gt;

		&lt;atom name="andor_show_group0_atom0"&gt;
			&lt;properties&gt;
				&lt;property name="com.taobao.tddl.atom.global.andor_show_group0_atom0"&gt;
					&lt;value&gt;
					ip=10.232.31.21
					port=3306
					dbName=andor_show
					dbType=mysql
					dbStatus=RW
				&lt;/value&gt;
				&lt;/property&gt;
				&lt;property name="com.taobao.tddl.atom.app.andor_show.andor_show_group0_atom0"&gt;
					&lt;value&gt;
					userName=andor
					minPoolSize=20
					maxPoolSize=40
					idleTimeout=20
					blockingTimeout=10000
					preparedStatementCacheSize=1000
					connectionProperties=characterEncoding=gbk;autoReconnect=true
					readRestrictTimes=0
					writeRestrictTimes=0
					timeSliceInMillis=0
				&lt;/value&gt;
				&lt;/property&gt;

				&lt;property name="com.taobao.tddl.atom.passwd.andor_show.mysql.andor"&gt;
					&lt;value&gt;encPasswd=andor&lt;/value&gt;
				&lt;/property&gt;
			&lt;/properties&gt;
		&lt;/atom&gt;

		&lt;atom name=""&gt;
		&lt;/atom&gt;

		&lt;atom name=""&gt;
		&lt;/atom&gt;
	&lt;/group&gt;


	&lt;group name="andor_show_group1" type="MYSQL_JDBC"&gt;
	&lt;/group&gt;
	
	&lt;group name="ob_group" type="OCEANBASE_JDBC"&gt;
		&lt;properties&gt;
			&lt;property name="CONFIGURL"&gt;
				&lt;value&gt;http://obconsole.test.alibaba-inc.com/ob-config/config.co?dataId=wireless_message&lt;/value&gt;
			&lt;/property&gt;
		&lt;/properties&gt;
	&lt;/group&gt;
&lt;/matrix&gt;</pre>
<p>&nbsp;</p>
<p>规则文件：</p>
<p>rule.xml</p>
<pre name="code" class="xml">&lt;?xml version="1.0" encoding="utf-8"?&gt;
&lt;!DOCTYPE beans PUBLIC "-//SPRING//DTD BEAN//EN" "http://www.springframework.org/dtd/spring-beans.dtd"&gt;
&lt;beans&gt;
	&lt;bean id="vtabroot" class="com.taobao.tddl.interact.rule.VirtualTableRoot"
		init-method="init"&gt;
		&lt;property name="dbType" value="MYSQL" /&gt;
		&lt;property name="defaultDbIndex" value="ob_group" /&gt;
		&lt;property name="tableRules"&gt;
			&lt;map&gt;
				&lt;entry key="auction_auctions._auction_id" value-ref="auction_auctions._auction_id" /&gt;
				&lt;entry key="bmw_users._id" value-ref="bmw_users._id" /&gt;
				&lt;entry key="buyer_tc_biz_order._biz_order_id" value-ref="buyer_tc_biz_order._biz_order_id" /&gt;
				&lt;entry key="seller_tc_biz_order._biz_order_id" value-ref="seller_tc_biz_order._biz_order_id" /&gt;
				&lt;entry key="sqls._id" value-ref="sqls._id" /&gt;
				&lt;entry key="testtable._id" value-ref="testtable._id" /&gt;
				&lt;entry key="testtable2._id" value-ref="testtable2._id" /&gt;
				&lt;entry key="bmw_users" value-ref="bmw_users._id" /&gt;
				&lt;entry key="xsl" value-ref="xsl._id" /&gt;
			&lt;/map&gt;
		&lt;/property&gt;
	&lt;/bean&gt;

	&lt;bean id="testtable._id" class="com.taobao.tddl.interact.rule.TableRule"&gt;
		&lt;property name="allowFullTableScan" value="true" /&gt;
		&lt;property name="dbNamePattern" value="andor_show_group0" /&gt;
		&lt;property name="tbRules" value="Math.abs(Long.valueOf(#id,1,4#)) % 4" /&gt;
		&lt;property name="tbNamePattern"
			value="testtable_{0000}" /&gt;
	&lt;/bean&gt;
	
	&lt;bean id="testtable2._id" class="com.taobao.tddl.interact.rule.TableRule"&gt;
		&lt;property name="allowFullTableScan" value="true" /&gt;
		&lt;property name="dbNamePattern" value="andor_show_group0" /&gt;
		&lt;property name="tbRules" value="Math.abs(Long.valueOf(#id,1,4#)) % 4" /&gt;
		&lt;property name="tbNamePattern"
			value="testtable2_{0000}" /&gt;
	&lt;/bean&gt;
	&lt;bean id="auction_auctions._auction_id" class="com.taobao.tddl.interact.rule.TableRule"&gt;
		&lt;property name="allowFullTableScan" value="true" /&gt;
		&lt;property name="dbNamePattern" value="andor_show_group0" /&gt;
		&lt;property name="tbRules" value="Math.abs(Long.valueOf(#auction_id,1,4#)) % 4" /&gt;
		&lt;property name="tbNamePattern"
			value="auction_auctions_{0000}" /&gt;
	&lt;/bean&gt;
	
	&lt;bean id="bmw_users._id" class="com.taobao.tddl.interact.rule.TableRule"&gt;
		&lt;property name="allowFullTableScan" value="true" /&gt;
		&lt;property name="dbNamePattern" value="andor_show_group{0}" /&gt;
		&lt;property name="dbRules" value="Math.abs(Long.valueOf(#id,1,1#)) % 2" /&gt;
		&lt;property name="tbRules" value="Math.abs(Long.valueOf(#id,1,4#)) % 4" /&gt;
		&lt;property name="tbNamePattern"
			value="bmw_users_{0000}" /&gt;
	&lt;/bean&gt;
	
	&lt;bean id="buyer_tc_biz_order._biz_order_id" class="com.taobao.tddl.interact.rule.TableRule"&gt;
		&lt;property name="allowFullTableScan" value="true" /&gt;
		&lt;property name="dbNamePattern" value="andor_show_group0" /&gt;
		&lt;property name="tbRules" value="Math.abs(Long.valueOf(#buyer_id,1,4#)) % 4" /&gt;
		&lt;property name="tbNamePattern"
			value="buyer_tc_biz_order_{0000}" /&gt;
	&lt;/bean&gt;
	
	&lt;bean id="seller_tc_biz_order._biz_order_id" class="com.taobao.tddl.interact.rule.TableRule"&gt;
		&lt;property name="allowFullTableScan" value="true" /&gt;
		&lt;property name="dbNamePattern" value="andor_show_group0" /&gt;
		&lt;property name="tbRules" value="Math.abs(Long.valueOf(#seller_id,1,4#)) % 4" /&gt;
		&lt;property name="tbNamePattern"
			value="seller_tc_biz_order_{0000}" /&gt;
	&lt;/bean&gt;
	
	&lt;bean id="sqls._id" class="com.taobao.tddl.interact.rule.TableRule"&gt;
		&lt;property name="allowFullTableScan" value="true" /&gt;
		&lt;property name="dbNamePattern" value="andor_show_group0" /&gt;
		&lt;property name="tbNamePattern"
			value="sqls" /&gt;
	&lt;/bean&gt;
	
		&lt;bean id="xsl._id" class="com.taobao.tddl.interact.rule.TableRule"&gt;
		&lt;property name="allowFullTableScan" value="true" /&gt;
		&lt;property name="dbNamePattern" value="ob_group" /&gt;
		&lt;property name="tbNamePattern"
			value="xsl" /&gt;
	&lt;/bean&gt;
&lt;/beans&gt;</pre>
<p>&nbsp;</p>
<h1>&nbsp;</h1>
<p>&nbsp;</p>