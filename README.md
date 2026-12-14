
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Technical Issues</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    min-height: 100vh;
    background: #ffdf00;
    display: flex;
    justify-content: center;
    align-items: center;
    font-family: Arial, sans-serif;
    text-align: center;
}

.container {
    padding: 40px 20px;
    animation: fade 1.5s ease;
}

.icon {
    font-size: 90px;
    margin-bottom: 25px;
    animation: shake 2s infinite;
}

h1 {
    font-size: clamp(35px, 7vw, 65px);
    color: #222;
    font-weight: 900;
    letter-spacing: 2px;
}

p {
    margin-top: 18px;
    color: #333;
    font-size: 18px;
    font-weight: bold;
}

.line {
    width: 100px;
    height: 5px;
    background: #222;
    margin: 25px auto;
    border-radius: 10px;
}

@keyframes shake {
    0%, 100% {transform: rotate(0deg);}
    25% {transform: rotate(-12deg);}
    75% {transform: rotate(12deg);}
}

@keyframes fade {
    from {opacity: 0; transform: translateY(30px);}
    to {opacity: 1; transform: translateY(0);}
}
</style>
</head>

<body>

<div class="container">

    <div class="icon">⚠️</div>

    <h1>TECHNICAL ISSUES</h1>

    <div class="line"></div>

    <p>We are currently facing technical issues.</p>

</div>

</body>
</html>
