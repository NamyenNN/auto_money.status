<!DOCTYPE html>
<html lang="th" class="light">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>สรุปยอดเงิน</title>
  <!-- Google Fonts: Prompt -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Prompt:wght@300;400;500;600;700&display=swap" rel="stylesheet" />
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: { sans: ['Prompt', 'sans-serif'] },
        },
      },
    };
  </script>
  <!-- Chart.js -->
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <style>
    body { font-family: 'Prompt', sans-serif; }
  </style>
</head>
<body class="bg-slate-50 text-slate-800 dark:bg-slate-950 dark:text-slate-100 min-h-screen transition-colors duration-300">

  <div class="max-w-4xl mx-auto px-4 py-8 sm:py-12">
    <!-- Header -->
    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 mb-8">
      <div>
        <h1 class="text-2xl sm:text-3xl font-bold tracking-tight">สรุปยอดเงิน</h1>
        <p class="text-sm text-slate-500 dark:text-slate-400 mt-1 flex items-center gap-2">
          <span id="status-dot" class="inline-block w-2 h-2 rounded-full bg-emerald-500"></span>
          <span id="last-updated">กำลังดึงข้อมูลจาก Google Sheets...</span>
        </p>
      </div>
      <div class="flex items-center gap-2">
        <button id="refresh-btn" onclick="fetchData()" class="px-4 py-2 text-sm font-medium rounded-xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 hover:bg-slate-100 dark:hover:bg-slate-800 transition shadow-sm">
          รีเฟรช
        </button>
        <button id="theme-toggle" onclick="toggleTheme()" class="p-2 rounded-xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 hover:bg-slate-100 dark:hover:bg-slate-800 transition shadow-sm" aria-label="สลับธีม">
          <span id="theme-icon">🌙</span>
        </button>
      </div>
    </div>

    <!-- Summary Cards -->
    <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 mb-8">
      <!-- ยอดเงินรวม -->
      <div class="bg-rose-50 dark:bg-rose-950/30 border border-rose-200/80 dark:border-rose-900/50 rounded-2xl p-5 shadow-sm">
        <p class="text-sm font-medium text-rose-700 dark:text-rose-300">ยอดเงินรวม</p>
        <p id="val-total" class="text-2xl sm:text-3xl font-bold text-rose-900 dark:text-rose-100 mt-2">4,480.00</p>
        <p class="text-xs text-rose-600/80 dark:text-rose-400/80 mt-1">บาท</p>
      </div>

      <!-- ยอดการใช้ -->
      <div class="bg-orange-50 dark:bg-orange-950/30 border border-orange-200/80 dark:border-orange-900/50 rounded-2xl p-5 shadow-sm">
        <p class="text-sm font-medium text-orange-700 dark:text-orange-300">ยอดการใช้</p>
        <p id="val-used" class="text-2xl sm:text-3xl font-bold text-orange-900 dark:text-orange-100 mt-2">566.67</p>
        <p id="pct-used" class="text-xs text-orange-600/80 dark:text-orange-400/80 mt-1">12.65% ของทั้งหมด</p>
      </div>

      <!-- คงเหลือ -->
      <div class="bg-amber-50 dark:bg-amber-950/30 border border-amber-200/80 dark:border-amber-900/50 rounded-2xl p-5 shadow-sm">
        <p class="text-sm font-medium text-amber-700 dark:text-amber-300">คงเหลือ</p>
        <p id="val-remain" class="text-2xl sm:text-3xl font-bold text-amber-900 dark:text-amber-100 mt-2">3,913.33</p>
        <p id="pct-remain" class="text-xs text-amber-600/80 dark:text-amber-400/80 mt-1">87.35% ของทั้งหมด</p>
      </div>
    </div>

    <!-- Chart & Progress -->
    <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
      <!-- Donut Chart -->
      <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl p-6 shadow-sm flex flex-col items-center justify-center">
        <h2 class="text-base font-semibold self-start mb-4">สัดส่วนการใช้จ่าย</h2>
        <div class="relative w-56 h-56">
          <canvas id="budgetChart"></canvas>
        </div>
      </div>

      <!-- Progress Bar Detail -->
      <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl p-6 shadow-sm flex flex-col justify-center">
        <h2 class="text-base font-semibold mb-4">ภาพรวมงบประมาณ</h2>

        <div class="space-y-5">
          <div>
            <div class="flex justify-between text-sm mb-2">
              <span class="text-slate-600 dark:text-slate-400">ใช้ไปแล้ว</span>
              <span id="bar-used-text" class="font-semibold">12.65%</span>
            </div>
            <div class="w-full h-3 bg-slate-100 dark:bg-slate-800 rounded-full overflow-hidden">
              <div id="bar-used" class="h-full bg-orange-400 rounded-full transition-all duration-700" style="width: 12.65%"></div>
            </div>
          </div>

          <div>
            <div class="flex justify-between text-sm mb-2">
              <span class="text-slate-600 dark:text-slate-400">คงเหลือ</span>
              <span id="bar-remain-text" class="font-semibold">87.35%</span>
            </div>
            <div class="w-full h-3 bg-slate-100 dark:bg-slate-800 rounded-full overflow-hidden">
              <div id="bar-remain" class="h-full bg-amber-400 rounded-full transition-all duration-700" style="width: 87.35%"></div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>

  <script>
    const GID = "826183260";
    const DATA_SOURCE_URL = `https://docs.google.com/spreadsheets/d/1MDwWx66vKftY9w1DCZ97lPmlZMyx-8e59oZZO4tPjWk/export?format=csv&gid=${GID}`;
    const AUTO_REFRESH_MS = 30000; // อัปเดตทุก 30 วินาที

    const DEFAULT_DATA = { total: 4480, used: 566.67, remain: 3913.33 };
    let chart;

    function formatMoney(num) {
      return Number(num || 0).toLocaleString("th-TH", {
        minimumFractionDigits: 2,
        maximumFractionDigits: 2,
      });
    }

    function parseCSVLine(line) {
      const result = [];
      let current = "";
      let inQuotes = false;
      for (let i = 0; i < line.length; i++) {
        const ch = line[i];
        if (ch === '"') {
          inQuotes = !inQuotes;
        } else if (ch === "," && !inQuotes) {
          result.push(current.trim());
          current = "";
        } else {
          current += ch;
        }
      }
      result.push(current.trim());
      return result;
    }

    function updateDashboard(total, used, remain) {
      total = Number(total) || 0;
      used = Number(used) || 0;
      remain = remain !== undefined ? Number(remain) : Math.max(total - used, 0);

      const usedPct = total > 0 ? (used / total) * 100 : 0;
      const remainPct = total > 0 ? (remain / total) * 100 : 0;

      document.getElementById("val-total").textContent = formatMoney(total);
      document.getElementById("val-used").textContent = formatMoney(used);
      document.getElementById("val-remain").textContent = formatMoney(remain);

      document.getElementById("pct-used").textContent = `${usedPct.toFixed(2)}% ของทั้งหมด`;
      document.getElementById("pct-remain").textContent = `${remainPct.toFixed(2)}% ของทั้งหมด`;

      document.getElementById("bar-used-text").textContent = `${usedPct.toFixed(2)}%`;
      document.getElementById("bar-remain-text").textContent = `${remainPct.toFixed(2)}%`;
      document.getElementById("bar-used").style.width = `${Math.min(usedPct, 100)}%`;
      document.getElementById("bar-remain").style.width = `${Math.min(remainPct, 100)}%`;

      updateChart(used, Math.max(remain, 0));
    }

    function updateChart(used, remain) {
      const ctx = document.getElementById("budgetChart").getContext("2d");
      const isDark = document.documentElement.classList.contains("dark");
      const textColor = isDark ? "#cbd5e1" : "#475569";

      if (chart) {
        chart.data.datasets[0].data = [used, remain];
        chart.options.plugins.legend.labels.color = textColor;
        chart.update();
        return;
      }

      chart = new Chart(ctx, {
        type: "doughnut",
        data: {
          labels: ["ยอดการใช้", "คงเหลือ"],
          datasets: [{
            data: [used, remain],
            backgroundColor: ["#fb923c", "#fbbf24"],
            borderWidth: 0,
            hoverOffset: 6,
          }],
        },
        options: {
          responsive: true,
          maintainAspectRatio: true,
          cutout: "68%",
          plugins: {
            legend: {
              position: "bottom",
              labels: {
                color: textColor,
                font: { family: "Prompt", size: 12 },
                padding: 16,
                usePointStyle: true,
              },
            },
            tooltip: {
              callbacks: {
                label: (context) => ` ${context.label}: ${formatMoney(context.raw)} บาท`,
              },
            },
          },
        },
      });
    }

    function setStatus(text, isError = false) {
      document.getElementById("last-updated").textContent = text;
      const dot = document.getElementById("status-dot");
      dot.className = `inline-block w-2 h-2 rounded-full ${isError ? "bg-rose-500" : "bg-emerald-500"}`;
    }

    async function fetchData() {
      const btn = document.getElementById("refresh-btn");
      btn.disabled = true;
      btn.textContent = "กำลังโหลด...";

      try {
        const res = await fetch(`${DATA_SOURCE_URL}&t=${Date.now()}`);
        if (!res.ok) throw new Error(`HTTP ${res.status}`);

        const csvText = await res.text();
        const rows = csvText.split(/\r?\n/).map(parseCSVLine);

        let total = 0, used = 0, remain = 0;

        rows.forEach((cols) => {
          for (let i = 0; i < cols.length - 1; i++) {
            const label = (cols[i] || "").trim();
            const val = parseFloat((cols[i + 1] || "0").replace(/,/g, "").trim());
            if (isNaN(val)) continue;

            if (label.includes("ยอดเงินรวม")) total = val;
            if (label.includes("ยอดการใช้")) used = val;
            if (label.includes("คงเหลือ")) remain = val;
          }
        });

        updateDashboard(total, used, remain);
        const timeStr = new Date().toLocaleTimeString("th-TH");
        setStatus(`อัปเดตล่าสุดเมื่อ ${timeStr}`);
      } catch (err) {
        console.error(err);
        setStatus("ดึงข้อมูลไม่สำเร็จ (เช็กการตั้งค่าแชร์ไฟล์เป็น Public)", true);
      } finally {
        btn.disabled = false;
        btn.textContent = "รีเฟรช";
      }
    }

    function toggleTheme() {
      const html = document.documentElement;
      const isDark = html.classList.toggle("dark");
      document.getElementById("theme-icon").textContent = isDark ? "☀️" : "🌙";
      localStorage.setItem("theme", isDark ? "dark" : "light");
      if (chart) {
        chart.options.plugins.legend.labels.color = isDark ? "#cbd5e1" : "#475569";
        chart.update();
      }
    }

    // Load saved theme
    if (localStorage.getItem("theme") === "dark") {
      document.documentElement.classList.add("dark");
      document.getElementById("theme-icon").textContent = "☀️";
    }

    // Initial load & auto refresh
    updateDashboard(DEFAULT_DATA.total, DEFAULT_DATA.used, DEFAULT_DATA.remain);
    fetchData();
    setInterval(fetchData, AUTO_REFRESH_MS);
  </script>
</body>
</html>
