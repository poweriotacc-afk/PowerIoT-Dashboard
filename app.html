
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#10233f">
  <title>PowerIoT App</title>
  <link rel="manifest" href="./manifest.json">
  <style>
    body {
      margin: 0;
      min-height: 100vh;
      display: grid;
      place-items: center;
      background: #10233f;
      color: white;
      font-family: Arial, sans-serif;
      text-align: center;
    }
    main { padding: 25px; }
    button {
      padding: 14px 25px;
      border: 0;
      border-radius: 10px;
      background: #1684e8;
      color: white;
      font-weight: bold;
    }
  </style>
</head>
<body>
<main>
  <h1>PowerIoT</h1>
  <p id="status">Checking connection...</p>
  <button onclick="checkConnection()">CHECK AGAIN</button>
</main>

<script>
const ONLINE_DASHBOARD = "./";
const ESP32_DASHBOARD = "http://192.168.4.1/";

async function checkConnection() {
  document.getElementById("status").textContent =
    "Checking internet connection...";

  try {
    const controller = new AbortController();
    const timeout = setTimeout(() => controller.abort(), 4000);

    const response = await fetch(
      "./healthcheck.txt?time=" + Date.now(),
      {
        cache: "no-store",
        signal: controller.signal
      }
    );

    clearTimeout(timeout);

    if (!response.ok) throw new Error("No internet");

    document.getElementById("status").textContent =
      "Internet available. Opening GitHub Dashboard...";

    window.location.replace(ONLINE_DASHBOARD);

  } catch (error) {
    document.getElementById("status").textContent =
      "No internet. Opening ESP32 Dashboard...";

    window.location.replace(ESP32_DASHBOARD);
  }
}

if ("serviceWorker" in navigator) {
  window.addEventListener("load", () => {
    navigator.serviceWorker.register("./service-worker.js")
      .catch(console.error);
  });
}

setTimeout(checkConnection, 2000);
</script>
</body>
</html>
