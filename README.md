# P-gina-web-aprimorando-interfaces-digitais
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <link rel="stylesheet" href="./style.css">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Pen</title>
  </head>
  <body>

    <script src="./script.js"></script>
  </body>
</html>
<div class="container">
  <header>
    <h1>🏆 Simulador da Copa do Mundo</h1>
    <p>Acompanhe os grupos e simule a fase final!</p>
  </header>

  <main>
    <nav class="tabs">
      <button class="tab-btn active" onclick="switchTab('grupos')">Fase de Grupos</button>
      <button class="tab-btn" onclick="switchTab('mata-mata')">Mata-Mata</button>
    </nav>

    <section id="grupos" class="tab-content active">
      <div class="grid-grupos">
        <div class="grupo-card">
          <h3>Grupo A</h3>
          <ul>
            <li>🇧🇷 Brasil</li>
            <li>🇫🇷 França</li>
            <li>🇯🇵 Japão</li>
            <li>🇸🇳 Senegal</li>
          </ul>
        </div>
        <div class="grupo-card">
          <h3>Grupo B</h3>
          <ul>
            <li>🇦🇷 Argentina</li>
            <li>🇪🇸 Espanha</li>
            <li>🇲🇦 Marrocos</li>
            <li>🇺🇸 EUA</li>
          </ul>
        </div>
      </div>
    </section>

    <section id="mata-mata" class="tab-content">
      <div class="bracket">
        <div class="rodada">
          <h3>Semifinais</h3>
          <div class="partida">
            <input type="text" id="semi1-time1" value="Brasil" readonly>
            <input type="number" id="semi1-placar1" min="0" value="0">
            <span>x</span>
            <input type="number" id="semi1-placar2" min="0" value="0">
            <input type="text" id="semi1-time2" value="Espanha" readonly>
          </div>
          <div class="partida">
            <input type="text" id="semi2-time1" value="Argentina" readonly>
            <input type="number" id="semi2-placar1" min="0" value="0">
            <span>x</span>
            <input type="number" id="semi2-placar2" min="0" value="0">
            <input type="text" id="semi2-time2" value="França" readonly>
          </div>
          <button class="btn-action" onclick="simularSemifinais()">Atualizar Final</button>
        </div>

        <div class="rodada">
          <h3>Grande Final</h3>
          <div class="partida final">
            <input type="text" id="final-time1" placeholder="Aguardando..." readonly>
            <input type="number" id="final-placar1" min="0" value="0">
            <span>x</span>
            <input type="number" id="final-placar2" min="0" value="0">
            <input type="text" id="final-time2" placeholder="Aguardando..." readonly>
          </div>
          <button class="btn-action" onclick="definirCampeao()">Ver Campeão</button>
        </div>
      </div>

      <div id="resultado-campeao" class="campeao-box hidden">
        <h2>🎉 CAMPEÃO MUNDIAL 🎉</h2>
        <h1 id="nome-campeao">---</h1>
      </div>
    </section>
  </main>
</div>
html::before {
  content: 'CodePen ♥ The Web';
  position: fixed;
  inset: 0;
  z-index: -1;
  margin: auto;
  width: fit-content;
  height: fit-content;
  font-family: monospace;
  opacity: 0.6;
  background: rebeccapurple;
  color: white;
  padding: 4px 8px;
  border-radius: 4px;
}
:root {
  --primary-color: #006435;
  --secondary-color: #ffdf00;
  --bg-color: #f4f7f6;
  --card-bg: #ffffff;
  --text-color: #333;
}

body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background-color: var(--bg-color);
  color: var(--text-color);
  margin: 0;
  padding: 20px;
}

.container {
  max-width: 900px;
  margin: 0 auto;
}

header {
  text-align: center;
  background: linear-gradient(135deg, var(--primary-color), #004b23);
  color: white;
  padding: 20px;
  border-radius: 12px;
  box-shadow: 0 4px 15px rgba(0,0,0,0.1);
  margin-bottom: 25px;
}

header h1 { margin: 0; font-size: 2.5rem; }
header p { margin: 5px 0 0 0; opacity: 0.9; }

/* Navegação por Abas */
.tabs {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}

.tab-btn {
  flex: 1;
  padding: 12px;
  border: none;
  background-color: #ddd;
  font-size: 1rem;
  font-weight: bold;
  cursor: pointer;
  border-radius: 8px;
  transition: 0.3s;
}

.tab-btn.active, .tab-btn:hover {
  background-color: var(--primary-color);
  color: white;
}

.tab-content {
  display: none;
}

.tab-content.active {
  display: block;
}

/* Grid de Grupos */
.grid-grupos {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 20px;
}

.grupo-card {
  background: var(--card-bg);
  padding: 20px;
  border-radius: 10px;
  box-shadow: 0 4px 6px rgba(0,0,0,0.05);
  border-top: 5px solid var(--secondary-color);
}

.grupo-card h3 {
  margin-top: 0;
  color: var(--primary-color);
  border-bottom: 2px solid #eee;
  padding-bottom: 8px;
}

.grupo-card ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

.grupo-card li {
  padding: 10px 0;
  font-size: 1.1rem;
  border-bottom: 1px solid #f1f1f1;
}

/* Mata-Mata (Chaves) */
.bracket {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 30px;
  background: white;
  padding: 25px;
  border-radius: 12px;
  box-shadow: 0 4px 6px rgba(0,0,0,0.05);
}

.rodada {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.partida {
  display: flex;
  align-items: center;
  gap: 8px;
  background: #f9f9f9;
  padding: 12px;
  border-radius: 8px;
  border: 1px solid #e0e0e0;
}

.partida input[type="text"] {
  width: 100px;
  border: none;
  background: transparent;
  font-weight: bold;
}

.partida input[type="number"] {
  width: 45px;
  padding: 5px;
  text-align: center;
  border: 1px solid #ccc;
  border-radius: 4px;
}

.btn-action {
  padding: 10px;
  background-color: #0077b6;
  color: white;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-weight: bold;
  transition: 0.2s;
}

.btn-action:hover { background-color: #005f92; }

/* Campeão */
.campeao-box {
  margin-top: 25px;
  background: linear-gradient(135deg, #ffdf00, #ffb703);
  text-align: center;
  padding: 20px;
  border-radius: 12px;
  animation: popIn 0.5s ease-out;
}

.hidden { display: none; }

@keyframes popIn {
  0% { transform: scale(0.9); opacity: 0; }
  100% { transform: scale(1); opacity: 1; }
}
// Função para alternar entre as abas de Grupos e Mata-Mata
function switchTab(tabId) {
  document.querySelectorAll('.tab-content').forEach(tab => {
    tab.classList.remove('active');
  });
  document.querySelectorAll('.tab-btn').forEach(btn => {
    btn.classList.remove('active');
  });

  document.getElementById(tabId).classList.add('active');
  event.currentTarget.classList.add('active');
}

// Lógica para avançar os vencedores das semifinais para a final
function simularSemifinais() {
  const p1_1 = parseInt(document.getElementById('semi1-placar1').value) || 0;
  const p1_2 = parseInt(document.getElementById('semi1-placar2').value) || 0;
  const t1_1 = document.getElementById('semi1-time1').value;
  const t1_2 = document.getElementById('semi1-time2').value;

  const p2_1 = parseInt(document.getElementById('semi2-placar1').value) || 0;
  const p2_2 = parseInt(document.getElementById('semi2-placar2').value) || 0;
  const t2_1 = document.getElementById('semi2-time1').value;
  const t2_2 = document.getElementById('semi2-time2').value;

  // Validação simples para evitar empates no mata-mata
  if (p1_1 === p1_2 || p2_1 === p2_2) {
    alert("Partidas de mata-mata não podem terminar empatadas! Defina um vencedor nos gols.");
    return;
  }

  // Define finalista 1
  document.getElementById('final-time1').value = (p1_1 > p1_2) ? t1_1 : t1_2;
  
  // Define finalista 2
  document.getElementById('final-time2').value = (p2_1 > p2_2) ? t2_1 : t2_2;
}

// Lógica para definir o grande campeão
function definirCampeao() {
  const t1 = document.getElementById('final-time1').value;
  const t2 = document.getElementById('final-time2').value;
  const p1 = parseInt(document.getElementById('final-placar1').value) || 0;
  const p2 = parseInt(document.getElementById('final-placar2').value) || 0;

  if (!t1 || !t2) {
    alert("Primeiro simule as semifinais!");
    return;
  }

  if (p1 === p2) {
    alert("A final não pode terminar empatada! Altere o placar.");
    return;
  }

  const campeao = (p1 > p2) ? t1 : t2;
  
  document.getElementById('nome-campeao').innerText = campeao;
  document.getElementById('resultado-campeao').classList.remove('hidden');
}
