<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>제주 여정 - 바울교회</title>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;800&family=Noto+Sans+KR:wght@300;400;500;700;900&display=swap" rel="stylesheet" />
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" />
  <style>
    :root {
      --bg-light: #f8f9fc;       /* 앱 스타일의 매우 밝은 그레이 블루 배경 */
      --white: #ffffff;
      --primary: #3182ce;        /* Day 1 메인 블루 */
      --secondary: #38a169;      /* Day 2 메인 그린 */
      --accent: #f6ad55;         /* 숙소 포인트 오렌지/골드 */
      --text-dark: #1a202c;      /* 깊이감 있는 블랙 */
      --text-gray: #4a5568;      /* 부드러운 그레이 본문 */
      --shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.05), 0 8px 10px -6px rgba(0, 0, 0, 0.05);
    }

    * { margin: 0; padding: 0; box-sizing: border-box; }

    body {
      font-family: 'Noto Sans KR', sans-serif;
      background: var(--bg-light);
      color: var(--text-dark);
      line-height: 1.6;
      letter-spacing: -0.02em;
    }

    /* ── HERO SECTION ── */
    .hero {
      background: var(--white);
      padding: 80px 24px 60px;
      text-align: center;
      border-bottom: 1px solid #edf2f7;
    }

    .hero-badge {
      display: inline-block;
      font-size: 13px;
      font-weight: 700;
      color: var(--primary);
      background: #ebf8ff;
      padding: 6px 14px;
      border-radius: 100px;
      margin-bottom: 20px;
      text-transform: uppercase;
    }

    .hero-title {
      font-size: clamp(2rem, 6vw, 3rem);
      font-weight: 900;
      color: var(--text-dark);
      margin-bottom: 16px;
      line-height: 1.2;
    }

    .hero-title span {
      display: block;
      font-size: 0.45em;
      color: var(--text-gray);
      font-weight: 500;
      margin-top: 8px;
    }

    .hero-date {
      font-family: 'Inter', sans-serif;
      font-size: 1.1rem;
      font-weight: 600;
      color: var(--text-dark);
      margin-bottom: 40px;
    }

    /* ── TRACK NAVIGATION ── */
    .track-nav {
      display: flex;
      gap: 12px;
      justify-content: center;
      max-width: 600px;
      margin: 0 auto;
    }

    .nav-btn {
      flex: 1;
      text-decoration: none;
      padding: 16px;
      border-radius: 16px;
      background: var(--white);
      border: 1px solid #e2e8f0;
      box-shadow: var(--shadow);
      transition: all 0.2s ease;
      text-align: center;
    }

    .nav-btn:hover { transform: translateY(-3px); border-color: var(--primary); }

    .nav-btn .day-label { font-size: 11px; font-weight: 800; color: var(--primary); margin-bottom: 4px; display: block; }
    .nav-btn .day-val { font-size: 1.1rem; font-weight: 800; color: var(--text-dark); }

    /* ── SECTION HEADER ── */
    .section-header {
      padding: 80px 24px 30px;
      text-align: center;
      max-width: 800px;
      margin: 0 auto;
    }

    /* DAY 01, 02 텍스트 가시성 강화 및 줄바꿈 적용 */
    .day-tag {
      font-family: 'Inter', sans-serif;
      font-size: 14px;
      font-weight: 800;
      letter-spacing: 0.1em;
      margin-bottom: 12px;
      display: block;
    }
    #day1 .day-tag { color: var(--primary); }
    #day2 .day-tag { color: var(--secondary); }

    .day-date-big {
      font-size: 2.2rem;
      font-weight: 900;
      color: var(--text-dark);
      margin-bottom: 8px;
      display: block;
    }

    .day-subtitle {
      font-size: 1.1rem;
      font-weight: 500;
      color: var(--text-gray);
      line-height: 1.4;
    }

    /* ── TIMELINE CARDS ── */
    .timeline {
      max-width: 800px;
      margin: 0 auto;
      padding: 0 20px 40px;
      position: relative;
    }

    .timeline::before {
      content: '';
      position: absolute;
      left: 104px;
      top: 0; bottom: 0;
      width: 2px;
      background: #e2e8f0;
    }

    .timeline-item {
      display: flex;
      gap: 20px;
      margin-bottom: 16px;
    }

    .tl-time {
      min-width: 80px;
      text-align: right;
      font-family: 'Inter', sans-serif;
      font-size: 0.95rem;
      font-weight: 700;
      color: var(--text-dark);
      padding-top: 22px;
    }

    .tl-dot-wrap { display: flex; align-items: flex-start; padding-top: 26px; position: relative; z-index: 1; }
    .tl-dot { width: 10px; height: 10px; border-radius: 50%; background: #cbd5e0; border: 2px solid var(--white); margin-left: -4px; }
    .timeline-item:hover .tl-dot { background: var(--primary); transform: scale(1.3); transition: all 0.2s; }

    /* 카드 세련미 대폭 강화 (첨부 이미지 스타일) */
    .tl-card {
      flex: 1;
      background: var(--white);
      padding: 24px;
      border-radius: 20px;
      border: 1px solid #edf2f7;
      box-shadow: var(--shadow);
      cursor: pointer;
      transition: all 0.2s ease;
    }
    
    .tl-card:hover { border-color: var(--primary); transform: translateX(5px); }

    /* 파스텔톤 배경 적용 (아주 연하게) */
    #day1 .tl-card { background: #f0f7ff; }
    #day2 .tl-card { background: #f0fff4; }

    .tl-card-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 8px;
    }

    /* 장소명 크기 최적화 (요청하신 소폭 축소) */
    .tl-card-title {
      font-size: 1.05rem;
      font-weight: 800;
      color: var(--text-dark);
    }

    .badge {
      font-size: 11px;
      font-weight: 700;
      padding: 4px 10px;
      border-radius: 8px;
      background: var(--white);
      border: 1px solid #e2e8f0;
      color: var(--text-gray);
    }

    .tl-card-body { font-size: 0.9rem; color: var(--text-gray); }

    .tl-card-cost {
      display: inline-block;
      margin-top: 12px;
      font-size: 0.85rem;
      font-weight: 700;
      color: #c05621;
      background: #fffaf0;
      padding: 4px 10px;
      border-radius: 8px;
      border: 1px solid #feebc8;
    }

    /* ── ACCOMMODATION (요청사항 반영: 세련된 강조 디자인) ── */
    .accommodation-section {
      max-width: 800px;
      margin: 0 auto;
      padding: 40px 20px 80px;
    }

    .accom-link { text-decoration: none; display: block; }

    .accom-card {
      background: #fffaf0;
      border: 1px solid #fbd38d;
      padding: 40px 24px;
      text-align: center;
      border-radius: 24px;
      box-shadow: 0 15px 30px -10px rgba(251, 211, 141, 0.3);
      transition: all 0.3s ease;
    }

    .accom-card:hover { transform: translateY(-5px); border-color: var(--accent); }

    /* 숙소 제목 및 서브 타이틀 분리 배치 */
    .accom-card h3 { font-size: 1.5rem; font-weight: 900; color: #975a16; margin-bottom: 4px; }
    .accom-card p.sub { font-size: 0.95rem; font-weight: 600; color: #b7791f; margin-bottom: 16px; }
    .accom-card p.desc { color: var(--text-gray); font-size: 0.9rem; font-weight: 400; margin-bottom: 24px; }

    .accom-btn {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      background: var(--white);
      color: #975a16;
      padding: 10px 24px;
      border-radius: 100px;
      font-weight: 700;
      font-size: 14px;
      border: 1px solid #fbd38d;
      box-shadow: 0 4px 6px rgba(0,0,0,0.05);
    }

    /* ── CHECKLIST ── */
    .supplies {
      background: var(--white);
      padding: 80px 24px;
      border-top: 1px solid #edf2f7;
    }

    .supplies-inner { max-width: 800px; margin: 0 auto; }
    .supplies-title { font-size: 1.6rem; font-weight: 900; text-align: center; margin-bottom: 40px; }
    .supplies-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(160px, 1fr)); gap: 12px; }
    .supply-item { background: var(--bg-light); padding: 16px; border-radius: 16px; font-size: 0.9rem; font-weight: 600; color: var(--text-gray); display: flex; align-items: center; gap: 10px; }
    .supply-item.required { background: #fff5f5; color: #e53e3e; }
    .supply-item i { font-size: 16px; }

    /* ── FOOTER ── */
    footer {
      text-align: center;
      padding: 60px 24px;
      background: var(--white);
      border-top: 1px solid #edf2f7;
      font-size: 13px;
      font-weight: 600;
      color: #a0aec0;
    }

    /* ── MODAL ── */
    .modal-overlay { display: none; position: fixed; inset: 0; background: rgba(0,0,0,0.4); backdrop-filter: blur(8px); z-index: 1000; align-items: center; justify-content: center; padding: 24px; }
    .modal-overlay.open { display: flex; }
    .modal { background: var(--white); width: 100%; max-width: 480px; border-radius: 28px; padding: 32px; position: relative; box-shadow: 0 25px 50px -12px rgba(0,0,0,0.25); }
    .modal-close { position: absolute; top: 20px; right: 20px; border: none; background: #f7fafc; width: 36px; height: 36px; border-radius: 50%; cursor: pointer; color: var(--text-gray); }

    @media (max-width: 520px) {
      .timeline::before { left: 24px; }
      .timeline-item { gap: 12px; }
      .tl-time { min-width: auto; text-align: left; padding-left: 45px; position: absolute; padding-top: 0; font-size: 0.8rem; }
      .tl-dot-wrap { position: absolute; left: 20px; }
      .tl-card { margin-top: 25px; margin-left: 15px; }
      .day-date-big { font-size: 1.8rem; }
    }
  </style>
</head>
<body>

<header class="hero">
  <div class="hero-badge">JEJU RETREAT 2026</div>
  <h1 class="hero-title">예수님과 함께 하는 행복<span>바울교회와 함께 떠나는 제주 여정</span></h1>
  <p class="hero-date">2026 . 06 . 10 — 06 . 11</p>

  <nav class="track-nav">
    <a href="#day1" class="nav-btn">
      <span class="day-label">TRACK 01</span>
      <span class="day-val">첫째 날</span>
    </a>
    <a href="#day2" class="nav-btn">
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
        <div class="tl-card-body">셔틀구역 이동 및 차량 확인 과정 진행</div>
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
        <div class="tl-card-body">푸른 해변과 하얀 백사장에서의 쉼</div>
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
        <div class="tl-card-body">녹음이 짙은 미로 길찾기 체험</div>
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
        <div class="tl-card-body">제주 특색을 담아낸 로컬 레스토랑</div>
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
        <div class="tl-card-body">세계자연유산 무료 탐방로 관람</div>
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
        <div class="tl-card-body">오름과 들판을 달리는 철길 자전거</div>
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
        <div class="tl-card-body">신비로운 지형의 평지 분화구 관람</div>
        <span class="tl-card-cost">관람료 7,000원</span>
      </div>
    </div>

    <div class="timeline-item">
      <div class="tl-time">17:30</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('olle')">
        <div class="tl-card-header">
          <span class="tl-card-title">서귀포 매일올레시장</span>
          <span class="badge">저녁</span>
        </div>
        <div class="tl-card-body">야시장 먹거리 및 자유 석식 진행</div>
      </div>
    </div>

    <div class="timeline-item">
      <div class="tl-time">19:30</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('accom')">
        <div class="tl-card-header">
          <span class="tl-card-title">숙소 도착 및 미팅</span>
          <span class="badge">숙박</span>
        </div>
        <div class="tl-card-body">체크인 후 정비 및 교제의 시간</div>
      </div>
    </div>
  </div>
</section>

<div class="accommodation-section">
  <a href="https://www.airbnb.co.kr/rooms/1675179568213024569?guests=1&adults=1&s=67&unique_share_id=515d10f6-0612-48e4-924f-1007b81739d8" target="_blank" class="accom-link">
    <div class="accom-card">
      <h3>숙소</h3>
      <p class="sub">(Airbnb 독채)</p>
      <p class="desc">우리만의 편안한 휴식을 보장하는 아늑한 독채 숙소입니다.<br>위치와 세부 사진을 확인하시려면 클릭하세요.</p>
      <div class="accom-btn">
        <i class="fa-brands fa-airbnb"></i> 에어비앤비 확인하기
      </div>
    </div>
  </a>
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
        <div class="tl-card-body">제주의 가장 높은 국도에서 만나는 습지 생태</div>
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
        <div class="tl-card-body">서귀포의 감성이 가득한 정원 식당</div>
      </div>
    </div>

    <div class="timeline-item">
      <div class="tl-time">12:00</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('camellia')">
        <div class="tl-card-header">
          <span class="tl-card-title">카멜리아힐 동백 수목원</span>
          <span class="badge">명소</span>
        </div>
        <div class="tl-card-body">사계절 아름다운 정원에서의 사진 촬영</div>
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
        <div class="tl-card-body">수천만 년의 시간이 쌓인 해안 지층의 경이로움</div>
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
      <div class="tl-time">17:00</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('foot')">
        <div class="tl-card-header">
          <span class="tl-card-title">1158족욕카페 마무리</span>
          <span class="badge">체험</span>
        </div>
        <div class="tl-card-body">여행의 피로를 풀어내는 힐링 타임</div>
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
        <div class="tl-card-body">정해진 일정 마무리 및 석식 진행</div>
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
      <div class="supply-item"><i class="fa-solid fa-battery-three-quarters"></i> 보조 배터리</div>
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
    <h2 id="modal-title" class="hero-title" style="font-size:1.5rem; text-align:left; margin-bottom:15px">제목</h2>
    <p id="modal-time" style="color:var(--primary); font-weight:700; margin-bottom:20px">시간</p>
    <div id="modal-body" class="tl-card-body">상세 데이터</div>
  </div>
</div>

<script>
  const DATA = {
    flight:   { day:'DAY 01', title:'✈ 김포공항 발 제주행 항공기', time:'06:45 – 08:05', body:`출발지: 김포국제공항 (06:45)<br>도착지: 제주국제공항 (08:05)<br>유의사항: 최소 40분 전 공항 도착 필수` },
    rentcar:  { day:'DAY 01', title:'🚗 제주한라렌트카 차량 인수', time:'08:30 – 09:00', body:`위치: 제주시 다호길 126<br>연락처: 064-711-9393<br>셔틀: 공항 5구역 11번 승강장에서 셔틀 탑승` },
    woljeong: { day:'DAY 01', title:'🏖 월정리 해변 카페거리', time:'09:00 – 09:50', body:`내용: 투명한 해변 산책 및 사진 촬영` },
    maze:     { day:'DAY 01', title:'🌀 김녕미로공원 탐방', time:'10:00 – 10:50', body:`비용: 1인 9,900원<br>내용: 사계절 푸른 상록수 미로에서의 힐링` },
    lunch1:   { day:'DAY 01', title:'🍽 달이뜨는식탁 오찬', time:'11:00 – 12:00', body:`비용: 인당 약 17,000원<br>메뉴: 흑돼지 돈가스 및 파스타` },
    seongsan: { day:'DAY 01', title:'🌋 성산일출봉 지질 탐방', time:'12:30 – 13:30', body:`경로: 무료 탐방로 코스<br>가치: 유네스코 세계자연유산 절경 감상` },
    railbike: { day:'DAY 01', title:'🚴 제주 레일바이크 철길 체험', time:'14:00 – 15:00', body:`비용: 팀당 70,000원<br>구간: 용눈이오름 인근 순환 철길 코스` },
    sangum:   { day:'DAY 01', title:'🌿 산굼부리 천연 분화구', time:'15:30 – 16:30', body:`비용: 1인 7,000원<br>특징: 세계적으로 드문 마르형 평지 분화구` },
    olle:     { day:'DAY 01', title:'🏮 서귀포 매일올레시장 자유 탐방', time:'17:30 – 19:00', body:`내용: 야시장 먹거리 구매 및 저녁 식사` },
    accom:    { day:'DAY 01', title:'🏡 숙소 체크인 및 교제', time:'19:30~', body:`내용: 독채 에어비앤비 입실 및 하루 마무리` },
    '1100':   { day:'DAY 02', title:'🏔 한라산 1100고지 습지', time:'09:00 – 10:30', body:`내용: 한라산 중턱 고산 습지 산책` },
    lunch2:   { day:'DAY 02', title:'🥗 도시정원 서귀포 오찬', time:'11:00 – 12:00', body:`내용: 자연 친화적 공간에서의 정갈한 식사` },
    camellia: { day:'DAY 02', title:'🌸 카멜리아힐 동백 수목원', time:'12:00 – 13:30', body:`비용: 1인 10,000원<br>내용: 수만 그루의 동백과 수국 정원` },
    dragon:   { day:'DAY 02', title:'🌊 용머리 해안 사구 절벽', time:'14:00 – 15:00', body:`주의: 당일 파도 상태에 따라 출입 통제될 수 있음` },
    sanyang:  { day:'DAY 02', title:'🌲 산양큰엉곶 원시림 숲길', time:'15:30 – 16:30', body:`비용: 1인 8,000원<br>특징: 숲속 기차 레일 포토존` },
    foot:     { day:'DAY 02', title:'🦶 1158족욕카페 마무리', time:'17:00 – 18:30', body:`체험: 따뜻한 족욕과 함께 여정의 피로 회복` },
    return:   { day:'DAY 02', title:'🚗 차량 반납 및 공항 이동', time:'18:30 – 19:30', body:`장소: 제주한라렌트카 반납 후 공항 셔틀 탑승` },
    return2:  { day:'DAY 02', title:'✈ 귀경 항공기 탑승', time:'21:15 – 22:30', body:`출발: 제주공항 (21:15)<br>도착: 김포공항 (22:30)` },
  };

  function openModal(key) {
    const d = DATA[key]; if(!d) return;
    document.getElementById('modal-day').textContent = d.day;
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
