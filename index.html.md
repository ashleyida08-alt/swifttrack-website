<!DOCTYPE html>  
<html>  
<head>  
  <title>SwiftTrack Thailand</title>  
  <meta name="viewport" content="width=device-width, initial-scale=1.0">  
  <style>  
    body { font-family: Arial; padding: 20px; background: #f5f5f5; }  
    .box { background: white; padding: 20px; border-radius: 10px; }  
    input, button { padding: 10px; width: 100%; margin-top: 10px; }  
    button { background: black; color: white; border: none; }  
  </style>  
</head>  
  
<body>  
  
<div class="box">  
  <h2>📦 Track Your Package</h2>  
  
  <input id="trackInput" placeholder="Enter Tracking ID (e.g TH-001)">  
  <button onclick="track()">Track</button>  
  
  <div id="result" style="margin-top:20px;"></div>  
</div>  
  
<script>  
const database = {  
  "TH-001": {  
    status: "In Transit",  
    location: "Bangkok Warehouse",  
    eta: "April 20, 2026"  
  },  
  "TH-002": {  
    status: "Delivered",  
    location: "Phuket",  
    eta: "Completed"  
  }  
};  
  
function track() {  
  const id = document.getElementById("trackInput").value.trim();  
  const data = database[id];  
  
  if (data) {  
    document.getElementById("result").innerHTML =  
      "<p><b>Status:</b> " + data.status + "</p>" +  
      "<p><b>Location:</b> " + data.location + "</p>" +  
      "<p><b>ETA:</b> " + data.eta + "</p>";  
  } else {  
    document.getElementById("result").innerHTML =  
      "<p style='color:red;'>Tracking ID not found</p>";  
  }  
}  
</script>  
  
</body>  
</html>  
