<!doctype html>
<html lang="id">
<head>
<meta charset="utf-8"/>
<meta name="viewport" content="width=device-width,initial-scale=1"/>
<title>Daftar Email & PW (Dummy)</title>
<style>
body{font-family:system-ui,Roboto,Arial;background:#0b1220;color:#e6eef6;padding:18px}
table{width:100%;border-collapse:collapse}
th,td{padding:8px;border-bottom:1px solid rgba(255,255,255,0.04);text-align:left}
button{padding:6px 8px;border-radius:6px;border:0;cursor:pointer}
.btn-ghost{background:transparent;border:1px solid rgba(255,255,255,0.06);color:#cbd5e1}
.btn-primary{background:#4f46e5;color:#fff}
input{padding:6px;border-radius:6px;border:1px solid rgba(255,255,255,0.06);background:transparent;color:inherit}
</style>
</head>
<body>
<h3>Daftar Email & Password (Dummy)</h3>
<div style="display:flex;gap:8px;margin-bottom:8px">
  <input id="q" placeholder="Cari..." />
  <button id="regen" class="btn-ghost">Regenerate</button>
  <button id="csv" class="btn-primary">Unduh CSV</button>
</div>
<table>
  <thead><tr><th>#</th><th>Email</th><th>Password</th><th>Aksi</th></tr></thead>
  <tbody id="tb"></tbody>
</table>

<script>
const N=10;
function rnd(len=10){
  const s="abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789!@#$";
  return Array.from({length:len},()=>s[Math.floor(Math.random()*s.length)]).join("");
}
function email(i){ const d=["example.com","demo.local","sample.org"]; return `user${i}@${d[i%d.length]}` }
let DATA=[];
function gen(n=N){ DATA=[]; for(let i=1;i<=n;i++) DATA.push({id:i,email:email(i),pw:rnd(10+Math.floor(Math.random()*6))}); render(DATA); }
const tb=document.getElementById("tb");
function render(list){
  tb.innerHTML="";
  list.forEach(r=>{
    const tr=document.createElement("tr");
    tr.innerHTML = `<td>${r.id}</td>
      <td>${r.email}</td>
      <td><span class="pw" data-real="${r.pw}">••••••••</span></td>
      <td>
        <button class="btn-ghost" onclick="toggle(this)">Tampil</button>
        <button class="btn-primary" onclick="copyPw(this)">Salin</button>
      </td>`;
    tb.appendChild(tr);
  });
}
window.toggle = btn => {
  const span = btn.parentElement.parentElement.querySelector('.pw');
  if(span.textContent.startsWith('•')) { span.textContent = span.dataset.real; btn.textContent='Sembunyi' }
  else { span.textContent = '••••••••'; btn.textContent='Tampil' }
}
window.copyPw = btn => {
  const pw = btn.parentElement.parentElement.querySelector('.pw').dataset.real;
  navigator.clipboard?.writeText(pw).then(()=>{ btn.textContent='Disalin!'; setTimeout(()=>btn.textContent='Salin',900) })
}
document.getElementById("q").addEventListener("input",e=>{
  const q=e.target.value.toLowerCase();
  render(q ? DATA.filter(d=>d.email.includes(q)||d.pw.includes(q)) : DATA);
});
document.getElementById("regen").addEventListener("click",()=>gen(DATA.length||N));
document.getElementById("csv").addEventListener("click",()=>{
  const rows=[["id","email","password"],...DATA.map(r=>[r.id,r.email,r.pw])];
  const csv=rows.map(r=>r.map(c=>`"${String(c).replace(/"/g,'""')}"`).join(",")).join("\n");
  const a=document.createElement('a'); a.href=URL.createObjectURL(new Blob([csv],{type:'text/csv'})); a.download='dummy.csv'; document.body.appendChild(a); a.click(); a.remove();
});
gen();
</script>
</body>
</html>