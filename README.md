<!DOCTYPE html>
<html>
<head>
  <title>Chirag Coin - Home</title>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <script src="https://unpkg.com/lightweight-charts@3.8.0/dist/lightweight-charts.standalone.production.js"></script>
  <link href="https://cdnjs.cloudflare.com/ajax/libs/cropperjs/1.5.13/cropper.min.css" rel="stylesheet"/>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/cropperjs/1.5.13/cropper.min.js"></script>
  <style>
    body { margin: 0; background: #000; color: #fff; font-family: Arial, sans-serif; }
    .topbar { background: #111; display: flex; justify-content: space-between; align-items: center; padding: 10px 15px; }
    .menu-icon { font-size: 22px; cursor: pointer; }
    .profit { font-size: 18px; font-weight: bold; }
    .profile-pic { width: 32px; height: 32px; border-radius: 50%; cursor: pointer; }
    .dropdown { display: none; position: absolute; top: 50px; left: 10px; background: #222; border: 1px solid #444; z-index: 1000; border-radius: 5px; overflow: hidden; width: 270px; }
    .dropdown a { display: block; padding: 10px 15px; color: #fff; text-decoration: none; border-bottom: 1px solid #333;}
    .dropdown a:hover { background: #333; }
    .modal { display: none; position: fixed; top: 80px; right: 10px; background: #222; border: 1px solid #444; padding: 15px; z-index: 1000; border-radius: 5px; width: 250px;}
    .modal input, .modal button { width: 100%; margin-top: 10px; padding: 8px; border-radius: 5px; border: none;}
    #ohlcVal { padding:12px 0 8px 20px; font-size:17px; }
    #chart { height: 460px; width: 100%; }
    .bottom-bar { position: fixed; bottom: 0; width: 100%; background: #111; display: flex; justify-content: center; align-items: center; padding: 10px 15px; z-index: 100; gap: 20px;}
    .bottom-bar button { padding: 10px 20px; font-size: 16px; border: none; border-radius: 5px; color: #fff;}
    .sell { background: red; }
    .buy { background: green; }
    .qty { background: #000; color: #fff; border: 1px solid #555; border-radius: 5px; padding: 8px; width: 80px; text-align: center;}
    #cropModal { display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.8); justify-content: center; align-items: center; z-index: 10000;}
    #cropContainer { background: #222; padding: 15px; border-radius: 10px; text-align: center; max-width: 90%; max-height: 90%;}
    #cropContainer img { max-width: 100%; max-height: 60vh; margin-bottom: 10px;}
    #cropContainer button { margin: 5px; padding: 8px 15px; font-size: 16px;}
    #adminPage { display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: #000; z-index: 9999; overflow-y: auto; padding: 20px;}
    #adminPage h2 { color: #0f0; }
    .admin-box { background: #111; padding: 20px; border-radius: 10px; max-width: 1000px; margin: auto;}
    input, button { padding: 10px; margin: 5px; border: none; border-radius: 5px; font-size: 14px;}
    input { background: #222; color: #fff; width: 80px;}
    button { background: #0f0; color: #000; font-weight: bold; cursor: pointer;}
    table { width: 100%; margin-top: 10px; border-collapse: collapse;}
    th, td { border: 1px solid #444; padding: 6px; text-align: center;}
    th { background: #222;}
    .section-buttons button { background: #333; color: #fff; width: 24%; margin-right: 1%; }
    .section-buttons button.active { background: #0f0; color: #000;}
    .card { background: #222; padding: 10px; border-radius: 8px; margin-bottom: 12px;}
    .cancel { background: red !important; color: white;}
    img { border-radius: 50%; }
    .admin-screenshot { width:90px !important; height:90px !important; border-radius:10px !important; border:2px solid #555; cursor:pointer;}
    .history-modal { display:none; position:fixed; top:50px; left:50%; transform:translateX(-50%); background:#222; border:1px solid #444; border-radius:10px; width:94%; max-width:420px; z-index:2000; max-height:75vh; overflow-y:auto; padding:15px; }
    .history-modal h3 { color:#0f0; margin-bottom:6px; }
    .history-modal .close { float:right; background:#f00;color:#fff;font-weight:bold;border-radius:4px;font-size:14px;width:32px;margin:-8px -8px 0 0; }
    .history-list { font-size:15px; margin-bottom:8px; color:#9fd;}
    .admin-range-box { background:#191919; border-radius:8px; margin-bottom:14px; padding:12px 9px;}
    .mini-metrics { margin:0 0 16px 0; color: #fcf; }
    .mini-metrics p { margin:4px 0 0 0;}
  </style>
</head>
<body>
  <div class="topbar">
    <div class="menu-icon" onclick="handleDotTap()">⋮</div>
    <div class="profit" id="walletBalanceText">Wallet: ₹0.00</div>
    <img id="mainProfile" class="profile-pic" src="https://cdn-icons-png.flaticon.com/512/3135/3135715.png" onclick="openProfile()" />
  </div>
  <div class="dropdown" id="menuDropdown">
    <a href="#" onclick="openWelcome()">👋 Welcome, Chirag Coin</a>
    <a href="#">💰 Wallet: ₹<span id="wallet">1000</span></a>
    <a href="#" onclick="openDepositModal()">📥 Deposit</a>
    <a href="#" onclick="toggleWithdraw()">📤 Withdraw</a>
    <a href="#" onclick="openHistoryModal()">📜 History</a>
  </div>
  <div class="modal" id="depositModal">
    <h4>💵 Deposit</h4>
    <button onclick="window.open('https://razorpay.me/@atalkumarpoultryfarming','_blank')">Add Money (Razorpay)</button>
    <button onclick="showConfirmDeposit()">Confirm Deposit</button>
    <button onclick="closeDeposit()">Close</button>
  </div>
  <div class="modal" id="confirmDepositModal">
    <h4>📝 Confirm Deposit</h4>
    <input id="depUID" placeholder="UTR / Transaction ID">
    <input id="depAmount" type="number" placeholder="Amount">
    <input type="file" id="depScreenshot" accept="image/*">
    <button onclick="submitDepositRequest()">Send Request</button>
    <button onclick="closeConfirmDeposit()">Close</button>
  </div>
  <div class="modal" id="profileModal">
    <center>
      <img id="profileImage" src="https://cdn-icons-png.flaticon.com/512/3135/3135715.png"
           width="80" style="border-radius: 50%; margin:10px; cursor:pointer;"
           onclick="document.getElementById('fileInput').click()" />
    </center>
    <p><strong>Name:</strong> Chirag Coin</p>
    <p><strong>UID:</strong> CC938282</p>
    <p><strong>Mobile:</strong> +91-9876543210</p>
    <p><strong>Email:</strong> chiragcoin@example.com</p>
    <!-- REFER & EARN Section START -->
    <p><strong>Refer & Earn:</strong></p>
    <div style="background:#111;padding:8px;border-radius:7px;margin-bottom:10px;">
      <input id="referLink" type="text" value="" style="width:75%;background:#191919;color:#0f0;margin-right:5px;" readonly />
      <button onclick="copyReferLink()">Copy</button>
      <small style="color:#fcf;display:block;margin-top:7px;">Share this link. You get <b>10% on 1st</b>, <b>5% on 2nd</b>, <b>2% (3rd–10th)</b>, <b>1% lifetime</b> deposit rewards!</small>
    </div>
    <!-- REFER & EARN Section END -->
    <button onclick="closeProfile()">Close</button>
    <button onclick="logout()">Logout</button>
  </div>
  <input type="file" id="fileInput" accept="image/*" style="display:none;" onchange="openCropper(event)" />
  <div id="cropModal">
    <div id="cropContainer">
      <img id="cropImage" />
      <br>
      <button onclick="cropAndSave()">Save</button>
      <button onclick="closeCrop()">Cancel</button>
    </div>
  </div>
  <div class="modal" id="withdrawModal">
    <h4>💸 Withdraw Request</h4>
    <input id="bankName" placeholder="Bank Name">
    <input id="accNumber" placeholder="Account Number">
    <input id="ifsc" placeholder="IFSC Code">
    <input id="holderName" placeholder="Account Holder Name">
    <input id="withdrawAmount" type="number" placeholder="Amount (Min ₹500)">
    <button onclick="submitWithdrawRequest()">Submit Request</button>
    <button onclick="closeWithdrawModal()">Close</button>
  </div>
  <div id="adminPage">
    <div class="admin-box" id="loginBox">
      <h2>🔐 Admin Login</h2>
      <input type="password" id="adminPass" placeholder="Enter Password" />
      <button onclick="login()">Login</button>
    </div>
    <div class="admin-box" id="panelBox" style="display:none;">
      <h2>🛠️ Admin Panel</h2>
      <button onclick="closeAdminPanel()" style="background:#f00; color:#fff; margin-bottom: 15px;">❌ Close Admin Panel</button>
      <div class="section-buttons">
        <button onclick="showSection('withdraw')" class="active">💸 Withdraw</button>
        <button onclick="showSection('deposit')">💹 Deposits</button>
        <button onclick="showSection('users')">👥 Users</button>
        <button onclick="showSection('price')">💰 Coin Price</button>
      </div>
      <div id="dataSection"></div>
    </div>
  </div>
  <div class="modal" id="welcomeModal">
    <h4>👤 Your Portfolio</h4>
    <p><strong>Total Coins:</strong> <span id="userCoins">0</span></p>
    <p><strong>Live Price:</strong> ₹<span id="livePrice">0.00</span></p>
    <input type="number" id="modalQty" class="qty" min="1" value="1" />
    <button class="buy" onclick="modalBuy()">BUY</button>
    <button class="sell" onclick="modalSell()">SELL</button>
    <button onclick="closeWelcome()">Close</button>
  </div>
  <div class="history-modal" id="historyModal">
    <button onclick="closeHistoryModal()" class="close">×</button>
    <h3>Transaction History</h3>
    <div id="depositHistoryBox"></div>
  </div>
  <div id="ohlcVal"></div>
  <div id="chart"></div>
  <div class="bottom-bar">
    <button class="sell" onclick="sell()">SELL</button>
    <input type="number" id="qty" class="qty" min="1" value="1" />
    <button class="buy" onclick="buy()">BUY</button>
  </div>
<script>
// --- All script as per prior file, with Refer & Earn additions:

let todayBuy=0, todaySell=0, todayDate=new Date().toDateString();
function resetDailyCountersIfNeeded(){let now=new Date().toDateString();
if(now!==todayDate){todayBuy=0;todaySell=0;todayDate=now;} }
function updateTodayDisplay() {
  let b=document.getElementById("todayBuy"),
      s=document.getElementById("todaySell"),
      h=document.getElementById("totalQtyDisplay");
  b && (b.innerText=todayBuy);
  s && (s.innerText=todaySell);
  h && (h.innerText=totalQty);
}
let adminLow=20, adminHigh=80;
const chart=LightweightCharts.createChart(document.getElementById('chart'),{height:460,layout:{background:{color:'#000'},textColor:'#fff'},grid:{vertLines:{color:'#222'},horzLines:{color:'#222'}},rightPriceScale:{scaleMargins:{top:0.2,bottom:0.2}},timeScale:{timeVisible:true,secondsVisible:false}});
const priceSeries=chart.addLineSeries({color:'#4af0ff',lineWidth:2});
let priceData=[],price=25,now=Math.floor(Date.now()/1000);
for(let i=49;i>=0;i--){price+=(Math.random()-0.45)*0.9;price=Math.max(adminLow,Math.min(adminHigh,price));
priceData.unshift({time:now-i*1,value:Number(price.toFixed(5))});}
priceSeries.setData(priceData);
setInterval(()=>{let lastPrice=priceData[priceData.length-1].value;resetDailyCountersIfNeeded();
let nextPrice=lastPrice+(Math.random()-0.45)*0.9;nextPrice=Math.max(adminLow,Math.min(adminHigh,nextPrice));
let nextData={time:priceData[priceData.length-1].time+1,value:Number(nextPrice.toFixed(5))};
priceData.push(nextData);if(priceData.length>1000)priceData.shift();priceSeries.setData(priceData);updateLatestPrice();
},1000);
function updateLatestPrice(){const x=priceData[priceData.length-1];document.getElementById("ohlcVal").innerHTML=`<b>₹${x.value.toFixed(5)}</b>`;}
updateLatestPrice();
chart.subscribeCrosshairMove(function(param){
if(param&&param.seriesPrices&&param.seriesPrices.get(priceSeries)){let value=param.seriesPrices.get(priceSeries);
document.getElementById("ohlcVal").innerHTML=`<b>₹${value.toFixed(5)}</b>`;}else updateLatestPrice();});
let wallet=1000,avgBuyPrice=0,totalQty=0,tapCount=0,tapTimer;
let depositRequests=[],withdrawRequests=[];
// DEMO: all users with live wallet and coin info; 1 user for now
let users=[{name:"Chirag",photo:"https://i.pravatar.cc/150?u=chirag",uid:"CC938282",email:"chiragcoin@example.com",mobile:"9876543210",wallet:wallet,heldCoins:()=>totalQty}]; // heldCoins live function

function updateUI(){document.getElementById("wallet").innerText=wallet.toFixed(2);document.getElementById("walletBalanceText").innerText=`Wallet: ₹${wallet.toFixed(2)}`;}
function buy(){resetDailyCountersIfNeeded();
const qty=parseInt(document.getElementById('qty').value);
if(!qty||qty<1){alert("Enter a valid quantity.");return;}
const price=priceData[priceData.length-1].value;
const fee=5*qty,total=price*qty+fee;
if(wallet>=total){wallet-=total;avgBuyPrice=((avgBuyPrice*totalQty)+(price*qty))/(totalQty+qty);totalQty+=qty;todayBuy+=qty;
updateUI();updateTodayDisplay();alert(`Bought ${qty} coin at ₹${price} (+₹${fee} fee).`);}
else alert("Not enough balance");}
function sell(){resetDailyCountersIfNeeded();
const qty=parseInt(document.getElementById('qty').value);
if(!qty||qty<1){alert("Enter a valid quantity.");return;}if(qty>totalQty)return alert("Not enough coins");
const price=priceData[priceData.length-1].value;const fee=5*qty;
wallet+=price*qty-fee;totalQty-=qty;todaySell+=qty;updateUI();updateTodayDisplay();alert(`Sold ${qty} coin at ₹${price} (-₹${fee} fee).`);}
function handleDotTap(){const menu=document.getElementById("menuDropdown");
menu.style.display=menu.style.display==="block"?"none":"block";tapCount++;clearTimeout(tapTimer);
tapTimer=setTimeout(()=>tapCount=0,2000);if(tapCount===8){tapCount=0;document.getElementById("adminPage").style.display="block";}}
function openDepositModal(){document.getElementById("depositModal").style.display="block";}
function closeDeposit(){document.getElementById("depositModal").style.display="none";}
function showConfirmDeposit(){closeDeposit();document.getElementById("confirmDepositModal").style.display="block";}
function closeConfirmDeposit(){document.getElementById("confirmDepositModal").style.display="none";}

// ========== REFER & EARN SUPPORT DATA ========== //

let myUID = "CC938282"; // Static for this demo user/page
let currentUserUID = myUID; // For demo, only chiragcoin user active

// Simulated userData: add for every user that joins
let userData = {
  "CC938282": {referrals: [], referredBy: null, deposits: [], wallet: wallet}
  // More users can be dynamically added here as per registration logic if you extend it
};

// On registration (EXTEND if user signs up via a refer link!)
function registerNewUser(name, email) {
  let urlParams = new URLSearchParams(window.location.search);
  let refUID = urlParams.get('ref');
  let newUID = "UID" + Math.floor(Math.random() * 90000 + 10000);
  userData[newUID] = {referrals: [], referredBy: refUID, deposits: [], wallet: 0};
  if (refUID && userData[refUID]) { userData[refUID].referrals.push(newUID); }
  currentUserUID = newUID;
}

function submitDepositRequest() {
  const uid = document.getElementById("depUID").value.trim();
  const amount = Number(document.getElementById("depAmount").value);
  const scfile = document.getElementById("depScreenshot").files[0];
  if (!uid || isNaN(amount) || amount <= 0 || !scfile) {
    alert("All fields & screenshot required!");
    return;
  }
  const reader = new FileReader();
  reader.onload = function(e) {
    depositRequests.push({utr: uid, amount, screenshot: e.target.result, status: "Pending", date: new Date().toLocaleString(), depositorUID: currentUserUID});
    // Track for referral logic (if this user is referred)
    if (userData[currentUserUID]) userData[currentUserUID].deposits.push(amount);
    closeConfirmDeposit();
    alert("Deposit request sent!");
  };
  reader.readAsDataURL(scfile);
}

function approveDeposit(i){
  wallet+=depositRequests[i].amount;updateUI();
  const req = depositRequests[i];
  depositRequests[i].status="Confirmed";
  depositRequests[i].confirmedDate=new Date().toLocaleString();

  // === Refer & Earn Logic ===
  if (req.depositorUID && userData[req.depositorUID]) {
    let referredByUID = userData[req.depositorUID].referredBy;
    if (referredByUID && userData[referredByUID]) {
      let n = userData[req.depositorUID].deposits.length;  // which deposit number?
      let perc = n === 1 ? 0.10 : (n === 2 ? 0.05 : (n >= 3 && n <= 10 ? 0.02 : 0.01));
      let reward = req.amount * perc;
      if (reward > 0) {
        userData[referredByUID].wallet = (userData[referredByUID].wallet || 0) + reward;
        alert("Referral reward! " + referredByUID + " got ₹" + reward.toFixed(2));
      }
    }
  }
  showSection('deposit');
  alert("Deposit approved!");
}
// === END Refer & Earn logic ===

function toggleWithdraw(){document.getElementById("withdrawModal").style.display="block";}
function submitWithdrawRequest(){const bank=document.getElementById("bankName").value.trim(),
acc=document.getElementById("accNumber").value.trim(),ifsc=document.getElementById("ifsc").value.trim(),
holder=document.getElementById("holderName").value.trim(),amount=Number(document.getElementById("withdrawAmount").value);
if(!bank||!acc||!ifsc||!holder||isNaN(amount)||amount<500)return alert("Fill fields. Min ₹500.");
if(wallet<amount)return alert("Not enough balance.");wallet-=amount;
withdrawRequests.push({bank,acc,ifsc,holder,amount,status:"Pending",date:new Date().toLocaleString()});
updateUI();closeWithdrawModal();alert("Withdraw request submitted.");}
function closeHistoryModal(){document.getElementById("historyModal").style.display="none";}
function openHistoryModal(){let box=document.getElementById("depositHistoryBox");box.innerHTML="";
if(depositRequests.length>0){box.innerHTML+="<h4>Deposits</h4>";depositRequests.slice().reverse().forEach(r=>{
let color=r.status==="Pending"?"#f90":r.status==="Confirmed"?"#0f0":"#f00";
box.innerHTML+=`<div class='history-list'><b>Amount:</b> ₹${r.amount}<br><b>UTR:</b> <span style="color:#6ff">${r.utr}</span><br>
<b>Date:</b> <span style="color:#fe9">${r.date}</span><br><b>Status:</b> <span style="color:${color}">${r.status}</span>
${r.status==="Confirmed"?`<br><b>Confirm Date:</b> <span style="color:#0f0">${r.confirmedDate||""}</span>`:""}</div>`;});}
if(withdrawRequests.length>0){box.innerHTML+="<h4>Withdrawals</h4>";withdrawRequests.slice().reverse().forEach(r=>{let color=r.status==="Pending"?"#f90":r.status==="Confirmed"?"#0f0":"#f00";
box.innerHTML+=`<div class='history-list'><b>Amount:</b> ₹${r.amount}<br><b>Account:</b> <span style="color:#6ff">${r.acc}</span><br>
<b>Bank:</b> ${r.bank}<br><b>Date:</b> <span style="color:#fe9">${r.date}</span><br>
<b>Status:</b> <span style="color:${color}">${r.status}</span>${r.status==="Confirmed"?`<br><b>Confirm Date:</b> <span style="color:#0f0">${r.confirmedDate||""}</span>`:""}</div>`;});}
if(!box.innerHTML)box.innerHTML="<div class='history-list'>No History</div>";document.getElementById("historyModal").style.display="block";}
function openProfile(){
  document.getElementById("profileModal").style.display="block";
  // REFER LINK update 
  let base = location.origin + location.pathname;
  document.getElementById("referLink").value = `${base}?ref=${myUID}`;
}
function closeProfile(){document.getElementById("profileModal").style.display="none";}
function copyReferLink() {
  let inp = document.getElementById("referLink");
  inp.select(); inp.setSelectionRange(0, 9999); document.execCommand("copy");
  alert("Referral link copied!");
}
let cropper;
function openCropper(event){const file=event.target.files[0];if(!file)return;
const img=document.getElementById("cropImage");img.src=URL.createObjectURL(file);
document.getElementById("cropModal").style.display="flex";
setTimeout(()=>{cropper=new Cropper(img,{aspectRatio:1,viewMode:1,autoCropArea:1});},100);}
function cropAndSave(){const canvas=cropper.getCroppedCanvas({width:200,height:200});
const dataURL=canvas.toDataURL("image/png");localStorage.setItem("profileImg",dataURL);
document.getElementById("profileImage").src=dataURL;document.getElementById("mainProfile").src=dataURL;
cropper.destroy();document.getElementById("cropModal").style.display="none";}
function closeCrop(){cropper.destroy();document.getElementById("cropModal").style.display="none";}
function openWelcome(){const latest=priceData[priceData.length-1].value;
document.getElementById("livePrice").innerText=latest.toFixed(5);
document.getElementById("userCoins").innerText=totalQty;
document.getElementById("modalQty").value=1;document.getElementById("welcomeModal").style.display="block";}
function closeWelcome(){document.getElementById("welcomeModal").style.display="none";}
function modalBuy(){document.getElementById("qty").value=document.getElementById("modalQty").value;buy();openWelcome();}
function modalSell(){document.getElementById("qty").value=document.getElementById("modalQty").value;sell();openWelcome();}
function logout(){localStorage.clear();window.location.reload();}
function login(){const pass=document.getElementById("adminPass").value;
if(pass==="Akrs@8395"){document.getElementById("loginBox").style.display="none";
document.getElementById("panelBox").style.display="block";showSection('withdraw');}
else alert("Wrong Password");}
function showSection(type){
document.querySelectorAll(".section-buttons button").forEach(btn=>btn.classList.remove("active"));
if(type==="withdraw")document.querySelectorAll(".section-buttons button")[0].classList.add("active");
if(type==="deposit")document.querySelectorAll(".section-buttons button")[1].classList.add("active");
if(type==="users")document.querySelectorAll(".section-buttons button")[2].classList.add("active");
if(type==="price")document.querySelectorAll(".section-buttons button")[3].classList.add("active");
const box=document.getElementById("dataSection");box.innerHTML="";
if(type==="withdraw"){
  if(withdrawRequests.filter(x=>x.status==="Pending").length===0){box.innerHTML="<p>📭 No withdraw requests</p>";}
  else{withdrawRequests.forEach((r,i)=>{if(r.status!=="Pending")return;box.innerHTML+=`
    <div class="card"><p><strong>Bank:</strong> ${r.bank}</p>
    <p><strong>Account No:</strong> ${r.acc}</p>
    <p><strong>IFSC:</strong> ${r.ifsc}</p>
    <p><strong>Holder:</strong> ${r.holder}</p>
    <p><strong>Amount:</strong> ₹${r.amount}</p>
    <button onclick="approve(${i})">✅ Approve</button> <button class="cancel" onclick="cancel(${i})">❌ Reject</button>
    </div>`;});}}
if(type==="deposit"){
  if(depositRequests.filter(x=>x.status==="Pending").length===0){box.innerHTML="<p>📭 No deposit requests</p>";}
  else{depositRequests.forEach((req,idx)=>{if(req.status!=="Pending")return;box.innerHTML+=`
    <div class="card">
      <p><strong>Name:</strong> Chirag Coin</p>
      <p><strong>UTR:</strong> ${req.utr}</p>
      <p><strong>Amount:</strong> ₹${req.amount}</p>
      <p><strong>Screenshot:</strong><br>
        <img src="${req.screenshot}" alt="screenshot" class="admin-screenshot" onclick="openProfileImage('${req.screenshot}')">
      </p>
      <button onclick="approveDeposit(${idx})">✅ Approve</button>
      <button class="cancel" onclick="rejectDeposit(${idx})">❌ Reject</button>
    </div>
    `;});}}
if(type==="users"){
  users.forEach(user=>{
    box.innerHTML+=`
      <div class="card">
        <p><strong>Name:</strong> ${user.name}</p>
        <p><strong>UID:</strong> ${user.uid}</p>
        <p><strong>Email:</strong> ${user.email}</p>
        <p><strong>Mobile:</strong> ${user.mobile}</p>
        <p><strong>Wallet:</strong> ₹${wallet}</p>
        <p><strong>Held Coins:</strong> ${totalQty}</p>
        <p><strong>Photo:</strong><br>
          <img src="${user.photo}" alt="Profile" class="admin-screenshot" onclick="openProfileImage('${user.photo}')" style="cursor:pointer;width:60px;height:60px;">
        </p>
        <button onclick="adminLoginAs('${user.uid}')">Login as User</button>
      </div>
    `;});
}
if(type==="price"){
  box.innerHTML=`
    <div class="admin-range-box">
      <label>Price Low: <input id="adminLowInput" type="number" value="${adminLow}" style="width:70px;margin-left:5px;" /></label><br>
      <label>Price High: <input id="adminHighInput" type="number" value="${adminHigh}" style="width:70px;margin-left:2px;" /></label><br>
      <button onclick="updatePriceRange()">Update Range</button>
    </div>
    <div class="mini-metrics">
      <p>Coins Bought Today: <span id="todayBuy">${todayBuy}</span></p>
      <p>Coins Sold Today: <span id="todaySell">${todaySell}</span></p>
      <p>Total Held Coins: <span id="totalQtyDisplay">${totalQty}</span></p>
    </div>
    <p style="color:#fe9;font-size:13px">The price shown in chart will always stay within this High/Low range.
      Today's counters reset automatically every new day.</p>
  `;updateTodayDisplay();
}}
function updatePriceRange(){
  adminLow=parseFloat(document.getElementById("adminLowInput").value)||adminLow;
  adminHigh=parseFloat(document.getElementById("adminHighInput").value)||adminHigh;
  if(adminHigh<adminLow){alert("High must be greater than Low!");return;}alert("Price range updated!");
}
function approve(i){withdrawRequests[i].status="Confirmed";
withdrawRequests[i].confirmedDate=new Date().toLocaleString();showSection('withdraw');alert("Withdrawal approved!");}
function cancel(i){wallet+=withdrawRequests[i].amount;updateUI();
withdrawRequests[i].status="Rejected";showSection('withdraw');
alert("Withdrawal rejected and amount refunded.");}
function rejectDeposit(i){depositRequests[i].status="Rejected";showSection('deposit');alert("Deposit rejected.");}
function saveRow(i){}
function updateCandle(){}
function closeAdminPanel(){document.getElementById("adminPage").style.display="none";
document.getElementById("panelBox").style.display="none";
document.getElementById("loginBox").style.display="block";
document.getElementById("adminPass").value="";}
window.addEventListener("DOMContentLoaded",()=>{
  const saved=localStorage.getItem("profileImg");
  if(saved){document.getElementById("profileImage").src=saved;document.getElementById("mainProfile").src=saved;}
  updateUI();updateLatestPrice();
});
function openProfileImage(url){
  let win=window.open();
  win.document.write(`<img src="${url}" style='max-width:100%;margin:40px auto;display:block;'>`);
}
function adminLoginAs(uid){
  alert("Admin switched session to user: "+uid+" (for demo; extend logic for true multi-user support!)");
}
</script>
</body>
</html>
