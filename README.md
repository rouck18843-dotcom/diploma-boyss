
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Maintenance | By Arpit</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    background: linear-gradient(135deg, #090979, #020024, #00d4ff);
    font-family: Arial, sans-serif;
    color: white;
    text-align: center;
}

.container {
    padding: 45px 25px;
    width: 90%;
    max-width: 600px;
    background: rgba(255,255,255,0.10);
    border: 1px solid rgba(255,255,255,0.3);
    border-radius: 25px;
    backdrop-filter: blur(12px);
    box-shadow: 0 0 35px rgba(0,212,255,0.3);
}

.icon {
    font-size: 75px;
    animation: rotate 3s linear infinite;
}

h1 {
    font-size: 35px;
    color: #00e5ff;
    margin: 20px 0;
}

p {
    font-size: 17px;
    line-height: 1.7;
}

.loader {
    margin: 30px auto;
    width: 45px;
    height: 45px;
    border: 5px solid #ffffff44;
    border-top: 5px solid #00e5ff;
    border-radius: 50%;
    animation: spin 1s linear infinite;
}

h3 {
    color: #00e5ff;
    letter-spacing: 3px;
    margin-top: 25px;
}

@keyframes spin {
    100% { transform: rotate(360deg); }
}

@keyframes rotate {
    50% { transform: rotate(20deg); }
}

.footer {
    margin-top: 25px;
    font-size: 13px;
    color: #ddd;
}
</style>
</head>

<body>

<div class="container">

    <div class="icon">🚧</div>

    <h1>UNDER MAINTENANCE</h1>

    <p>
        Our Website is currently undergoing
        scheduled maintenance.
    </p>

    <p>
        We are working hard to make things
        better for you. Please visit again soon!
    </p>

    <div class="loader"></div>

    <h3>COMING SOON...</h3>

    <div class="footer">
        Designed & Developed with ❤️<br>
        <b>BY ARPIT</b> © 2026
    </div>

</div>

</body>
</html>

