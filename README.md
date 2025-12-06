# sevgili-carki-1<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8" />
<title>Sevgili Aktivite Çarkı</title>
<style>
body {
    font-family: Arial, sans-serif;
    text-align: center;
    background: #fdecd4;
    padding-top: 40px;
}
#wheel {
    width: 320px;
    height: 320px;
    border-radius: 50%;
    border: 8px solid black;
    margin: auto;
    position: relative;
    transition: transform 5s cubic-bezier(.17,.67,.83,.67);
}
#pointer {
    width: 0; height: 0;
    border-left: 25px solid transparent;
    border-right: 25px solid transparent;
    border-bottom: 40px solid red;
    margin: auto;
    margin-bottom: -20px;
}
.button {
    margin-top: 25px;
    padding: 15px 30px;
    font-size: 20px;
    background: #ff5e5e;
    color: #fff;
    border: none;
    border-radius: 8px;
}
</style>
</head>

<body>

<h1>🎡 Sevgili Aktivite Çarkı</h1>

<div id="pointer"></div>
<canvas id="wheel" width="320" height="320"></canvas>

<button class="button" onclick="spin()">Çevir</button>

<h2 id="result"></h2>

<script>
const activities = [
"Moda sahilinde yürüyüş",
"Ortaköy kumpir + sahil",
"Galata fotoğraf turu",
"Boğaz turu",
"Cafe’de sıcak çikolata",
"Mini piknik",
"Pierre Loti manzara",
"Sinema + dondurma",
"Oyun salonu",
"Üsküdar gün batımı",
"Rahmi Koç Müzesi",
"Büyükada turu"
];

const wheel = document.getElementById("wheel");
const ctx = wheel.getContext("2d");
const sliceCount = activities.length;
const sliceAngle = 2 * Math.PI / sliceCount;

for (let i = 0; i < sliceCount; i++) {
    ctx.beginPath();
    ctx.moveTo(160, 160);
    ctx.arc(160, 160, 160, i * sliceAngle, (i + 1) * sliceAngle);
    ctx.fillStyle = `hsl(${i * 30}, 70%, 70%)`;
    ctx.fill();
    ctx.save();
    ctx.translate(160, 160);
    ctx.rotate(i * sliceAngle + sliceAngle / 2);
    ctx.textAlign = "right";
    ctx.fillStyle = "#000";
    ctx.font = "14px Arial";
    ctx.fillText(activities[i], 150, 5);
    ctx.restore();
}

let deg = 0;

function spin() {
    const extra = Math.floor(Math.random() * 360);
    deg = deg + 2000 + extra;
    wheel.style.transform = `rotate(${deg}deg)`;

    setTimeout(() => {
        const finalDeg = (deg % 360);
        const index = Math.floor((sliceCount - finalDeg / (360 / sliceCount)) % sliceCount);
        document.getElementById("result").innerHTML = "👉 " + activities[index];
    }, 5200);
}
</script>

</body>
</html>