<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>Papan Catur Sederhana</title>
<style>
  body {
    display: flex;
    justify-content: center;
    margin-top: 30px;
    font-family: Arial, sans-serif;
  }
  #chessboard {
    display: grid;
    grid-template-columns: repeat(8, 60px);
    grid-template-rows: repeat(8, 60px);
    border: 2px solid #333;
  }
  .square {
    width: 60px;
    height: 60px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 36px;
    user-select: none;
  }
  .light {
    background-color: #f0d9b5;
  }
  .dark {
    background-color: #b58863;
  }
</style>
</head>
<body>

<div id="chessboard"></div>

<script>
  const board = document.getElementById('chessboard');

  // Simbol catur Unicode
  const pieces = {
    'r': '♜', // benteng hitam
    'n': '♞', // kuda hitam
    'b': '♝', // gajah hitam
    'q': '♛', // ratu hitam
    'k': '♚', // raja hitam
    'p': '♟', // pion hitam
    'R': '♖', // benteng putih
    'N': '♘', // kuda putih
    'B': '♗', // gajah putih
    'Q': '♕', // ratu putih
    'K': '♔', // raja putih
    'P': '♙'  // pion putih
  };

  // Posisi awal catur dengan notasi FEN sederhana (tanpa hitungan langkah)
  const startPosition = [
    "r","n","b","q","k","b","n","r",
    "p","p","p","p","p","p","p","p",
    "","","","","","","","",
    "","","","","","","","",
    "","","","","","","","",
    "","","","","","","","",
    "P","P","P","P","P","P","P","P",
    "R","N","B","Q","K","B","N","R"
  ];

  for (let i = 0; i < 64; i++) {
    const square = document.createElement('div');
    square.classList.add('square');

    // Hitung warna kotak: (baris + kolom) ganjil genap
    const row = Math.floor(i / 8);
    const col = i % 8;
    if ((row + col) % 2 === 0) {
      square.classList.add('light');
    } else {
      square.classList.add('dark');
    }

    // Isi kotak dengan bidak catur jika ada
    const piece = startPosition[i];
    if (piece) {
      square.textContent = pieces[piece];
    }

    board.appendChild(square);
  }
</script>

</body>
</html>
