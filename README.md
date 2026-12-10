# <!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0" />
  <meta name="theme-color" content="#0a192f" />
  <title>لعبة المافيا والمهام</title>
  <link rel="manifest" href="manifest.json" />
  <link rel="icon" type="image/jpeg" href="icon.jpg" />
  <link rel="apple-touch-icon" href="icon.jpg" />
  <style>
    * {
      box-sizing: border-box;
      font-family: system-ui, -apple-system, "Segoe UI", Tahoma, sans-serif;
    }
    html, body {
      width: 100%;
      max-width: 100%;
      overflow-x: hidden;
      margin: 0;
    }
    body {
      min-height: 100vh;
      background-color: #16324f;
      background-size: cover;
      background-position: center;
      background-attachment: fixed;
      color: #f8fafc;
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 14px;
      position: relative;
      transition: background-color 0.35s ease;
    }
    body.has-bg-image::before {
      content: "";
      position: fixed;
      inset: 0;
      background: rgba(5, 10, 20, 0.45);
      pointer-events: none;
      z-index: 0;
    }
    .card {
      position: relative;
      z-index: 1;
      width: 100%;
      max-width: 470px;
      min-width: 0;
      background: rgba(15, 23, 42, 0.92);
      backdrop-filter: blur(8px);
      border: 1px solid rgba(148, 163, 184, 0.25);
      border-radius: 18px;
      padding: 18px;
      box-shadow: 0 18px 40px rgba(0, 0, 0, 0.5);
      overflow: hidden;
    }
    .top-bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
      margin-bottom: 10px;
      flex-wrap: wrap;
    }
    .mini-btn {
      width: auto;
      margin-top: 0;
      padding: 6px 12px;
      font-size: 13px;
      border-radius: 999px;
      background: #1e293b;
      color: #f8fafc;
      border: 1px solid #334155;
    }
    .music-status {
      font-size: 12px;
      color: #94a3b8;
      text-align: center;
      margin-bottom: 8px;
    }
    h1, h2, h3 {
      margin-top: 0;
      text-align: center;
      word-wrap: break-word;
    }
    p {
      line-height: 1.65;
      color: #cbd5e1;
      margin: 8px 0;
      word-wrap: break-word;
    }
    .sub-pill {
      display: inline-block;
      background: #1e293b;
      color: #38bdf8;
      border: 1px solid #334155;
      padding: 4px 12px;
      border-radius: 999px;
      font-size: 13px;
      font-weight: 700;
      margin-bottom: 10px;
    }
    .center {
      text-align: center;
    }
    .grid-counts {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: 8px;
      margin: 10px 0 14px;
      width: 100%;
    }
    .grid-2 {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 8px;
      margin: 8px 0 12px;
      width: 100%;
    }
    button {
      width: 100%;
      max-width: 100%;
      border: none;
      border-radius: 12px;
      padding: 13px 14px;
      font-size: 15px;
      font-weight: 700;
      cursor: pointer;
      background: #38bdf8;
      color: #091322;
      margin-top: 10px;
      transition: transform 0.08s ease, opacity 0.15s ease;
      word-wrap: break-word;
    }
    button:active {
      transform: scale(0.98);
    }
    button:disabled {
      opacity: 0.45;
      cursor: not-allowed;
    }
    button.secondary {
      background: #1e293b;
      color: #f8fafc;
      border: 1px solid #334155;
    }
    button.danger {
      background: #ef4444;
      color: #ffffff;
    }
    button.success {
      background: #22c55e;
      color: #052e16;
    }
    button.selected {
      background: #22c55e;
      color: #052e16;
      border: 2px solid #bbf7d0;
    }
    .count-btn, .opt-btn {
      margin-top: 0;
      padding: 10px 8px;
      font-size: 13px;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
    }
    .color-dot {
      width: 14px;
      height: 14px;
      border-radius: 50%;
      border: 1px solid rgba(255, 255, 255, 0.7);
      flex-shrink: 0;
    }
    .input-group {
      margin-bottom: 12px;
      width: 100%;
    }
    .input-group label {
      display: block;
      font-size: 14px;
      color: #cbd5e1;
      margin-bottom: 6px;
    }
    input[type="text"], select {
      width: 100%;
      max-width: 100%;
      padding: 11px 12px;
      border-radius: 10px;
      border: 1px solid #334155;
      background: #0b1120;
      color: #f8fafc;
      font-size: 15px;
    }
    input[type="range"] {
      width: 100%;
      accent-color: #38bdf8;
    }
    .toggle-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      background: #0b1120;
      border: 1px solid #263349;
      border-radius: 12px;
      padding: 10px 12px;
      margin-bottom: 8px;
    }
    .toggle-row span {
      font-weight: 700;
      font-size: 14px;
    }
    .toggle-btn {
      width: auto;
      margin-top: 0;
      padding: 6px 14px;
      font-size: 13px;
      border-radius: 8px;
    }
    .box {
      background: rgba(11, 17, 32, 0.88);
      border: 1px solid #263349;
      border-radius: 14px;
      padding: 14px;
      margin: 12px 0;
      width: 100%;
      overflow-wrap: break-word;
    }
    .alert-box {
      background: rgba(23, 37, 84, 0.9);
      border: 1px solid #3b82f6;
      border-radius: 12px;
      padding: 12px;
      margin: 10px 0;
      color: #dbeafe;
      overflow-wrap: break-word;
    }
    .warn-box {
      background: rgba(69, 10, 10, 0.92);
      border: 1px solid #ef4444;
      border-radius: 12px;
      padding: 12px;
      margin: 10px 0;
      color: #fecaca;
      overflow-wrap: break-word;
    }
    .timer {
      font-size: 36px;
      font-weight: 800;
      text-align: center;
      color: #facc15;
      margin: 8px 0 12px;
      letter-spacing: 2px;
    }
    .role-title {
      font-size: 24px;
      font-weight: 800;
      text-align: center;
      margin: 6px 0;
      color: #38bdf8;
    }
    .hidden {
      display: none !important;
    }
  </style>
</head>
<body>
  <div class="card">
    <div class="top-bar">
      <button type="button" id="quickMusicBtn" class="mini-btn">🎵 الموسيقى: <span id="quickMusicLabel">80%</span></button>
      <button type="button" id="openSettingsBtn" class="mini-btn">⚙️ الإعدادات</button>
    </div>
    <div class="music-status" id="musicModeStatus">موسيقى المرحلة: الصباح والنهار</div>

    <!-- شاشة الإعدادات -->
    <div id="settingsScreen" class="hidden">
      <div class="center"><span class="sub-pill">الإعدادات العامة</span></div>
      <h2>إعدادات الموسيقى والأصوات والألوان</h2>

      <div class="box">
        <h3>الموسيقى الخاصة وأصوات الضغط</h3>
        <div class="input-group">
          <label for="musicSlider">مستوى موسيقى المراحل (ليل / صباح / تصويت): <strong id="musicValueText">80%</strong></label>
          <input type="range" id="musicSlider" min="0" max="100" step="5" value="80" />
        </div>
        <button type="button" id="musicMuteBtn" class="secondary">إيقاف / تشغيل الموسيقى</button>

        <div class="toggle-row" style="margin-top: 12px;">
          <span>أصوات الضغط (النقر على الأزرار)</span>
          <button type="button" id="clickSoundToggle" class="toggle-btn success">شغال</button>
        </div>
      </div>

      <div class="box">
        <h3>ألوان وخلفيات المراحل</h3>
        <div class="toggle-row">
          <span>استخدام صور الخلفية (إذا مرفوعة)</span>
          <button type="button" id="bgEnabledToggle" class="toggle-btn success">مفعّل</button>
        </div>

        <div class="input-group">
          <label>لون الليل (اختيار بين لونين واضحين)</label>
          <div class="grid-2" id="nightColorChoices"></div>
        </div>

        <div class="input-group">
          <label>لون النهار والصباح (اختيار بين لونين واضحين)</label>
          <div class="grid-2" id="dayColorChoices"></div>
        </div>

        <div class="input-group">
          <label>لون التصويت (اختيار بين لونين واضحين)</label>
          <div class="grid-2" id="voteColorChoices"></div>
        </div>
      </div>

      <button type="button" id="closeSettingsBtn" class="success">حفظ والعودة</button>
    </div>

    <!-- 1. اختيار عدد اللاعبين والأدوار والوقت -->
    <div id="countScreen">
      <div class="center"><span class="sub-pill">إعدادات الجولة</span></div>
      <h1>لعبة المافيا</h1>
      <p class="center">اختر عدد اللاعبين (من 4 إلى 12 لاعباً)، الأدوار، ومدة وقت النقاش.</p>

      <div class="grid-counts" id="countButtons"></div>

      <div class="input-group">
        <label>عدد أعضاء المافيا (من 1 إلى 3)</label>
        <div class="grid-counts" id="mafiaCountButtons" style="margin-bottom: 6px;">
          <button type="button" class="count-btn" data-mafia="1">1 مافيا</button>
          <button type="button" class="count-btn selected" data-mafia="2">2 مافيا</button>
          <button type="button" class="count-btn" data-mafia="3">3 مافيا</button>
        </div>
      </div>

      <div class="box">
        <h3>الأدوار في الجولة</h3>
        <div class="toggle-row">
          <span>الشرطي (التحقيق)</span>
          <button type="button" id="toggleDetective" class="toggle-btn success">مفعّل</button>
        </div>
        <div class="toggle-row">
          <span>الدكتور (العلاج)</span>
          <button type="button" id="toggleDoctor" class="toggle-btn success">مفعّل</button>
        </div>
        <div class="toggle-row">
          <span>الجندي (مقاومة الرصاص)</span>
          <button type="button" id="toggleSoldier" class="toggle-btn success">مفعّل</button>
        </div>
        <div class="toggle-row">
          <span>الجاسوس (الانضمام للمافيا)</span>
          <button type="button" id="toggleSpy" class="toggle-btn success">مفعّل</button>
        </div>
      </div>

      <div class="input-group">
        <label for="timerSelect">مدة وقت النقاش قبل التصويت (الافتراضي 5 دقائق)</label>
        <select id="timerSelect">
          <option value="3">3 دقائق</option>
          <option value="4">4 دقائق</option>
          <option value="5" selected>5 دقائق (افتراضي)</option>
          <option value="6">6 دقائق</option>
          <option value="7">7 دقائق</option>
        </select>
      </div>

      <div id="setupWarningBox" class="warn-box hidden"></div>

      <button type="button" id="toNamesBtn">التالي: إدخال أسماء اللاعبين</button>
    </div>

    <!-- 2. إدخال أسماء اللاعبين بالترتيب -->
    <div id="namesScreen" class="hidden">
      <div class="center"><span class="sub-pill">قائمة اللاعبين بالترتيب</span></div>
      <h2>اكتب أسماء اللاعبين</h2>
      <p class="center">سيكون هذا هو ترتيب الأدوار والليل والتصويت.</p>
      <div id="namesInputs"></div>
      <button type="button" id="startGameBtn" class="success">دخول اللعبة وتوزيع الأدوار</button>
      <button type="button" id="backToCountBtn" class="secondary">رجوع لإعدادات الجولة</button>
    </div>

    <!-- 3. مرحلة معرفة الوظائف بالترتيب -->
    <div id="revealRolesScreen" class="hidden">
      <div class="center"><span class="sub-pill" id="roleStepBadge">معرفة الوظيفة</span></div>
      <h2 id="rolePlayerName"></h2>
      <p class="center" id="rolePassText"></p>
      <button type="button" id="showRoleBtn">كشف</button>

      <div id="roleDetailsBox" class="box hidden">
        <div class="role-title" id="roleNameDisplay"></div>
        <p id="roleDescDisplay"></p>
        <div id="roleExtraInfo"></div>
      </div>

      <button type="button" id="nextAfterRoleBtn" class="secondary hidden">التالي</button>
    </div>

    <!-- 4. مرحلة الليل واستعمال القدرات بالترتيب -->
    <div id="nightScreen" class="hidden">
      <div class="center"><span class="sub-pill" id="nightBadge">الليل</span></div>
      <h2 id="nightPlayerName"></h2>
      <p class="center" id="nightPassText"></p>
      <button type="button" id="useAbilityBtn">استعمال القدرة</button>

      <div id="nightActionBox" class="box hidden"></div>

      <div id="citizenWaitBox" class="box hidden">
        <p class="center">أنت <strong>مواطن</strong> ولا تملك قدرة ليلية.</p>
        <div class="timer" id="citizenCountdown">3</div>
      </div>

      <button type="button" id="nextNightPlayerBtn" class="secondary hidden">التالي</button>
    </div>

    <!-- 5. شاشة الصباح وتقارير الليل -->
    <div id="morningScreen" class="hidden">
      <div class="center"><span class="sub-pill" id="morningBadge">الصباح</span></div>
      <h2>تقرير الصباح</h2>
      <div id="morningReports"></div>
      <button type="button" id="toDiscussionBtn">بدء وقت النقاش</button>
    </div>

    <!-- 6. شاشة النقاش والتصويت -->
    <div id="discussionScreen" class="hidden">
      <div class="center"><span class="sub-pill" id="dayBadge">النهار والنقاش</span></div>
      <h2>وقت النقاش</h2>
      <div class="timer" id="discussionTimer">05:00</div>
      <button type="button" id="openVotingNowBtn" class="secondary">الانتقال إلى التصويت الآن</button>

      <div id="votingSection" class="box hidden">
        <h3>التصويت السري (بالترتيب)</h3>
        <p class="center" id="voterPrompt"></p>
        <button type="button" id="revealVoteOptionsBtn">إظهار خيارات التصويت</button>
        <div id="voteChoices" class="hidden"></div>
      </div>
    </div>

    <!-- 7. شاشة نتيجة التصويت ونهاية اليوم -->
    <div id="voteResultScreen" class="hidden">
      <div class="center"><span class="sub-pill">نتيجة التصويت</span></div>
      <h2>ملخص التصويت</h2>
      <div id="voteResultBox" class="box"></div>
      <div id="soldierEndDayBox"></div>
      <div id="gameOverBox"></div>
      <button type="button" id="nextNightBtn" class="success">بدء الليلة التالية</button>
      <button type="button" id="fullRestartBtn" class="danger hidden">لعبة جديدة من البداية</button>
    </div>
  </div>

  <script>
    // --- نظام الموسيقى الخاصة لكل مرحلة + التحكم بالصوت والضغط ---
    // تأكد من رفع الملفات بنفس الأسماء في المجلد الرئيسي للمستودع:
    // night.mp3  -> موسيقى الليل (تتكرر تلقائياً طوال الليل)
    // day.mp3    -> موسيقى الصباح والنهار (تتكرر تلقائياً طوال الصباح والنقاش)
    // vote.mp3   -> موسيقى التصويت (تتكرر تلقائياً طوال التصويت)
    // click.mp3  -> صوت ضغط ناعم (اختياري؛ إذا ما رفعته لن يسبب خطأ)

    let musicMuted = false;
    let musicVolume = 0.8;
    let clickSoundEnabled = true;
    let currentMusicMode = "day"; // "night" | "day" | "vote"

    const phaseTracks = {
      night: new Audio("night.mp3"),
      day: new Audio("day.mp3"),
      vote: new Audio("vote.mp3")
    };

    Object.values(phaseTracks).forEach(track => {
      track.loop = true;
      track.preload = "auto";
      track.volume = musicVolume;
      track.muted = musicMuted;
      track.addEventListener("error", () => {});
    });

    const clickTrack = new Audio("click.mp3");
    clickTrack.preload = "auto";
    clickTrack.addEventListener("error", () => {});

    const modeArabicNames = {
      night: "الليل",
      day: "الصباح والنهار",
      vote: "التصويت"
    };

    function updateStatusLabel() {
      const el = document.getElementById("musicModeStatus");
      const label = modeArabicNames[currentMusicMode] || "الصباح والنهار";
      if (musicMuted || musicVolume <= 0) {
        el.textContent = `موسيقى المرحلة: ${label} (مطفأة)`;
      } else {
        el.textContent = `موسيقى المرحلة: ${label} (مستمرة)`;
      }
    }

    function applyAudioSettings() {
      const effectiveMuted = musicMuted || musicVolume <= 0;
      Object.values(phaseTracks).forEach(track => {
        track.volume = musicVolume;
        track.muted = effectiveMuted;
      });
      clickTrack.volume = Math.max(0.2, Math.min(1, musicVolume || 0.8));
      clickTrack.muted = !clickSoundEnabled;
      updateStatusLabel();
    }

    function playPhaseMusic(mode) {
      currentMusicMode = mode;
      applyAudioSettings();

      Object.entries(phaseTracks).forEach(([key, track]) => {
        if (key !== mode) {
          track.pause();
          track.currentTime = 0;
        }
      });

      const targetTrack = phaseTracks[mode];
      if (!targetTrack || musicMuted || musicVolume <= 0) return;

      if (targetTrack.paused) {
        targetTrack.play().catch(() => {});
      }
    }

    function playClickSound() {
      if (!clickSoundEnabled) return;
      try {
        clickTrack.currentTime = 0;
        clickTrack.play().catch(() => {});
      } catch (e) {}
    }

    // عند أول لمسة/ضغطة على الصفحة، نحاول تشغيل موسيقى المرحلة الحالية إذا كانت متوقفة بسبب قيود المتصفح
    document.addEventListener("pointerdown", () => {
      const activeTrack = phaseTracks[currentMusicMode];
      if (activeTrack && activeTrack.paused && !musicMuted && musicVolume > 0) {
        activeTrack.play().catch(() => {});
      }
    }, { passive: true });

    function updateMusicUI() {
      const pct = musicMuted ? 0 : Math.round(musicVolume * 100);
      document.getElementById("musicValueText").textContent = `${pct}%`;
      document.getElementById("quickMusicLabel").textContent = musicMuted ? "مطفأة" : `${pct}%`;
      document.getElementById("musicSlider").value = pct;
      document.getElementById("musicMuteBtn").textContent = musicMuted ? "تشغيل الموسيقى" : "إيقاف الموسيقى";

      const clickBtn = document.getElementById("clickSoundToggle");
      clickBtn.textContent = clickSoundEnabled ? "شغال" : "مطفأ";
      clickBtn.className = "toggle-btn " + (clickSoundEnabled ? "success" : "secondary");
      applyAudioSettings();
    }

    // --- الألوان والخلفيات حسب المرحلة ---
    const colorOptions = {
      night: [
        { id: 1, name: "أزرق ليلي غامق", hex: "#09162e" },
        { id: 2, name: "بنفسجي ليلي", hex: "#231242" }
      ],
      day: [
        { id: 1, name: "أزرق نهاري واضح", hex: "#194878" },
        { id: 2, name: "سماوي دافئ", hex: "#1f5f6b" }
      ],
      vote: [
        { id: 1, name: "أحمر تصويت واضح", hex: "#7d1924" },
        { id: 2, name: "برتقالي قرمزي", hex: "#853414" }
      ]
    };

    const bgConfig = {
      enabled: true,
      night: 1,
      day: 1,
      vote: 1
    };

    let currentPhase = "day";

    function getPhaseColor(phase) {
      const list = colorOptions[phase] || colorOptions.day;
      const chosen = list.find(item => item.id === bgConfig[phase]) || list[0];
      return chosen.hex;
    }

    function applyPhaseBackground(phase) {
      currentPhase = phase;
      const hexColor = getPhaseColor(phase);
      document.body.style.backgroundColor = hexColor;
      document.body.classList.remove("has-bg-image");
      document.body.style.backgroundImage = "none";

      if (!bgConfig.enabled) return;

      const idx = bgConfig[phase] || 1;
      const chosenFile = `bg-${phase}-${idx}.jpg`;

      const img = new Image();
      img.onload = () => {
        if (currentPhase === phase && bgConfig.enabled) {
          document.body.style.backgroundImage = `url('${chosenFile}')`;
          document.body.classList.add("has-bg-image");
        }
      };
      img.onerror = () => {
        if (currentPhase === phase) {
          document.body.style.backgroundImage = "none";
          document.body.classList.remove("has-bg-image");
        }
      };
      img.src = chosenFile;
    }

    function buildColorChoiceButtons(containerId, phase) {
      const container = document.getElementById(containerId);
      container.innerHTML = "";
      colorOptions[phase].forEach(opt => {
        const btn = document.createElement("button");
        btn.type = "button";
        const isSelected = bgConfig[phase] === opt.id;
        btn.className = "opt-btn " + (isSelected ? "selected" : "secondary");
        btn.innerHTML = `<span class="color-dot" style="background:${opt.hex}"></span><span>${opt.name}</span>`;
        btn.onclick = () => {
          playClickSound();
          bgConfig[phase] = opt.id;
          buildColorChoiceButtons(containerId, phase);
          if (currentPhase === phase) {
            applyPhaseBackground(phase);
          }
        };
        container.appendChild(btn);
      });
    }

    buildColorChoiceButtons("nightColorChoices", "night");
    buildColorChoiceButtons("dayColorChoices", "day");
    buildColorChoiceButtons("voteColorChoices", "vote");

    // --- إعدادات الأدوار واللاعبين ---
    let selectedCount = 6;
    let selectedMafiaCount = 2;
    let roleToggles = {
      detective: true,
      doctor: true,
      soldier: true,
      spy: true
    };
    let discussionMinutes = 5;
    let players = [];
    let dayNumber = 1;

    let roleRevealIndex = 0;
    let nightIndex = 0;
    let voterIndex = 0;

    let nightData = {
      mafiaTargetId: null,
      mafiaChosenById: null,
      doctorTargetId: null,
      spyTargetId: null
    };

    let votes = {};
    let citizenInterval = null;
    let discussionInterval = null;
    let remainingDiscussionSeconds = 300;
    let previousScreenKey = "count";

    const screens = {
      settings: document.getElementById("settingsScreen"),
      count: document.getElementById("countScreen"),
      names: document.getElementById("namesScreen"),
      revealRoles: document.getElementById("revealRolesScreen"),
      night: document.getElementById("nightScreen"),
      morning: document.getElementById("morningScreen"),
      discussion: document.getElementById("discussionScreen"),
      voteResult: document.getElementById("voteResultScreen")
    };

    function showScreen(key) {
      Object.values(screens).forEach(s => s.classList.add("hidden"));
      screens[key].classList.remove("hidden");
    }

    document.getElementById("openSettingsBtn").onclick = () => {
      playClickSound();
      for (const key of Object.keys(screens)) {
        if (key !== "settings" && !screens[key].classList.contains("hidden")) {
          previousScreenKey = key;
          break;
        }
      }
      showScreen("settings");
    };

    document.getElementById("closeSettingsBtn").onclick = () => {
      playClickSound();
      applyPhaseBackground(currentPhase);
      showScreen(previousScreenKey);
    };

    document.getElementById("musicSlider").oninput = (e) => {
      const val = parseInt(e.target.value, 10);
      musicVolume = val / 100;
      if (val > 0) musicMuted = false;
      updateMusicUI();
      playPhaseMusic(currentMusicMode);
    };

    document.getElementById("musicMuteBtn").onclick = () => {
      musicMuted = !musicMuted;
      if (!musicMuted && musicVolume === 0) musicVolume = 0.8;
      updateMusicUI();
      if (!musicMuted) {
        playClickSound();
        playPhaseMusic(currentMusicMode);
      }
    };

    document.getElementById("quickMusicBtn").onclick = () => {
      musicMuted = !musicMuted;
      if (!musicMuted && musicVolume === 0) musicVolume = 0.8;
      updateMusicUI();
      if (!musicMuted) {
        playClickSound();
        playPhaseMusic(currentMusicMode);
      }
    };

    document.getElementById("clickSoundToggle").onclick = () => {
      clickSoundEnabled = !clickSoundEnabled;
      updateMusicUI();
      if (clickSoundEnabled) playClickSound();
    };

    document.getElementById("bgEnabledToggle").onclick = (e) => {
      playClickSound();
      bgConfig.enabled = !bgConfig.enabled;
      e.target.textContent = bgConfig.enabled ? "مفعّل" : "مطفأ";
      e.target.className = "toggle-btn " + (bgConfig.enabled ? "success" : "secondary");
      applyPhaseBackground(currentPhase);
    };

    const countButtonsEl = document.getElementById("countButtons");
    for (let n = 4; n <= 12; n++) {
      const btn = document.createElement("button");
      btn.type = "button";
      btn.textContent = `${n} لاعبين`;
      btn.className = "count-btn" + (n === selectedCount ? " selected" : "");
      btn.onclick = () => {
        playClickSound();
        selectedCount = n;
        [...countButtonsEl.children].forEach(b => b.classList.remove("selected"));
        btn.classList.add("selected");
        validateSetup();
      };
      countButtonsEl.appendChild(btn);
    }

    document.querySelectorAll("#mafiaCountButtons button").forEach(btn => {
      btn.onclick = () => {
        playClickSound();
        selectedMafiaCount = parseInt(btn.getAttribute("data-mafia"), 10);
        document.querySelectorAll("#mafiaCountButtons button").forEach(b => b.classList.remove("selected"));
        btn.classList.add("selected");
        validateSetup();
      };
    });

    function setupRoleToggle(id, roleKey) {
      const btn = document.getElementById(id);
      btn.onclick = () => {
        playClickSound();
        roleToggles[roleKey] = !roleToggles[roleKey];
        btn.textContent = roleToggles[roleKey] ? "مفعّل" : "مطفأ";
        btn.className = "toggle-btn " + (roleToggles[roleKey] ? "success" : "secondary");
        validateSetup();
      };
    }

    setupRoleToggle("toggleDetective", "detective");
    setupRoleToggle("toggleDoctor", "doctor");
    setupRoleToggle("toggleSoldier", "soldier");
    setupRoleToggle("toggleSpy", "spy");

    document.getElementById("timerSelect").onchange = () => {
      playClickSound();
    };

    function validateSetup() {
      const warnEl = document.getElementById("setupWarningBox");
      if (selectedMafiaCount >= selectedCount) {
        warnEl.innerHTML = "عدد المافيا لازم يكون أقل من عدد اللاعبين حتى تبقى الجولة قابلة للعب.";
        warnEl.classList.remove("hidden");
        return false;
      }
      warnEl.classList.add("hidden");
      return true;
    }

    document.getElementById("toNamesBtn").onclick = () => {
      playClickSound();
      if (!validateSetup()) return;
      const val = parseInt(document.getElementById("timerSelect").value, 10);
      discussionMinutes = (val >= 3 && val <= 7) ? val : 5;
      buildNameInputs(selectedCount);
      showScreen("names");
    };

    document.getElementById("backToCountBtn").onclick = () => {
      playClickSound();
      showScreen("count");
    };

    function buildNameInputs(count) {
      const container = document.getElementById("namesInputs");
      container.innerHTML = "";
      for (let i = 0; i < count; i++) {
        const div = document.createElement("div");
        div.className = "input-group";
        div.innerHTML = `
          <label for="pName${i}">اللاعب ${i + 1}</label>
          <input type="text" id="pName${i}" placeholder="اكتب اسم اللاعب ${i + 1}" />
        `;
        container.appendChild(div);
      }
    }

    function shuffle(arr) {
      const copy = [...arr];
      for (let i = copy.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [copy[i], copy[j]] = [copy[j], copy[i]];
      }
      return copy;
    }

    function assignRoles(count) {
      const pool = [];
      const mafiaToAdd = Math.min(selectedMafiaCount, count - 1);
      for (let i = 0; i < mafiaToAdd; i++) pool.push("mafia");

      if (roleToggles.detective && pool.length < count) pool.push("detective");
      if (roleToggles.doctor && pool.length < count) pool.push("doctor");
      if (roleToggles.soldier && pool.length < count) pool.push("soldier");
      if (roleToggles.spy && pool.length < count) pool.push("spy");

      while (pool.length < count) {
        pool.push("citizen");
      }

      return shuffle(pool);
    }

    function getRoleArabicName(role) {
      const map = {
        mafia: "المافيا",
        detective: "الشرطي",
        doctor: "الدكتور",
        spy: "الجاسوس",
        soldier: "الجندي",
        citizen: "المواطن"
      };
      return map[role] || role;
    }

    function getRoleDescription(role) {
      const map = {
        mafia: "وظيفتك قتل لاعب كل ليلة بالتنسيق مع أعضاء المافيا. فقط أول مافيا حي يملك زر القتل، وإذا مات ينتقل حق القتل للمافيا التالي.",
        detective: "وظيفتك كل ليلة التحقيق مع لاعب لمعرفة هل هو من أعضاء المافيا أم لا.",
        doctor: "وظيفتك كل ليلة اختيار شخص لحمايته من قتل المافيا (ويمكنك اختيار أي لاعب حتى لو كان من المافيا).",
        spy: "وظيفتك حزر أحد أعضاء المافيا لتنضم إليهم قبل موتك. إذا حققت الجندي فسيعرف هويتك في ليلته أو الليلة التالية. ولا يمكنك القتل إلا بعد موت كل أعضاء المافيا الأصليين.",
        soldier: "إذا أطلقت عليك المافيا فلن تموت فوراً؛ ستقاوم في الصباح وتموت بنهاية اليوم التالي بعد التصويت. وإذا حققك الجاسوس فستُبلّغ به.",
        citizen: "مواطن بدون قدرة ليلية؛ تنتظر 3 ثوانٍ في دورك بالليل ثم تضغط التالي."
      };
      return map[role] || "";
    }

    document.getElementById("startGameBtn").onclick = () => {
      playClickSound();
      const rolesPool = assignRoles(selectedCount);
      players = [];
      for (let i = 0; i < selectedCount; i++) {
        const raw = document.getElementById(`pName${i}`).value.trim();
        const name = raw || `اللاعب ${i + 1}`;
        players.push({
          id: i,
          name,
          role: rolesPool[i],
          alive: true,
          spyJoinedMafia: false,
          soldierShotNight: null,
          soldierDiedEndOfDay: false,
          soldierKnownBySpy: false,
          pendingSpyAlertToSoldier: null
        });
      }

      dayNumber = 1;
      roleRevealIndex = 0;
      playPhaseMusic("day");
      prepareRoleRevealTurn();
      showScreen("revealRoles");
    };

    function prepareRoleRevealTurn() {
      const p = players[roleRevealIndex];
      document.getElementById("roleStepBadge").textContent = `معرفة الوظيفة (${roleRevealIndex + 1} من ${players.length})`;
      document.getElementById("rolePlayerName").textContent = p.name;
      document.getElementById("rolePassText").textContent = `مرّر الهاتف إلى (${p.name}) فقط، ثم اضغط كلمة كشف.`;
      document.getElementById("roleDetailsBox").classList.add("hidden");
      document.getElementById("nextAfterRoleBtn").classList.add("hidden");
      document.getElementById("showRoleBtn").classList.remove("hidden");
      document.getElementById("roleExtraInfo").innerHTML = "";
    }

    document.getElementById("showRoleBtn").onclick = () => {
      playClickSound();
      const p = players[roleRevealIndex];
      document.getElementById("roleNameDisplay").textContent = getRoleArabicName(p.role);
      document.getElementById("roleDescDisplay").textContent = getRoleDescription(p.role);

      let extraHtml = "";
      if (p.role === "mafia") {
        const teammates = players.filter(m => m.role === "mafia" && m.id !== p.id);
        if (teammates.length > 0) {
          extraHtml = `<div class="alert-box"><strong>أعضاء المافيا معك:</strong> ${teammates.map(t => t.name).join("، ")}</div>`;
        } else {
          extraHtml = `<div class="alert-box"><strong>أنت المافيا الوحيد في هذه الجولة.</strong></div>`;
        }
      }

      document.getElementById("roleExtraInfo").innerHTML = extraHtml;
      document.getElementById("roleDetailsBox").classList.remove("hidden");
      document.getElementById("showRoleBtn").classList.add("hidden");
      document.getElementById("nextAfterRoleBtn").classList.remove("hidden");
      document.getElementById("nextAfterRoleBtn").textContent =
        roleRevealIndex < players.length - 1 ? "التالي (اللاعب التالي)" : "التالي (بدء الليل)";
    };

    document.getElementById("nextAfterRoleBtn").onclick = () => {
      playClickSound();
      roleRevealIndex++;
      if (roleRevealIndex < players.length) {
        prepareRoleRevealTurn();
      } else {
        startNight();
      }
    };

    function getAliveMafia() {
      return players.filter(p => p.alive && (p.role === "mafia" || (p.role === "spy" && p.spyJoinedMafia)));
    }

    function getActiveKillerMafia() {
      const originalAlive = players.filter(p => p.alive && p.role === "mafia");
      if (originalAlive.length > 0) return originalAlive[0];
      const joinedSpy = players.find(p => p.alive && p.role === "spy" && p.spyJoinedMafia);
      return joinedSpy || null;
    }

    function startNight() {
      applyPhaseBackground("night");
      playPhaseMusic("night");
      nightData = {
        mafiaTargetId: null,
        mafiaChosenById: null,
        doctorTargetId: null,
        spyTargetId: null
      };
      nightIndex = 0;
      showScreen("night");
      prepareNightTurn();
    }

    function prepareNightTurn() {
      clearInterval(citizenInterval);
      const p = players[nightIndex];
      document.getElementById("nightBadge").textContent = `الليلة ${dayNumber} • الدور ${nightIndex + 1} من ${players.length}`;
      document.getElementById("nightPlayerName").textContent = p.name;
      document.getElementById("nightActionBox").classList.add("hidden");
      document.getElementById("citizenWaitBox").classList.add("hidden");
      document.getElementById("nextNightPlayerBtn").classList.add("hidden");
      document.getElementById("useAbilityBtn").classList.remove("hidden");

      if (!p.alive) {
        document.getElementById("nightPassText").textContent = `${p.name} خارج اللعبة (متوفى). اضغط التالي لتمرير الهاتف.`;
        document.getElementById("useAbilityBtn").classList.add("hidden");
        document.getElementById("nextNightPlayerBtn").classList.remove("hidden");
        document.getElementById("nextNightPlayerBtn").textContent =
          nightIndex < players.length - 1 ? "التالي" : "الانتقال إلى الصباح";
        return;
      }

      document.getElementById("nightPassText").textContent = `مرّر الهاتف إلى (${p.name}) فقط، ثم اضغط استعمال القدرة.`;
    }

    document.getElementById("useAbilityBtn").onclick = () => {
      playClickSound();
      const p = players[nightIndex];
      document.getElementById("useAbilityBtn").classList.add("hidden");
      const actionBox = document.getElementById("nightActionBox");
      actionBox.innerHTML = "";

      if (p.role === "citizen") {
        const waitBox = document.getElementById("citizenWaitBox");
        const countEl = document.getElementById("citizenCountdown");
        const nextBtn = document.getElementById("nextNightPlayerBtn");
        let sec = 3;
        countEl.textContent = sec;
        waitBox.classList.remove("hidden");
        nextBtn.classList.remove("hidden");
        nextBtn.disabled = true;
        nextBtn.textContent =
          nightIndex < players.length - 1 ? "التالي (انتظر 3 ثوانٍ)" : "الانتقال إلى الصباح (انتظر 3 ثوانٍ)";

        citizenInterval = setInterval(() => {
          sec--;
          countEl.textContent = Math.max(0, sec);
          if (sec <= 0) {
            clearInterval(citizenInterval);
            nextBtn.disabled = false;
            nextBtn.textContent =
              nightIndex < players.length - 1 ? "التالي" : "الانتقال إلى الصباح";
          }
        }, 1000);
        return;
      }

      if (p.role === "mafia" || (p.role === "spy" && p.spyJoinedMafia)) {
        const mafiaTeam = getAliveMafia();
        const activeKiller = getActiveKillerMafia();
        const teammates = mafiaTeam.filter(m => m.id !== p.id);

        let infoHtml = `<p><strong>أنت من فريق المافيا.</strong></p>`;
        if (teammates.length > 0) {
          infoHtml += `<div class="alert-box"><strong>أعضاء المافيا معك:</strong> ${teammates.map(t => t.name).join("، ")}</div>`;
        }
        if (nightData.mafiaTargetId !== null) {
          const chosenTarget = players.find(pl => pl.id === nightData.mafiaTargetId);
          const chooser = players.find(pl => pl.id === nightData.mafiaChosenById);
          infoHtml += `<div class="alert-box"><strong>اختيار المافيا للقتل هذه الليلة:</strong> ${chosenTarget ? chosenTarget.name : ""} ${chooser ? `(اختاره ${chooser.name})` : ""}</div>`;
        }

        actionBox.innerHTML = infoHtml;
        actionBox.classList.remove("hidden");

        if (activeKiller && activeKiller.id === p.id) {
          const title = document.createElement("p");
          title.innerHTML = "<strong>أنت المسؤول عن تنفيذ القتل هذه الليلة — اختر ضحية:</strong>";
          actionBox.appendChild(title);

          players.filter(target => target.alive).forEach(target => {
            const btn = document.createElement("button");
            btn.type = "button";
            btn.className = "danger" + (nightData.mafiaTargetId === target.id ? " selected" : "");
            btn.textContent = `قتل ${target.name}`;
            btn.onclick = () => {
              playClickSound();
              nightData.mafiaTargetId = target.id;
              nightData.mafiaChosenById = p.id;
              [...actionBox.querySelectorAll("button")].forEach(b => b.classList.remove("selected"));
              btn.classList.add("selected");
              enableNightNext();
            };
            actionBox.appendChild(btn);
          });
        } else {
          const note = document.createElement("p");
          note.textContent = activeKiller
            ? `حق القتل هذه الليلة بيد (${activeKiller.name}). يمكنك الاطلاع على الخيارات ثم الضغط على التالي.`
            : "لا يوجد قاتل نشط حالياً.";
          actionBox.appendChild(note);
          enableNightNext();
        }
        return;
      }

      if (p.role === "detective") {
        actionBox.innerHTML = `<p><strong>التحقيق الليلي:</strong> اختر لاعباً لمعرفة هل هو من أعضاء المافيا أم لا.</p>`;
        actionBox.classList.remove("hidden");

        const resultDiv = document.createElement("div");
        actionBox.appendChild(resultDiv);

        players.filter(target => target.alive && target.id !== p.id).forEach(target => {
          const btn = document.createElement("button");
          btn.type = "button";
          btn.className = "secondary";
          btn.textContent = `التحقيق مع ${target.name}`;
          btn.onclick = () => {
            playClickSound();
            const isMafiaForDetective = (target.role === "mafia");
            resultDiv.innerHTML = isMafiaForDetective
              ? `<div class="warn-box"><strong>نتيجة التحقيق:</strong> (${target.name}) <strong>مافيا</strong>.</div>`
              : `<div class="alert-box"><strong>نتيجة التحقيق:</strong> (${target.name}) <strong>ليس عضواً من أعضاء المافيا</strong>.</div>`;
            [...actionBox.querySelectorAll("button")].forEach(b => b.disabled = true);
            enableNightNext();
          };
          actionBox.appendChild(btn);
        });
        return;
      }

      if (p.role === "doctor") {
        actionBox.innerHTML = `<p><strong>العلاج الليلي:</strong> اختر لاعباً تتوقع أن المافيا ستقتله هذه الليلة لعلاجه.</p>`;
        actionBox.classList.remove("hidden");

        const chosenDiv = document.createElement("div");
        actionBox.appendChild(chosenDiv);

        players.filter(target => target.alive).forEach(target => {
          const btn = document.createElement("button");
          btn.type = "button";
          btn.className = "secondary";
          btn.textContent = `علاج ${target.name}`;
          btn.onclick = () => {
            playClickSound();
            nightData.doctorTargetId = target.id;
            chosenDiv.innerHTML = `<div class="alert-box">اخترت علاج <strong>${target.name}</strong> هذه الليلة.</div>`;
            [...actionBox.querySelectorAll("button")].forEach(b => b.disabled = true);
            enableNightNext();
          };
          actionBox.appendChild(btn);
        });
        return;
      }

      if (p.role === "spy" && !p.spyJoinedMafia) {
        actionBox.innerHTML = `<p><strong>مهمة الجاسوس:</strong> اختر لاعباً لتعرف هل هو مافيا أم لا.</p>`;
        actionBox.classList.remove("hidden");

        const spyResultDiv = document.createElement("div");
        actionBox.appendChild(spyResultDiv);

        players.filter(target => target.alive && target.id !== p.id).forEach(target => {
          const btn = document.createElement("button");
          btn.type = "button";
          btn.className = "secondary";
          btn.textContent = `فحص ${target.name}`;
          btn.onclick = () => {
            playClickSound();
            nightData.spyTargetId = target.id;
            if (target.role === "mafia") {
              p.spyJoinedMafia = true;
              spyResultDiv.innerHTML = `<div class="alert-box"><strong>أحسنت!</strong> (${target.name}) من المافيا، وقد انضممت للمافيا سرياً وسيعرفك أعضاء المافيا في دورهم الليلي.</div>`;
            } else if (target.role === "soldier") {
              target.soldierKnownBySpy = true;
              target.pendingSpyAlertToSoldier = `تم التحقيق من قبل الجاسوس (${p.name}) في الليلة ${dayNumber}.`;
              spyResultDiv.innerHTML = `<div class="warn-box"><strong>تنبيه:</strong> (${target.name}) هو الجندي وليس مافيا، وسيعرف الجندي أنك حققته.</div>`;
            } else {
              spyResultDiv.innerHTML = `<div class="alert-box"><strong>نتيجة الفحص:</strong> (${target.name}) ليس من المافيا.</div>`;
            }
            [...actionBox.querySelectorAll("button")].forEach(b => b.disabled = true);
            enableNightNext();
          };
          actionBox.appendChild(btn);
        });
        return;
      }

      if (p.role === "soldier") {
        let soldierHtml = `<p><strong>أنت الجندي.</strong></p>`;
        if (p.pendingSpyAlertToSoldier) {
          soldierHtml += `<div class="warn-box"><strong>إشعار مهم:</strong> ${p.pendingSpyAlertToSoldier}</div>`;
          p.pendingSpyAlertToSoldier = null;
        } else {
          soldierHtml += `<div class="alert-box">لم يقم الجاسوس بالتحقيق معك حتى الآن.</div>`;
        }
        actionBox.innerHTML = soldierHtml;
        actionBox.classList.remove("hidden");
        enableNightNext();
      }
    };

    function enableNightNext() {
      const nextBtn = document.getElementById("nextNightPlayerBtn");
      nextBtn.classList.remove("hidden");
      nextBtn.disabled = false;
      nextBtn.textContent =
        nightIndex < players.length - 1 ? "التالي" : "الانتقال إلى الصباح";
    }

    document.getElementById("nextNightPlayerBtn").onclick = () => {
      playClickSound();
      clearInterval(citizenInterval);
      nightIndex++;
      if (nightIndex < players.length) {
        prepareNightTurn();
      } else {
        resolveNightAndShowMorning();
      }
    };

    function resolveNightAndShowMorning() {
      applyPhaseBackground("day");
      playPhaseMusic("day");
      document.getElementById("morningBadge").textContent = `صباح اليوم ${dayNumber}`;
      const reportsEl = document.getElementById("morningReports");
      reportsEl.innerHTML = "";

      const messages = [];

      if (nightData.mafiaTargetId !== null) {
        const target = players.find(p => p.id === nightData.mafiaTargetId);
        const isHealedByDoctor = (nightData.doctorTargetId === target.id);

        if (isHealedByDoctor) {
          messages.push({
            type: "alert",
            text: "لم يمت أي لاعب هذه الليلة بسبب علاج الطبيب."
          });
        } else if (target.role === "soldier") {
          target.soldierShotNight = dayNumber;
          messages.push({
            type: "alert",
            text: "قاوم الجندي الرصاص هذه الليلة ولم يمت فوراً."
          });
        } else {
          target.alive = false;
          messages.push({
            type: "warn",
            text: `مات اللاعب (${target.name}) بسبب المافيا.`
          });
        }
      } else {
        messages.push({
          type: "alert",
          text: "لم يمت أي لاعب هذه الليلة."
        });
      }

      messages.forEach(m => {
        const div = document.createElement("div");
        div.className = m.type === "warn" ? "warn-box" : "alert-box";
        div.innerHTML = m.text;
        reportsEl.appendChild(div);
      });

      showScreen("morning");
    }

    document.getElementById("toDiscussionBtn").onclick = () => {
      playClickSound();
      startDiscussionPhase();
    };

    function startDiscussionPhase() {
      applyPhaseBackground("day");
      playPhaseMusic("day");
      document.getElementById("dayBadge").textContent = `اليوم ${dayNumber} • وقت النقاش`;
      document.getElementById("votingSection").classList.add("hidden");
      document.getElementById("openVotingNowBtn").classList.remove("hidden");
      remainingDiscussionSeconds = discussionMinutes * 60;
      updateDiscussionTimerDisplay();
      showScreen("discussion");

      clearInterval(discussionInterval);
      discussionInterval = setInterval(() => {
        remainingDiscussionSeconds--;
        updateDiscussionTimerDisplay();
        if (remainingDiscussionSeconds <= 0) {
          clearInterval(discussionInterval);
          beginVotingProcess();
        }
      }, 1000);
    }

    function updateDiscussionTimerDisplay() {
      const m = String(Math.floor(remainingDiscussionSeconds / 60)).padStart(2, "0");
      const s = String(remainingDiscussionSeconds % 60).padStart(2, "0");
      document.getElementById("discussionTimer").textContent = `${m}:${s}`;
    }

    document.getElementById("openVotingNowBtn").onclick = () => {
      playClickSound();
      clearInterval(discussionInterval);
      beginVotingProcess();
    };

    function beginVotingProcess() {
      applyPhaseBackground("vote");
      playPhaseMusic("vote");
      document.getElementById("openVotingNowBtn").classList.add("hidden");
      document.getElementById("votingSection").classList.remove("hidden");
      votes = {};
      voterIndex = 0;
      prepareVoterTurn();
    }

    function prepareVoterTurn() {
      while (voterIndex < players.length && !players[voterIndex].alive) {
        voterIndex++;
      }

      if (voterIndex >= players.length) {
        finishVotingAndShowResult();
        return;
      }

      const voter = players[voterIndex];
      document.getElementById("voterPrompt").textContent =
        `دور (${voter.name}) للتصويت سراً — مرّر الهاتف إليه فقط ثم اضغط إظهار خيارات التصويت.`;
      document.getElementById("revealVoteOptionsBtn").classList.remove("hidden");
      const choicesEl = document.getElementById("voteChoices");
      choicesEl.classList.add("hidden");
      choicesEl.innerHTML = "";
    }

    document.getElementById("revealVoteOptionsBtn").onclick = () => {
      playClickSound();
      const voter = players[voterIndex];
      document.getElementById("revealVoteOptionsBtn").classList.add("hidden");
      const choicesEl = document.getElementById("voteChoices");
      choicesEl.innerHTML = `<p class="center">اختر لاعباً للتصويت ضده أو اختر تخطي (سكيب):</p>`;

      players.filter(p => p.alive).forEach(candidate => {
        const btn = document.createElement("button");
        btn.type = "button";
        btn.className = "danger";
        btn.textContent = `تصويت ضد: ${candidate.name}`;
        btn.onclick = () => {
          playClickSound();
          votes[voter.id] = candidate.id;
          voterIndex++;
          prepareVoterTurn();
        };
        choicesEl.appendChild(btn);
      });

      const skipBtn = document.createElement("button");
      skipBtn.type = "button";
      skipBtn.className = "secondary";
      skipBtn.textContent = "تخطي التصويت (سكيب)";
      skipBtn.onclick = () => {
        playClickSound();
        votes[voter.id] = "skip";
        voterIndex++;
        prepareVoterTurn();
      };
      choicesEl.appendChild(skipBtn);

      choicesEl.classList.remove("hidden");
    };

    function finishVotingAndShowResult() {
      applyPhaseBackground("day");
      playPhaseMusic("day");
      let skipCount = 0;
      const tally = {};

      Object.values(votes).forEach(choice => {
        if (choice === "skip") {
          skipCount++;
        } else {
          tally[choice] = (tally[choice] || 0) + 1;
        }
      });

      let maxPlayerVotes = 0;
      let topCandidates = [];

      Object.entries(tally).forEach(([idStr, count]) => {
        const id = parseInt(idStr, 10);
        if (count > maxPlayerVotes) {
          maxPlayerVotes = count;
          topCandidates = [id];
        } else if (count === maxPlayerVotes && count > 0) {
          topCandidates.push(id);
        }
      });

      const resultBox = document.getElementById("voteResultBox");
      let voteMessage = "";
      let voteBoxClass = "alert-box";

      if (maxPlayerVotes === 0 && skipCount === 0) {
        voteMessage = "لم يتم تسجيل أي أصوات.";
      } else if (skipCount > maxPlayerVotes) {
        voteMessage = "تم تأجيل التصويت ولا يموت أحد.";
      } else if (topCandidates.length > 1 || (topCandidates.length === 1 && skipCount === maxPlayerVotes)) {
        voteMessage = "تم تعادل التصويت ولا يموت أحد.";
      } else {
        const eliminated = players.find(p => p.id === topCandidates[0]);
        if (eliminated) {
          eliminated.alive = false;
          voteMessage = `تم قتل اللاعب (${eliminated.name}) بسبب التصويت.`;
          voteBoxClass = "warn-box";
        }
      }

      resultBox.innerHTML = `<div class="${voteBoxClass}"><strong>نتيجة التصويت:</strong> ${voteMessage}</div>`;

      const soldierEndDayBox = document.getElementById("soldierEndDayBox");
      soldierEndDayBox.innerHTML = "";

      const delayedSoldier = players.find(
        p => p.role === "soldier" && p.alive && p.soldierShotNight !== null && p.soldierShotNight < dayNumber
      );

      if (delayedSoldier) {
        delayedSoldier.alive = false;
        delayedSoldier.soldierDiedEndOfDay = true;
        soldierEndDayBox.innerHTML = `
          <div class="warn-box">
            <strong>نهاية اليوم:</strong> لم يستطع اللاعب (${delayedSoldier.name}) الذي هو <strong>الجندي</strong> مقاومة الرصاص أكثر فمات.
          </div>
        `;
      }

      const gameOverBox = document.getElementById("gameOverBox");
      gameOverBox.innerHTML = "";
      const nextNightBtn = document.getElementById("nextNightBtn");
      const restartBtn = document.getElementById("fullRestartBtn");

      const aliveMafiaCount = getAliveMafia().length;
      const aliveNonMafiaCount = players.filter(
        p => p.alive && !(p.role === "mafia" || (p.role === "spy" && p.spyJoinedMafia))
      ).length;

      let gameEnded = false;
      if (aliveMafiaCount === 0) {
        gameEnded = true;
        gameOverBox.innerHTML = `<div class="box"><h3>انتهت اللعبة!</h3><p class="center">فاز الأبرياء والمحققون والدكتور بعد القضاء على جميع أعضاء المافيا.</p></div>`;
      } else if (aliveMafiaCount >= aliveNonMafiaCount) {
        gameEnded = true;
        gameOverBox.innerHTML = `<div class="box"><h3>انتهت اللعبة!</h3><p class="center">سيطرت المافيا وفازت بالجولة.</p></div>`;
      }

      if (gameEnded) {
        nextNightBtn.classList.add("hidden");
        restartBtn.classList.remove("hidden");
      } else {
        nextNightBtn.classList.remove("hidden");
        restartBtn.classList.add("hidden");
      }

      showScreen("voteResult");
    }

    document.getElementById("nextNightBtn").onclick = () => {
      playClickSound();
      dayNumber++;
      startNight();
    };

    document.getElementById("fullRestartBtn").onclick = () => {
      playClickSound();
      clearInterval(citizenInterval);
      clearInterval(discussionInterval);
      applyPhaseBackground("day");
      playPhaseMusic("day");
      showScreen("count");
    };

    updateMusicUI();
    applyPhaseBackground("day");
  </script>
</body>
</html>
