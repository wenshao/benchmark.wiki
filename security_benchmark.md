各种加密/解密/摘要算法的安全性很重要，但是也要在我们可以接受的性能范围内才好。测试各种加密算法的性能，执行100万次，统计总消耗的毫秒数，提供性能参考指标。

# Environment
<table>
<tr><td>OS </td><td>linux 3.5.0-19-generic X86_64</td></tr>
<tr><td>CPU</td><td>2 * CPU XEON E5-2450 (16 cores 32 threas)</td></tr>
</table>

# 测试代码
[https://github.com/wenshao/benchmark/blob/master/src/main/java/com/alibaba/study/benchmark/BenchmarkExecutor.java](https://github.com/wenshao/benchmark/blob/master/src/main/java/com/alibaba/study/benchmark/BenchmarkExecutor.java)

# 对称加密算法
<table>
<tr>
<td>Algorithm</td>
<td>KeySize</td>
<td>DataLength</td>
<td>Encrypt(millis)</td>
<td>Decrypt(millis)</td>
</tr>
<tr><td>AES</td><td>128</td><td>1024</td><td>12,841</td><td>14,388</td></tr>
<tr><td>AES</td><td>192</td><td>1024</td><td>14,772</td><td>15,965</td></tr>
<tr><td>AES</td><td>256</td><td>1024</td><td>16,672</td><td>17,859</td></tr>
<tr><td>DES</td><td>56</td><td>1024</td><td>37,891</td><td>39,260</td></tr>
<tr><td>DESede</td><td>168</td><td>1024</td><td>113,259</td><td>114,719</td></tr>
<tr><td>Blowfish</td><td>128</td><td>1024</td><td>22,970</td><td>20,601</td></tr>
<tr><td>RC2</td><td>40</td><td>1024</td><td>41,096</td><td>30,573</td></tr>
</table>

### 测试结果分析
1. AES加密算法比DES/DESede/Blowfish/RC2性能都要好。
2. AES算法在三种密钥长度128/192/256下的性能差别不大。

# 非对称加密算法
<table>
<tr>
<td>Algorithm</td>
<td>KeySize</td>
<td>DataLength</td>
<td>Encrypt(millis)</td>
<td>Decrypt(millis)</td>
<td>KeyGen</td>
</tr>
<tr><td>RSA</td><td>512</td><td>32</td><td>38,372</td><td>308,731</td><td>13,597,000</td></tr>
<tr><td>RSA</td><td>768</td><td>32</td><td>61,475</td><td>816,705</td><td>36,877,000</td></tr>
<tr><td>RSA</td><td>1024</td><td>32</td><td>102,841</td><td>1,668,865</td><td>70,976,000</td></tr>
<tr><td>RSA</td><td>2048</td><td>32</td><td>323,458</td><td>9,973,702</td><td>619,253,000</td></tr>
<tr><td>RSA</td><td>3072</td><td>32</td><td>679,590</td><td></td><td>2,769,700,000</td></tr>
<tr><td>RSA</td><td>4096</td><td>32</td><td>1,167,000</td><td></td><td>7,506,900,000</td></tr>
<tr><td>RSA</td><td>6144</td><td>32</td><td>2,486,000</td><td></td><td></td></tr>
</table>
### 测试结果分析
1. RSA支持的密钥长度范围很广(512~65536)，加解密的性能随着密钥长度的变长迅速下降。
2. RSA算法的解密比加密性能要差很多，一个数量级的差别。
3. RSA密钥生成非常慢，2048长度的密钥对生成需要600多毫秒，4096长度需要7秒。

# 摘要算法
<table>
<tr><td>Algorithm</td><td>DataLength</td><td>timespan(millis)</td></tr>
<tr><td>MD2</td><td>1024</td><td>181,057</td></tr>
<tr><td>MD5</td><td>1024</td><td>4,747</td></tr>
<tr><td>SHA-1</td><td>1024</td><td>8,059</td></tr>
<tr><td>SHA-256</td><td>1024</td><td>13,350</td></tr>
<tr><td>SHA-384</td><td>1024</td><td>9,771</td></tr>
<tr><td>SHA-512</td><td>1024</td><td>9,800</td></tr>
<tr><td>MD2</td><td>4096</td><td>708,618</td></tr>
<tr><td>MD5</td><td>4096</td><td>17,904</td></tr>
<tr><td>SHA-1</td><td>4096</td><td>30,540</td></tr>
<tr><td>SHA-256</td><td>4096</td><td>50,432</td></tr>
<tr><td>SHA-384</td><td>4096</td><td>35,332</td></tr>
<tr><td>SHA-512</td><td>4096</td><td>35,312</td></tr>
</table>
### 测试结果分析
1. 常用的MD5和SHA摘要算法的性能都相当好
2. MD5的性能要比SHA系列大约快一倍

# 签名算法
<table>
<tr><td>算法</td><td>KeySize</td><td>DataLength</td><td>签名</td><td>验签</td></tr>
<tr><td>MD5withRSA</td><td>512</td><td>1k</td><td>307,544</td><td>24,156</td></tr>
<tr><td>SHA1withRSA</td><td>512</td><td>1k</td><td>318,350</td><td>25,266</td></tr>
<tr><td>SHA1withECDSA</td><td>112</td><td>1k</td><td>506,480</td><td>890,410</td></tr>
</table>
### 测试结果分析
1. DSA算法验签的性能较差

# 随机数生成算法
<table>
<tr><td>算法</td><td>执行百万次耗时毫秒</td></tr>
<tr><td>UUID.randomUUID()</td><td>2,934</td></tr>
<tr><td>secureRandom.nextBytes(new byte[16])</td><td>2,936</td></tr>
<tr><td>random.nextBytes(new byte[16])</td><td>76</td></tr>
<tr><td>threadLocalRandom.nextBytes(new byte[16])</td><td>42</td></tr>
</table>
### 测试结果分析
1. UUID.randomUUID是通过SecureRandom来实现，性能和SecureRandom.nextBytes性能基本一样。
2. Random.nextBytes的性能大约76us一次
3. JDK 7新增加的ThreadLocalRandom，性能大约42us一次