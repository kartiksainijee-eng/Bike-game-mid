<!DOCTYPE html>
<html>
<head>
  <title>Bike Game</title>
  <style>
    body {
      margin: 0;
      overflow: hidden;
      background: #222;
    }
    #bike {
      width: 50px;
      height: 80px;
      background: red;
      position: absolute;
      bottom: 20px;
      left: 50%;
      transform: translateX(-50%);
    }
    .road {
      width: 100%;
      height: 100vh;
      background: linear-gradient(black, #444);
    }
    #score {
      color: white;
      position: absolute;
      top: 10px;
      left: 10px;
      font-size: 20px;
    }
  </style>
</head>

<body>

<div class="road"></div>
<div id="bike"></div>
<div id="score">Score: 0</div>

<script>
let bike = document.getElementById("bike");
let scoreText = document.getElementById("score");

let x = window.innerWidth / 2;
let score = 0;

document.addEventListener("keydown", function(e){
  if(e.key === "ArrowLeft"){
    x -= 20;
  }
  if(e.key === "ArrowRight"){
    x += 20;
  }

  bike.style.left = x + "px";
});

// simple score system
setInterval(() => {
  score++;
  scoreText.innerText = "Score: " + score;
}, 1000);
</script>

</body>
</html>
