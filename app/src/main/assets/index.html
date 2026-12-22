<!DOCTYPE html>
<html lang="pl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Solar & BMS Monitor</title>
  <style>
    body { background: #0f172a; color: #f8fafc; font-family: sans-serif; padding: 20px; }
    .card { background: #1e293b; border-radius: 12px; padding: 16px; margin-bottom: 16px; }
    h1 { color: #38bdf8; }
    .val { font-size: 1.4em; font-weight: bold; color: #4ade80; }
  </style>
</head>
<body>
  <h1>Solar & BMS Monitor</h1>
  <div class="card">
    <h2>Victron MPPT</h2>
    <p>Moc PV: <span id="pvPower" class="val">--</span> W</p>
    <p>Uzysk dziś: <span id="yield">--</span> kWh</p>
  </div>
  <div class="card">
    <h2>Akumulator WattCycle</h2>
    <p>SoC: <span id="wcSoc" class="val">--</span>%</p>
    <p>Napięcie: <span id="wcVolt">--</span> V</p>
  </div>
  <div class="card">
    <h2>Akumulator Volt Polska</h2>
    <p>SoC: <span id="vpSoc" class="val">--</span>%</p>
    <p>Napięcie: <span id="vpVolt">--</span> V</p>
  </div>
  <script>
    async function refresh() {
      try {
        const res = await fetch('/api/data');
        const data = await res.json();
        document.getElementById('pvPower').textContent = data.victron.pvPowerW;
        document.getElementById('yield').textContent = data.victron.yieldTodayKwh;
        document.getElementById('wcSoc').textContent = data.wattCycle.socPercent;
        document.getElementById('wcVolt').textContent = data.wattCycle.voltageV;
        document.getElementById('vpSoc').textContent = data.voltPolska.socPercent;
        document.getElementById('vpVolt').textContent = data.voltPolska.voltageV;
      } catch (e) {}
    }
    refresh();
    setInterval(refresh, 3000);
  </script>
</body>
</html>
