
saudavel-app/
├── index.html
├── style.css
└── app.js


1️⃣ index.html (atualizado)

<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8"/>
    <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
    <title>HealthTrack v2</title>
    <link rel="stylesheet" href="style.css"/>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
</head>
<body>
    <div class="container">
        <h1>HealthTrack v2</h1>

        <label>Peso atual (kg):</label>
        <input type="number" id="peso" step="0.1" placeholder="Ex: 70.5">
        <button onclick="registrarPeso()">Registrar Semanal</button>

        <canvas id="grafico" width="400" height="200"></canvas>

        <button onclick="ativarNotificacoes()">Ativar Notificações</button>
        <div id="status"></div>
    </div>

    <script src="app.js"></script>
</body>
</html>


2️⃣ style.css (adicione apenas)

canvas {
    margin: 20px 0;
    max-width: 100%;
}


3️⃣ app.js (completo)

// ---------- VARIÁVEIS ----------
let chart;

// ---------- REGISTRO DE PESO ----------
function registrarPeso() {
    const peso = parseFloat(document.getElementById("peso").value);
    if (!peso || peso <= 0) return alert("Peso inválido.");

    const hoje = new Date().toISOString().slice(0, 10); // YYYY-MM-DD
    let registros = JSON.parse(localStorage.getItem("pesos") || "{}");
    registros[hoje] = peso;
    localStorage.setItem("pesos", JSON.stringify(registros));

    desenharGrafico(registros);
    document.getElementById("status").innerText = "Peso registrado!";
}

// ---------- GRÁFICO ----------
function desenharGrafico(registros) {
    const labels = Object.keys(registros).sort();
    const data = labels.map(d => registros[d]);

    if (chart) chart.destroy();

    chart = new Chart(document.getElementById("grafico"), {
        type: "line",
        data: {
            labels,
            datasets: [{
                label: "Peso (kg)",
                data,
                borderColor: "#2a9d8f",
                fill: false,
                tension: 0.25
            }]
        },
        options: {
            responsive: true,
            scales: {
                y: { beginAtZero: false }
            }
        }
    });
}

// ---------- NOTIFICAÇÕES ----------
function ativarNotificacoes() {
    // Carrega o último peso registrado ou pede o atual
    let registros = JSON.parse(localStorage.getItem("pesos") || "{}");
    const ultimaData = Object.keys(registros).sort().pop();
    const peso = registros[ultimaData] || parseFloat(document.getElementById("peso").value);

    if (!peso || peso <= 0) {
        alert("Informe um peso válido primeiro.");
        return;
    }

    const aguaDiaria = peso * 35; // ml
    const caloriasDiarias = peso * 30; // kcal
    const aguaPorHora = aguaDiaria / 16;
    const caloriasPorRefeicao = caloriasDiarias / 4;
    const horarios = [8, 12, 16, 20];

    if (Notification.permission !== "granted") Notification.requestPermission();

    // Água a cada 1h
    setInterval(() => {
        new Notification("⏰ Hora de beber água!", {
            body: `Beba ${Math.round(aguaPorHora)} ml agora.`
        });
    }, 60 * 60 * 1000);

    // Refeições
    horarios.forEach(h => {
        const agora = new Date();
        const horaHoje = new Date(agora.getFullYear(), agora.getMonth(), agora.getDate(), h, 0, 0);
        if (horaHoje > agora) {
            setTimeout(() => {
                new Notification("🍽️ Hora de comer!", {
                    body: `Consuma ${Math.round(caloriasPorRefeicao)} kcal agora.`
                });
            }, horaHoje - agora);
        }
    });

    document.getElementById("status").innerText = "Notificações ativadas!";
}

// ---------- INICIALIZAR ----------
window.onload = () => {
    const registros = JSON.parse(localStorage.getItem("pesos") || "{}");
    if (Object.keys(registros).length) desenharGrafico(registros);
};
