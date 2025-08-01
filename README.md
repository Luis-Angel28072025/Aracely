<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Lluvia de Te Adoro</title>
  <style>
    body {
      margin: 0;
      overflow: hidden;
      background: linear-gradient(to bottom, #ffd6e7, #ffffff);
      height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Comic Sans MS', cursive;
    }

    .adoro {
      position: absolute;
      color: #e91e63;
      font-size: 2rem;
      animation: fall linear infinite;
      user-select: none;
      white-space: nowrap;
    }

    @keyframes fall {
      0% {
        transform: translateY(-100px) rotate(0deg);
        opacity: 0;
      }
      50% {
        opacity: 1;
      }
      100% {
        transform: translateY(100vh) rotate(360deg);
        opacity: 0;
      }
    }
  </style>
</head>
<body>
  <script>
    const cantidad = 80;
    const frases = ["Te adoro 💖", "Eres mi todo 💕", "Te quiero mucho 😍", "Mi amor 🥰"];

    for (let i = 0; i < cantidad; i++) {
      const elem = document.createElement("div");
      elem.classList.add("adoro");
      elem.innerText = frases[Math.floor(Math.random() * frases.length)];
      elem.style.left = Math.random() * 100 + "vw";
      elem.style.animationDuration = (3 + Math.random() * 5) + "s";
      elem.style.fontSize = (1 + Math.random() * 2) + "rem";
      document.body.appendChild(elem);
    }
  </script>
</body>
</html>
