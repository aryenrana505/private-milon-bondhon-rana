
<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>প্রাইভেট মিলন বন্ধন</title>
<link rel="stylesheet" href="/style.css">
</head>
<body>
<div class="container">
<h2>প্রাইভেট মিলন বন্ধন</h2>
<div id="auth">
<h3>রেজিস্ট্রেশন</h3>
<input id="name" placeholder="তোমার নাম">
<input id="phone" placeholder="মোবাইল নম্বর">
<input id="password" type="password" maxlength="6" placeholder="৬ সংখ্যার পাসওয়ার্ড">
<button id="register">রেজিস্ট্রেশন</button>
<h3>লগইন</h3>
<input id="loginPhone" placeholder="মোবাইল নম্বর">
<input id="loginPassword" type="password" maxlength="6" placeholder="পাসওয়ার্ড">
<button id="login">লগইন</button>
<p id="authMessage"></p>
</div>
<div id="chat" hidden>
<h3 id="welcome"></h3>
<button id="logout">লগআউট</button>
<div id="messages"></div>
<input id="message" placeholder="মেসেজ লিখো">
<button id="send">পাঠাও</button>
</div>
</div>
<script src="/app.js"></script>
</body>
</html>
