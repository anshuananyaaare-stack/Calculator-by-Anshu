# Calculator-by-Anshu
<!DOCTYPE html>
<html>
<head>
  <title>Pro Calculator</title>
  <style>
    body {
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      background: #0f172a; /* Navy Blue */
      font-family: Arial;
    }

    .calculator {
      background: #1e3a8a; /* lighter navy */
      padding: 20px;
      border-radius: 15px;
      box-shadow: 0 0 20px rgba(0,0,0,0.5);
    }

    input {
      width: 100%;
      height: 60px;
      font-size: 22px;
      margin-bottom: 15px;
      text-align: right;
      padding: 10px;
      border-radius: 10px;
      border: none;
    }

    button {
      width: 65px;
      height: 65px;
      font-size: 18px;
      margin: 5px;
      border-radius: 10px;
      border: none;
      background: white;
      color: black;
      cursor: pointer;
      transition: 0.2s;
    }

    button:hover {
      background: #e5e7eb;
      transform: scale(1.05);
    }

    .row {
      display: flex;
      justify-content: center;
    }
  </style>
</head>
<body>

<div class="calculator">
  <input type="text" id="display" disabled>

  <div class="row">
    <button onclick="press('7')">7</button>
    <button onclick="press('8')">8</button>
    <button onclick="press('9')">9</button>
    <button onclick="press('/')">/</button>
    <button onclick="clearDisplay()">C</button>
  </div>

  <div class="row">
    <button onclick="press('4')">4</button>
    <button onclick="press('5')">5</button>
    <button onclick="press('6')">6</button>
    <button onclick="press('*')">*</button>
    <button onclick="press('-')">-</button>
  </div>

  <div class="row">
    <button onclick="press('1')">1</button>
    <button onclick="press('2')">2</button>
    <button onclick="press('3')">3</button>
    <button onclick="press('+')">+</button>
    <button onclick="calculate()">=</button>
  </div>

  <div class="row">
    <button onclick="press('0')">0</button>
    <button onclick="press('.')">.</button>
    <button onclick="square()">x²</button>
    <button onclick="sqrt()">√</button>
  </div>

  <div class="row">
    <button onclick="sin()">sin</button>
    <button onclick="cos()">cos</button>
    <button onclick="tan()">tan</button>
    <button onclick="log()">log</button>
  </div>
</div>

<script>
  function press(value) {
    document.getElementById("display").value += value;
  }

  function calculate() {
    let result = eval(document.getElementById("display").value);
    document.getElementById("display").value = result;
  }

  function clearDisplay() {
    document.getElementById("display").value = "";
  }

  function square() {
    let x = document.getElementById("display").value;
    document.getElementById("display").value = x * x;
  }

  function sqrt() {
    let x = document.getElementById("display").value;
    document.getElementById("display").value = Math.sqrt(x);
  }

  function sin() {
    let x = document.getElementById("display").value;
    document.getElementById("display").value = Math.sin(x);
  }

  function cos() {
    let x = document.getElementById("display").value;
    document.getElementById("display").value = Math.cos(x);
  }

  function tan() {
    let x = document.getElementById("display").value;
    document.getElementById("display").value = Math.tan(x);
  }

  function log() {
    let x = document.getElementById("display").value;
    document.getElementById("display").value = Math.log10(x);
  }
</script>

</body>
</html>
