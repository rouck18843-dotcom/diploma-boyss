
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>ARPIT | Website Maintenance</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    min-height: 100vh;
    background: #050816;
    font-family: 'Segoe UI', Arial, sans-serif;
    color: white;
    display: flex;
    align-items: center;
    justify-content: center;
    overflow-x: hidden;
    overflow-y: auto;
    padding: 25px 12px;
}

.glow {
    position: fixed;
    width: 400px;
    height: 400px;
    border-radius: 50%;
    filter: blur(130px);
    opacity: .35;
    pointer-events: none;
}

.glow.one {
    background: #6d28d9;
    top: -180px;
    left: -100px;
}

.glow.two {
    background: #0284c7;
    bottom: -180px;
    right: -100px;
}

#particles {
    position: fixed;
    inset: 0;
    overflow: hidden;
    pointer-events: none;
}

.particle {
    position: absolute;
    bottom: -10px;
    width: 3px;
    height: 3px;
    background: #00d9ff;
    border-radius: 50%;
    box-shadow: 0 0 12px #00d9ff;
    animation: floatUp linear infinite;
}

@keyframes floatUp {
    from {
        transform: translateY(0);
        opacity: 0;
    }
    20% { opacity: 1; }
    to {
        transform: translateY(-110vh);
        opacity: 0;
    }
}

.card {
    position: relative;
    z-index: 2;
    width: 100%;
    max-width: 680px;
    padding: 40px 25px;
    text-align: center;
    border-radius: 28px;
    border: 1px solid rgba(255,255,255,.16);
    background: rgba(15,23,42,.78);
    backdrop-filter: blur(25px);
    box-shadow: 0 0 70px rgba(0,217,255,.10);
    animation: showCard 1.2s ease;
}

@keyframes showCard {
    from {
        opacity: 0;
        transform: translateY(60px) scale(.9);
    }
    to {
        opacity: 1;
        transform: translateY(0) scale(1);
    }
}

.logo {
    font-size: 32px;
    font-weight: 900;
    letter-spacing: 9px;
    color: #00d9ff;
    text-shadow: 0 0 25px #00d9ff;
}

.logo-line {
    width: 90px;
    height: 3px;
    margin: 15px auto 25px;
    background: linear-gradient(90deg,#00d9ff,#9b5cff);
    border-radius: 10px;
}

.gear {
    font-size: 82px;
    display: inline-block;
    filter: drop-shadow(0 0 22px #00d9ff);
    animation: rotateGear 8s linear infinite;
}

@keyframes rotateGear {
    to { transform: rotate(360deg); }
}

h1 {
    margin-top: 15px;
    font-size: clamp(28px,5vw,43px);
    background: linear-gradient(90deg,#fff,#67e8ff,#b58aff);
    background-clip: text;
    -webkit-background-clip: text;
    color: transparent;
}

.description {
    color: #b8c7dd;
    line-height: 1.8;
    font-size: 15px;
    margin-top: 12px;
}

.status {
    display: inline-block;
    margin: 23px 0;
    padding: 11px 20px;
    border: 1px solid #00d9ff;
    border-radius: 30px;
    color: #00d9ff;
    font-size: 12px;
    letter-spacing: 2px;
    animation: pulse 2s infinite alternate;
}

@keyframes pulse {
    from { box-shadow: 0 0 5px #00d9ff30; }
    to { box-shadow: 0 0 22px #00d9ff90; }
}

.heading {
    font-size: 13px;
    color: #9eb5d2;
    letter-spacing: 3px;
    margin-bottom: 17px;
}

.countdown {
    display: flex;
    justify-content: center;
    gap: 12px;
}

.time-box {
    width: 95px;
    padding: 18px 5px;
    background: rgba(255,255,255,.06);
    border: 1px solid rgba(0,217,255,.35);
    border-radius: 16px;
    box-shadow: 0 0 20px rgba(0,217,255,.08);
    transition: .3s;
}

.time-box:hover {
    transform: translateY(-6px);
    box-shadow: 0 0 25px #00d9ff60;
}

.time-box strong {
    display: block;
    color: #67e8ff;
    font-size: 30px;
    text-shadow: 0 0 15px #00d9ff;
}

.time-box small {
    font-size: 10px;
    letter-spacing: 2px;
    color: #aebbd0;
}

.date-info {
    margin-top: 28px;
    padding: 18px 10px;
    border-radius: 16px;
    background: rgba(255,255,255,.035);
    border: 1px solid rgba(255,255,255,.09);
}

.date-info p {
    font-size: 12px;
    color: #9eb5d2;
    letter-spacing: 2px;
    margin-bottom: 7px;
}

.date-info strong {
    color: #67e8ff;
    font-size: 15px;
}

.progress-label {
    margin-top: 24px;
    font-size: 11px;
    letter-spacing: 2px;
    color: #aebbd0;
}

.progress {
    height: 7px;
    margin-top: 12px;
    background: #263449;
    border-radius: 20px;
    overflow: hidden;
}

.progress span {
    display: block;
    width: 65%;
    height: 100%;
    border-radius: 20px;
    background: linear-gradient(90deg,#00d9ff,#9b5cff);
    animation: progressGlow 2s infinite alternate;
}

@keyframes progressGlow {
    from { box-shadow: 0 0 5px #00d9ff; }
    to { box-shadow: 0 0 20px #9b5cff; }
}

.footer {
    border-top: 1px solid rgba(255,255,255,.12);
    margin-top: 28px;
    padding-top: 20px;
    color: #9aabc2;
    font-size: 12px;
    line-height: 2;
}

.footer strong {
    color: #00d9ff;
    font-size: 18px;
    letter-spacing: 5px;
}

@media(max-width:450px) {
    .card {
        padding: 32px 12px;
    }

    .countdown {
        gap: 6px;
    }

    .time-box {
        width: 72px;
        padding: 14px 3px;
    }

    .time-box strong {
        font-size: 23px;
    }

    .time-box small {
        font-size: 8px;
    }

    .gear {
        font-size: 65px;
    }
}
</style>
</head>

<body>

<div class="glow one"></div>
<div class="glow two"></div>

<div id="particles"></div>

<div class="card">

    <div class="logo">ARPIT</div>
    <div class="logo-line"></div>

    <div class="gear">⚙️</div>

    <h1>We'll Be Back Soon!</h1>

    <p class="description">
        Our website is currently undergoing
        scheduled maintenance.<br>
        We are upgrading our system to bring
        you a better and faster experience.
    </p>

    <div class="status">
        ● WEBSITE UNDER MAINTENANCE
    </div>

    <div class="heading">
        WEBSITE REOPENS IN
    </div>

    <div class="countdown" id="countdown">

        <div class="time-box">
            <strong>07</strong>
            <small>DAYS</small>
        </div>

        <div class="time-box">
            <strong id="hours">00</strong>
            <small>HOURS</small>
        </div>

        <div class="time-box">
            <strong id="minutes">00</strong>
            <small>MINUTES</small>
        </div>

        <div class="time-box">
            <strong id="seconds">00</strong>
            <small>SECONDS</small>
        </div>

    </div>

    <div class="date-info">

        <p>MAINTENANCE PERIOD</p>

        <strong>
            30 DECEMBER 2026 – 7 JANUARY 2027
        </strong>

        <br><br>

        <p>OFFICIAL REOPENING TIME</p>

        <strong>
            07 JANUARY 2027 | 08:00 PM IST
        </strong>

    </div>

    <div class="progress-label">
        SYSTEM UPGRADE IN PROGRESS
    </div>

    <div class="progress">
        <span></span>
    </div>

    <div class="footer">

        THANK YOU FOR YOUR PATIENCE ❤️

        <br>

        WE WILL MEET YOU AGAIN SOON!

        <br><br>

        DESIGNED & DEVELOPED BY

        <br>

        <strong>♥ ARPIT ♥</strong>

    </div>

</div>

<script>

// Floating particles animation
const particleArea = document.getElementById("particles");

for(let i = 0; i < 65; i++) {

    const particle = document.createElement("div");

    particle.className = "particle";

    particle.style.left = Math.random() * 100 + "%";

    particle.style.animationDuration =
        (5 + Math.random() * 9) + "s";

    particle.style.animationDelay =
        Math.random() * 10 + "s";

    particleArea.appendChild(particle);
}


// Reopening date: 7 January 2027, 8 PM IST
const targetDate =
    new Date("2027-01-07T20:00:00+05:30").getTime();


function updateTimer() {

    const now = Date.now();
    const difference = targetDate - now;

    if(difference <= 0) {

        document.getElementById("countdown").innerHTML =
        "<h2 style='color:#67e8ff'>🎉 WE ARE BACK ONLINE!</h2>";

        document.querySelector(".status").innerText =
        "● MAINTENANCE COMPLETED";

        return;
    }

    const hours = Math.floor(
        (difference / (1000 * 60 * 60)) % 24
    );

    const minutes = Math.floor(
        (difference / (1000 * 60)) % 60
    );

    const seconds = Math.floor(
        (difference / 1000) % 60
    );

    document.getElementById("hours").innerText =
        String(hours).padStart(2,"0");

    document.getElementById("minutes").innerText =
        String(minutes).padStart(2,"0");

    document.getElementById("seconds").innerText =
        String(seconds).padStart(2,"0");
}

updateTimer();
setInterval(updateTimer,1000);

</script>

</body>
</html>

