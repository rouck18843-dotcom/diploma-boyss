
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MUIT | Diploma Electrical Engineering</title>

<style>
*{margin:0;padding:0;box-sizing:border-box}

body{
font-family:'Segoe UI',Arial,sans-serif;
min-height:100vh;
color:white;
background:linear-gradient(135deg,#020817,#061c40,#073d67,#03152d);
display:flex;
align-items:center;
justify-content:center;
overflow:hidden;
padding:20px;
}

body:before,body:after{
content:"";
position:absolute;
width:350px;height:350px;
border-radius:50%;
background:#00d9ff;
filter:blur(130px);
opacity:.18;
animation:float 7s infinite alternate;
}
body:before{top:-100px;left:-100px}
body:after{bottom:-100px;right:-100px;animation-delay:2s}

.container{
position:relative;
width:100%;
max-width:780px;
padding:45px 30px;
text-align:center;
border:1px solid #42dfff55;
border-radius:25px;
background:rgba(255,255,255,.07);
backdrop-filter:blur(18px);
box-shadow:0 0 60px #00cfff20,0 25px 60px #0008;
animation:appear 1.2s ease;
}

.top{
font-size:13px;
letter-spacing:5px;
color:#71eaff;
font-weight:bold;
}

.logo{
width:105px;height:105px;
margin:25px auto;
border:2px solid #42eaff;
border-radius:50%;
display:flex;
align-items:center;
justify-content:center;
font-size:57px;
color:#fff;
background:linear-gradient(145deg,#063a67,#07182d);
box-shadow:0 0 20px #00d9ff, inset 0 0 20px #00d9ff55;
animation:glow 2s infinite alternate;
}

h1{
font-size:43px;
letter-spacing:4px;
color:white;
text-shadow:0 0 20px #00d9ff77;
}

h2{
font-size:23px;
color:#5beaff;
margin:12px 0 8px;
letter-spacing:1px;
}

.line{
width:100px;height:3px;
background:#42eaff;
margin:20px auto;
border-radius:10px;
box-shadow:0 0 15px #42eaff;
}

.subtitle{
color:#d5eaff;
font-size:15px;
line-height:1.8;
}

.status{
display:inline-block;
margin:25px 0;
padding:10px 24px;
border:1px solid #ffcb55;
border-radius:30px;
color:#ffd36a;
background:#ffcb5512;
font-size:13px;
letter-spacing:2px;
animation:pulse 2s infinite;
}

.datebox{
margin:10px auto 25px;
padding:20px;
max-width:420px;
background:#ffffff0b;
border:1px solid #ffffff25;
border-radius:15px;
}

.datebox h3{
font-size:26px;
color:#57eaff;
margin-bottom:8px;
}

.datebox p{
color:#fff;
font-size:15px;
}

.message{
font-size:15px;
color:#c7e5ff;
line-height:1.8;
}

.footer{
margin-top:35px;
padding-top:20px;
border-top:1px solid #ffffff20;
color:#9dc7e7;
font-size:13px;
letter-spacing:1px;
}

.footer b{color:#57eaff}

@keyframes glow{
from{box-shadow:0 0 15px #00d9ff}
to{box-shadow:0 0 40px #00d9ff,0 0 70px #008cff}
}
@keyframes pulse{
50%{box-shadow:0 0 20px #ffc84a55}
}
@keyframes appear{
from{opacity:0;transform:translateY(40px) scale(.95)}
to{opacity:1;transform:translateY(0) scale(1)}
}
@keyframes float{
to{transform:translate(80px,60px) scale(1.2)}
}

@media(max-width:500px){
h1{font-size:32px}
h2{font-size:18px}
.container{padding:35px 18px}
.logo{width:85px;height:85px;font-size:45px}
.datebox h3{font-size:22px}
}
</style>
</head>

<body>

<div class="container">

<div class="top">MAHARISHI UNIVERSITY</div>

<div class="logo">⚡</div>

<h1>MUIT</h1>

<h2>DIPLOMA ELECTRICAL ENGINEERING</h2>

<div class="line"></div>

<p class="subtitle">
OFFICIAL STUDENT PORTAL<br>
Department of Electrical Engineering
</p>

<div class="status">● WEBSITE UNDER MAINTENANCE</div>

<div class="datebox">
<h3>08 JANUARY 2027</h3>
<p>Website Reopening Time</p>
<h3 style="margin-top:8px">08:00 PM</h3>
</div>

<div class="message">
We are upgrading our student portal to deliver a better<br>
and more powerful digital experience.<br>
<br>
Thank you for your patience and support!
</div>

<div class="footer">
POWERING THE FUTURE WITH TECHNOLOGY ⚡<br><br>
DESIGNED & DEVELOPED BY <b>ARPIT</b>
</div>

</div>
</body>
</html>

