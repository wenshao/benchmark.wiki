
## Java 1.7.0_10
<table>
<tr>
<td></td><td>1 : 1</td><td>1:2</td><td>1:4</td><td>1:8</td><td>1:16</td>
</tr>
<tr>
<td>java.util.concurrent.LinkedTransferQueue</td><td>40,710</td><td>75,852</td><td>109,862</td><td>180，912</td><td>184，068</td>
</tr>
<tr>
<td>jsr166y.LinkedTransferQueue</td><td>30,618</td><td>69,513</td><td>123,868</td><td>178,113</td><td>191,892</td>
</tr>
<tr>
<td>java.util.concurrent.LinkedBlockingQueue</td><td>44,834</td><td>50,232</td><td>43,774</td><td>41,650</td><td>41,211</td>
</tr>
<tr>
<td>java.util.concurrent.ArrayBlockingQueue</td><td>46,746</td><td>41,999</td><td>52,209</td><td>96,778</td><td>208,330</td>
</tr>
<table>
### 分析
1. 做过Padding处理的LinkedTransferQueue比java7自带的LinkedTranferQueue性能要好。
2. 无论哪个版本的LinkedTransferQueue，在激烈竞争下，性能都不好。
3. 并发性能最好的是LinkedBlockingQueue