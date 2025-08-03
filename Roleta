<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <title>Sinais da Roleta - Rio Rise</title>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <style>
    body {
      background: #0d0d0d;
      color: #fff;
      font-family: Arial, sans-serif;
      text-align: center;
      padding: 20px;
    }

    h1 {
      color: #00ffcc;
      margin-bottom: 10px;
    }

    .botao {
      margin: 8px;
      padding: 15px 30px;
      font-size: 18px;
      border: none;
      border-radius: 10px;
      cursor: pointer;
      transition: 0.2s;
    }

    .red    { background-color: #e53935; color: #fff; }
    .black  { background-color: #1e1e1e; color: #fff; }
    .green  { background-color: #43a047; color: #fff; }

    .botao:hover {
      transform: scale(1.05);
    }

    #sugestao {
      margin-top: 25px;
      font-size: 26px;
      font-weight: bold;
      color: #ffd700;
    }

    .historico {
      margin-top: 25px;
    }

    .historico span {
      display: inline-block;
      margin: 4px;
      padding: 8px 14px;
      border-radius: 6px;
      font-weight: bold;
      color: #fff;
    }

    .cor-red    { background-color: #e53935; }
    .cor-black  { background-color: #1e1e1e; }
    .cor-green  { background-color: #43a047; }

    .linha {
      border-top: 1px solid #333;
      margin: 30px 0;
    }
  </style>
</head>
<body>

  <h1>🎯 Sinais da Roleta - Rio Rise</h1>
  <p>Clique na cor que acabou de sair:</p>

  <button class="botao red" onclick="adicionarCor('RED')">🔴 RED</button>
  <button class="botao black" onclick="adicionarCor('BLACK')">⚫ BLACK</button>
  <button class="botao green" onclick="adicionarCor('GREEN')">🟢 GREEN</button>

  <div id="sugestao">🔍 Esperando 4 cores para gerar sinal...</div>

  <div class="historico" id="historico">
    <h3>🕓 Últimos resultados:</h3>
  </div>

  <script>
    let historico = [];

    function adicionarCor(cor) {
      historico.push(cor);
      if (historico.length > 20) historico.shift(); // Limita histórico a 20 cores
      mostrarHistorico();
      gerarSugestao();
    }

    function mostrarHistorico() {
      const container = document.getElementById("historico");
      container.innerHTML = "<h3>🕓 Últimos resultados:</h3>";
      historico.slice().reverse().forEach(cor => {
        let span = document.createElement("span");
        span.textContent = cor;
        span.className = "cor-" + cor.toLowerCase();
        container.appendChild(span);
      });
    }

    function gerarSugestao() {
      const sugestaoDiv = document.getElementById("sugestao");

      if (historico.length % 4 !== 0 || historico.length === 0) {
        sugestaoDiv.innerHTML = "⏳ Esperando múltiplo de 4 cores para gerar sinal...";
        return;
      }

      let red = historico.filter(c => c === "RED").length;
      let black = historico.filter(c => c === "BLACK").length;
      let green = historico.filter(c => c === "GREEN").length;

      let sugestao = "";

      // Regra básica de palpite
      if (green >= 1 && historico[historico.length - 1] !== "GREEN") {
        sugestao = "🔮 Aposte em: 🟢 GREEN";
      } else if (red >= black) {
        sugestao = "🔮 Aposte em: 🔴 RED";
      } else {
        sugestao = "🔮 Aposte em: ⚫ BLACK";
      }

      sugestaoDiv.innerHTML = sugestao;
    }
  </script>

</body>
</html>
