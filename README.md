[index.html](https://github.com/user-attachments/files/23187796/index.html)
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Selamat Ulang Tahun, Ibu 💐</title>
  <style>
    html, body {
      margin: 0;
      padding: 0;
      overflow-y: auto;
    }
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: "Poppins", sans-serif;
    }
    body {
      background: linear-gradient(180deg, #fff0f6, #ffe0ec);
      height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      text-align: center;
      color: #333;
      overflow-y: auto;
      height: auto;
    }
    .card {
      min-height: 100vh;
      overflow-y: auto;
      background: #fff;
      padding: 40px 30px;
      border-radius: 20px;
      box-shadow: 0 10px 25px rgba(0,0,0,0.1);
      position: relative;
      max-width: 400px;
      animation: fadeIn 2s ease-in-out;
    }
    h1 {
      color: #e84a86;
      font-size: 28px;
      margin-bottom: 10px;
      animation: slideDown 1.5s ease;
    }
    h2 {
      font-size: 22px;
      color: #444;
      margin-bottom: 15px;
      animation: fadeIn 2s ease;
    }
    p {
      font-size: 16px;
      color: #555;
      line-height: 1.6;
      margin-bottom: 20px;
      animation: fadeIn 2.5s ease;
    }
    .heart {
      color: #e84a86;
      font-size: 26px;
      animation: pulse 1.5s infinite;
    }
    @keyframes pulse {
      0% { transform: scale(1); }
      50% { transform: scale(1.2); }
      100% { transform: scale(1); }
    }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(20px); }
      to { opacity: 1; transform: translateY(0); }
    }
    @keyframes slideDown {
      from { transform: translateY(-40px); opacity: 0; }
      to { transform: translateY(0); opacity: 1; }
    }
    .footer {
      font-size: 13px;
      color: #777;
      margin-top: 10px;
    }
    /* Balon animasi lembut */
    .balloon {
      position: absolute;
      bottom: -150px;
      opacity: 0.8;
      animation: floatUp 10s linear infinite;
    }
    .balloon:nth-child(1) { left: 20%; background: #ff8fb1; width: 40px; height: 55px; border-radius: 50%; animation-delay: 0s; }
    .balloon:nth-child(2) { left: 70%; background: #ffd2a5; width: 35px; height: 50px; border-radius: 50%; animation-delay: 2s; }
    .balloon:nth-child(3) { left: 45%; background: #a5f5c0; width: 45px; height: 60px; border-radius: 50%; animation-delay: 4s; }

    @keyframes floatUp {
      0% { transform: translateY(0); opacity: 0.8; }
      100% { transform: translateY(-120vh); opacity: 0; }
    }
  </style>
</head>
<body>
  <div class="card">
    <div class="balloon"></div>
    <div class="balloon"></div>
    <div class="balloon"></div>

    <h1>💖Selamat Ulang Tahun Mak💖</h1>
    <hr>
    <img src="ibu.webp" style="width: 200px; height: auto;"><br>
    <hr>
    <h2>Dari Anakmu yang Sayang Moms</h2>
    <p>
      Terima kasih sudah menjadi sosok terhebat di hidupku.  
      Doa dan kasih sayang Mamak selalu menjadi kekuatan terindah untukku.  
      Semoga Ibu selalu sehat, bahagia, dan dilimpahi berkah setiap hari.  
      Aku sayang Momsssssssssssssssss — selalu.  
    </p>
    <div class="heart">💗💗💗</div>
    <div class="footer">~ With Love MAMAK ~</div>
  </div>
</body>
</html>
