<!DOCTYPE html>
<html lang="it">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Gioco di Vocabolario: Espressioni Italiane</title>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
  <style>
    body {
      font-family: 'Segoe UI', sans-serif;
      background: linear-gradient(135deg, #6a93cb 0%, #a4bfef 100%);
      margin: 0;
      padding: 20px;
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    .container {
      max-width: 1000px;
      width: 100%;
      background: #fff;
      border-radius: 20px;
      box-shadow: 0 15px 35px rgba(0,0,0,0.2);
      overflow: hidden;
    }
    .header {
      background: linear-gradient(135deg, #4a6fa5, #6a93cb);
      color: white;
      padding: 30px;
      text-align: center;
    }
    .header h1 {
      margin: 0 0 10px;
    }
    .nav-buttons {
      display: flex;
      justify-content: center;
      gap: 10px;
      flex-wrap: wrap;
      padding: 20px;
      background: #f8f9fa;
    }
    .nav-btn {
      padding: 12px 24px;
      border-radius: 25px;
      border: none;
      cursor: pointer;
      font-weight: bold;
    }
    .nav-btn.active {
      background: linear-gradient(135deg, #4a6fa5, #6a93cb);
      color: white;
    }
    .game-section { display: none; padding: 30px; }
    .game-section.active { display: block; }
    .word-bank {
      border: 2px solid #4a6fa5;
      padding: 20px;
      border-radius: 15px;
      margin-bottom: 20px;
    }
    .word-options { display: flex; flex-wrap: wrap; gap: 10px; justify-content: center; }
    .word-option {
      background: linear-gradient(135deg, #4a6fa5, #6a93cb);
      color: white;
      padding: 8px 16px;
      border-radius: 20px;
      font-weight: bold;
    }
    .fill-blank {
      border: 2px solid #ccc;
      border-radius: 6px;
      padding: 4px 8px;
      min-width: 100px;
    }
    .fill-blank.correct { border-color: green; background: #e8f5e8; }
    .fill-blank.incorrect { border-color: red; background: #ffeaea; }
    .option {
      padding: 12px;
      border: 2px solid #ddd;
      border-radius: 8px;
      margin: 5px;
      cursor: pointer;
      text-align: center;
    }
    .option.correct { background: #4CAF50; color: white; }
    .option.incorrect { background: #f44336; color: white; }
    .check-btn {
      margin-top: 20px;
      padding: 10px 20px;
      border-radius: 20px;
      border: none;
      cursor: pointer;
      background: linear-gradient(135deg, #4a6fa5, #6a93cb);
      color: white;
      font-weight: bold;
    }
  </style>
</head>
<body>
  <div class="container">
    <div class="header">
      <h1><i class="fas fa-book"></i> Gioco di Vocabolario</h1>
      <p>Allenati con queste espressioni italiane!</p>
    </div>

    <div class="nav-buttons">
      <button class="nav-btn active" onclick="showSection('vocabulary')">Lista</button>
      <button class="nav-btn" onclick="showSection('fill-gaps')">Completa le frasi</button>
      <button class="nav-btn" onclick="showSection('multiple-choice')">Scelta multipla</button>
    </div>

    <!-- Vocabolario -->
    <div id="vocabulary" class="game-section active">
      <h2>Spiegazioni</h2>
      <ul>
        <li><b>non lo so</b>: espressione usata quando non si conosce la risposta.</li>
        <li><b>altro</b>: indica una cosa diversa o differente.</li>
        <li><b>secondo me</b>: usato per esprimere la propria opinione.</li>
        <li><b>carattere</b>: insieme dei tratti psicologici e comportamentali di una persona.</li>
        <li><b>una via di mezzo</b>: una soluzione intermedia.</li>
        <li><b>sconosciuti</b>: persone che non si conoscono.</li>
        <li><b>migliorare</b>: rendere qualcosa migliore.</li>
      </ul>
    </div>

    <!-- Fill the gaps -->
    <div id="fill-gaps" class="game-section">
      <div class="word-bank">
        <h3>Parole disponibili</h3>
        <div class="word-options">
          <span class="word-option">non lo so</span>
          <span class="word-option">altro</span>
          <span class="word-option">secondo me</span>
          <span class="word-option">carattere</span>
          <span class="word-option">una via di mezzo</span>
          <span class="word-option">sconosciuti</span>
          <span class="word-option">migliorare</span>
        </div>
      </div>

      <p>1. — Sai la risposta? — <input type="text" class="fill-blank" data-answer="non lo so"></p>
      <p>2. Preferisco quest’opzione, non voglio niente di <input type="text" class="fill-blank" data-answer="altro"></p>
      <p>3. <input type="text" class="fill-blank" data-answer="secondo me"> dovresti accettare l’offerta.</p>
      <p>4. Ha un <input type="text" class="fill-blank" data-answer="carattere"> molto gentile.</p>
      <p>5. Non voglio né bianco né nero, cerco <input type="text" class="fill-blank" data-answer="una via di mezzo">.</p>
      <p>6. Non parlo mai con <input type="text" class="fill-blank" data-answer="sconosciuti"> per strada.</p>
      <p>7. Voglio <input type="text" class="fill-blank" data-answer="migliorare"> il mio italiano.</p>

      <button class="check-btn" onclick="checkFillBlanks()">Controlla</button>
    </div>

    <!-- Multiple choice -->
    <div id="multiple-choice" class="game-section">
      <h3>Domanda: "secondo me" significa...</h3>
      <div class="option" onclick="checkMC(this,true)">È la mia opinione</div>
      <div class="option" onclick="checkMC(this,false)">È la tua opinione</div>
      <div class="option" onclick="checkMC(this,false)">È una certezza assoluta</div>
    </div>
  </div>

  <script>
    function showSection(id) {
      document.querySelectorAll('.game-section').forEach(sec => sec.classList.remove('active'));
      document.getElementById(id).classList.add('active');
      document.querySelectorAll('.nav-btn').forEach(btn => btn.classList.remove('active'));
      event.target.classList.add('active');
    }

    function checkFillBlanks() {
      document.querySelectorAll('.fill-blank').forEach(input=>{
        if(input.value.trim().toLowerCase()===input.dataset.answer.toLowerCase()){
          input.classList.add('correct'); input.classList.remove('incorrect');
        } else {
          input.classList.add('incorrect'); input.classList.remove('correct');
        }
      });
    }

    function checkMC(elem,correct){
      if(correct){
        elem.classList.add('correct');
      } else {
        elem.classList.add('incorrect');
      }
    }
  </script>
</body>
</html>
