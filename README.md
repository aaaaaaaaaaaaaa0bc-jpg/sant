<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Тайный Санта 🎅</title>
<style>
  body { font-family: Arial, sans-serif; background: #f0f8ff; text-align: center; padding: 30px 15px; }
  h1 { color: #c41e3a; }
  input, button { font-size: 18px; padding: 12px; border-radius: 8px; border: 1px solid #ccc; margin: 8px 0; width: 90%; max-width: 320px; }
  button { background: #c41e3a; color: white; border: none; cursor: pointer; }
  button:hover { background: #a01830; }
  #result { margin-top: 25px; font-size: 22px; white-space: pre-line; }
  .hidden { display: none; }
  .card { background: white; max-width: 400px; margin: 0 auto; padding: 25px; border-radius: 16px; box-shadow: 0 4px 12px rgba(0,0,0,0.1); }
</style>
</head>
<body>
<div class="card">
  <h1>🎄 Тайный Санта 🎁</h1>

  <div id="step1">
    <p>Введите своё имя, чтобы узнать, кому вы дарите:</p>
    <input id="nameInput" placeholder="Например: Макс" autocomplete="off">
    <br>
    <button onclick="start()">Узнать получателя</button>
    <div id="error" style="color:red; margin-top:10px;"></div>
  </div>

  <div id="step2" class="hidden">
    <p id="hello"></p>
    <p>Готовы узнать, кому дарите подарок?</p>
    <button onclick="reveal()">Показать 🎁</button>
  </div>

  <div id="step3" class="hidden">
    <p id="result"></p>
  </div>
</div>

<script>
const names = {
  1: "Макс",
  2: "Матвей",
  3: "Степа",
  4: "Лариса",
  5: "Геля",
  6: "Вика"
};

const forbidden = { 1: [4], 6: [3] };

// Фиксированное распределение (заранее проверенное)
const pairs = {
  1: 5, // Макс → Геля
  2: 6, // Матвей → Вика
  3: 4, // Степа → Лариса
  4: 2, // Лариса → Матвей
  5: 3, // Геля → Степа
  6: 1  // Вика → Макс
};

let currentUser = null;

function start() {
  const input = document.getElementById('nameInput').value.trim();
  const errorDiv = document.getElementById('error');
  errorDiv.textContent = '';

  // Ищем имя (без учёта регистра)
  let foundId = null;
  for (const id in names) {
    if (names[id].toLowerCase() === input.toLowerCase()) {
      foundId = Number(id);
      break;
    }
  }

  if (!foundId) {
    errorDiv.textContent = 'Такого имени нет в списке. Попробуйте: Макс, Матвей, Степа, Лариса, Геля, Вика.';
    return;
  }

  currentUser = foundId;
  document.getElementById('step1').classList.add('hidden');
  document.getElementById('step2').classList.remove('hidden');
  document.getElementById('hello').textContent = `Привет, ${names[foundId]}!`;
}

function reveal() {
  document.getElementById('step2').classList.add('hidden');
  document.getElementById('step3').classList.remove('hidden');
  const receiver = pairs[currentUser];
  document.getElementById('result').innerHTML =
    `🎁 <b>${names[currentUser]}</b>, вы дарите подарок:<br><br><span style="font-size:32px; color:#c41e3a;">${names[receiver]}</span><br><br><small>Никому не говорите! 🤫</small>`;
}
</script>
</body>
</html># sant