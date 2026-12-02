<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>hechawai · profile</title>
    <style>
        /* reset & base — keeps your colors, fixes spacing */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background-color: #0D1117;
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
            display: flex;
            justify-content: center;
            padding: 2rem 1rem;
            color: #c9d1d9;
            line-height: 1.5;
        }

        .profile-container {
            max-width: 980px;
            width: 100%;
            margin: 0 auto;
            background-color: #0D1117;
        }

        /* center everything that was inside <div align="center"> */
        .center-block {
            text-align: center;
            margin: 1rem 0;
        }

        /* ASCII pre — make it responsive, no overflow, preserve monospace shape */
        .ascii-art {
            display: flex;
            justify-content: center;
            overflow-x: auto;
            padding: 0.5rem 0;
            margin: 0.5rem 0;
        }

        .ascii-art pre {
            font-family: 'Courier New', Courier, monospace;
            font-size: 0.8rem;
            line-height: 1.2;
            color: #e6edf3;
            letter-spacing: 0.5px;
            white-space: pre;
            margin: 0;
            display: inline-block;
            text-align: left;
            background: transparent;
            border: none;
        }

        /* badge images — all inline, consistent vertical alignment */
        .badge-row {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            align-items: center;
            gap: 8px;
            margin: 1rem 0;
        }

        .badge-row img {
            display: inline-block;
            vertical-align: middle;
            max-width: 100%;
            height: auto;
        }

        /* any standalone img that was inside center div */
        .center-block img {
            max-width: 100%;
            height: auto;
            vertical-align: middle;
        }

        /* capsule-render divider — full width, keep original look */
        .divider {
            width: 100%;
            margin: 1.5rem 0;
            display: block;
        }

        .divider img {
            width: 100%;
            display: block;
            height: 3px;
            object-fit: cover;
        }

        /* details / summary styling */
        details {
            margin: 1.5rem 0;
            border: 1px solid #30363d;
            border-radius: 8px;
            background-color: #0D1117;
            overflow: hidden;
        }

        summary {
            cursor: pointer;
            padding: 0.75rem 1rem;
            font-weight: 600;
            font-size: 1rem;
            background-color: #161b22;
            color: #f0f6fc;
            border-bottom: 1px solid #30363d;
            user-select: none;
        }

        summary:hover {
            background-color: #1c2128;
        }

        details[open] summary {
            border-bottom: 1px solid #30363d;
        }

        .details-content {
            padding: 1.2rem 1.2rem 1.2rem 1.2rem;
        }

        .details-content h3,
        .details-content h4 {
            color: #f0f6fc;
            margin: 1.2rem 0 0.6rem 0;
            font-weight: 600;
        }

        .details-content h3:first-child {
            margin-top: 0;
        }

        .details-content p {
            margin: 0.5rem 0;
        }

        .details-content ul {
            margin: 0.5rem 0 0.8rem 1.2rem;
            padding-left: 0.5rem;
        }

        .details-content li {
            margin: 0.3rem 0;
        }

        .details-content code {
            background-color: #1e242c;
            padding: 0.2rem 0.4rem;
            border-radius: 4px;
            font-family: 'Courier New', monospace;
            font-size: 0.9em;
            color: #e6edf3;
        }

        /* badge rows inside details */
        .badge-row-left {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            margin: 0.8rem 0;
            align-items: center;
            justify-content: flex-start;
        }

        .badge-row-left img {
            display: inline-block;
            height: auto;
            max-width: 100%;
        }

        /* project card blocks */
        .project-block {
            margin-bottom: 1.2rem;
            padding-bottom: 0.8rem;
            border-bottom: 1px solid #21262d;
        }

        .project-block:last-child {
            border-bottom: none;
            margin-bottom: 0;
            padding-bottom: 0;
        }

        .project-title {
            font-size: 1.1rem;
            font-weight: 600;
            color: #f0f6fc;
            margin: 0.5rem 0 0.25rem 0;
        }

        .project-sub {
            color: #8b949e;
            font-size: 0.9rem;
            margin-bottom: 0.5rem;
        }

        /* skill icons */
        .skill-icons img {
            max-width: 100%;
            height: auto;
            display: block;
            margin: 0.5rem 0;
        }

        /* dashboard grid */
        .dashboard {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 1rem;
            margin: 1.5rem 0;
        }

        .dashboard-row {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            align-items: center;
            gap: 1rem;
        }

        .dashboard-row img {
            max-width: 100%;
            height: auto;
            display: block;
        }

        .dashboard .full-width {
            width: 100%;
            max-width: 100%;
        }

        /* footer */
        .footer {
            text-align: center;
            margin-top: 2rem;
            padding-top: 1rem;
            border-top: 1px solid #21262d;
            font-size: 0.85rem;
            color: #8b949e;
        }

        .footer a {
            text-decoration: none;
        }

        .footer sub {
            font-size: 0.8rem;
            color: #8b949e;
            display: inline-block;
            margin-top: 0.8rem;
        }

        /* utility */
        .mt-2 {
            margin-top: 0.8rem;
        }

        .mb-2 {
            margin-bottom: 0.8rem;
        }

        /* responsive tweaks */
        @media (max-width: 600px) {
            .ascii-art pre {
                font-size: 0.55rem;
                letter-spacing: 0.2px;
            }

            body {
                padding: 1rem 0.5rem;
            }

            .details-content {
                padding: 1rem;
            }

            .badge-row img {
                height: 24px;
                width: auto;
            }
        }
    </style>
</head>
<body>
<div class="profile-container">

    <!-- ========== HEADER ========== -->
    <div class="center-block">
        <div class="ascii-art">
            <pre>
██╗  ██╗███████╗ ██████╗██╗  ██╗ █████╗ ██╗    ██╗ █████╗ ██╗
██║  ██║██╔════╝██╔════╝██║  ██║██╔══██╗██║    ██║██╔══██╗██║
███████║█████╗  ██║     ███████║███████║██║ █╗ ██║███████║██║
██╔══██║██╔══╝  ██║     ██╔══██║██╔══██║██║███╗██║██╔══██║██║
██║  ██║███████╗╚██████╗██║  ██║██║  ██║╚███╔███╔╝██║  ██║██║
╚═╝  ╚═╝╚══════╝ ╚═════╝╚═╝  ╚═╝╚═╝  ╚═╝ ╚══╝╚══╝ ╚═╝  ╚═╝╚═╝
            </pre>
        </div>

        <div class="badge-row">
            <img src="https://img.shields.io/badge/FRONTEND-36BCF7?style=flat-square&labelColor=0D1117" alt="frontend">
            <img src="https://img.shields.io/badge/REACT-61DAFB?style=flat-square&labelColor=0D1117" alt="react">
            <img src="https://img.shields.io/badge/REACT_NATIVE-61DAFB?style=flat-square&labelColor=0D1117" alt="react native">
            <img src="https://img.shields.io/badge/TYPESCRIPT-007ACC?style=flat-square&labelColor=0D1117" alt="typescript">
            <img src="https://img.shields.io/badge/NODE.JS-339933?style=flat-square&labelColor=0D1117" alt="nodejs">
        </div>

        <div class="badge-row">
            <a href="https://dayanxiangnanfei.top"><img src="https://img.shields.io/badge/BLOG-dayanxiangnanfei.top-FF5722?style=for-the-badge&logo=googlechrome&logoColor=white" alt="blog"></a>
            <a href="https://dayanxiangnanfei.top/chat"><img src="https://img.shields.io/badge/AI_CHAT-LIVE-00C853?style=for-the-badge&logo=openai&logoColor=white" alt="ai chat"></a>
            <a href="https://github.com/hechawai"><img src="https://img.shields.io/badge/GITHUB-hechawai-181717?style=for-the-badge&logo=github&logoColor=white" alt="github"></a>
        </div>
    </div>

    <!-- divider 1 -->
    <div class="divider">
        <img src="https://capsule-render.vercel.app/api?type=rect&color=0:36BCF7,50:8A2BE2,100:FF006E&height=3&section=header" alt="divider">
    </div>

    <!-- language heading -->
    <div class="center-block">
        <h3 style="color:#f0f6fc; font-weight:600; margin:1rem 0;">🌐 Language / 语言 / 言語</h3>
    </div>

    <!-- ========== 中文 ========== -->
    <details open>
        <summary><b>🇨🇳 中文</b></summary>
        <div class="details-content">

            <h3>关于我</h3>
            <p>前端开发者，目前在维护 FZUHelper 客户端。<br>关注跨端体验、渲染性能与前端工程化。</p>
            <div class="center-block" style="margin:0.8rem 0;">
                <img src="https://komarev.com/ghpvc/?username=hechawai&label=VISITORS&color=8A2BE2&style=flat-square" alt="visitors">
            </div>

            <h3>在维护</h3>
            <p><strong>FZUHelper App</strong> · <code>React Native</code> · 累计 <strong>21.5w+</strong> 独立下载 · <strong>3410w+</strong> 次使用 · 月活 <strong>1.7w</strong></p>
            <ul>
                <li>优化课表卡片动态字段展示与渲染性能</li>
                <li>通过 Native Module 桥接原生 SDK，改造扫码功能</li>
                <li>晚点名签到前后端联调，基于地图 API 实现地址反解与位置校验</li>
                <li>运用 <code>memo</code> / <code>useCallback</code> / <code>AsyncStorage</code> 缓存优化稳定性与响应速度</li>
            </ul>
            <div class="badge-row-left">
                <img src="https://img.shields.io/badge/FZUHelper-React_Native-61DAFB?style=for-the-badge&labelColor=0D1117" alt="fzuhelper">
                <img src="https://img.shields.io/badge/215k%2B-Downloads-00C853?style=for-the-badge&labelColor=0D1117" alt="downloads">
                <img src="https://img.shields.io/badge/34M%2B-Sessions-36BCF7?style=for-the-badge&labelColor=0D1117" alt="sessions">
            </div>

            <h3>项目</h3>

            <div class="project-block">
                <div class="project-title">AI Chatbot · 智能对话助手</div>
                <ul>
                    <li>React + Zustand 全局状态</li>
                    <li><code>fetch + getReader()</code> 流式接收 + 打字机效果</li>
                    <li>Markdown 富文本 / localStorage 持久化</li>
                    <li>多会话管理 + React Router 独立路由</li>
                    <li>Node.js 转发代理，防跨域与 Key 泄露</li>
                    <li>AbortController 请求中断</li>
                </ul>
                <div class="badge-row-left">
                    <a href="https://dayanxiangnanfei.top/chat"><img src="https://img.shields.io/badge/LIVE_DEMO-AI_Chat-00C853?style=for-the-badge&logo=openai&logoColor=white" alt="live demo"></a>
                </div>
            </div>

            <div class="project-block">
                <div class="project-title">静态博客生成器</div>
                <ul>
                    <li><code>build.js</code> 一键构建，输出 <code>dist/</code></li>
                    <li>gray-matter 解析 front-matter</li>
                    <li>markdown-it 渲染 + 代码高亮</li>
                    <li>EJS 复用 Header/Footer</li>
                    <li>分页首页 + 详情页 + 标签页</li>
                    <li>sitemap.xml / KaTeX / search.json</li>
                </ul>
                <div class="badge-row-left">
                    <a href="https://dayanxiangnanfei.top/blog"><img src="https://img.shields.io/badge/LIVE_DEMO-Blog-FF5722?style=for-the-badge&logo=googlechrome&logoColor=white" alt="blog demo"></a>
                </div>
            </div>

            <h3>技术栈</h3>
            <p>React · React Native · TypeScript · Node.js · C/C++ · Linux · Git</p>
            <div class="skill-icons">
                <img src="https://skillicons.dev/icons?i=react,ts,js,nodejs,html,css,tailwind,vite,git,linux,c,cpp,md&perline=7" alt="tech stack">
            </div>

        </div>
    </details>

    <!-- ========== English ========== -->
    <details>
        <summary><b>🇬🇧 English</b></summary>
        <div class="details-content">

            <h3>About</h3>
            <p>Frontend developer, currently maintaining FZUHelper Client.<br>Focused on cross-platform UX, rendering performance and frontend engineering.</p>
            <div class="center-block" style="margin:0.8rem 0;">
                <img src="https://komarev.com/ghpvc/?username=hechawai&label=VISITORS&color=8A2BE2&style=flat-square" alt="visitors">
            </div>

            <h3>Maintaining</h3>
            <p><strong>FZUHelper App</strong> · <code>React Native</code> · <strong>215k+</strong> downloads · <strong>34M+</strong> sessions · <strong>17k</strong> MAU</p>
            <ul>
                <li>Optimized schedule card dynamic fields and rendering performance</li>
                <li>Bridged native SDK via Native Module for scan feature</li>
                <li>Roll-call check-in frontend-backend integration, map API reverse geocoding and location validation</li>
                <li>Used <code>memo</code> / <code>useCallback</code> / <code>AsyncStorage</code> caching to improve stability and responsiveness</li>
            </ul>
            <div class="badge-row-left">
                <img src="https://img.shields.io/badge/FZUHelper-React_Native-61DAFB?style=for-the-badge&labelColor=0D1117" alt="fzuhelper">
                <img src="https://img.shields.io/badge/215k%2B-Downloads-00C853?style=for-the-badge&labelColor=0D1117" alt="downloads">
                <img src="https://img.shields.io/badge/34M%2B-Sessions-36BCF7?style=for-the-badge&labelColor=0D1117" alt="sessions">
            </div>

            <h3>Projects</h3>

            <div class="project-block">
                <div class="project-title">AI Chatbot · Streaming Assistant</div>
                <ul>
                    <li>React + Zustand global state</li>
                    <li><code>fetch + getReader()</code> streaming + typewriter effect</li>
                    <li>Markdown rendering / localStorage persistence</li>
                    <li>Multi-session management + React Router per-session routes</li>
                    <li>Node.js proxy to avoid CORS and API key leaks</li>
                    <li>AbortController request cancellation</li>
                </ul>
                <div class="badge-row-left">
                    <a href="https://dayanxiangnanfei.top/chat"><img src="https://img.shields.io/badge/LIVE_DEMO-AI_Chat-00C853?style=for-the-badge&logo=openai&logoColor=white" alt="live demo"></a>
                </div>
            </div>

            <div class="project-block">
                <div class="project-title">Static Blog Generator</div>
                <ul>
                    <li><code>build.js</code> one-command build to <code>dist/</code></li>
                    <li>gray-matter for front-matter parsing</li>
                    <li>markdown-it rendering + code highlight</li>
                    <li>EJS reusable Header/Footer</li>
                    <li>Paginated home + detail + tag pages</li>
                    <li>sitemap.xml / KaTeX / search.json</li>
                </ul>
                <div class="badge-row-left">
                    <a href="https://dayanxiangnanfei.top/blog"><img src="https://img.shields.io/badge/LIVE_DEMO-Blog-FF5722?style=for-the-badge&logo=googlechrome&logoColor=white" alt="blog demo"></a>
                </div>
            </div>

            <h3>Stack</h3>
            <p>React · React Native · TypeScript · Node.js · C/C++ · Linux · Git</p>
            <div class="skill-icons">
                <img src="https://skillicons.dev/icons?i=react,ts,js,nodejs,html,css,tailwind,vite,git,linux,c,cpp,md&perline=7" alt="tech stack">
            </div>

        </div>
    </details>

    <!-- ========== 日本語 ========== -->
    <details>
        <summary><b>🇯🇵 日本語</b></summary>
        <div class="details-content">

            <h3>自己紹介</h3>
            <p>フロントエンドエンジニア。現在は FZUHelper クライアントを保守。<br>クロスプラットフォーム UX、レンダリング性能、フロントエンド工学に関心。</p>
            <div class="center-block" style="margin:0.8rem 0;">
                <img src="https://komarev.com/ghpvc/?username=hechawai&label=VISITORS&color=8A2BE2&style=flat-square" alt="visitors">
            </div>

            <h3>保守中</h3>
            <p><strong>FZUHelper App</strong> · <code>React Native</code> · <strong>21.5万+</strong> ダウンロード · <strong>3410万+</strong> セッション · <strong>1.7万</strong> MAU</p>
            <ul>
                <li>課表カードの動的フィールド表示とレンダリング性能を最適化</li>
                <li>Native Module でネイティブ SDK をブリッジし、スキャン機能を改修</li>
                <li>点名チェックインのフロントエンド・バックエンド連携、地図 API で逆ジオコーディングと位置検証</li>
                <li><code>memo</code> / <code>useCallback</code> / <code>AsyncStorage</code> キャッシュで安定性と応答速度を改善</li>
            </ul>
            <div class="badge-row-left">
                <img src="https://img.shields.io/badge/FZUHelper-React_Native-61DAFB?style=for-the-badge&labelColor=0D1117" alt="fzuhelper">
                <img src="https://img.shields.io/badge/21.5万%2B-Downloads-00C853?style=for-the-badge&labelColor=0D1117" alt="downloads">
                <img src="https://img.shields.io/badge/3410万%2B-Sessions-36BCF7?style=for-the-badge&labelColor=0D1117" alt="sessions">
            </div>

            <h3>プロジェクト</h3>

            <div class="project-block">
                <div class="project-title">AI Chatbot · ストリーミングアシスタント</div>
                <ul>
                    <li>React + Zustand グローバル状態管理</li>
                    <li><code>fetch + getReader()</code> ストリーミング + タイプライター効果</li>
                    <li>Markdown レンダリング / localStorage 永続化</li>
                    <li>マルチセッション管理 + React Router 個別ルート</li>
                    <li>Node.js プロキシで CORS と API Key 漏洩を防止</li>
                    <li>AbortController によるリクエスト中断</li>
                </ul>
                <div class="badge-row-left">
                    <a href="https://dayanxiangnanfei.top/chat"><img src="https://img.shields.io/badge/LIVE_DEMO-AI_Chat-00C853?style=for-the-badge&logo=openai&logoColor=white" alt="live demo"></a>
                </div>
            </div>

            <div class="project-block">
                <div class="project-title">静的ブログジェネレーター</div>
                <ul>
                    <li><code>build.js</code> ワンコマンドビルド、<code>dist/</code> 出力</li>
                    <li>gray-matter で front-matter 解析</li>
                    <li>markdown-it レンダリング + コードハイライト</li>
                    <li>EJS で Header/Footer 再利用</li>
                    <li>ページネーション + 詳細 + タグページ</li>
                    <li>sitemap.xml / KaTeX / search.json</li>
                </ul>
                <div class="badge-row-left">
                    <a href="https://dayanxiangnanfei.top/blog"><img src="https://img.shields.io/badge/LIVE_DEMO-Blog-FF5722?style=for-the-badge&logo=googlechrome&logoColor=white" alt="blog demo"></a>
                </div>
            </div>

            <h3>スタック</h3>
            <p>React · React Native · TypeScript · Node.js · C/C++ · Linux · Git</p>
            <div class="skill-icons">
                <img src="https://skillicons.dev/icons?i=react,ts,js,nodejs,html,css,tailwind,vite,git,linux,c,cpp,md&perline=7" alt="tech stack">
            </div>

        </div>
    </details>

    <!-- divider 2 -->
    <div class="divider">
        <img src="https://capsule-render.vercel.app/api?type=rect&color=0:36BCF7,50:8A2BE2,100:FF006E&height=3&section=header" alt="divider">
    </div>

    <!-- ========== DASHBOARD ========== -->
    <div class="center-block">
        <h3 style="color:#f0f6fc; font-weight:600; margin:1rem 0;">📊 Dashboard</h3>
    </div>

    <div class="dashboard">
        <div class="dashboard-row">
            <img height="160" src="https://github-readme-stats.vercel.app/api?username=hechawai&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true&count_private=true&bg_color=0D1117&title_color=36BCF7&icon_color=8A2BE2&text_color=c9d1d9&cache_seconds=86400" alt="github stats">
            <img height="160" src="https://streak-stats.demolab.com/?user=hechawai&theme=tokyonight&hide_border=true&background=0D1117&stroke=36BCF7&ring=8A2BE2&fire=FF006E&currStreakLabel=36BCF7&cache_seconds=86400" alt="streak stats">
        </div>

        <div class="dashboard-row">
            <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=hechawai&layout=compact&theme=tokyonight&hide_border=true&langs_count=6&bg_color=0D1117&title_color=36BCF7&text_color=c9d1d9&cache_seconds=86400" alt="top languages">
        </div>

        <div class="dashboard-row full-width">
            <img class="full-width" src="https://github-readme-activity-graph.vercel.app/graph?username=hechawai&theme=tokyo-night&hide_border=true&bg_color=0D1117&color=36BCF7&line=8A2BE2&point=FF006E&area=true&area_color=36BCF7" alt="activity graph" width="100%">
        </div>

        <div class="dashboard-row">
            <img src="https://github-profile-trophy.vercel.app/?username=hechawai&theme=tokyonight&no-frame=true&no-bg=true&row=1&column=6&margin-w=10" alt="trophy">
        </div>

        <div class="dashboard-row">
            <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=hechawai&theme=tokyonight" alt="profile details">
        </div>
    </div>

    <!-- divider 3 -->
    <div class="divider">
        <img src="https://capsule-render.vercel.app/api?type=rect&color=0:FF006E,50:8A2BE2,100:36BCF7&height=3&section=header" alt="divider">
    </div>

    <!-- ========== FOOTER ========== -->
    <div class="footer">
        <div class="badge-row" style="margin-bottom:0.5rem;">
            <a href="https://dayanxiangnanfei.top"><img src="https://img.shields.io/badge/dayanxiangnanfei.top-FF5722?style=for-the-badge&logo=googlechrome&logoColor=white" alt="website"></a>
        </div>
        <sub>Make it complex for yourself, simple for your users.</sub>
    </div>

</div>
</body>
</html>
