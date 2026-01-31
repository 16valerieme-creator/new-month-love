<!DOCTYPE html>
<html>
<head>
  <title>💖 New Month Love 💖</title>
  <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>

  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ffe6f0, #fff);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: Arial, sans-serif;
      text-align: center;
      overflow: hidden;
    }

    .card {
      background: white;
      padding: 30px;
      border-radius: 20px;
      box-shadow: 0 10px 30px rgba(0,0,0,0.15);
    }

    h1 {
      color: #d63384;
      font-size: 2rem;
    }

    button {
      margin-top: 20px;
      padding: 12px 22px;
      font-size: 1rem;
      border: none;
      border-radius: 25px;
      background: #ff5fa2;
      color: white;
      cursor: pointer;
    }
  </style>
</head>

<body>

  <audio id="bgMusic" loop>
    <source src="https://cdn.pixabay.com/audio/2022/03/15/audio_29f47f7d6d.mp3" type="audio/mpeg">
  </audio>

  <div class="card">
    <h1>
      Happy new month 🌸<br>
      Stay blessed and stay loved 💕<br>
      I love you 😘
    </h1>

    <button onclick="startLove()">Tap for a surprise 💖</button>
  </div>

  <script>
    function startLove() {
      document.getElementById("bgMusic").play();

      confetti({
        particleCount: 200,
        spread: 120,
        origin: { y: 0.6 }
      });

      setInterval(() => {
        confetti({
          particleCount: 40,
          spread: 100,
          origin: { y: Math.random() }
        });
      }, 2000);
    }
  </script>

</body>
</html>
