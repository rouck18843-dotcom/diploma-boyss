

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Maharishi University | Electrical 3rd Sem</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: linear-gradient(135deg,#080d20,#151b39,#10152c);
    color: white;
    min-height: 100vh;
    overflow-x: hidden;
}

header {
    text-align: center;
    padding: 55px 15px 30px;
    animation: slide 1s ease;
}

.tag {
    color: #6ee7f9;
    border: 1px solid #6ee7f9;
    padding: 10px 20px;
    border-radius: 30px;
    display: inline-block;
}

h1 {
    font-size: 42px;
    margin: 20px 0;
}

h1 span {
    color: #6ee7f9;
    text-shadow: 0 0 20px #00e5ff;
}

.sub {
    color: #b8c1df;
    line-height: 1.8;
}

.container {
    width: 92%;
    max-width: 1100px;
    margin: auto;
}

.stats {
    display: grid;
    grid-template-columns: repeat(3,1fr);
    gap: 15px;
    margin: 25px 0;
}

.card {
    background: #ffffff12;
    border: 1px solid #ffffff25;
    padding: 20px;
    border-radius: 15px;
    text-align: center;
    animation: glow 3s infinite alternate;
}

.card h2 {
    color: #6ee7f9;
    font-size: 28px;
}

.search {
    width: 100%;
    padding: 16px;
    margin: 20px 0;
    border-radius: 12px;
    border: 1px solid #6ee7f9;
    background: #111a35;
    color: white;
    font-size: 16px;
    outline: none;
}

.table-box {
    overflow-x: auto;
    background: #ffffff0d;
    border: 1px solid #ffffff25;
    border-radius: 15px;
}

table {
    width: 100%;
    border-collapse: collapse;
    min-width: 650px;
}

th {
    background: #087e9c;
    color: white;
    padding: 16px;
}

td {
    padding: 14px;
    border-bottom: 1px solid #ffffff20;
    font-size: 14px;
}

tr:hover {
    background: #00d9ff20;
}

.name {
    font-weight: bold;
    color: #ffffff;
}

.roll {
    color: #6ee7f9;
    font-weight: bold;
}

footer {
    text-align: center;
    padding: 35px 10px;
    color: #b8c1df;
}

footer strong {
    color: #6ee7f9;
    letter-spacing: 3px;
}

@keyframes glow {
    from { box-shadow: 0 0 5px #00d9ff20; }
    to { box-shadow: 0 0 20px #00d9ff55; }
}

@keyframes slide {
    from {opacity: 0; transform: translateY(-30px);}
    to {opacity: 1; transform: translateY(0);}
}

@media(max-width:600px) {
    h1 {font-size: 30px;}
    .stats {gap: 7px;}
    .card {padding: 12px 5px;}
    .card h2 {font-size: 22px;}
}
</style>
</head>

<body>

<header>
    <div class="tag">MAHARISHI UNIVERSITY</div>

    <h1>
        DIPLOMA ELECTRICAL<br>
        <span>3RD SEMESTER</span>
    </h1>

    <p class="sub">
        Department of Electrical Engineering<br>
        Student Directory 2026-27
    </p>
</header>

<div class="container">

    <div class="stats">
        <div class="card">
            <h2>52</h2>
            <p>Total Students</p>
        </div>

        <div class="card">
            <h2>03</h2>
            <p>Semester</p>
        </div>

        <div class="card">
            <h2>EE</h2>
            <p>Department</p>
        </div>
    </div>

    <input
        type="text"
        id="search"
        class="search"
        placeholder="🔍 Search Name or Roll Number..."
        onkeyup="searchStudent()"
    >

    <div class="table-box">
        <table>
            <thead>
                <tr>
                    <th>S.No.</th>
                    <th>Roll Number</th>
                    <th>Student Name</th>
                    <th>Father's Name</th>
                </tr>
            </thead>

            <tbody id="studentList"></tbody>
        </table>
    </div>

</div>

<footer>
    Designed & Developed with ❤️<br><br>
    <strong>BY ARPIT</strong><br>
    MAHARISHI UNIVERSITY
</footer>

<script>

const students = [
["2501011104001","ABHAY KUMAR GAUTAM","RAMNARAYAN PRASAD"],
["—","ABHISHEK KUMAR","ASHISH KUMAR"],
["2501011104004","ABRAR ANSARI","ISHRAFIL ANSARI"],
["2501011104005","ADARSH YADAV","RAMESH PRASAD YADAV"],
["—","ALOK GUPTA","AJAY GUPTA"],
["—","AMAN KUMAR","TARKESHWAR PANDIT"],
["—","AMAN SAH","SARWAN SAH"],
["2501011104008","AMIT SINGH","PRADUMAN NARAYAN SINGH"],
["2501011104011","ANKIT RAO","NANDKISHOR RAO"],
["—","ANKUSH PRASAD","RAMAGYA PRASAD"],
["—","ANSHU SHARMA","DINESH SHARMA"],
["2501011104012","ANURAG KUSHWAHA","KRISHNMOHAN KUSHWAHA"],
["2501011104014","ARPIT PANDEY","DEVENDRA KUMAR PANDEY"],
["—","ARVIND YADAV","GULAB YADAV"],
["2501011104016","ASHU MAURYA","RAJ KUMAR MAURYA"],
["2501011104017","BAJARANG KUMAR GOND","SURENDRA KUMAR GOND"],
["—","BRIJESH","PACHCHA"],
["—","DHAIRYA RAJPUT","SANTOSH KUMAR"],
["2501011104019","DHEERAJ KUMAR SHARMA","DHARMENDRA SHARMA"],
["—","DIPU KUMAR","RAMESH KUMAR GUPTA"],
["—","IBADAT ALI","NASIM ALI"],
["2501011104021","JUBED ALI","JAHIR ALI"],
["—","KRISHNA JAISWAL","ANIL JAISWAL"],
["—","KRISHNA SHARMA","GIRDHARI LAL SHARMA"],
["2501011104023","MAHTAB ANSARI","JAMALUDDIN ANSARI"],
["2501011104063","MOHAMMAD AFZAL","MOHAMMAD SHAMEEM"],
["—","NAFIS AHMAD","NAKI AHMAD"],
["2501011104029","NITIN SINGH","SURYA KESH SINGH"],
["2501011104062","OJASHVI","SUNI KUMAR YADAV"],
["—","OM GURU TIWARI","BHUVNESHWAR TIWARI"],
["2501011104031","PARSHURAM","RAM SAWARE"],
["—","PIYUSH KUMAR","ANIL KUMAR RANJAN"],
["—","PRATEEK KASHYAP","ARVIND KUMAR KASHYAP"],
["—","PRINCE KUMAR PATEL","LALBAHADUR PATEL"],
["2501011104040","RISHU KUMAR","BRIJKISHOR"],
["2501011104042","RIYAS AHMAD","RIYAJ AHMAD"],
["—","ROHIT KUMAR YADAV","MAHENDRA YADAV"],
["2501011104074","SACHIN SINGH","BAJEET BAHADUR SINGH"],
["2501011104045","SANJEET KUMAR","MANOJ MISHRA"],
["2501011104047","SATYAM ARYAVART","DHARMENDRA KUMAR"],
["—","SHADAB ALI","ASHRAF ALI"],
["—","SUDHEER PAL","GHANSHYAM PAL"],
["—","SUDHIR SINGH","RAKESH SINGH"],
["2401011104021","SUHAIL ALI","MUSTAK ALI"],
["—","SURAJ KUMAR GOND","DINANATH GOND"],
["2501011104052","SURAJ VERMA","SUSHIL KUMAR"],
["2501011104053","UDAY PRATAP SINGH","ARVIND KUMAR SINGH"],
["2501011104054","UTSAV SINGH","NARAYAN SINGH"],
["2501011104055","VIKASH KUMAR SRIVASTAVA","SUNIL KUMAR SRIVASTAVA"],
["2501011104056","VIRENDRA PAL","RAM PAL"],
["2501011104058","VISHESH MISHRA","VINAY KUMAR"],
["2501011104059","VIVEK KUSHWAHA","DHARMENDRA KUSHWAHA"]
];

function displayStudents(data) {
    let output = "";

    data.forEach((student, index) => {
        output += `
        <tr>
            <td>${students.indexOf(student) + 1}</td>
            <td class="roll">${student[0]}</td>
            <td class="name">${student[1]}</td>
            <td>${student[2]}</td>
        </tr>`;
    });

    document.getElementById("studentList").innerHTML = output;
}

function searchStudent() {
    let value = document.getElementById("search")
        .value.toLowerCase();

    let filtered = students.filter(student =>
        student.join(" ").toLowerCase().includes(value)
    );

    displayStudents(filtered);
}

displayStudents(students);

</script>

</body>
</html>
