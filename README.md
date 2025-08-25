# ADA-Calculator
Calculates ADA compliant text height based on the viewing distance and mounting height
<div style="max-width: 420px;background: #222328;color: #FFFFFF;font-family: 'Segoe UI',Helvetica,Arial,sans-serif;padding: 1.5em 2em;border-radius: 16px;box-shadow:0 6px 30px #3335;">
  <h2 style="text-align:center;margin-top:0;">ADA 703.5.5<br>Character Height Calculator</h2>
  <label for="mounting" style="display:block;margin-bottom:.4em;">Mounting Height (inches):</label>
  <input id="mounting" type="number" min="0" max="144"
         style="width:100%;padding:0.5em;font-size:1em;border-radius:6px;border:1px solid #333;margin-bottom:1.1em;">

  <label for="distance" style="display:block;margin-bottom:.4em;">Viewing Distance (inches):</label>
  <input id="distance" type="number" min="0" max="3000"
         style="width:100%;padding:0.5em;font-size:1em;border-radius:6px;border:1px solid #333;margin-bottom:1.7em;">

  <button onclick="calculateADAHeight()" style="display:block;background:#34a853;color:white;font-weight:bold;border:none;border-radius:8px;padding:.7em 0;width:100%;margin-bottom:1.5em;font-size:1em;cursor:pointer;">Calculate</button>

  <div id="result" style="background:#17181b;border-radius:10px;padding:16px 14px;text-align:center; min-height: 3em;"></div>
  <div style="font-size:0.95em;color:#aaa;margin-top:.6em;text-align:center;">
    Based on <a href='https://www.access-board.gov/ada/guides/chapter-7-signs/' style='color:#8ECAF5;' target="_blank" rel="noopener">ADA 703.5.5</a>
  </div>
</div>

<script>
function calculateADAHeight() {
    var m = parseFloat(document.getElementById('mounting').value);
    var v = parseFloat(document.getElementById('distance').value);
    var res = document.getElementById('result');
    if (isNaN(m) || isNaN(v) || m < 40 || m > 144 || v < 0) {
      res.innerHTML = "Enter a mounting height (40–144\") and viewing distance (inches).";
      return;
    }
    var h = "";
    if (m >= 40 && m <= 70) {
        if (v < 72) {
            h = 0.625;
        } else {
            h = 0.625 + ((v - 72) / 12) * 0.125;
        }
    } 
    else if (m > 70 && m <= 120) {
        if (v < 180) {
            h = 2;
        } else {
            h = 2 + ((v - 180) / 12) * 0.125;
        }
    } 
    else if (m > 120 && m <= 144) {
        if (v < 252) {
            h = 3;
        } else {
            h = 3 + ((v - 252) / 12) * 0.125;
        }
    }
    if (h === "") {
        res.innerHTML = "Out of specified range. Check mounting height.";
        return;
    }
    h = Math.round(h*100)/100;
    res.innerHTML = "<b>Minimum Character Height:</b><br><span style='font-size:2em;color:#ffe066'>" + h + "\"</span>";
}
</script>
