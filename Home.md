Java基本操作性能
<table>
    <tr>
        <td>操作</td>
        <td>耗时（nano）</td>
        <td>说明 </td>
    </tr>

    <tr>
        <td>AtomicInteger.increment</td>
        <td>15</td>
        <td> </td>
    </tr>

    <tr>
        <td>AtomicLong.increment</td>
        <td>15</td>
        <td> </td>
    </tr>

   <tr>
        <td>IntVolatile.increment</td>
        <td>11</td>
        <td> volatile int </td>
    </tr>

    <tr>
        <td>Int.increment1000</td>
        <td>72</td>
        <td>其中value++循环1000次</td>
    </tr>

    <tr>
        <td>Long.increment1000</td>
        <td>59</td>
        <td>其中value++循环1000次</td>
    </tr>

    <tr>
        <td>HashMap.get()</td>
        <td>14</td>
        <td>Key类型为String, size 1000</td>
    </tr>

    <tr>
        <td>System.currentTimeMillis</td>
        <td>53</td>
        <td>linux 2.6.32之前的版本会慢10倍，大约550ns</td>
    </tr>

    <tr>
        <td>System.nanoTime</td>
        <td>50</td>
        <td>linux 2.6.32之前的版本会慢12倍，大约640ns</td>
    </tr>

    <tr>
        <td>ReentrantLock.lock</td>
        <td>29</td>
        <td> </td>
    </tr>

    <tr>
        <td>Reflect.newInstance</td>
        <td>14</td>
        <td> </td>
    </tr>

    <tr>
        <td>Reflect.invoke</td>
        <td>7</td>
        <td> </td>
    </tr>

    <tr>
        <td>Reflect.getField</td>
        <td>22</td>
        <td> </td>
    </tr>

    <tr>
        <td>Exception.new</td>
        <td>900</td>
        <td> new Exception() </td>
    </tr>

    <tr>
        <td>Exception.newAndGetStackTrace</td>
        <td>5155</td>
        <td> new Exception().getStackTrace() </td>
    </tr>

    <tr>
        <td>Thread.getStackTrace</td>
        <td>5155</td>
        <td> Thread.currentThread().getStackTrace() </td>
    </tr>

    <tr>
        <td>Exception.throw-catch</td>
        <td>992</td>
        <td> new Exception(), throw, catch </td>
    </tr>

</table>

测试代码：https://github.com/wenshao/benchmark/blob/master/src/main/java/com/alibaba/study/benchmark/BenchmarkExecutor.java