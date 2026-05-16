<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>지역별 인구 순이동률 대시보드 (2023–2025)</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.js"></script>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@tabler/icons-webfont@latest/dist/tabler-icons.min.css">
<style>
  @import url('https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@400;500;700&family=JetBrains+Mono:wght@400;500&display=swap');

  :root {
    --bg: #f8f7f4;
    --surface: #ffffff;
    --surface2: #f1efe8;
    --border: rgba(0,0,0,0.1);
    --text: #1a1a18;
    --text-sec: #5f5e5a;
    --text-hint: #888780;
    --accent-pos: #1d9e75;
    --accent-neg: #d85a30;
    --accent-blue: #378add;
    --accent-purple: #7f77dd;
    --accent-amber: #ba7517;
    --radius: 12px;
    --radius-sm: 8px;
  }

  * { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    font-family: 'Noto Sans KR', sans-serif;
    background: var(--bg);
    color: var(--text);
    min-height: 100vh;
    padding: 0;
  }

  header {
    background: var(--surface);
    border-bottom: 0.5px solid var(--border);
    padding: 1.25rem 2rem;
    display: flex;
    align-items: center;
    justify-content: space-between;
    position: sticky;
    top: 0;
    z-index: 10;
  }

  .header-title {
    display: flex;
    align-items: center;
    gap: 12px;
  }

  .header-title h1 {
    font-size: 18px;
    font-weight: 700;
    letter-spacing: -0.3px;
  }

  .badge {
    font-size: 11px;
    font-weight: 500;
    padding: 3px 10px;
    border-radius: 20px;
    background: var(--surface2);
    color: var(--text-sec);
    border: 0.5px solid var(--border);
  }

  .subtitle {
    font-size: 13px;
    color: var(--text-hint);
  }

  main {
    max-width: 1100px;
    margin: 0 auto;
    padding: 2rem 1.5rem;
    display: flex;
    flex-direction: column;
    gap: 1.5rem;
  }

  .metric-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
    gap: 12px;
  }

  .metric-card {
    background: var(--surface);
    border: 0.5px solid var(--border);
    border-radius: var(--radius);
    padding: 1rem 1.25rem;
    display: flex;
    flex-direction: column;
    gap: 4px;
  }

  .metric-label {
    font-size: 12px;
    color: var(--text-hint);
    display: flex;
    align-items: center;
    gap: 5px;
  }

  .metric-value {
    font-size: 22px;
    font-weight: 700;
    font-family: 'JetBrains Mono', monospace;
    letter-spacing: -0.5px;
  }

  .metric-sub {
    font-size: 12px;
    color: var(--text-sec);
    margin-top: 2px;
  }

  .pos { color: var(--accent-pos); }
  .neg { color: var(--accent-neg); }
  .blue { color: var(--accent-blue); }

  .card {
    background: var(--surface);
    border: 0.5px solid var(--border);
    border-radius: var(--radius);
    padding: 1.25rem 1.5rem;
  }

  .card-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin-bottom: 1rem;
  }

  .card-title {
    font-size: 15px;
    font-weight: 700;
    display: flex;
    align-items: center;
    gap: 8px;
    color: var(--text);
  }

  .card-title i { color: var(--text-hint); font-size: 16px; }

  .controls {
    display: flex;
    gap: 8px;
    flex-wrap: wrap;
    align-items: center;
  }

  select, button {
    font-family: 'Noto Sans KR', sans-serif;
    font-size: 13px;
    padding: 6px 12px;
    border-radius: var(--radius-sm);
    border: 0.5px solid var(--border);
    background: var(--surface);
    color: var(--text);
    cursor: pointer;
    outline: none;
    transition: background 0.15s;
  }

  select:hover, button:hover { background: var(--surface2); }

  button.active {
    background: var(--text);
    color: var(--surface);
    border-color: var(--text);
  }

  .chart-wrap {
    position: relative;
    width: 100%;
  }

  .legend {
    display: flex;
    flex-wrap: wrap;
    gap: 12px;
    margin-bottom: 12px;
    font-size: 12px;
    color: var(--text-sec);
  }

  .legend-item {
    display: flex;
    align-items: center;
    gap: 5px;
    cursor: pointer;
    padding: 3px 8px;
    border-radius: 4px;
    transition: background 0.1s;
    user-select: none;
  }

  .legend-item:hover { background: var(--surface2); }

  .legend-dot {
    width: 10px;
    height: 10px;
    border-radius: 2px;
    flex-shrink: 0;
  }

  .table-wrap {
    overflow-x: auto;
  }

  table {
    width: 100%;
    border-collapse: collapse;
    font-size: 13px;
  }

  th {
    text-align: left;
    padding: 8px 10px;
    font-weight: 500;
    color: var(--text-hint);
    border-bottom: 0.5px solid var(--border);
    white-space: nowrap;
    font-size: 12px;
  }

  td {
    padding: 9px 10px;
    border-bottom: 0.5px solid var(--border);
    font-family: 'JetBrains Mono', monospace;
    font-size: 13px;
  }

  td:first-child {
    font-family: 'Noto Sans KR', sans-serif;
    font-weight: 500;
    color: var(--text);
  }

  tr:hover td { background: var(--surface2); }

  .bar-inline {
    display: flex;
    align-items: center;
    gap: 6px;
  }

  .bar-bg {
    flex: 1;
    height: 6px;
    border-radius: 3px;
    background: var(--surface2);
    overflow: hidden;
  }

  .bar-fill {
    height: 100%;
    border-radius: 3px;
    transition: width 0.3s;
  }

  .section-label {
    font-size: 12px;
    font-weight: 500;
    color: var(--text-hint);
    text-transform: uppercase;
    letter-spacing: 0.6px;
    margin-bottom: 0.5rem;
  }

  .tab-bar {
    display: flex;
    gap: 4px;
    background: var(--surface2);
    padding: 4px;
    border-radius: var(--radius-sm);
    width: fit-content;
  }

  .tab {
    font-size: 13px;
    font-family: 'Noto Sans KR', sans-serif;
    padding: 5px 14px;
    border-radius: 6px;
    border: none;
    background: transparent;
    color: var(--text-sec);
    cursor: pointer;
    font-weight: 400;
    transition: all 0.15s;
  }

  .tab.active {
    background: var(--surface);
    color: var(--text);
    font-weight: 500;
    box-shadow: 0 1px 3px rgba(0,0,0,0.08);
  }

  .zero-line-label {
    font-size: 11px;
    color: var(--text-hint);
  }

  @media (max-width: 600px) {
    header { padding: 1rem; flex-direction: column; align-items: flex-start; gap: 6px; }
    main { padding: 1rem; }
  }
</style>
</head>
<body>

<header>
  <div class="header-title">
    <i class="ti ti-map-pin" style="font-size:20px; color:#378add;" aria-hidden="true"></i>
    <h1>지역별 인구 순이동률 대시보드</h1>
    <span class="badge">2023–2025</span>
  </div>
  <span class="subtitle">출처: 통계청 국내인구이동통계</span>
</header>

<main>

  <!-- 요약 지표 -->
  <div>
    <p class="section-label">핵심 요약</p>
    <div class="metric-grid">
      <div class="metric-card">
        <span class="metric-label"><i class="ti ti-trending-up" aria-hidden="true"></i> 3년 평균 최고 지역</span>
        <span class="metric-value pos">인천광역시</span>
        <span class="metric-sub">평균 순이동률 +1.03‰</span>
      </div>
      <div class="metric-card">
        <span class="metric-label"><i class="ti ti-trending-down" aria-hidden="true"></i> 3년 평균 최저 지역</span>
        <span class="metric-value neg">광주광역시</span>
        <span class="metric-sub">평균 순이동률 −0.73‰</span>
      </div>
      <div class="metric-card">
        <span class="metric-label"><i class="ti ti-star" aria-hidden="true"></i> 2025 최고 상승</span>
        <span class="metric-value pos">충청북도</span>
        <span class="metric-sub">2024 대비 +0.5‰ 상승</span>
      </div>
      <div class="metric-card">
        <span class="metric-label"><i class="ti ti-arrow-down-right" aria-hidden="true"></i> 2025 최대 하락</span>
        <span class="metric-value neg">광주광역시</span>
        <span class="metric-sub">2024 대비 −0.4‰ 하락</span>
      </div>
      <div class="metric-card">
        <span class="metric-label"><i class="ti ti-building" aria-hidden="true"></i> 순유입 지역 수 (2025)</span>
        <span class="metric-value blue">6</span>
        <span class="metric-sub">총 17개 지역 중</span>
      </div>
    </div>
  </div>

  <!-- 연도별 비교 차트 -->
  <div class="card">
    <div class="card-header">
      <span class="card-title"><i class="ti ti-chart-bar" aria-hidden="true"></i> 전 지역 연도별 순이동률 비교</span>
      <div class="tab-bar" id="chartTypeTabs">
        <button class="tab active" onclick="switchChartType('bar', this)">막대</button>
        <button class="tab" onclick="switchChartType('line', this)">라인</button>
      </div>
    </div>
    <div class="legend" id="allLegend"></div>
    <div class="chart-wrap" style="height: 340px;">
      <canvas id="allChart" role="img" aria-label="전 지역 연도별 인구 순이동률 비교 차트"></canvas>
    </div>
  </div>

  <!-- 지역별 추이 비교 -->
  <div class="card">
    <div class="card-header">
      <span class="card-title"><i class="ti ti-git-compare" aria-hidden="true"></i> 지역 간 추이 비교</span>
      <div class="controls">
        <select id="region1Select" onchange="updateCompareChart()"></select>
        <span style="color:var(--text-hint); font-size:13px;">vs</span>
        <select id="region2Select" onchange="updateCompareChart()"></select>
      </div>
    </div>
    <div class="legend" id="compareLegend"></div>
    <div class="chart-wrap" style="height: 280px;">
      <canvas id="compareChart" role="img" aria-label="두 지역 인구 순이동률 추이 비교 차트"></canvas>
    </div>
  </div>

  <!-- 순위 테이블 -->
  <div class="card">
    <div class="card-header">
      <span class="card-title"><i class="ti ti-table" aria-hidden="true"></i> 지역별 상세 데이터</span>
      <div class="controls">
        <label style="font-size:13px; color:var(--text-sec);">연도별 정렬:</label>
        <select id="sortYear" onchange="renderTable()">
          <option value="avg">3년 평균</option>
          <option value="2023">2023</option>
          <option value="2024">2024</option>
          <option value="2025">2025</option>
        </select>
      </div>
    </div>
    <div class="table-wrap">
      <table id="dataTable">
        <thead>
          <tr>
            <th>순위</th>
            <th>지역</th>
            <th>2023</th>
            <th>2024</th>
            <th>2025</th>
            <th>3년 평균</th>
            <th>추세</th>
          </tr>
        </thead>
        <tbody id="tableBody"></tbody>
      </table>
    </div>
  </div>

  <!-- 순유입/유출 현황 -->
  <div class="card">
    <div class="card-header">
      <span class="card-title"><i class="ti ti-arrows-exchange" aria-hidden="true"></i> 연도별 순유입·유출 현황</span>
    </div>
    <div class="chart-wrap" style="height: 220px;">
      <canvas id="flowChart" role="img" aria-label="연도별 순유입 및 순유출 지역 분포 차트"></canvas>
    </div>
  </div>

</main>

<script>
const DATA = {
  regions: ['서울특별시','부산광역시','대구광역시','인천광역시','광주광역시','대전광역시','울산광역시','세종특별자치시','경기도','강원특별자치도','충청북도','충청남도','전북특별자치도','전라남도','경상북도','경상남도','제주특별자치도'],
  years: [2023, 2024, 2025],
  values: {
    '서울특별시':   [-0.3, -0.5, -0.3],
    '부산광역시':   [-0.3, -0.4, -0.4],
    '대구광역시':   [-0.2, -0.2, -0.2],
    '인천광역시':   [ 1.1,  0.9,  1.1],
    '광주광역시':   [-0.6, -0.6, -1.0],
    '대전광역시':   [-0.2, -0.1,  0.2],
    '울산광역시':   [-0.6, -0.4, -0.5],
    '세종특별자치시':[ 0.4,  0.7,  0.0],
    '경기도':       [ 0.3,  0.5,  0.2],
    '강원특별자치도':[-0.1, -0.2, -0.1],
    '충청북도':     [ 0.2,  0.2,  0.7],
    '충청남도':     [ 0.7,  0.7,  0.4],
    '전북특별자치도':[-0.3, -0.3, -0.2],
    '전라남도':     [-0.1, -0.2,  0.1],
    '경상북도':     [-0.3, -0.3, -0.4],
    '경상남도':     [-0.5, -0.3, -0.2],
    '제주특별자치도':[-0.3, -0.5, -0.6],
  }
};

const COLORS = [
  '#378add','#1d9e75','#d85a30','#7f77dd','#ba7517',
  '#0f6e56','#993c1d','#534ab7','#3b6d11','#a32d2d',
  '#185fa5','#d4537e','#639922','#854f0b','#5f5e5a',
  '#0c447c','#3c3489'
];

function avg(arr) { return arr.reduce((a,b)=>a+b,0)/arr.length; }

function fmtVal(v) {
  const s = v.toFixed(1);
  return v > 0 ? '+'+s : s;
}

function colorForVal(v) {
  if (v > 0) return '#1d9e75';
  if (v < 0) return '#d85a30';
  return '#888780';
}

// All regions chart
let allChart, compareChart, flowChart;
let currentChartType = 'bar';

function buildAllChart(type='bar') {
  if (allChart) allChart.destroy();

  const labels = DATA.regions.map(r => r.replace('특별자치시','*').replace('특별자치도','*').replace('광역시','').replace('특별시',''));
  const datasets = DATA.years.map((yr, yi) => ({
    label: String(yr),
    data: DATA.regions.map(r => DATA.values[r][yi]),
    backgroundColor: ['rgba(55,138,221,0.75)','rgba(29,158,117,0.75)','rgba(216,90,48,0.75)'][yi],
    borderColor: ['#378add','#1d9e75','#d85a30'][yi],
    borderWidth: type === 'line' ? 2 : 0,
    borderRadius: type === 'bar' ? 4 : 0,
    tension: 0.3,
    pointRadius: type === 'line' ? 4 : 0,
    fill: false,
    borderDash: [[], [6,3], [2,2]][yi],
  }));

  const legend = document.getElementById('allLegend');
  legend.innerHTML = DATA.years.map((yr, yi) => {
    const c = ['#378add','#1d9e75','#d85a30'][yi];
    return `<span class="legend-item"><span class="legend-dot" style="background:${c}"></span>${yr}년</span>`;
  }).join('');

  allChart = new Chart(document.getElementById('allChart'), {
    type: type === 'line' ? 'line' : 'bar',
    data: { labels, datasets },
    options: {
      responsive: true,
      maintainAspectRatio: false,
      plugins: {
        legend: { display: false },
        tooltip: {
          callbacks: {
            label: ctx => ` ${ctx.dataset.label}년: ${fmtVal(ctx.parsed.y)}‰`
          }
        }
      },
      scales: {
        x: {
          ticks: { font: { size: 11, family: 'Noto Sans KR' }, color: '#888780', maxRotation: 30 },
          grid: { display: false },
        },
        y: {
          ticks: { font: { size: 11, family: 'JetBrains Mono' }, color: '#888780', callback: v => fmtVal(v)+'‰' },
          grid: { color: 'rgba(0,0,0,0.05)', lineWidth: 0.5 },
        }
      }
    }
  });
}

function switchChartType(type, btn) {
  currentChartType = type;
  document.querySelectorAll('#chartTypeTabs .tab').forEach(b => b.classList.remove('active'));
  btn.classList.add('active');
  buildAllChart(type);
}

// Compare chart
function buildCompareChart() {
  const sel1 = document.getElementById('region1Select');
  const sel2 = document.getElementById('region2Select');
  DATA.regions.forEach((r, i) => {
    const o1 = new Option(r, r); sel1.add(o1);
    const o2 = new Option(r, r); sel2.add(o2);
  });
  sel1.value = '광주광역시';
  sel2.value = '인천광역시';
  updateCompareChart();
}

function updateCompareChart() {
  if (compareChart) compareChart.destroy();
  const r1 = document.getElementById('region1Select').value;
  const r2 = document.getElementById('region2Select').value;
  const d1 = DATA.values[r1];
  const d2 = DATA.values[r2];

  const legend = document.getElementById('compareLegend');
  legend.innerHTML = [
    `<span class="legend-item"><span class="legend-dot" style="background:#7f77dd"></span>${r1}</span>`,
    `<span class="legend-item"><span class="legend-dot" style="background:#1d9e75"></span>${r2}</span>`,
  ].join('');

  compareChart = new Chart(document.getElementById('compareChart'), {
    type: 'line',
    data: {
      labels: DATA.years,
      datasets: [
        {
          label: r1, data: d1,
          borderColor: '#7f77dd', backgroundColor: 'rgba(127,119,221,0.1)',
          borderWidth: 2.5, pointRadius: 6, pointBackgroundColor: '#7f77dd',
          tension: 0.2, fill: true,
        },
        {
          label: r2, data: d2,
          borderColor: '#1d9e75', backgroundColor: 'rgba(29,158,117,0.1)',
          borderWidth: 2.5, pointRadius: 6, pointBackgroundColor: '#1d9e75',
          borderDash: [6,3], tension: 0.2, fill: true,
        }
      ]
    },
    options: {
      responsive: true,
      maintainAspectRatio: false,
      plugins: {
        legend: { display: false },
        tooltip: {
          callbacks: {
            label: ctx => ` ${ctx.dataset.label}: ${fmtVal(ctx.parsed.y)}‰`
          }
        }
      },
      scales: {
        x: {
          ticks: { font: { size: 12, family: 'JetBrains Mono' }, color: '#888780' },
          grid: { display: false },
        },
        y: {
          ticks: { font: { size: 11, family: 'JetBrains Mono' }, color: '#888780', callback: v => fmtVal(v)+'‰' },
          grid: { color: 'rgba(0,0,0,0.05)', lineWidth: 0.5 },
        }
      }
    }
  });
}

// Table
function renderTable() {
  const sortKey = document.getElementById('sortYear').value;
  const rows = DATA.regions.map(r => {
    const vals = DATA.values[r];
    return { region: r, y2023: vals[0], y2024: vals[1], y2025: vals[2], avg: avg(vals) };
  });
  rows.sort((a,b) => {
    const ka = sortKey === 'avg' ? a.avg : a['y'+sortKey];
    const kb = sortKey === 'avg' ? b.avg : b['y'+sortKey];
    return kb - ka;
  });
  const allAvg = rows.map(r => Math.abs(r.avg));
  const maxAvg = Math.max(...allAvg);

  const tbody = document.getElementById('tableBody');
  tbody.innerHTML = rows.map((r, i) => {
    const trend = r.y2025 > r.y2023 ? '▲' : r.y2025 < r.y2023 ? '▼' : '─';
    const trendColor = r.y2025 > r.y2023 ? '#1d9e75' : r.y2025 < r.y2023 ? '#d85a30' : '#888780';
    const barW = Math.round(Math.abs(r.avg) / maxAvg * 100);
    const barColor = r.avg >= 0 ? '#1d9e75' : '#d85a30';
    return `<tr>
      <td style="color:var(--text-hint); font-family:'JetBrains Mono'">${i+1}</td>
      <td style="font-family:'Noto Sans KR'">${r.region}</td>
      <td style="color:${colorForVal(r.y2023)}">${fmtVal(r.y2023)}</td>
      <td style="color:${colorForVal(r.y2024)}">${fmtVal(r.y2024)}</td>
      <td style="color:${colorForVal(r.y2025)}">${fmtVal(r.y2025)}</td>
      <td style="color:${colorForVal(r.avg)}; font-weight:500">${fmtVal(r.avg)}</td>
      <td>
        <div class="bar-inline">
          <span style="color:${trendColor}; font-size:12px; width:14px">${trend}</span>
          <div class="bar-bg"><div class="bar-fill" style="width:${barW}%; background:${barColor}"></div></div>
        </div>
      </td>
    </tr>`;
  }).join('');
}

// Flow chart
function buildFlowChart() {
  const inCount = DATA.years.map((_,yi) => DATA.regions.filter(r => DATA.values[r][yi] > 0).length);
  const outCount = DATA.years.map((_,yi) => DATA.regions.filter(r => DATA.values[r][yi] < 0).length);
  const neutralCount = DATA.years.map((_,yi) => DATA.regions.filter(r => DATA.values[r][yi] === 0).length);

  flowChart = new Chart(document.getElementById('flowChart'), {
    type: 'bar',
    data: {
      labels: DATA.years,
      datasets: [
        { label: '순유입', data: inCount, backgroundColor: 'rgba(29,158,117,0.75)', borderColor: '#1d9e75', borderWidth: 0, borderRadius: 4, stack: 'flow' },
        { label: '순유출', data: outCount, backgroundColor: 'rgba(216,90,48,0.75)', borderColor: '#d85a30', borderWidth: 0, borderRadius: 4, stack: 'flow' },
        { label: '중립', data: neutralCount, backgroundColor: 'rgba(136,135,128,0.5)', borderColor: '#888780', borderWidth: 0, borderRadius: 4, stack: 'flow' },
      ]
    },
    options: {
      responsive: true,
      maintainAspectRatio: false,
      plugins: {
        legend: { position: 'top', labels: { font: { size: 12, family: 'Noto Sans KR' }, usePointStyle: true, pointStyleWidth: 10, color: '#5f5e5a' } },
        tooltip: { callbacks: { label: ctx => ` ${ctx.dataset.label}: ${ctx.parsed.y}개 지역` } }
      },
      scales: {
        x: { ticks: { font: { size: 12, family: 'JetBrains Mono' }, color: '#888780' }, grid: { display: false } },
        y: { ticks: { font: { size: 11 }, color: '#888780', stepSize: 1 }, grid: { color: 'rgba(0,0,0,0.05)', lineWidth: 0.5 }, max: 17 }
      }
    }
  });
}

// Init
buildAllChart('bar');
buildCompareChart();
renderTable();
buildFlowChart();
</script>
</body>
</html>
