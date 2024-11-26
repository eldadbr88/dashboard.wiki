<!DOCTYPE html>
<html lang="he" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>דשבורד ניהול מודרני</title>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      padding: 0;
      background-color: #f4f6f9;
      color: #333;
      direction: rtl;
    }
    header {
      background: linear-gradient(90deg, #2d89ef, #1e67b7);
      color: white;
      text-align: center;
      padding: 20px;
    }
    header h1 {
      margin: 0;
      font-size: 2.5em;
    }
    .container {
      max-width: 1200px;
      margin: auto;
      padding: 20px;
    }
    .dashboard {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
      gap: 20px;
      margin-top: 20px;
    }
    .card {
      background: white;
      border-radius: 10px;
      box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
    }
    .card-header {
      padding: 15px;
      background: #2d89ef;
      color: white;
      text-align: center;
    }
    .card-body {
      padding: 20px;
    }
    canvas {
      width: 100%;
      height: 300px;
    }
    footer {
      text-align: center;
      padding: 10px;
      background: #2d89ef;
      color: white;
      margin-top: 40px;
    }
    .button {
      display: inline-block;
      margin: 20px;
      padding: 10px 20px;
      background-color: #2d89ef;
      color: white;
      text-decoration: none;
      border-radius: 5px;
      font-size: 1.2em;
    }
    .button:hover {
      background-color: #1e67b7;
    }
  </style>
</head>
<body>
  <header>
    <h1>דשבורד ניהול מודרני</h1>
  </header>

  <div class="container">
    <a href="index.html" class="button">חזור לדף הבית</a>
    <div class="dashboard">
      <div class="card">
        <div class="card-header">התפלגות הכנסות לפי פרויקטים</div>
        <div class="card-body">
          <canvas id="incomeChart"></canvas>
        </div>
      </div>
      <div class="card">
        <div class="card-header">תפוקת קבלנים</div>
        <div class="card-body">
          <canvas id="contractorChart"></canvas>
        </div>
      </div>
      <div class="card">
        <div class="card-header">גרף הוצאות פרויקט</div>
        <div class="card-body">
          <canvas id="expenseChart"></canvas>
        </div>
      </div>
    </div>
  </div>

  <footer>
    <p>&copy; 2024 דשבורד ניהול מודרני</p>
  </footer>

  <script>
    // התפלגות הכנסות לפי פרויקטים
    const incomeCtx = document.getElementById('incomeChart').getContext('2d');
    new Chart(incomeCtx, {
      type: 'pie',
      data: {
        labels: ['רכבת קלה קו ירוק', 'ריבודים', 'הקצב קו כחול', 'הפרדה בין מפלסית נתניה'],
        datasets: [{
          label: 'הכנסות (באלפים)',
          data: [180, 150, 120, 90],
          backgroundColor: ['#ff6384', '#36a2eb', '#ffcd56', '#4bc0c0']
        }]
      }
    });

    // תפוקת קבלנים
    const contractorCtx = document.getElementById('contractorChart').getContext('2d');
    new Chart(contractorCtx, {
      type: 'bar',
      data: {
        labels: ['נאף', 'יזהר', 'נאסר', 'חמודי'],
        datasets: [{
          label: 'שעות עבודה',
          data: [60, 45, 50, 70],
          backgroundColor: '#36a2eb'
        }]
      }
    });

    // גרף הוצאות פרויקט
    const expenseCtx = document.getElementById('expenseChart').getContext('2d');
    new Chart(expenseCtx, {
      type: 'line',
      data: {
        labels: ['ינואר', 'פברואר', 'מרץ', 'אפריל', 'מאי', 'יוני'],
        datasets: [{
          label: 'הוצאות (באלפים)',
          data: [200, 230, 210, 250, 240, 260],
          borderColor: '#ff6384',
          backgroundColor: 'rgba(255, 99, 132, 0.2)',
          fill: true,
          tension: 0.4
        }]
      }
    });
  </script>
</body>
</html>
