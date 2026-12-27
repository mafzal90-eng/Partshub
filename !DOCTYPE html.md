<!DOCTYPE html>  
<html lang="ur" dir="rtl"><head><meta charset="utf-8">  
<meta name="viewport" content="width=device-width,initial-scale=1">  
<title>پارٹس ہب</title>  
<style>  
body{font-family:sans-serif;margin:0;background:#f4f4f4}  
h1{background:#1b5e20;color:#fff;margin:0;padding:14px;font-size:20px}  
nav{display:flex}nav button{flex:1;padding:12px;border:0;background:#c8e6c9;font-size:15px}  
nav button.on{background:#2e7d32;color:#fff}  
.box{padding:12px}.card{background:#fff;padding:10px;margin:8px 0;border-radius:8px}  
input,select{width:100%;padding:9px;margin:4px 0;box-sizing:border-box;font-size:15px}  
button.b{padding:10px;background:#2e7d32;color:#fff;border:0;border-radius:6px;margin:4px 0}  
.red{background:#ffcdd2}  
</style></head><body>  
<h1>پارٹس ہب</h1>  
<nav id="nav"></nav><div class="box" id="v"></div>  
<script>  
let D=JSON.parse(localStorage.getItem('ph')||'{"parts":[],"parties":[],"bills":[]}');  
let tab='stock',cart=[];  
const save=()=>localStorage.setItem('ph',JSON.stringify(D));  
const tabs={stock:'مال',bill:'نیا بل',party:'پارٹیاں',rem:'یاد دہانی'};  
function render(){  
 nav.innerHTML=Object.entries(tabs).map(([k,t])=>`<button class="${k==tab?'on':''}" onclick="tab='${k}';render()">${t}</button>`).join('');  
 v.innerHTML=({stock,bill,party,rem})[tab]();  
}  
function stock(){  
 let low=D.parts.filter(p=>p.qty<=p.limit);  
 return (low.length?`<div class="card red">⚠ مال ختم ہونے والا ہے:<br>${low.map(p=>p.name+' ('+p.qty+' باقی)').join('<br>')}</div>`:'') `<div class="card"><input id="pn" placeholder="پارٹ کا نام"><input id="pq" type="number" placeholder="مقدار">  
 <input id="pr" type="number" placeholder="ریٹ"><input id="pl" type="number" placeholder="کم از کم حد">  
 <button class="b" onclick="addPart()">پارٹ شامل کریں</button></div>`+  
 D.parts.map((p,i)=>`<div class="card ${p.qty<=p.limit?'red':''}">${p.name}<br>مقدار: ${p.qty} | ریٹ: ${p.rate} | حد: ${p.limit}<br>  
 <button class="b" onclick="buy(${i})">خریداری (مال بڑھائیں)</button></div>`).join('');  
}  
function addPart(){D.parts.push({name:pn.value,qty:+pq.value,rate:+pr.value,limit:+pl.value});save();render()}  
function buy(i){let n=+prompt('کتنا مال آیا؟');if(n){D.parts[i].qty+=n;save();render()}}  
function bill(){  
 let tot=cart.reduce((s,c)=>s+c.q*c.r,0);  
 return `<div class="card"><select id="bp">${D.parties.map((p,i)=>`<option value="${i}">${p.name}</option>`).join('')}</select>  
 <select id="bi">${D.parts.map((p,i)=>`<option value="${i}">${p.name}</option>`).join('')}</select>  
 <input id="bq" type="number" placeholder="مقدار"><input id="br" type="number" placeholder="ریٹ (خالی چھوڑیں تو پرانا ریٹ)">  
 <button class="b" onclick="addItem()">آئٹم ڈالیں</button></div>  
 <div class="card">${cart.map(c=>`${c.n} × ${c.q} × ${c.r} = ${c.q*c.r}`).join('<br>')}<br><b>کل: ${tot}</b>  
 <input id="paid" type="number" placeholder="ادا شدہ رقم"><button class="b" onclick="finish()">بل بنائیں اور واٹس ایپ پر بھیجیں</button></div>`;  
}  
function addItem(){let p=D.parts[bi.value];cart.push({i:+bi.value,n:p.name,q:+bq.value,r:+br.value||p.rate});render()}  
function finish(){  
 let pt=D.parties[bp.value],tot=cart.reduce((s,c)=>s+c.q*c.r,0),old=pt.bal,pd=+paid.value||0;  
 pt.bal=old+tot-pd;cart.forEach(c=>D.parts[c.i].qty-=c.q);  
 let t=`*پارٹس ہب*\nمحترم ${pt.name}\n`+cart.map(c=>`${c.n}: ${c.q} × ${c.r} = ${c.q*c.r}`).join('\n')+`\nکل بل: ${tot}\nپچھلا بقایا: ${old}\nادا شدہ: ${pd}\n*کل بقایا: ${pt.bal}*\nشکریہ`;  
 D.bills.push({party:pt.name,tot,date:new Date().toLocaleDateString()});cart=[];save();  
 window.open('https://wa.me/'+pt.phone+'?text='+encodeURIComponent(t));render();  
}  
function party(){  
 return `<div class="card"><input id="an" placeholder="پارٹی کا نام"><input id="ap" placeholder="فون (92300xxxxxxx)">  
 <input id="ab" type="number" placeholder="پرانا بقایا"><button class="b" onclick="addParty()">شامل کریں</button></div>`+  
 D.parties.map((p,i)=>`<div class="card">${p.name}<br>بقایا: ${p.bal}<br><button class="b" onclick="recv(${i})">رقم وصول ہوئی</button></div>`).join('');  
}  
function addParty(){D.parties.push({name:an.value,phone:ap.value,bal:+ab.value||0});save();render()}  
function recv(i){let n=+prompt('کتنی رقم ملی؟');if(n){D.parties[i].bal-=n;save();render()}}  
function rem(){  
 return D.parties.filter(p=>p.bal>0).map(p=>{  
 let t=`السلام علیکم ${p.name}، پارٹس ہب سے یاد دہانی: آپ کا ${p.bal} روپے بقایا ہے۔ برائے مہربانی ادائیگی کر دیں۔ شکریہ`;  
 return `<div class="card">${p.name}: ${p.bal}<br><button class="b" onclick="window.open('https://wa.me/${p.phone}?text='+encodeURIComponent('${t}'))">واٹس ایپ پر یاد دہانی بھیجیں</button></div>`}).join('')||'کوئی بقایا نہیں';  
}  
render();  
</script></body></html>  
