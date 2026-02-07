# Index.html
Rose day
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Rose Day Surprise 🌹</title>
  <style>
    body {
      background: linear-gradient(135deg, #ff758c, #ff7eb3);
      height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      font-family: Arial, sans-serif;
      color: white;
      text-align: center;
      overflow: hidden;
    }
    .box {
      background: rgba(0,0,0,0.2);
      padding: 30px;
      border-radius: 20px;
      width: 90%;
      max-width: 400px;
    }
    h1 {
      margin-bottom: 10px;
    }
    button {
      padding: 12px 25px;
      border: none;
      border-radius: 25px;
      font-size: 18px;
      cursor: pointer;
      margin: 10px;
      transition: 0.3s;
    }
    #yes {
      background: #00e676;
      color: black;
      font-size: 20px;
    }
    #no {
      background: #ff1744;
      color: white;
      position: absolute;
    }
  </style>
</head>
<body>

<div class="box">
  <h1>Hey Rasmita 🌹</h1>
  <p>It’s Rose Day ❤️<br>
  Ek sawaal hai tumse…</p>
  <h2>Kya tum meri digital rose accept karogi? 💖</h2>
  <button id="yes">YES 😍</button>
</div>

<button id="no">NO 🙈</button>

<script>
  const noBtn = document.getElementById("no");
  const yesBtn = document.getElementById("yes");

  noBtn.addEventListener("mouseover", () => {
    const x = Math.random() * (window.innerWidth - 100);
    const y = Math.random() * (window.innerHeight - 50);
    noBtn.style.left = x + "px";
    noBtn.style.top = y + "px";
  });

  yesBtn.addEventListener("click", () => {
    alert("Happy Rose Day Rasmita 🌹❤️\n\nTum meri life ki sabse pyari feeling ho.\nChahe rose ho ya na ho,\nmera pyaar hamesha tumhare liye rahega.\n\n– Ashish 💖");
  });
</script>

</body>
</html>
