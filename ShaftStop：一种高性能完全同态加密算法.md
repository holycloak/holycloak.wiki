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

&emsp;&emsp;<img src="https://latex.codecogs.com/gif.latex?P=\sum_{i=1}^{n}\sum_{j=i&plus;1}^{n}\sum_{k=0}^{2}a_{ij}\cdot&space;f(x_{ij})\cdot&space;{y_{i}}^{2-k}\cdot&space;{y_{j}}^{k}" />

&emsp;&emsp;最高次为4的情况下，密文表达式为：

&emsp;&emsp;<img src="https://latex.codecogs.com/gif.latex?P=\sum_{i_{1}=1}^{n}\sum_{i_{2}=i_{1}&plus;1}^{n}\sum_{i_{3}=i_{2}&plus;1}^{n}\sum_{k_{1}=0}^{3}\sum_{k_{2}=0}^{3-k_{1}}a_{i_{1}i_{2}i_{3}}\cdot&space;f(x_{i_{1}i_{2}i_{3}})\cdot&space;{y_{i_{1}}}^{3-k_{1}-k_{2}}\cdot&space;{y_{i_{2}}}^{k_{1}}\cdot&space;{y_{i_{1}}}^{k_{2}}" />

&emsp;&emsp;综上，最高次为m时的密文表达式为：

&emsp;&emsp;<img src="https://latex.codecogs.com/gif.latex?P=\sum_{i_{1}}^{n}\sum_{i_{2}}^{n}...\sum_{i_{j}}^{n}(\sum_{k_{1}=0}^{m-1}\sum_{k_{2}=0}^{m-1-k_{1}}...\sum_{k_{j-1}=0}^{m-1-\sum_{p=1}^{j-2}k_{p}}a_{i_{1}i_{2}...i_{j}}\cdot&space;f(x_{i_{1}i{2}...i_{j}})\cdot&space;{y_{i_{1}}}^{m-1-\sum_{p=1}^{j-1}k_{p}}\cdot&space;\prod_{q=2}^{n}{y_{i_{q}}}^{k_{q-1}}),j\in&space;\left&space;[&space;1,n&space;\right&space;]" />

&emsp;&emsp;ShaftStop体制通过引入未知表达式的函数密钥 **_f_** ，实现了较强安全性，因此为了尽量提高密文运算性能，在实际使用时可以采用较低的参数配置，即最高次 **_m=2_** ，多项式自变量 **_y_** 的数量 **_n=2_**，此时整体难度相当于拥有较大规模自变量数的MQ问题。

## 2.3. 运算字典
&emsp;&emsp;ShaftStop的运算字典定义如下：

&emsp;&emsp;<img src="https://latex.codecogs.com/gif.latex?G={g_{1},g_{2},h_{1},h_{2}}" title="G={g_{1},g_{2},h_{1},h_{2}}" />

&emsp;&emsp;<img src="https://latex.codecogs.com/gif.latex?\left\{\begin{matrix}&space;g_{1}(x_{1},x_{2},c)=\frac{f(x_{1})&plus;c\cdot&space;f(x_{2})}{f[h_{1}(x_{1},x_{2})]}\\&space;g_{2}(x_{1},x_{2})=\frac{f(x_{1})\cdot&space;f(x_{2})}{f[h_{2}(x_{1},x_{2})]}\\&space;h_{1}(x_{1},x_{2}),h_{2}(x_{1},x_{2}):R^{2}\rightarrow&space;R\\&space;h_{1}(x_{1},x_{2})\neq&space;h_{2}(x_{1},x_{2})\neq&space;x_{1}\neq&space;x_{2}&space;\end{matrix}\right." />

&emsp;&emsp;其中， <img src="https://latex.codecogs.com/gif.latex?g_{1},g_{2}" title="g_{1},g_{2}" /> 是两个多维键值映射，其解析表达式未知，采用离散化的方法使用取值点集合代替解析式，将自变量作为 **_key_**，函数运算结果作为 **_value_**，构成多维键值映射结构。这种数据结构在一些高级语言中被称为字典，运算字典因此得名。为了使离散化策略可以有效地覆盖整个自变量定义域，可以在构造 **_f(x)_** 时控制其定义域的大小，或者让 **_f(x)_** 具有周期性。

&emsp;&emsp; <img src="https://latex.codecogs.com/gif.latex?h_{1}(x_{1},x_{2}),h_{2}(x_{1},x_{2})" title="h_{1}(x_{1},x_{2}),h_{2}(x_{1},x_{2})" /> 为自变量映射函数，其解析表达式已知，且值域覆盖了 **_f(x)_** 的整个定义域，因此该映射具有定义域遍历性，或者说 <img src="https://latex.codecogs.com/gif.latex?h_{1}(x_{1},x_{2}),h_{2}(x_{1},x_{2})" title="h_{1}(x_{1},x_{2}),h_{2}(x_{1},x_{2})" /> 是将二维实数空间的点映射到一维实数空间上特定区间的满射。

&emsp;&emsp;运算字典的作用十分类似自然对数表，通过预先计算指定连续函数的离散取值，在具体使用时，配合插值算法可以简单快速的得到任意自变量的对应函数值。对于无法提供解析表达式的函数，采用查表法配合插值公式是十分有效的方法。

&emsp;&emsp;ShaftStop引入运算字典，解决函数密钥 **_f_** 的运算问题，无需掌握 **_f_** 的解析式，就可以对函数 **_f_** 进行运算，即计算：

&emsp;&emsp;<img src="https://latex.codecogs.com/gif.latex?\left\{\begin{matrix}&space;f(x)&plus;f(x)=b_{1}\cdot&space;f(z_{1}))\\&space;f(x)\cdot&space;f(y)=b_{2}\cdot&space;f(z_{2})&space;\end{matrix}\right." title="\left\{\begin{matrix} f(x)+f(x)=b_{1}\cdot f(z_{1}))\\ f(x)\cdot f(y)=b_{2}\cdot f(z_{2}) \end{matrix}\right." />

&emsp;&emsp;通过运算字典 **_G_** 可以从 **_x_** 和 **_y_** 直接得到：

&emsp;&emsp;<img src="https://latex.codecogs.com/gif.latex?\left\{\begin{matrix}&space;b_{1}=g_{1}(x,y,1)\\&space;z_{1}=h_{1}(x,y)\\&space;b_{2}=g_{2}(x,y)\\&space;z_{2}=h_{2}(x,y)&space;\end{matrix}\right." title="\left\{\begin{matrix} b_{1}=g_{1}(x,y,1)\\ z_{1}=h_{1}(x,y)\\ b_{2}=g_{2}(x,y)\\ z_{2}=h_{2}(x,y) \end{matrix}\right." />

&emsp;&emsp;这里要求 <img src="https://latex.codecogs.com/gif.latex?g_{1},g_{2}" title="g_{1},g_{2}" /> 连续且在定义域内处处可微，其定义域内任意位置的偏导数：

&emsp;&emsp;<img src="https://latex.codecogs.com/gif.latex?\frac{\partial&space;g_{1}}{\partial&space;x_{i}}|_{x_{1},x_{2}}<d_{1},i\in&space;\left&space;\{&space;1,2&space;\right&space;\}" title="\frac{\partial g_{1}}{\partial x_{i}}|_{x_{1},x_{2}}<d_{1},i\in \left \{ 1,2 \right \}" />

&emsp;&emsp;<img src="https://latex.codecogs.com/gif.latex?max(\frac{\partial&space;g_{2}}{\partial&space;x_{i}}|_{x_{1},x_{2},c},\frac{\partial&space;g_{2}}{\partial&space;c}|_{x_{1},x_{2},c})<d_{2},i\in&space;\left&space;\{&space;1,2&space;\right&space;\}" title="max(\frac{\partial g_{2}}{\partial x_{i}}|_{x_{1},x_{2},c},\frac{\partial g_{2}}{\partial c}|_{x_{1},x_{2},c})<d_{2},i\in \left \{ 1,2 \right \}" />

&emsp;&emsp;其中 <img src="https://latex.codecogs.com/gif.latex?d_{1},d_{2}" title="d_{1},d_{2}" /> 为取值较小的实数。这时 <img src="https://latex.codecogs.com/gif.latex?g_{1},g_{2}" title="g_{1},g_{2}" /> 具有很好的拟合特性，使用插值算法可以很高精度的获得任意自变量取值下的 <img src="https://latex.codecogs.com/gif.latex?g_{1},g_{2}" title="g_{1},g_{2}" /> 的函数值。

&emsp;&emsp;同时，运算字典 **_G_** 也可以看作是运算操作密钥，只有掌握 **_G_** 才可以进行密文运算。通过引入运算操作密钥，让密文运算必需在取得授权的前提下才能进行，提升了系统的安全性。

## 2.4. 密钥生成
&emsp;&emsp;ShaftStop的密钥由两部分组成 **_K={f,Y}_** ，其中 **_f_** 称为函数密钥，由解析函数的模式代码和解析式参数构成； **_Y_** 称为多项式密钥，由一个实数向量构成。函数密钥可以与多项式密钥分开生成。

&emsp;&emsp;函数密钥部分是ShaftStop体制安全性的关键，为了增加攻击者通过数值方式拟合函数密钥的难度，这里要求函数密钥 **_f_** 具有混沌特性。根据混沌系统的初始条件敏感性，任意初始条件的微小差异，经过混沌系统的不断放大，都可以对未来的状态造成巨大的影响。这就是混沌系统的“蝴蝶效应”。

&emsp;&emsp;如果要尝试拟合一个混沌函数，任何当前函数取值的微小误差，都会对函数未来取值的推导产生严重的偏差，这就使得针对同一个混沌函数的不同次拟合尝试会得到完全迥异的结果。除非可以精确地知道混沌函数的解析式，否则很难通过拟合方法预测其行为。混沌函数的这种特性十分适合被用来构造加密体制，这也正是混沌密码的设计思路。

&emsp;&emsp;根据李雅普诺夫（Lyapunov）指数判据，若指定函数 **_f_** 的Lyapunov指数 <img src="https://latex.codecogs.com/gif.latex?\lambda&space;>0" title="\lambda >0" /> 大于零，则 **_f_** 具有混沌特性，其中Lyapunov指数定义如下：

&emsp;&emsp;<img src="https://latex.codecogs.com/gif.latex?\lambda&space;=\lim_{n\rightarrow&space;\infty&space;}\frac{1}{n}\sum_{i=0}^{n-1}ln\left&space;|&space;\frac{df(x_{n})}{dx}&space;\right&space;|" title="\lambda =\lim_{n\rightarrow \infty }\frac{1}{n}\sum_{i=0}^{n-1}ln\left | \frac{df(x_{n})}{dx} \right |" />

&emsp;&emsp;通过混沌函数生成工具可以随机获得符合要求的混沌函数用来作为函数密钥 **_f_** ，然后根据 **_f_** 可以生成运算字典 **_G_** ，再随机生成作为多项式密钥的实数向量 **_Y_** ，即完成了密钥的生成操作。

## 2.5. 加密解密

