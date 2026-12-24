<!doctype html>
<html lang="zh-Hant">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#f7f6f2">
<title>OSAKA JOURNAL — 大阪五日旅</title>
<style>
:root{--paper:#f7f6f2;--ink:#242521;--muted:#77786f;--line:#e5e2da;--accent:#8a4035;--soft:#eeece5;--green:#687568}
*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;background:var(--paper);color:var(--ink);font-family:ui-sans-serif,system-ui,-apple-system,"Noto Sans TC","PingFang TC","Microsoft JhengHei",sans-serif;line-height:1.7;letter-spacing:.02em}
a{color:inherit;text-decoration:none}.wrap{max-width:760px;margin:auto;padding:0 22px 90px}
header{padding:34px 0 28px;border-bottom:1px solid var(--line)}
.eyebrow{font-size:10px;letter-spacing:.22em;color:var(--muted);text-transform:uppercase}
h1{font-family:Georgia,"Times New Roman",serif;font-weight:400;font-size:clamp(36px,9vw,58px);letter-spacing:.04em;line-height:1.06;margin:14px 0 10px}
.subtitle{font-size:13px;color:var(--muted);letter-spacing:.12em}
.tripline{display:flex;gap:18px;flex-wrap:wrap;margin-top:24px;font-size:12px;color:var(--muted)}
.tripline b{display:block;color:var(--ink);font-weight:500;font-size:14px}
.intro{padding:24px 0 18px;font-size:13px;color:#55564f}
.quick{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;margin:12px 0 28px}
.quick a{background:var(--soft);padding:12px 10px;text-align:center;font-size:12px;border-radius:2px}
.quick small{display:block;color:var(--muted);font-size:10px;letter-spacing:.08em}
.section-kicker{font-family:Georgia,serif;font-size:22px;font-weight:400;margin:34px 0 4px}
.section-note{font-size:11px;color:var(--muted);margin-bottom:15px}
.day{border-top:1px solid var(--line);padding:20px 0 24px}
.dayhead{display:flex;align-items:flex-start;justify-content:space-between;gap:10px}
.daynum{font-family:Georgia,serif;font-size:31px;line-height:1;color:var(--accent)}
.daytitle{font-size:16px;font-weight:500;margin:0}
.daymeta{font-size:11px;color:var(--muted);margin-top:3px}
.tag{font-size:10px;color:var(--green);border:1px solid #cbd1c7;padding:3px 8px;white-space:nowrap}
.timeline{margin-top:18px}
.stop{display:grid;grid-template-columns:62px 1fr;gap:12px;padding:11px 0;border-bottom:1px solid #ebe9e2}
.time{font-variant-numeric:tabular-nums;font-size:12px;color:var(--muted);padding-top:2px}
.stop h3{font-size:13px;font-weight:600;margin:0 0 3px}
.stop p{font-size:12px;color:#66675f;margin:0}
.actions{display:flex;gap:8px;flex-wrap:wrap;margin-top:8px}
.action{font-size:11px;border:1px solid var(--line);padding:5px 9px;border-radius:2px;background:#fbfaf7}
.action.primary{background:var(--ink);border-color:var(--ink);color:#fff}
.checkrow{display:flex;align-items:center;gap:8px;font-size:11px;color:var(--muted);margin-top:7px}
input[type=checkbox]{accent-color:var(--green);width:15px;height:15px}
.note{background:#efede6;padding:13px 14px;margin-top:14px;font-size:11px;color:#5d5e56;border-left:2px solid #b7b3a7}
.maplist{display:grid;grid-template-columns:1fr 1fr;gap:8px}
.mapitem{padding:12px;background:#efede6;font-size:12px}
.mapitem span{display:block;font-size:10px;color:var(--muted);margin-top:3px}
.checklist{border-top:1px solid var(--line);margin-top:20px;padding-top:16px}
.checklist label{display:flex;gap:9px;align-items:center;font-size:12px;padding:6px 0}
footer{border-top:1px solid var(--line);padding-top:20px;margin-top:34px;color:var(--muted);font-size:10px;text-align:center;letter-spacing:.08em}
@media(min-width:650px){.wrap{padding-left:34px;padding-right:34px}.day{padding:24px 0}.stop{grid-template-columns:78px 1fr}}

/* practical travel tools */
.emergency{margin:18px 0 26px;padding:16px;background:#242521;color:#fff;border-radius:3px}
.emergency h2{font-size:15px;font-weight:500;margin:0 0 5px}
.emergency p{font-size:11px;color:#d7d5ce;margin:0 0 12px}
.emergency-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:8px}
.emergency-grid a{display:block;background:#3b3c36;color:#fff;padding:11px 10px;font-size:12px;border:1px solid #56574f}
.emergency-grid small{display:block;color:#c5c3ba;font-size:10px}
.booking{margin:14px 0;padding:14px;background:#f0e9e3;border-left:3px solid var(--accent)}
.booking .booking-time{font-family:Georgia,serif;font-size:28px;line-height:1.2;color:var(--accent)}
.booking p{font-size:11px;margin:4px 0;color:#5d554f}
.pill{display:inline-block;border:1px solid #c9b7aa;padding:2px 7px;font-size:10px;margin:2px 3px 2px 0}
.subhead{font-size:14px;font-weight:600;margin:22px 0 8px}
.pack-grid{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.pack-card{background:#efede6;padding:12px}
.pack-card h3{font-size:12px;margin:0 0 7px}
.pack-card label{display:flex;gap:8px;align-items:flex-start;font-size:11px;padding:5px 0;border-bottom:1px solid #e1ded5}
.pack-card input{flex:0 0 auto;margin-top:3px}
.tip-list{padding-left:18px;margin:8px 0}
.tip-list li{font-size:11px;color:#5d5e56;margin:6px 0}
.tax-intro{font-size:12px;color:#55564f;margin:8px 0 14px}
.tax-flow{display:grid;grid-template-columns:1fr;gap:9px}
.tax-step{position:relative;background:#efede6;padding:13px 13px 13px 56px;min-height:76px;border:1px solid #e3dfd5}
.tax-step .num{position:absolute;left:13px;top:13px;width:30px;height:30px;border-radius:50%;display:grid;place-items:center;background:#242521;color:white;font-family:Georgia,serif;font-size:16px}
.tax-step h3{font-size:12px;margin:0 0 3px}
.tax-step p{font-size:11px;color:#62635b;margin:0}
.tax-arrow{text-align:center;color:var(--accent);font-size:18px;line-height:1}
.status-row{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin-top:8px}
.status{padding:9px;text-align:center;font-size:11px;background:#e5eee4;color:#34513a}
.status.red{background:#f3e5e2;color:#8a3028}
.source-note{font-size:10px;color:var(--muted);margin-top:10px}
@media(min-width:560px){.tax-flow{grid-template-columns:repeat(4,1fr);gap:8px}.tax-step{padding:48px 10px 12px;min-height:150px}.tax-step .num{left:10px;top:10px}.tax-arrow{display:none}}
@media(max-width:420px){.pack-grid{grid-template-columns:1fr}.quick{grid-template-columns:repeat(2,1fr)}}

</style>
</head>
<body>
<div class="wrap">
<header>
  <div class="eyebrow">A SMALL TRAVEL JOURNAL · KANSAI, JAPAN</div>
  <h1>OSAKA<br>JOURNAL</h1>
  <div class="subtitle">大阪五日旅・慢慢走，慢慢看。</div>
  <div class="tripline">
    <div><b>2027.01.02 — 01.06</b>5 DAYS / 4 NIGHTS</div>
    <div><b>2 TRAVELERS</b>TAIWAN → OSAKA</div>
    <div><b>08:00 — 22:00</b>DAILY PACE</div>
  </div>
</header>
<div class="intro">先看「快速求助」找機場、住宿與訂位；再看每日行程。導航按鈕會開啟 Google Maps。時間為規劃值，現場以航空公司、店家與活動通知為準。</div>
<section class="emergency" id="quickhelp"><h2>現在要去哪裡？</h2><p>慌張時先點這裡，不必往下翻整份行程。</p><div class="emergency-grid"><a target="_blank" href="https://www.google.com/maps/search/?api=1&query=Kansai+International+Airport">✈ 關西機場<small>KANSAI AIRPORT · KIX</small></a><a target="_blank" href="https://maps.app.goo.gl/hTUSEfRDEembeZS">⌂ 大阪住宿<small>開啟住宿 Google Maps</small></a><a target="_blank" href="https://www.google.com/maps/search/?api=1&query=Shinjuku+Yakiniku+Gyutan+no+Lemon+Osaka+Main+Branch">♨ 牛舌檸檬訂位餐廳<small>1/4 17:00 · J66QKN</small></a><a target="_blank" href="https://www.google.com/maps/search/?api=1&query=Shabuzen+Umedaten+Osaka">🍲 しゃぶ禅梅田店<small>1/3 晚餐</small></a></div></section>
<nav class="quick">
  <a href="#day1"><small>01 / SAT</small>抵達・難波</a>
  <a href="#day2"><small>02 / SUN</small>大阪城・梅田</a>
  <a href="#day3"><small>03 / MON</small>京都一日</a>
  <a href="#day4"><small>04 / TUE</small>伊根舟屋</a>
  <a href="#day5"><small>05 / WED</small>返程</a>
  <a href="#memo"><small>TRAVEL NOTE</small>備忘清單</a>
  <a href="#packing"><small>PACKING</small>行李清單</a>
  <a href="#taxfree"><small>TAX REFUND</small>退稅圖解</a>
</nav>

<div class="section-kicker">The itinerary</div>
<div class="section-note">行程時間為初版建議，車程與營業時間請以出發前及當日資訊為準。</div>

<section class="day" id="day1">
 <div class="dayhead"><div><div class="daynum">01</div><h2 class="daytitle">抵達大阪・難波散步</h2><div class="daymeta">1/2 SAT · ARRIVAL & SHOPPING</div></div><span class="tag">輕鬆適應日</span></div>
 <div class="timeline">
  <div class="stop"><div class="time">06:55</div><div><h3>高雄出發｜台灣虎航 IT284</h3><p>預計 10:40 抵達關西機場；實際抵達時間以機票與航班公告為準。</p></div></div>
  <div class="stop"><div class="time">10:40–13:00</div><div><h3>入境、領行李、前往大阪市區</h3><p>預留入境與交通緩衝，不建議把午餐訂得太緊。</p><div class="actions"><a class="action" target="_blank" href="https://www.google.com/maps/search/?api=1&query=Kansai+International+Airport+to+Nipponbashi+Higashi+Osaka">機場 → 住宿地圖</a></div></div></div>
  <div class="stop"><div class="time">13:00</div><div><h3>午餐｜Bistro Sumire</h3><p>大阪市浪速區日本橋西 2 丁目 3-6；若班機或入境延誤，先確認是否能延後用餐。</p><div class="actions"><a class="action primary" target="_blank" href="https://www.google.com/maps/search/?api=1&query=Bistro+Sumire+Osaka">地圖導航</a></div></div></div>
  <div class="stop"><div class="time">14:30</div><div><h3>回住宿放行李、休息</h3><p>住宿位置：大阪市浪速區日本橋東 3-1-16（依先前提供資訊整理）。</p><div class="actions"><a class="action" target="_blank" href="https://maps.app.goo.gl/hTUSEfRDEembeZS">開啟住宿地圖</a></div></div></div>
  <div class="stop"><div class="time">16:00</div><div><h3>心齋橋購物｜UNIQLO・GU・HOKA・OAKLEY</h3><p>集中在心齋橋一帶，依腳程與體力彈性調整；1/2 新年期間營業時間可能變動。</p><div class="actions"><a class="action" target="_blank" href="https://www.google.com/maps/search/?api=1&query=UNIQLO+SHINSAIBASHI+Osaka">UNIQLO</a><a class="action" target="_blank" href="https://www.google.com/maps/search/?api=1&query=GU+Shinsaibashi+Osaka">GU</a><a class="action" target="_blank" href="https://www.google.com/maps/search/?api=1&query=HOKA+Osaka+Shinsaibashi">HOKA</a><a class="action" target="_blank" href="https://www.google.com/maps/search/?api=1&query=Oakley+Store+Shinsaibashi+Osaka">OAKLEY</a></div></div></div>
  <div class="stop"><div class="time">18:30</div><div><h3>晚餐｜難波・心齋橋自由選擇</h3><p>牛舌檸檬已改安排在 1/4 17:00，第一晚不重複訂位；依購物進度找餐廳即可。</p></div></div>
  <div class="stop"><div class="time">20:00</div><div><h3>道頓堀・戎橋夜間散步</h3><p>看固力果招牌、沿河散步，逛到 21:30 左右回住宿。</p><div class="actions"><a class="action" target="_blank" href="https://www.google.com/maps/search/?api=1&query=Dotonbori+Osaka">道頓堀地圖</a></div></div></div>
 </div>
 <div class="note">小提醒：第一天午餐時間取決於入境速度。若 13:00 前無法抵達，建議先聯絡餐廳確認能否保留或改時段。</div>
</section>

<section class="day" id="day2">
 <div class="dayhead"><div><div class="daynum">02</div><h2 class="daytitle">大阪城・梅田城市散策</h2><div class="daymeta">1/3 SUN · CASTLE & UMEDA</div></div><span class="tag">城市經典</span></div>
 <div class="timeline">
  <div class="stop"><div class="time">08:30</div><div><h3>早餐・慢慢出門</h3><p>從惠美須町一帶出發，搭車前往大阪城公園。</p></div></div>
  <div class="stop"><div class="time">10:00</div><div><h3>大阪城公園・天守閣</h3><p>安排約 2 小時；若只想拍照散步，可不進天守閣，保留更多時間。</p><div class="actions"><a class="action primary" target="_blank" href="https://www.google.com/maps/search/?api=1&query=Osaka+Castle+Park">地圖導航</a></div></div></div>
  <div class="stop"><div class="time">12:30</div><div><h3>午餐・移動至梅田</h3><p>午餐不先鎖定餐廳，抵達梅田後再依當下想吃的選擇。</p></div></div>
  <div class="stop"><div class="time">14:00</div><div><h3>梅田逛街・Grand Front Osaka</h3><p>可把 OAKLEY 放在這天當備案；若第一天心齋橋已買齊，就把時間留給百貨與咖啡店。</p><div class="actions"><a class="action" target="_blank" href="https://www.google.com/maps/search/?api=1&query=Grand+Front+Osaka">Grand Front 地圖</a><a class="action" target="_blank" href="https://www.google.com/maps/search/?api=1&query=Oakley+Grand+Front+Osaka">OAKLEY 梅田店</a></div></div></div>
  <div class="stop"><div class="time">18:00</div><div><h3>晚餐｜しゃぶ禅 梅田店（Shabuzen Umedaten）</h3><p>堂島アバンザ地下 1 樓；建議事先訂位並確認套餐與用餐時間。</p><div class="actions"><a class="action primary" target="_blank" href="https://maps.app.goo.gl/2TjX7WbGoQN4yXe88">餐廳地圖</a></div></div></div>
  <div class="stop"><div class="time">19:45</div><div><h3>梅田夜景（體力許可再去）</h3><p>空中庭園展望台是可選行程；若晚餐後疲累，直接回住宿即可。</p><div class="actions"><a class="action" target="_blank" href="https://www.google.com/maps/search/?api=1&query=Umeda+Sky+Building+Kuchu+Teien+Observatory">展望台地圖</a></div></div></div>
 </div>
</section>

<section class="day" id="day3">
 <div class="dayhead"><div><div class="daynum">03</div><h2 class="daytitle">京都半日・大阪約會晚餐</h2><div class="daymeta">1/4 MON · KYOTO & DINNER</div></div><span class="tag">17:00 已訂位</span></div>
 <div class="timeline">
  <div class="stop"><div class="time">08:00</div><div><h3>大阪出發前往京都</h3><p>建議早點出發，今天需在下午返回大阪；交通班次請以當日查詢為準。</p><div class="actions"><a class="action" target="_blank" href="https://www.google.com/maps/dir/?api=1&origin=Ebisucho+Station+Osaka&destination=Kiyomizu-dera+Kyoto">大阪 → 清水寺路線</a></div></div></div>
  <div class="stop"><div class="time">09:30</div><div><h3>清水寺・二年坂・三年坂</h3><p>以清水寺與東山坡道為主，沿路散步、拍照與吃小點心。</p><div class="actions"><a class="action" target="_blank" href="https://www.google.com/maps/search/?api=1&query=Kiyomizu-dera+Kyoto">清水寺地圖</a><a class="action" target="_blank" href="https://www.google.com/maps/search/?api=1&query=Ninenzaka+Sannenzaka+Kyoto">二年坂・三年坂</a></div></div></div>
  <div class="stop"><div class="time">12:00</div><div><h3>午餐・東山周邊</h3><p>就近用餐，不安排跨區排隊；若時間延誤，優先縮短下午景點。</p></div></div>
  <div class="stop"><div class="time">13:00</div><div><h3>八坂神社・祇園（視時間選擇）</h3><p>時間充裕再散步；鴨川、河原町改為備選，不要影響回大阪交通。</p><div class="actions"><a class="action" target="_blank" href="https://www.google.com/maps/search/?api=1&query=Yasaka+Shrine+Kyoto">八坂神社</a><a class="action" target="_blank" href="https://www.google.com/maps/search/?api=1&query=Gion+Kyoto">祇園地圖</a></div></div></div>
  <div class="stop"><div class="time">14:00</div><div><h3>離開京都・返回大阪</h3><p>建議把 14:00 當作離開京都的目標，為市區交通與餐廳報到留緩衝。</p><div class="actions"><a class="action" target="_blank" href="https://www.google.com/maps/dir/?api=1&origin=Gion+Kyoto&destination=Shinjuku+Yakiniku+Gyutan+no+Lemon+Osaka+Main+Branch">京都 → 牛舌檸檬導航</a></div></div></div>
  <div class="stop"><div class="time">16:30</div><div><h3>抵達餐廳附近・預留緩衝</h3><p>先確認餐廳位置、整理訂位畫面與確認號碼，建議提早 10–15 分鐘到場。</p></div></div>
  <div class="stop"><div class="time">17:00</div><div><h3>晚餐｜Shinjuku Yakiniku Gyutan no Lemon Osaka Main Branch</h3><p>2 名｜訂位姓名：Chen, Po Han｜確認號碼：J66QKN｜目的：約會。</p><div class="actions"><a class="action primary" target="_blank" href="https://www.google.com/maps/search/?api=1&query=Shinjuku+Yakiniku+Gyutan+no+Lemon+Osaka+Main+Branch">餐廳導航</a><a class="action" href="#booking">查看訂位卡</a></div></div></div>
 </div>
 <div class="booking" id="booking"><span class="pill">RESERVATION CONFIRMED</span><div class="booking-time">17:00</div><strong>Shinjuku Yakiniku Gyutan no Lemon Osaka Main Branch</strong><p>2027/01/04（一）｜2 位｜Chen, Po Han</p><p>確認號碼 <strong>J66QKN</strong>　・　目的：約會</p><div class="actions"><a class="action primary" target="_blank" href="https://www.google.com/maps/search/?api=1&query=Shinjuku+Yakiniku+Gyutan+no+Lemon+Osaka+Main+Branch">開啟餐廳地圖</a></div></div>
 <div class="note">重要：京都行程以 14:00 左右離開為原則。若交通延誤，請直接縮短或取消祇園行程，優先確保 17:00 訂位。</div>
</section>

<section class="day" id="day4">
 <div class="dayhead"><div><div class="daynum">04</div><h2 class="daytitle">伊根舟屋・天橋立一日遊</h2><div class="daymeta">1/5 TUE · INE & AMANOHASHIDATE</div></div><span class="tag">Klook 團體行程</span></div>
 <div class="booking"><span class="pill">KLOOK BOOKING</span><strong>伊根舟屋＋天橋立一日遊</strong><p>集合時間：08:00｜集合地點：請以 Klook 憑證為準（尚待補入）</p><div class="actions"><a class="action primary" target="_blank" href="https://s.klook.com/c/xXWvVWqQ36">開啟 Klook 行程</a></div></div>
 <div class="timeline">
  <div class="stop"><div class="time">08:00</div><div><h3>集合・搭乘去程巴士</h3><p>集合地點尚未確認。出發前請打開 Klook 憑證核對集合地圖、報到時間與導遊聯絡方式。</p></div></div>
  <div class="stop"><div class="time">上午</div><div><h3>伊根舟屋・自由散策約 1 小時 30 分</h3><p>伊根舟屋群觀景台、伊根舟屋聚落、舟屋之里公園及海灣周邊；依導遊指示集合。</p><div class="actions"><a class="action" target="_blank" href="https://www.google.com/maps/search/?api=1&query=Ine+Funaya+Kyoto+Japan">伊根舟屋地圖</a></div></div></div>
  <div class="stop"><div class="time">接續</div><div><h3>伊根灣觀光船約 30 分鐘</h3><p>搭船欣賞伊根灣與舟屋景色；留意海風、暈船與海鷗，不要自行餵食或靠近船隻邊緣。</p><div class="actions"><a class="action" target="_blank" href="https://www.google.com/maps/search/?api=1&query=Ine+Bay+Sightseeing+Boat">觀光船位置</a></div></div></div>
  <div class="stop"><div class="time">下午</div><div><h3>天橋立・自由活動約 2 小時</h3><p>天橋立觀景台、Viewland、回旋橋、智恩寺與天橋立周邊；纜車／吊椅依當日開放與團體安排。</p><div class="actions"><a class="action" target="_blank" href="https://www.google.com/maps/search/?api=1&query=Amanohashidate+Viewland">天橋立 Viewland</a><a class="action" target="_blank" href="https://www.google.com/maps/search/?api=1&query=Chionji+Temple+Miyazu">智恩寺地圖</a></div></div></div>
  <div class="stop"><div class="time">15:30</div><div><h3>搭乘巴士返回</h3><p>你提供的行程文字標示車程約 2 小時；請依憑證上的實際上車地點準時集合。</p></div></div>
  <div class="stop"><div class="time">18:00</div><div><h3>回程節點（抵達地點待確認）</h3><p>原始行程文字標示「18:00 回程」，實際抵達大阪的地點與時間請以 Klook 憑證為準。</p></div></div>
 </div>
 <div class="note">遠程團體行程：手機先截圖集合地點、導遊電話與回程資訊。不要只依賴網路訊號；集合時間以憑證／導遊現場通知為準。</div>
</section>

<section class="day" id="day5">
 <div class="dayhead"><div><div class="daynum">05</div><h2 class="daytitle">回家・關西機場</h2><div class="daymeta">1/6 WED · DEPARTURE</div></div><span class="tag">預留緩衝</span></div>
 <div class="timeline">
  <div class="stop"><div class="time">07:30</div><div><h3>起床、退房、確認行李</h3><p>確認護照、機票、免稅品與行李重量。</p></div></div>
  <div class="stop"><div class="time">08:00</div><div><h3>從住宿出發前往關西機場</h3><p>建議預留交通延誤與報到時間；實際出發時間請依選定交通方式再確認。</p><div class="actions"><a class="action primary" target="_blank" href="https://www.google.com/maps/dir/?api=1&origin=Nipponbashi+Higashi+3-1-16+Osaka&destination=Kansai+International+Airport">住宿 → 關西機場</a></div></div></div>
  <div class="stop"><div class="time">11:30</div><div><h3>台灣虎航 IT285 起飛</h3><p>關西機場 → 台灣；請以航空公司通知與機票資訊為準。</p></div></div>
 </div>
</section>

<section id="memo">
 <div class="section-kicker">Travel notes</div><div class="section-note">勾選狀態會保存在這台裝置的瀏覽器；換手機或清除瀏覽資料後需重新勾選。</div>
 <div class="checklist">
  <label><input type="checkbox" data-save="passport"> 護照（效期確認）、機票／登機資訊</label>
  <label><input type="checkbox" data-save="hotel"> 住宿地址、入住資訊與聯絡方式</label>
  <label><input type="checkbox" data-save="insurance"> 旅平險、緊急聯絡人與保單資料</label>
  <label><input type="checkbox" data-save="cash"> 日幣現金、信用卡、海外刷卡功能</label>
  <label><input type="checkbox" data-save="sim"> eSIM／漫遊已開通，手機可上網</label>
  <label><input type="checkbox" data-save="visitjapan"> Visit Japan Web 資料已填寫（入境／海關申報）</label>
  <label><input type="checkbox" data-save="ine"> Klook 伊根＋天橋立集合地點、時間已確認</label>
  <label><input type="checkbox" data-save="bistro"> 確認 Bistro Sumire 午餐時間</label>
  <label><input type="checkbox" data-save="shabu"> 確認 1/3 Shabuzen 訂位</label>
  <label><input type="checkbox" data-save="gyutan"> 1/4 牛舌檸檬訂位資訊已截圖（J66QKN）</label>
  <label><input type="checkbox" data-save="flight"> 出發前再次確認 IT284／IT285 航班與行李規定</label>
 </div>
 <div class="section-kicker" style="font-size:18px;margin-top:28px">Map shortcuts</div>
 <div class="maplist">
  <a class="mapitem" target="_blank" href="https://www.google.com/maps/search/?api=1&query=Osaka+Castle+Park">大阪城公園<span>OSAKA CASTLE</span></a>
  <a class="mapitem" target="_blank" href="https://www.google.com/maps/search/?api=1&query=Shinsaibashi+Osaka">心齋橋<span>SHOPPING AREA</span></a>
  <a class="mapitem" target="_blank" href="https://www.google.com/maps/search/?api=1&query=Umeda+Osaka">梅田<span>UMEDA</span></a>
  <a class="mapitem" target="_blank" href="https://www.google.com/maps/search/?api=1&query=Gion+Kyoto">京都祇園<span>KYOTO</span></a>
  <a class="mapitem" target="_blank" href="https://www.google.com/maps/search/?api=1&query=Ine+Funaya">伊根舟屋<span>INE FUNAYA</span></a>
  <a class="mapitem" target="_blank" href="https://www.google.com/maps/search/?api=1&query=Kansai+International+Airport">關西機場<span>KIX</span></a>
 </div>
</section>

<section id="packing">
 <div class="section-kicker">Packing list</div><div class="section-note">日本 1 月偏冷，採洋蔥式穿搭；依實際天氣與個人需求增減。</div>
 <div class="pack-grid">
  <div class="pack-card"><h3>必帶文件・金流</h3>
   <label><input type="checkbox" data-save="p-passport"> 護照</label>
   <label><input type="checkbox" data-save="p-flight"> 電子機票／登機資料</label>
   <label><input type="checkbox" data-save="p-hotel"> 住宿與訂位憑證截圖</label>
   <label><input type="checkbox" data-save="p-card"> 信用卡＋少量日幣現金</label>
   <label><input type="checkbox" data-save="p-insurance"> 旅遊平安險資料</label>
  </div>
  <div class="pack-card"><h3>手機・電器</h3>
   <label><input type="checkbox" data-save="p-phone"> 手機與充電線</label>
   <label><input type="checkbox" data-save="p-esim"> eSIM／漫遊設定</label>
   <label><input type="checkbox" data-save="p-power"> 行動電源（隨身攜帶）</label>
   <label><input type="checkbox" data-save="p-adapter"> 日本 A 型插頭／充電器</label>
   <label><input type="checkbox" data-save="p-ear"> 耳機</label>
  </div>
  <div class="pack-card"><h3>衣物・保暖</h3>
   <label><input type="checkbox" data-save="p-coat"> 保暖外套／羽絨衣</label>
   <label><input type="checkbox" data-save="p-inner"> 發熱衣、毛衣／中層</label>
   <label><input type="checkbox" data-save="p-pants"> 長褲、襪子、內衣褲</label>
   <label><input type="checkbox" data-save="p-shoes"> 好走、防滑的鞋</label>
   <label><input type="checkbox" data-save="p-scarf"> 圍巾、手套（怕冷者）</label>
  </div>
  <div class="pack-card"><h3>日常用品・藥品</h3>
   <label><input type="checkbox" data-save="p-toiletry"> 牙刷、保養品、個人用品</label>
   <label><input type="checkbox" data-save="p-meds"> 個人常備藥／處方藥</label>
   <label><input type="checkbox" data-save="p-mask"> 口罩、面紙、濕紙巾</label>
   <label><input type="checkbox" data-save="p-bag"> 輕便購物袋／摺疊袋</label>
   <label><input type="checkbox" data-save="p-umbrella"> 折疊傘</label>
  </div>
 </div>
 <div class="note">行動電源請放隨身行李，不要託運；容量與數量依航空公司最新規定。藥品、液體、電池及行李尺寸也請出發前核對台灣虎航規定。</div>
</section>

<section id="japan-tips">
 <div class="section-kicker">Japan travel basics</div><div class="section-note">幾個在現場最容易忘記的提醒。</div>
 <ul class="tip-list">
  <li><strong>交通：</strong>搭車先確認方向、月台與末班車；上下車不要擋住車門，車廂內降低音量。</li>
  <li><strong>付款：</strong>小店可能只收現金；信用卡與 IC 卡也不代表每間店都能使用，保留一些日幣。</li>
  <li><strong>垃圾：</strong>街上垃圾桶較少，可帶小袋暫存垃圾，回住宿或找到分類垃圾桶再丟。</li>
  <li><strong>用餐：</strong>排隊依店家指示，不要自行佔位；有訂位請準時，遲到先聯絡店家。</li>
  <li><strong>拍照：</strong>私人住宅、店內與神社寺院依現場標示；伊根舟屋是居民生活區，勿擅闖私人空間。</li>
  <li><strong>緊急狀況：</strong>警察 110、消防／救護車 119；需要協助時可先向車站服務台、店員或飯店櫃檯求助。</li>
  <li><strong>重要資料：</strong>護照、訂位、Klook 集合資訊與住宿地址先截圖離線保存，避免只依賴網路。</li>
 </ul>
</section>

<section id="taxfree">
 <div class="section-kicker">Tax refund guide</div><div class="section-note">日本退稅新制｜適用 2026/11/1 起購買的商品，你這趟 2027 年 1 月適用。</div>
 <p class="tax-intro"><strong>記住一句話：先付含稅價，離境前讓海關確認商品，再依店家設定退款。</strong> 不再是舊制結帳時直接扣掉消費稅。</p>
 <div class="tax-flow">
  <div class="tax-step"><span class="num">1</span><h3>購買時｜出示護照</h3><p>在有免稅服務的店家購買，先支付含稅價格；依店家指示登記退款方式並保留購買紀錄。</p></div>
  <div class="tax-step"><span class="num">2</span><h3>離境前｜先辦退稅查核</h3><p>到關西機場國際線出境大廳，使用退稅自助機台；也可依現場指示使用 Visit Japan Web。</p></div>
  <div class="tax-step"><span class="num">3</span><h3>海關查驗｜商品要在手邊</h3><p>出示護照。若系統要求查驗，帶商品到海關檢查；請在託運含退稅商品的行李前完成。</p></div>
  <div class="tax-step"><span class="num">4</span><h3>完成查核｜等待退款</h3><p>海關確認可攜出日本後，由免稅店或其退款服務業者依購買時登記方式退款。</p></div>
 </div>
 <div class="status-row"><div class="status"><strong>GREEN ✓</strong><br>顯示綠色：程序完成</div><div class="status red"><strong>RED !</strong><br>顯示紅色：依指示接受海關檢查</div></div>
 <div class="subhead">退稅前先確認</div>
 <ul class="tip-list">
  <li>同一家店、同一天購買，未稅金額合計需達 <strong>¥5,000</strong>。</li>
  <li>商品須在購買日起 <strong>90 天內</strong>帶離日本，且需能在離境時由本人完整攜出。</li>
  <li>同一筆交易／收據上的免稅商品要能一併出示；若缺少其中商品，該筆交易可能無法完成退款。</li>
  <li>食品、飲料、化妝品等消耗品若在日本境內已食用或使用，可能不符合退稅查核條件。</li>
  <li>退稅查核要在航空公司託運行李前辦理；若商品已託運，海關可能無法查驗。</li>
  <li>關西機場可依現場指示使用退稅機台；部分指定區域可使用 Visit Japan Web，請以機場當日公告為準。</li>
 </ul>
 <div class="note"><strong>機場實用順序：</strong>抵達 KIX → 先找退稅查核機台／依指示完成 VJW → 如被要求，帶商品給海關檢查 → 再辦理航空公司報到與託運 → 安檢、出境。請預留充足時間。</div>
 <div class="actions"><a class="action primary" target="_blank" href="https://www.customs.go.jp/kaigairyoko/taxrefund.htm">日本海關官方退稅說明</a><a class="action" target="_blank" href="https://www.mlit.go.jp/kankocho/tax-free/">日本觀光廳退稅資訊</a></div>
 <div class="source-note">依日本海關與日本觀光廳公告整理；各店退款方式、服務費與實際操作依店家／退款業者規定。出境當天以關西機場現場指示為準。</div>
</section>

<footer>OSAKA JOURNAL · MADE FOR A SLOWER TRIP<br>把重要資訊先存好，旅途中就能從容一點。<br>行程、營業時間與交通以官方／店家當日公告為準。</footer>
</div>
<script>
document.querySelectorAll('input[data-save]').forEach(el=>{
 const key='osaka-journal-'+el.dataset.save;
 try{el.checked=localStorage.getItem(key)==='1';el.addEventListener('change',()=>localStorage.setItem(key,el.checked?'1':'0'));}catch(e){}
});
</script>
</body></html>
