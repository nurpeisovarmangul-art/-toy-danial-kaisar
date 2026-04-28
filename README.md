<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Приглашение</title>
<style>
body {
  margin: 0;
  font-family: 'Arial', sans-serif;
  background: linear-gradient(to bottom, #e3f2fd, #ffffff);
  text-align: center;
  color: #333;
}

.container {
  padding: 20px;
}

h1 {
  font-size: 32px;
  margin-top: 20px;
}

.names {
  font-size: 28px;
  font-weight: bold;
  color: #1976d2;
}

.card {
  background: white;
  border-radius: 20px;
  padding: 20px;
  margin: 20px auto;
  max-width: 400px;
  box-shadow: 0 4px 15px rgba(0,0,0,0.1);
}

button {
  background: #1976d2;
  color: white;
  border: none;
  padding: 12px 20px;
  margin-top: 10px;
  border-radius: 10px;
  font-size: 16px;
  cursor: pointer;
}

input {
  padding: 10px;
  width: 80%;
  margin-top: 10px;
  border-radius: 10px;
  border: 1px solid #ccc;
}

a {
  text-decoration: none;
}
</style>
</head>

<body>

<div class="container">

<h1>Сіздерді қуанышпен шақырамыз!</h1>

<div class="names">Даниял & Қайсар</div>

<div class="card">
<p><strong>Сүндет той & Қалжа той</strong></p>

<p>📅 16 мамыр 2026 жыл</p>
<p>📍 Улица Желтоксан, 2т</p>

<a href="https://2gis.kz/astana/geo/70000001037881333" target="_blank">
<button>Картаны ашу</button>
</a>
</div>

<div class="card">
<p>Қатысатыныңызды растаңыз:</p>

<input type="text" id="name" placeholder="Атыңызды жазыңыз">

<br>

<button onclick="submitForm()">Келемін</button>

<p id="result"></p>
</div>

</div>

<script>
function submitForm() {
  let name = document.getElementById('name').value;
  if(name) {
    document.getElementById('result').innerHTML = 
    "Рахмет, " + name + "! Сізді күтеміз 🎉";
  } else {
    document.getElementById('result').innerHTML = 
    "Атыңызды енгізіңіз";
  }
}
</script>

</body>
</html>
