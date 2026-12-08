
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MUIT EE Student Hub</title>

<style>
:root {
 --navy:#071a36;
 --blue:#1459c7;
 --cyan:#20c5d8;
 --ink:#14243b;
 --muted:#6c7b91;
 --bg:#f3f7fc;
 --line:#e3eaf3;
}

* { box-sizing:border-box; }

body {
 margin:0;
 font-family:Inter,Segoe UI,Arial,sans-serif;
 background:var(--bg);
 color:var(--ink);
}

header {
 background:linear-gradient(115deg,#071a36,#124eaa 68%,#11a9c3);
 color:white;
 padding:24px max(5%,calc((100% - 1200px)/2));
 position:relative;
 overflow:hidden;
}

header:after {
 content:"⚡";
 position:absolute;
 right:8%;
 top:-45px;
 font-size:220px;
 opacity:.08;
 transform:rotate(12deg);
}

.top {
 display:flex;
 align-items:center;
 gap:14px;
 position:relative;
 z-index:1;
}

.logo {
 width:52px;
 height:52px;
 border:1px solid #ffffff70;
 border-radius:16px;
 display:grid;
 place-items:center;
 font-size:27px;
 background:#ffffff18;
}

.brand h1 {
 margin:0;
 font-size:clamp(22px,4vw,34px);
 letter-spacing:.5px;
}

.brand p {
 margin:5px 0 0;
 color:#d7e9ff;
 font-size:12px;
 letter-spacing:2px;
}

nav {
 display:flex;
 gap:8px;
 flex-wrap:wrap;
 margin-top:24px;
 position:relative;
 z-index:1;
}

nav button,
.nav-link {
 border:1px solid #ffffff45;
 background:#ffffff12;
 color:white;
 padding:10px 15px;
 border-radius:10px;
 cursor:pointer;
 font-weight:600;
 text-decoration:none;
}

nav button.active,
nav button:hover,
.nav-link:hover {
 background:white;
 color:#104da2;
}

main {
 max-width:1200px;
 margin:26px auto;
 padding:0 20px 50px;
}

.hero {
 background:white;
 border:1px solid var(--line);
 border-radius:20px;
 padding:28px;
 display:flex;
 justify-content:space-between;
 align-items:center;
 gap:20px;
 box-shadow:0 10px 30px #102c5010;
}

.hero h2 {
 font-size:clamp(24px,4vw,36px);
 margin:0 0 9px;
}

.hero p {
 margin:0;
 color:var(--muted);
 line-height:1.6;
}

.hero .bolt {
 font-size:68px;
 color:#1d75d5;
 background:#edf6ff;
 border-radius:22px;
 padding:12px 22px;
}

.stats {
 display:grid;
 grid-template-columns:repeat(4,1fr);
 gap:14px;
 margin:18px 0 26px;
}

.stat {
 background:white;
 border:1px solid var(--line);
 border-radius:16px;
 padding:18px;
}

.stat strong {
 display:block;
 font-size:27px;
 color:#1358bd;
}

.stat span {
 color:var(--muted);
 font-size:13px;
}

.panel {
 background:white;
 border:1px solid var(--line);
 border-radius:18px;
 padding:22px;
 margin-top:18px;
 box-shadow:0 8px 25px #102c5008;
}

.panel h2 {
 margin:0 0 6px;
 font-size:22px;
}

.sub {
 color:var(--muted);
 margin:0 0 18px;
 font-size:14px;
}

.tools {
 display:flex;
 gap:10px;
 flex-wrap:wrap;
 margin:16px 0;
}

.tools input,
.tools select {
 padding:12px 14px;
 border:1px solid #d6e0ed;
 border-radius:10px;
 font:inherit;
 min-width:190px;
 outline:none;
}

.tools input:focus,
.tools select:focus {
 border-color:#2473d1;
}

.btn {
 display:inline-block;
 background:#1459c7;
 color:white;
 border:0;
 padding:11px 16px;
 border-radius:10px;
 cursor:pointer;
 font-weight:700;
 text-decoration:none;
}

.btn.secondary {
 background:#eaf2ff;
 color:#1459c7;
}

table {
 width:100%;
 border-collapse:collapse;
 font-size:14px;
}

th {
 text-align:left;
 background:#f0f5fc;
 color:#344967;
 padding:13px 10px;
 white-space:nowrap;
}

td {
 padding:12px 10px;
 border-bottom:1px solid #edf1f6;
}

tr:hover td {
 background:#f8fbff;
}

.roll {
 font-variant-numeric:tabular-nums;
 color:#1459c7;
 font-weight:700;
}

.tag {
 display:inline-block;
 background:#e9f7fb;
 color:#087e91;
 border-radius:20px;
 padding:4px 9px;
 font-size:11px;
 font-weight:700;
}

.cards {
 display:grid;
 grid-template-columns:repeat(3,1fr);
 gap:14px;
}

.card {
 border:1px solid var(--line);
 border-radius:15px;
 padding:18px;
 background:linear-gradient(145deg,#fff,#f8fbff);
}

.card .ico {
 font-size:26px;
}

.card h3 {
 margin:10px 0 6px;
}

.card p {
 color:var(--muted);
 font-size:13px;
 line-height:1.5;
 margin:0 0 14px;
}

.notice {
 border-left:4px solid #1b70d2;
 background:#f2f7ff;
 padding:14px 16px;
 border-radius:8px;
 margin:10px 0;
}

.notice b {
 display:block;
 margin-bottom:5px;
}

.hidden {
 display:none!important;
}

.empty {
 text-align:center;
 color:var(--muted);
 padding:25px;
}

footer {
 text-align:center;
 padding:25px;
 color:#718198;
 font-size:13px;
}

footer b {
 color:#1459c7;
}

/* ANIMATED NOTICE BOARD */

.notice-board {
 position:relative;
 overflow:hidden;
 border:1px solid #d9e8fb;
 border-radius:18px;
 padding:22px;
 margin:16px 0;
 background:linear-gradient(125deg,#071a36,#1459c7 58%,#0ba9bd);
 color:white;
 box-shadow:0 14px 35px #1459c726;
}

.notice-board:before,
.notice-board:after {
 content:"";
 position:absolute;
 border:1px solid #ffffff25;
 border-radius:50%;
 width:210px;
 height:210px;
 right:-55px;
 top:-105px;
 animation:orbit 9s linear infinite;
}

.notice-board:after {
 width:280px;
 height:280px;
 right:-90px;
 top:-140px;
 animation-duration:14s;
}

.notice-head {
 display:flex;
 align-items:center;
 gap:12px;
 position:relative;
 z-index:1;
}

.notice-bell {
 font-size:28px;
 animation:ring 1.8s ease-in-out infinite;
 transform-origin:top center;
}

.notice-board h3 {
 font-size:20px;
 margin:0;
 letter-spacing:.4px;
}

.notice-intro {
 color:#d8eaff;
 margin:7px 0 18px;
 position:relative;
 z-index:1;
}

.notice-item {
 position:relative;
 z-index:1;
 display:flex;
 align-items:center;
 gap:14px;
 background:#ffffff14;
 border:1px solid #ffffff32;
 border-radius:13px;
 padding:15px;
 margin-top:11px;
 backdrop-filter:blur(5px);
 animation:rise .65s both;
}

.notice-date {
 min-width:76px;
 text-align:center;
 background:white;
 color:#1459c7;
 border-radius:11px;
 padding:9px 7px;
 font-weight:900;
 font-size:15px;
}

.notice-date small {
 display:block;
 font-size:10px;
 letter-spacing:1px;
}

.notice-copy b {
 display:block;
 font-size:15px;
 margin-bottom:4px;
}

.notice-copy span {
 font-size:13px;
 color:#e0edff;
 line-height:1.45;
}

.notice-status {
 display:inline-block;
 margin-top:13px;
 background:#c7f9e7;
 color:#086044;
 padding:6px 11px;
 border-radius:30px;
 font-size:11px;
 font-weight:900;
 letter-spacing:.7px;
 position:relative;
 z-index:1;
}

@keyframes ring {
 0%,100% {transform:rotate(0)}
 10%,30%,50% {transform:rotate(13deg)}
 20%,40%,60% {transform:rotate(-13deg)}
 70% {transform:rotate(0)}
}

@keyframes rise {
 from {opacity:0;transform:translateY(18px)}
 to {opacity:1;transform:translateY(0)}
}

@keyframes orbit {
 to {transform:rotate(360deg)}
}

@media(max-width:760px) {
 .stats {grid-template-columns:repeat(2,1fr)}
 .cards {grid-template-columns:1fr 1fr}
 .hero {padding:20px}
 .hero .bolt {font-size:42px}
 .tablewrap {overflow-x:auto}
 table {min-width:720px}
}

@media(max-width:480px) {
 main {padding:0 12px 35px}
 .cards {grid-template-columns:1fr}
 .stats {gap:9px}
 .stat {padding:14px}
 .stat strong {font-size:23px}
 .panel {padding:15px}
 .brand p {letter-spacing:1px;font-size:10px}
 nav button {padding:9px 11px;font-size:12px}
}

@media(prefers-reduced-motion:reduce) {
 .notice-board * {animation:none!important}
}
</style>
</head>

<body>

<header>
 <div class="top">
  <div class="logo">⚡</div>
  <div class="brand">
   <h1>MUIT EE STUDENT HUB</h1>
   <p>MAHARISHI UNIVERSITY · DIPLOMA ELECTRICAL ENGINEERING</p>
  </div>
 </div>

 <nav>
  <button class="active" data-page="home">⌂ Home</button>
  <button data-page="students">♙ Students</button>
  <button data-page="study">▤ Study Material</button>
  <button data-page="notices">▣ Notices</button>
  <button data-page="contact">✉ Contact</button>

  <a class="nav-link"
  href="https://stdlogin.muituniversity.in/"
  target="_blank" rel="noopener">
  🔐 Official Student Login ↗
  </a>
 </nav>
</header>

<main>

<!-- HOME PAGE -->

<section id="home" class="page">

 <div class="hero">
  <div>
   <span class="tag">STUDENT COMMUNITY PORTAL</span>

   <h2>
    Power your learning.
    <span style="color:#1766c4">Build your future.</span>
   </h2>

   <p>
    One place for Diploma Electrical Engineering students —
    student directory, study resources, notices and academic updates.
   </p>
  </div>

  <div class="bolt">⚡</div>
 </div>

 <div class="stats">
  <div class="stat">
   <strong>52</strong>
   <span>Students in uploaded list</span>
  </div>

  <div class="stat">
   <strong>EE</strong>
   <span>Department</span>
  </div>

  <div class="stat">
   <strong>24×7</strong>
   <span>Learning access</span>
  </div>

  <div class="stat">
   <strong>2026–27</strong>
   <span>Academic session</span>
  </div>
 </div>

 <div class="panel">
  <h2>Explore Student Hub</h2>
  <p class="sub">Quick access to the main sections.</p>

  <div class="cards">

   <div class="card">
    <div class="ico">👨‍🎓</div>
    <h3>Student Directory</h3>
    <p>Find classmates by name or roll number.</p>
    <button class="btn" onclick="showPage('students')">
     View Students →
    </button>
   </div>

   <div class="card">
    <div class="ico">📚</div>
    <h3>Study Material</h3>
    <p>Organize notes, assignments and previous papers.</p>
    <button class="btn" onclick="showPage('study')">
     Explore →
    </button>
   </div>

   <div class="card">
    <div class="ico">📢</div>
    <h3>Notice Board</h3>
    <p>Keep important academic announcements together.</p>
    <button class="btn" onclick="showPage('notices')">
     View Notices →
    </button>
   </div>

  </div>
 </div>

 <div class="panel">
  <h2>Official MUIT Student Login</h2>
  <p class="sub">
   Open the university's official student login portal.
  </p>

  <a class="btn"
  href="https://stdlogin.muituniversity.in/"
  target="_blank" rel="noopener">
   Open Official Student Login ↗
  </a>
 </div>

 <div class="panel">
  <h2>Welcome to MUIT EE</h2>
  <p class="sub">
   A student-made information hub for the Diploma Electrical Engineering community.
  </p>

  <p style="line-height:1.7;color:#52647c">
   Use the navigation above to find classmates and access academic sections.
   Study files, timetable and official notices can be added when available.
  </p>
 </div>

</section>

<!-- STUDENT DIRECTORY -->

<section id="students" class="page hidden">

 <div class="panel">

  <h2>Student Directory</h2>

  <p class="sub">
   Search by student name, father name or roll number.
  </p>

  <div class="tools">

   <input
    id="search"
    type="search"
    placeholder="🔎 Search name / roll number..."
    oninput="renderStudents()"
   >

   <select id="sort" onchange="renderStudents()">
    <option value="serial">Sort: Serial number</option>
    <option value="name">Sort: Student name A–Z</option>
   </select>

   <button class="btn secondary"
   onclick="document.getElementById('search').value='';renderStudents()">
    Clear
   </button>

  </div>

  <div class="tablewrap">
   <table>
    <thead>
     <tr>
      <th>S.No.</th>
      <th>Roll Number</th>
      <th>Student Name</th>
      <th>Father's Name</th>
     </tr>
    </thead>

    <tbody id="studentRows"></tbody>
   </table>
  </div>

  <p class="sub" id="count" style="margin-top:12px"></p>

  <p class="sub">
   Where roll numbers were missing in the supplied list,
   they are displayed as Not provided.
  </p>

 </div>
</section>

<!-- STUDY MATERIAL -->

<section id="study" class="page hidden">

 <div class="panel">

  <h2>Study Material</h2>

  <p class="sub">
   The study material will be updated when 4th Semester classes start.
  </p>

  <div class="notice">
   <b>📚 Study Material Update</b>
   <span>
    The study material will be updated when 4th Semester classes start.
   </span>
  </div>

  <div class="cards">

   <div class="card">
    <div class="ico">⚡</div>
    <h3>Electrical Engineering</h3>
    <p>Basic electrical, circuit theory, machines and measurements.</p>
    <span class="tag">PDF links can be added</span>
   </div>

   <div class="card">
    <div class="ico">🧮</div>
    <h3>Engineering Mathematics</h3>
    <p>Formulas, solved examples and practice questions.</p>
    <span class="tag">PDF links can be added</span>
   </div>

   <div class="card">
    <div class="ico">🤖</div>
    <h3>Electronics & Robotics</h3>
    <p>Electronics fundamentals and robotics study resources.</p>
    <span class="tag">PDF links can be added</span>
   </div>

   <div class="card">
    <div class="ico">📝</div>
    <h3>Assignments</h3>
    <p>Unit-wise assignment PDFs and answer documents.</p>
    <span class="tag">Upload required</span>
   </div>

   <div class="card">
    <div class="ico">📄</div>
    <h3>Previous Year Papers</h3>
    <p>Past examination papers and sample papers.</p>
    <span class="tag">Upload required</span>
   </div>

   <div class="card">
    <div class="ico">🗓️</div>
    <h3>Official Academic Calendar 2026–27</h3>
    <p>View the MUIT academic calendar for session 2026–2027.</p>

    <a class="btn"
    href="ACADEMIC%20CALENDER%20MUIT%202026-2027.pdf"
    target="_blank" rel="noopener">
     Open Academic Calendar ↗
    </a>

    <a class="btn secondary"
    href="ACADEMIC%20CALENDER%20MUIT%202026-2027.pdf"
    download>
     Download PDF ↓
    </a>
   </div>

   <div class="card">
    <div class="ico">📅</div>
    <h3>Timetable & Syllabus</h3>
    <p>Class schedule, exam dates and official syllabus.</p>
    <span class="tag">Official details required</span>
   </div>

  </div>
 </div>
</section>

<!-- NOTICE BOARD -->

<section id="notices" class="page hidden">

 <div class="panel">

  <h2>Notice Board</h2>
  <p class="sub">
   Important semester updates and academic announcements.
  </p>

  <div class="notice-board">

   <div class="notice-head">
    <div class="notice-bell">🔔</div>

    <div>
     <h3>IMPORTANT ACADEMIC ANNOUNCEMENT</h3>

     <span style="font-size:11px;color:#c8e4ff;letter-spacing:1.5px">
      MUIT · DIPLOMA ELECTRICAL ENGINEERING
     </span>
    </div>
   </div>

   <p class="notice-intro">
    Please take note of the following semester updates.
   </p>

   <div class="notice-item">
    <div class="notice-date">
     28
     <small>DEC 2026</small>
    </div>

    <div class="notice-copy">
     <b>3rd Semester Result Declaration</b>
     <span>
      The 3rd Semester result will be declared on 28-12-2026.
     </span>
    </div>
   </div>

   <div class="notice-item">
    <div class="notice-date">
     11
     <small>JAN 2027</small>
    </div>

    <div class="notice-copy">
     <b>4th Semester Classes Begin</b>
     <span>
      Classes for the 4th Semester will start on 11-01-2027.
     </span>
    </div>
   </div>

   <div class="notice-item">
    <div class="notice-date">
     DONE
     <small>3RD SEM</small>
    </div>

    <div class="notice-copy">
     <b>3rd Semester Completed</b>
     <span>
      The 3rd Semester has come to an end.
      Best wishes to all students for their results and next semester.
     </span>
    </div>
   </div>

   <span class="notice-status">
    ⚡ PLEASE STAY UPDATED
   </span>

  </div>

  <div class="notice" style="border-left-color:#0aa6bd">

   <b>📎 Official MUIT Academic Calendar 2026–2027</b>

   <span>
    Read the university's complete 2-page academic calendar.
   </span>

   <br>

   <a href="ACADEMIC%20CALENDER%20MUIT%202026-2027.pdf"
   target="_blank" rel="noopener">
    Open PDF
   </a>

   ·

   <a href="ACADEMIC%20CALENDER%20MUIT%202026-2027.pdf"
   download>
    Download PDF
   </a>

  </div>

  <p class="sub">
   Please verify result and class updates with the department's official announcements.
  </p>

 </div>
</section>

<!-- CONTACT -->

<section id="contact" class="page hidden">

 <div class="panel">

  <h2>Contact & Help</h2>
  <p class="sub">Student portal support information.</p>

  <div class="cards">

   <div class="card">
    <div class="ico">🏫</div>
    <h3>Department</h3>
    <p>
     Diploma Electrical Engineering<br>
     Maharishi University
    </p>
   </div>

   <div class="card">
    <div class="ico">🛠️</div>
    <h3>Portal Developer</h3>
    <p>Designed for the MUIT EE student community.</p>
   </div>

   <div class="card">
    <div class="ico">👨‍💻</div>
    <h3>Portal Developer</h3>
    <p>
     <b>Arpit Pandey</b><br>
     Diploma Electrical Engineering (EE)
    </p>
   </div>

  </div>
 </div>
</section>

</main>

<footer>
 ⚡ MUIT EE STUDENT HUB · Built for students · <b>By Arpit</b>
 <br>
 <span>Unofficial student portal — not an official university website.</span>
</footer>

<script>

// ALL 52 STUDENTS

const students = [

[1,"2501011104001","ABHAY KUMAR GAUTAM","RAMNARAYAN PRASAD"],
[2,"","ABHISHEK KUMAR","ASHISH KUMAR"],
[3,"2501011104004","ABRAR ANSARI","ISHRAFIL ANSARI"],
[4,"2501011104005","ADARSH YADAV","RAMESH PRASAD YADAV"],
[5,"","ALOK GUPTA","AJAY GUPTA"],
[6,"","AMAN KUMAR","TARKESHWAR PANDIT"],
[7,"","AMAN SAH","SARWAN SAH"],
[8,"2501011104008","AMIT SINGH","PRADUMAN NARAYAN SINGH"],
[9,"2501011104011","ANKIT RAO","NANDKISHOR RAO"],
[10,"","ANKUSH PRASAD","RAMAGYA PRASAD"],
[11,"","ANSHU SHARMA","DINESH SHARMA"],
[12,"2501011104012","ANURAG KUSHWAHA","KRISHNMOHAN KUSHWAHA"],
[13,"","ARPIT PANDEY","DEVENDRA KUMAR PANDEY"],
[14,"","ARVIND YADAV","GULAB YADAV"],
[15,"2501011104016","ASHU MAURYA","RAJ KUMAR MAURYA"],
[16,"2501011104017","BAJARANG KUMAR GOND","SURENDRA KUMAR GOND"],
[17,"","BRIJESH","PACHCHA"],
[18,"","DHAIRYA RAJPUT","SANTOSH KUMAR"],
[19,"2501011104019","DHEERAJ KUMAR SHARMA","DHARMENDRA SHARMA"],
[20,"","DIPU KUMAR","RAMESH KUMAR GUPTA"],
[21,"","IBADAT ALI","NASIM ALI"],
[22,"2501011104021","JUBED ALI","JAHIR ALI"],
[23,"","KRISHNA JAISWAL","ANIL JAISWAL"],
[24,"","KRISHNA SHARMA","GIRDHARI LAL SHARMA"],
[25,"2501011104023","MAHTAB ANSARI","JAMALUDDIN ANSARI"],
[26,"2501011104063","MOHAMMAD AFZAL","MOHAMMAD SHAMEEM"],
[27,"2501011104028","NAFIS AHMAD","NAKI AHMAD"],
[28,"2501011104029","NITIN SINGH","SURYA KESH SINGH"],
[29,"2501011104062","OJASHVI","SUNI KUMAR YADAV"],
[30,"","OM GURU TIWARI","BHUVNESHWAR TIWARI"],
[31,"2501011104031","PARSHURAM","RAM SAWARE"],
[32,"","PIYUSH KUMAR","ANIL KUMAR RANJAN"],
[33,"","PRATEEK KASHYAP","ARVIND KUMAR KASHYAP"],
[34,"","PRINCE KUMAR PATEL","LALBAHADUR PATEL"],
[35,"2501011104040","RISHU KUMAR","BRUKISHOR"],
[36,"2501011104042","RIYAS AHAMAD","RIYAJ AHAMAD"],
[37,"","ROHIT KUMAR YADAV","MAHENDRA YADAV"],
[38,"2501011104074","SACHIN SINGH","BAUJEET BAHADUR SINGH"],
[39,"2501011104045","SANJEET KUMAR","MANOJ MISHRA"],
[40,"2501011104047","SATYAM ARYAVART","DHARMENDRA KUMAR"],
[41,"","SHADAB ALI","ASHRAF ALI"],
[42,"","SUDHEER PAL","GHANSHYAM PAL"],
[43,"","SUDHIR SINGH","RAKESH SINGH"],
[44,"2401011104021","SUHAIL ALI","MUSTAK ALI"],
[45,"","SURAJ KUMAR GOND","DINANATH GOND"],
[46,"2501011104052","SURAJ VERMA","SUSHIL KUMAR"],
[47,"2501011104053","UDAY PRATAP SINGH","ARVIND KUMAR SINGH"],
[48,"2501011104054","UTSAV SINGH","NARAYAN SINGH"],
[49,"2501011104055","VIKASH KUMAR SRIVASTAVA","SUNIL KUMAR SRIVASTAVA"],
[50,"2501011104056","VIRENDRA PAL","RAM PAL"],
[51,"2501011104058","VISHESH MISHRA","VINAY KUMAR"],
[52,"2501011104059","VIVEK KUSHWAHA","DHARMENDRA KUSHWAHA"]

];

// DISPLAY STUDENTS

function renderStudents(){

 const q = document.getElementById('search').value.toLowerCase().trim();

 const sort = document.getElementById('sort').value;

 let rows = students.filter(s =>
  s.join(' ').toLowerCase().includes(q)
 );

 if(sort === 'name'){
  rows.sort((a,b)=>a[2].localeCompare(b[2]));
 }

 document.getElementById('studentRows').innerHTML =
 rows.map(s => `
  <tr>
   <td>${s[0]}</td>
   <td class="roll">${s[1] || 'Not provided'}</td>
   <td><b>${s[2]}</b></td>
   <td>${s[3]}</td>
  </tr>
 `).join('') ||
 '<tr><td colspan="4" class="empty">No students found.</td></tr>';

 document.getElementById('count').textContent =
 `Showing ${rows.length} of ${students.length} students`;
}

// PAGE NAVIGATION

function showPage(id){

 document.querySelectorAll('.page').forEach(p => {
  p.classList.toggle('hidden',p.id !== id);
 });

 document.querySelectorAll('nav button').forEach(b => {
  b.classList.toggle('active',b.dataset.page === id);
 });

 window.scrollTo({
  top:0,
  behavior:'smooth'
 });
}

// NAVIGATION BUTTONS

document.querySelectorAll('nav button').forEach(b => {
 b.addEventListener('click',()=>showPage(b.dataset.page));
});

// INITIALIZE

renderStudents();

</script>

</body>
</html>

