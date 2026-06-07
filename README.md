<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>제주도 1박 2일 아카이브 여행</title>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=Noto+Sans+KR:wght@300;400;500;700&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg-main: #f5f4ed;        /* 가독성을 높여주는 부드러운 미색 배경 */
      --border-color: #dfddd3;   /* 정갈한 외곽선 차트용 내추럴 톤 */
      --text-main: #1a1f24;      /* 가독성이 가장 뛰어난 딥 에보니 차콜 */
      --text-muted: #62676c;     /* 보조 텍스트용 차분한 그레이 */
      
      /* 파스텔 톤 컬러 팔레트 */
      --p-mint: #e2f0cb;         /* 상단 트랙 버튼용 산뜻한 민트 */
      --p-blue: #e8f4f8;         /* 1일차 카드용 투명한 파스텔 블루 */
      --p-purple: #f3eff9;       /* 2일차 카드용 은은한 파스텔 라벤더 */
      --p-yellow: #fff4de;       /* 숙소 카드용 강조 파스텔 옐로우 */
    }

    * { margin: 0; padding: 0; box-sizing: border-box; }

    body {
      font-family: 'Noto Sans KR', sans-serif;
      background: var(--bg-main);
      color: var(--text-main);
      overflow-x: hidden;
      letter-spacing: -0.02em;
    }

    /* ── HERO ── */
    .hero {
      position: relative;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 60px 24px;
      border-bottom: 1px solid var(--border-color);
    }

    .hero::before {
      content: '';
      position: absolute; inset: 0;
      background-image: linear-gradient(var(--border-color) 1px, transparent 1px),
                        linear-gradient(90deg, var(--border-color) 1px, transparent 1px);
      background-size: 80px 80px;
      background-position: center;
      opacity: 0.35;
      pointer-events: none;
    }

    /* 요청사항 반영: 슬로건 변경 */
    .hero-badge {
      display: inline-block;
      font-size: 14px;
      font-weight: 700;
      letter-spacing: 2px;
      color: #2b6cb0;
      margin-bottom: 24px;
      animation: fadeDown 0.8s ease both;
      background: #ebf8ff;
      padding: 6px 16px;
      border-radius: 20px;
      border: 1px solid #bee3f8;
    }

    .hero-title {
      font-size: clamp(2.2rem, 6vw, 3.8rem);
      font-weight: 700;
      line-height: 1.3;
      color: var(--text-main);
      margin-bottom: 24px;
      animation: fadeDown 0.9s ease 0.1s both;
    }

    .hero-title span { 
      font-size: 0.38em; 
      display: block; 
      font-family: 'Noto Sans KR', sans-serif; 
      letter-spacing: 2px; 
      color: var(--text-muted);
      margin-top: 14px;
      font-weight: 400;
    }

    .hero-date {
      font-family: 'Inter', sans-serif;
      font-size: 0.95rem;
      font-weight: 500;
      color: var(--text-main);
      letter-spacing: 2px;
      margin-bottom: 40px;
      animation: fadeDown 1s ease 0.2s both;
    }

    .hero-notice {
      border: 1px solid #ffc9c9;
      background: #fff5f5;
      color: #c92a2a;
      padding: 12px 24px;
      font-size: 0.85rem;
      margin-bottom: 56px;
      animation: fadeDown 1s ease 0.25s both;
      border-radius: 4px;
    }

    /* 요청사항 반영: 첫째 날, 둘째 날 버튼 도드라지는 색상 및 디자인 수정 */
    .hero-cards {
      display: flex;
      gap: 16px;
      animation: fadeDown 1s ease 0.3s both;
      position: relative;
      z-index: 10;
    }

    .day-card-btn {
      display: flex;
      flex-direction: column;
      align-items: center;
      padding: 24px 36px;
      background: var(--p-mint);
      border: 2px solid #c5e1a5;
      cursor: pointer;
      transition: all 0.25s cubic-bezier(0.175, 0.885, 0.32, 1.275);
      text-decoration: none;
      min-width: 180px;
      border-radius: 12px;
      box-shadow: 0 8px 20px rgba(197, 225, 165, 0.3);
    }

    .day-card-btn:hover { 
      transform: translateY(-5px);
      background: #d4edb3;
      box-shadow: 0 12px 24px rgba(197, 225, 165, 0.5);
      border-color: #9ccc65;
    }

    .day-card-btn .day-num {
      font-family: 'Inter', sans-serif;
      font-size: 11px;
      font-weight: 700;
      letter-spacing: 2px;
      color: #558b2f;
      margin-bottom: 8px;
    }

    .day-card-btn .day-label {
      font-size: 1.2rem;
      font-weight: 700;
      color: #2e7d32;
      margin-bottom: 6px;
    }

    .day-card-btn .day-desc { font-size: 0.82rem; color: #558b2f; font-weight: 500; }

    /* ── DAY SECTION & TIMELINE ── */
    .day-section { padding-bottom: 20px; }
    .day-header { padding: 100px 24px 40px; text-align: center; }

    .day-header .day-num-big {
      font-family: 'Inter', sans-serif;
      font-size: clamp(3rem, 9vw, 4.5rem);
      font-weight: 700;
      line-height: 1;
      letter-spacing: 2px;
      margin-bottom: 14px;
      color: transparent;
      -webkit-text-stroke: 1px var(--text-muted);
      opacity: 0.4;
    }

    .day-header .day-sub {
      font-size: 1.05rem;
      font-weight: 700;
      color: var(--text-main);
    }

    .timeline {
      max-width: 850px;
      margin: 0 auto;
      padding: 0 24px 60px;
      position: relative;
    }

    .timeline::before {
      content: '';
      position: absolute;
      left: 110px;
      top: 0; bottom: 0;
      width: 2px;
      background: var(--border-color);
    }

    .timeline-item {
      display: flex;
      gap: 30px;
      margin-bottom: 20px;
    }

    .tl-time {
      min-width: 80px;
      text-align: right;
      font-family: 'Inter', sans-serif;
      font-size: 0.88rem;
      font-weight: 600;
      color: var(--text-main);
      padding-top: 20px;
    }

    .tl-dot-wrap { display: flex; align-items: flex-start; padding-top: 24px; position: relative; z-index: 1; }
    .tl-dot { width: 10px; height: 10px; border-radius: 50%; background: var(--bg-main); border: 2px solid var(--text-muted); margin-left: -4px; transition: all 0.2s; }
    .timeline-item:hover .tl-dot { background: var(--text-main); border-color: var(--text-main); transform: scale(1.2); }

    /* 요청사항 반영: 화이트 탈피, 1일차/2일차별 파스텔톤 컬러링 및 볼륨감 증폭 디자인 */
    .tl-card { 
      flex: 1; 
      border: 1px solid var(--border-color);
      padding: 22px 26px;
      border-radius: 10px;
      cursor: pointer; 
      transition: transform 0.2s, box-shadow 0.2s, border-color 0.2s;
    }

    /* 1일차 카드: 파스텔 블루 */
    #day1 .tl-card {
      background: var(--p-blue);
      box-shadow: 0 4px 15px rgba(232, 244, 248, 0.7);
    }
    /* 2일차 카드: 파스텔 퍼플 라벤더 */
    #day2 .tl-card {
      background: var(--p-purple);
      box-shadow: 0 4px 15px rgba(243, 239, 249, 0.7);
    }

    .tl-card:hover {
      transform: translateY(-3px);
      border-color: var(--text-muted);
      box-shadow: 0 8px 25px rgba(0,0,0,0.06);
    }

    .tl-card-title {
      font-size: 1.05rem;
      font-weight: 700;
      color: var(--text-main);
      margin-bottom: 6px;
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .tl-card-title .badge {
      font-size: 10px;
      font-weight: 600;
      padding: 2px 6px;
      border: 1px solid rgba(0,0,0,0.08);
      background: rgba(255,255,255,0.6);
      color: var(--text-muted);
      border-radius: 4px;
    }

    .tl-card-body { font-size: 0.88rem; color: var(--text-muted); line-height: 1.6; }
    .tl-card-cost { display: inline-block; margin-top: 8px; font-size: 0.8rem; font-weight: 600; color: #d9480f; background: #fff9db; padding: 2px 6px; border-radius: 3px; border: 1px solid #ffe8cc; }

    /* ── ACCOMMODATION (요청사항 반영: 고대비 스페셜 파스텔 옐로우 부각 디자인) ── */
    .accommodation-section { max-width: 850px; margin: 0 auto; padding: 20px 24px 80px; }
    .edit-banner { border: 1px solid #ffe8cc; background: #fff9db; padding: 14px; font-size: 0.85rem; color: #d9480f; text-align: center; margin-bottom: 20px; font-weight: 500; border-radius: 8px; }
    
    .accom-card { 
      background: var(--p-yellow); 
      border: 2px dashed #ffcc80; 
      padding: 45px 36px; 
      text-align: center; 
      border-radius: 14px; 
      box-shadow: 0 10px 25px rgba(255, 244, 222, 0.9), 0 4px 15px rgba(217, 72, 15, 0.05); 
      transition: transform 0.2s;
    }
    .accom-card:hover { transform: translateY(-2px); border-color: #ffa726; }
    
    .accom-card h3 { font-size: 1.35rem; font-weight: 700; color: #b26a00; margin-bottom: 12px; }
    .accom-card p { color: #795548; font-size: 0.9rem; line-height: 1.7; font-weight: 500; }
    .accom-edit-hint { display: inline-block; margin-top: 20px; font-family: 'Inter', sans-serif; font-size: 10px; font-weight: 700; letter-spacing: 1px; color: #b26a00; border: 1px solid #ffe0b2; background: #ffffff; padding: 5px 14px; border-radius: 4px; }

    /* ── SUPPLIES ── */
    .supplies-section { padding: 80px 24px; text-align: center; max-width: 850px; margin: 0 auto; }
    .section-tag { display: inline-block; font-family: 'Inter', sans-serif; font-size: 11px; font-weight: 600; letter-spacing: 3px; color: var(--text-muted); margin-bottom: 20px; }
    .section-title { font-size: clamp(1.6rem, 4vw, 2.2rem); font-weight: 700; color: var(--text-main); margin-bottom: 20px; }
    .supplies-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(160px, 1fr)); gap: 12px; margin-top: 40px; }
    .supply-item { background: #ffffff; border: 1px solid var(--border-color); padding: 16px; font-size: 0.85rem; color: var(--text-main); text-align: left; font-weight: 400; border-radius: 8px; box-shadow: 0 4px 10px rgba(0,0,0,0.01); }
    .supply-item.required { border-color: #ffc9c9; background: #fff5f5; font-weight: 600; }

    /* ── FOOTER ── */
    footer { text-align: center; padding: 60px 24px; font-size: 0.8rem; color: var(--text-muted); font-family: 'Inter', sans-serif; letter-spacing: 0.5px; border-top: 1px solid var(--border-color); margin-top: 40px; }

    /* ── MODAL ── */
    .modal-overlay { display: none; position: fixed; inset: 0; background: rgba(26, 31, 36, 0.45); backdrop-filter: blur(4px); z-index: 1000; align-items: center; justify-content: center; padding: 24px; }
    .modal-overlay.open { display: flex; }
    .modal { background: #ffffff; border: 1px solid var(--border-color); max-width: 520px; width: 100%; max-height: 80vh; overflow-y: auto; padding: 36px; position: relative; box-shadow: 0 20px 40px rgba(0,0,0,0.15); border-radius: 12px; animation: modalIn 0.4s cubic-bezier(0.16, 1, 0.3, 1) both; }
    .modal-close { position: absolute; top: 18px; right: 20px; background: none; border: none; font-size: 1.1rem; cursor: pointer; color: var(--text-muted); }
    .modal-close:hover { color: var(--text-main); }
    .modal-day-label { font-family: 'Inter', sans-serif; font-size: 11px; font-weight: 600; letter-spacing: 2px; color: var(--text-muted); margin-bottom: 10px; }
    .modal-title { font-size: 1.35rem; font-weight: 700; color: var(--text-main); margin-bottom: 6px; }
    .modal-time { font-family: 'Inter', sans-serif; font-size: 0.85rem; color: var(--text-muted); margin-bottom: 20px; }
    .modal-body { font-size: 0.9rem; color: var(--text-main); line-height: 1.8; }
    .modal-body .info-row { display: flex; gap: 14px; margin-bottom: 10px; border-bottom: 1px solid var(--bg-main); padding-bottom: 6px; }
    .modal-body .info-label { font-weight: 700; color: var(--text-main); min-width: 60px; }

    @keyframes fadeDown { from { opacity: 0; transform: translateY(-12px); } to { opacity: 1; transform: translateY(0); } }
    @keyframes modalIn { from { opacity: 0; transform: translateY(15px); } to { opacity: 1; transform: translateY(0); } }
    .reveal { opacity: 0; transform: translateY(15px); transition: opacity 0.7s cubic-bezier(0.16, 1, 0.3, 1), transform 0.7s cubic-bezier(0.16, 1, 0.3, 1); }
    .reveal.visible { opacity: 1; transform: none; }

    @media (max-width: 520px) {
      .timeline::before { left: 20px; }
      .timeline-item { flex-direction: column; gap: 10px; margin-bottom: 24px; }
      .tl-time { text-align: left; min-width: auto; padding-left: 36px; padding-top: 0; }
      .tl-dot-wrap { padding-top: 0; position: absolute; }
      .tl-dot { margin-left: 15px; margin-top: 5px; }
      .tl-card { padding-left: 20px; }
      .hero-cards { flex-direction: column; width: 100%; gap: 12px; }
      .day-card-btn { min-width: auto; width: 100%; }
    }
  </style>
</head>
<body>

<!-- ===== HERO ===== -->
<section class="hero">
  <!-- 요청사항 반영: 문구 변경 및 디자인 패키징 -->
  <div class="hero-badge">예수님과 함께 하는 행복</div>
  <h1 class="hero-title">제주 여정<span>함께 떠나는 1박 2일의 기록</span></h1>
  <p class="hero-date">2026 . 06 . 10 — 06 . 11</p>

  <div class="hero-notice">
    ⚠️ 국외 및 도서지역 이동을 위한 <strong>신분증</strong>을 반드시 지참해 주십시오.
  </div>

  <!-- 요청사항 반영: 도드라지는 파스텔 민트 트랙 버튼 -->
  <div class="hero-cards">
    <a href="#day1" class="day-card-btn">
      <span class="day-num">TRACK 01</span>
      <span class="day-label">첫째 날</span>
      <span class="day-desc">6월 10일 (수)</span>
    </a>
    <a href="#day2" class="day-card-btn">
      <span class="day-num">TRACK 02</span>
      <span class="day-label">둘째 날</span>
      <span class="day-desc">6월 11일 (목)</span>
    </a>
  </div>
</section>

<!-- ===== DAY 1 (요청사항 반영: 파스텔 블루 카드 적용) ===== -->
<section class="day-section" id="day1">
  <div class="day-header">
    <div class="day-num-big">01</div>
    <div class="day-sub">6월 10일 (수) : 동해안 줄기를 따라 서귀포로 향하는 길</div>
  </div>

  <div class="timeline reveal">
    <div class="timeline-item">
      <div class="tl-time">06:45<br/>08:05</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('flight')">
        <div class="tl-card-title">김포공항 발 제주행 <span class="badge">항공</span></div>
        <div class="tl-card-body">하늘길을 지나 제주 국제공항 도착</div>
      </div>
    </div>

    <div class="timeline-item">
      <div class="tl-time">08:30<br/>09:00</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('rentcar')">
        <div class="tl-card-title">제주한라렌트카 차량 인수 <span class="badge">이동</span></div>
        <div class="tl-card-body">셔틀구역 이동 및 차량 확인 과정 진행</div>
      </div>
    </div>

    <div class="timeline-item">
      <div class="tl-time">09:00<br/>09:50</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('woljeong')">
        <div class="tl-card-title">월정리 해안가 <span class="badge">명소</span></div>
        <div class="tl-card-body">푸른 해변과 하얀 백사장 산책</div>
      </div>
    </div>

    <div class="timeline-item">
      <div class="tl-time">10:00<br/>10:50</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('maze')">
        <div class="tl-card-title">김녕미로공원 녹음 탐방 <span class="badge">명소</span></div>
        <div class="tl-card-body">정갈하게 가꾸어진 미로 길찾기 수행</div>
        <span class="tl-card-cost">관람료 9,900원</span>
      </div>
    </div>

    <div class="timeline-item">
      <div class="tl-time">11:00<br/>12:00</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('lunch1')">
        <div class="tl-card-title">달이뜨는식탁 오찬 <span class="badge">식사</span></div>
        <div class="tl-card-body">제주 특색을 담아낸 로컬 레스토랑에서의 점심</div>
        <span class="tl-card-cost">기본 17,000원</span>
      </div>
    </div>

    <div class="timeline-item">
      <div class="tl-time">12:30<br/>13:30</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('seongsan')">
        <div class="tl-card-title">성산일출봉 지질 탐방 <span class="badge">명소</span></div>
        <div class="tl-card-body">유네스코 지정 세계자연유산 무료 탐방로 관람</div>
        <span class="tl-card-cost">무료코스 운용</span>
      </div>
    </div>

    <div class="timeline-item">
      <div class="tl-time">14:00<br/>15:00</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('railbike')">
        <div class="tl-card-title">제주 레일바이크 체험 <span class="badge">체험</span></div>
        <div class="tl-card-body">오름과 들판을 달리는 철길 자전거 여정</div>
        <span class="tl-card-cost">예약금액 70,000원</span>
      </div>
    </div>

    <div class="timeline-item">
      <div class="tl-time">15:30<br/>16:30</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('sangum')">
        <div class="tl-card-title">산굼부리 분화구 평원 <span class="badge">명소</span></div>
        <div class="tl-card-body">가을 바람과 원시 생태 분화구가 빚어내는 장관</div>
        <span class="tl-card-cost">관람료 7,000원</span>
      </div>
    </div>

    <div class="timeline-item">
      <div class="tl-time">17:30<br/>19:00</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('olle')">
        <div class="tl-card-title">서귀포 매일올레시장 <span class="badge">저녁</span></div>
        <div class="tl-card-body">전통 시장 야시장을 거닐며 자유 식사 및 구경</div>
      </div>
    </div>

    <div class="timeline-item">
      <div class="tl-time">19:30~</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('accom')">
        <div class="tl-card-title">숙소 여장 해제 및 미팅 <span class="badge">숙박</span></div>
        <div class="tl-card-body">지정 처소 체크인 후 정비 및 자유 대화</div>
      </div>
    </div>
  </div>
</section>

<!-- ===== ACCOMMODATION (요청사항 반영: 파스텔 옐로우 테마 독점 강조 부각) ===== -->
<div class="accommodation-section reveal">
  <div class="edit-banner">
    ⚠️ 숙소 아카이브 데이터 미확정 (추후 상세 주소 배치 예정)
  </div>
  <div class="accom-card">
    <h3>숙소 (Airbnb)</h3>
    <p>현재 상세 예약 내역 검토 단계입니다.<br />정확한 위치와 가이드는 수령 즉시 이곳에 박제됩니다.</p>
    <span class="accom-edit-hint">PENDING UPDATE</span>
  </div>
</div>

<!-- ===== DAY 2 (요청사항 반영: 파스텔 라벤더 퍼플 카드 적용) ===== -->
<section class="day-section" id="day2">
  <div class="day-header">
    <div class="day-num-big">02</div>
    <div class="day-sub">6월 11일 (목) : 산간 고지를 넘어 공항으로 돌아가는 마침표</div>
  </div>

  <div class="timeline reveal">
    <div class="timeline-item">
      <div class="tl-time">09:00<br/>10:30</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('1100')">
        <div class="tl-card-title">한라산 1100고지 습지 <span class="badge">명소</span></div>
        <div class="tl-card-body">가장 높은 곳에서 맞이하는 제주의 새벽 공기 산책</div>
      </div>
    </div>

    <div class="timeline-item">
      <div class="tl-time">11:00<br/>12:00</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('lunch2')">
        <div class="tl-card-title">도시정원 오찬 <span class="badge">식사</span></div>
        <div class="tl-card-body">서귀포의 감성이 묻어나는 공간에서의 정갈한 식사</div>
      </div>
    </div>

    <div class="timeline-item">
      <div class="tl-time">12:00<br/>13:30</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('camellia')">
        <div class="tl-card-title">카멜现实힐 동백숲 <span class="badge">명소</span></div>
        <div class="tl-card-body">사계절 푸른 수목과 아늑한 정원 관람</div>
        <span class="tl-card-cost">관람료 10,000원</span>
      </div>
    </div>

    <div class="timeline-item">
      <div class="tl-time">14:00<br/>15:00</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('dragon')">
        <div class="tl-card-title">용머리 해안 절벽 <span class="badge">명소</span></div>
        <div class="tl-card-body">파도가 깎아내린 기암괴석 층암절벽 지대 탐방</div>
      </div>
    </div>

    <div class="timeline-item">
      <div class="tl-time">15:30<br/>16:30</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('sanyang')">
        <div class="tl-card-title">산양큰엉곶 곶자왈숲 <span class="badge">명소</span></div>
        <div class="tl-card-body">제주 특유의 원시림 속 비밀스러운 철길 포토존 탐방</div>
        <span class="tl-card-cost">관람료 8,000원</span>
      </div>
    </div>

    <div class="timeline-item">
      <div class="tl-time">17:00<br/>18:30</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('foot')">
        <div class="tl-card-title">1158족욕카페 함덕점 <span class="badge">체험</span></div>
        <div class="tl-card-body">해안을 바라보며 따뜻한 족욕과 온전한 휴식</div>
      </div>
    </div>

    <div class="timeline-item">
      <div class="tl-time">18:30<br/>19:30</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('return')">
        <div class="tl-card-title">렌트카 반납 및 공항 입성 <span class="badge">이동</span></div>
        <div class="tl-card-body">차량 조기 반납 후 지정 차고지 이동 셔틀 연계</div>
      </div>
    </div>

    <div class="timeline-item">
      <div class="tl-time">21:15<br/>22:30</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('return2')">
        <div class="tl-card-title">제주공항 발 김포행 <span class="badge">항공</span></div>
        <div class="tl-card-body">귀경 비행기 탑승 및 전체 여정 종료</div>
      </div>
    </div>
  </div>
</section>

<!-- ===== SUPPLIES ===== -->
<section class="supplies-section reveal">
  <span class="section-tag">CHECKLIST</span>
  <h2 class="section-title">소지품 점검 목록</h2>
  <div class="supplies-grid">
    <div class="supply-item required">🪪 본인 신분증 (필수)</div>
    <div class="supply-item">💊 비상 상비약</div>
    <div class="supply-item">☀️ 자외선 차단제</div>
    <div class="supply-item">🧴 위생/세면도구</div>
    <div class="supply-item">👟 산책용 운동화</div>
    <div class="supply-item">🧥 야간 방한용 겉옷</div>
    <div class="supply-item">📱 충전기 및 배터리</div>
    <div class="supply-item">💳 신용카드/현금</div>
    <div class="supply-item">📸 기록용 카메라</div>
    <div class="supply-item">🌂 휴대용 우산</div>
  </div>
</section>

<!-- ===== FOOTER ===== -->
<footer>
  <p>© 2026 바울교회 제주여행. ALL RIGHTS RESERVED.</p>
</footer>

<!-- ===== MODAL ===== -->
<div class="modal-overlay" id="modal-overlay" onclick="closeModal(event)">
  <div class="modal" id="modal-box">
    <button class="modal-close" onclick="closeModalDirect()">✕</button>
    <div class="modal-day-label" id="modal-day">TRACK 01</div>
    <h2 class="modal-title" id="modal-title">상세 기록</h2>
    <div class="modal-time" id="modal-time">00:00</div>
    <div class="modal-body" id="modal-body">내용 로딩 실패</div>
  </div>
</div>

<script>
  const DATA = {
    flight:   { day:'TRACK 01', title:'✈ 김포공항 발 제주행 항공기', time:'06:45 – 08:05', body:`<div class="info-row"><span class="info-label">출발지</span> 김포국제공항 06:45</div><div class="info-row"><span class="info-label">도착지</span> 제주국제공항 08:05</div><div class="info-row"><span class="info-label">유의사항</span> 항공기 보안 검사를 위해 바이오 등록 혹은 신분증 상시 지참 요망.</div>` },
    rentcar:  { day:'TRACK 01', title:'🚗 제주한라렌트카 차량 인수', time:'08:30 – 09:00', body:`<div class="info-row"><span class="info-label">소재지</span> 제주시 다호길 126</div><div class="info-row"><span class="info-label">연락처</span> 064-711-9393</div><div class="info-row"><span class="info-label">셔틀탑승</span> 제주공항 셔틀구역 5구역 11번 플랫폼 배치 (20분 상시 순환)</div>` },
    woljeong: { day:'TRACK 01', title:'🏖 월정리 해변', time:'09:00 – 09:50', body:`<div class="info-row"><span class="info-label">지역</span> 제주 구좌읍 월정리</div><div class="info-row"><span class="info-label">개요</span> 달이 머무는 바다라는 뜻의 맑은 해안 도로변 산책 코스</div>` },
    maze:     { day:'TRACK 01', title:'🌀 김녕미로공원 도보 탐방', time:'10:00 – 10:50', body:`<div class="info-row"><span class="info-label">비용</span> 일반 9,900원</div><div class="info-row"><span class="info-label">해설</span> 랠프 더스틴 교수가 평생을 바쳐 가꾼 국내 최초의 미로 정원 생태 공원</div>` },
    lunch1:   { day:'TRACK 01', title:'🍽 달이뜨는식탁 오찬', time:'11:00 – 12:00', body:`<div class="info-row"><span class="info-label">비용</span> 인당 평균 17,000원 선 내외 지출 발생</div><div class="info-row"><span class="info-label">메뉴</span> 파스타, 돈가스 등 서양식 베이스의 깔끔한 식단 구성</div>` },
    seongsan: { day:'TRACK 01', title:'🌋 성산일출봉 지질 트래킹', time:'12:30 – 13:30', body:`<div class="info-row"><span class="info-label">경로</span> 좌측 무료 탐방로 개방 구역</div><div class="info-row"><span class="info-label">가치</span> 유네스코 세계자연유산 등재, 바다 위 솟아오른 거대한 화산 응회구 관람</div>` },
    railbike: { day:'TRACK 01', title:'🚴 제주 레일바이크 철길 체험', time:'14:00 – 15:00', body:`<div class="info-row"><span class="info-label">비용</span> 팀당 70,000원 (사전 증빙 완료)</div><div class="info-row"><span class="info-label">구간</span> 구좌읍 상도리 일대 공동목장 지대 아우르는 순환 선로 35분 진행</div>` },
    sangum:   { day:'TRACK 01', title:'🌿 산굼부리 분화구 평원', time:'15:30 – 16:30', body:`<div class="info-row"><span class="info-label">비용</span> 대인 7,000원</div><div class="info-row"><span class="info-label">특이</span> 마르(Maar)형 평지 분화구로 천연기념물로 지정된 희귀 식물군 서식지 탐방</div>` },
    olle:     { day:'TRACK 01', title:'🏮 서귀포 매일올레시장 야간 탐방', time:'17:30 – 19:00', body:`<div class="info-row"><span class="info-label">형태</span> 야시장 먹거리 타운 자유 도보 이동</div><div class="info-row"><span class="info-label">권장</span> 모닥치기, 오메기떡, 흑돼지 말이 등 개별 선호에 맞춰 자유 석식 진행</div>` },
    accom:    { day:'TRACK 01', title:'🏡 숙소 여장 해제 및 정비', time:'19:30~', body:`<div class="info-row"><span class="info-label">구분</span> 민간 공유 처소 (Airbnb 예정)</div><div class="info-row"><span class="info-label">알림</span> 공식 호스트 피드백 수령 후 정확한 위도 및 진입 가이드 반영 예정</div>` },
    '1100':   { day:'TRACK 02', title:'🏔 한라산 1100고지 고산 습지', time:'09:00 – 10:30', body:`<div class="info-row"><span class="info-label">비용</span> 무료 개방</div><div class="info-row"><span class="info-label">해설</span> 한라산 중턱 해발 1100m 국도변 습지 생태계를 안전 데크를 따라 순환 도보 이동</div>` },
    lunch2:   { day:'TRACK 02', title:'🥗 도시정원 서귀포 오찬', time:'11:00 – 12:00', body:`<div class="info-row"><span class="info-label">특징</span> 가든형 레이아웃의 감성 식문화 공간</div><div class="info-row"><span class="info-label">비고</span> 세부 오더 내역은 당일 멤버 의견 수렴 예정</div>` },
    camellia: { day:'TRACK 02', title:'🌸 카멜리아힐 동백 수목원', time:'12:00 – 13:30', body:`<div class="info-row"><span class="info-label">비용</span> 인당 10,000원 (온라인 선처리 대상)</div><div class="info-row"><span class="info-label">규모</span> 수십 년 수령의 전 세계 품종 동백나무가 가득한 남부 최대 정원 단지</div>` },
    dragon:   { day:'TRACK 02', title:'🌊 용머리 해안 사구 절벽', time:'14:00 – 15:00', body:`<div class="info-row"><span class="info-label">관람</span> 해안가 암벽 지대 진입</div><div class="info-row"><span class="info-label">주의</span> 기상 및 조석 간만의 차에 따라 진입 전 통제 여부 확인 필수</div>` },
    sanyang:  { day:'TRACK 02', title:'🌲 산양큰엉곶 곶자왈 숲길', time:'15:30 – 16:30', body:`<div class="info-row"><span class="info-label">비용</span> 성인 8,000원</div><div class="info-row"><span class="info-label">특징</span> 숨골과 원시 수림이 그대로 보존된 곶자왈 숲속 숲길과 가공된 기차 레일 포토존</div>` },
    foot:     { day:'TRACK 02', title:'🦶 1158족욕카페 함덕점 여정 마무리', time:'17:00 – 18:30', body:`<div class="info-row"><span class="info-label">체험</span> 함덕 바다 조망 족욕 테라피</div><div class="info-row"><span class="info-label">효과</span> 이틀간 누적된 발의 긴장을 풀어내어 일상 복귀 전 신체 리듬 회복 수행</div>` },
    return:   { day:'TRACK 02', title:'🚗 차량 반납 프로세스 및 공항 입성', time:'18:30 – 19:30', body:`<div class="info-row"><span class="info-label">반납</span> 지정 한라렌트카 차고지 반납 완료 후 공항 이동 셔틀 연계</div><div class="info-row"><span class="info-label">정비</span> 수하물 위탁 및 공항 내부 처소에서 석식 해결</div>` },
    return2:  { day:'TRACK 02', title:'✈ 귀경 항공기 탑승 및 해산', time:'21:15 – 22:30', body:`<div class="info-row"><span class="info-label">이동</span> 제주국제공항 출발 (21:15) → 김포국제공항 도착 (22:30)</div><div class="info-row"><span class="info-label">메모</span> 각자 소지품 분실에 각별히 유의하며 무사 귀가 진행</div>` },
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
    if (e.target === document.getElementById('modal-overlay')) {
      closeModalDirect();
    }
  }

  document.addEventListener('DOMContentLoaded', () => {
    const revealElements = document.querySelectorAll('.reveal');
    const revealOnScroll = () => {
      const triggerBottom = window.innerHeight * 0.88;
      revealElements.forEach(el => {
        const elTop = el.getBoundingClientRect().top;
        if (elTop < triggerBottom) { el.classList.add('visible'); }
      });
    };
    revealOnScroll();
    window.addEventListener('scroll', revealOnScroll);
  });
</script>
</body>
</html>
