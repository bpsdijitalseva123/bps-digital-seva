<!DOCTYPE html>
<html lang="hi">
<head> <meta name="google-site-verification" content="-NpcaaaQo1RIvbw4CDQVH4ekek6qzvdCsrcigkoK4w0" />
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>BPS Digital Seva</title>

<style>
*{box-sizing:border-box}
body{
 margin:0;
 font-family:Arial,sans-serif;
 background:#f2f7ff;
 color:#142b50;
}
header{
 background:white;
 padding:22px 15px;
 display:flex;
 align-items:center;
 justify-content:center;
 gap:18px;
 flex-wrap:wrap;
 text-align:left;
}
.logo{
 width:95px;height:95px;
 border:5px solid #0756b5;
 border-radius:50%;
 display:flex;
 flex-direction:column;
 justify-content:center;
 align-items:center;
 color:#0756b5;
 font-weight:bold;
 box-shadow:0 3px 10px #0002;
}
.logo strong{font-size:30px}
.logo small{font-size:12px}
.brand h1{margin:0;color:#0756b5;font-size:32px}
.brand p{margin:7px 0;color:#263b5b}
nav{
 background:#06458f;
 display:flex;
 justify-content:center;
 flex-wrap:wrap;
 padding:12px;
 gap:22px;
}
nav a{
 color:white;
 text-decoration:none;
 font-weight:bold;
}
.hero{
 background:linear-gradient(120deg,#e5f2ff,#fff);
 text-align:center;
 padding:45px 15px;
}
.hero h2{font-size:34px;color:#0756b5;margin:0 0 15px}
.hero p{font-size:18px;line-height:1.7}
.highlight{
 display:inline-block;
 background:#ffdf43;
 padding:9px 18px;
 border-radius:30px;
 font-weight:bold;
}
section{max-width:1000px;margin:auto;padding:30px 15px}
h2.section-title{
 text-align:center;
 color:#0756b5;
 font-size:27px;
 margin-bottom:24px;
}
.services{
 display:grid;
 grid-template-columns:repeat(auto-fit,minmax(135px,1fr));
 gap:14px;
}
.service{
 background:white;
 border:1px solid #c9e0ff;
 border-radius:13px;
 padding:22px 10px;
 text-align:center;
 box-shadow:0 3px 10px #0756b510;
}
.service .symbol{font-size:34px}
.service h3{font-size:16px;margin:12px 0 0}
.panel{
 background:white;
 padding:22px;
 border-radius:16px;
 box-shadow:0 3px 14px #0756b51a;
 border:1px solid #c9e0ff;
}
input,select,textarea{
 width:100%;
 padding:13px;
 margin:8px 0 16px;
 border:1px solid #b9cce4;
 border-radius:8px;
 font-size:16px;
}
label{font-weight:bold}
button,.whatsapp{
 display:block;
 width:100%;
 padding:14px;
 border:0;
 border-radius:30px;
 background:#08a84a;
 color:white;
 font-size:17px;
 font-weight:bold;
 text-align:center;
 text-decoration:none;
 cursor:pointer;
}
.contact{text-align:center}
.contact p{line-height:1.8}
.benefits{
 display:grid;
 grid-template-columns:repeat(auto-fit,minmax(150px,1fr));
 gap:12px;
 text-align:center;
}
.benefits div{
 background:#e2f0ff;
 border-radius:10px;
 padding:18px 8px;
 font-weight:bold;
}
footer{
 background:#06458f;
 color:white;
 text-align:center;
 padding:22px 12px;
 line-height:1.8;
}
</style>
</head>

<body>

<header>
 <div class="logo">
  <strong>BPS</strong>
  <small>Digital Seva</small>
 </div>
 <div class="brand">
  <h1>BPS Digital Seva</h1>
  <p>संचालक: Bhanu Pratap Singh</p>
  <p>आपकी सेवा, हमारा संकल्प। आपकी मुस्कान, हमारी खुशी।</p>
 </div>
</header>

<nav>
 <a href="#home">होम</a>
 <a href="#services">हमारी सेवाएँ</a>
 <a href="#apply">आवेदन करें</a>
 <a href="#contact">संपर्क करें</a>
</nav>

<div class="hero" id="home">
 <h2>आपका स्वागत है!</h2>
 <p>अब अपने गाँव में ही पाएं डिजिटल सेवाओं की सुविधा।</p>
 <p class="highlight">आपका समय बचाना ही हमारा उद्देश्य है!</p>
</div>

<section id="services">
 <h2 class="section-title">हमारी सेवाएँ</h2>
 <div class="services">
  <div class="service"><div class="symbol">📝</div><h3>ऑनलाइन फॉर्म</h3></div>
  <div class="service"><div class="symbol">🏛️</div><h3>सरकारी योजना की जानकारी</h3></div>
  <div class="service"><div class="symbol">📄</div><h3>रिज्यूमे बनाना</h3></div>
  <div class="service"><div class="symbol">🖼️</div><h3>फोटो एडिटिंग</h3></div>
  <div class="service"><div class="symbol">💍</div><h3>शादी कार्ड डिजाइन</h3></div>
  <div class="service"><div class="symbol">🎨</div><h3>बैनर और पोस्टर डिजाइन</h3></div>
  <div class="service"><div class="symbol">💻</div><h3>अन्य ऑनलाइन काम</h3></div>
 </div>
</section>

<section id="apply">
 <h2 class="section-title">अपना आवेदन भेजें</h2>
 <div class="panel">
  <form onsubmit="sendWhatsApp(event)">
   <label>आपका नाम</label>
   <input id="name" type="text" placeholder="अपना नाम लिखें" required>

   <label>मोबाइल नंबर</label>
   <input id="mobile" type="tel" placeholder="10 अंकों का मोबाइल नंबर"
   pattern="[0-9]{10}" maxlength="10" required>

   <label>कौन-सी सेवा चाहिए?</label>
   <select id="service" required>
    <option value="">सेवा चुनें</option>
    <option>ऑनलाइन फॉर्म</option>
    <option>सरकारी योजना की जानकारी</option>
    <option>रिज्यूमे बनाना</option>
    <option>फोटो एडिटिंग</option>
    <option>शादी कार्ड डिजाइन</option>
    <option>बैनर और पोस्टर डिजाइन</option>
    <option>अन्य ऑनलाइन काम</option>
   </select>

   <label>काम की जानकारी</label>
   <textarea id="message" rows="4" placeholder="अपने काम की जानकारी लिखें"></textarea>

   <button type="submit">WhatsApp पर आवेदन भेजें</button>
  </form>
 </div>
</section>

<section id="contact">
 <h2 class="section-title">हमसे संपर्क करें</h2>
 <div class="panel contact">
  <p>अपनी सेवा के लिए WhatsApp पर संपर्क करें।</p>
  <a class="whatsapp" href="https://wa.me/919098840329" target="_blank">
   WhatsApp पर संपर्क करें
  </a>
 </div>
</section>

<section>
 <h2 class="section-title">हमारी विशेषताएँ</h2>
 <div class="benefits">
  <div>🛡️ भरोसेमंद सेवा</div>
  <div>⚡ आसान प्रक्रिया</div>
  <div>🤝 आपका साथ</div>
  <div>😊 ग्राहक संतुष्टि</div>
 </div>
</section>

<footer>
 <strong>BPS Digital Seva</strong><br>
 आपका विश्वास, हमारी पहचान।<br>
 © 2026 BPS Digital Seva
</footer>

<script>
function sendWhatsApp(event){
 event.preventDefault();

 let name=document.getElementById("name").value;
 let mobile=document.getElementById("mobile").value;
 let service=document.getElementById("service").value;
 let message=document.getElementById("message").value;

 let text="BPS Digital Seva Application\n\n"+
 "Name: "+name+"\n"+
 "Mobile: "+mobile+"\n"+
 "Service: "+service+"\n"+
 "Details: "+message;

 let number="919098840329";
 let url="https://wa.me/"+number+"?text="+encodeURIComponent(text);

 window.location.href=url;
}
</script>

</body>
</html>
