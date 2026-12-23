<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>MBTI人格测试200题专业完整版</title>
<style>
  * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
  body {
    margin: 0; padding: 0;
    background: #f5f7fb; color: #202532;
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", sans-serif;
    line-height: 1.6;
  }
  .app {
    max-width: 560px; margin: 0 auto; min-height: 100vh;
    background: #fff; position: relative; padding-bottom: 92px;
  }
  .topbar {
    text-align: center; padding: 16px 16px 12px;
    border-bottom: 1px solid #eef0f5; background: #fff;
    position: sticky; top: 0; z-index: 20;
  }
  .topbar h1 { font-size: 20px; margin: 0 0 6px; font-weight: 700; color: #1f2430; }
  .topbar .sub { font-size: 12px; color: #98a0b0; }
  .free-tag {
    display: inline-block; margin-top: 8px; font-size: 12px; color: #059669;
    background: #ecfdf5; border: 1px solid #a7f3d0; border-radius: 999px;
    padding: 3px 10px; font-weight: 600;
  }
  .friend-banner {
    display: none;
    margin: 12px 14px 0;
    border: 1px solid #c7d2fe;
    background: linear-gradient(135deg, #eef2ff, #f5f3ff);
    border-radius: 14px;
    padding: 12px 14px;
    font-size: 13px;
    color: #3730a3;
  }
  .friend-banner.show { display: block; }
  .friend-banner .row { display: flex; align-items: center; gap: 10px; }
  .friend-banner .mini {
    width: 58px; height: 62px; flex: 0 0 58px;
    background: #fff; border-radius: 12px; overflow: hidden;
    display: flex; align-items: center; justify-content: center;
    border: 1px solid #e0e7ff;
  }
  .friend-banner .mini svg { width: 54px; height: 58px; display: block; }
  .friend-banner b { color: #1e1b4b; }
  .friend-banner .tiny-actions {
    display: flex; gap: 8px; margin-top: 8px; flex-wrap: wrap;
  }
  .friend-banner .tiny-btn {
    border: 0; border-radius: 8px; padding: 6px 10px;
    font-size: 12px; font-weight: 700; cursor: pointer;
    background: #4f46e5; color: #fff;
  }
  .friend-banner .tiny-btn.light { background: #fff; color: #4338ca; border: 1px solid #c7d2fe; }

  .steps {
    display: flex; justify-content: space-around; padding: 16px 8px 12px;
    border-bottom: 1px solid #f0f1f5;
  }
  .step { text-align: center; font-size: 12px; color: #8b93a3; flex: 1; }
  .step .num { font-weight: 700; margin-bottom: 5px; }
  .step.active .num { color: #0ea5e9; }
  .step .icon {
    width: 44px; height: 44px; margin: 0 auto 4px; border-radius: 14px;
    display: flex; align-items: center; justify-content: center;
    font-size: 21px; background: #f3f7fb;
  }
  .step:nth-child(1) .icon { background: #e0f2fe; }
  .step:nth-child(2) .icon { background: #dcfce7; }
  .step:nth-child(3) .icon { background: #ede9fe; }
  .step .txt { color: #4b5563; font-weight: 600; }

  .progress-wrap { padding: 12px 18px 0; }
  .progress-info {
    display: flex; justify-content: space-between;
    font-size: 12px; color: #8b93a3; margin-bottom: 6px;
  }
  .bar-bg { height: 6px; background: #eef0f5; border-radius: 99px; overflow: hidden; }
  .bar-fill {
    height: 100%; width: 0;
    background: linear-gradient(90deg, #0ea5e9, #7c3aed);
    transition: width .22s ease;
  }

  .quiz-area { padding: 26px 20px 10px; }
  .q-title {
    font-size: 21px; font-weight: 700; color: #1f2430;
    margin: 0 0 24px; line-height: 1.5; min-height: 64px;
  }
  .option-row {
    font-size: 17px; color: #333a48; padding: 13px 0;
    display: flex; align-items: flex-start; gap: 6px;
  }
  .option-row .tag { font-weight: 700; color: #1f2430; }
  .scale-tip { text-align: center; color: #8b93a3; font-size: 13px; margin: 26px 0 16px; }
  .scale {
    display: flex; justify-content: space-between; align-items: center;
    padding: 0 2px; position: relative;
  }
  .scale-item {
    display: flex; flex-direction: column; align-items: center;
    cursor: pointer; width: 58px; user-select: none;
  }
  .circle {
    border-radius: 50%; border-style: solid; background: #fff;
    transition: all .15s ease; display: flex; align-items: center;
    justify-content: center; font-size: 12px; font-weight: 700;
    color: transparent;
  }
  .scale-item[data-v="1"] .circle { width: 58px; height: 58px; border-width: 3px; border-color: #0ea5e9; }
  .scale-item[data-v="2"] .circle { width: 46px; height: 46px; border-width: 3px; border-color: #38bdf8; }
  .scale-item[data-v="3"] .circle { width: 36px; height: 36px; border-width: 3px; border-color: #9ca3af; }
  .scale-item[data-v="4"] .circle { width: 46px; height: 46px; border-width: 3px; border-color: #a78bfa; }
  .scale-item[data-v="5"] .circle { width: 58px; height: 58px; border-width: 3px; border-color: #7c3aed; }

  .scale-item[data-v="1"].selected .circle { background: #0ea5e9; border-color: #0284c7; box-shadow: 0 0 0 5px rgba(14,165,233,.16); }
  .scale-item[data-v="2"].selected .circle { background: #38bdf8; border-color: #0ea5e9; box-shadow: 0 0 0 5px rgba(56,189,248,.16); }
  .scale-item[data-v="3"].selected .circle { background: #9ca3af; border-color: #6b7280; box-shadow: 0 0 0 5px rgba(156,163,175,.2); }
  .scale-item[data-v="4"].selected .circle { background: #a78bfa; border-color: #7c3aed; box-shadow: 0 0 0 5px rgba(167,139,250,.18); }
  .scale-item[data-v="5"].selected .circle { background: #7c3aed; border-color: #6d28d9; box-shadow: 0 0 0 5px rgba(124,58,237,.18); }

  .scale-item .lab { font-size: 12px; color: #9aa1b1; margin-top: 8px; white-space: nowrap; }
  .scale-item.selected .lab { font-weight: 700; }
  .scale-item[data-v="1"].selected .lab,
  .scale-item[data-v="2"].selected .lab { color: #0284c7; }
  .scale-item[data-v="3"].selected .lab { color: #4b5563; }
  .scale-item[data-v="4"].selected .lab,
  .scale-item[data-v="5"].selected .lab { color: #6d28d9; }

  .scale-ends {
    display: flex; justify-content: space-between;
    margin-top: 6px; font-size: 12px; font-weight: 700;
  }
  .scale-ends .a { color: #0ea5e9; }
  .scale-ends .b { color: #7c3aed; }

  .quick-tip {
    margin-top: 26px; background: #f8fafc; border-radius: 12px;
    padding: 12px 14px; font-size: 12px; color: #7b8496; line-height: 1.7;
  }

  .bottom-bar {
    position: fixed; left: 0; right: 0; bottom: 0;
    max-width: 560px; margin: 0 auto;
    background: rgba(255,255,255,.97);
    border-top: 1px solid #eef0f5;
    padding: 10px 14px;
    display: flex; align-items: center; gap: 10px;
    z-index: 30; backdrop-filter: blur(8px);
  }
  .btn {
    border: 0; border-radius: 10px; padding: 12px 16px;
    font-size: 15px; font-weight: 700; cursor: pointer; transition: .15s;
  }
  .btn:disabled { opacity: .4; cursor: not-allowed; }
  .btn-prev { background: #eef2ff; color: #3730a3; flex: 0 0 104px; }
  .btn-next { background: #0ea5e9; color: #fff; flex: 1; }
  .btn-submit { background: linear-gradient(90deg, #0ea5e9, #7c3aed); color: #fff; flex: 1; }
  .btn-light { background: #f1f5f9; color: #334155; }
  .btn-primary { background: linear-gradient(90deg, #0ea5e9, #7c3aed); color: #fff; }
  .btn-green { background: #16a34a; color: #fff; }
  .bottom-hint {
    flex: 1; text-align: center; font-size: 12px; color: #94a3b8;
  }

  .result { display: none; padding: 20px 16px 26px; }
  .result-show { display: block; }
  .result h2 {
    text-align: center; margin: 0 0 4px; font-size: 16px;
    color: #6b7280; font-weight: 600;
  }
  .mascot-stage {
    display: flex; justify-content: center; align-items: center;
    margin: 6px 0 0;
  }
  .mascot-stage svg { width: 190px; height: 208px; display: block; }
  .type-big {
    text-align: center; font-size: 46px; font-weight: 800; letter-spacing: 2px;
    background: linear-gradient(90deg, #0284c7, #7c3aed);
    -webkit-background-clip: text; background-clip: text; color: transparent;
    margin: 0 0 2px; line-height: 1.2;
  }
  .type-name { text-align: center; font-size: 18px; font-weight: 700; color: #1f2937; margin-bottom: 4px; }
  .result-note { text-align: center; font-size: 12px; color: #94a3b8; margin-bottom: 16px; }
  .dim-card {
    border: 1px solid #edf0f5; border-radius: 14px;
    padding: 14px 14px 12px; margin-bottom: 12px; background: #fff;
  }
  .dim-head {
    display: flex; justify-content: space-between; align-items: center;
    margin-bottom: 8px; font-size: 14px; font-weight: 700; color: #273142;
  }
  .dim-strength {
    font-size: 11px; font-weight: 600; padding: 2px 8px;
    border-radius: 99px; background: #f1f5f9; color: #475569;
  }
  .dim-bar {
    height: 12px; border-radius: 99px; overflow: hidden;
    background: #eef2f7; display: flex;
  }
  .dim-pos { background: #0ea5e9; height: 100%; }
  .dim-neg { background: #8b5cf6; height: 100%; }
  .dim-pct {
    display: flex; justify-content: space-between;
    font-size: 12px; color: #64748b; margin-top: 6px;
  }
  .profile-box {
    background: #f8fafc; border-radius: 14px; padding: 16px 15px;
    margin-top: 16px; font-size: 14px; color: #334155;
  }
  .profile-box h3 { margin: 0 0 10px; font-size: 15px; color: #1e293b; }
  .profile-box p { margin: 0 0 10px; }
  .profile-box p:last-child { margin-bottom: 0; }
  .profile-box .k { font-weight: 700; color: #0f172a; }

  .share-card {
    margin-top: 16px;
    border: 1px solid #e0e7ff;
    background: linear-gradient(180deg, #f8faff, #ffffff);
    border-radius: 16px;
    padding: 15px 14px;
  }
  .share-card h3 {
    margin: 0 0 8px; font-size: 15px; color: #1e293b;
    display: flex; align-items: center; gap: 6px;
  }
  .share-card .desc {
    font-size: 12px; color: #64748b; margin-bottom: 10px;
    line-height: 1.7;
  }
  .nick-row { display: flex; gap: 8px; margin-bottom: 10px; }
  .nick-row input {
    flex: 1; min-width: 0; border: 1px solid #dbe1ea;
    border-radius: 10px; padding: 10px 12px; font-size: 14px;
    outline: none; background: #fff;
  }
  .nick-row input:focus { border-color: #818cf8; box-shadow: 0 0 0 3px rgba(99,102,241,.12); }
  .share-actions {
    display: grid; grid-template-columns: 1fr 1fr; gap: 8px;
  }
  .share-actions .btn {
    padding: 10px 8px; font-size: 13px; border-radius: 10px;
  }
  .share-actions .full { grid-column: 1 / -1; }
  .share-hint {
    margin-top: 8px; font-size: 11px; color: #94a3b8; line-height: 1.6;
  }

  .duo-section {
    margin-top: 16px;
    border: 1px solid #bbf7d0;
    background: #f0fdf4;
    border-radius: 16px;
    padding: 15px 13px;
  }
  .duo-section h3 { margin: 0 0 10px; font-size: 15px; color: #166534; }
  .duo-pair {
    display: flex; align-items: center; justify-content: center; gap: 8px;
  }
  .duo-person { text-align: center; width: 42%; }
  .duo-person svg { width: 118px; height: 128px; display: block; margin: 0 auto; }
  .duo-type { font-size: 22px; font-weight: 800; color: #1e293b; line-height: 1.2; }
  .duo-name { font-size: 12px; color: #475569; margin-top: 2px; }
  .duo-vs {
    font-size: 16px; font-weight: 800; color: #16a34a;
    background: #dcfce7; border-radius: 99px; padding: 6px 9px;
  }
  .duo-score {
    text-align: center; margin: 10px 0 6px;
    font-size: 22px; font-weight: 800; color: #15803d;
  }
  .duo-tag {
    text-align: center; font-size: 13px; font-weight: 700; color: #166534;
    margin-bottom: 8px;
  }
  .duo-advice {
    background: #fff; border-radius: 12px; padding: 12px;
    font-size: 13px; color: #334155; line-height: 1.7;
    border: 1px solid #dcfce7;
  }
  .duo-manual {
    display: flex; gap: 8px; margin-top: 10px;
  }
  .duo-manual input {
    flex: 1; min-width: 0; border: 1px solid #bbf7d0;
    border-radius: 10px; padding: 10px; font-size: 15px;
    text-transform: uppercase; outline: none;
  }

  .result-actions { display: flex; gap: 10px; margin-top: 18px; flex-wrap: wrap; }
  .result-actions .btn { flex: 1; min-width: 120px; }
  .footer-note {
    padding: 0 18px 20px; font-size: 11px; color: #a0a7b5;
    text-align: center; line-height: 1.7;
  }

  .modal-mask {
    position: fixed; inset: 0; z-index: 90;
    background: rgba(15, 23, 42, .58);
    display: none; align-items: center; justify-content: center;
    padding: 16px;
  }
  .modal-mask.show { display: flex; }
  .modal-box {
    width: 100%; max-width: 430px; max-height: 90vh; overflow: auto;
    background: #fff; border-radius: 18px; padding: 16px;
    box-shadow: 0 20px 60px rgba(0,0,0,.25);
  }
  .modal-box h3 { margin: 0 0 8px; font-size: 17px; color: #1e293b; }
  .modal-box .preview {
    width: 100%; border-radius: 12px; border: 1px solid #e5e7eb;
    display: block; margin: 10px 0;
  }
  .modal-actions { display: flex; gap: 8px; flex-wrap: wrap; }
  .modal-actions .btn { flex: 1; min-width: 100px; font-size: 14px; }
  .toast {
    position: fixed; left: 50%; bottom: 90px;
    transform: translateX(-50%) translateY(20px);
    background: rgba(17, 24, 39, .92); color: #fff;
    padding: 10px 16px; border-radius: 99px;
    font-size: 13px; font-weight: 600;
    opacity: 0; pointer-events: none;
    transition: .25s; z-index: 120; white-space: nowrap;
    max-width: 90vw; overflow: hidden; text-overflow: ellipsis;
  }
  .toast.show { opacity: 1; transform: translateX(-50%) translateY(0); }
</style>
</head>
<body>
<div class="app">
  <div class="topbar">
    <h1>MBTI人格测试200题专业完整版</h1>
    <div class="sub">你是I人还是E人呢，具体且实用的性格分析即将呈现</div>
    <div class="free-tag">完全免费 · 无解锁 · 自动保存 · 可分享双人对比</div>
  </div>

  <div class="friend-banner" id="friendBanner">
    <div class="row">
      <div class="mini" id="friendMini"></div>
      <div>
        <div><b id="friendName">朋友</b> 分享了 TA 的测试结果：<b id="friendType">？？？？</b></div>
        <div id="friendTypeName" style="font-size:12px;color:#5b21b6;"></div>
      </div>
    </div>
    <div class="tiny-actions">
      <button class="tiny-btn" id="bannerStartBtn">我也要测，测完和TA对比</button>
      <button class="tiny-btn light" id="bannerViewBtn">先看TA的小人</button>
    </div>
  </div>

  <div class="steps">
    <div class="step active">
      <div class="num">第1步</div>
      <div class="icon">🧪</div>
      <div class="txt">完成测试</div>
    </div>
    <div class="step">
      <div class="num" style="color:#16a34a">第2步</div>
      <div class="icon">📊</div>
      <div class="txt">免费看结果</div>
    </div>
    <div class="step">
      <div class="num" style="color:#7c3aed">第3步</div>
      <div class="icon">🤝</div>
      <div class="txt">分享一起玩</div>
    </div>
  </div>

  <div id="quizView">
    <div class="progress-wrap">
      <div class="progress-info">
        <span id="progressLeft">第 1 / 200 题</span>
        <span id="progressRight">已答 0 / 200</span>
      </div>
      <div class="bar-bg"><div class="bar-fill" id="barFill"></div></div>
    </div>

    <div class="quiz-area">
      <div class="q-title" id="qTitle"></div>
      <div class="option-row"><span class="tag">A：</span><span id="optA"></span></div>
      <div class="option-row"><span class="tag">B：</span><span id="optB"></span></div>

      <div class="scale-tip">选择倾向程度（点选后自动进入下一题）</div>
      <div class="scale" id="scale">
        <div class="scale-item" data-v="1">
          <div class="circle"></div>
          <div class="lab">● 选A</div>
        </div>
        <div class="scale-item" data-v="2">
          <div class="circle"></div>
          <div class="lab">倾向A</div>
        </div>
        <div class="scale-item" data-v="3">
          <div class="circle"></div>
          <div class="lab">中立</div>
        </div>
        <div class="scale-item" data-v="4">
          <div class="circle"></div>
          <div class="lab">倾向B</div>
        </div>
        <div class="scale-item" data-v="5">
          <div class="circle"></div>
          <div class="lab">选B ●</div>
        </div>
      </div>
      <div class="scale-ends">
        <span class="a">越靠左越符合A</span>
        <span class="b">越靠右越符合B</span>
      </div>

      <div class="quick-tip">
        作答提示：点选任意圆圈后会自动进入下一题；点错了可用底部「上一题」返回反悔。  
        返回后：直接改选新选项会自动前进；不想改可点「下一题」保留原选项。  
        自动保存：同一浏览器、同一网址打开会自动恢复上次进度或结果。
      </div>
    </div>
  </div>

  <div class="result" id="resultView"></div>

  <div class="bottom-bar" id="bottomBar">
    <button class="btn btn-prev" id="prevBtn">上一题</button>
    <button class="btn btn-next" id="nextBtn" style="display:none;">下一题</button>
    <div class="bottom-hint" id="bottomHint">点选后自动下一题</div>
  </div>

  <div class="footer-note" id="footerNote">
    说明：本测试为基于MBTI四维偏好框架编写的自评工具，不是官方MBTI认证量表；结果、合拍度与小人形象仅供自我探索和娱乐参考，不用于医学诊断、招聘筛选或给人贴死标签。
  </div>
</div>

<div class="modal-mask" id="posterModal">
  <div class="modal-box">
    <h3 id="posterTitle">结果海报</h3>
    <div style="font-size:12px;color:#64748b;">长按图片可保存到相册，或点下方按钮下载。</div>
    <img class="preview" id="posterPreview" alt="结果海报">
    <div class="modal-actions">
      <a class="btn btn-primary" id="posterDownload" download="MBTI结果海报.png" style="text-decoration:none;text-align:center;">下载海报</a>
      <button class="btn btn-light" id="posterClose">关闭</button>
    </div>
  </div>
</div>

<div class="toast" id="toast"></div>

<script>
const DIM_DATA = {
  EI: {
    pos: "E", neg: "I",
    label: "能量来源：外向 E / 内向 I",
    items: [
      ["连续参加多场社交活动后，你通常：", "仍觉得兴奋，想继续交流", "需要独处一段时间来恢复精力", "pos"],
      ["在团队头脑风暴时，你的想法通常在什么时候成型？", "独处静思后更清晰", "与人互动讨论中更容易冒出来", "neg"],
      ["面对新项目启动，你更倾向于：", "立即召集相关人员讨论碰撞", "先独自梳理思路再沟通", "pos"],
      ["周五下班后接到临时聚会邀请，你的第一反应更接近：", "先看自己是否想安静休息", "有机会认识新朋友或放松很期待", "neg"],
      ["在陌生环境里，你通常：", "主动向周围人介绍自己并开启话题", "先观察气氛，等合适时机再开口", "pos"],
      ["工作中遇到卡点，你更自然的反应是：", "自己先查资料、梳理逻辑，实在不行再问", "直接找同事或同行边聊边理清", "neg"],
      ["你更喜欢哪种会议或讨论方式？", "多人自由发言、观点碰撞", "提前给材料、安静独立表达", "pos"],
      ["长时间宅在家后，你会：", "觉得自在，不太需要额外社交", "开始想约人出去走走聊聊", "neg"],
      ["参加培训或学习时，你更享受：", "分组讨论和上台演练", "独立完成练习和深度阅读", "pos"],
      ["电话响起时，你通常：", "先看是谁，必要再接", "随手接起，聊几句也无妨", "neg"],
      ["遇到有趣的新鲜事，你的第一反应是：", "马上分享给身边的人或发到群里", "先自己消化，再决定是否告诉少数人", "pos"],
      ["在聚会中，你更常见的位置是：", "安静听别人聊，偶尔插话", "话题中心之一，带动气氛", "neg"],
      ["需要认识重要人物时，你倾向于：", "主动上前寒暄、建立联系", "通过熟人介绍或等合适机会", "pos"],
      ["独自工作一整天后，你的感觉通常是：", "充实平静，不想再社交", "有点闷，想找人聊聊天", "neg"],
      ["你的朋友圈或社交账号通常：", "更新较勤，乐于展示生活和观点", "很少更新，更多是浏览", "pos"],
      ["在电梯或排队遇到熟人，你更倾向：", "点头微笑，保持安静", "自然聊几句近况", "neg"],
      ["压力很大时，你更需要：", "有人陪伴或倾诉", "独处空间自己消化", "pos"],
      ["小组作业中，你通常：", "承担独立模块，少开会多做事", "主动协调沟通，推动讨论", "neg"],
      ["去一个新城市旅行，你更愿意：", "约上伙伴一起热闹探索", "独自或极少数人慢游", "pos"],
      ["别人评价你时，更可能说：", "安静、有深度、不轻易外露", "热情、健谈、容易破冰", "neg"],
      ["突然空出一个周末，你更想：", "约朋友吃饭、看展或参加活动", "留给自己看书、运动或休息", "pos"],
      ["在群聊里，你通常是：", "潜水看消息，很少主动发言", "积极参与，甚至发起话题", "neg"],
      ["面对陌生人较多的酒会或交流会，你会：", "觉得有机会拓展圈子，较放松", "觉得耗能，想找角落或熟人待着", "pos"],
      ["做重要决定前，你更倾向于：", "独自反复权衡，不急着说出去", "找几个人聊聊，在交流中理清", "neg"],
      ["你更喜欢的休息方式是：", "和喜欢的人一起聊天散步", "一个人听音乐、阅读或发呆", "pos"],
      ["新加入一个社群或公司，你通常：", "先观察规则和人际氛围", "很快主动融入并认识人", "neg"],
      ["讲述自己的经历时，你更习惯：", "口头表达，边说边补充", "写成文字或先整理好再说", "pos"],
      ["连续几天没有和人深入交流，你会：", "感觉挺好，不觉得缺什么", "有些空落，想找人聊聊", "neg"],
      ["在课堂或会议上被提问，你通常：", "愿意直接回应，参与互动", "更愿意私下整理好再提交", "pos"],
      ["你更偏好哪种工作环境？", "安静独立、可深度专注", "开放互动、随时能交流", "neg"],
      ["认识新朋友对你来说：", "通常是一件兴奋、有能量的事", "需要一定心理准备和消耗", "pos"],
      ["面对冲突或误会，你更可能：", "先自己冷静想清楚再沟通", "直接找对方当面聊开", "neg"],
      ["团队完成阶段目标后，你更享受：", "一起庆祝、热闹聚一聚", "安静收尾，自己复盘", "pos"],
      ["你更常被哪种状态吸引？", "独处的自由与沉浸感", "人群中的碰撞与新鲜感", "neg"],
      ["需要公开表达观点时，你通常：", "越说越顺，享受现场反馈", "更希望提前写好稿子", "pos"],
      ["周末安排更接近：", "看当天心情，可能宅一整天", "提前约好至少一项社交活动", "neg"],
      ["与同事或同学熟悉起来的速度：", "通常较快，主动打招呼聊天", "较慢，需要时间观察", "pos"],
      ["你更喜欢的沟通方式是：", "文字消息，方便思考和留白", "电话或当面，互动更直接", "neg"],
      ["在聚会结束后，你通常：", "觉得意犹未尽，还想续摊", "松一口气，终于可以独处", "pos"],
      ["遇到需要求助的事情，你首先：", "自己尝试解决，尽量不麻烦别人", "直接开口问身边人", "neg"],
      ["你更容易被哪种活动吸引？", "多人协作、气氛热烈的团队活动", "小范围或独立完成的深度项目", "pos"],
      ["在陌生群里发言前，你通常：", "反复斟酌，可能最后不发", "想到就说，不太纠结", "neg"],
      ["你觉得自己的能量更多来自：", "与人连接、外部刺激和行动", "独处反思、内在整理", "pos"],
      ["朋友聚会中，如果冷场了，你通常：", "顺其自然，等别人打破沉默", "主动找话题或活跃气氛", "neg"],
      ["你更愿意参加：", "大型讲座、社交局、行业峰会", "一对一深聊或小型兴趣小组", "pos"],
      ["工作一整天后，你更想：", "安静回家，不被打扰", "约人吃个饭放松一下", "neg"],
      ["你通常更容易记住：", "一起经历过热闹场景的人", "独自阅读或思考的内容", "pos"],
      ["被临时拉去参加不熟悉的聚会，你会：", "略感抗拒，能推就推", "觉得可以看看，去了再说", "neg"],
      ["总体而言，你更认同：", "在外向互动中，我更容易获得灵感和能量", "在安静独处中，我更容易恢复和思考", "pos"],
      ["当需要长期投入一项研究或创作时，你更偏好：", "关闭干扰，独自沉浸推进", "定期与人讨论，借外部反馈推进", "neg"]
    ]
  },
  SN: {
    pos: "S", neg: "N",
    label: "信息获取：实感 S / 直觉 N",
    items: [
      ["学习一套新流程时，你更倾向先：", "按步骤完整演练具体操作", "理解底层原理和整体框架", "pos"],
      ["听别人介绍方案时，你更容易抓住：", "具体数据、事实和可执行细节", "核心概念、隐含假设和未来可能", "neg"],
      ["面对复杂问题，你通常先：", "找是否有成熟经验和可参考案例", "尝试建立新模型或抽象解释", "pos"],
      ["描述一次旅行，你更擅长：", "还原路线、见闻和具体细节", "提炼氛围、感受和联想意义", "neg"],
      ["你更信任哪种信息？", "亲眼所见、可验证的事实", "综合线索后形成的直觉判断", "pos"],
      ["规划新产品或新项目时，你更看重：", "现有功能如何稳定落地", "未来可能出现的创新场景", "neg"],
      ["阅读专业材料时，你通常：", "记定义、步骤、数据和案例", "先抓框架、观点和作者意图", "pos"],
      ["面对模糊任务说明，你会：", "先要求明确标准、时间和交付形式", "先揣摩方向，边做边校准", "neg"],
      ["你更喜欢的表达方式是：", "具体、清楚、有例子", "凝练、有类比、留想象空间", "pos"],
      ["在日常工作中，你更常关注：", "今天要完成的具体事项", "未来半年可能的趋势和变化", "neg"],
      ["看一幅画或一部电影，你首先注意：", "画面内容、情节细节和写实程度", "隐喻、主题和象征意义", "pos"],
      ["你更享受哪类问题？", "有明确答案和标准解法", "开放、需要多角度联想", "neg"],
      ["做计划时，你更习惯：", "列具体清单和时间节点", "先画大方向和可能性地图", "pos"],
      ["面对新工具，你通常：", "先摸清每个功能怎么用", "先想它还能拓展什么用途", "neg"],
      ["你更常被评价为：", "务实、细致、靠谱", "有想法、有洞察、有创意", "pos"],
      ["与人沟通时，你更关注：", "对方说了什么事实和需求", "对方话语背后的意图和潜台词", "neg"],
      ["记忆路线或环境时，你更依赖：", "地标、店铺、具体标志物", "方向感、整体空间关系", "pos"],
      ["面对规则，你通常：", "先按既有规则理解并执行", "先看规则背后的逻辑，必要时变通", "neg"],
      ["你更喜欢的老师或领导是：", "讲清步骤、给明确示范", "启发思考、给宏观视野", "pos"],
      ["你更常想的问题是：", "这件事具体怎么做", "这件事为什么存在、还能变成什么", "neg"],
      ["做决策时，你更倾向依据：", "过往经验和现实数据", "趋势判断和直觉推演", "pos"],
      ["整理资料时，你更习惯：", "分类、标注、保存原始细节", "提炼框架、寻找关联和规律", "neg"],
      ["你更关注产品的：", "做工、参数、耐用性和实际体验", "理念、设计语言和未来潜力", "pos"],
      ["听讲座时，你更能记住：", "案例、数据、操作技巧", "核心观点、思想启发", "neg"],
      ["面对突发实际问题，你通常：", "先按最稳妥的已知方法处理", "先想有没有非常规解法", "pos"],
      ["你更愿意研究：", "一个具体领域的深度细节", "多个领域之间的交叉联系", "neg"],
      ["描述一个人时，你更常说：", "他做过什么、有什么具体特点", "他给人什么感觉、像什么类型", "pos"],
      ["对于未来，你更常：", "根据现在安排下一步", "先构想理想图景再倒推", "neg"],
      ["你更擅长：", "执行、核对、落地", "构思、创新、破局", "pos"],
      ["读说明或合同时，你通常：", "逐条看具体条款和细节", "先看整体结构和关键意图", "neg"],
      ["你更喜欢哪种任务？", "目标清晰、标准明确", "方向开放、允许探索", "pos"],
      ["朋友向你描述事情，你更容易问：", "具体发生了什么？", "这背后说明了什么？", "neg"],
      ["你更相信哪种进步？", "一步步把基础做扎实", "抓住关键机会实现跃迁", "pos"],
      ["在团队里，你常扮演：", "落实细节、保证质量的人", "提出新方向、打破惯性的人", "neg"],
      ["你更偏好的内容是：", "真实案例、实操指南", "理论模型、思想实验", "pos"],
      ["面对不熟悉的事物，你首先：", "找相似经验来类比", "猜测它可能带来什么新变化", "neg"],
      ["你的时间感更接近：", "关注当下正在发生的事", "经常想到未来几步之后", "pos"],
      ["在会议中，你更常提出：", "具体执行细节和风险点", "整体思路和长期价值", "neg"],
      ["你更容易注意到：", "现场不一致的细节和错误", "不同信息之间隐藏的联系", "pos"],
      ["如果两个方案都可行，你更可能选：", "已验证、风险低的", "新颖、潜力大的", "neg"],
      ["你更习惯用哪种方式记忆？", "反复练习、形成熟练步骤", "理解逻辑、建立概念网络", "pos"],
      ["当别人说这很有意义，你更想追问：", "具体体现在哪、怎么验证", "它能延伸到什么更大的图景", "neg"],
      ["你更看重工作的：", "稳定性、可预期、实际产出", "创新性、想象空间、长期影响", "pos"],
      ["看到一件新事物，你的第一反应是：", "它是什么、怎么运作", "它意味着什么、还能衍生什么", "neg"],
      ["你更常见的思维方式是：", "由具体到一般，重证据", "由概念到概念，重联想", "pos"],
      ["你更喜欢的旅行方式是：", "查清路线、景点和实用信息", "留白探索、感受当地气质", "neg"],
      ["面对争论，你更常用：", "举事实、摆数据、讲具体例子", "打比方、讲逻辑、谈宏观原理", "pos"],
      ["你更愿意把时间花在：", "把眼前事情做到位", "探索还没成形的新可能", "neg"],
      ["总体而言，你更依赖：", "感官经验与具体信息", "直觉联想与抽象模式", "pos"],
      ["当你评价一个创意时，首先看：", "它是否可落地、有具体路径", "它是否有突破性、能打开新空间", "neg"]
    ]
  },
  TF: {
    pos: "T", neg: "F",
    label: "决策方式：思考 T / 情感 F",
    items: [
      ["伙伴提交了不合格方案，你会先：", "指出具体问题和标准差距", "考虑对方投入，委婉表达", "pos"],
      ["处理团队冲突时，你更优先：", "厘清事实、责任和规则", "修复关系、照顾各方情绪", "neg"],
      ["做重要决定时，你更依赖：", "逻辑分析和利弊权衡", "内心价值观和对他人的影响", "pos"],
      ["朋友向你抱怨工作，你第一反应是：", "帮他分析问题出在哪", "先表达理解并陪他消化情绪", "neg"],
      ["评价制度是否合理，你首先看：", "是否清晰、公平、可执行", "是否有人情味、照顾特殊处境", "pos"],
      ["在争论中，你更在意：", "谁的观点更经得起推敲", "争论会不会伤害彼此关系", "neg"],
      ["面对不遵守规则的人，你倾向于：", "按规则处理，不轻易开例外", "先了解特殊情况，再决定是否通融", "pos"],
      ["给负面反馈时，你更自然的方式是：", "直接具体，对事不对人", "先肯定，再选择对方能接受的措辞", "neg"],
      ["你更讨厌哪种行为？", "不讲逻辑、双重标准", "冷漠刻薄、不顾他人感受", "pos"],
      ["团队做取舍时，你更担心：", "决策不理性、效率低", "有人被牺牲、关系受损", "neg"],
      ["面对求助，你通常先：", "判断问题本身该怎么解决", "关注对方此刻需要什么支持", "pos"],
      ["你更愿意被评价为：", "客观、公正、有原则", "温暖、体贴、好相处", "neg"],
      ["管理者最重要的能力是：", "判断准确、赏罚分明", "凝聚人心、关怀成员", "pos"],
      ["看到不公平事件，你首先：", "分析责任和制度漏洞", "对被伤害者产生强烈共情", "neg"],
      ["你更擅长：", "发现逻辑漏洞、优化流程", "察觉情绪变化、协调关系", "pos"],
      ["做选择时，你更怕：", "因情绪化而判断失误", "因太理性而伤害感情", "neg"],
      ["讨论方案时，你常先：", "挑出风险和漏洞", "发现亮点和可行性", "pos"],
      ["别人向你倾诉时，你更常：", "很快进入解决模式", "先确认对方情绪被理解", "neg"],
      ["你对公平的理解更接近：", "同一标准一视同仁", "根据处境差别对待", "pos"],
      ["面对亲密关系中的分歧，你更看重：", "把问题说清楚、达成共识", "先维护情感连接", "neg"],
      ["评价一个人时，你更先看：", "能力和做事是否靠谱", "人品和是否善良体贴", "pos"],
      ["在会议上，你更可能：", "直接指出数据或逻辑问题", "先照顾发言者面子再补充", "neg"],
      ["你更习惯的沟通是：", "简洁、准确、直奔主题", "温和、有铺垫、顾及感受", "pos"],
      ["当规则与个体需求冲突，你倾向于：", "规则优先，确保秩序", "特殊情况优先，体现人性化", "neg"],
      ["你更容易被什么说服？", "严密的证据和推理", "真诚的态度和动人故事", "pos"],
      ["面对失败，你更常：", "复盘原因、调整方法", "安慰自己和他人、修复状态", "neg"],
      ["在资源分配中，你更看重：", "投入产出和效率", "公平感和对弱者的照顾", "pos"],
      ["你更不喜欢被人说：", "太冷血、不近人情", "太感性、原则不清", "neg"],
      ["做计划时，你更先考虑：", "可行性、成本和风险", "对相关人的影响和接受度", "pos"],
      ["面对陌生人的不幸，你通常：", "理性判断是否值得帮助以及怎么帮", "本能地产生同情和想帮忙", "neg"],
      ["你更喜欢的团队文化是：", "直接坦诚、结果导向", "互相支持、氛围融洽", "pos"],
      ["发生失误时，你更先：", "追查流程和原因", "安抚当事人情绪", "neg"],
      ["你更相信：", "好的制度比好的人更可靠", "好的关系比冷冰冰的制度更重要", "pos"],
      ["表达不同意见时，你更常：", "明确说出反对理由", "尽量委婉或私下沟通", "neg"],
      ["你更常因为什么生气？", "愚蠢、低效、不守规则", "自私、冷漠、伤害他人", "pos"],
      ["在谈判中，你更关注：", "条件、利益和底线", "关系、信任和长期感受", "neg"],
      ["你更愿意承担：", "得罪人但正确的决定", "妥协一点但大家都能接受的方案", "pos"],
      ["朋友做了你不认同的事，你通常：", "直接指出问题", "尊重其选择，只在必要时提醒", "neg"],
      ["你更擅长评估：", "方案是否严密可行", "方案是否让人舒服可接受", "pos"],
      ["面对压力决策，你更依赖：", "冷静抽离、按标准判断", "价值排序、问内心是否安心", "neg"],
      ["你更认同：", "对事不对人", "做事先做人", "pos"],
      ["看新闻事件时，你首先关注：", "事实链条和责任归属", "当事人的处境和情感", "neg"],
      ["你更希望领导：", "标准明确、反馈直接", "理解下属、鼓励支持", "pos"],
      ["当别人和你意见不同，你更先：", "判断谁更有道理", "理解他为什么这么想", "neg"],
      ["你更看重决策的：", "一致性和可复制性", "关怀性和具体情境", "pos"],
      ["面对告别或分离，你更常：", "理性接受，继续前行", "情绪波动，需要时间消化", "neg"],
      ["在原则和人情之间，你通常：", "先守原则，再谈人情", "先顾人情，再找原则空间", "pos"],
      ["你更愿意被人依赖为：", "解决问题的人", "倾听和陪伴的人", "neg"],
      ["总体而言，你做判断时更依赖：", "逻辑、原则与客观标准", "价值、共情与关系和谐", "pos"],
      ["如果必须二选一，你更愿保护：", "真相和规则的严肃性", "人的尊严和情感连接", "neg"]
    ]
  },
  JP: {
    pos: "J", neg: "P",
    label: "生活节奏：判断 J / 知觉 P",
    items: [
      ["接到新任务时，你通常：", "先列计划、排节点", "先动手，边做边调整", "pos"],
      ["出门旅行前，你更倾向：", "提前订好交通住宿并排行程", "只定大方向，保留随机探索", "neg"],
      ["面对多个选项，你通常：", "尽快拍板，减少不确定性", "尽量保留选择，等更多信息", "pos"],
      ["你的桌面或文件通常：", "分类清晰、各有固定位置", "随手放，常用物品在手边", "neg"],
      ["计划被临时改变时，你通常：", "不太舒服，想重新掌控节奏", "很快适应，甚至觉得有新意", "pos"],
      ["临近截止日期，你的状态通常是：", "提前完成，留时间检查", "靠最后期限压力冲刺", "neg"],
      ["做事情时，你更喜欢：", "先明确目标和完成标准", "先探索过程，边做边发现", "pos"],
      ["你更讨厌哪种状态？", "混乱无序、没有安排", "一成不变、被计划绑死", "neg"],
      ["面对长期项目，你通常：", "分阶段设里程碑并跟踪", "保持大方向，根据情况灵活推进", "pos"],
      ["你的日常节奏更接近：", "固定规律，按计划走", "看心情和状态变化", "neg"],
      ["购物前，你通常：", "列好清单再买", "边逛边决定", "pos"],
      ["面对未完成事项，你更容易：", "心里一直惦记，想尽快清掉", "先放着，等有感觉再做", "neg"],
      ["你更享受哪种感觉？", "一切安排妥当、有序推进", "随时可变、自由探索", "pos"],
      ["如果有空档时间，你通常：", "提前安排学习或任务", "随性决定做什么", "neg"],
      ["团队合作中，你更偏好：", "明确分工、时间表清晰", "灵活补位、边做边调整", "pos"],
      ["对于规则和流程，你通常：", "按既定流程执行，保证稳定", "看情况绕过或优化", "neg"],
      ["做决定时，你更怕：", "拖延不决、错过时机", "过早决定、失去更好可能", "pos"],
      ["你更习惯的表达是：", "事情定下来再告诉别人", "先说出来，边聊边改", "neg"],
      ["面对复杂任务，你会先：", "拆解步骤、安排优先级", "先做眼前最想做的部分", "pos"],
      ["你的假期通常：", "提前规划好每天做什么", "当天醒来再决定", "neg"],
      ["你更喜欢的会议风格是：", "议程明确、按时结束", "自由讨论、允许发散", "pos"],
      ["做项目时，你更享受：", "收尾交付的确定感", "开头探索的新鲜感", "neg"],
      ["你更认同：", "先完成，再完美", "边做边改，不必急着定稿", "pos"],
      ["面对临时邀约，你通常：", "看是否打乱原计划再决定", "有兴趣就加入", "neg"],
      ["你更习惯把目标：", "写下来并设定截止时间", "记在脑子里，灵活追踪", "pos"],
      ["当多个机会同时出现，你通常：", "尽快比较并锁定一个", "先都留着，看看发展", "neg"],
      ["你更擅长：", "统筹安排、推进进度", "随机应变、处理突发", "pos"],
      ["对不确定性的态度，你更接近：", "不太喜欢，希望尽量降低", "觉得有趣，愿意保留开放", "neg"],
      ["学习新技能时，你通常：", "制定学习计划并打卡", "按兴趣跳跃，随性推进", "pos"],
      ["你更喜欢的居住或工作空间是：", "整齐、分区明确", "有弹性、可随时调整", "neg"],
      ["对于承诺，你通常：", "一旦答应就按计划兑现", "尽量保留调整空间", "pos"],
      ["你更常因为什么感到压力？", "事情悬而未决、没有结论", "被安排得太满、没有自由", "neg"],
      ["处理多项任务时，你通常：", "排好顺序，一项项推进", "同时开几个，随状态切换", "pos"],
      ["面对一个开放问题，你更愿意：", "尽快形成结论", "多停留一会，保留多种答案", "neg"],
      ["你更看重计划的：", "可执行性和时间节点", "弹性和应变空间", "pos"],
      ["朋友临时改约，你通常：", "有点不爽，但会重新安排", "觉得正常，正好做别的", "neg"],
      ["你更习惯：", "提前准备，避免临场慌乱", "临场发挥，靠应变解决", "pos"],
      ["你的手机备忘录或待办清单：", "经常更新，分类清楚", "很少用，想起来才记", "neg"],
      ["完成一项任务后，你通常：", "马上复盘并进入下一项", "先放松，等状态来了再说", "pos"],
      ["你更愿意：", "先锁定方向，再逐步优化", "先广泛尝试，再慢慢聚焦", "neg"],
      ["面对截止日期，你通常：", "倒排时间，提前完成", "临近再集中冲刺", "pos"],
      ["你更讨厌：", "临时变卦、反复无常", "死板僵化、没有变通", "neg"],
      ["在人际或工作中，你更喜欢：", "关系有边界、安排有预期", "关系随性、安排有弹性", "pos"],
      ["面对新选择，你通常：", "对比后尽快决定", "先体验再说，不急着定", "neg"],
      ["你更相信：", "好的计划能减少风险", "好的机会常来自计划外", "pos"],
      ["一天结束时，你更满足于：", "按计划完成了清单", "做了让自己投入的事", "neg"],
      ["你更习惯把物品或任务：", "归位、收尾、闭环", "先放一放，回头再说", "pos"],
      ["当计划被打断，你通常：", "需要一点时间调整", "顺势切换，不太受影响", "neg"],
      ["总体而言，你更喜欢：", "有计划、有结构、可预期的生活", "灵活、开放、随遇而安的生活", "pos"],
      ["如果二选一，你更愿：", "提前把路径规划清楚", "保留随时转弯的自由", "neg"]
    ]
  }
};

const QUESTIONS = [];
["EI", "SN", "TF", "JP"].forEach(dim => {
  DIM_DATA[dim].items.forEach(arr => {
    QUESTIONS.push({ dim, q: arr[0], a: arr[1], b: arr[2], aPole: arr[3] });
  });
});

const TYPE_PROFILES = {
  INTJ: { name: "战略建筑师", desc: "重系统与长期布局，偏好独立深度思考，擅长把复杂信息抽象成清晰路径。", edge: "理性、前瞻、标准高、执行力强", blind: "容易显得冷峻，对他人情绪需求回应偏慢", work: "战略规划、架构设计、研究分析、产品系统、长期项目管理", rel: "重视精神同频与边界感，需要直接而可信赖的沟通", grow: "刻意练习表达认可与情感反馈，别把高标准默认成所有人标准" },
  INTP: { name: "逻辑分析者", desc: "好奇心驱动，喜欢拆解原理和建立模型，对开放问题有持久探索欲。", edge: "抽象力强、客观、灵活、敢于质疑", blind: "容易停留在分析层，落地和收尾动力不足", work: "研发、算法、理论研究、咨询分析、系统设计、创意技术", rel: "需要思想空间，不喜欢被控制，适合能讨论问题而非情绪施压的人", grow: "给想法设截止时间，用小步验证代替无限推演" },
  ENTJ: { name: "果断指挥官", desc: "目标感强，擅长组织资源、快速决策并推动团队拿到结果。", edge: "决断、统筹、效率高、敢于承担", blind: "推进过快时容易忽视他人感受和节奏", work: "经营管理、项目总控、商业拓展、投资决策、组织变革", rel: "直接坦诚，重视共同成长，需要避免把关系也当成KPI", grow: "放慢判断，多问一句对方感受，授权时允许不同路径" },
  ENTP: { name: "创新辩论家", desc: "点子多、反应快，喜欢挑战既有框架，在碰撞中寻找新可能。", edge: "创意、机敏、说服力强、适应变化", blind: "兴趣转移快，执行和持续跟进可能不足", work: "创新业务、市场策略、产品策划、咨询、创业、内容表达", rel: "需要新鲜感和高质量交流，讨厌沉闷与重复控制", grow: "挑少而关键的方向深耕，给团队稳定预期" },
  INFJ: { name: "洞察提倡者", desc: "内敛但信念感强，善于洞察动机与长期意义，希望做有温度且正确的事。", edge: "洞察深、有原则、共情强、长线视角", blind: "容易理想化、过度内耗，对自己要求过高", work: "心理咨询、教育、内容策划、公益、人力资源、战略研究", rel: "渴望深度信任，重视价值观契合，容易先付出后压抑", grow: "降低救世式责任感，及时表达边界与真实需求" },
  INFP: { name: "价值理想者", desc: "以内在价值为坐标，敏感细腻，富有想象力，希望工作与生活有意义。", edge: "真诚、共情、创造力强、忠于价值", blind: "容易回避冲突，现实执行与自我推销偏弱", work: "写作设计、心理助人、教育、艺术创作、用户研究、公益文化", rel: "重情感真实和精神共鸣，受伤后倾向内向消化", grow: "把理想拆成可执行小步骤，练习直接表达不满和需求" },
  ENFJ: { name: "感染引导者", desc: "人际敏感度高，善于激励和整合团队，关注他人成长与共同愿景。", edge: "感染力强、组织沟通、共情与推动并重", blind: "容易过度照顾别人而透支自己，难以说不", work: "教育培训、团队管理、品牌公关、人力资源、社群运营", rel: "主动经营关系，重视反馈和被需要感，需防止情绪绑架", grow: "练习拒绝与自我照顾，允许关系里有适度冲突" },
  ENFP: { name: "热情探索者", desc: "对人和新可能充满兴趣，表达鲜活，擅长连接点子和激发氛围。", edge: "热情、创意、共情、适应快、鼓舞人", blind: "容易多线并行却难收口，受挫时情绪波动较大", work: "市场内容、产品创新、活动策划、培训、创业、品牌传播", rel: "需要情感浓度与自由度，讨厌被例行公事捆绑", grow: "建立稳定的收尾机制，重要决定别只凭当下情绪" },
  ISTJ: { name: "可靠执行者", desc: "重视事实、秩序和责任，做事稳扎稳打，承诺感强。", edge: "细致、可靠、守规则、执行稳定", blind: "面对突发和模糊变化时容易紧绷，不够灵活", work: "财务审计、运营管理、工程实施、法务合规、质量管控、行政体系", rel: "忠诚实际，用行动表达关心，但较少说情绪化的软话", grow: "给变化留缓冲，多表达认可而非只指出问题" },
  ISFJ: { name: "温暖守护者", desc: "体贴细心，记得他人需求，愿意在背后维持秩序与照顾氛围。", edge: "耐心、细致、负责、共情力强", blind: "容易委屈自己成全别人，对批评敏感", work: "医疗护理、教育行政、客户服务、人事财务、后勤保障、图书档案", rel: "照顾周到、重长期稳定，但需要防止默默积压不满", grow: "练习直接说不，把付出变成可见的沟通而非默默承担" },
  ESTJ: { name: "秩序管理者", desc: "务实果断，擅长建立规则、分配任务并确保事情按标准完成。", edge: "组织力强、负责、高效、结果导向", blind: "容易显得强势刻板，忽视个体差异与情绪", work: "运营管理、项目执行、生产制造、销售管理、行政法务、供应链", rel: "重承诺和实际问题解决，较少绕弯子", grow: "在坚持标准前先了解背景，多给他人参与感和认可" },
  ESFJ: { name: "人际协调者", desc: "热心周全，重视关系和谐与群体归属，擅长组织照顾与协作。", edge: "亲和、组织、会照顾人、执行细致", blind: "容易过度在意评价，回避冲突而积压情绪", work: "教育、客户关系、行政人事、社区服务、活动组织、医护支持", rel: "投入度高，需要被回应和肯定，讨厌冷淡与疏离", grow: "把自我需求放到台面上，练习处理分歧而不是一味圆场" },
  ISTP: { name: "冷静实践者", desc: "冷静务实，喜欢动手拆解问题，在真实情境中快速找到可行解法。", edge: "冷静、动手强、灵活、临场解决问题", blind: "不爱解释感受，长期规划和情感表达偏弱", work: "工程技术、运维排障、机械制造、数据分析、急救安防、户外实操", rel: "需要空间和实际相处，不喜欢过度情绪纠缠", grow: "重要关系中主动说明想法，给长期目标留一点规划" },
  ISFP: { name: "温和体验者", desc: "安静随和，审美和感受力强，重视当下真实体验与个人自由。", edge: "细腻、包容、审美好、实际动手与体验感强", blind: "容易回避冲突，长期目标和自我主张不够外显", work: "设计艺术、摄影、手作、医疗辅助、用户体验、自然与生活服务", rel: "温和重感受，需要尊重边界，不喜欢被强推节奏", grow: "练习提前表达底线，给兴趣建立可持续的结构" },
  ESTP: { name: "行动破局者", desc: "反应快、敢行动，擅长在变化和压力中抓机会、解决眼前问题。", edge: "行动力强、机敏、谈判应变、不怕挑战", blind: "容易追求即时刺激，长期耐心和风险预判不足", work: "销售拓展、市场公关、创业、应急管理、体育竞技、现场运营", rel: "直接有活力，喜欢一起做事，需要避免忽略细腻情绪", grow: "做决定前加一步长期后果检查，练习稳定承诺" },
  ESFP: { name: "热情体验者", desc: "开朗鲜活，感染力强，重视当下体验和人与人的真实连接。", edge: "热情、表现力强、适应快、擅长活跃氛围", blind: "容易逃避枯燥规划和深层冲突，情绪受环境影响大", work: "演艺传播、活动主持、销售服务、教育培训、文旅体验、品牌活动", rel: "需要陪伴与新鲜感，讨厌冷漠和长期压抑", grow: "给重要目标设简单可执行的节奏，学会处理不愉快的对话" }
};

const MASCOT_META = {
  INTJ: { main:"#7c3aed", dark:"#4c1d95", light:"#ede9fe", bg:"#f3e8ff", hair:"#312e81", skin:"#ffe4c8", acc:"crown_blueprint" },
  INTP: { main:"#6366f1", dark:"#3730a3", light:"#e0e7ff", bg:"#eef2ff", hair:"#6b7280", skin:"#ffe4c8", acc:"glasses_magnifier" },
  ENTJ: { main:"#9333ea", dark:"#581c87", light:"#f3e8ff", bg:"#fae8ff", hair:"#1f2937", skin:"#ffe4c8", acc:"crown_folder" },
  ENTP: { main:"#8b5cf6", dark:"#5b21b6", light:"#ede9fe", bg:"#f5f3ff", hair:"#4b5563", skin:"#ffe4c8", acc:"wink_bolt" },
  INFJ: { main:"#059669", dark:"#065f46", light:"#d1fae5", bg:"#ecfdf5", hair:"#1f2937", skin:"#ffe4c8", acc:"halo_book" },
  INFP: { main:"#10b981", dark:"#047857", light:"#d1fae5", bg:"#ecfdf5", hair:"#8b5e3c", skin:"#ffe4c8", acc:"flower_butterfly" },
  ENFJ: { main:"#16a34a", dark:"#166534", light:"#dcfce7", bg:"#f0fdf4", hair:"#92400e", skin:"#ffe4c8", acc:"heart_megaphone" },
  ENFP: { main:"#22c55e", dark:"#15803d", light:"#dcfce7", bg:"#f0fdf4", hair:"#f59e0b", skin:"#ffe4c8", acc:"buns_balloon" },
  ISTJ: { main:"#0284c7", dark:"#075985", light:"#e0f2fe", bg:"#f0f9ff", hair:"#374151", skin:"#ffe4c8", acc:"clipboard" },
  ISFJ: { main:"#0ea5e9", dark:"#0369a1", light:"#e0f2fe", bg:"#f0f9ff", hair:"#6b4f3a", skin:"#ffe4c8", acc:"nurse_heart" },
  ESTJ: { main:"#0369a1", dark:"#0c4a6e", light:"#dbeafe", bg:"#eff6ff", hair:"#111827", skin:"#ffe4c8", acc:"badge_folder" },
  ESFJ: { main:"#38bdf8", dark:"#0284c7", light:"#e0f2fe", bg:"#f0f9ff", hair:"#b45309", skin:"#ffe4c8", acc:"headband_cake" },
  ISTP: { main:"#d97706", dark:"#92400e", light:"#fef3c7", bg:"#fffbeb", hair:"#4b5563", skin:"#ffe4c8", acc:"goggles_wrench" },
  ISFP: { main:"#f59e0b", dark:"#b45309", light:"#fef3c7", bg:"#fffbeb", hair:"#78350f", skin:"#ffe4c8", acc:"beret_brush" },
  ESTP: { main:"#ea580c", dark:"#9a3412", light:"#ffedd5", bg:"#fff7ed", hair:"#292524", skin:"#ffe4c8", acc:"headband_skate" },
  ESFP: { main:"#f97316", dark:"#c2410c", light:"#ffedd5", bg:"#fff7ed", hair:"#b45309", skin:"#ffe4c8", acc:"sunglasses_mic" }
};

function getMascotSVG(type, opts) {
  const o = opts || {};
  const m = MASCOT_META[type] || MASCOT_META.INFP;
  const w = o.width || "190";
  const h = o.height || "208";
  const acc = m.acc;

  const face = `
    <ellipse cx="120" cy="228" rx="58" ry="11" fill="rgba(15,23,42,.10)"/>
    <path d="M76 214 Q78 156 120 148 Q162 156 164 214 Z" fill="${m.main}"/>
    <path d="M98 154 L120 178 L142 154 L134 146 L120 160 L106 146 Z" fill="${m.light}" opacity=".95"/>
    <rect x="96" y="208" width="16" height="20" rx="8" fill="${m.dark}"/>
    <rect x="128" y="208" width="16" height="20" rx="8" fill="${m.dark}"/>
    <circle cx="70" cy="122" r="10" fill="${m.skin}"/>
    <circle cx="170" cy="122" r="10" fill="${m.skin}"/>
    <ellipse cx="120" cy="118" rx="52" ry="49" fill="${m.skin}"/>
    <ellipse cx="88" cy="136" rx="10" ry="6" fill="#fda4af" opacity=".55"/>
    <ellipse cx="152" cy="136" rx="10" ry="6" fill="#fda4af" opacity=".55"/>
  `;

  let hair = "";
  let eyes = `
    <circle cx="101" cy="118" r="6" fill="#1f2937"/>
    <circle cx="139" cy="118" r="6" fill="#1f2937"/>
    <circle cx="103" cy="116" r="2" fill="#fff"/>
    <circle cx="141" cy="116" r="2" fill="#fff"/>
    <path d="M109 140 Q120 149 131 140" stroke="#7c2d12" stroke-width="4" fill="none" stroke-linecap="round"/>
  `;
  let arms = `
    <path d="M82 180 Q60 188 64 204" stroke="${m.main}" stroke-width="16" stroke-linecap="round" fill="none"/>
    <path d="M158 180 Q180 188 176 204" stroke="${m.main}" stroke-width="16" stroke-linecap="round" fill="none"/>
    <circle cx="62" cy="206" r="9" fill="${m.skin}"/>
    <circle cx="178" cy="206" r="9" fill="${m.skin}"/>
  `;
  let prop = "";
  let topAcc = "";

  switch (acc) {
    case "crown_blueprint":
      hair = `<path d="M68 102 Q66 58 120 54 Q174 58 172 102 Q156 84 120 84 Q84 84 68 102Z" fill="${m.hair}"/>`;
      topAcc = `<path d="M98 48 L108 64 L120 46 L132 64 L142 48 L137 74 L103 74 Z" fill="#fbbf24" stroke="#d97706" stroke-width="3" stroke-linejoin="round"/>`;
      prop = `<rect x="172" y="172" width="38" height="46" rx="6" fill="#fff" stroke="${m.dark}" stroke-width="3" transform="rotate(10 191 195)"/><path d="M180 184 h22 M180 193 h18 M180 202 h20" stroke="#60a5fa" stroke-width="3" stroke-linecap="round"/>`;
      eyes = `<circle cx="101" cy="118" r="5.5" fill="#111827"/><circle cx="139" cy="118" r="5.5" fill="#111827"/><rect x="89" y="109" width="24" height="18" rx="5" fill="none" stroke="#1f2937" stroke-width="3"/><rect x="127" y="109" width="24" height="18" rx="5" fill="none" stroke="#1f2937" stroke-width="3"/><path d="M113 118 h14" stroke="#1f2937" stroke-width="3"/><path d="M110 141 Q120 146 130 141" stroke="#7c2d12" stroke-width="3.5" fill="none" stroke-linecap="round"/>`;
      break;
    case "glasses_magnifier":
      hair = `<path d="M68 100 Q64 60 96 52 Q120 44 150 54 Q178 66 172 104 Q160 82 138 86 Q120 72 104 86 Q86 82 68 100Z" fill="${m.hair}"/>`;
      prop = `<circle cx="190" cy="184" r="18" fill="rgba(224,242,254,.75)" stroke="${m.dark}" stroke-width="4"/><path d="M203 198 L218 214" stroke="${m.dark}" stroke-width="6" stroke-linecap="round"/>`;
      eyes = `<circle cx="101" cy="118" r="5.5" fill="#111827"/><circle cx="139" cy="118" r="5.5" fill="#111827"/><circle cx="101" cy="118" r="14" fill="none" stroke="#374151" stroke-width="3"/><circle cx="139" cy="118" r="14" fill="none" stroke="#374151" stroke-width="3"/><path d="M115 118 h10" stroke="#374151" stroke-width="3"/><ellipse cx="120" cy="142" rx="6" ry="4" fill="#fff" stroke="#7c2d12" stroke-width="2.5"/>`;
      break;
    case "crown_folder":
      hair = `<path d="M70 102 Q72 58 120 52 Q168 58 170 102 Q152 82 120 80 Q88 82 70 102Z" fill="${m.hair}"/>`;
      topAcc = `<path d="M98 46 L108 62 L120 44 L132 62 L142 46 L137 72 L103 72 Z" fill="#facc15" stroke="#ca8a04" stroke-width="3"/>`;
      prop = `<rect x="18" y="176" width="42" height="48" rx="6" fill="#fff" stroke="${m.dark}" stroke-width="3"/><path d="M18 188 h42" stroke="${m.main}" stroke-width="5"/><path d="M27 200 h24 M27 209 h18" stroke="#64748b" stroke-width="3"/>`;
      eyes = `<path d="M94 112 L108 118 L94 124" stroke="#111827" stroke-width="4" fill="none" stroke-linecap="round"/><path d="M146 112 L132 118 L146 124" stroke="#111827" stroke-width="4" fill="none" stroke-linecap="round"/><path d="M112 140 Q120 146 128 140" stroke="#7c2d12" stroke-width="4" fill="none" stroke-linecap="round"/>`;
      break;
    case "wink_bolt":
      hair = `<path d="M68 102 Q64 58 98 50 Q118 38 140 50 Q178 62 172 104 Q154 86 134 88 Q118 76 102 88 Q84 84 68 102Z" fill="${m.hair}"/><path d="M120 48 Q124 32 136 30" stroke="${m.hair}" stroke-width="7" stroke-linecap="round" fill="none"/>`;
      prop = `<path d="M188 160 L172 190 L188 188 L178 218 L208 180 L192 182 Z" fill="#facc15" stroke="#ca8a04" stroke-width="3" stroke-linejoin="round"/>`;
      eyes = `<circle cx="101" cy="118" r="5.5" fill="#111827"/><path d="M131 118 Q139 110 147 118" stroke="#111827" stroke-width="4" fill="none" stroke-linecap="round"/><path d="M108 140 Q120 152 134 138" stroke="#7c2d12" stroke-width="4" fill="none" stroke-linecap="round"/>`;
      break;
    case "halo_book":
      hair = `<path d="M66 112 Q62 62 120 52 Q178 62 174 112 Q170 150 160 172 Q154 130 152 104 Q130 94 120 80 Q110 94 88 104 Q86 130 80 172 Q70 150 66 112Z" fill="${m.hair}"/>`;
      topAcc = `<ellipse cx="120" cy="44" rx="26" ry="8" fill="none" stroke="#fbbf24" stroke-width="4"/><path d="M72 78 l5 12 12 5 -12 5 -5 12 -5 -12 -12 -5 12 -5z" fill="#34d399"/>`;
      prop = `<path d="M46 180 Q64 170 82 180 L82 216 Q64 206 46 216 Z" fill="#fff" stroke="${m.dark}" stroke-width="3"/><path d="M82 180 Q100 170 118 180 L118 216 Q100 206 82 216 Z" fill="#fff" stroke="${m.dark}" stroke-width="3"/><path d="M82 180 v36" stroke="${m.dark}" stroke-width="3"/>`;
      eyes = `<path d="M95 118 Q101 112 107 118" stroke="#1f2937" stroke-width="4" fill="none" stroke-linecap="round"/><path d="M133 118 Q139 112 145 118" stroke="#1f2937" stroke-width="4" fill="none" stroke-linecap="round"/><path d="M113 141 Q120 145 127 141" stroke="#7c2d12" stroke-width="3.5" fill="none" stroke-linecap="round"/>`;
      break;
    case "flower_butterfly":
      hair = `<path d="M66 110 Q62 62 120 50 Q178 62 174 110 Q170 148 162 170 Q154 130 150 104 Q128 94 120 78 Q112 94 90 104 Q86 130 78 170 Q70 148 66 110Z" fill="${m.hair}"/>`;
      topAcc = `<circle cx="86" cy="66" r="10" fill="#f9a8d4"/><circle cx="86" cy="66" r="4" fill="#fff"/><circle cx="154" cy="70" r="8" fill="#a7f3d0"/>`;
      prop = `<path d="M182 166 Q202 150 202 174 Q202 192 184 190 Q172 182 182 166Z" fill="#f9a8d4" stroke="#db2777" stroke-width="2.5"/><path d="M182 166 Q162 150 162 174 Q162 192 180 190" fill="#fbcfe8" stroke="#db2777" stroke-width="2.5"/>`;
      eyes = `<circle cx="101" cy="119" r="6" fill="#1f2937"/><circle cx="139" cy="119" r="6" fill="#1f2937"/><circle cx="103" cy="117" r="2.2" fill="#fff"/><circle cx="141" cy="117" r="2.2" fill="#fff"/><path d="M113 141 Q120 146 127 141" stroke="#be185d" stroke-width="3.5" fill="none" stroke-linecap="round"/>`;
      break;
    case "heart_megaphone":
      hair = `<path d="M68 104 Q70 58 120 52 Q170 58 172 104 Q160 82 140 86 Q120 76 100 86 Q80 82 68 104Z" fill="${m.hair}"/>`;
      topAcc = `<path d="M166 92 c8 -10 22 -2 16 8 -4 7 -16 14 -16 14 s-12 -7 -16 -14 c-6 -10 8 -18 16 -8z" fill="#f43f5e"/>`;
      prop = `<path d="M22 184 L54 174 L54 208 L22 198 Z" fill="#fde047" stroke="#ca8a04" stroke-width="3"/><rect x="10" y="182" width="14" height="18" rx="5" fill="#fb923c" stroke="#c2410c" stroke-width="2"/>`;
      eyes = `<path d="M95 117 Q101 110 107 117" stroke="#1f2937" stroke-width="4" fill="none" stroke-linecap="round"/><path d="M133 117 Q139 110 145 117" stroke="#1f2937" stroke-width="4" fill="none" stroke-linecap="round"/><path d="M107 138 Q120 154 133 138" stroke="#7c2d12" stroke-width="4" fill="none" stroke-linecap="round"/>`;
      break;
    case "buns_balloon":
      hair = `<circle cx="68" cy="84" r="22" fill="${m.hair}"/><circle cx="172" cy="84" r="22" fill="${m.hair}"/><path d="M68 102 Q68 56 120 52 Q172 56 172 102 Q154 84 120 82 Q86 84 68 102Z" fill="${m.hair}"/>`;
      topAcc = `<path d="M64 88 l4 8 8 4 -8 4 -4 8 -4 -8 -8 -4 8 -4z" fill="#fde047"/>`;
      prop = `<ellipse cx="196" cy="148" rx="22" ry="28" fill="#fb7185" stroke="#e11d48" stroke-width="3"/><path d="M196 176 Q190 198 200 218" stroke="#64748b" stroke-width="2.5" fill="none"/>`;
      eyes = `<path d="M92 118 l7 7 -7 7 -7 -7 z" fill="#1f2937"/><path d="M141 118 l7 7 -7 7 -7 -7 z" fill="#1f2937"/><path d="M106 138 Q120 158 134 138 Z" fill="#fff" stroke="#7c2d12" stroke-width="3.5" stroke-linejoin="round"/>`;
      break;
    case "clipboard":
      hair = `<path d="M70 102 Q72 58 120 52 Q168 58 170 102 Q152 82 120 80 Q88 82 70 102Z" fill="${m.hair}"/>`;
      prop = `<rect x="16" y="170" width="42" height="52" rx="5" fill="#fff" stroke="${m.dark}" stroke-width="3"/><rect x="27" y="164" width="20" height="10" rx="4" fill="${m.main}" stroke="${m.dark}" stroke-width="2"/><path d="M25 188 h24 M25 198 h24 M25 208 h16" stroke="#64748b" stroke-width="3" stroke-linecap="round"/>`;
      eyes = `<circle cx="101" cy="118" r="5.5" fill="#111827"/><circle cx="139" cy="118" r="5.5" fill="#111827"/><rect x="89" y="109" width="24" height="18" rx="4" fill="none" stroke="#111827" stroke-width="3"/><rect x="127" y="109" width="24" height="18" rx="4" fill="none" stroke="#111827" stroke-width="3"/><path d="M113 118 h14" stroke="#111827" stroke-width="3"/><path d="M112 140 h16" stroke="#7c2d12" stroke-width="4" stroke-linecap="round"/>`;
      break;
    case "nurse_heart":
      hair = `<path d="M66 112 Q64 62 120 52 Q176 62 174 112 Q168 152 160 170 Q150 130 148 104 Q128 94 120 78 Q112 94 92 104 Q90 130 80 170 Q72 152 66 112Z" fill="${m.hair}"/>`;
      topAcc = `<path d="M94 62 Q120 38 146 62 L150 74 Q120 56 90 74 Z" fill="#fff" stroke="${m.dark}" stroke-width="3"/><path d="M120 52 v-14 M113 46 h14" stroke="#ef4444" stroke-width="4" stroke-linecap="round"/>`;
      prop = `<path d="M46 184 c16 -20 42 2 28 20 -8 12 -28 22 -28 22 s-20 -10 -28 -22 c-14 -18 12 -40 28 -20z" fill="#fda4af" stroke="#e11d48" stroke-width="3"/>`;
      eyes = `<path d="M95 118 Q101 112 107 118" stroke="#1f2937" stroke-width="4" fill="none" stroke-linecap="round"/><path d="M133 118 Q139 112 145 118" stroke="#1f2937" stroke-width="4" fill="none" stroke-linecap="round"/><path d="M112 141 Q120 147 128 141" stroke="#be185d" stroke-width="3.5" fill="none" stroke-linecap="round"/>`;
      break;
    case "badge_folder":
      hair = `<path d="M70 102 Q72 56 120 50 Q168 56 170 102 Q152 82 120 80 Q88 82 70 102Z" fill="${m.hair}"/>`;
      topAcc = `<path d="M90 62 L120 74 L150 62 L150 82 L120 94 L90 82 Z" fill="#fbbf24" stroke="#b45309" stroke-width="3"/><circle cx="120" cy="82" r="7" fill="#ef4444" stroke="#991b1b" stroke-width="2"/>`;
      prop = `<rect x="174" y="176" width="44" height="48" rx="6" fill="${m.light}" stroke="${m.dark}" stroke-width="3"/><path d="M174 188 h44" stroke="${m.main}" stroke-width="5"/><path d="M184 200 h24 M184 209 h18" stroke="#475569" stroke-width="3"/>`;
      eyes = `<path d="M94 112 L108 118 L94 124" stroke="#111827" stroke-width="4" fill="none" stroke-linecap="round"/><path d="M146 112 L132 118 L146 124" stroke="#111827" stroke-width="4" fill="none" stroke-linecap="round"/><path d="M110 140 Q120 148 130 140" stroke="#7c2d12" stroke-width="4" fill="none" stroke-linecap="round"/>`;
      break;
    case "headband_cake":
      hair = `<path d="M66 108 Q64 60 120 50 Q176 60 174 108 Q166 144 160 166 Q152 130 148 104 Q128 94 120 78 Q112 94 92 104 Q88 130 80 166 Q74 144 66 108Z" fill="${m.hair}"/>`;
      topAcc = `<path d="M66 82 Q120 58 174 82" stroke="${m.main}" stroke-width="9" fill="none" stroke-linecap="round"/><path d="M170 76 l12 -10 l4 14" fill="${m.main}"/>`;
      prop = `<rect x="18" y="184" width="44" height="30" rx="5" fill="#fff" stroke="${m.dark}" stroke-width="3"/><path d="M18 190 Q40 176 62 190 L62 202 Q40 190 18 202 Z" fill="#fbcfe8"/><circle cx="40" cy="180" r="5" fill="#ef4444"/>`;
      eyes = `<circle cx="101" cy="118" r="6" fill="#1f2937"/><circle cx="139" cy="118" r="6" fill="#1f2937"/><circle cx="103" cy="116" r="2" fill="#fff"/><circle cx="141" cy="116" r="2" fill="#fff"/><path d="M106 138 Q120 154 134 138" stroke="#7c2d12" stroke-width="4" fill="none" stroke-linecap="round"/>`;
      break;
    case "goggles_wrench":
      hair = `<path d="M68 102 Q70 58 102 50 L108 32 L118 50 L130 34 L138 52 Q174 62 172 104 Q154 84 120 82 Q86 84 68 102Z" fill="${m.hair}"/>`;
      topAcc = `<path d="M66 92 Q120 74 174 92 L170 104 Q120 86 70 104 Z" fill="#f97316" stroke="#9a3412" stroke-width="3"/><circle cx="88" cy="96" r="10" fill="#bae6fd" stroke="#334155" stroke-width="3"/><circle cx="152" cy="96" r="10" fill="#bae6fd" stroke="#334155" stroke-width="3"/>`;
      prop = `<path d="M188 170 L206 152 Q212 148 216 154 Q220 160 214 164 L198 182 Z" fill="#94a3b8" stroke="#475569" stroke-width="3"/><path d="M184 178 L172 190 L182 200 L194 186 Z" fill="#cbd5e1" stroke="#475569" stroke-width="3"/>`;
      eyes = `<circle cx="101" cy="120" r="5.5" fill="#111827"/><circle cx="139" cy="120" r="5.5" fill="#111827"/><path d="M112 142 Q120 146 128 142" stroke="#7c2d12" stroke-width="3.5" fill="none" stroke-linecap="round"/>`;
      break;
    case "beret_brush":
      hair = `<path d="M68 108 Q66 62 120 54 Q174 62 172 108 Q160 136 152 160 Q148 126 146 104 Q128 92 120 80 Q112 92 94 104 Q92 126 88 160 Q80 136 68 108Z" fill="${m.hair}"/>`;
      topAcc = `<path d="M70 72 Q96 32 164 54 Q182 66 172 84 Q122 64 70 84 Z" fill="${m.main}" stroke="${m.dark}" stroke-width="3"/><circle cx="124" cy="42" r="5" fill="${m.dark}"/>`;
      prop = `<path d="M188 150 L208 192" stroke="#78350f" stroke-width="7" stroke-linecap="round"/><path d="M202 184 Q220 184 220 200 Q210 212 196 202 Z" fill="#f472b6" stroke="#be185d" stroke-width="3"/>`;
      eyes = `<path d="M95 118 Q101 113 107 118" stroke="#1f2937" stroke-width="4" fill="none" stroke-linecap="round"/><path d="M133 118 Q139 113 145 118" stroke="#1f2937" stroke-width="4" fill="none" stroke-linecap="round"/><path d="M114 141 Q120 144 126 141" stroke="#be185d" stroke-width="3.5" fill="none" stroke-linecap="round"/>`;
      break;
    case "headband_skate":
      hair = `<path d="M68 102 Q70 56 102 48 L112 34 L124 48 L136 36 L142 50 Q174 60 172 104 Q154 84 120 82 Q86 84 68 102Z" fill="${m.hair}"/>`;
      topAcc = `<path d="M66 82 Q120 62 174 82" stroke="#ef4444" stroke-width="10" fill="none" stroke-linecap="round"/>`;
      prop = `<rect x="172" y="188" width="62" height="12" rx="6" fill="#f97316" stroke="#9a3412" stroke-width="3" transform="rotate(-18 203 194)"/><circle cx="180" cy="206" r="7" fill="#334155"/><circle cx="220" cy="192" r="7" fill="#334155"/>`;
      eyes = `<path d="M93 114 L109 120 L93 126" stroke="#111827" stroke-width="4" fill="none" stroke-linecap="round"/><path d="M147 114 L131 120 L147 126" stroke="#111827" stroke-width="4" fill="none" stroke-linecap="round"/><path d="M106 138 Q120 158 134 138 Z" fill="#fff" stroke="#7c2d12" stroke-width="3.5"/>`;
      break;
    case "sunglasses_mic":
      hair = `<path d="M68 102 Q68 58 120 50 Q172 58 172 102 Q154 84 120 82 Q86 84 68 102Z" fill="${m.hair}"/>`;
      topAcc = `<path d="M90 54 L120 28 L150 54 Z" fill="${m.main}" stroke="${m.dark}" stroke-width="3"/><circle cx="120" cy="28" r="6" fill="#fde047"/>`;
      eyes = `<rect x="86" y="106" width="28" height="20" rx="8" fill="#1f2937"/><rect x="126" y="106" width="28" height="20" rx="8" fill="#1f2937"/><path d="M114 114 h12" stroke="#1f2937" stroke-width="4"/><path d="M108 138 Q120 156 132 138" stroke="#7c2d12" stroke-width="4" fill="none" stroke-linecap="round"/>`;
      prop = `<rect x="190" y="168" width="18" height="34" rx="9" fill="#475569" stroke="#1e293b" stroke-width="3"/><path d="M199 202 v14" stroke="#334155" stroke-width="5" stroke-linecap="round"/><path d="M187 176 l-10 -10 M211 176 l10 -10" stroke="#fde047" stroke-width="4" stroke-linecap="round"/>`;
      break;
  }

  return `
  <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 240 260" width="${w}" height="${h}" aria-label="${type} MBTI 小人">
    <circle cx="120" cy="128" r="106" fill="${m.bg}"/>
    <circle cx="120" cy="128" r="96" fill="none" stroke="${m.light}" stroke-width="6" stroke-dasharray="8 10"/>
    ${face}
    ${hair}
    ${topAcc}
    ${arms}
    ${prop}
    ${eyes}
    <g font-family="Arial, sans-serif" font-size="13" font-weight="700">
      <rect x="94" y="232" width="52" height="22" rx="11" fill="${m.main}"/>
      <text x="120" y="247" text-anchor="middle" fill="#fff">${type}</text>
    </g>
  </svg>`;
}

const TOTAL = QUESTIONS.length;
let current = 0;
let answers = new Array(TOTAL).fill(null);
let autoNextTimer = null;
let currentResult = null;
let friendShare = null;

const qTitle = document.getElementById("qTitle");
const optA = document.getElementById("optA");
const optB = document.getElementById("optB");
const scaleItems = Array.from(document.querySelectorAll(".scale-item"));
const progressLeft = document.getElementById("progressLeft");
const progressRight = document.getElementById("progressRight");
const barFill = document.getElementById("barFill");
const prevBtn = document.getElementById("prevBtn");
const nextBtn = document.getElementById("nextBtn");
const bottomHint = document.getElementById("bottomHint");
const quizView = document.getElementById("quizView");
const resultView = document.getElementById("resultView");
const bottomBar = document.getElementById("bottomBar");
const footerNote = document.getElementById("footerNote");
const toastEl = document.getElementById("toast");
const posterModal = document.getElementById("posterModal");
const posterPreview = document.getElementById("posterPreview");
const posterDownload = document.getElementById("posterDownload");
const posterTitle = document.getElementById("posterTitle");
const friendBanner = document.getElementById("friendBanner");
const friendMini = document.getElementById("friendMini");
const friendNameEl = document.getElementById("friendName");
const friendTypeEl = document.getElementById("friendType");
const friendTypeNameEl = document.getElementById("friendTypeName");

let toastTimer = null;
function toast(msg) {
  toastEl.textContent = msg;
  toastEl.classList.add("show");
  clearTimeout(toastTimer);
  toastTimer = setTimeout(() => toastEl.classList.remove("show"), 2200);
}

function copyText(text) {
  if (navigator.clipboard && window.isSecureContext) {
    return navigator.clipboard.writeText(text).then(() => true).catch(() => fallbackCopy(text));
  }
  return Promise.resolve(fallbackCopy(text));
}
function fallbackCopy(text) {
  const ta = document.createElement("textarea");
  ta.value = text;
  ta.style.position = "fixed";
  ta.style.left = "-9999px";
  document.body.appendChild(ta);
  ta.focus();
  ta.select();
  let ok = false;
  try { ok = document.execCommand("copy"); } catch(e) {}
  document.body.removeChild(ta);
  return ok;
}

function getNickname() {
  const el = document.getElementById("nickInput");
  return el ? el.value.trim().slice(0, 12) : "";
}

function parseShareParams() {
  const url = new URL(window.location.href);
  const params = new URLSearchParams(url.search);
  const hash = window.location.hash.replace(/^#/, "");
  if (hash) {
    const hp = new URLSearchParams(hash);
    hp.forEach((v, k) => { if (!params.has(k)) params.set(k, v); });
  }
  const ft = (params.get("friend") || params.get("ft") || "").toUpperCase();
  const fn = (params.get("name") || params.get("fn") || "朋友").trim().slice(0, 16);
  if (TYPE_PROFILES[ft]) return { type: ft, name: fn };
  return null;
}

function initFriendBanner() {
  friendShare = parseShareParams();
  if (!friendShare) return;
  const p = TYPE_PROFILES[friendShare.type];
  friendNameEl.textContent = friendShare.name;
  friendTypeEl.textContent = friendShare.type;
  friendTypeNameEl.textContent = p.name;
  friendMini.innerHTML = getMascotSVG(friendShare.type, { width: "54", height: "58" });
  friendBanner.classList.add("show");

  document.getElementById("bannerStartBtn").addEventListener("click", () => {
    window.scrollTo({ top: 220, behavior: "smooth" });
  });
  document.getElementById("bannerViewBtn").addEventListener("click", () => {
    showFriendOnlyModal();
  });
}

function showFriendOnlyModal() {
  if (!friendShare) return;
  const type = friendShare.type;
  const p = TYPE_PROFILES[type];
  const svgData = buildSVGDataUrl(getMascotSVG(type, { width: "240", height: "260" }));
  posterTitle.textContent = `${friendShare.name} 的 MBTI 小人：${type} ${p.name}`;
  posterPreview.src = svgData;
  posterDownload.href = svgData;
  posterDownload.download = `MBTI-${type}-${friendShare.name}.png`;
  posterModal.classList.add("show");
}

function buildSVGDataUrl(svg) {
  return "data:image/svg+xml;charset=utf-8," + encodeURIComponent(svg);
}

function renderQuestion() {
  clearTimeout(autoNextTimer);
  const item = QUESTIONS[current];
  qTitle.textContent = `${current + 1}. ${item.q}`;
  optA.textContent = item.a;
  optB.textContent = item.b;

  scaleItems.forEach(el => {
    el.classList.toggle("selected", answers[current] === Number(el.dataset.v));
  });

  const answered = answers.filter(v => v !== null).length;
  progressLeft.textContent = `第 ${current + 1} / ${TOTAL} 题`;
  progressRight.textContent = `已答 ${answered} / ${TOTAL}`;
  barFill.style.width = `${(answered / TOTAL) * 100}%`;

  prevBtn.disabled = current === 0;

  if (answers[current] !== null) {
    nextBtn.style.display = "block";
    nextBtn.textContent = current === TOTAL - 1 ? "提交并查看结果" : "下一题（保留原选项）";
    bottomHint.style.display = "none";
  } else {
    nextBtn.style.display = "none";
    bottomHint.style.display = "block";
    bottomHint.textContent = "点选后自动下一题";
  }
}

function goNextAfterSelect() {
  clearTimeout(autoNextTimer);
  autoNextTimer = setTimeout(() => {
    if (current < TOTAL - 1) {
      current++;
      renderQuestion();
      window.scrollTo({ top: 0, behavior: "smooth" });
    } else {
      showResult();
    }
  }, 120);
}

function selectValue(v) {
  clearTimeout(autoNextTimer);
  answers[current] = v;
  scaleItems.forEach(el => {
    el.classList.toggle("selected", Number(el.dataset.v) === v);
  });
  const answered = answers.filter(x => x !== null).length;
  progressRight.textContent = `已答 ${answered} / ${TOTAL}`;
  barFill.style.width = `${(answered / TOTAL) * 100}%`;
  goNextAfterSelect();
}

scaleItems.forEach(el => {
  el.addEventListener("click", () => selectValue(Number(el.dataset.v)));
});

prevBtn.addEventListener("click", () => {
  clearTimeout(autoNextTimer);
  if (current > 0) {
    current--;
    renderQuestion();
    window.scrollTo({ top: 0, behavior: "smooth" });
  }
});

nextBtn.addEventListener("click", () => {
  clearTimeout(autoNextTimer);
  if (answers[current] === null) return;
  if (current < TOTAL - 1) {
    current++;
    renderQuestion();
    window.scrollTo({ top: 0, behavior: "smooth" });
  } else {
    showResult();
  }
});

document.addEventListener("keydown", e => {
  if (resultView.classList.contains("result-show")) return;
  if (posterModal.classList.contains("show")) return;
  if (["1","2","3","4","5"].includes(e.key)) selectValue(Number(e.key));
  else if (e.key === "ArrowLeft") prevBtn.click();
  else if (e.key === "ArrowRight") nextBtn.click();
});

function calcDim() {
  const map = { EI: 0, SN: 0, TF: 0, JP: 0 };
  const toA = { 1: 2, 2: 1, 3: 0, 4: -1, 5: -2 };
  QUESTIONS.forEach((q, i) => {
    const ans = answers[i];
    if (ans === null) return;
    const sA = toA[ans];
    if (q.aPole === "pos") map[q.dim] += sA;
    else map[q.dim] -= sA;
  });

  const result = {};
  ["EI", "SN", "TF", "JP"].forEach(dim => {
    const raw = map[dim];
    const posPct = Math.round(((raw + 100) / 200) * 100);
    const negPct = 100 - posPct;
    const meta = DIM_DATA[dim];
    const diff = Math.abs(posPct - 50);
    let strength = "接近中立";
    if (diff >= 30) strength = "非常明显";
    else if (diff >= 15) strength = "比较明显";
    else if (diff >= 5) strength = "轻微倾向";

    const chosen = posPct >= 50 ? meta.pos : meta.neg;
    result[dim] = { posLetter: meta.pos, negLetter: meta.neg, posPct, negPct, chosen, strength, label: meta.label };
  });
  return result;
}

function getDuoCompare(typeA, typeB) {
  const a = typeA.split("");
  const b = typeB.split("");
  let same = 0;
  a.forEach((ch, i) => { if (ch === b[i]) same++; });

  let score = 84;
  let tag = "互补搭档";
  if (same === 4) { score = 96; tag = "同频双生"; }
  else if (same === 3) { score = 91; tag = "高度同频"; }
  else if (same === 2) { score = 87; tag = "互补搭档"; }
  else if (same === 1) { score = 83; tag = "反差吸引"; }
  else { score = 85; tag = "镜像互补"; }

  const tips = [];
  if (a[0] === b[0]) tips.push(a[0] === "E" ? "你们都喜欢互动，一起玩容易热场，但也要给彼此留安静空间。" : "你们都偏安静，相处省电，需要时记得主动约一次出门。");
  else tips.push("一个偏E一个偏I：外向方负责破冰，内向方负责深度，别把对方的安静当成冷淡。");

  if (a[1] === b[1]) tips.push(a[1] === "S" ? "你们都重实际细节，沟通落地，但偶尔可以一起做点天马行空的事。" : "你们都爱想象和可能性，聊起来很飞，记得把想法落成具体行动。");
  else tips.push("一个偏S一个偏N：一个看现实细节，一个看未来可能，分工合作比互相说服更有效。");

  if (a[2] === b[2]) tips.push(a[2] === "T" ? "你们都讲逻辑，讨论问题效率高，但别忘了照顾彼此情绪。" : "你们都很在意感受，氛围温柔，重要决定时也要勇敢讲清事实。");
  else tips.push("一个偏T一个偏F：一个负责理性拆解，一个负责情感温度，吵架时先确认不是对立而是互补。");

  if (a[3] === b[3]) tips.push(a[3] === "J" ? "你们都爱计划，一起做事靠谱，但别把行程排得太满。" : "你们都随性灵活，一起玩很放松，重要事情记得定个提醒。");
  else tips.push("一个偏J一个偏P：一个爱定计划，一个爱临场发挥，提前说好底线和弹性空间最舒服。");

  return { score, tag, advice: tips.join(" "), same };
}

function escapeHtml(s) {
  return String(s).replace(/[&<>"']/g, m => ({ "&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;" }[m]));
}

function showResult() {
  clearTimeout(autoNextTimer);
  const dims = calcDim();
  const type = dims.EI.chosen + dims.SN.chosen + dims.TF.chosen + dims.JP.chosen;
  currentResult = { type, dims };
  const profile = TYPE_PROFILES[type];

  const dimCards = ["EI", "SN", "TF", "JP"].map(dim => {
    const d = dims[dim];
    const balanced = d.posPct === 50;
    return `
      <div class="dim-card">
        <div class="dim-head">
          <span>${d.label}</span>
          <span class="dim-strength">${balanced ? "完全中立/边界" : d.strength + "（" + d.chosen + "）"}</span>
        </div>
        <div class="dim-bar">
          <div class="dim-pos" style="width:${d.posPct}%"></div>
          <div class="dim-neg" style="width:${d.negPct}%"></div>
        </div>
        <div class="dim-pct">
          <span>${d.posLetter} ${d.posPct}%</span>
          <span>${d.negPct}% ${d.negLetter}</span>
        </div>
      </div>
    `;
  }).join("");

  let friendDuoHtml = "";
  if (friendShare) {
    const duo = getDuoCompare(type, friendShare.type);
    friendDuoHtml = `
      <div class="duo-section" id="friendDuoBox">
        <h3>🤝 你和 ${escapeHtml(friendShare.name)} 的双人对比</h3>
        <div class="duo-pair">
          <div class="duo-person">
            ${getMascotSVG(type, { width: "118", height: "128" })}
            <div class="du
