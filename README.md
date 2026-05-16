<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Мой проект</title>

  <style>
    body{
      margin:0;
      font-family: Arial, sans-serif;
      background:#0f172a;
      color:white;
    }

    .container{
      max-width:900px;
      margin:auto;
      padding:40px;
    }

    h1{
      font-size:48px;
      color:#38bdf8;
    }

    .card{
      background:#1e293b;
      padding:25px;
      border-radius:20px;
      margin-top:20px;
    }

    a{
      color:#38bdf8;
    }

    img{
      width:100%;
      border-radius:15px;
      margin-top:15px;
    }

    .btn{
      display:inline-block;
      background:#38bdf8;
      color:black;
      padding:12px 20px;
      border-radius:12px;
      text-decoration:none;
      font-weight:bold;
      margin-top:15px;
    }
  </style>
</head>
<body>

  <div class="container">

    <h1>Мой проект</h1>

    <div class="card">
      <h2>О проекте</h2>
      <p>
        Здесь напиши что делает твой проект.
      </p>
    </div>

    <div class="card">
      <h2>Цель проекта</h2>
      <p>
        Например: создать удобное приложение/игру/сайт.
      </p>
    </div>

    <div class="card">
      <h2>Технологии</h2>
      <ul>
        <li>HTML</li>
        <li>CSS</li>
        <li>JavaScript</li>
      </ul>
    </div>

    <div class="card">
      <h2>Скриншоты</h2>

      <img src="https://via.placeholder.com/800x400"
           alt="Скриншот проекта">
    </div>

    <div class="card">
      <h2>Ссылка на проект</h2>

      <a class="btn" href="#">
        Открыть проект
      </a>
    </div>

    <div class="card">
      <h2>Автор</h2>
      <p>Твоё имя</p>
    </div>

  </div>

</body>
</html>
