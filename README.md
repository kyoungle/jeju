<html lang="ko">
<head>
<meta charset="UTF-8">

<title>행복한 동행, 제주</title>

<meta property="og:type" content="website">
<meta property="og:title" content="행복한 동행, 제주">
<meta property="og:description"
      content="일상을 벗어나 하나님이 주신 쉼을 누리는 제주 1박 2일 여행">
<meta property="og:image"
      content="https://kyoungle.github.io/jeju/jeju_sea.jpge">
<meta property="og:url"
      content="https://kyoungle.github.io/jeju/">

<meta name="twitter:card" content="summary_large_image">
</head>

  <title>행복한 동행, 제주</title>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;800&family=Noto+Sans+KR:wght@300;400;500;700;900&display=swap" rel="stylesheet" />
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" />
  
  <style>
    :root {
      --bg-light: #f9fafb;       
      --white: #ffffff;
      /* 6월 제주 만발한 수국 파스텔 팔레트 */
      --hydrangea-blue-bg: #e3effb;   
      --hydrangea-blue-text: #4a7bb0; 
      --hydrangea-purple-bg: #f3e8ff; 
      --hydrangea-purple-text: #9f7aea; 
      --notice-bg: #fff0f0;       
      --notice-text: #d96a6a;     
      --accent-bg: #fff9eb;       
      --accent-text: #b58938;     
      --text-dark: #2d3748;      
      --text-gray: #626d7f;      
      --shadow-sm: 0 4px 12px rgba(0, 0, 0, 0.03);
      --shadow-md: 0 12px 30px -10px rgba(0, 0, 0, 0.04);
    }

    * { margin: 0; padding: 0; box-sizing: border-box; }

    body {
      font-family: 'Noto Sans KR', sans-serif;
      background: var(--bg-light);
      color: var(--text-dark);
      line-height: 1.6;
      letter-spacing: -0.03em;
    }

    /* ── HERO SECTION ── */
    .hero {
      background: var(--white);
      padding: 90px 24px 60px;
      text-align: center;
      border-bottom: 1px solid #f1f3f5;
    }

    .hero-badge {
      display: inline-block;
      font-size: 13px;
      font-weight: 700;
      color: var(--hydrangea-blue-text);
      background: var(--hydrangea-blue-bg);
      padding: 6px 16px;
      border-radius: 100px;
      margin-bottom: 20px;
      letter-spacing: -0.01em;
    }

    .hero-title {
      font-size: clamp(2.2rem, 7vw, 3.4rem);
      font-weight: 900;
      color: var(--text-dark);
      margin-bottom: 16px;
      line-height: 1.25;
    }

    .hero-date {
      font-family: 'Inter', sans-serif;
      font-size: 1.05rem;
      font-weight: 600;
      color: var(--text-gray);
      margin-bottom: 32px;
    }

    /* ── D-DAY COUNTDOWN ── */
    .countdown-container {
      max-width: 480px;
      margin: 0 auto 36px;
      background: #1e293b; 
      padding: 28px 24px;
      border-radius: 24px;
      box-shadow: 0 12px 24px rgba(30, 41, 59, 0.15);
    }

    .countdown-title {
      font-size: 14px;
      font-weight: 700;
      color: #f1f5f9;
      letter-spacing: 0.05em;
      margin-bottom: 18px;
    }

    .countdown-board { display: flex; justify-content: center; align-items: center; gap: 10px; }

    .cd-box {
      display: flex;
      flex-direction: column;
      align-items: center;
      background: rgba(255, 255, 255, 0.08);
      border: 1px solid rgba(255, 255, 255, 0.1);
      border-radius: 14px;
      width: 72px;
      padding: 12px 0;
    }

    .cd-num { font-family: 'Inter', sans-serif; font-size: 1.8rem; font-weight: 800; color: #ffffff; line-height: 1.2; }
    .cd-unit { font-size: 11px; font-weight: 600; color: #94a3b8; margin-top: 4px; }
    .countdown-message { display: none; font-size: 0.95rem; font-weight: 700; color: #63b3ed; line-height: 1.5; }

    .hero-notice {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      background: var(--notice-bg);
      color: var(--notice-text);
      padding: 10px 24px;
      font-size: 0.9rem;
      font-weight: 700;
      border-radius: 12px;
      margin-bottom: 48px;
      box-shadow: var(--shadow-sm);
    }

    /* ── TRACK NAVIGATION ── */
    .track-nav {
      display: flex;
      gap: 16px;
      justify-content: center;
      max-width: 500px;
      margin: 0 auto;
    }

    .nav-btn {
      flex: 1;
      text-decoration: none;
      padding: 20px 18px;
      border-radius: 20px;
      box-shadow: var(--shadow-md);
      transition: all 0.25s cubic-bezier(0.4, 0, 0.2, 1);
      text-align: center;
    }

    .btn-day1 { background: var(--hydrangea-blue-bg); }
    .btn-day1 .day-label { font-size: 11px; font-weight: 800; color: var(--hydrangea-blue-text); margin-bottom: 4px; display: block; }
    .btn-day1 .day-val { font-size: 1.1rem; font-weight: 800; color: var(--hydrangea-blue-text); }

    .btn-day2 { background: var(--hydrangea-purple-bg); }
    .btn-day2 .day-label { font-size: 11px; font-weight: 800; color: var(--hydrangea-purple-text); margin-bottom: 4px; display: block; }
    .btn-day2 .day-val { font-size: 1.1rem; font-weight: 800; color: var(--hydrangea-purple-text); }

    /* ── SECTION HEADER ── */
    .section-header { padding: 90px 24px 36px; text-align: center; max-width: 800px; margin: 0 auto; }
    .day-tag { font-family: 'Inter', sans-serif; font-size: 13px; font-weight: 800; letter-spacing: 0.08em; padding: 4px 12px; border-radius: 6px; display: inline-block; margin-bottom: 16px; }
    #day1 .day-tag { background: var(--hydrangea-blue-bg); color: var(--hydrangea-blue-text); }
    #day2 .day-tag { background: var(--hydrangea-purple-bg); color: var(--hydrangea-purple-text); }
    .day-date-big { font-size: 2.1rem; font-weight: 900; color: var(--text-dark); margin-bottom: 10px; display: block; }
    .day-subtitle { font-size: 1.05rem; font-weight: 500; color: var(--text-gray); }

    /* ── TIMELINE ── */
    .timeline { max-width: 800px; margin: 0 auto; padding: 0 24px 40px; position: relative; }
    .timeline::before { content: ''; position: absolute; left: 104px; top: 0; bottom: 0; width: 1px; background: #e2e8f0; }
    .timeline-item { display: flex; gap: 24px; margin-bottom: 18px; }
    .tl-time { min-width: 80px; text-align: right; font-family: 'Inter', sans-serif; font-size: 0.95rem; font-weight: 700; color: var(--text-dark); padding-top: 22px; }
    .tl-dot-wrap { display: flex; align-items: flex-start; padding-top: 26px; position: relative; z-index: 1; }
    .tl-dot { width: 8px; height: 8px; border-radius: 50%; background: #cbd5e0; border: 2px solid var(--bg-light); margin-left: -3px; }
    .tl-card { flex: 1; background: var(--white); padding: 24px 28px; border-radius: 24px; border: 1px solid #edf2f7; box-shadow: var(--shadow-sm); cursor: pointer; transition: all 0.25s ease; }
    .tl-card:hover { transform: translateX(4px); box-shadow: var(--shadow-md); }
    #day1 .tl-card { border-left: 4px solid #ccdff2; }
    #day2 .tl-card { border-left: 4px solid #ebdcfc; }
    .tl-card-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 8px; }
    .tl-card-title { font-size: 1.05rem; font-weight: 800; color: var(--text-dark); }
    .badge { font-size: 11px; font-weight: 600; padding: 3px 9px; border-radius: 6px; background: #f7fafc; color: var(--text-gray); border: 1px solid #e2e8f0; }
    .tl-card-body { font-size: 0.9rem; color: var(--text-gray); }
    .tl-card-cost { display: inline-block; margin-top: 12px; font-size: 0.8rem; font-weight: 700; color: #b57d5c; background: #fff6f0; padding: 3px 9px; border-radius: 6px; border: 1px solid #ffdcd1; }

    /* ── ACCOMMODATION ── */
    .accommodation-section { max-width: 800px; margin: 0 auto; padding: 40px 24px 80px; }
    .accom-card { background: var(--accent-bg); border: 1px solid #f3e1be; padding: 44px 24px; text-align: center; border-radius: 28px; box-shadow: var(--shadow-md); transition: all 0.25s ease; cursor: pointer; }
    .accom-card:hover { transform: translateY(-2px); box-shadow: 0 16px 36px -10px rgba(181, 137, 56, 0.15); }
    .accom-card h3 { font-size: 1.6rem; font-weight: 900; color: #725624; margin-bottom: 6px; }
    .accom-card p.sub { font-size: 1rem; font-weight: 600; color: var(--accent-text); margin-bottom: 20px; }
    .accom-card p.desc { color: var(--text-gray); font-size: 0.95rem; margin-bottom: 24px; font-weight: 500; line-height: 1.5; }
    .accom-btn { display: inline-flex; align-items: center; gap: 8px; background: var(--white); color: #725624; padding: 10px 24px; border-radius: 100px; font-weight: 700; font-size: 13px; border: 1px solid #e9d4ae; }

    /* ── SUPPLIES ── */
    .supplies { background: var(--white); padding: 80px 24px; border-top: 1px solid #edf2f7; }
    .supplies-inner { max-width: 800px; margin: 0 auto; }
    .supplies-title { font-size: 1.5rem; font-weight: 900; text-align: center; margin-bottom: 40px; }
    .supplies-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(160px, 1fr)); gap: 12px; }
    .supply-item { background: var(--bg-light); padding: 16px; border-radius: 16px; font-size: 0.9rem; font-weight: 600; color: var(--text-gray); display: flex; align-items: center; gap: 10px; }
    .supply-item.required { background: var(--notice-bg); color: var(--notice-text); }

    /* ── FOOTER ── */
    footer { text-align: center; padding: 50px 24px; background: var(--white); border-top: 1px solid #edf2f7; font-size: 13px; font-weight: 600; color: #a0aec0; }

    /* ── MODAL ── */
    .modal-overlay { display: none; position: fixed; inset: 0; background: rgba(0,0,0,0.3); backdrop-filter: blur(6px); z-index: 1000; align-items: center; justify-content: center; padding: 24px; }
    .modal-overlay.open { display: flex; }
    .modal { background: var(--white); width: 100%; max-width: 460px; border-radius: 28px; padding: 36px; position: relative; box-shadow: 0 25px 60px -15px rgba(0,0,0,0.15); }
    .modal-close { position: absolute; top: 24px; right: 24px; border: none; background: #f7fafc; width: 32px; height: 32px; border-radius: 50%; cursor: pointer; color: var(--text-gray); display: flex; align-items: center; justify-content: center; }

    @media (max-width: 520px) {
      .timeline::before { left: 24px; }
      .tl-time { min-width: auto; text-align: left; padding-left: 45px; position: absolute; padding-top: 0; font-size: 0.8rem; color: var(--text-gray); }
      .tl-dot-wrap { position: absolute; left: 22px; }
      .tl-card { margin-top: 25px; margin-left: 12px; padding: 20px; }
    }
  </style>
</head>
<body>

<header class="hero">
  <div class="hero-badge">예수님과 함께 하는 행복</div>
  <h1 class="hero-title">행복한 동행, 제주</h1>
  <p class="hero-date">2026 . 06 . 10 — 06 . 11</p>

  <div class="countdown-container">
    <div class="countdown-title" id="cd-title">출발까지 남은 시간</div>
    <div class="countdown-board" id="cd-board">
      <div class="cd-box"><span class="cd-num" id="days">00</span><span class="cd-unit">일</span></div>
      <div class="cd-box"><span class="cd-num" id="hours">00</span><span class="cd-unit">시간</span></div>
      <div class="cd-box"><span class="cd-num" id="minutes">00</span><span class="cd-unit">분</span></div>
      <div class="cd-box"><span class="cd-num" id="seconds">00</span><span class="cd-unit">초</span></div>
    </div>
    <div class="countdown-message" id="cd-msg">✨ 은혜 가득한 제주 여정이 시작되었습니다. 할렐루야!</div>
  </div>

  <div class="hero-notice">
    <i class="fa-solid fa-circle-info"></i> 신분증을 반드시 지참해 주세요
  </div>

  <nav class="track-nav">
    <a href="#day1" class="nav-btn btn-day1">
      <span class="day-label">TRACK 01</span>
      <span class="day-val">첫째 날</span>
    </a>
    <a href="#day2" class="nav-btn btn-day2">
      <span class="day-label">TRACK 02</span>
      <span class="day-val">둘째 날</span>
    </a>
  </nav>
</header>

<section id="day1">
  <div class="section-header">
    <span class="day-tag">DAY 01</span>
    <h2 class="day-date-big">6월 10일 (수)</h2>
    <p class="day-subtitle">동해안 줄기를 따라 서귀포로 향하는 길</p>
  </div>

  <div class="timeline">
    <div class="timeline-item">
      <div class="tl-time">06:45</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('flight')">
        <div class="tl-card-header">
          <span class="tl-card-title">김포공항 발 제주행 항공</span>
          <span class="badge">항공</span>
        </div>
        <div class="tl-card-body">하늘길을 지나 제주 국제공항 도착</div>
      </div>
    </div>

    <div class="timeline-item">
      <div class="tl-time">08:30</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('rentcar')">
        <div class="tl-card-header">
          <span class="tl-card-title">제주한라렌트카 차량 인수</span>
          <span class="badge">이동</span>
        </div>
        <div class="tl-card-body">셔틀버스를 통해 차량 차고지로 이동 및 확인</div>
      </div>
    </div>

    <div class="timeline-item">
      <div class="tl-time">09:00</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('woljeong')">
        <div class="tl-card-header">
          <span class="tl-card-title">월정리 해안가 산책</span>
          <span class="badge">명소</span>
        </div>
        <div class="tl-card-body">에메랄드빛 바다와 하얀 모래사장에서의 휴식</div>
      </div>
    </div>

    <div class="timeline-item">
      <div class="tl-time">10:00</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('maze')">
        <div class="tl-card-header">
          <span class="tl-card-title">김녕미로공원 탐방</span>
          <span class="badge">명소</span>
        </div>
        <div class="tl-card-body">랠란디 나무 사이 미로 찾기 체험</div>
        <span class="tl-card-cost">관람료 9,900원</span>
      </div>
    </div>

    <div class="timeline-item">
      <div class="tl-time">11:00</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('lunch1')">
        <div class="tl-card-header">
          <span class="tl-card-title">달이뜨는식탁 오찬</span>
          <span class="badge">식사</span>
        </div>
        <div class="tl-card-body">제주 특색을 담아낸 로컬 양식당</div>
        <span class="tl-card-cost">기본 17,000원</span>
      </div>
    </div>

    <div class="timeline-item">
      <div class="tl-time">12:30</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('seongsan')">
        <div class="tl-card-header">
          <span class="tl-card-title">성산일출봉 지질 탐방</span>
          <span class="badge">명소</span>
        </div>
        <div class="tl-card-body">유네스코 세계자연유산 무료 탐방로 관람</div>
      </div>
    </div>

    <div class="timeline-item">
      <div class="tl-time">14:00</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('railbike')">
        <div class="tl-card-header">
          <span class="tl-card-title">제주 레일바이크 체험</span>
          <span class="badge">체험</span>
        </div>
        <div class="tl-card-body">용눈이오름의 풍광을 철길 위에서 감상</div>
        <span class="tl-card-cost">예약금액 70,000원</span>
      </div>
    </div>

    <div class="timeline-item">
      <div class="tl-time">15:30</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('sangum')">
        <div class="tl-card-header">
          <span class="tl-card-title">산굼부리 분화구 평원</span>
          <span class="badge">명소</span>
        </div>
        <div class="tl-card-body">세계적으로 희귀한 마르형 분화구와 억새밭</div>
        <span class="tl-card-cost">관람료 7,000원</span>
      </div>
    </div>

    <div class="timeline-item">
      <div class="tl-time">16:50</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('bijasup')">
        <div class="tl-card-header">
          <span class="tl-card-title">비자숲 탐방</span>
          <span class="badge">명소</span>
        </div>
        <div class="tl-card-body">천년의 세월이 머문 비자나무 숲길 산책과 명상</div>
        <span class="tl-card-cost">이용료 3,000원</span>
      </div>
    </div>

    <div class="timeline-item">
      <div class="tl-time">19:00</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('olle')">
        <div class="tl-card-header">
          <span class="tl-card-title">서귀포 매일올레시장</span>
          <span class="badge">저녁</span>
        </div>
        <div class="tl-card-body">다양한 야시장 먹거리 탐방 및 자유 석식 시간 (20시까지)</div>
      </div>
    </div>

    <div class="timeline-item">
      <div class="tl-time">20:30</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('accom')">
        <div class="tl-card-header">
          <span class="tl-card-title">숙소 도착 및 미팅</span>
          <span class="badge">숙박</span>
        </div>
        <div class="tl-card-body">체크인 후 하루를 마무리하는 감사와 교제의 시간</div>
      </div>
    </div>
  </div>
</section>

<div class="accommodation-section">
  <div class="accom-card" onclick="openModal('accom')">
    <h3>숙소 정보 안내</h3>
    <p class="sub">(바울교회 독채 숙소)</p>
    <p class="desc">📍 주소: 제주 서귀포시 월라봉로 87-1<br>상세 주소 및 입실 관련 안내 사항을 확인하려면 클릭하세요.</p>
    <div class="accom-btn">
      <i class="fa-solid fa-house-chimney"></i> 숙소 안내 보기
    </div>
  </div>
</div>

<section id="day2">
  <div class="section-header">
    <span class="day-tag">DAY 02</span>
    <h2 class="day-date-big">6월 11일 (목)</h2>
    <p class="day-subtitle">산간 고지를 넘어 공항으로 돌아가는 마침표</p>
  </div>

  <div class="timeline">
    <div class="timeline-item">
      <div class="tl-time">09:00</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('1100')">
        <div class="tl-card-header">
          <span class="tl-card-title">한라산 1100고지 습지</span>
          <span class="badge">명소</span>
        </div>
        <div class="tl-card-body">가장 높은 곳에서 맞이하는 제주의 습지 생태</div>
      </div>
    </div>

    <div class="timeline-item">
      <div class="tl-time">11:00</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('lunch2')">
        <div class="tl-card-header">
          <span class="tl-card-title">도시정원 오찬</span>
          <span class="badge">식사</span>
        </div>
        <div class="tl-card-body">정원 컨셉의 감성 식문화 공간에서의 점심</div>
      </div>
    </div>

    <div class="timeline-item">
      <div class="tl-time">12:00</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('camellia')">
        <div class="tl-card-header">
          <span class="tl-card-title">카멜리아힐 수목원</span>
          <span class="badge">명소</span>
        </div>
        <div class="tl-card-body">수국과 동백이 가득한 테마 정원 산책</div>
        <span class="tl-card-cost">관람료 10,000원</span>
      </div>
    </div>

    <div class="timeline-item">
      <div class="tl-time">14:00</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('dragon')">
        <div class="tl-card-header">
          <span class="tl-card-title">용머리 해안 절벽 탐방</span>
          <span class="badge">명소</span>
        </div>
        <div class="tl-card-body">층층이 쌓인 해안 지층의 경이로움 체험</div>
      </div>
    </div>

    <div class="timeline-item">
      <div class="tl-time">15:30</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('sanyang')">
        <div class="tl-card-header">
          <span class="tl-card-title">산양큰엉곶 원시림</span>
          <span class="badge">명소</span>
        </div>
        <div class="tl-card-body">곶자왈 숲길과 감성 포토존 탐방</div>
        <span class="tl-card-cost">관람료 8,000원</span>
      </div>
    </div>

    <div class="timeline-item">
      <div class="tl-time">16:30</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('pilgrim')">
        <div class="tl-card-header">
          <span class="tl-card-title">순례자의 교회 탐방</span>
          <span class="badge">교회</span>
        </div>
        <div class="tl-card-body">한 사람이 겨우 들어가는 좁은 문, 세상에서 가장 작은 교회에서의 묵상 (이동시간 포함)</div>
      </div>
    </div>

    <div class="timeline-item">
      <div class="tl-time">17:00</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('geumneung')">
        <div class="tl-card-header">
          <span class="tl-card-title">금능해변 산책</span>
          <span class="badge">명소</span>
        </div>
        <div class="tl-card-body">비양도가 정면에 보이는 투명하고 아름다운 해변 산책 (이동시간 포함)</div>
      </div>
    </div>

    <div class="timeline-item">
      <div class="tl-time">17:30</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('foot')">
        <div class="tl-card-header">
          <span class="tl-card-title">1158족욕카페 마무리</span>
          <span class="badge">체험</span>
        </div>
        <div class="tl-card-body">여행의 피로를 편안히 풀어내는 따뜻한 족욕 타임 (18:30까지)</div>
      </div>
    </div>

    <div class="timeline-item">
      <div class="tl-time">18:30</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('return')">
        <div class="tl-card-header">
          <span class="tl-card-title">차량 반납 및 공항 입성</span>
          <span class="badge">이동</span>
        </div>
        <div class="tl-card-body">차량 지정 탁송지 반납 후 셔틀로 공항 이동 (19:30까지)</div>
      </div>
    </div>

    <div class="timeline-item">
      <div class="tl-time">21:15</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('return2')">
        <div class="tl-card-header">
          <span class="tl-card-title">제주공항 발 김포행</span>
          <span class="badge">항공</span>
        </div>
        <div class="tl-card-body">무사 귀가 및 전체 여정 종료</div>
      </div>
    </div>
  </div>
</section>

<section class="supplies">
  <div class="supplies-inner">
    <h2 class="supplies-title">🎒 필수 소지품</h2>
    <div class="supplies-grid">
      <div class="supply-item required"><i class="fa-solid fa-id-card"></i> 신분증 (필수)</div>
      <div class="supply-item"><i class="fa-solid fa-pills"></i> 비상 상비약</div>
      <div class="supply-item"><i class="fa-solid fa-sun"></i> 자외선 차단제</div>
      <div class="supply-item"><i class="fa-solid fa-soap"></i> 세면도구</div>
      <div class="supply-item"><i class="fa-solid fa-shoe-prints"></i> 편한 운동화</div>
      <div class="supply-item"><i class="fa-solid fa-shirt"></i> 얇은 겉옷</div>
      <div class="supply-item"><i class="fa-solid fa-umbrella"></i> 휴대용 우산</div>
    </div>
  </div>
</section>

<footer>
  <p>© 2026 바울교회 제주여행. ALL RIGHTS RESERVED.</p>
</footer>

<div class="modal-overlay" id="modal-overlay" onclick="closeModal(event)">
  <div class="modal">
    <button class="modal-close" onclick="closeModalDirect()"><i class="fa-solid fa-xmark"></i></button>
    <div id="modal-day" class="day-tag" style="margin-bottom:8px">DAY 01</div>
    <h2 id="modal-title" style="font-size:1.35rem; font-weight:800; text-align:left; margin-bottom:12px">제목</h2>
    <p id="modal-time" style="color:var(--hydrangea-blue-text); font-weight:700; margin-bottom:18px; font-size:0.9rem">시간</p>
    <div id="modal-body" class="tl-card-body" style="line-height:1.7;">상세 데이터</div>
  </div>
</div>

<script>
  const targetDate = new Date("2026-06-10T06:45:00").getTime();

  function updateCountdown() {
    const now = new Date().getTime();
    const difference = targetDate - now;
    const cdBoard = document.getElementById("cd-board");
    const cdTitle = document.getElementById("cd-title");
    const cdMsg = document.getElementById("cd-msg");

    if (difference <= 0) {
      clearInterval(timerInterval);
      cdBoard.style.display = "none";
      cdTitle.style.display = "none";
      cdMsg.style.display = "block";
      return;
    }

    const d = Math.floor(difference / (1000 * 60 * 60 * 24));
    const h = Math.floor((difference % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
    const m = Math.floor((difference % (1000 * 60 * 60)) / (1000 * 60));
    const s = Math.floor((difference % (1000 * 60)) / 1000);

    document.getElementById("days").textContent = String(d).padStart(2, '0');
    document.getElementById("hours").textContent = String(h).padStart(2, '0');
    document.getElementById("minutes").textContent = String(m).padStart(2, '0');
    document.getElementById("seconds").textContent = String(s).padStart(2, '0');
  }

  const timerInterval = setInterval(updateCountdown, 1000);
  updateCountdown();

  // 모든 일정 데이터 보관 및 신규 항목 데이터 반영
  const DATA = {
    flight:   { day:'DAY 01', title:'✈ 김포공항 발 제주행 항공기', time:'06:45 – 08:05', body:`출발지: 김포국제공항 (06:45)<br>도착지: 제주국제공항 (08:05)<br>유의사항: 최소 40분 전 공항 도착 필수` },
    rentcar:  { day:'DAY 01', title:'🚗 제주한라렌트카 차량 인수', time:'08:30 – 09:00', body:`위치: 제주시 다호길 126<br>연락처: 064-711-9393<br>셔틀: 공항 5구역 11번 승강장에서 셔틀 탑승` },
    woljeong: { day:'DAY 01', title:'🏖 월정리 해변', time:'09:00 – 09:50', body:`내용: 투명한 해변 산책 및 사진 촬영` },
    maze:     { day:'DAY 01', title:'🌀 김녕미로공원 탐방', time:'10:00 – 10:50', body:`비용: 1인 9,900원<br>내용: 사계절 푸른 상록수 미로에서의 힐링` },
    lunch1:   { day:'DAY 01', title:'🍽 달이뜨는식탁 오찬', time:'11:00 – 12:00', body:`비용: 인당 약 17,000원<br>메뉴: 흑돼지 돈가스 및 파스타` },
    seongsan: { day:'DAY 01', title:'🌋 성산일출봉 지질 탐방', time:'12:30 – 13:30', body:`경로: 무료 탐방로 코스<br>가치: 유네스코 세계자연유산 절경 감상` },
    railbike: { day:'DAY 01', title:'🚴 제주 레일바이크 철길 체험', time:'14:00 – 15:00', body:`비용: 팀당 70,000원<br>구간: 용눈이오름 인근 순환 철길 코스` },
    sangum:   { day:'DAY 01', title:'🌿 산굼부리 천연 분화구', time:'15:30 – 16:30', body:`비용: 1인 7,000원<br>특징: 세계적으로 드문 마르형 평지 분화구` },
    bijasup:  { day:'DAY 01', title:'🌳 비자숲 탐방', time:'16:50 – 17:50', body:`비용: 1인 3,000원<br>내용: 천연기념물로 지정된 비자나무 원시림 산책코스` },
    olle:     { day:'DAY 01', title:'🏮 서귀포 매일올레시장 탐방', time:'19:00 – 20:00', body:`내용: 서귀포 대표 전통시장 야시장 구경 및 개별 자유 석식` },
    accom:    { day:'DAY 01', title:'🏡 숙소 상세 안내', time:'20:30~', body:`<b>📍 주소</b><br>제주 서귀포시 월라봉로 87-1<br><br><b>💡 안내 사항</b><br>바울교회 식구들을 위한 아늑하고 쾌적한 독채 숙소입니다. 도착 후 짐 정리 및 편안한 휴식과 일일 마감 소그룹 교제 시간이 있을 예정입니다.` },
    '1100':   { day:'DAY 02', title:'🏔 한라산 1100고지 습지', time:'09:00 – 10:30', body:`내용: 한라산 중턱 고산 습지 데크길 산책` },
    lunch2:   { day:'DAY 02', title:'🥗 도시정원 서귀포 오찬', time:'11:00 – 12:00', body:`내용: 자연 친화적 공간에서의 정갈한 식사` },
    camellia: { day:'DAY 02', title:'🌸 카멜리아힐 수목원', time:'12:00 – 13:30', body:`비용: 1인 10,000원<br>내용: 수국 정원에서의 단체 사진 촬영 및 힐링 코스` },
    dragon:   { day:'DAY 02', title:'🌊 용머리 해안 사구 절벽', time:'14:00 – 15:00', body:`주의: 당일 만조 기조 또는 파도 상태에 따라 출입 통제 가능성 있음` },
    sanyang:  { day:'DAY 02', title:'🌲 산양큰엉곶 원시림 숲길', time:'15:30 – 16:30', body:`비용: 1인 8,000원<br>특징: 달구지길, 숲속 기차 레일 등 다수의 감성 포토존` },
    pilgrim:  { day:'DAY 02', title:'⛪ 순례자의 교회 탐방', time:'16:30 – 17:00', body:`지번 주소: 제주 서귀포시 대정읍 용수리 2410<br>내용: 주님 앞에 한 걸음 나아가는 은혜롭고 고요한 개인 기도 및 묵상 타임 (이동시간 포함)` },
    geumneung:{ day:'DAY 02', title:'🏖 금능해변 산책', time:'17:00 – 17:30', body:`내용: 백사장과 투명한 바다, 협재와 이어진 제주의 서쪽 명품 해변 걷기 (이동시간 포함)` },
    foot:     { day:'DAY 02', title:'🦶 1158족욕카페 마무리', time:'17:30 – 18:30', body:`체험: 지친 발의 피로를 사르르 풀어내며 여정을 돌아보는 시간` },
    return:   { day:'DAY 02', title:'🚗 차량 반납 및 공항 이동', time:'18:30 – 19:30', body:`장소: 지정 차고지 차량 반납 완료 후 공항행 셔틀버스 탑승` },
    return2:  { day:'DAY 02', title:'✈ 귀경 항공기 탑승', time:'21:15 – 22:30', body:`출발: 제주공항 (21:15)<br>도착: 김포공항 (22:30)` },
  };

  function openModal(key) {
    const d = DATA[key]; if(!d) return;
    const isDay1 = ['flight','rentcar','woljeong','maze','lunch1','seongsan','railbike','sangum','bijasup','olle','accom'].includes(key);
    
    if(isDay1) {
      document.getElementById('modal-day').textContent = 'DAY 01';
      document.getElementById('modal-day').style.background = 'var(--hydrangea-blue-bg)';
      document.getElementById('modal-day').style.color = 'var(--hydrangea-blue-text)';
      document.getElementById('modal-time').style.color = 'var(--hydrangea-blue-text)';
    } else {
      document.getElementById('modal-day').textContent = 'DAY 02';
      document.getElementById('modal-day').style.background = 'var(--hydrangea-purple-bg)';
      document.getElementById('modal-day').style.color = 'var(--hydrangea-purple-text)';
      document.getElementById('modal-time').style.color = 'var(--hydrangea-purple-text)';
    }
    document.getElementById('modal-title').textContent = d.title;
    document.getElementById('modal-time').textContent = d.time;
    document.getElementById('modal-body').innerHTML = d.body;
    document.getElementById('modal-overlay').classList.add('open');
    document.body.style.overflow = 'hidden';
  }

  function closeModalDirect() {
    document.getElementById('modal-overlay').classList.remove('open');
    document.body.style.overflow = '';
  }

  function closeModal(e) {
    if (e.target === document.getElementById('modal-overlay')) closeModalDirect();
  }
</script>
</body>
</html>
