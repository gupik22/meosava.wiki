<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <title>Валентинка: путь к выдаче</title>
  <style> #stage2{ display:none; } </style>
  <script>
    // Укажите нужную дату активации Stage 2
    const unlockDate = new Date('2026-02-14T00:00:00');
    const now = new Date();
    if (now >= unlockDate) {
      window.addEventListener('DOMContentLoaded', () => {
        document.getElementById('stage1').style.display = 'none';
        document.getElementById('stage2').style.display = 'block';
      });
    }
  </script>
</head>
<body>
  <div id="stage1">
    <h2>Первый шаг готов</h2>
    <p>Сканируй QR и увидишь следующий шаг.</p>
  </div>

  <div id="stage2" style="display:none;">
    <h2>Готово! Инструкция к выдаче</h2>
    <p>Подойди в пункт выдачи и покажи этот код: <strong>YOUR-CODE-123</strong></p>
  </div>
</body>
</html>

