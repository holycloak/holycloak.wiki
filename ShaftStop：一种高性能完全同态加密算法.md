# 摘要
&emsp;&emsp;完全同态加密被称为“密码学圣杯”。这项技术可以直接计算密文，实现对数据隐私的全方位保护。已有的几种完全同态加密构造方法无法商用，主要原因在于较低的密文运算效率。ShaftStop是一种全新的高性能完全同态加密算法，其安全性在最差情况下可以归结为二次多元方程组的求解难题（Multivariate Quadratic Problem），结合混沌密码（Chaotic Cryptography）设计思想强化了安全性，同时引入运算字典的概念，大大提高了密文运算的安全性和运算效率。本文详细介绍了ShaftStop算法的构造原理，分析了其安全性，并就该算法的典型应用场景进行了简要说明。
# 一、问题的提出
&emsp;&emsp;随着数字经济时代的到来，数据的价值越来越高，数据隐私遭遇的挑战也越来越严峻。

&emsp;&emsp;加密技术是最佳的数据隐私保护方法。现代密码学使用严谨的数学原理保证了数据一旦被加密成密文形式，除非使用密钥进行解密还原，否则任何人使用任何方法都很难窃取被保护数据的隐私。

&emsp;&emsp;然而，密文无法直接进行运算，这成了密码学的“阿喀琉斯之踵”。数据在传输和存储的过程中可以使用密文形式保障安全性，而使用时必需在明文状态下进行。这就给了攻击者可乘之机。

&emsp;&emsp;设想有这样一种特殊的加密技术，其生成的密文支持任意的运算，那么受保护的数据就可以始终以密文形式存在，数据处理方无需密钥就能接受密文数据托管，实现数据存储、数据传输和数据运算整个过程安全可靠。

&emsp;&emsp;这种被称为“密码学圣杯”的技术就是同态加密（Homomorphic Encryption）。

&emsp;&emsp;同态加密的概念由Rivest, Adleman and Dertouzos [Rivest78]提出，当时他们使用的术语是“privacy homomorphism”，即隐私同态。使用该技术可以在无需解密的情况下对密文直接进行运算，其结果等同于先对明文进行运算，再对运算结果进行加密。同态加密自提出后一直未能找到既满足安全性，又能同时支持灵活密文运算的算法。

&emsp;&emsp;直到2009年，Craig Gentry [STOC2009] 首度公开了一种基于理想格的同态加密算法，并正式使用了完全同态加密（Fully Homomorphic Encryption）的术语，该方法允许对密文进行任意操作。

&emsp;&emsp;至今，有三类主要的完全同态加密构造。

&emsp;&emsp;第一类构造是Gentry方案 [Gentry2009]。基于理想格，引入随机噪声用于保护明文信息，并在每一步运算之后执行Bootstrappling操作，控制噪声大小始终保持在不影响计算结果的范围内。针对明文的每一位(bit)进行加密，导致整体运算量巨大，同时其密文所需的存储空间也相当庞大。

&emsp;&emsp;第二类构造是Brakerski-Vaikuntanathan方案 [BV11]。基于LWE（Learning With Errors）或环LWE假设，其密文和密钥均用向量来表示，用密钥交换技术将维数膨胀的密文约简回原来的维数，用模交换技术控制密文噪声的增长，无需Bootstrappling技术，但是密钥交换技术需要在公钥里增加大量用于密钥交换的矩阵，大大增加公钥长度。

&emsp;&emsp;第三类构造是Gentry-Sahai-Waters方案 [Crypto2013]。基于LWE（Learning With Errors）或环LWE假设，使用近似特征向量方案，密文的同态计算就是矩阵的加法和乘法。由于使用的是矩阵，所以密文的乘积没有膨胀问题，从而不需要密钥交换技术和模交换技术。

&emsp;&emsp;但无论采用上述哪种构造，其运算效率始终无法满足实际应用需求。这也是为什么直到现在都没有完全同态加密技术的成功商业实践。ShaftStop采用了全新的构造思想，直接对明文数值进行加密，并引入函数密钥和运算字典，大大提高了密文运算的安全性和运算效率，初步具备了商业化应用的可能。

# 二、ShaftStop密码体制
## 2.1. 完全同态加密的定义
&emsp;&emsp;传统的加密体制由三元组 **_{E,D,KGen}_** 构成。这里使用 **_P_** 代表明文，**_C_** 代表密文，**_K_** 代表密钥，**_E_** 代表加密操作 **_C=E(P,K)_**，**_D_** 代表解密操作 **_P=D(C,K)_**，**_KGen_** 代表密钥生成操作 **_KGen(rand)=K_**。

&emsp;&emsp;完全同态加密体制由四元组 **_{E,D,KGen,Eval}_** 构成，与普通的加密体制相比，新增了一项 **_Eval_** 操作，即密文运算操作，且满足：

&emsp;&emsp;1）针对一组明文 <img src="https://latex.codecogs.com/gif.latex?P_{i}" title="P_{i}" /> ，进行加密操作得到密文组 <img src="https://latex.codecogs.com/gif.latex?C_{i}=E(P_{i},K),i\in&space;[1,n]" title="C_{i}=E(P_{i},K),i\in [1,n]" /> ;

&emsp;&emsp;2）对密文组进行任意函数 **_F_** 的密文运算，得到 <img src="https://latex.codecogs.com/gif.latex?C_{res}=Eval(F,{C_{1},C_{2},...,C_{n}})" title="C_{res}=Eval(F,{C_{1},C_{2},...,C_{n}})" /> ;

&emsp;&emsp;3）解密结果密文，得到结果明文 <img src="https://latex.codecogs.com/gif.latex?P_{res}=D(C_{res},K)" title="P_{res}=D(C_{res},K)" /> ;

&emsp;&emsp;4）此结果等于针对明文组 <img src="https://latex.codecogs.com/gif.latex?P_{i}" title="P_{i}" /> 进行相同的函数运算所得，即 <img src="https://latex.codecogs.com/gif.latex?P_{res}=F(P_{1},P_{2},...,P_{n})" title="P_{res}=F(P_{1},P_{2},...,P_{n})" /> ;

&emsp;&emsp;ShaftStop密码体制在此基础上又引入了一项运算字典生成操作，用以辅助实现密文运算。运算字典类似于文献 [Lai2016] 中提出的运算操作密钥，可以让密文运算操作在受保护的前提下进行。因此，ShaftStop由五元组 **_{E,D,KGen,Eval,Dict}_** 构成。

&emsp;&emsp;其中，运算字典生成操作 **_Dict(K)=G_** 由密钥作为输入，输出为运算字典 **_G_** 。针对密文的任意运算需要在运算字典 **_G_** 的参与下进行，即 <img src="https://latex.codecogs.com/gif.latex?C_{res}=Eval(F,{C_{1},C_{2},...,C_{n}},G)" title="C_{res}=Eval(F,{C_{1},C_{2},...,C_{n}},G)" /> 。

## 2.2. ShaftStop密文构造
&emsp;&emsp;ShaftStop体制的密文基于带有未知函数的多元高次多项式来进行构造，在最差情况下基本困难问题为二次多元方程组的求解难题（MQ问题），此时密文表达式的最高次为2，表达式为:

&emsp;&emsp;<img src="https://latex.codecogs.com/gif.latex?P=\sum_{i=1}^{n}a_{i}\cdot&space;f(x_{i})\cdot&space;y_{i}" title="P=\sum_{i=1}^{n}a_{i}\cdot f(x_{i})\cdot y_{i}" />

&emsp;&emsp;其中，密文为 <img src="https://latex.codecogs.com/gif.latex?C=\left&space;\{&space;A,X&space;\right&space;\},&space;A=\left&space;\{&space;a_{i}|i\in&space;I&space;\right&space;\},&space;X=\left&space;\{&space;x_{i}|i\in&space;I&space;\right&space;\},&space;I=\left&space;[&space;1,n&space;\right&space;]" title="C=\left \{ A,X \right \}, A=\left \{ a_{i}|i\in I \right \}, X=\left \{ x_{i}|i\in I \right \}, I=\left [ 1,n \right ]" /> 。

&emsp;&emsp;自变量 <img src="https://latex.codecogs.com/gif.latex?y_{i}" title="y_{i}" /> 保密，作为密钥一部分。解析函数 **_f_** 的表达式同样保密，与 <img src="https://latex.codecogs.com/gif.latex?y_{i}" title="y_{i}" /> 一起构成密钥，即 <img src="https://latex.codecogs.com/gif.latex?K=\left&space;\{&space;f,Y&space;\right&space;\},&space;Y=\left&space;\{&space;y_{i}|i\in&space;I&space;\right&space;\}" title="K=\left \{ f,Y \right \}, Y=\left \{ y_{i}|i\in I \right \}" /> 。

&emsp;&emsp;使用函数 **_f_** 的表达式作为密钥的一部分，是ShaftStop最大的创新点之一。在具体实现时，可以列举若干种函数的模式，并将模式代码和函数解析表达式的参数作为密钥。

&emsp;&emsp;由于ShaftStop体制的密文表达式是一种多项式，而密文为两个向量的组合，因此在两个密文相乘之后，结果密文的最高次会上升，所以需要对密文的表达式进行扩展。

&emsp;&emsp;最高次为3的情况下，密文表达式为：

&emsp;&emsp;<img src="https://latex.codecogs.com/gif.latex?P=\sum_{i=1}^{n}\sum_{j=i&plus;1}^{n}\sum_{k=0}^{2}a_{ij}\cdot&space;f(x_{ij})\cdot&space;{y_{i}}^{2-k}\cdot&space;{y_{j}}^{k}" title="P=\sum_{i=1}^{n}\sum_{j=i+1}^{n}\sum_{k=0}^{2}a_{ij}\cdot f(x_{ij})\cdot {y_{i}}^{2-k}\cdot {y_{j}}^{k}" />

&emsp;&emsp;最高次为4的情况下，密文表达式为：

&emsp;&emsp;<img src="https://latex.codecogs.com/gif.latex?P=\sum_{i_{1}=1}^{n}\sum_{i_{2}=i_{1}+1}^{n}\sum_{i_{3}=i_{2}+1}^{n}\sum_{k_{1}=0}^{3}\sum_{k_{2}=0}^{3-k_{1}}a_{i_{1}i_{2}i_{3}}\cdot f(x_{i_{1}i_{2}i_{3}})\cdot {y_{i_{1}}}^{3-k_{1}-k_{2}}\cdot {y_{i_{2}}}^{k_{1}}\cdot {y_{i_{1}}}^{k_{2}}" title="P=\sum_{i_{1}=1}^{n}\sum_{i_{2}=i_{1}+1}^{n}\sum_{i_{3}=i_{2}+1}^{n}\sum_{k_{1}=0}^{3}\sum_{k_{2}=0}^{3-k_{1}}a_{i_{1}i_{2}i_{3}}\cdot f(x_{i_{1}i_{2}i_{3}})\cdot {y_{i_{1}}}^{3-k_{1}-k_{2}}\cdot {y_{i_{2}}}^{k_{1}}\cdot {y_{i_{1}}}^{k_{2}}" />

&emsp;&emsp;综上，最高次为m时的密文表达式为：

&emsp;&emsp;<img src="https://latex.codecogs.com/gif.latex?P=\sum_{i_{1}}^{n}\sum_{i_{2}}^{n}...\sum_{i_{j}}^{n}(\sum_{k_{1}=0}^{m-1}\sum_{k_{2}=0}^{m-1-k_{1}}...\sum_{k_{j-1}=0}^{m-1-\sum_{p=1}^{j-2}k_{p}}a_{i_{1}i_{2}...i_{j}}\cdot&space;f(x_{i_{1}i{2}...i_{j}})\cdot&space;{y_{i_{1}}}^{m-1-\sum_{p=1}^{j-1}k_{p}}\cdot&space;\prod_{q=2}^{n}{y_{i_{q}}}^{k_{q-1}}),j\in&space;\left&space;[&space;1,n&space;\right&space;]" title="P=\sum_{i_{1}}^{n}\sum_{i_{2}}^{n}...\sum_{i_{j}}^{n}(\sum_{k_{1}=0}^{m-1}\sum_{k_{2}=0}^{m-1-k_{1}}...\sum_{k_{j-1}=0}^{m-1-\sum_{p=1}^{j-2}k_{p}}a_{i_{1}i_{2}...i_{j}}\cdot f(x_{i_{1}i{2}...i_{j}})\cdot {y_{i_{1}}}^{m-1-\sum_{p=1}^{j-1}k_{p}}\cdot \prod_{q=2}^{n}{y_{i_{q}}}^{k_{q-1}}),j\in \left [ 1,n \right ]" />

&emsp;&emsp;ShaftStop体制通过引入未知表达式的函数密钥 **_f_** ，实现了较强安全性，因此为了尽量提高密文运算性能，在实际使用时可以采用较低的参数配置，即最高次 **_m=2_** ，多项式自变量 **_y_** 的数量 **_n=2_**，此时整体难度相当于拥有较大规模自变量数的MQ问题。