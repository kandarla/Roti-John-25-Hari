
<!DOCTYPE html>
<html lang="ms">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Roti John 25 Hari | Order Online</title>
<style>
:root {
  --green:#10291f;
  --green2:#193d2e;
  --gold:#d9b66d;
  --cream:#f8f4e9;
}
*{box-sizing:border-box}
body{
  margin:0;background:#f3f1e9;color:#202820;
  font-family:Arial,sans-serif;
}
header{
  background:linear-gradient(135deg,#0c2119,#1b4934);
  color:white;text-align:center;padding:35px 18px;
  border-bottom:4px solid var(--gold);
}
header .tag{color:var(--gold);letter-spacing:3px;font-size:12px}
header h1{font-size:30px;margin:12px 0 8px}
header p{color:#e5e5dc;margin:0;font-size:14px}
.container{max-width:650px;margin:auto;padding:18px}
.section-title{
  color:var(--green);font-size:20px;
  border-bottom:2px solid var(--gold);
  padding-bottom:10px;margin:25px 0 15px;
}
.menu-card,.panel{
  background:white;border-radius:14px;padding:17px;
  margin-bottom:13px;box-shadow:0 3px 12px #0000000c;
}
.menu-card h3{margin:0 0 6px;color:var(--green);font-size:17px}
.menu-card p{margin:0 0 13px;color:#777;font-size:13px}
.price-row{
  display:flex;justify-content:space-between;align-items:center;
  gap:10px;margin-top:12px;border-top:1px solid #eee;padding-top:12px;
}
.price{font-weight:bold;color:#263e2d}
button{
  border:0;border-radius:8px;padding:10px 14px;
  background:var(--green);color:white;font-weight:bold;
  cursor:pointer;font-size:14px;
}
button:active{transform:scale(.97)}
.add-btn{background:var(--gold);color:#17271d}
.qty{display:flex;align-items:center;gap:12px}
.qty button{padding:7px 12px}
.qty span{font-weight:bold;min-width:15px;text-align:center}
.cart-empty{color:#888;text-align:center;padding:12px}
.cart-item{
  display:flex;justify-content:space-between;align-items:center;
  gap:10px;padding:12px 0;border-bottom:1px solid #eee;
}
.cart-item small{display:block;color:#777;margin-top:4px}
.cart-item .qty{gap:7px}
.cart-item .qty button{padding:5px 9px}
.total{
  display:flex;justify-content:space-between;
  font-size:19px;font-weight:bold;color:var(--green);
  padding-top:17px;
}
label{display:block;font-size:13px;font-weight:bold;margin:14px 0 6px}
input,textarea,select{
  width:100%;padding:13px;border:1px solid #ddd;
  border-radius:8px;font-size:15px;background:white;
}
textarea{resize:vertical;min-height:75px}
.submit{
  width:100%;padding:16px;background:#168b48;
  color:white;font-size:16px;margin-top:18px;
}
.note{font-size:12px;color:#777;line-height:1.5}
footer{
  text-align:center;background:var(--green);color:#ddd;
  padding:22px;font-size:12px;margin-top:30px;
}
</style>
</head>
<body>

<header>
  <div class="tag">FRESH • DELICIOUS • SATISFYING</div>
  <h1>ROTI JOHN 25 HARI</h1>
  <p>Tempahan mudah, nikmati setiap gigitan!</p>
</header>

<main class="container">

<h2 class="section-title">Pilih Menu</h2>

<div id="menu"></div>

<h2 class="section-title">Troli Pesanan</h2>
<div class="panel">
  <div id="cart"><div class="cart-empty">Belum ada menu dipilih.</div></div>
  <div class="total">
    <span>Jumlah</span>
    <span id="total">RM0.00</span>
  </div>
</div>

<h2 class="section-title">Maklumat Pelanggan</h2>
<div class="panel">
  <label>Nama pelanggan *</label>
  <input id="customer" placeholder="Masukkan nama anda">

  <label>Nombor telefon *</label>
  <input id="phone" type="tel" placeholder="Contoh: 0123456789">

  <label>Kaedah pesanan</label>
  <select id="method">
    <option value="Pickup">Pickup</option>
    <option value="Delivery">Delivery (sahkan dengan penjual)</option>
  </select>

  <label>Alamat / lokasi (jika perlu)</label>
  <textarea id="address" placeholder="Masukkan lokasi atau alamat"></textarea>

  <label>Catatan tambahan</label>
  <textarea id="remarks" placeholder="Contoh: Sos asing, kurang pedas..."></textarea>

  <button class="submit" onclick="sendOrder()">HANTAR PESANAN KE WHATSAPP</button>
  <p class="note">Pesanan akan dihantar ke WhatsApp untuk pengesahan. Tempahan belum disahkan sehingga penjual membalas.</p>
</div>
</main>

<footer>
  ROTI JOHN 25 HARI<br>
  Terima kasih kerana menyokong perniagaan kami.
</footer>

<script>
const products = [
  {id:"ayam-half",name:"Roti John Ayam",size:"Half",price:4},
  {id:"ayam-full",name:"Roti John Ayam",size:"Full",price:8},
  {id:"daging-half",name:"Roti John Daging",size:"Half",price:4.5},
  {id:"daging-full",name:"Roti John Daging",size:"Full",price:9},
  {id:"crispy-half",name:"Roti John Ayam Crispy",size:"Half",price:6},
  {id:"crispy-full",name:"Roti John Ayam Crispy",size:"Full",price:12}
];

let cart = {};
let cheese = 0;

const money = n => "RM" + n.toFixed(2);

function renderMenu(){
  const menu = document.getElementById("menu");
  menu.innerHTML = products.map(p => `
    <div class="menu-card">
      <h3>${p.name}</h3>
      <p>Saiz ${p.size}</p>
      <div class="price-row">
        <span class="price">${money(p.price)}</span>
        <button class="add-btn" onclick="changeItem('${p.id}',1)">+ Tambah</button>
      </div>
    </div>
  `).join("") + `
    <div class="menu-card">
      <h3>Add-on Sos Cheese</h3>
      <p>Tambahan sos cheese</p>
      <div class="price-row">
        <span class="price">RM1.50</span>
        <div class="qty">
          <button onclick="changeCheese(-1)">−</button>
          <span id="cheeseQty">${cheese}</span>
          <button onclick="changeCheese(1)">+</button>
        </div>
      </div>
    </div>`;
}

function changeItem(id,amount){
  cart[id] = (cart[id] || 0) + amount;
  if(cart[id] <= 0) delete cart[id];
  renderCart();
}

function changeCheese(amount){
  cheese = Math.max(0,cheese + amount);
  document.getElementById("cheeseQty").textContent = cheese;
  renderCart();
}

function renderCart(){
  const box = document.getElementById("cart");
  let html = "";
  let total = cheese * 1.5;

  products.forEach(p => {
    const qty = cart[p.id] || 0;
    if(qty > 0){
      total += qty * p.price;
      html += `
        <div class="cart-item">
          <div><b>${p.name}</b><small>${p.size} · ${money(p.price)} setiap satu</small></div>
          <div class="qty">
            <button onclick="changeItem('${p.id}',-1)">−</button>
            <span>${qty}</span>
            <button onclick="changeItem('${p.id}',1)">+</button>
          </div>
        </div>`;
    }
  });

  if(cheese > 0){
    html += `<div class="cart-item"><div><b>Sos Cheese</b><small>${money(1.5)} setiap satu</small></div><b>${cheese} ×</b></div>`;
  }

  box.innerHTML = html || '<div class="cart-empty">Belum ada menu dipilih.</div>';
  document.getElementById("total").textContent = money(total);
}

function sendOrder(){
  const name = document.getElementById("customer").value.trim();
  const phone = document.getElementById("phone").value.trim();
  const method = document.getElementById("method").value;
  const address = document.getElementById("address").value.trim();
  const remarks = document.getElementById("remarks").value.trim();

  let lines = [];
  let total = cheese * 1.5;

  products.forEach(p => {
    const qty = cart[p.id] || 0;
    if(qty > 0){
      lines.push(`${p.name} (${p.size}) x ${qty} = ${money(p.price * qty)}`);
      total += p.price * qty;
    }
  });

  if(cheese > 0) lines.push(`Sos Cheese x ${cheese} = ${money(cheese * 1.5)}`);

  if(!name || !phone){
    alert("Sila isi nama dan nombor telefon.");
    return;
  }

  if(lines.length === 0){
    alert("Sila pilih sekurang-kurangnya satu menu.");
    return;
  }

  let message =
`*TEMPAHAN ROTI JOHN 25 HARI*
-------------------------
Nama: ${name}
Telefon: ${phone}

*PESANAN*
${lines.join("\n")}

*Jumlah: ${money(total)}*
Kaedah: ${method}
Lokasi/Alamat: ${address || "-"}
Catatan: ${remarks || "-"}

Mohon sahkan pesanan saya. Terima kasih!`;

  const url = "https://wa.me/601123523641?text=" + encodeURIComponent(message);
  window.location.href = url;
}

renderMenu();
renderCart();
</script>
</body>
</html>
