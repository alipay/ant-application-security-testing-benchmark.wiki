# 项目背景
目前工业界和学术界均无应用安全能力的测试评价标准，都是通过在若干样本集上的测试结果对应用安全工具进行评价的，如图1。样本集的设计没有标准，差异很大，无法全面客观的反映全貌，且评价结果只能得出一个总体的检出率、遗漏率和误报率数据，无法直观反映安全能力的优势和不足。

   <div align=center>
<center>
    <img style="border-radius: 0.3125em;
    box-shadow: 0 2px 4px 0 rgba(34,36,38,.12),0 2px 10px 0 rgba(34,36,38,.08);"
    src="https://user-images.githubusercontent.com/121414736/210918683-6a08c1c6-0a93-48e4-9365-1144e56994cb.png">
    <br>
    <div style="color:orange; border-bottom: 1px solid #d9d9d9;
    display: inline-block;
    color: #999;
    padding: 2px;">图1 业界常用的安全能力测试样本集</div>
  </center>
   </div>


为了能全面而客观的对安全能力进行评价，蚂蚁安全团队从2021年开始探索建立安全能力的评价体系。通过应用安全评价体系项目，希望可以衡量出应用安全产品的技术优劣，指引应用安全产品的发展方向，并可辅助用于商业化安全产品采购的技术选型。
# 建设思路
## 对评价体系分语言和分层，降低评价复杂度
* 一方面，IAST、SAST、RASP和SCA等和语言相关的安全能力，各个语言之间的实现原理差异很大，很难用一套统一的评价体系来涵盖所有的场景，因此我们将评价体系按Java/Node/Go等开发语言进行了分别设计。
* 另一方面，为了简化评价体系的复杂度，将评价体系从底层到上层拆分成了引擎能力和规则能力2个层次，每一层都只聚焦每一层的能力。
引擎能力聚焦开发语言层面，去除不同框架、web容器的影响，是评价体系中最核心的能力，在这个层面，各安全能力产品之间可以较容易的进行能力横向对比
规则能力更多体现的是各种检测规则的完整度，如sink点的完备程度、自定义规则等。


   <div align=center>
<center>
    <img style="border-radius: 0.3125em;
    box-shadow: 0 2px 4px 0 rgba(34,36,38,.12),0 2px 10px 0 rgba(34,36,38,.08);"
    src="https://user-images.githubusercontent.com/121414736/210918762-316afe7c-7ce4-417b-85cc-0dc9f86d5664.png">
    <br>
    <div style="color:orange; border-bottom: 1px solid #d9d9d9;
    display: inline-block;
    color: #999;
    padding: 2px;">图2 评价体系分层关系</div>
  </center>
   </div>


* 在引擎能力评价体系内，各评价项也是分层的树状层次结构设计。
* * 对于专业用户，5~7层的评价项可提供精细化的技术评价；
* * 而对于普通用户，3～4层的评价可使其更易懂，同时满足专业用户与普通用户的使用需求。
这种分层设计，降低了每一层内的评价复杂度。
## 把评价体系中难以枚举的复杂场景，转化为可枚举场景
在设计评价体系的过程中，部分场景非常复杂难以在评价体系中逐一枚举，比如对污点数据流跟踪过程中，传播过程的跟踪能力的评价，传播过程有非常多的场景。
基于对这些复杂场景的分析，以Java为例，所有的传播过程都是基于JDK中对字符串/字符数组/字节数组和字节流等基本操作的各种封装和组合，如图3。JDK中对字符串等基本操作都是可以枚举的，因此可以将这类复杂场景转换为对JDK中字符串等基本操作的支持程度，从而将难以枚举的复杂场景转化为可枚举的场景。


   <div align=center>
<center>
    <img style="border-radius: 0.3125em;
    box-shadow: 0 2px 4px 0 rgba(34,36,38,.12),0 2px 10px 0 rgba(34,36,38,.08);"
    src="https://user-images.githubusercontent.com/121414736/210918796-0068bbb1-8cbc-46c8-8b27-f17d158b4670.png">
    <br>
    <div style="color:orange; border-bottom: 1px solid #d9d9d9;
    display: inline-block;
    color: #999;
    padding: 2px;">图3 JDK中对字符串的常用基本操作</div>
  </center>
   </div>


如图4所示，传播方法replace()可认为是由StringBuffer构造函数、StringBuffer.subString()、StringBuffer.append()和StringBuffer.toString()组合而成，因此安全能力对replace()的支持程度就可以通过对StringBuffer构造函数、StringBuffer.subString()、StringBuffer.append()和StringBuffer.toString()这些基本字符串操作的支持度来评价。


   <div align=center>
<center>
    <img style="border-radius: 0.3125em;
    box-shadow: 0 2px 4px 0 rgba(34,36,38,.12),0 2px 10px 0 rgba(34,36,38,.08);"
    src="https://user-images.githubusercontent.com/121414736/210918827-df64e78b-e029-4340-bd16-e9a983613b14.png">
    <br>
    <div style="color:orange; border-bottom: 1px solid #d9d9d9;
    display: inline-block;
    color: #999;
    padding: 2px;">图4 传播方法转换为基本字符串操作示例</div>
  </center>
   </div>


# 已有成果
目前[Java IAST引擎能力评价体系V1.0](https://github.com/alipay/ant-application-security-testing-benchmark/wiki/Java-IAST%E5%BC%95%E6%93%8E%E8%83%BD%E5%8A%9B%E8%AF%84%E4%BB%B7%E4%BD%93%E7%B3%BB)和[Benchmark](https://github.com/alipay/ant-application-security-testing-benchmark)已经正式发布，即将发布Java SAST的引擎能力评价体系和Benchmark。

# 相关文档

1. [Java-IAST引擎能力评价体系](Java-IAST引擎能力评价体系.md)

3. [IAST性能与稳定性测试方案](IAST性能与稳定性测试方案.md)

4. [DAST引擎评价体系](DAST引擎评价体系.md)

5. [java-SAST引擎评价体系(附case对照表)](java-SAST引擎评价体系(附case对照表).md)
