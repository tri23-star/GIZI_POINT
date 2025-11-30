# GIZI_POINT
WEBSITE LADY
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Sistem Rekomendasi Menu Sehat LADY</title>

<!-- Google Font -->
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">

<style>
:root {
  --primary: #3b82f6;
  --secondary: #1e293b;
  --bg-light: #f7eeff;
  --card: rgba(255, 255, 255, 0.7);
  --accent: #22c55e;
  --error: #ef4444;
  --radius: 14px;
  --transition: 0.25s;
}

body {
  margin: 0;
  padding: 0;
  font-family: "Poppins", sans-serif;
  background: linear-gradient(135deg, #247c5f, #5de8d3, #3fc974);
  min-height: 100vh;
}

.container {
  width: 88%;
  max-width: 1100px;
  margin: auto;
  padding: 30px 0;
}

header {
  text-align: center;
  margin-bottom: 25px;
}

header h1 {
  font-size: 28px;
  font-weight: 700;
  color: var(--secondary);
}

header p {
  color: #000000;
  margin-top: -5px;
}

.grid {
  display: grid;
  grid-template-columns: 1.2fr 1fr;
  gap: 25px;
}

@media (max-width: 900px) {
  .grid { grid-template-columns: 1fr; }
}

.card {
  background: var(--card);
  border-radius: var(--radius);
  padding: 22px;
  border: 1px solid #e2e8f0;
  box-shadow: 0px 6px 25px rgba(0,0,0,0.05);
  backdrop-filter: blur(8px);
  transition: var(--transition);
}

.card:hover {
  transform: translateY(-4px);
  box-shadow: 0px 10px 35px rgba(0,0,0,0.08);
}

label {
  font-weight: 600;
  display: block;
  margin-top: 14px;
}

input, select {
  width: 100%;
  padding: 11px;
  margin-top: 6px;
  border-radius: 10px;
  font-size: 14px;
  border: 1px solid #cbd5e1;
  transition: var(--transition);
}

input:focus, select:focus {
  border-color: var(--primary);
  box-shadow: 0px 0px 6px rgba(59,130,246,0.3);
  outline: none;
}

button {
  width: 100%;
  padding: 12px;
  margin-top: 18px;
  border-radius: var(--radius);
  font-weight: 600;
  border: none;
  cursor: pointer;
  transition: var(--transition);
  font-size: 15px;
}

.btn-primary { background: var(--primary); color: white; }
.btn-primary:hover { background: #1d4ed8; transform: scale(1.02); }

.btn-danger { background: var(--error); color: white; }
.btn-danger:hover { transform: scale(1.02); }

#resultBox {
  margin-top: 15px;
  padding: 15px;
  background: #eaffea;
  border-left: 6px solid var(--accent);
  border-radius: var(--radius);
  display: none;
}

.history-box {
  background: #f8fbff;
  padding: 15px;
  border-radius: var(--radius);
  margin-top: 10px;
}

.flowchart {
  margin-top: 10px;
  text-align: center;
}

.flowchart svg {
  width: 100%;
}
</style>
</head>

<body>
<div class="container">

<header>
  <h1>🥗 Sistem Rekomendasi Menu Sehat LADY 🥗</h1>
  <p>Simulasi Machine Learning (KNN) — versi prototype</p>
  <p>Lady Claudia Bangun </p>
</header>

<div class="grid">

<!-- Left Form -->
<div class="card">
  <h2>Form Input Pengguna</h2>

  <label>Nama</label>
  <input id="nama" placeholder="Masukkan nama...">

  <label>Usia</label>
  <input type="number" id="usia">

  <label>Berat (kg)</label>
  <input type="number" id="berat">

  <label>Tinggi (cm)</label>
  <input type="number" id="tinggi">

  <!-- ⭐ Tambahan Jenis Kelamin -->
  <label>Jenis Kelamin</label>
  <select id="gender">
    <option value="pria">Pria</option>
    <option value="wanita">Wanita</option>
  </select>

  <label>Tingkat Aktivitas</label>
  <select id="aktivitas">
    <option value="1">Ringan</option>
    <option value="2">Sedang</option>
    <option value="3">Berat</option>
  </select>

  <label>Preferensi Makanan</label>
  <select id="preferensi">
    <option value="normal">Tidak spesifik</option>
    <option value="vegetarian">Vegetarian</option>
    <option value="lowcal">Rendah Kalori</option>
    <option value="highprotein">Tinggi Protein</option>
  </select>

  <label>Alergi (opsional)</label>
  <input id="alergi" placeholder="contoh: susu, kacang">

  <button class="btn-primary" onclick="predict()">Dapatkan Rekomendasi</button>
  <button class="btn-danger" onclick="resetForm()">Reset</button>

  <div id="resultBox"></div>
</div>

<!-- Right Side -->
<div class="card">
  <h2>Riwayat Rekomendasi</h2>
  <div id="history" class="history-box">Belum ada riwayat.</div>
  
  <button class="btn-danger" onclick="clearHistory()">Hapus Riwayat</button>

  <h2 style="margin-top:20px;">Flowchart Sistem</h2>

  <div class="flowchart" id="flowchartArea">
    <svg id="flowchartSVG" height="250" viewBox="0 0 600 260">
      <rect x="30" y="20" width="120" height="50" rx="10" fill="#fff" stroke="#3b82f6"/>
      <text x="90" y="50" font-size="14" text-anchor="middle">Mulai</text>

      <line x1="150" y1="45" x2="240" y2="45" stroke="#3b82f6" marker-end="url(#arrow)" />

      <rect x="240" y="20" width="200" height="60" rx="10" fill="#fff" stroke="#3b82f6"/>
      <text x="340" y="50" font-size="14" text-anchor="middle">Input Pengguna</text>

      <line x1="340" y1="80" x2="340" y2="120" stroke="#3b82f6" marker-end="url(#arrow)" />

      <rect x="240" y="120" width="200" height="50" rx="10" fill="#fff" stroke="#3b82f6"/>
      <text x="340" y="150" font-size="14" text-anchor="middle">Proses KNN</text>

      <line x1="340" y1="170" x2="340" y2="210" stroke="#3b82f6" marker-end="url(#arrow)" />

      <rect x="240" y="210" width="200" height="50" rx="10" fill="#fff" stroke="#3b82f6"/>
      <text x="340" y="240" font-size="14" text-anchor="middle">Tampilkan Hasil</text>

      <defs>
        <marker id="arrow" markerWidth="10" markerHeight="10" refX="6" refY="3" orient="auto">
          <polygon points="0 0, 10 3, 0 6" fill="#3b82f6"/>
        </marker>
      </defs>
    </svg>
  </div>

  <!-- ⭐ TOMBOL DOWNLOAD FLOWCHART -->
  <button class="btn-primary" onclick="downloadFlowchart()">Download Flowchart</button>

</div>
</div>
</div>

<script>
function addHistory(text) {
  const historyBox = document.getElementById("history");

  if (historyBox.textContent.trim() === "Belum ada riwayat.") {
      historyBox.innerHTML = "Riwayat Data:";
  }

  const item = document.createElement("div");
  item.className = "history-item";
  item.innerHTML = `➡ ${text}`;
  historyBox.appendChild(item);
}

function predict() {
  let nama = document.getElementById("nama").value;
  let alergi = document.getElementById("alergi").value.toLowerCase();
  let preferensi = document.getElementById("preferensi").value.toLowerCase();
  let gender = document.getElementById("gender").value;

  let menuPagi = [
    "🍳 Omelet 2 telur + bayam",
    "🥣 Oatmeal + madu + pisang",
    "🍓 Smoothie strawberry",
    "🥑 Roti gandum + alpukat",
    "🥚 Telur rebus + salad kecil",
    "🥞 Pancake oatmeal rendah gula",
    "🥛 Granola + susu almond",
    "🍞 Sandwich telur sehat",
    "🌰 Bubur kacang hijau",
    "🍇 Yogurt + blueberry",
    "🥜 Roti gandum + selai kacang",
    "🍫 Oatmeal coklat dark",
    "🍈 Buah melon + roti gandum",
    "🥄 Muesli + susu rendah lemak",
    "🥭 Smoothie mangga + chia seed"
  ];

  let menuSiang = [
    "🍗 Ayam panggang + sayur rebus",
    "🍚 Nasi merah + dada ayam kukus",
    "🍝 Pasta gandum + saus tomat",
    "🥦 Capcay sayur low oil",
    "🐟 Salmon panggang + brokoli",
    "🥘 Sop sayur bening + tempe",
    "🥪 Sandwich tuna sehat",
    "🍱 Ayam teriyaki low sodium",
    "🍠 Ubi kukus + dada ayam",
    "🥗 Salad quinoa",
    "🍛 Nasi merah bowl + tahu",
    "🍣 Sushi roll sayur",
    "🌶 Ayam lada hitam low oil",
    "🍄 Tumis buncis + jamur",
    "🥬 Sayur bowl + telur rebus"
  ];

  let menuMalam = [
    "🍲 Sup ayam bening",
    "🐟 Tuna panggang",
    "🍠 Ubi rebus + almond",
    "🥪 Sandwich gandum + tomat",
    "🍥 Sop miso + tahu",
    "🍳 Sayur bening + telur orak-arik",
    "🧈 Tahu kukus + sayur",
    "🐠 Ikan dori panggang lemon",
    "🍗 Ayam kukus herbal",
    "🍳 Omelet putih telur",
    "🥗 Salad sayur + kacang mede",
    "🥕 Sup wortel + jahe",
    "🐟 Ikan kembung panggang",
    "🥬 Tumis bayam bawang putih",
    "🥦 Sup brokoli creamy low calorie"
  ];

  let menuSnack = [
    "🥣 Yogurt + granola",
    "🍉 Buah fresh bowl",
    "🍶 Greek yogurt",
    "🥒 Smoothie hijau",
    "🍌 Pisang + selai kacang",
    "🥜 Almond panggang",
    "🍞 Roti gandum mini",
    "🍏 Apel + kayu manis",
    "🫘 Edamame rebus",
    "🍪 Kue oatmeal rendah gula",
    "🍊 Jeruk + almond",
    "🍫 Snack bar high fiber",
    "🐉 Buah naga potong",
    "🍿 Popcorn tanpa mentega",
    "🥜 Kacang mete panggang"
  ];

  if (gender === "pria") {
    menuPagi.push("Oatmeal tinggi protein");
    menuSiang.push("Steak dada ayam");
    menuMalam.push("Sup tulang protein");
    menuSnack.push("Protein shake");
  } else if (gender === "wanita") {
    menuPagi.push("Oatmeal apple cinnamon");
    menuSiang.push("Salad bayam + keju");
    menuMalam.push("Sup ayam herbal");
    menuSnack.push("Minuman collagen + lemon");
  }

  function filter(list) {
    if (!alergi) return list;
    return list.filter(m => !m.toLowerCase().includes(alergi));
  }

  const proteinKeywords = [
   "ayam 🍗",
    "dada 🍗",
    "ikan 🐟",
    "tuna 🐟",
    "telur 🥚",
    "protein 💪",
    "yogurt 🥣",
    "kacang 🥜",
    "almond 🌰",
    "salmon 🐟"
  ];

  const rendahKaloriKeywords = [
     "sayur 🥬",
    "salad 🥗",
    "smoothie 🥤",
    "sup 🍲",
    "ubi 🍠",
    "buah 🍎",
    "oatmeal 🥣",
    "brokoli 🥦",
    "jamur 🍄",
    "lemon 🍋"
  ];

  const forbiddenForVeggie = [
    "ayam 🍗",
    "ikan 🐟",
    "tuna 🐟",
    "daging 🥩",
    "steak 🥩",
    "sapi 🐄",
    "kambing 🐐",
    "udang 🍤",
    "salmon 🐟",
    "lele 🐟"
  ];

  function filterProtein(list) {
    return list.filter(item =>
      proteinKeywords.some(k => item.toLowerCase().includes(k))
    );
  }

  function filterRendahKalori(list) {
    return list.filter(item =>
      rendahKaloriKeywords.some(k => item.toLowerCase().includes(k))
    );
  }

  function filterVegetarian(list) {
    return list.filter(item =>
      !forbiddenForVeggie.some(k => item.toLowerCase().includes(k))
    );
  }

  function chooseWithPreference(list) {
    let filtered = filter(list);

    let chosen = [];

    if (preferensi === "protein") {
      chosen = filterProtein(filtered);
    } 
    else if (preferensi === "rendah kalori") {
      chosen = filterRendahKalori(filtered);
    }
    else if (preferensi === "vegetarian") {
      chosen = filterVegetarian(filtered);
    }
    else {
      chosen = filtered;
    }

    if (chosen.length === 0) chosen = filtered;
    if (chosen.length === 0) return "⚠ Tidak cocok";
    return chosen[Math.floor(Math.random() * chosen.length)];
  }

  let pagi = chooseWithPreference(menuPagi);
  let siang = chooseWithPreference(menuSiang);
  let malam = chooseWithPreference(menuMalam);
  let snack = chooseWithPreference(menuSnack);

  document.getElementById("resultBox").innerHTML = `
    Halo <strong>${nama}</strong> 👋<br>
    (<i>${gender.toUpperCase()}</i>)<br><br>

    <strong>Rekomendasi Menu Harian:</strong>  
    <small>(Preferensi: <b>${preferensi.toUpperCase()}</b>)</small>
    <ul>
      <li><strong>Pagi :</strong> ${pagi}</li>
      <li><strong>Siang :</strong> ${siang}</li>
      <li><strong>Malam :</strong> ${malam}</li>
      <li><strong>Snack :</strong> ${snack}</li>
    </ul>
  `;
  document.getElementById("resultBox").style.display = "block";

  addHistory(`${nama} (${gender}) →<br>🍳 Pagi: ${pagi}<br>🥗 Siang: ${siang}<br>🌙 Malam: ${malam}<br>🍪 Snack: ${snack}`);
}

function resetForm() {
  document.querySelectorAll("input, select").forEach(el => el.value = "");
  document.getElementById("resultBox").style.display = "none";
}

function clearHistory() {
  document.getElementById("history").innerHTML = "Belum ada riwayat.";
}

/* ⭐ FITUR DOWNLOAD FLOWCHART TANPA MENGGANGGU KODE LAIN ⭐ */
function downloadFlowchart() {
    const svg = document.getElementById("flowchartSVG");
    const svgData = new XMLSerializer().serializeToString(svg);
    const canvas = document.createElement("canvas");
    const ctx = canvas.getContext("2d");

    canvas.width = 1200;
    canvas.height = 520;

    const img = new Image();
    img.onload = function() {
        ctx.fillStyle = "#ffffff";
        ctx.fillRect(0, 0, canvas.width, canvas.height);
        ctx.drawImage(img, 0, 0, canvas.width, canvas.height);

        const link = document.createElement("a");
        link.download = "flowchart.png";
        link.href = canvas.toDataURL("image/png");
        link.click();
    };

    img.src = "data:image/svg+xml;base64," + btoa(svgData);
}
</script>

</body>
</html>
