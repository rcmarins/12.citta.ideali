# 12.citta.ideali
Modelli 3D delle 12 Città Ideali di SUPERSTUDIO
<!DOCTYPE html>
<html lang="it">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Galleria 3D</title>

  <script type="module" src="https://ajax.googleapis.com/ajax/libs/model-viewer/3.5.0/model-viewer.min.js"></script>

  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      padding: 20px;
      background: #f6f6f6;
    }

    h1 {
      text-align: center;
      margin-bottom: 10px;
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 16px;
      margin-top: 20px;
    }

    .card {
      background: white;
      border-radius: 12px;
      padding: 10px;
      box-shadow: 0 2px 10px rgba(0,0,0,0.08);
      display: flex;
      flex-direction: column;
    }

    model-viewer {
      width: 100%;
      height: 260px;
      border-radius: 10px;
      background: #eaeaea;
    }

    .title {
      margin-top: 8px;
      font-weight: bold;
      text-align: center;
    }

    button {
      margin-top: 8px;
      padding: 8px;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      background: #111;
      color: white;
      font-weight: bold;
    }

    button:hover {
      background: #333;
    }
  </style>
</head>

<body>

<h1>📦 Galleria 3D + AR</h1>

<div class="grid" id="grid"></div>

<script>
const models = [
  { file: "model1.glb", name: "Modello 1" },
  { file: "model2.glb", name: "Modello 2" },
  { file: "model3.glb", name: "Modello 3" },
  { file: "model4.glb", name: "Modello 4" },
  { file: "model5.glb", name: "Modello 5" },
  { file: "model6.glb", name: "Modello 6" },
  { file: "model7.glb", name: "Modello 7" },
  { file: "model8.glb", name: "Modello 8" },
  { file: "model9.glb", name: "Modello 9" },
  { file: "model10.glb", name: "Modello 10" },
  { file: "model11.glb", name: "Modello 11" },
  { file: "model12.glb", name: "Modello 12" }
];

const grid = document.getElementById("grid");

models.forEach(m => {
  const card = document.createElement("div");
  card.className = "card";


  card.innerHTML = `
    <model-viewer
      src="${m.file}"
      camera-controls
      auto-rotate
      ar
      ar-modes="webxr scene-viewer quick-look">
    </model-viewer>

    <div class="title">${m.name}</div>

    <button onclick="openAR('${m.file}')">
      Apri in AR
    </button>
  `;

  grid.appendChild(card);
});

function openAR(file) {
  const mv = document.querySelector(`model-viewer[src='${file}']`);
  if (mv) mv.activateAR();
}
</script>

</body>
</html>
