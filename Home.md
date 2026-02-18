<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<title>角色档案馆 | Character Wiki</title>
<style>
    /* 全局重置与字体 */
    :root {
        --primary-color: #6a6f8c; /* 主色调：莫兰迪蓝灰 */
        --accent-color: #e09f7d;  /* 强调色：柔和脏橘 */
        --bg-color: #f4f6f8;      /* 背景色：极淡灰 */
        --text-color: #333;
    }

    body {
        font-family: 'Helvetica Neue', Arial, sans-serif;
        background-color: var(--bg-color);
        margin: 0;
        display: flex;
        justify-content: center;
        align-items: center;
        min-height: 100vh;
        color: var(--text-color);
    }

    /* 主容器卡片 */
    .wiki-card {
        background: #ffffff;
        width: 100%;
        max-width: 600px;
        padding: 40px;
        border-radius: 20px;
        box-shadow: 0 10px 25px rgba(0,0,0,0.05);
        text-align: center;
        margin: 20px;
        transition: transform 0.3s ease;
    }

    .wiki-card:hover {
        transform: translateY(-5px);
    }

    /* 标题与简介 */
    h1 {
        font-weight: 300;
        letter-spacing: 2px;
        margin-bottom: 10px;
        color: var(--primary-color);
    }

    .subtitle {
        font-size: 0.9em;
        color: #888;
        margin-bottom: 25px;
        text-transform: uppercase;
        letter-spacing: 1px;
    }

    .intro-text {
        line-height: 1.8;
        color: #555;
        margin-bottom: 35px;
        font-size: 15px;
    }

    /* 分割线 */
    hr {
        border: 0;
        height: 1px;
        background: #eee;
        margin: 30px 0;
    }

    /* 链接按钮区域 */
    .link-group {
        display: flex;
        gap: 15px;
        justify-content: center;
        flex-wrap: wrap;
    }

    .btn {
        text-decoration: none;
        padding: 12px 25px;
        border-radius: 50px;
        font-size: 14px;
        font-weight: 600;
        transition: all 0.3s ease;
        border: 1px solid transparent;
    }

    /* 主要按钮（Wiki内部导航） */
    .btn-primary {
        background-color: var(--primary-color);
        color: white;
    }
    .btn-primary:hover {
        background-color: #555a75;
        box-shadow: 0 4px 12px rgba(106, 111, 140, 0.3);
    }

    /* 次要按钮（外部链接） */
    .btn-secondary {
        background-color: white;
        color: var(--primary-color);
        border: 1px solid var(--primary-color);
    }
    .btn-secondary:hover {
        background-color: var(--primary-color);
        color: white;
    }

    /* 特殊按钮（Bilibili） */
    .btn-bilibili {
        color: #fb7299;
        border: 1px solid #fb7299;
    }
    .btn-bilibili:hover {
        background-color: #fb7299;
        color: white;
    }

</style>
</head>
<body>

<div class="wiki-card">
    <!-- 如果有Logo或头像，可以放在这里 -->
    <!-- <img src="avatar.jpg" style="width:100px; border-radius:50%; margin-bottom:20px;"> -->
    
    <h1>[你的名字/Wiki名称]</h1>
    <div class="subtitle">Character Archive & Database</div>

    <div class="intro-text">
        <p>欢迎来到我的角色档案馆。</p>
        <p>这里存放着我脑海中的世界碎片，包括<b>原创角色 (OC)</b> 的详细设定履历，<br>以及基于喜爱作品的 <b>二创 (Fan Art/Fic)</b> 记录。</p>
        <p>希望你能在这里找到有趣的故事。</p>
    </div>

    <!-- 内部导航 -->
    <div class="link-group">
        <a href="#/oc" class="btn btn-primary">📂 原创角色索引</a>
        <a href="#/fan" class="btn btn-primary">🎨 二创作品索引</a>
    </div>

    <hr>

    <!-- 外部链接 -->
    <div class="link-group">
        <a href="https://space.bilibili.com/你的UID" target="_blank" class="btn btn-secondary btn-bilibili">📺 Bilibili 主页</a>
        <a href="#" target="_blank" class="btn btn-secondary">🐦 Twitter / X</a>
        <a href="#" target="_blank" class="btn btn-secondary">📝 Lofter / 其它</a>
    </div>
</div>

</body>
</html>