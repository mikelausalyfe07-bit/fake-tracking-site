# fake-tracking-site
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>FastWay Express – Tracking</title>
  <style>
    body { font-family: Arial; background:#f4f6f8; padding:30px }
    .box { background:#fff; padding:20px; max-width:500px; margin:auto; border-radius:8px }
    button { padding:10px 15px; cursor:pointer }
    input { padding:8px; width:100%; margin-top:10px }
    .result { margin-top:15px; font-weight:bold }
  </style>
</head>
<body>

<div class="box">
  <h2>📦 FastWay Express</h2>

  <button onclick="generateCode()">Generate Tracking Code</button>
  <p id="newCode"></p>

  <hr>

  <h3>Track Shipment</h3>
  <input id="trackInput" placeholder="Enter tracking number">
  <button onclick="track()">Track</button>

  <div class="result" id="result"></div>
</div>

<script>
  function generateCode() {
    let code = "FWX" + Math.floor(Math.random() * 1000000000);
    let data = JSON.parse(localStorage.getItem("shipments")) || {};
    data[code] = "In Transit 🚚";
    localStorage.setItem("shipments", JSON.stringify(data));
    document.getElementById("newCode").innerText =
      "Tracking Code Generated: " + code;
  }

  function track() {
    let code = document.getElementById("trackInput").value;
    let data = JSON.parse(localStorage.getItem("shipments")) || {};
    document.getElementById("result").innerText =
      data[code] ? "Status: " + data[code] : "❌ Tracking number not found";
  }
</script>

</body>
</html>
