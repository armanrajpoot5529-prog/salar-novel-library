
<!DOCTYPE html>
<html lang="ur">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Rooh-e-Mohabbat</title>

<style>
*{box-sizing:border-box}
body{
 margin:0;
 font-family:Arial,sans-serif;
 background:#fff0f5;
 color:#54243d;
}
header{
 background:linear-gradient(135deg,#8e245c,#e58bb5);
 color:white;
 text-align:center;
 padding:30px 15px;
}
header h1{font-size:32px;margin:5px}
header p{letter-spacing:2px}
nav{
 display:flex;justify-content:center;gap:18px;
 padding:15px;background:#fff;
 flex-wrap:wrap;
}
nav a{color:#9d3269;text-decoration:none;font-weight:bold}
.container{max-width:950px;margin:auto;padding:20px}
h2{color:#a52d6a}
input,textarea{
 width:100%;padding:13px;margin:8px 0;
 border:1px solid #e4a3c2;border-radius:10px;
 font-size:15px;
}
button{
 background:#a52d6a;color:white;border:0;
 padding:11px 18px;border-radius:20px;
 cursor:pointer;margin:5px;
}
.card{
 background:white;padding:20px;margin:15px 0;
 border-radius:15px;
 box-shadow:0 3px 12px #dba7bf55;
}
.card h3{color:#a52d6a}
.reader{
 background:white;padding:25px;border-radius:15px;
 line-height:2.2;text-align:right;
 direction:rtl;font-size:19px;
}
footer{
 background:#8e245c;color:white;
 text-align:center;padding:20px;margin-top:30px;
}
.hidden{display:none}
</style>
</head>

<body>

<header>
<h1>🌸 روحِ محبت 🌸</h1>
<p>ROOH-E-MOHABBAT</p>
<h3>ہر کہانی میں ایک احساس ❤️</h3>
</header>

<nav>
<a href="#home">Home</a>
<a href="#novels">Novels</a>
<a href="#publish">Publish</a>
<a href="#favourites">Favourites</a>
</nav>

<div class="container" id="home">
<h2>خوش آمدید ❤️</h2>
<p>محبت، احساس اور خوبصورت کہانیوں کی دنیا میں خوش آمدید۔</p>
</div>

<div class="container" id="novels">
<h2>📚 Novel Library</h2>
<input id="search" placeholder="Search your favourite novel..."
oninput="showNovels()">
<div id="novelList"></div>
</div>

<div class="container" id="favourites">
<h2>❤️ My Favourites</h2>
<div id="favList"></div>
</div>

<div class="container" id="publish">
<h2>✍️ Publish Your Novel</h2>
<input id="newTitle" placeholder="Novel Name">
<input id="newAuthor" placeholder="Author Name">
<textarea id="newStory" rows="5" placeholder="Write your novel here..."></textarea>
<button onclick="publishNovel()">Publish Novel</button>
</div>

<div class="container hidden" id="reading">
<h2 id="readTitle"></h2>
<div class="reader" id="story"></div>
<button onclick="closeReader()">Back to Library</button>
</div>

<footer>
<h3>🌸 ROOH-E-MOHABBAT 🌸</h3>
<p>Made with ❤️ for Novel Lovers</p>
<p>© 2026 All Rights Reserved</p>
</footer>

<script>
let novels = JSON.parse(localStorage.getItem("novels")) || [
{
title:"Rooh-e-Mohabbat",
author:"Salar",
story:"باب اول\n\nسرد ہوا چل رہی تھی۔ امامہ کھڑکی کے پاس کھڑی خاموشی سے آسمان کو دیکھ رہی تھی۔ اسے معلوم نہیں تھا کہ اس کی زندگی میں ایک ایسا شخص آنے والا ہے جو اس کی دنیا بدل دے گا۔\n\nسالر کی خاموشی میں بھی ایک عجیب کہانی چھپی تھی۔"
},
{
title:"Ishq-e-Salar",
author:"Salar",
story:"باب اول\n\nکچھ لوگ زندگی میں اتفاق سے آتے ہیں مگر روح میں ہمیشہ کے لیے اتر جاتے ہیں۔"
},
{
title:"Adhoori Mohabbat",
author:"Anonymous",
story:"باب اول\n\nہر محبت کی منزل ملنا نہیں ہوتی۔ کچھ محبتیں صرف احساس بن کر رہ جاتی ہیں۔"
}
];

let favourites = JSON.parse(localStorage.getItem("favourites")) || [];

function save(){
 localStorage.setItem("novels",JSON.stringify(novels));
 localStorage.setItem("favourites",JSON.stringify(favourites));
}

function showNovels(){
 let q=document.getElementById("search").value.toLowerCase();
 document.getElementById("novelList").innerHTML=novels
 .map((n,i)=>({n,i}))
 .filter(x=>x.n.title.toLowerCase().includes(q))
 .map(x=>`
 <div class="card">
 <h3>📖 ${x.n.title}</h3>
 <p>Author: ${x.n.author}</p>
 <button onclick="readNovel(${x.i})">Read Novel</button>
 <button onclick="toggleFav(${x.i})">❤️ Favourite</button>
 </div>`).join("");
}

function readNovel(i){
 document.getElementById("reading").classList.remove("hidden");
 document.getElementById("readTitle").innerText=novels[i].title;
 document.getElementById("story").innerText=novels[i].story;
 document.getElementById("reading").scrollIntoView();
}

function closeReader(){
 document.getElementById("reading").classList.add("hidden");
 document.getElementById("novels").scrollIntoView();
}

function toggleFav(i){
 if(favourites.includes(i)){
 favourites=favourites.filter(x=>x!==i);
 }else{
 favourites.push(i);
 }
 save();
 showFav();
}

function showFav(){
 document.getElementById("favList").innerHTML=favourites
 .filter(i=>novels[i])
 .map(i=>`
 <div class="card">
 <h3>❤️ ${novels[i].title}</h3>
 <button onclick="readNovel(${i})">Read</button>
 <button onclick="toggleFav(${i})">Remove</button>
 </div>`).join("") || "No favourites yet.";
}

function publishNovel(){
 let title=document.getElementById("newTitle").value.trim();
 let author=document.getElementById("newAuthor").value.trim();
 let story=document.getElementById("newStory").value.trim();

 if(!title || !author || !story){
 alert("Please fill all fields!");
 return;
 }

 novels.push({title,author,story});
 save();
 showNovels();
 showFav();

 document.getElementById("newTitle").value="";
 document.getElementById("newAuthor").value="";
 document.getElementById("newStory").value="";

 alert("Your novel has been added!");
 document.getElementById("novels").scrollIntoView();
}

showNovels();
showFav();
</script>

</body>
</html>
