<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>제주도 1박 2일 여행 아카이브</title>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@500;700;900&family=Noto+Sans+KR:wght@400;500;700;900&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg-main: #f7f6f0;        /* 전체 배경: 아늑하고 깔끔한 크림 미색 */
      --text-main: #111111;      /* 본문: 가독성 최강의 내추럴 블랙 */
      --text-muted: #555555;     /* 보조 문구: 또렷한 다크 그레이 */
      --border-strong: #222222;   /* 입체감을 살리기 위한 선명한 구분선 테두리 */
      
      /* 확실하게 구별되는 고대비 파스텔 팔레트 */
      --btn-day1: #ffb3ba;       /* 첫째날 버튼: 화사한 파스텔 핑크 */
      --btn-day2: #baffc9;       /* 둘째날 버튼: 싱그러운 파스텔 민트 */
      --card-day1: #e8f4f8;      /* 1일차 일정: 청량한 파스텔 스카이 블루 */
      --card-day2: #f3eff9;      /* 2일차 일정: 아늑한 파스텔 라벤더 퍼플 */
      --card-accom: #fff2cc;     /* 숙소 카드: 시선을 사로잡는 파스텔 옐로우 */
    }

    * { margin: 0; padding: 0; box-sizing: border-box; }

    body {
      font-family: 'Noto Sans KR', sans-serif;
      background: var(--bg-main);
      color: var(--text-main);
      overflow-x: hidden;
      letter-spacing: -0.03em;
    }

    /* ── HERO SECTION ── */
    .hero {
      position: relative;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 40px 20px;
    }

    /* 요청사항 반영: 문구 변경 및 시각적 볼륨감 증폭 */
    .hero-badge {
      display: inline-block;
      font-size: 16px;
      font-weight: 900;
      letter-spacing: -0.01em;
      color: #1a365d;
      margin-bottom: 24px;
      background: #ebf8ff;
      padding: 8px 20px;
      border-radius: 30px;
      border: 2px solid #2b6cb0;
      box-shadow: 2px 2px 0px #2b6cb0;
    }

    .hero-title {
      font-size: clamp(2.4rem, 7vw, 4.2rem);
      font-weight: 900;
      line-height: 1.2;
      color: var(--text-main);
      margin-bottom: 20px;
    }

    .hero-title span { 
      font-size: 0.35em; 
      display: block; 
      color: var(--text-muted);
      margin-top: 14px;
      font-weight: 500;
      letter-spacing: 1px;
    }

    .hero-date {
      font-family: 'Inter', sans-serif;
      font-size: 1.1rem;
      font-weight: 700;
      color: var(--text-main);
      margin-bottom: 40px;
    }

    .hero-notice {
      border: 2px solid #e53e3e;
      background: #fff5f5;
      color: #c53030;
      padding: 12px 20px;
      font-size: 0.9rem;
      font-weight: 700;
      margin-bottom: 48px;
      border-radius: 8px;
      box-shadow: 3px 3px 0px #c53030;
    }

    /* 요청사항 반영: 첫째 날, 둘째 날 버튼이 훨씬 더 도드라지도록 디자인 전면 수정 */
    .hero-cards {
      display: flex;
      gap: 20px;
      position: relative;
      z-index: 10;
      width: 100%;
      max-width: 500px;
      justify-content: center;
    }

    .day-card-btn {
      flex: 1;
      display: flex;
      flex-direction: column;
      align-items: center;
      padding: 24px 20px;
      border: 3px solid var(--border-strong);
      cursor: pointer;
      transition: all 0.15s ease-out;
      text-decoration: none;
      border-radius: 16px;
    }

    /* 첫째 날 버튼 개별 색상 및 강한 3D 그림자 */
    .btn-first {
      background: var(--btn-day1);
      box-shadow: 5px 5px 0px var(--border-strong);
    }
    .btn-first:hover {
      transform: translate(2px, 2px);
      box-shadow: 3px 3px 0px var(--border-strong);
    }

    /* 둘째 날 버튼 개별 색상 및 강한 3D 그림자 */
    .btn-second {
      background: var(--btn-day2);
      box-shadow: 5px 5px 0px var(--border-strong);
    }
    .btn-second:hover {
      transform: translate(2px, 2px);
      box-shadow: 3px 3px 0px var(--border-strong);
    }

    .day-card-btn .day-num {
      font-family: 'Inter', sans-serif;
      font-size: 12px;
      font-weight: 900;
      letter-spacing: 1px;
      color: rgba(0,0,0,0.6);
      margin-bottom: 6px;
    }

    .day-card-btn .day-label {
      font-size: 1.4rem;
      font-weight: 900;
      color: #000000;
      margin-bottom: 4px;
    }

    .day-card-btn .day-desc { 
      font-size: 0.85rem; 
      color: #000000; 
      font-weight: 700; 
    }

    /* ── TIMELINE CONTAINER ── */
    .day-section { padding-bottom: 20px; }
    .day-header { padding: 90px 24px 30px; text-align: center; }

    .day-header .day-num-big {
      font-family: 'Inter', sans-serif;
      font-size: clamp(3.5rem, 10vw, 5rem);
      font-weight: 900;
      line-height: 1;
      color: var(--border-strong);
      opacity: 0.15;
      margin-bottom: 8px;
    }

    .day-header .day-sub {
      font-size: 1.15rem;
      font-weight: 900;
      color: var(--text-main);
    }

    .timeline {
      max-width: 800px;
      margin: 0 auto;
      padding: 0 24px 40px;
      position: relative;
    }

    .timeline::before {
      content: '';
      position: absolute;
      left: 114px;
      top: 0; bottom: 0;
      width: 3px;
      background: var(--border-strong);
    }

    .timeline-item {
      display: flex;
      gap: 24px;
      margin-bottom: 24px;
    }

    .tl-time {
      min-width: 90px;
      text-align: right;
      font-family: 'Inter', sans-serif;
      font-size: 0.95rem;
      font-weight: 700;
      color: var(--text-main);
      padding-top: 18px;
      line-height: 1.4;
    }

    .tl-dot-wrap { display: flex; align-items: flex-start; padding-top: 22px; position: relative; z-index: 1; }
    .tl-dot { width: 14px; height: 14px; border-radius: 50%; background: var(--bg-main); border: 3px solid var(--border-strong); margin-left: -6px; }

    /* 요청사항 반영: 밋밋한 화이트 탈피, 멀리서도 뚜렷한 파스텔 입체 카드 디자인 */
    .tl-card { 
      flex: 1; 
      border: 2px solid var(--border-strong);
      padding: 20px 24px;
      border-radius: 14px;
      cursor: pointer; 
      transition: all 0.15s ease-out;
      box-shadow: 4px 4px 0px var(--border-strong);
    }
    .tl-card:hover {
      transform: translate(2px, 2px);
      box-shadow: 2px 2px 0px var(--border-strong);
    }

    /* 1일차 카드: 화사한 파스텔 스카이 블루 */
    #day1 .tl-card { background: var(--card-day1); }
    /* 2일차 카드: 은은하고 예쁜 파스텔 라벤더 퍼플 */
    #day2 .tl-card { background: var(--card-day2); }

    .tl-card-title {
      font-size: 1.1rem;
      font-weight: 900;
      color: #000000;
      margin-bottom: 6px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
    }

    .tl-card-title .badge {
      font-size: 11px;
      font-weight: 700;
      padding: 3px 8px;
      border: 2px solid var(--border-strong);
      background: #ffffff;
      color: #000000;
      border-radius: 6px;
    }

    .tl-card-body { font-size: 0.9rem; color: var(--text-muted); line-height: 1.5; font-weight: 500; }
    
    /* 각 일정 내 관람비용 강조 표기 (요상항에 맞춰 요약 정보창은 제외하되 내부는 선명하게 유지) */
    .tl-card-cost { 
      display: inline-block; 
      margin-top: 10px; 
      font-size: 0.85rem; 
      font-weight: 700; 
      color: #d9480f; 
      background: #fff9db; 
      padding: 3px 8px; 
      border-radius: 6px; 
      border: 1.5px solid #ffa94d; 
    }

    /* ── ACCOMMODATION (요청사항 반영: 숙소 버튼의 색상과 디자인 초강조) ── */
    .accommodation-section { max-width: 800px; margin: 0 auto; padding: 30px 24px 60px; }
    
    .accom-card { 
      background: var(--card-accom); 
      border: 3px dashed #f59f00; 
      padding: 40px 30px; 
      text-align: center; 
      border-radius: 20px; 
      box-shadow: 6px 6px 0px var(--border-strong);
      transition: all 0.15s ease-out;
    }
    .accom-card:hover { 
      transform: translate(2px, 2px);
      box-shadow: 4px 4px 0px var(--border-strong);
    }
    
    .accom-card h3 { font-size: 1.5rem; font-weight: 900; color: #d9480f; margin-bottom: 10px; }
    .accom-card p { color: #5c3e35; font-size: 0.95rem; line-height: 1.6; font-weight: 700; }
    .accom-badge { display: inline-block; margin-top: 16px; font-size: 11px; font-weight: 900; color: #ffffff; background: #f59f00; border: 2px solid var(--border-strong); padding: 4px 12px; border-radius: 6px; box-shadow: 2px 2px 0px var(--border-strong); }

    /* ── SUPPLIES ── */
    .supplies-section { padding: 60px 24px; text-align: center; max-width: 800px; margin: 0 auto; }
    .section-title { font-size: 1.6rem; font-weight: 900; color: var(--text-main); margin-bottom: 30px; }
    .supplies-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(160px, 1fr)); gap: 12px; }
    .supply-item { background: #ffffff; border: 2px solid var(--border-strong); padding: 16px; font-size: 0.9rem; color: var(--text-main); text-align: center; font-weight: 700; border-radius: 10px; box-shadow: 3px 3px 0px var(--border-strong); }
    .supply-item.required { background: #ffc9c9; }

    /* ── FOOTER ── */
    footer { text-align: center; padding: 50px 24px; font-size: 0.85rem; color: var(--text-muted); font-weight: 700; border-top: 2px solid var(--border-strong); margin-top: 60px; }

    /* ── MODAL SYSTEM ── */
    .modal-overlay { display: none; position: fixed; inset: 0; background: rgba(0, 0, 0, 0.5); backdrop-filter: blur(4px); z-index: 1000; align-items: center; justify-content: center; padding: 20px; }
    .modal-overlay.open { display: flex; }
    .modal { background: #ffffff; border: 3px solid var(--border-strong); max-width: 500px; width: 100%; padding: 30px; position: relative; box-shadow: 6px 6px 0px var(--border-strong); border-radius: 16px; }
    .modal-close { position: absolute; top: 16px; right: 16px; background: none; border: none; font-size: 1.3rem; cursor: pointer; font-weight: 900; }
    .modal-day-label { font-size: 11px; font-weight: 900; color: var(--text-muted); margin-bottom: 8px; }
    .modal-title { font-size: 1.4rem; font-weight: 900; margin-bottom: 4px; }
    .modal-time { font-family: 'Inter', sans-serif; font-size: 0.9rem; color: var(--text-muted); margin-bottom: 20px; font-weight: 700; }
    .modal-body { font-size: 0.95rem; line-height: 1.7; }
    .modal-body .info-row { display: flex; gap: 12px; margin-bottom: 8px; border-bottom: 1px solid #eeeeee; padding-bottom: 6px; }
    .modal-body .info-label { font-weight: 900; min-width: 65px; color: #000000; }

    @media (max-width: 520px) {
      .timeline::before { left: 20px; }
      .timeline-item { flex-direction: column; gap: 8px; margin-bottom: 28px; }
      .tl-time { text-align: left; min-width: auto; padding-left: 36px; padding-top: 0; }
      .tl-dot-wrap { padding-top: 3px; position: absolute; }
      .tl-dot { margin-left: 15px; }
      .tl-card { padding: 16px 20px; }
      .hero-cards { flex-direction: column; width: 100%; gap: 16px; }
    }
  </style>
</head>
<body>

<!-- ===== HERO ===== -->
<section class="hero">
  <div class="hero-badge">예수님과 함께 하는 행복</div>
  <h1 class="hero-title">제주 여정<span>함께 떠나는 1박 2일의 기록</span></h1>
  <p class="hero-date">2026 . 06 . 10 — 06 . 11</p>

  <div class="hero-notice">
    ⚠️ 국외 및 도서지역 이동을 위한 신분증을 반드시 지참해 주십시오.
  </div>

  <!-- 요청사항 반영: 첫째 날/둘째 날 버튼 색상&디자인을 눈에 확 띄도록 3D 파스텔 입체 스타일로 교체 -->
  <div class="hero-cards">
    <a href="#day1" class="day-card-btn btn-first">
      <span class="day-num">TRACK 01</span>
      <span class="day-label">첫째 날</span>
      <span class="day-desc">6월 10일 (수)</span>
    </a>
    <a href="#day2" class="day-card-btn btn-second">
      <span class="day-num">TRACK 02</span>
      <span class="day-label">둘째 날</span>
      <span class="day-desc">6월 11일 (목)</span>
    </a>
  </div>
</section>

<!-- ===== DAY 1 (요청사항 반영: 파스텔 스카이 블루 카드 일괄 적용) ===== -->
<section class="day-section" id="day1">
  <div class="day-header">
    <div class="day-num-big">DAY 01</div>
    <div class="day-sub">6월 10일 (수) : 동해안 줄기를 따라 서귀포로 향하는 길</div>
  </div>

  <div class="timeline">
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

<!-- ===== ACCOMMODATION (요청사항 반영: 대기중인 숙소 섹션이 무조건 잘 보이도록 파스텔 옐로우 고대비 처리) ===== -->
<div class="accommodation-section">
  <div class="accom-card">
    <h3>🏡 예정 숙소 (Airbnb)</h3>
    <p>현재 상세 예약을 최종 조율 및 검토 중인 단계입니다.<br />확정 데이터가 전달되는 즉시 이곳에 정보가 실시간 박제됩니다.</p>
    <span class="accom-badge">확인 대기 중 (PENDING)</span>
  </div>
</div>

<!-- ===== DAY 2 (요청사항 반영: 파스텔 라벤더 퍼플 카드 일괄 적용) ===== -->
<section class="day-section" id="day2">
  <div class="day-header">
    <div class="day-num-big">DAY 02</div>
    <div class="day-sub">6월 11일 (목) : 산간 고지를 넘어 공항으로 돌아가는 마침표</div>
  </div>

  <div class="timeline">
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
        <div class="tl-card-title">카멜리아힐 동백숲 <span class="badge">명소</span></div>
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
<section class="supplies-section">
  <h2 class="section-title">🎒 필수 소지품 점검 목록</h2>
  <div class="supplies-grid">
    <div class="supply-item required">🪪 본인 신분증 (필수!)</div>
    <div class="supply-item">💊 개인 상비약</div>
    <div class="supply-item">☀️ 자외선 차단제</div>
    <div class="supply-item">🧴 세면도구 세트</div>
    <div class="supply-item">👟 편안한 운동화</div>
    <div class="supply-item">🧥 얇은 겉옷</div>
    <div class="supply-item">📱 충전 케이블</div>
    <div class="supply-item">🌂 휴대용 우산</div>
  </div>
</section>

<!-- ===== FOOTER ===== -->
<footer>
  <p>© 2026 바울교회 제주 여정 아카이브.</p>
</footer>

<!-- ===== MODAL OVERLAY ===== -->
<div class="modal-overlay" id="modal-overlay" onclick="closeModal(event)">
  <div class="modal" id="modal-box">
    <button class="modal-close" onclick="closeModalDirect()">✕</button>
    <div class="modal-day-label" id="modal-day">TRACK 01</div>
    <h2 class="modal-title" id="modal-title">상세 정보</h2>
    <div class="modal-time" id="modal-time">00:00</div>
    <div class="modal-body" id="modal-body">데이터를 불러오는 중입니다.</div>
  </div>
</div>

<script>
  const DATA = {
    flight:   { day:'DAY 01', title:'✈ 김포공항 발 제주행 항공기', time:'06:45 – 08:05', body:`<div class="info-row"><span class="info-label">출발지</span> 김포국제공항 06:45</div><div class="info-row"><span class="info-label">도착지</span> 제주국제공항 08:05</div><div class="info-row"><span class="info-label">유의사항</span> 항공기 수속 및 신분 확인 절차를 위해 최소 40분 전 공항 집결 필수.</div>` },
    rentcar:  { day:'DAY 01', title:'🚗 제주한라렌트카 차량 인수', time:'08:30 – 09:00', body:`<div class="info-row"><span class="info-label">소재지</span> 제주시 다호길 126</div><div class="info-row"><span class="info-label">연락처</span> 064-711-9393</div><div class="info-row"><span class="info-label">안내</span> 공항 셔틀구역 5구역 11번 홈에서 셔틀버스를 이용하여 차고지로 이동합니다.</div>` },
    woljeong: { day:'DAY 01', title:'🏖 월정리 해변 카페거리', time:'09:00 – 09:50', body:`<div class="info-row"><span class="info-label">위치</span> 제주 구좌읍 월정리 일대</div><div class="info-row"><span class="info-label">안내</span> 에메랄드빛 해안선을 배경으로 가벼운 사진 촬영 및 도보 산책 진행.</div>` },
    maze:     { day:'DAY 01', title:'🌀 김녕미로공원 탐방', time:'10:00 – 10:50', body:`<div class="info-row"><span class="info-label">비용</span> 성인 기준 9,900원</div><div class="info-row"><span class="info-label">내용</span> 우리나라 최초의 랠란디 미로 정원으로 이루어진 힐링 생태 공원 코스.</div>` },
    lunch1:   { day:'DAY 01', title:'🍽 달이뜨는식탁 오찬', time:'11:00 – 12:00', body:`<div class="info-row"><span class="info-label">예산</span> 평균 17,000원 선 지출 예정</div><div class="info-row"><span class="info-label">메뉴</span> 두툼한 흑돼지 돈가스와 파스타를 제공하는 감성 로컬 양식당.</div>` },
    seongsan: { day:'DAY 01', title:'🌋 성산일출봉 지질 탐방', time:'12:30 – 13:30', body:`<div class="info-row"><span class="info-label">경로</span> 좌측 무료 정상 탐방로 코스 활용</div><div class="info-row"><span class="info-label">가치</span> 유네스코 세계자연유산으로 지정된 거대한 사발 모양의 분화구 절경 관람.</div>` },
    railbike: { day:'DAY 01', title:'🚴 제주 레일바이크 철길 체험', time:'14:00 – 15:00', body:`<div class="info-row"><span class="info-label">비용</span> 팀당 70,000원 선 (예약 연계 완료)</div><div class="info-row"><span class="info-label">구간</span> 용눈이오름과 주변 목장지대를 편안하게 감상할 수 있는 자동 순환 철길 자전거.</div>` },
    sangum:   { day:'DAY 01', title:'🌿 산굼부리 천연 분화구', time:'15:30 – 16:30', body:`<div class="info-row"><span class="info-label">비용</span> 대인 기준 7,000원</div><div class="info-row"><span class="info-label">특징</span> 세계적으로 드문 마르형 평지 분화구로 풍성한 생태 수림 조망 가능.</div>` },
    olle:     { day:'DAY 01', title:'🏮 서귀포 매일올레시장 자유 탐방', time:'17:30 – 19:00', body:`<div class="info-row"><span class="info-label">내용</span> 개별 선호 품목에 맞춰 야시장 먹거리 구매 및 저녁 식사 자유 진행.</div>` },
    accom:    { day:'DAY 01', title:'🏡 숙소 체크인 및 미팅', time:'19:30~', body:`<div class="info-row"><span class="info-label">처소</span> 독채 에어비앤비 예정</div><div class="info-row"><span class="info-label">공지</span> 숙소 호스트의 세부 체크인 비밀번호 및 주소 발급 즉시 최종 데이터 업데이트 예정.</div>` },
    '1100':   { day:'DAY 02', title:'🏔 한라산 1100고지 고산 습지', time:'09:00 – 10:30', body:`<div class="info-row"><span class="info-label">코스</span> 나무 데크 순환로 도보 이동</div><div class="info-row"><span class="info-label">내용</span> 한라산 중턱 해발 1100m 고지에 형성된 특별한 람사르 습지 생태 체험.</div>` },
    lunch2:   { day:'DAY 02', title:'🥗 도시정원 서귀포 오찬', time:'11:00 – 12:00', body:`<div class="info-row"><span class="info-label">식사</span> 자연 친화적인 공간 레이아웃에서 즐기는 깔끔한 정갈식.</div>` },
    camellia: { day:'DAY 02', title:'🌸 카멜리아힐 동백 수목원', time:'12:00 – 13:30', body:`<div class="info-row"><span class="info-label">비용</span> 일반 대인 10,000원</div><div class="info-row"><span class="info-label">안내</span> 넓게 펼쳐진 수림 정원을 조용히 거닐며 사진 촬영 및 숲 힐링 진행.</div>` },
    dragon:   { day:'DAY 02', title:'🌊 용머리 해안 사구 절벽 탐방', time:'14:00 – 15:00', body:`<div class="info-row"><span class="info-label">유의</span> 당일 파도 및 만조 통제 여부 유선 확인 필수</div><div class="info-row"><span class="info-label">내용</span> 수천만 년 동안 층층이 쌓인 해안 사구 절벽을 따라 걷는 경이로운 자연 코스.</div>` },
    sanyang:  { day:'DAY 02', title:'🌲 산양큰엉곶 원시림 숲길', time:'15:30 – 16:30', body:`<div class="info-row"><span class="info-label">비용</span> 일반 대인 8,000원</div><div class="info-row"><span class="info-label">특징</span> 제주의 원시 허파인 곶자왈 내부를 안전하게 걸으며 감성 철길 포토존 활용.</div>` },
    foot:     { day:'DAY 02', title:'🦶 1158족욕카페 여정 마무리', time:'17:00 – 18:30', body:`<div class="info-row"><span class="info-label">체험</span> 함덕 바다 뷰를 감상하는 따뜻한 아로마 족욕</div><div class="info-row"><span class="info-label">내용</span> 이틀간 도보 여정으로 피로해진 발과 하체를 풀고 공항으로 향하는 힐링 마침표.</div>` },
    return:   { day:'DAY 02', title:'🚗 차량 반납 및 공항 입성', time:'18:30 – 19:30', body Indus: `<div class="info-row"><span class="info-label">인수처</span> 지정 한라렌트카 차고지 차량 반납</div><div class="info-row"><span class="info-label">연계</span> 전용 셔틀버스를 통해 제주국제공항 여객터미널로 정시 이동.</div>` },
    return2:  { day:'DAY 02', title:'✈ 귀경 항공기 탑승 및 전체 해산', time:'21:15 – 22:30', body:`<div class="info-row"><span class="info-label">출발지</span> 제주국제공항 21:15</div><div class="info-row"><span class="info-label">도착지</span> 김포국제공항 22:30</div><div class="info-row"><span class="info-label">비고</span> 개인 짐 유실물이 없도록 다시 한번 캐리어를 정비하며 최종 해산.</div>` },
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
</script>
</body>
</html>
