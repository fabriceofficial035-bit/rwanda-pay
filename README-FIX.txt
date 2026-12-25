CHANCE RWANDA PAY — FIX PACK
=============================

This pack repairs the missing JavaScript and adds the missing PWA files plus the
blue R / yellow sun-ray brand wallpaper.

FILES TO ADD TO THE SAME FOLDER AS index.html:
- script.js
- manifest.json
- icon.svg
- sw.js
- rwanda-pay-wallpaper.png
- brand.css

ONE SMALL EDIT TO index.html:
Find:
  <link rel="stylesheet" href="style.css">
Add this line immediately after it:
  <link rel="stylesheet" href="brand.css">

IMPORTANT:
- This is a simulated demo only. It does not connect to MTN MoMo, Airtel Money,
  banks, cards, or any real payment provider.
- Demo starting balance is 10,000 RWF.
- A simulated send charges a 100 RWF fee.
- The fee split is 15 RWF to Rwanda Pay and 85 RWF to partners, based on the
  100 RWF fee only. These are demo figures, not a real agreement.
- All data is stored locally in this browser/device. It is not secure or shared.

TEST:
1. Open the website after uploading the files.
2. Add demo money, then send to a demo name/ID.
3. Check Activity and export CSV.
4. Create a demo payment request.
5. Try reset from Profile.
