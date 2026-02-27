<!DOCTYPE html>
<html>
<head>
    <title>Blood Donor Finder</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            background: #f4f4f4;
            transition: 0.3s;
        }
        header {
            background: crimson;
            color: white;
            padding: 15px;
            text-align: center;
        }
        nav {
            background: #333;
            padding: 10px;
            text-align: center;
        }
        nav button {
            padding: 8px 15px;
            margin: 5px;
            border: none;
            cursor: pointer;
        }
        section {
            padding: 20px;
            display: none;
        }
        input, select {
            padding: 8px;
            margin: 5px;
            width: 90%;
        }
        button.action {
            background: crimson;
            color: white;
            padding: 10px;
            border: none;
            cursor: pointer;
        }
        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 10px;
        }
        th, td {
            border: 1px solid #ccc;
            padding: 8px;
        }
        .dark {
            background: #222;
            color: white;
        }
        .dark header {
            background: black;
        }
    </style>
</head>
<body>

<header>
    <h1>Blood Donor Finding Application</h1>
</header>

<nav>
    <button onclick="showSection('register')">Register</button>
    <button onclick="showSection('search')">Find Donor</button>
    <button onclick="showSection('admin')">Admin</button>
    <button onclick="toggleMode()">Dark/Light</button>
</nav>

<!-- Registration -->
<section id="register">
    <h2>Donor Registration</h2>
    <input type="text" id="name" placeholder="Full Name">
    <input type="number" id="age" placeholder="Age">
    <select id="blood">
        <option value="">Select Blood Group</option>
        <option>A+</option><option>A-</option>
        <option>B+</option><option>B-</option>
        <option>O+</option><option>O-</option>
        <option>AB+</option><option>AB-</option>
    </select>
    <input type="text" id="location" placeholder="Location">
    <input type="date" id="lastDonation">
    <button class="action" onclick="registerDonor()">Register</button>
    <p id="regMsg"></p>
</section>

<!-- Search -->
<section id="search">
    <h2>Find Donor</h2>
    <select id="searchBlood">
        <option value="">Select Blood Group</option>
        <option>A+</option><option>A-</option>
        <option>B+</option><option>B-</option>
        <option>O+</option><option>O-</option>
        <option>AB+</option><option>AB-</option>
    </select>
    <input type="text" id="searchLocation" placeholder="Enter Location">
    <button class="action" onclick="searchDonor()">Search</button>
    <button class="action" onclick="emergencyAlert()">Emergency Request</button>
    <div id="results"></div>
</section>

<!-- Admin -->
<section id="admin">
    <h2>Admin Dashboard</h2>
    <p>Total Donors: <span id="totalDonors">0</span></p>
    <canvas id="chart" width="300" height="200"></canvas>
</section>

<script>
let donors = [];

function showSection(id) {
    document.querySelectorAll("section").forEach(sec => sec.style.display = "none");
    document.getElementById(id).style.display = "block";
}

function registerDonor() {
    let name = document.getElementById("name").value;
    let age = document.getElementById("age").value;
    let blood = document.getElementById("blood").value;
    let location = document.getElementById("location").value;
    let lastDonation = document.getElementById("lastDonation").value;

    if (age < 18 || age > 60) {
        document.getElementById("regMsg").innerText = "Not eligible to donate.";
        return;
    }

    donors.push({name, age, blood, location, lastDonation});
    document.getElementById("regMsg").innerText = "Registered Successfully!";
    document.getElementById("totalDonors").innerText = donors.length;
    drawChart();
}

function searchDonor() {
    let blood = document.getElementById("searchBlood").value;
    let location = document.getElementById("searchLocation").value.toLowerCase();
    let resultHTML = "<h3>Matching Donors:</h3>";

    let filtered = donors.filter(d =>
        d.blood === blood &&
        d.location.toLowerCase().includes(location)
    );

    if (filtered.length === 0) {
        resultHTML += "No donors found.";
    } else {
        resultHTML += "<table><tr><th>Name</th><th>Blood</th><th>Location</th></tr>";
        filtered.forEach(d => {
            resultHTML += `<tr><td>${d.name}</td><td>${d.blood}</td><td>${d.location}</td></tr>`;
        });
        resultHTML += "</table>";
    }

    document.getElementById("results").innerHTML = resultHTML;
}

function emergencyAlert() {
    alert("Emergency Alert Sent to Nearby Donors!");
}

function toggleMode() {
    document.body.classList.toggle("dark");
}

function drawChart() {
    let canvas = document.getElementById("chart");
    let ctx = canvas.getContext("2d");
    ctx.clearRect(0,0,300,200);

    let bloodCounts = {};
    donors.forEach(d => {
        bloodCounts[d.blood] = (bloodCounts[d.blood] || 0) + 1;
    });

    let x = 20;
    for (let group in bloodCounts) {
        let height = bloodCounts[group] * 20;
        ctx.fillRect(x, 180-height, 30, height);
        ctx.fillText(group, x, 195);
        x += 50;
    }
}

showSection('register');
</script>

</body>
</html>
