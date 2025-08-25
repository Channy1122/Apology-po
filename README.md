<!DOCTYPE html>
<html>
<head>
  <title>Sorry Na Po ❤️</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      text-align: center;
      margin-top: 100px;
      background: pink;
    }
    button {
      padding: 10px 20px;
      margin: 10px;
      font-size: 16px;
      border-radius: 10px;
      border: none;
      cursor: pointer;
    }
    .yes { background: lightgreen; }
    .no { background: lightcoral; }
  </style>
</head>
<body>
  <h2>Sorry na po? 🥺</h2>
  <button class="yes" onclick="sayYes()">Yes</button>
  <button class="no" onclick="sayNo()">No</button>

  <script>
    function sayYes() {
      alert("Thankyou po, sorry dili najud nako usabon :( I Love You nana ❤️");
    }

    function sayNo() {
      document.body.innerHTML = `
        <h2>Pleaseeee 🥺</h2>
        <button onclick="backToMain()">Ok</button>
      `;
    }

    function backToMain() {
      document.body.innerHTML = `
        <h2>Sorry na po? 🥺</h2>
        <button class="yes" onclick="sayYes()">Yes</button>
        <button class="no" onclick="sayNo()">No</button>
      `;
    }
  </script>
</body>
</html>
