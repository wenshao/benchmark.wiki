这里介绍java常用对象的内存占用大小。32位和64位以及不同的jvm参数可能会导致对象大小不同。<br/>
java版本

      Open JDK "1.6.0_32"

jvm参数

      -Xmx2g -Xms2g

# 基本类型
<table>
<tr><td>对象</td><td>大小</td></tr>
<tr><td>new Object()</td><td>16</td></tr>
<tr><td>new String("")</td><td>48</td></tr>
<tr><td>new String(new char[] {'1'})</td><td>56</td></tr>
<tr><td>new String(new char[] {'1','2','3','4'})</td><td>56</td></tr>t
<tr><td>new String(new char[] {'1','2','3','4','5'})</td><td>64</td></tr>
<tr><td>new Integer(0)</td><td>16</td></tr>
<tr><td>new Long(0)</td><td>24</td></tr>
<tr><td>new Float(0)</td><td>16</td></tr>
<tr><td>new Double(0)</td><td>24</td></tr>
<tr><td>new BigDecimal(0)</td><td>40</td></tr>
<tr><td>new Date()</td><td>24</td></tr>
<tr><td>new java.sql.Timestamp()</td><td>32</td></tr>
<tr><td>UUID</td><td>64</td></tr>
<tr><td>GregorianCalendar</td><td>448</td></tr>
<tr><td>new AtomicBoolean()</td><td>16</td></tr>
<tr><td>new AtomicInteger()</td><td>16</td></tr>
<tr><td>new AtomicLong()</td><td>24</td></tr>
</table>

# 容器
<table>
<tr><td>对象</td><td>大小</td></tr>
<tr><td>new TreeMap()</td><td>48</td></tr>
<tr><td>new HashMap()</td><td>72</td></tr>
<tr><td>new Hashtable()</td><td>80</td></tr>
<tr><td>new Properties()</td><td>112</td></tr>
<tr><td>new LinkedHashMap()</td><td>120</td></tr>
<tr><td>new WeakHashMap()</td><td>144</td></tr>
<tr><td>new ConcurrentSkipListMap()</td><td>184</td></tr>
<tr><td>new ConcurrentHashMap()</td><td>1664</td></tr>
<tr><td>new TreeSet()</td><td>64</td></tr>
<tr><td>new HashSet()</td><td>160</td></tr>
<tr><td>new LinkedHashSet()</td><td>208</td></tr>
<tr><td>new ArrayList()</td><td>40</td></tr>
<tr><td>new CopyOnWriteArrayList()</td><td>88</td></tr>
<tr><td>new CopyOnWriteArraySet()</td><td>104</td></tr>
<tr><td>new Vector()</td><td>48</td></tr>
<tr><td>new LinkedList()</td><td>48</td></tr>
<tr><td>new Stack()</td><td>88</td></tr>
<tr><td>new PriorityQueue()</td><td>96</td></tr>
<tr><td>new ConcurrentLinkedQueue()</td><td>48</td></tr>
</table>

# 数组
<table>
<tr><td>对象</td><td>大小</td></tr>
<tr><td>new byte[0]</td><td>16</td></tr>
<tr><td>new byte[1]</td><td>24</td></tr>
<tr><td>new byte[8]</td><td>24</td></tr>
<tr><td>new short[0]</td><td>16</td></tr>
<tr><td>new short[1]</td><td>24</td></tr>
<tr><td>new short[4]</td><td>24</td></tr>
<tr><td>new short[5]</td><td>32</td></tr>
<tr><td>new char[0]</td><td>16</td></tr>
<tr><td>new char[1]</td><td>24</td></tr>
<tr><td>new char[4]</td><td>24</td></tr>
<tr><td>new char[5]</td><td>32</td></tr>
<tr><td>new int[0]</td><td>16</td></tr>
<tr><td>new int[1]</td><td>24</td></tr>
<tr><td>new int[2]</td><td>24</td></tr>
<tr><td>new int[3]</td><td>32</td></tr>
<tr><td>new long[0]</td><td>16</td></tr>
<tr><td>new long[1]</td><td>24</td></tr>
<tr><td>new long[2]</td><td>32</td></tr>
<tr><td>new Object[0]</td><td>16</td></tr>
<tr><td>new Object[1]</td><td>24</td></tr>
<tr><td>new Object[2]</td><td>24</td></tr>
<tr><td>new Object[3]</td><td>32</td></tr>
</table>