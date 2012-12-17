在Java 7中提供了三种可以容量大于0的BlockingQueue，LinkedTransferQueue/LinkedBlockingQueue/ArrayBlockingQueue。其中LinkedTransferQueue是Java 7才新加入的，使用了一种新的算法，把控制流和数据流合二为一，据说性能较好。

由于Java中存在伪共享问题，通过Padding的方式避免伪造共享。测试中的jsr166y.LinkedTransferQueue就是经过Padding处理后的LinkedTransferQueue。

# 测试代码
这个测试场景，是生产消费10,000,000个对象的总耗时。
https://github.com/wenshao/benchmark/blob/master/src/main/java/com/alibaba/study/benchmark/concurrent/BlockingQueueTest.java

# Environment
<table>
<tr><td>OS </td><td>linux 3.5.0-19-generic X86_64</td></tr>
<tr><td>CPU</td><td>2 * CPU XEON E5-2450 (16 cores 32 threas)</td></tr>
<tr><td>JDK </td><td>Java 1.7.0_10</td></tr>
</table>

# 测试数据
以下的测试数据，flow表示单线程put/take成对处理，无并发。其他的是生产者线程数量:消费者线程数量，比如说1:2就是一个producer线程2个consumer线程。
<table>
<tr>
<td></td><td>flow</td><td>1 : 1</td><td>1:2</td><td>1:4</td><td>1:8</td><td>1:16</td>
</tr>
<tr>
<td>java.util.concurrent.LinkedTransferQueue</td><td>9,291</td><td>40,710</td><td>75,852</td><td>109,862</td><td>180,912</td><td>184,068</td>
</tr>
<tr>
<td>jsr166y.LinkedTransferQueue</td><td>9,275</td><td>30,618</td><td>69,513</td><td>123,868</td><td>178,113</td><td>191,892</td>
</tr>
<tr>
<td>java.util.concurrent.LinkedBlockingQueue</td><td>15,228</td><td>44,834</td><td>50,232</td><td>43,774</td><td>41,650</td><td>41,211</td>
</tr>
<tr>
<td>java.util.concurrent.ArrayBlockingQueue</td><td>7,605</td><td>46,746</td><td>41,999</td><td>52,209</td><td>96,778</td><td>208,330</td>
</tr>
<table>
### 分析
1. 做过Padding处理的LinkedTransferQueue比java7自带的LinkedTranferQueue性能要好。
2. 无论哪个版本的LinkedTransferQueue，在激烈竞争下，性能都不好。
3. 并发性能最好的是LinkedBlockingQueue
4. 无竞争时(flow)，ArrayBlockingQueue性能最好。
5. LinkedTransferQueue在各种并发场景中性能都不占优。有人说在intel i5 CPU上测试得到LinkedTransferQueue性能占优。