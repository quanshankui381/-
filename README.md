<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>2025年贵州新高考数学核心公式速查手册</title>
    <!-- 引入MathJax用于渲染数学公式 -->
    <script>
    MathJax = {
      tex: {
        inlineMath: [['$', '$'], ['\\(', '\\)']]
      }
    };
    </script>
    <script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-chtml.js"></script>
    
    <style>
        :root {
            --primary-color: #2c3e50;
            --accent-color: #3498db;
            --highlight-bg: #fff3cd;
            --highlight-text: #856404;
            --core-tag-bg: #e74c3c;
            --bg-color: #f4f7f6;
        }

        body {
            font-family: "Helvetica Neue", Helvetica, "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", Arial, sans-serif;
            line-height: 1.6;
            margin: 0;
            padding: 0;
            background-color: var(--bg-color);
            color: #333;
        }

        /* 布局结构 */
        .container {
            display: flex;
            max-width: 1200px;
            margin: 0 auto;
            min-height: 100vh;
        }

        /* 侧边导航 */
        .sidebar {
            width: 250px;
            background: white;
            padding: 20px;
            position: sticky;
            top: 0;
            height: 100vh;
            overflow-y: auto;
            box-shadow: 2px 0 5px rgba(0,0,0,0.05);
            flex-shrink: 0;
        }

        .sidebar h2 {
            font-size: 1.2rem;
            color: var(--primary-color);
            border-bottom: 2px solid var(--accent-color);
            padding-bottom: 10px;
        }

        .nav-links {
            list-style: none;
            padding: 0;
        }

        .nav-links li {
            margin-bottom: 10px;
        }

        .nav-links a {
            text-decoration: none;
            color: #666;
            display: block;
            padding: 8px;
            border-radius: 4px;
            transition: all 0.3s;
        }

        .nav-links a:hover {
            background-color: var(--accent-color);
            color: white;
        }

        /* 主要内容区域 */
        .main-content {
            flex-grow: 1;
            padding: 40px;
        }

        header {
            text-align: center;
            margin-bottom: 40px;
        }

        header h1 {
            color: var(--primary-color);
            margin-bottom: 10px;
        }

        header p {
            color: #666;
        }

        /* 章节卡片样式 */
        .section-card {
            background: white;
            border-radius: 8px;
            padding: 30px;
            margin-bottom: 30px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.05);
            scroll-margin-top: 20px;
        }

        .section-title {
            color: var(--primary-color);
            border-left: 5px solid var(--accent-color);
            padding-left: 15px;
            margin-bottom: 20px;
        }

        h3 {
            color: #34495e;
            margin-top: 25px;
            border-bottom: 1px solid #eee;
            padding-bottom: 8px;
        }

        ul {
            padding-left: 20px;
        }

        li {
            margin-bottom: 10px;
        }

        /* 核心考点标签 */
        .core-tag {
            display: inline-block;
            background-color: var(--core-tag-bg);
            color: white;
            font-size: 0.8rem;
            padding: 2px 6px;
            border-radius: 4px;
            margin-right: 8px;
            vertical-align: middle;
            font-weight: bold;
        }

        /* 重点内容高亮 */
        .highlight-box {
            background-color: var(--highlight-bg);
            color: var(--highlight-text);
            padding: 15px;
            border-radius: 5px;
            border-left: 4px solid #ffeeba;
            margin: 10px 0;
        }

        .formula-block {
            overflow-x: auto;
            padding: 5px 0;
        }

        /* 移动端适配 */
        @media (max-width: 768px) {
            .container {
                flex-direction: column;
            }
            .sidebar {
                width: 100%;
                height: auto;
                position: relative;
                box-sizing: border-box;
            }
            .main-content {
                padding: 20px;
            }
        }
    </style>
</head>
<body>

<div class="container">
    <!-- 侧边导航栏 -->
    <nav class="sidebar">
        <h2>目录导览</h2>
        <ul class="nav-links">
            <li><a href="#section1">1. 集合与常用逻辑</a></li>
            <li><a href="#section2">2. 函数与导数 (重点)</a></li>
            <li><a href="#section3">3. 三角函数与解三角形</a></li>
            <li><a href="#section4">4. 数列</a></li>
            <li><a href="#section5">5. 平面向量与复数</a></li>
            <li><a href="#section6">6. 不等式</a></li>
            <li><a href="#section7">7. 立体几何</a></li>
            <li><a href="#section8">8. 解析几何 (难点)</a></li>
            <li><a href="#section9">9. 统计与概率</a></li>
        </ul>
    </nav>

    <!-- 主要内容 -->
    <main class="main-content">
        <header>
            <h1>2025年贵州省新高考数学<br>核心运算公式全集</h1>
            <p>依据《普通高中数学课程标准（2017年版2020年修订）》整理</p>
        </header>

        <!-- 第一板块 -->
        <section id="section1" class="section-card">
            <h2 class="section-title">第一板块：集合与常用逻辑用语</h2>
            
            <h3>1. 集合运算</h3>
            <ul>
                <li><strong>交集：</strong>$A \cap B = \{x | x \in A \text{ 且 } x \in B\}$</li>
                <li><strong>并集：</strong>$A \cup B = \{x | x \in A \text{ 或 } x \in B\}$</li>
                <li><strong>补集：</strong>$C_U A = \{x | x \in U \text{ 且 } x \notin A\}$</li>
                <li><span class="core-tag">核心</span><strong>子集个数：</strong>若集合 $A$ 有 $n$ 个元素，则其子集个数为 $2^n$，真子集个数为 $2^n - 1$。</li>
            </ul>

            <h3>2. 常用逻辑</h3>
            <ul>
                <li><strong>充要条件：</strong>
                    <ul>
                        <li>$p \Rightarrow q$：$p$ 是 $q$ 的充分条件。</li>
                        <li>$q \Rightarrow p$：$p$ 是 $q$ 的必要条件。</li>
                    </ul>
                </li>
                <li><strong>全称与存在量词否定：</strong>
                    <div class="formula-block">
                        $\neg (\forall x \in M, p(x)) \Leftrightarrow \exists x_0 \in M, \neg p(x_0)$<br>
                        $\neg (\exists x \in M, p(x)) \Leftrightarrow \forall x \in M, \neg p(x)$
                    </div>
                </li>
            </ul>
        </section>

        <!-- 第二板块 -->
        <section id="section2" class="section-card">
            <h2 class="section-title">第二板块：函数与导数（重中之重）</h2>
            
            <h3>1. 指数与对数</h3>
            <ul>
                <li><span class="core-tag">核心</span><strong>对数运算法则：</strong>
                    <div class="highlight-box">
                        $\log_a (MN) = \log_a M + \log_a N$<br>
                        $\log_a (\frac{M}{N}) = \log_a M - \log_a N$<br>
                        $\log_a M^n = n \log_a M$<br>
                        换底公式：$\log_a b = \frac{\log_c b}{\log_c a}$
                    </div>
                </li>
            </ul>

            <h3>2. 导数（压轴题基础）</h3>
            <ul>
                <li><strong>基本导数表：</strong>
                    <ul>
                        <li>$(x^n)' = nx^{n-1}$</li>
                        <li>$(\sin x)' = \cos x$；$(\cos x)' = -\sin x$</li>
                        <li>$(e^x)' = e^x$；$(\ln x)' = \frac{1}{x}$</li>
                    </ul>
                </li>
                <li><span class="core-tag">核心</span><strong>复合函数求导：</strong>$y = f(g(x)) \Rightarrow y' = f'(g(x)) \cdot g'(x)$</li>
                <li><strong>切线方程：</strong>$y - f(x_0) = f'(x_0)(x - x_0)$</li>
            </ul>
        </section>

        <!-- 第三板块 -->
        <section id="section3" class="section-card">
            <h2 class="section-title">第三板块：三角函数与解三角形</h2>
            
            <h3>1. 和差角与倍角公式</h3>
            <div class="formula-block">
                $\sin(\alpha \pm \beta) = \sin\alpha\cos\beta \pm \cos\alpha\sin\beta$<br>
                $\cos(\alpha \pm \beta) = \cos\alpha\cos\beta \mp \sin\alpha\sin\beta$<br>
                <span class="core-tag">核心</span><strong>二倍角（降幂）：</strong>$\cos 2\alpha = 2\cos^2\alpha - 1 = 1 - 2\sin^2\alpha$
            </div>

            <h3>2. 解三角形</h3>
            <ul>
                <li><strong>正弦定理：</strong>$\frac{a}{\sin A} = \frac{b}{\sin B} = \frac{c}{\sin C} = 2R$</li>
                <li><span class="core-tag">核心</span><strong>余弦定理：</strong>$a^2 = b^2 + c^2 - 2bc \cos A \Rightarrow \cos A = \frac{b^2 + c^2 - a^2}{2bc}$</li>
                <li><strong>面积公式：</strong>$S = \frac{1}{2}ab \sin C$</li>
            </ul>
        </section>

        <!-- 第四板块 -->
        <section id="section4" class="section-card">
            <h2 class="section-title">第四板块：数列</h2>
            
            <h3>1. 等差数列</h3>
            <ul>
                <li>通项：$a_n = a_1 + (n-1)d$</li>
                <li>前$n$项和：$S_n = \frac{n(a_1 + a_n)}{2} = na_1 + \frac{n(n-1)}{2}d$</li>
            </ul>

            <h3>2. 等比数列</h3>
            <ul>
                <li>通项：$a_n = a_1 q^{n-1}$</li>
                <li><span class="core-tag">核心</span><strong>前$n$项和（注意$q=1$）：</strong>
                    $$ S_n = \begin{cases} na_1 & (q=1) \\ \frac{a_1(1-q^n)}{1-q} & (q \neq 1) \end{cases} $$
                </li>
            </ul>
        </section>

        <!-- 第五板块 -->
        <section id="section5" class="section-card">
            <h2 class="section-title">第五板块：平面向量与复数</h2>
            
            <h3>1. 平面向量坐标运算</h3>
            <p>设 $\vec{a}=(x_1, y_1), \vec{b}=(x_2, y_2)$</p>
            <ul>
                <li><strong>数量积：</strong>$\vec{a} \cdot \vec{b} = x_1 x_2 + y_1 y_2$</li>
                <li><strong>模长：</strong>$|\vec{a}| = \sqrt{x_1^2 + y_1^2}$</li>
                <li><span class="core-tag">核心</span><strong>垂直：</strong>$x_1 x_2 + y_1 y_2 = 0$</li>
                <li><span class="core-tag">核心</span><strong>平行：</strong>$x_1 y_2 - x_2 y_1 = 0$</li>
            </ul>
        </section>

        <!-- 第六板块 -->
        <section id="section6" class="section-card">
            <h2 class="section-title">第六板块：不等式</h2>
            
            <h3>基本不等式</h3>
            <div class="highlight-box">
                若 $a>0, b>0$，则 $a+b \ge 2\sqrt{ab}$<br>
                <strong>口诀：</strong>一正二定三相等（当且仅当 $a=b$ 时取等号）
            </div>
        </section>

        <!-- 第七板块 -->
        <section id="section7" class="section-card">
            <h2 class="section-title">第七板块：立体几何</h2>
            
            <h3>空间向量应用（大题通用法）</h3>
            <ul>
                <li><strong>线面角：</strong>设直线方向向量 $\vec{u}$，平面法向量 $\vec{n}$：
                    $$\sin\theta = |\cos<\vec{u}, \vec{n}>| = \frac{|\vec{u}\cdot\vec{n}|}{|\vec{u}||\vec{n}|}$$
                </li>
                <li><strong>二面角：</strong>设两平面法向量 $\vec{n_1}, \vec{n_2}$：
                    $$|\cos\theta| = \frac{|\vec{n_1}\cdot\vec{n_2}|}{|\vec{n_1}||\vec{n_2}|}$$
                </li>
            </ul>
        </section>

        <!-- 第八板块 -->
        <section id="section8" class="section-card">
            <h2 class="section-title">第八板块：解析几何</h2>
            
            <h3>1. 圆锥曲线基本性质</h3>
            <ul>
                <li><strong>椭圆：</strong>$a^2 = b^2 + c^2$，离心率 $e = \frac{c}{a} \in (0, 1)$</li>
                <li><strong>双曲线：</strong>$c^2 = a^2 + b^2$，离心率 $e = \frac{c}{a} > 1$</li>
                <li><strong>抛物线：</strong>$y^2 = 2px$，焦点 $(\frac{p}{2}, 0)$</li>
            </ul>

            <h3>2. 韦达定理与弦长公式</h3>
            <div class="formula-block">
                联立消元得 $Ax^2+Bx+C=0$：<br>
                $x_1 + x_2 = -\frac{B}{A}, \quad x_1 x_2 = \frac{C}{A}$<br>
                <span class="core-tag">核心</span><strong>弦长：</strong>$|AB| = \sqrt{1+k^2}|x_1-x_2|$
            </div>
        </section>

        <!-- 第九板块 -->
        <section id="section9" class="section-card">
            <h2 class="section-title">第九板块：统计与概率</h2>
            
            <h3>常用分布</h3>
            <ul>
                <li><span class="core-tag">核心</span><strong>二项分布 $B(n, p)$：</strong>
                    $E(X) = np, \quad D(X) = np(1-p)$
                </li>
                <li><strong>超几何分布：</strong>$P(X=k) = \frac{C_M^k C_{N-M}^{n-k}}{C_N^n}$</li>
            </ul>
            
            <h3>全概率公式（新高考增点）</h3>
            <p>$P(B) = \sum_{i=1}^n P(A_i)P(B|A_i)$</p>
        </section>

        <footer>
            <p style="text-align: center; color: #999; margin-top: 50px;">&copy; 2025 贵州高考数学备考资源 | 祝金榜题名</p>
        </footer>
    </main>
</div>

</body>
</html>
