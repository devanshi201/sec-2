<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>Greenfield College</title>
<style>
* { box-sizing: border-box; margin: 0; padding: 0; }
body { font-family: Arial, sans-serif; background: #f5f5f5; color: #1a1a1a; }
.hero { background: #eef3fa; border-bottom: 1px solid #dde3ef; padding: 2.5rem 2rem 2rem; text-align: center; }
.hero h1 { font-size: 28px; font-weight: 600; margin-bottom: 6px; }
.hero p { font-size: 15px; color: #555; max-width: 520px; margin: 0 auto 1.2rem; line-height: 1.6; }
.badge { display: inline-block; background: #E6F1FB; color: #0C447C; font-size: 12px; padding: 4px 12px; border-radius: 20px; margin: 0 4px 6px; }
nav { display: flex; justify-content: center; gap: 0; border-bottom: 1px solid #ddd; background: #fff; overflow-x: auto; }
.nav-btn { background: none; border: none; border-bottom: 2px solid transparent; padding: 14px 20px; font-size: 14px; cursor: pointer; color: #666; white-space: nowrap; transition: color 0.15s; }
.nav-btn.active { color: #185FA5; border-bottom-color: #185FA5; font-weight: 500; }
.nav-btn:hover:not(.active) { color: #111; }
.section { display: none; padding: 1.5rem 1.25rem; max-width: 800px; margin: 0 auto; }
.section.active { display: block; }
.cards { display: grid; grid-template-columns: repeat(auto-fit, minmax(160px, 1fr)); gap: 12px; margin-top: 1rem; }
.card { background: #fff; border: 1px solid #e0e0e0; border-radius: 12px; padding: 1rem 1.25rem; }
.card-icon { font-size: 22px; margin-bottom: 8px; }
.card h3 { font-size: 14px; font-weight: 500; margin-bottom: 4px; }
.card p { font-size: 13px; color: #666; line-height: 1.5; }
.stat-row { display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; margin: 1rem 0; }
.stat { background: #eef3fa; border-radius: 8px; padding: 14px 10px; text-align: center; }
.stat-num { font-size: 22px; font-weight: 600; }
.stat-lbl { font-size: 12px; color: #666; margin-top: 2px; }
.section-title { font-size: 16px; font-weight: 500; margin-bottom: 4px; }
.section-sub { font-size: 13px; color: #666; margin-bottom: 1rem; line-height: 1.5; }
.dept-row { display: flex; align-items: center; gap: 12px; padding: 12px 0; border-bottom: 1px solid #eee; }
.dept-dot { width: 10px; height: 10px; border-radius: 50%; flex-shrink: 0; }
.dept-info { flex: 1; }
.dept-name { font-size: 14px; font-weight: 500; }
.dept-desc { font-size: 12px; color: #888; margin-top: 2px; }
.dept-count { font-size: 12px; color: #888; }
.info-row { display: flex; gap: 12px; padding: 10px 0; border-bottom: 1px solid #eee; align-items: flex-start; }
.info-label { font-size: 13px; color: #888; min-width: 130px; flex-shrink: 0; }
.info-val { font-size: 13px; color: #1a1a1a; line-height: 1.5; }
.tag { display: inline-block; font-size: 11px; background: #f0f0f0; color: #666; border-radius: 4px; padding: 3px 8px; margin: 2px 2px 0 0; }
.apply-btn { display: block; width: 100%; margin-top: 1.5rem; padding: 13px; background: #185FA5; color: #fff; border: none; border-radius: 8px; font-size: 15px; font-weight: 500; cursor: pointer; }
.apply-btn:hover { background: #0C447C; }
.event-card { display: flex; gap: 14px; padding: 12px 0; border-bottom: 1px solid #eee; align-items: flex-start; }
.event-date { background: #E6F1FB; color: #0C447C; border-radius: 8px; padding: 6px 10px; text-align: center; min-width: 50px; }
.event-date .day { font-size: 18px; font-weight: 600; line-height: 1; }
.event-date .mon { font-size: 11px; }
.event-title { font-size: 14px; font-weight: 500; }
.event-detail { font-size: 12px; color: #888; margin-top: 3px; }
</style>
</head>
<body>

<div class="hero">
  <h1>Greenfield College</h1>
  <p>A premier institution committed to excellence in education, research, and community development since 1968.</p>
  <span class="badge">Accredited</span>
  <span class="badge">Research University</span>
  <span class="badge">NAAC A+</span>
</div>

<nav>
  <button class="nav-btn active" onclick="show('overview', this)">Overview</button>
  <button class="nav-btn" onclick="show('departments', this)">Departments</button>
  <button class="nav-btn" onclick="show('admissions', this)">Admissions</button>
  <button class="nav-btn" onclick="show('events', this)">Events</button>
  <button class="nav-btn" onclick="show('contact', this)">Contact</button>
</nav>

<div id="overview" class="section active">
  <div class="stat-row">
    <div class="stat"><div class="stat-num">12,400</div><div class="stat-lbl">Students</div></div>
    <div class="stat"><div class="stat-num">650</div><div class="stat-lbl">Faculty</div></div>
    <div class="stat"><div class="stat-num">48</div><div class="stat-lbl">Programs</div></div>
  </div>
  <p class="section-title">About us</p>
  <p class="section-sub">Greenfield College offers undergraduate, postgraduate, and doctoral programs across science, arts, commerce, and engineering. Our campus spans 120 acres with state-of-the-art labs, libraries, and sports facilities.</p>
  <div class="cards">
    <div class="card"><div class="card-icon">🔬</div><h3>Research</h3><p>25 active research centers with international collaborations.</p></div>
    <div class="card"><div class="card-icon">🏅</div><h3>Placements</h3><p>92% placement rate with 300+ recruiting companies.</p></div>
    <div class="card"><div class="card-icon">🌍</div><h3>Global ties</h3><p>Exchange programs with 40+ universities worldwide.</p></div>
  </div>
</div>

<div id="departments" class="section">
  <p class="section-title">Our departments</p>
  <p class="section-sub">Explore our diverse academic departments and their offerings.</p>
  <div class="dept-row"><div class="dept-dot" style="background:#378ADD"></div><div class="dept-info"><div class="dept-name">Computer Science & Engineering</div><div class="dept-desc">B.Tech, M.Tech, PhD — AI, systems, networks</div></div><div class="dept-count">1,840 students</div></div>
  <div class="dept-row"><div class="dept-dot" style="background:#1D9E75"></div><div class="dept-info"><div class="dept-name">Life Sciences & Biotechnology</div><div class="dept-desc">BSc, MSc, PhD — genetics, microbiology</div></div><div class="dept-count">980 students</div></div>
  <div class="dept-row"><div class="dept-dot" style="background:#D85A30"></div><div class="dept-info"><div class="dept-name">Business Administration</div><div class="dept-desc">BBA, MBA, Executive MBA</div></div><div class="dept-count">2,100 students</div></div>
  <div class="dept-row"><div class="dept-dot" style="background:#7F77DD"></div><div class="dept-info"><div class="dept-name">Arts & Humanities</div><div class="dept-desc">BA, MA — literature, history, philosophy</div></div><div class="dept-count">1,320 students</div></div>
  <div class="dept-row"><div class="dept-dot" style="background:#BA7517"></div><div class="dept-info"><div class="dept-name">Mechanical Engineering</div><div class="dept-desc">B.Tech, M.Tech — design, manufacturing, thermal</div></div><div class="dept-count">1,560 students</div></div>
  <div class="dept-row"><div class="dept-dot" style="background:#D4537E"></div><div class="dept-info"><div class="dept-name">Economics & Commerce</div><div class="dept-desc">BCom, MCom, MA Economics</div></div><div class="dept-count">1,200 students</div></div>
</div>

<div id="admissions" class="section">
  <p class="section-title">Admissions 2026–27</p>
  <p class="section-sub">Applications are now open for the upcoming academic year.</p>
  <div class="info-row"><span class="info-label">Application window</span><span class="info-val">March 1 – June 30, 2026</span></div>
  <div class="info-row"><span class="info-label">Entrance exam</span><span class="info-val">GCA 2026 / JEE / CAT / CUET</span></div>
  <div class="info-row"><span class="info-label">Eligibility</span><span class="info-val">Min. 60% in qualifying exam (55% for reserved categories)</span></div>
  <div class="info-row"><span class="info-label">Documents needed</span><span class="info-val">Mark sheets, ID proof, passport photo, migration certificate</span></div>
  <div class="info-row"><span class="info-label">Fee structure</span><span class="info-val">₹85,000 – ₹1,40,000 per year depending on program</span></div>
  <div class="info-row"><span class="info-label">Scholarships</span><span class="info-val"><span class="tag">Merit-based</span><span class="tag">Need-based</span><span class="tag">Sports quota</span><span class="tag">SC/ST/OBC</span></span></div>
  <button class="apply-btn">Apply now</button>
</div>

<div id="events" class="section">
  <p class="section-title">Upcoming events</p>
  <p class="section-sub">Stay connected with campus life and academic activities.</p>
  <div class="event-card"><div class="event-date"><div class="day">18</div><div class="mon">APR</div></div><div><div class="event-title">Annual Science Symposium</div><div class="event-detail">Main Auditorium · 9:00 AM – 5:00 PM · Open to all students</div></div></div>
  <div class="event-card"><div class="event-date"><div class="day">25</div><div class="mon">APR</div></div><div><div class="event-title">Campus Placement Drive — TCS & Infosys</div><div class="event-detail">Placement Cell · Final year students · Registration required</div></div></div>
  <div class="event-card"><div class="event-date"><div class="day">03</div><div class="mon">MAY</div></div><div><div class="event-title">Cultural Fest — Spectrum 2026</div><div class="event-detail">Campus Grounds · 3-day event · Music, dance, exhibitions</div></div></div>
  <div class="event-card"><div class="event-date"><div class="day">12</div><div class="mon">MAY</div></div><div><div class="event-title">Open Day for Prospective Students</div><div class="event-detail">All departments · Campus tour + faculty Q&A</div></div></div>
  <div class="event-card"><div class="event-date"><div class="day">20</div><div class="mon">MAY</div></div><div><div class="event-title">Inter-University Hackathon</div><div class="event-detail">CS Block Lab 4 · 24-hour event · Team registration open</div></div></div>
</div>

<div id="contact" class="section">
  <p class="section-title">Get in touch</p>
  <p class="section-sub">We're happy to answer your queries about admissions, academics, or campus life.</p>
  <div class="info-row"><span class="info-label">Address</span><span class="info-val">Greenfield College, University Road, Pune, Maharashtra – 411007</span></div>
  <div class="info-row"><span class="info-label">Phone</span><span class="info-val">+91 20 2550 1234</span></div>
  <div class="info-row"><span class="info-label">Admissions helpline</span><span class="info-val">+91 20 2550 5678 (Mon–Sat, 9 AM – 5 PM)</span></div>
  <div class="info-row"><span class="info-label">Email</span><span class="info-val">admissions@greenfieldcollege.edu.in</span></div>
  <div class="info-row"><span class="info-label">Office hours</span><span class="info-val">Monday – Saturday, 9:00 AM – 5:30 PM</span></div>
  <div class="cards" style="margin-top:1rem;">
    <div class="card"><h3>Admissions office</h3><p>Block A, Ground Floor, Main Campus</p></div>
    <div class="card"><h3>Student helpdesk</h3><p>Student Services Center, Block C</p></div>
  </div>
</div>

<script>
function show(id, btn) {
  document.querySelectorAll('.section').forEach(s => s.classList.remove('active'));
  document.querySelectorAll('.nav-btn').forEach(b => b.classList.remove('active'));
  document.getElementById(id).classList.add('active');
  btn.classList.add('active');
}
</script>

</body>
</html>
