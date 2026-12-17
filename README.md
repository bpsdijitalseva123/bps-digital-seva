
<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>BPS Digital Seva</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #f2f6ff;
    color: #222;
}

header {
    background: #0756b5;
    color: white;
    text-align: center;
    padding: 28px 15px;
}

header h1 {
    margin: 0 0 12px;
}

header p {
    line-height: 1.7;
}

.hero {
    text-align: center;
    padding: 30px 15px;
    background: white;
}

.hero h2 {
    color: #0756b5;
}

section {
    padding: 25px 15px;
    max-width: 900px;
    margin: auto;
}

h2 {
    text-align: center;
    color: #0756b5;
}

.services {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
    gap: 12px;
}

.service {
    background: white;
    padding: 20px 10px;
    text-align: center;
    border-radius: 10px;
    box-shadow: 0 2px 8px #0001;
    font-weight: bold;
}

form {
    background: white;
    padding: 20px;
    border-radius: 10px;
    box-shadow: 0 2px 8px #0001;
}

input, select, textarea {
    width: 100%;
    padding: 13px;
    margin: 9px 0 16px;
    border: 1px solid #ccc;
    border-radius: 6px;
    font-size: 16px;
}

button, .contact {
    display: block;
    width: 100%;
    background: #128c45;
    color: white;
    padding: 14px;
    border: none;
    border-radius: 7px;
    font-size: 17px;
    text-align: center;
    text-decoration: none;
    cursor: pointer;
}

.contact {
    max-width: 300px;
    margin: 15px auto;
}

footer {
    background: #0756b5;
    color: white;
    text-align: center;
    padding: 20px 10px;
    line-height: 1.7;
}
</style>
</head>

<body>

<header>
    <h1>BPS Digital Seva</h1>
    <p>संचालक: Bhanu Pratap Singh</p>
    <p>
    आपकी सेवा, हमारा संकल्प। आपकी मुस्कान, हमारी खुशी।<br>
    आपके हर डिजिटल काम में, हम हमेशा आपकी सेवा में तत्पर हैं।<br>
    आपका विश्वास, हमारी पहचान।
    </p>
</header>

<div class="hero">
    <h2>आपका स्वागत है!</h2>
    <p>अब अपने गाँव में ही पाएं डिजिटल सेवाओं की सुविधा।</p>
    <p>आपका समय बचाना ही हमारा उद्देश्य है।</p>
</div>

<section>
    <h2>हमारी सेवाएँ</h2>

    <div class="services">
        <div class="service">ऑनलाइन फॉर्म</div>
        <div class="service">सरकारी योजना की जानकारी</div>
        <div class="service">रिज्यूमे बनाना</div>
        <div class="service">फोटो एडिटिंग</div>
        <div class="service">शादी कार्ड डिजाइन</div>
        <div class="service">बैनर और पोस्टर डिजाइन</div>
        <div class="service">अन्य ऑनलाइन काम</div>
    </div>
</section>

<section>
    <h2>अपना आवेदन भेजें</h2>

    <form onsubmit="sendWhatsApp(event)">
        <label>आपका नाम</label>
        <input type="text" id="name" placeholder="अपना नाम लिखें" required>

        <label>मोबाइल नंबर</label>
        <input type="tel" id="mobile" placeholder="मोबाइल नंबर लिखें"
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
        <textarea id="message" rows="4"
        placeholder="अपने काम की जानकारी लिखें"></textarea>

        <button type="submit">WhatsApp पर आवेदन भेजें</button>
    </form>
</section>

<section>
    <h2>हमसे संपर्क करें</h2>
    <p style="text-align:center">
        अपनी सेवा के लिए WhatsApp पर संपर्क करें।
    </p>
    <a class="contact"
    href="https://wa.me/919098840329"
    target="_blank">WhatsApp पर संपर्क करें</a>
</section>

<footer>
    <p>BPS Digital Seva</p>
    <p>आपका विश्वास, हमारी पहचान।</p>
    <p>© 2026 BPS Digital Seva</p>
</footer>

<script>
function sendWhatsApp(event) {
    event.preventDefault();

    let name = document.getElementById("name").value;
    let mobile = document.getElementById("mobile").value;
    let service = document.getElementById("service").value;
    let message = document.getElementById("message").value;

    let text =
        "BPS Digital Seva Application\n\n" +
        "Name: " + name + "\n" +
        "Mobile: " + mobile + "\n" +
        "Service: " + service + "\n" +
        "Details: " + message;

    let number = "919098840329";

    let url = "https://wa.me/" + number +
        "?text=" + encodeURIComponent(text);

    window.location.href = url;
}
</script>

</body>
</html>
