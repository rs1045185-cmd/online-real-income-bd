from pathlib import Path
import zipfile

out = Path("/mnt/data/ORIBD_Button_Fix")
out.mkdir(exist_ok=True)
fixed = r'''<!doctype html>
<html lang="bn">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#087a45">
<title>Online Real Income BD</title>
<style>
:root{--g:#087a45;--p:#f1f8f3;--ink:#183b2b;--muted:#718078;--line:#e0e9e2}
*{box-sizing:border-box}body{margin:0;background:var(--p);color:var(--ink);font-family:system-ui,"Noto Sans Bengali",sans-serif;padding-bottom:82px}
header{background:linear-gradient(135deg,#087a45,#16a466);color:white;padding:24px 20px 28px;border-radius:0 0 28px 28px}
header h1{font-size:22px;margin:0 0 5px}header p{margin:0;font-size:14px}
main{max-width:700px;margin:auto;padding:14px 16px}
.balance,.card{background:#fff;border:1px solid var(--line);border-radius:20px;padding:18px;margin:10px 0;box-shadow:0 5px 18px #153d2510}
.balance strong{display:block;font-size:34px;color:var(--g);margin:5px 0}
.muted{color:var(--muted);font-size:14px}
.stats{display:grid;grid-template-columns:1fr 1fr;gap:10px}.stat{background:#fff;border:1px solid var(--line);border-radius:18px;padding:15px}.stat b{display:block;font-size:20px}
h2{font-size:19px;margin:12px 0}
button{font:inherit;cursor:pointer} .btn{border:0;background:var(--g);color:#fff;border-radius:12px;padding:11px 16px;font-weight:700}
.btn:disabled{opacity:.55}.nav{position:fixed;bottom:0;left:0;right:0;display:grid;grid-template-columns:repeat(4,1fr);background:white;border-top:1px solid var(--line);padding:8px max(8px,env(safe-area-inset-right)) calc(8px + env(safe-area-inset-bottom));z-index:5}
.nav button{border:0;background:white;color:#68766e;border-radius:12px;padding:8px 2px;font-weight:700;font-size:13px}
.nav button.active{background:#eaf6ee;color:var(--g)}
.panel{display:none}.panel.active{display:block}
label{display:block;font-size:14px;font-weight:650;margin-top:10px}
input,select{width:100%;padding:12px;border:1px solid var(--line);border-radius:11px;margin:6px 0 8px;font:inherit;background:white}
.taskrow{display:flex;align-items:center;justify-content:space-between;gap:12px}
.notice{background:#fff8e7;border:1px solid #f0e0b4;border-radius:14px;padding:12px;font-size:13px;margin-top:14px}
</style>
</head>
<body>
<header><h1>🌿 Online Real Income BD</h1><p>কাজ করুন • শিখুন • আয় ট্র্যাক করুন</p></header>
<main>
<section class="balance"><div class="muted">আপনার ডেমো ব্যালান্স</div><strong id="balance">৳ ০.০০</strong><div class="muted">এটি পরীক্ষামূলক ব্যালান্স; বাস্তব টাকা নয়।</div></section>
<section id="home" class="panel active">
<div class="stats">
<div class="stat"><span class="muted">আজকের টাস্ক</span><b id="taskCount">০টি</b><span class="muted">নতুন কাজ দেখুন</span></div>
<div class="stat"><span class="muted">রেফারেল পুরস্কার</span><b>৳ ৫০ + ৳ ৫০</b><span class="muted">যোগ্যতা যাচাইয়ের পর</span></div>
</div>
<h2>স্বাগতম!</h2><div class="card"><b>আজ থেকেই শুরু করুন</b><p class="muted">টাস্ক সম্পন্ন করে আপনার পরীক্ষামূলক অগ্রগতি এখানে দেখুন।</p><button class="btn" type="button" data-go="tasks">টাস্ক দেখুন</button></div>
<div class="notice">ডেমো সংস্করণ: এখানে বাস্তব লগইন, সার্ভার-ভিত্তিক হিসাব বা পেমেন্ট চালু নেই।</div>
</section>
<section id="tasks" class="panel"><h2>উপলভ্য টাস্ক</h2>
<div class="card taskrow"><div><b>স্বাগতম টাস্ক</b><div class="muted">ডেমো পুরস্কার: ৳ ৫</div></div><button class="btn" type="button" id="completeTask">সম্পন্ন</button></div>
<p class="muted">এটি শুধু বাটন ও ব্যালান্স পরীক্ষার কাজ। বাস্তব আয় নয়।</p>
</section>
<section id="wallet" class="panel"><h2>ওয়ালেট</h2><div class="card"><div class="muted">বর্তমান ডেমো ব্যালান্স</div><strong id="walletBalance">৳ ০.০০</strong>
<label for="method">পেমেন্ট মাধ্যম</label><select id="method"><option>bKash</option><option>Nagad</option></select>
<label for="number">মোবাইল নম্বর</label><input id="number" inputmode="numeric" placeholder="01XXXXXXXXX">
<label for="amount">উত্তোলনের পরিমাণ</label><input id="amount" type="number" min="1" placeholder="টাকার পরিমাণ">
<button class="btn" type="button" id="withdraw">ডেমো অনুরোধ তৈরি</button><p id="withdrawMsg" class="muted" aria-live="polite"></p></div>
<div class="notice">এই ফর্ম কোনো টাকা পাঠায় না; শুধু বাটন পরীক্ষা করে।</div></section>
<section id="profile" class="panel"><h2>প্রোফাইল</h2><div class="card">
<label for="name">আপনার নাম</label><input id="name" placeholder="নাম লিখুন">
<label for="identity">মোবাইল / Gmail</label><input id="identity" placeholder="মোবাইল নম্বর বা Gmail">
<button class="btn" type="button" id="saveProfile">তথ্য সংরক্ষণ</button><p id="profileMsg" class="muted" aria-live="polite"></p>
</div><div class="card"><b>রেফারেল কোড: ORIBD50</b><p class="muted">বাস্তব রেফারেল বোনাস এখনো চালু হয়নি।</p></div>
<div class="card"><b>অ্যাডমিন যোগাযোগ</b><p class="muted">Md Ripon Islam Rony<br>rs1045185@gmail.com<br>01330506047</p></div></section>
</main>
<nav class="nav" aria-label="প্রধান মেনু">
<button class="active" type="button" data-tab="home">🏠<br>হোম</button>
<button type="button" data-tab="tasks">📋<br>টাস্ক</button>
<button type="button" data-tab="wallet">👛<br>ওয়ালেট</button>
<button type="button" data-tab="profile">👤<br>প্রোফাইল</button>
</nav>
<script>
(function(){
'use strict';
var state={balance:0,done:false};
try{var old=JSON.parse(localStorage.getItem('oribd_state')||'null');if(old&&typeof old==='object'){state.balance=Number(old.balance)||0;state.done=!!old.done;}}catch(e){}
function money(n){return '৳ '+Number(n).toLocaleString('bn-BD',{minimumFractionDigits:2,maximumFractionDigits:2});}
function saveState(){try{localStorage.setItem('oribd_state',JSON.stringify(state));}catch(e){} render();}
function render(){
 document.getElementById('balance').textContent=money(state.balance);
 document.getElementById('walletBalance').textContent=money(state.balance);
 document.getElementById('taskCount').textContent=state.done?'১টি':'০টি';
 var b=document.getElementById('completeTask');b.disabled=state.done;b.textContent=state.done?'সম্পন্ন হয়েছে':'সম্পন্ন';
}
function showTab(id){
 var target=document.getElementById(id);if(!target)return;
 document.querySelectorAll('.panel').forEach(function(p){p.classList.toggle('active',p.id===id);});
 document.querySelectorAll('[data-tab]').forEach(function(b){b.classList.toggle('active',b.getAttribute('data-tab')===id);});
 window.scrollTo(0,0);
}
document.querySelectorAll('[data-tab]').forEach(function(b){b.addEventListener('click',function(){showTab(b.getAttribute('data-tab'));});});
document.querySelectorAll('[data-go]').forEach(function(b){b.addEventListener('click',function(){showTab(b.getAttribute('data-go'));});});
document.getElementById('completeTask').addEventListener('click',function(){
 if(state.done)return;state.done=true;state.balance+=5;saveState();alert('ডেমো টাস্ক সম্পন্ন! ৳৫ ডেমো ব্যালান্সে যোগ হয়েছে। এটি বাস্তব টাকা নয়।');
});
document.getElementById('withdraw').addEventListener('click',function(){
 var n=document.getElementById('number').value.trim(),a=Number(document.getElementById('amount').value),m=document.getElementById('method').value,msg=document.getElementById('withdrawMsg');
 if(!/^01[0-9]{9}$/.test(n)||!Number.isFinite(a)||a<=0){msg.textContent='সঠিক ১১ সংখ্যার মোবাইল নম্বর ও পরিমাণ লিখুন।';return;}
 if(a>state.balance){msg.textContent='ডেমো ব্যালান্সের চেয়ে বেশি অনুরোধ করা যাবে না।';return;}
 msg.textContent='ডেমো অনুরোধ তৈরি হয়েছে: '+m+' · '+n+' · '+money(a)+'। কোনো টাকা পাঠানো হয়নি।';
});
document.getElementById('saveProfile').addEventListener('click',function(){
 try{localStorage.setItem('oribd_name',document.getElementById('name').value);localStorage.setItem('oribd_identity',document.getElementById('identity').value);}catch(e){}
 document.getElementById('profileMsg').textContent='তথ্য এই ব্রাউজারে সংরক্ষণ করা হয়েছে।';
});
render();
})();
</script>
</body>
</html>'''
(out / "index.html").write_text(fixed, encoding="utf-8")
(out / "README.txt").write_text("Online Real Income BD — Button Fix prototype\nReplace the existing repository index.html with this file. Demo only; no real login, backend, or payouts.", encoding="utf-8")
zip_path=Path("/mnt/data/ORIBD_Button_Fix.zip")
with zipfile.ZipFile(zip_path,"w",zipfile.ZIP_DEFLATED) as z:
    z.write(out/"index.html","index.html")
    z.write(out/"README.txt","README.txt")
print(f"তৈরি হয়েছে: {zip_path}")
