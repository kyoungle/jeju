<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>제주도 1박 2일 여행</title>
  <link href="https://fonts.googleapis.com/css2?family=Noto+Serif+KR:wght@300;400;600;700&family=Gowun+Batang:wght@400;700&family=Noto+Sans+KR:wght@300;400;500&display=swap" rel="stylesheet" />
  <style>
    :root {
      --jeju-green: #2d6a4f;
      --jeju-mint: #52b788;
      --jeju-sky: #90e0ef;
      --jeju-sand: #f4e9d8;
      --jeju-stone: #6b705c;
      --jeju-dark: #1b2a22;
      --jeju-cream: #faf7f2;
      --jeju-orange: #e76f51;
      --day1: #2d6a4f;
      --day2: #1d3d6e;
    }

    * { margin: 0; padding: 0; box-sizing: border-box; }

    body {
      font-family: 'Noto Sans KR', sans-serif;
      background: var(--jeju-cream);
      color: var(--jeju-dark);
      overflow-x: hidden;
    }

    /* ── HERO ── */
    .hero {
      position: relative;
      min-height: 100vh;
      background: linear-gradient(160deg, #0a3d2e 0%, #1b5e40 40%, #2d6a4f 70%, #3d8b6c 100%);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      overflow: hidden;
      padding: 60px 24px;
    }

    .hero::before {
      content: '';
      position: absolute; inset: 0;
      background: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='800' height='600' viewBox='0 0 800 600'%3E%3Cellipse cx='400' cy='550' rx='500' ry='120' fill='%23f4e9d8' opacity='0.08'/%3E%3Ccircle cx='120' cy='100' r='80' fill='%2352b788' opacity='0.1'/%3E%3Ccircle cx='700' cy='200' r='120' fill='%2390e0ef' opacity='0.07'/%3E%3C/svg%3E") center/cover;
    }

    /* 돌하르방 SVG 장식 */
    .hero-deco {
      position: absolute;
      bottom: 0; left: 50%;
      transform: translateX(-50%);
      width: 100%; max-width: 900px;
      opacity: 0.07;
      pointer-events: none;
    }

    .hero-badge {
      display: inline-block;
      background: rgba(255,255,255,0.12);
      border: 1px solid rgba(255,255,255,0.25);
      color: #a8d5c2;
      font-size: 12px;
      letter-spacing: 4px;
      text-transform: uppercase;
      padding: 8px 20px;
      border-radius: 30px;
      margin-bottom: 28px;
      backdrop-filter: blur(6px);
      animation: fadeDown 0.8s ease both;
    }

    .hero-title {
      font-family: 'Gowun Batang', serif;
      font-size: clamp(2.8rem, 8vw, 5.5rem);
      color: #fff;
      line-height: 1.15;
      margin-bottom: 16px;
      animation: fadeDown 0.9s ease 0.1s both;
    }

    .hero-title span { color: #90e0ef; }

    .hero-sub {
      font-family: 'Noto Serif KR', serif;
      font-size: clamp(1rem, 2.5vw, 1.3rem);
      color: rgba(255,255,255,0.75);
      margin-bottom: 10px;
      animation: fadeDown 1s ease 0.2s both;
    }

    .hero-date {
      font-size: 0.95rem;
      color: #a8d5c2;
      letter-spacing: 2px;
      margin-bottom: 48px;
      animation: fadeDown 1s ease 0.3s both;
    }

    .hero-notice {
      background: rgba(231, 111, 81, 0.18);
      border: 1px solid rgba(231, 111, 81, 0.4);
      color: #ffd6c8;
      padding: 14px 28px;
      border-radius: 12px;
      font-size: 0.95rem;
      font-weight: 500;
      margin-bottom: 56px;
      animation: fadeDown 1s ease 0.35s both;
      backdrop-filter: blur(6px);
    }

    .hero-notice strong { color: #ff9b80; }

    .hero-cards {
      display: flex;
      gap: 16px;
      flex-wrap: wrap;
      justify-content: center;
      animation: fadeDown 1s ease 0.4s both;
    }

    .day-card-btn {
      display: flex;
      flex-direction: column;
      align-items: center;
      padding: 28px 40px;
      border-radius: 20px;
      border: none;
      cursor: pointer;
      transition: transform 0.25s, box-shadow 0.25s;
      text-decoration: none;
      min-width: 180px;
    }

    .day-card-btn:hover { transform: translateY(-6px); box-shadow: 0 20px 40px rgba(0,0,0,0.35); }

    .day-card-btn.day1 {
      background: linear-gradient(135deg, #2d6a4f, #52b788);
      color: white;
    }

    .day-card-btn.day2 {
      background: linear-gradient(135deg, #1d3d6e, #2e6dab);
      color: white;
    }

    .day-card-btn .day-num {
      font-size: 11px;
      letter-spacing: 3px;
      text-transform: uppercase;
      opacity: 0.8;
      margin-bottom: 8px;
    }

    .day-card-btn .day-label {
      font-family: 'Gowun Batang', serif;
      font-size: 1.5rem;
      font-weight: 700;
      margin-bottom: 6px;
    }

    .day-card-btn .day-desc {
      font-size: 0.8rem;
      opacity: 0.8;
    }

    /* ── OVERVIEW SECTION ── */
    .overview {
      padding: 80px 24px;
      max-width: 900px;
      margin: 0 auto;
      text-align: center;
    }

    .section-tag {
      display: inline-block;
      font-size: 11px;
      letter-spacing: 4px;
      text-transform: uppercase;
      color: var(--jeju-mint);
      border-bottom: 1px solid var(--jeju-mint);
      padding-bottom: 4px;
      margin-bottom: 20px;
    }

    .section-title {
      font-family: 'Gowun Batang', serif;
      font-size: clamp(1.8rem, 4vw, 2.8rem);
      color: var(--jeju-dark);
      margin-bottom: 20px;
    }

    .section-desc {
      font-size: 1rem;
      color: var(--jeju-stone);
      line-height: 1.9;
      max-width: 600px;
      margin: 0 auto;
    }

    /* ── COST PILLS ── */
    .cost-grid {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      justify-content: center;
      margin-top: 40px;
    }

    .cost-pill {
      background: white;
      border: 1.5px solid #e0ede8;
      border-radius: 40px;
      padding: 10px 22px;
      font-size: 0.88rem;
      color: var(--jeju-dark);
      display: flex;
      align-items: center;
      gap: 8px;
      box-shadow: 0 2px 12px rgba(0,0,0,0.06);
    }

    .cost-pill .icon { font-size: 1.1rem; }
    .cost-pill .amt { font-weight: 700; color: var(--jeju-green); }

    /* ── DAY SECTION ── */
    .day-section {
      padding: 0 0 80px;
    }

    .day-header {
      padding: 60px 24px 40px;
      text-align: center;
      position: relative;
    }

    .day-header.d1 { background: linear-gradient(180deg, #e8f5ee 0%, var(--jeju-cream) 100%); }
    .day-header.d2 { background: linear-gradient(180deg, #e5eef7 0%, var(--jeju-cream) 100%); }

    .day-header .day-num-big {
      font-family: 'Gowun Batang', serif;
      font-size: clamp(3rem, 8vw, 5rem);
      line-height: 1;
      font-weight: 700;
      margin-bottom: 8px;
    }

    .day-header.d1 .day-num-big { color: var(--day1); }
    .day-header.d2 .day-num-big { color: var(--day2); }

    .day-header .day-sub {
      font-size: 1rem;
      color: var(--jeju-stone);
    }

    /* ── TIMELINE ── */
    .timeline {
      max-width: 720px;
      margin: 0 auto;
      padding: 0 24px;
      position: relative;
    }

    .timeline::before {
      content: '';
      position: absolute;
      left: 52px;
      top: 0; bottom: 0;
      width: 2px;
      background: linear-gradient(180deg, #52b788, #90e0ef);
    }

    .timeline.d2::before {
      background: linear-gradient(180deg, #2e6dab, #90c0ef);
    }

    .timeline-item {
      display: flex;
      gap: 24px;
      margin-bottom: 28px;
      position: relative;
    }

    .tl-time {
      min-width: 80px;
      text-align: right;
      padding-top: 18px;
      font-size: 0.78rem;
      color: var(--jeju-stone);
      line-height: 1.3;
      font-weight: 500;
    }

    .tl-dot-wrap {
      display: flex;
      flex-direction: column;
      align-items: center;
      position: relative;
      z-index: 1;
    }

    .tl-dot {
      width: 14px; height: 14px;
      border-radius: 50%;
      background: var(--jeju-mint);
      border: 3px solid var(--jeju-cream);
      box-shadow: 0 0 0 2px var(--jeju-mint);
      margin-top: 20px;
      flex-shrink: 0;
    }

    .d2 .tl-dot { background: #2e6dab; box-shadow: 0 0 0 2px #2e6dab; }

    .tl-card {
      flex: 1;
      background: white;
      border-radius: 16px;
      padding: 18px 22px;
      box-shadow: 0 2px 16px rgba(0,0,0,0.06);
      border: 1px solid rgba(82,183,136,0.15);
      transition: transform 0.2s, box-shadow 0.2s;
    }

    .tl-card:hover {
      transform: translateX(4px);
      box-shadow: 0 6px 24px rgba(0,0,0,0.1);
    }

    .d2 .tl-card { border-color: rgba(46,109,171,0.15); }

    .tl-card-title {
      font-family: 'Noto Serif KR', serif;
      font-size: 1.05rem;
      font-weight: 600;
      color: var(--jeju-dark);
      margin-bottom: 6px;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .tl-card-title .badge {
      font-family: 'Noto Sans KR', sans-serif;
      font-size: 10px;
      font-weight: 500;
      padding: 2px 8px;
      border-radius: 20px;
      letter-spacing: 0.5px;
    }

    .badge-food { background: #fef3cd; color: #8a6000; }
    .badge-spot { background: #d1f0e2; color: #1a5c3a; }
    .badge-move { background: #e8e8e8; color: #555; }
    .badge-stay { background: #e0eaff; color: #1a3a7a; }
    .badge-air  { background: #fde0d0; color: #8a2a00; }

    .tl-card-body {
      font-size: 0.88rem;
      color: var(--jeju-stone);
      line-height: 1.7;
    }

    .tl-card-cost {
      display: inline-block;
      margin-top: 8px;
      font-size: 0.8rem;
      font-weight: 700;
      color: var(--jeju-green);
      background: #e8f5ee;
      padding: 3px 10px;
      border-radius: 20px;
    }

    .d2 .tl-card-cost { color: #1d3d6e; background: #e0eaff; }

    /* ── ACCOMMODATION SECTION ── */
    .accommodation-section {
      max-width: 720px;
      margin: 0 auto 60px;
      padding: 0 24px;
    }

    .accom-card {
      background: white;
      border-radius: 20px;
      padding: 32px;
      border: 2px dashed #c8e6d8;
      text-align: center;
      position: relative;
      overflow: hidden;
    }

    .accom-card::before {
      content: '🏠';
      font-size: 3rem;
      display: block;
      margin-bottom: 12px;
    }

    .accom-card h3 {
      font-family: 'Gowun Batang', serif;
      font-size: 1.3rem;
      color: var(--jeju-dark);
      margin-bottom: 10px;
    }

    .accom-card p {
      color: var(--jeju-stone);
      font-size: 0.9rem;
      line-height: 1.7;
    }

    .accom-edit-hint {
      display: inline-block;
      margin-top: 16px;
      font-size: 0.8rem;
      color: var(--jeju-mint);
      border: 1px solid var(--jeju-mint);
      padding: 5px 14px;
      border-radius: 20px;
    }

    /* ── SUPPLIES SECTION ── */
    .supplies-section {
      background: var(--jeju-dark);
      color: white;
      padding: 60px 24px;
      text-align: center;
    }

    .supplies-section .section-tag { color: #90e0ef; border-color: #90e0ef; }
    .supplies-section .section-title { color: white; }

    .supplies-grid {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 14px;
      margin-top: 36px;
      max-width: 600px;
      margin-left: auto; margin-right: auto;
    }

    .supply-item {
      background: rgba(255,255,255,0.08);
      border: 1px solid rgba(255,255,255,0.15);
      border-radius: 12px;
      padding: 14px 22px;
      font-size: 0.9rem;
      display: flex;
      align-items: center;
      gap: 10px;
      backdrop-filter: blur(4px);
    }

    .supply-item.required {
      background: rgba(231,111,81,0.2);
      border-color: rgba(231,111,81,0.4);
    }

    /* ── FOOTER ── */
    footer {
      background: var(--jeju-dark);
      border-top: 1px solid rgba(255,255,255,0.08);
      text-align: center;
      padding: 32px 24px;
      font-size: 0.82rem;
      color: rgba(255,255,255,0.35);
    }

    /* ── MODAL ── */
    .modal-overlay {
      display: none;
      position: fixed; inset: 0;
      background: rgba(0,0,0,0.6);
      backdrop-filter: blur(4px);
      z-index: 1000;
      align-items: center;
      justify-content: center;
      padding: 24px;
    }

    .modal-overlay.open { display: flex; }

    .modal {
      background: var(--jeju-cream);
      border-radius: 24px;
      max-width: 600px;
      width: 100%;
      max-height: 85vh;
      overflow-y: auto;
      padding: 36px;
      position: relative;
      animation: modalIn 0.3s ease both;
    }

    .modal-close {
      position: absolute;
      top: 16px; right: 20px;
      background: none; border: none;
      font-size: 1.5rem;
      cursor: pointer;
      color: var(--jeju-stone);
      line-height: 1;
    }

    .modal-close:hover { color: var(--jeju-dark); }

    .modal-day-label {
      font-size: 11px;
      letter-spacing: 3px;
      text-transform: uppercase;
      color: var(--jeju-mint);
      margin-bottom: 8px;
    }

    .modal-title {
      font-family: 'Gowun Batang', serif;
      font-size: 1.6rem;
      color: var(--jeju-dark);
      margin-bottom: 6px;
    }

    .modal-time { font-size: 0.9rem; color: var(--jeju-stone); margin-bottom: 20px; }

    .modal-body { font-size: 0.95rem; color: var(--jeju-stone); line-height: 1.9; }
    .modal-body .info-row { display: flex; gap: 10px; margin-bottom: 10px; align-items: flex-start; }
    .modal-body .info-label { font-weight: 600; color: var(--jeju-dark); min-width: 60px; }

    /* ── EDIT NOTICE ── */
    .edit-banner {
      background: #fff8e7;
      border: 1px solid #ffd066;
      border-radius: 12px;
      padding: 14px 20px;
      font-size: 0.85rem;
      color: #7a5800;
      text-align: center;
      max-width: 720px;
      margin: 0 auto 40px;
    }

    /* ── ANIMATIONS ── */
    @keyframes fadeDown {
      from { opacity: 0; transform: translateY(-20px); }
      to   { opacity: 1; transform: translateY(0); }
    }

    @keyframes modalIn {
      from { opacity: 0; transform: scale(0.95) translateY(10px); }
      to   { opacity: 1; transform: scale(1) translateY(0); }
    }

    /* ── SCROLL REVEAL ── */
    .reveal { opacity: 0; transform: translateY(24px); transition: opacity 0.6s ease, transform 0.6s ease; }
    .reveal.visible { opacity: 1; transform: none; }

    /* ── RESPONSIVE ── */
    @media (max-width: 520px) {
      .timeline::before { left: 44px; }
      .tl-time { min-width: 64px; font-size: 0.72rem; }
      .modal { padding: 24px 20px; }
    }
  </style>
</head>
<body>

<!-- ===== HERO ===== -->
<section class="hero">
  <div class="hero-badge">✈ Jeju Island · 1박 2일</div>
  <h1 class="hero-title">제주도<br /><span>함께 떠나요</span></h1>
  <p class="hero-sub">바람 따라, 물빛 따라, 함께하는 제주 여행</p>
  <p class="hero-date">2025년 — 1박 2일</p>

  <div class="hero-notice">
    ⚠ <strong>신분증 필수 지참!</strong> &nbsp;잊지 마세요
  </div>

  <div class="hero-cards">
    <a href="#day1" class="day-card-btn day1">
      <span class="day-num">Day 01</span>
      <span class="day-label">첫째 날</span>
      <span class="day-desc">월정리 → 성산일출봉</span>
    </a>
    <a href="#day2" class="day-card-btn day2">
      <span class="day-num">Day 02</span>
      <span class="day-label">둘째 날</span>
      <span class="day-desc">1100고지 → 용머리해안</span>
    </a>
  </div>
</section>

<!-- ===== OVERVIEW ===== -->
<section class="overview reveal">
  <span class="section-tag">Overview</span>
  <h2 class="section-title">예상 입장료 안내</h2>
  <p class="section-desc">아래 금액은 참고용입니다. 렌트카 · 식비 · 개인 지출은 별도입니다.</p>

  <div class="cost-grid">
    <div class="cost-pill"><span class="icon">🌀</span> 김녕미로공원 <span class="amt">9,900원</span></div>
    <div class="cost-pill"><span class="icon">🚠</span> 레일바이크 <span class="amt">7만원 (사전예약)</span></div>
    <div class="cost-pill"><span class="icon">🌿</span> 산굼부리 <span class="amt">7,000원</span></div>
    <div class="cost-pill"><span class="icon">🌺</span> 카멜리아힐 <span class="amt">10,000원 (사전예약)</span></div>
    <div class="cost-pill"><span class="icon">🌊</span> 산양큰엉곶 <span class="amt">8,000원</span></div>
  </div>
</section>

<!-- ===== DAY 1 ===== -->
<section class="day-section" id="day1">
  <div class="day-header d1">
    <div class="day-num-big">Day 01</div>
    <div class="day-sub">수요일 · 월정리에서 서귀포 올레시장까지</div>
  </div>

  <div class="timeline reveal">
    <!-- 비행기 -->
    <div class="timeline-item">
      <div class="tl-time">06:45<br/>→08:05</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('flight')">
        <div class="tl-card-title">✈ 김포 → 제주 <span class="badge badge-air">항공</span></div>
        <div class="tl-card-body">김포공항 출발 · 제주공항 도착</div>
      </div>
    </div>

    <!-- 렌트카 -->
    <div class="timeline-item">
      <div class="tl-time">08:30<br/>→09:00</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('rentcar')">
        <div class="tl-card-title">🚗 제주한라렌트카 <span class="badge badge-move">이동</span></div>
        <div class="tl-card-body">셔틀버스 5구역 11번 승차 (20분 간격)</div>
      </div>
    </div>

    <!-- 월정리 -->
    <div class="timeline-item">
      <div class="tl-time">09:00<br/>→09:50</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('woljeong')">
        <div class="tl-card-title">🏖 월정리해수욕장 <span class="badge badge-spot">명소</span></div>
        <div class="tl-card-body">에메랄드빛 바다와 하얀 모래사장</div>
      </div>
    </div>

    <!-- 미로공원 -->
    <div class="timeline-item">
      <div class="tl-time">10:00<br/>→10:50</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('maze')">
        <div class="tl-card-title">🌀 김녕미로공원 <span class="badge badge-spot">명소</span></div>
        <div class="tl-card-body">제주 최대 규모의 미로 체험 공원</div>
        <span class="tl-card-cost">9,900원</span>
      </div>
    </div>

    <!-- 점심 -->
    <div class="timeline-item">
      <div class="tl-time">11:00<br/>→12:00</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('lunch1')">
        <div class="tl-card-title">🍽 달이뜨는식탁 <span class="badge badge-food">식사</span></div>
        <div class="tl-card-body">점심 식사</div>
        <span class="tl-card-cost">17,000원</span>
      </div>
    </div>

    <!-- 성산일출봉 -->
    <div class="timeline-item">
      <div class="tl-time">12:30<br/>→13:30</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('seongsan')">
        <div class="tl-card-title">🌋 성산일출봉 <span class="badge badge-spot">명소</span></div>
        <div class="tl-card-body">무료코스 관람 · 제주 유네스코 세계자연유산</div>
        <span class="tl-card-cost">무료코스</span>
      </div>
    </div>

    <!-- 레일바이크 -->
    <div class="timeline-item">
      <div class="tl-time">14:00<br/>→15:00</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('railbike')">
        <div class="tl-card-title">🚴 레일바이크 <span class="badge badge-spot">체험</span></div>
        <div class="tl-card-body">약 35분 코스 · 사전 예약 필수</div>
        <span class="tl-card-cost">7만원 (사전예약)</span>
      </div>
    </div>

    <!-- 산굼부리 -->
    <div class="timeline-item">
      <div class="tl-time">15:30<br/>→16:30</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('sangum')">
        <div class="tl-card-title">🌿 산굼부리 <span class="badge badge-spot">명소</span></div>
        <div class="tl-card-body">제주 유일의 분화구 식물 생태계 탐방</div>
        <span class="tl-card-cost">7,000원</span>
      </div>
    </div>

    <!-- 저녁 올레시장 -->
    <div class="timeline-item">
      <div class="tl-time">17:30<br/>→19:00</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('olle')">
        <div class="tl-card-title">🏮 서귀포 올레시장 <span class="badge badge-food">저녁</span></div>
        <div class="tl-card-body">제주 대표 야시장에서 자유롭게 즐기는 저녁</div>
      </div>
    </div>

    <!-- 숙소 -->
    <div class="timeline-item">
      <div class="tl-time">19:30~</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('accom')">
        <div class="tl-card-title">🏡 숙소 도착 & 자유시간 <span class="badge badge-stay">숙박</span></div>
        <div class="tl-card-body">미팅 & 자유시간</div>
      </div>
    </div>
  </div><!-- /timeline -->
</section>

<!-- ===== ACCOMMODATION ===== -->
<div class="accommodation-section reveal">
  <div class="edit-banner">
    ✏️ 아래 숙소 정보는 아직 미정입니다. Airbnb 상세 정보 수신 후 업데이트 예정입니다.
  </div>
  <div class="accom-card">
    <h3>첫째 날 숙소 (Airbnb)</h3>
    <p>현재 예약 확인 중입니다.<br />상세 주소 및 체크인 안내는 추후 공유드립니다.</p>
    <span class="accom-edit-hint">📌 수정 예정</span>
  </div>
</div>

<!-- ===== DAY 2 ===== -->
<section class="day-section" id="day2">
  <div class="day-header d2">
    <div class="day-num-big">Day 02</div>
    <div class="day-sub">목요일 · 1100고지에서 제주공항까지</div>
  </div>

  <div class="timeline d2 reveal">
    <!-- 1100고지 -->
    <div class="timeline-item">
      <div class="tl-time">09:00<br/>→10:30</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('1100')">
        <div class="tl-card-title">🏔 1100고지 <span class="badge badge-spot">명소</span></div>
        <div class="tl-card-body">한라산 1100m 고지 습지 탐방 · 청명한 아침 공기</div>
        <span class="tl-card-cost d2">무료</span>
      </div>
    </div>

    <!-- 점심 도시정원 -->
    <div class="timeline-item">
      <div class="tl-time">11:00<br/>→12:00</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('lunch2')">
        <div class="tl-card-title">🥗 도시정원 <span class="badge badge-food">점심</span></div>
        <div class="tl-card-body">서귀포 감성 맛집에서 점심 식사</div>
      </div>
    </div>

    <!-- 카멜리아힐 -->
    <div class="timeline-item">
      <div class="tl-time">12:00<br/>→13:30</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('camellia')">
        <div class="tl-card-title">🌸 카멜리아힐 <span class="badge badge-spot">명소</span></div>
        <div class="tl-card-body">동양 최대 동백 수목원 · 사전 예약 필수</div>
        <span class="tl-card-cost d2">10,000원 (사전예약)</span>
      </div>
    </div>

    <!-- 용머리 해안 -->
    <div class="timeline-item">
      <div class="tl-time">14:00<br/>→15:00</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('dragon')">
        <div class="tl-card-title">🌊 용머리 해안 <span class="badge badge-spot">명소</span></div>
        <div class="tl-card-body">화순 해안 절벽의 절경 · 파도 소리와 함께</div>
      </div>
    </div>

    <!-- 산양큰엉곶 -->
    <div class="timeline-item">
      <div class="tl-time">15:30<br/>→16:30</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('sanyang')">
        <div class="tl-card-title">🌲 산양큰엉곶 <span class="badge badge-spot">명소</span></div>
        <div class="tl-card-body">곶자왈 원시림과 해안 절벽이 어우러진 비경</div>
        <span class="tl-card-cost d2">8,000원</span>
      </div>
    </div>

    <!-- 족욕 카페 -->
    <div class="timeline-item">
      <div class="tl-time">17:00<br/>→18:30</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('foot')">
        <div class="tl-card-title">🦶 1158족욕카페 함덕점 <span class="badge badge-spot">체험</span></div>
        <div class="tl-card-body">따뜻한 족욕으로 여행의 피로를 풀어주는 마무리</div>
      </div>
    </div>

    <!-- 차 반납 & 공항 -->
    <div class="timeline-item">
      <div class="tl-time">18:30<br/>→19:30</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('return')">
        <div class="tl-card-title">✈ 차 반납 & 공항 이동 <span class="badge badge-air">항공</span></div>
        <div class="tl-card-body">차 반납 후 제주공항 도착 · 공항 투어 및 저녁 식사</div>
      </div>
    </div>

    <!-- 귀경 -->
    <div class="timeline-item">
      <div class="tl-time">21:15<br/>→22:30</div>
      <div class="tl-dot-wrap"><div class="tl-dot"></div></div>
      <div class="tl-card" onclick="openModal('return2')">
        <div class="tl-card-title">🏠 제주 → 김포 <span class="badge badge-air">항공</span></div>
        <div class="tl-card-body">제주공항 출발 · 김포공항 도착</div>
      </div>
    </div>
  </div><!-- /timeline d2 -->
</section>

<!-- ===== SUPPLIES ===== -->
<section class="supplies-section reveal">
  <span class="section-tag">Checklist</span>
  <h2 class="section-title" style="font-family:'Gowun Batang',serif;">준비물 체크리스트</h2>
  <div class="supplies-grid">
    <div class="supply-item required">🪪 신분증 <strong>(필수!)</strong></div>
    <div class="supply-item">💊 개인 상비약</div>
    <div class="supply-item">☀️ 자외선 차단제</div>
    <div class="supply-item">🧴 세면도구</div>
    <div class="supply-item">👟 편한 운동화</div>
    <div class="supply-item">🧥 바람막이/겉옷</div>
    <div class="supply-item">📱 보조배터리</div>
    <div class="supply-item">💳 카드/현금</div>
    <div class="supply-item">📸 카메라</div>
    <div class="supply-item">🌂 우산/우비</div>
  </div>
</section>

<!-- ===== FOOTER ===== -->
<footer>
  <p>🌿 제주도 1박 2일 여행 · 즐거운 추억 만들어요</p>
  <p style="margin-top:6px; font-size:0.75rem;">* 일정 및 숙소 정보는 변경될 수 있습니다</p>
</footer>

<!-- ===== MODAL ===== -->
<div class="modal-overlay" id="modal-overlay" onclick="closeModal(event)">
  <div class="modal" id="modal-box">
    <button class="modal-close" onclick="closeModalDirect()">✕</button>
    <div class="modal-day-label" id="modal-day">Day 01</div>
    <h2 class="modal-title" id="modal-title">제목</h2>
    <div class="modal-time" id="modal-time">시간</div>
    <div class="modal-body" id="modal-body">내용</div>
  </div>
</div>

<script>
  const DATA = {
    flight:   { day:'Day 01', title:'✈ 김포 → 제주 항공', time:'06:45 – 08:05', body:`<div class="info-row"><span class="info-label">출발</span> 김포공항 06:45</div><div class="info-row"><span class="info-label">도착</span> 제주공항 08:05</div><div class="info-row"><span class="info-label">안내</span> 탑승 전 신분증 확인 필수!</div>` },
    rentcar:  { day:'Day 01', title:'🚗 제주한라렌트카', time:'08:30 – 09:00', body:`<div class="info-row"><span class="info-label">주소</span> 제주시 다호길 126</div><div class="info-row"><span class="info-label">전화</span> 064-711-9393</div><div class="info-row"><span class="info-label">셔틀</span> 셔틀버스 승차장 5구역 11번 (20분 간격)</div>` },
    woljeong: { day:'Day 01', title:'🏖 월정리해수욕장', time:'09:00 – 09:50', body:`<div class="info-row"><span class="info-label">특징</span> 제주 동북쪽, 에메랄드빛 투명한 바다</div><div class="info-row"><span class="info-label">팁</span> 카페거리가 인근에 있어 커피 한 잔 즐기기 좋음</div>` },
    maze:     { day:'Day 01', title:'🌀 김녕미로공원', time:'10:00 – 10:50', body:`<div class="info-row"><span class="info-label">입장료</span> 9,900원</div><div class="info-row"><span class="info-label">특징</span> 제주 최대 미로 체험 공원, 가족 · 단체 인기 명소</div>` },
    lunch1:   { day:'Day 01', title:'🍽 달이뜨는식탁', time:'11:00 – 12:00', body:`<div class="info-row"><span class="info-label">식사비</span> 1인 17,000원</div><div class="info-row"><span class="info-label">특징</span> 제주 감성의 브런치 카페형 식당</div>` },
    seongsan: { day:'Day 01', title:'🌋 성산일출봉', time:'12:30 – 13:30', body:`<div class="info-row"><span class="info-label">코스</span> 무료코스 관람</div><div class="info-row"><span class="info-label">특징</span> 유네스코 세계자연유산, 해수면 위로 우뚝 솟은 수성화산</div><div class="info-row"><span class="info-label">팁</span> 사진 찍기 좋은 뷰포인트가 많으니 카메라 필수</div>` },
    railbike: { day:'Day 01', title:'🚴 레일바이크', time:'14:00 – 15:00', body:`<div class="info-row"><span class="info-label">이용료</span> 7만원 (사전 예약)</div><div class="info-row"><span class="info-label">소요</span> 약 35분 코스</div><div class="info-row"><span class="info-label">주의</span> 사전 예약 필수 · 예약 확인 후 출발</div>` },
    sangum:   { day:'Day 01', title:'🌿 산굼부리', time:'15:30 – 16:30', body:`<div class="info-row"><span class="info-label">입장료</span> 7,000원</div><div class="info-row"><span class="info-label">특징</span> 제주 유일의 분화구, 희귀 식물 생태계 보존 지역</div><div class="info-row"><span class="info-label">팁</span> 억새밭 풍경이 아름다움 · 산책로 정비 잘 되어 있음</div>` },
    olle:     { day:'Day 01', title:'🏮 서귀포 올레시장', time:'17:30 – 19:00', body:`<div class="info-row"><span class="info-label">특징</span> 서귀포 대표 전통 시장, 다양한 제주 먹거리</div><div class="info-row"><span class="info-label">추천</span> 고기국수, 흑돼지, 한치물회 등 제주 특산 음식</div><div class="info-row"><span class="info-label">참고</span> 개인 지출로 자유롭게 즐기세요</div>` },
    accom:    { day:'Day 01', title:'🏡 숙소 & 자유시간', time:'19:30~', body:`<div class="info-row"><span class="info-label">숙소</span> Airbnb (상세정보 추후 업데이트)</div><div class="info-row"><span class="info-label">안내</span> 현재 Airbnb 예약 확인 중입니다. 주소 및 체크인 방법은 수령 후 공유드립니다.</div><div class="info-row"><span class="info-label">일정</span> 도착 후 미팅 및 자유시간</div>` },
    '1100':   { day:'Day 02', title:'🏔 1100고지 산책', time:'09:00 – 10:30', body:`<div class="info-row"><span class="info-label">입장료</span> 무료</div><div class="info-row"><span class="info-label">특징</span> 해발 1,100m 한라산 고지대 습지 · 환상 숲 탐방</div><div class="info-row"><span class="info-label">팁</span> 아침이라 쌀쌀할 수 있으니 겉옷 필수</div>` },
    lunch2:   { day:'Day 02', title:'🥗 도시정원', time:'11:00 – 12:00', body:`<div class="info-row"><span class="info-label">특징</span> 서귀포 감성 맛집</div><div class="info-row"><span class="info-label">메뉴</span> 상세 메뉴 정보는 현지 확인</div>` },
    camellia: { day:'Day 02', title:'🌸 카멜리아힐', time:'12:00 – 13:30', body:`<div class="info-row"><span class="info-label">입장료</span> 10,000원 (사전 예약)</div><div class="info-row"><span class="info-label">특징</span> 동양 최대 동백 수목원, 500여 종 6,000여 그루의 동백나무</div><div class="info-row"><span class="info-label">주의</span> 사전 예약 필수</div>` },
    dragon:   { day:'Day 02', title:'🌊 용머리 해안', time:'14:00 – 15:00', body:`<div class="info-row"><span class="info-label">특징</span> 화산 활동으로 만들어진 해안 절벽의 절경</div><div class="info-row"><span class="info-label">팁</span> 파도가 높으면 통제될 수 있으니 미리 확인</div>` },
    sanyang:  { day:'Day 02', title:'🌲 산양큰엉곶', time:'15:30 – 16:30', body:`<div class="info-row"><span class="info-label">입장료</span> 8,000원</div><div class="info-row"><span class="info-label">특징</span> 곶자왈 원시림과 해안 절벽이 만나는 비경, 제주 서부 대표 명소</div>` },
    foot:     { day:'Day 02', title:'🦶 1158족욕카페 함덕점', time:'17:00 – 18:30', body:`<div class="info-row"><span class="info-label">특징</span> 따뜻한 족욕으로 여행 피로를 풀 수 있는 카페</div><div class="info-row"><span class="info-label">팁</span> 음료와 함께 편안하게 마무리</div>` },
    return:   { day:'Day 02', title:'🚗 차 반납 & 공항 이동', time:'18:30 – 19:30', body:`<div class="info-row"><span class="info-label">차 반납</span> 18:30 제주한라렌트카 반납</div><div class="info-row"><span class="info-label">공항</span> 19:00 제주공항 도착</div><div class="info-row"><span class="info-label">저녁</span> 19:30 ~ 20:30 공항 투어 및 저녁 식사</div>` },
    return2:  { day:'Day 02', title:'✈ 제주 → 김포', time:'21:15 – 22:30', body:`<div class="info-row"><span class="info-label">출발</span> 제주공항 21:15</div><div class="info-row"><span class="info-label">도착</span> 김포공항 22:30 (예정)</div><div class="info-row"><span class="info-label">안내</span> 즐거운 여행이었길 바랍니다 😊</div>` },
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
    if(e.target === document.getElementById('modal-overlay')) closeModalDirect();
  }

  // Scroll reveal
  const reveals = document.querySelectorAll('.reveal');
  const io = new IntersectionObserver(entries => {
    entries.forEach(e => { if(e.isIntersecting) { e.target.classList.add('visible'); io.unobserve(e.target); } });
  }, { threshold: 0.1 });
  reveals.forEach(r => io.observe(r));

  // Smooth scroll for anchor links
  document.querySelectorAll('a[href^="#"]').forEach(a => {
    a.addEventListener('click', e => {
      e.preventDefault();
      const target = document.querySelector(a.getAttribute('href'));
      if(target) target.scrollIntoView({ behavior: 'smooth' });
    });
  });
</script>
</body>
</html># jeju
