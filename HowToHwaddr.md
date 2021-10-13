# 问题
在 linux shell 环境下，获取 MAC 值 并修改第三个值为AB, 如 00:01:02:03:04:05，改成 00:01:AB:03:04:05。  
# 解决办法
## 执行如下命令即可
`ifconfig eth0 | grep HWaddr | awk -F ' ' '{print $5}' | sed -e 's/\(..:..:\)..:/\1AB:/g'` 
## 深入学习 
### 小工具
在shell中处理字符串有很多小工具，例如
<pre><code> grep： 可以获得关键字的行；
 awk：  分隔用。
 sed：  用正则表达式来匹配数据，做一些替换等操作。</code></pre>
### 过程
#### ifconfig获取信息
<pre><code>admin@XXXXX:/# ifconfig eth0  
 eth0      Link encap:Ethernet  HWaddr 00:D0:F8:11:33:66    
           UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1  
           RX packets:585490 errors:0 dropped:0 overruns:0 frame:0  
           TX packets:585804 errors:0 dropped:0 overruns:0 carrier:0  
           collisions:0 txqueuelen:1000 
           RX bytes:39751614 (37.9 MiB)  TX bytes:29467701 (28.1 MiB)
           Interrupt:3 </code></pre>
#### grep 获得行数据
<pre><code>admin@xxxxxx:/# ifconfig eth0 | grep HWaddr
 eth0      Link encap:Ethernet  HWaddr 00:D0:F8:11:33:66 </code></pre>
#### awk获取MAC
<pre><code>
 admin@xxxxxx:/# ifconfig eth0 | grep HWaddr | awk -F ' ' '{print $5}'
 00:D0:F8:11:33:66
 注： 这种实现实在不好，因为不能保证link encap值后面就一定是个不带空格的字符串。
 awk 默认就是空格做为分隔符的，不写也是可以的。这里仅做示例用。
</code></pre>
#### sed 实现替换 修改F8 为 AB
<pre><code>
 admin@xxxxxx:/# ifconfig eth0 | grep HWaddr | awk -F ' ' '{print $5}' | sed -e 's/\(..:..:\)..:/\1AB:/g'
 00:D0:AB:11:33:66
</code></pre>
 这样就OK了，但是实现并不好。
#### 再进一步思考
 先用 sed 把HWaddr值提取出来，再用 awk 就会比较确定不会出问题
<pre><code>
 admin@xxxxxx:/# ifconfig eth0 | grep HWaddr | sed -e 's/.*HWaddr/HWaddr/g'
 HWaddr 00:D0:F8:11:33:66  
 admin@xxxxxx:/# ifconfig eth0 | grep HWaddr | sed -e 's/.*HWaddr/HWaddr/g' | awk '{print $2}'
 00:D0:F8:11:33:66
 然后再用 sed 替换一下就OK了，这样就保险了。
</code></pre>
#### 总结巩固一下：
<pre><code>
 sed -e 's/regexp/replacement/g'   --- 用replacement替换模式空间由regexp匹配到的内容，这是比较常用的一种
</code></pre>
#### 正则表达式  
 元字符比较少，注意 * 并不是代表所有字符，而是匹配0个或多个前一字符，要想让它代码代表所有字符的话，要写成 .*