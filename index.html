<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Parque de Diversiones Matemático</title>

<style>
    @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600&display=swap');

    body {
        font-family: 'Poppins', sans-serif;
        background: linear-gradient(135deg, #0b1f3a 0%, #1f5f9c 50%, #66c3ff 100%);
        margin: 0;
        padding: 0;
        display: flex;
        justify-content: center;
        align-items: center;
        height: 100vh;
        overflow: hidden;
        color: white;
    }

    /* Burbujas de luz Azul */
    body::before, body::after {
        content: "";
        position: absolute;
        width: 350px;
        height: 350px;
        border-radius: 50%;
        filter: blur(90px);
        animation: float 9s infinite ease-in-out alternate;
        z-index: -1;
    }
    body::before {
        background: rgba(102, 195, 255, 0.6);
        top: -80px;
        left: -80px;
    }
    body::after {
        background: rgba(31, 95, 156, 0.6);
        bottom: -80px;
        right: -80px;
    }

    @keyframes float {
        from { transform: translateY(0); }
        to { transform: translateY(30px); }
    }

    /* Tarjetas con efecto cristal */
    .card {
        background: rgba(255, 255, 255, 0.12);
        padding: 35px;
        border-radius: 25px;
        backdrop-filter: blur(12px);
        box-shadow: 0 10px 40px rgba(0,0,0,0.35);
        width: 400px;
        text-align: center;
        animation: fadeIn 0.6s ease;
        transition: 0.3s;
        color: #fff;
        border: 1px solid rgba(255, 255, 255, 0.15);
    }

    .card:hover {
        transform: translateY(-5px);
        box-shadow: 0 15px 60px rgba(0,0,0,0.45);
    }

    @keyframes fadeIn {
        from { opacity: 0; transform: translateY(20px); }
        to { opacity: 1; transform: translateY(0); }
    }

    input, select {
        width: 100%;
        padding: 12px;
        border: none;
        border-radius: 15px;
        margin-top: 8px;
        margin-bottom: 12px;
        font-size: 16px;
        outline: none;
        background: rgba(255,255,255,0.8);
        color: #000;
        transition: 0.2s;
        box-shadow: inset 0 0 10px rgba(0,0,0,0.15);
    }

    input:focus, select:focus {
        transform: scale(1.02);
        box-shadow: 0 0 15px rgba(102, 195, 255, 0.8);
    }

    button {
        width: 100%;
        padding: 13px;
        border: none;
        border-radius: 15px;
        margin-top: 10px;
        font-size: 18px;
        cursor: pointer;
        background: linear-gradient(135deg, #1f5f9c, #66c3ff);
        color: white;
        font-weight: 600;
        transition: 0.3s;
        box-shadow: 0 5px 25px rgba(102, 195, 255, 0.4);
    }

    button:hover {
        background: linear-gradient(135deg, #174d80, #4eadde);
        transform: scale(1.05);
    }

    h2, h3, h4 {
        color: #e8f3ff;
        font-weight: 600;
    }

    #question {
        font-size: 22px;
        font-weight: bold;
        color: #d8ecff;
        margin: 15px 0;
    }

    #feedback {
        font-size: 20px;
        font-weight: 600;
        margin-top: 12px;
    }

    .hidden { display: none; }
</style>
</head>
<body>

<!-- MENU -->
<div class="card" id="menu">
    <h2>🎡 Parque de Diversiones Matemático</h2>

    <label>Nombre del Jugador 1:</label>
    <input id="p1" type="text">

    <label>Modo de Juego:</label>
    <select id="mode">
        <option value="1">1 Jugador</option>
        <option value="2">2 Jugadores</option>
    </select>

    <div id="p2block" style="display:none;">
        <label>Nombre del Jugador 2:</label>
        <input id="p2" type="text">
    </div>

    <label>Nivel:</label>
    <select id="level">
        <option value="1">Fácil</option>
        <option value="2">Intermedio</option>
        <option value="3">Difícil</option>
    </select>

    <button onclick="startGame()">🎮 Iniciar Juego</button>
</div>

<!-- JUEGO -->
<div class="card hidden" id="game">
    <h2 id="attractionTitle">Atracción</h2>
    <h3 id="currentPlayer"></h3>
    <h4 id="scoreBoard">Puntuación: 0 - 0</h4>
    <h4 id="leaderBoard">Ganando: ---</h4>
    <h3 id="timer">⏳ Tiempo: 35</h3>

    <p id="question"></p>
    <input id="answer" type="number">
    <button onclick="checkAnswer()">Responder</button>

    <p id="feedback"></p>
</div>

<!-- RESULTADO -->
<div class="card hidden" id="result">
    <h2>🏆 Resultado Final</h2>
    <p id="finalMessage"></p>
    <button onclick="location.reload()">🔄 Reiniciar</button>
</div>

<script>
let players = [];
let level = 1;
let current = 0;
let scores = [0, 0];
let step = 0;
let correctAnswer = 0;

document.getElementById('mode').addEventListener('change', ()=>{
    let mode = Number(document.getElementById('mode').value);
    document.getElementById('p2block').style.display = mode === 2 ? 'block' : 'none';
});

function startGame() {
    let p1 = document.getElementById("p1").value.trim();
    let p2 = document.getElementById("p2").value.trim();
    let mode = Number(document.getElementById("mode").value);
    level = parseInt(document.getElementById("level").value) || 1;

    if (!p1) { alert("Ingresa el nombre del Jugador 1"); return; }
    if (mode === 2 && !p2) { alert("Ingresa el nombre del Jugador 2"); return; }

    players = [p1, mode === 2 ? p2 : "CPU"];
    scores = [0,0];
    step = 0;

    document.getElementById("menu").classList.add("hidden");
    document.getElementById("game").classList.remove("hidden");

    updateScoreBoard();
    nextAttraction();
}

function updateScoreBoard() {
    document.getElementById('scoreBoard').innerText = `Puntuación: ${scores[0]} - ${scores[1]}`;
    if (scores[0] > scores[1]) document.getElementById('leaderBoard').innerText = `Ganando: ${players[0]}`;
    else if (scores[1] > scores[0]) document.getElementById('leaderBoard').innerText = `Ganando: ${players[1]}`;
    else document.getElementById('leaderBoard').innerText = 'Ganando: Empate';
}

let timeLeft = 35;
let timerInterval;

function getTimeByLevel() {
    if (level === 1) return 35;
    if (level === 2) return 25;
    return 15;
}

function startTimer() {
    clearInterval(timerInterval);
    timeLeft = getTimeByLevel();
    document.getElementById('timer').innerText = `⏳ Tiempo: ${timeLeft}`;

    timerInterval = setInterval(() => {
        timeLeft--;
        if (timeLeft < 0) timeLeft = 0;
        document.getElementById('timer').innerText = `⏳ Tiempo: ${timeLeft}`;

        if (timeLeft <= 0) {
            clearInterval(timerInterval);
            document.getElementById('feedback').innerHTML = "⏰ Tiempo agotado";
            setTimeout(() => nextAttraction(), 1000);
        }
    }, 1000);
}

function nextAttraction() {
    clearInterval(timerInterval);

    step++;
    document.getElementById("feedback").innerHTML = "";
    document.getElementById("answer").value = "";

    if (step > 10) {
        endGame();
        return;
    }

    let a = randomNum();
    let b = randomNum();
    let title = "";

    current = step % 2 === 0 ? 1 : 0;
    document.getElementById("currentPlayer").innerText = `Turno de: ${players[current]}`;

    let attraction = step % 3;

    if (attraction === 1) {
        title = "🎢 Montaña Rusa: Suma Explosiva";
        correctAnswer = a + b;
        document.getElementById("question").innerHTML = `${a} + ${b} = ?`;
    }
    else if (attraction === 2) {
        title = "👻 Casa del Terror: Multiplicación";
        correctAnswer = a * b;
        document.getElementById("question").innerHTML = `${a} × ${b} = ?`;
    }
    else {
        title = "🎡 Rueda de la Fortuna: Resta Misteriosa";
        correctAnswer = a - b;
        document.getElementById("question").innerHTML = `${a} - ${b} = ?`;
    }

    document.getElementById("attractionTitle").innerText = title;
    startTimer();
}

function randomNum() {
    if (level === 1) return Math.floor(Math.random() * 10) + 1;
    if (level === 2) return Math.floor(Math.random() * 20) + 1;
    return Math.floor(Math.random() * 50) + 1;
}

function checkAnswer() {
    clearInterval(timerInterval);
    let ans = parseInt(document.getElementById("answer").value);
    if (isNaN(ans)) {
        alert("Ingresa un número válido.");
        return;
    }

    if (ans === correctAnswer) {
        scores[current]++;
        updateScoreBoard();
        document.getElementById("feedback").innerHTML = "✔ ¡Correcto!";
    } else {
        document.getElementById("feedback").innerHTML = `✘ Incorrecto. La respuesta era ${correctAnswer}.`;
    }

    setTimeout(() => nextAttraction(), 1200);
}

function endGame() {
    clearInterval(timerInterval);
    document.getElementById("game").classList.add("hidden");
    document.getElementById("result").classList.remove("hidden");

    let p1 = `${players[0]}: ${scores[0]} puntos`;
    let p2 = `${players[1]}: ${scores[1]} puntos`;

    let winner = "";

    if (scores[0] > scores[1]) winner = `🏆 Ganador: ${players[0]}`;
    else if (scores[1] > scores[0]) winner = `🏆 Ganador: ${players[1]}`;
    else winner = "🤝 ¡Empate!";

    document.getElementById("finalMessage").innerHTML = `${p1}<br>${p2}<br><br>${winner}`;
}
</script>

</body>
</html>
