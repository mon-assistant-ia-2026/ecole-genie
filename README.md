
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mon École Génie</title>
<style>
*{box-sizing:border-box}
body{margin:0;font-family:Arial;background:#f1f5ff;color:#20345c}
header{background:#2456c5;color:white;padding:25px;text-align:center}
header h1{margin:0;font-size:30px}
nav{display:flex;justify-content:center;gap:10px;flex-wrap:wrap;padding:15px}
button{border:0;border-radius:12px;padding:12px 18px;background:#2864d7;color:white;cursor:pointer;font-size:15px}
button:hover{background:#173f9b}
main{max-width:900px;margin:20px auto;padding:15px}
.card{background:white;padding:20px;margin:15px 0;border-radius:16px;box-shadow:0 3px 12px #ccd5e8}
.subjects{display:grid;grid-template-columns:repeat(auto-fit,minmax(180px,1fr));gap:15px}
.subject{padding:25px;text-align:center;border-radius:15px;background:#e6efff;cursor:pointer}
.subject:hover{background:#d1e1ff}
.hidden{display:none}
input{padding:12px;border:1px solid #aaa;border-radius:8px;width:100%;margin:10px 0}
.answer{margin:10px 0}
#result{font-weight:bold;color:#16834b}
footer{text-align:center;padding:25px;color:#687795}
</style>
</head>
<body>

<header>
<h1>🎓 Mon École Génie</h1>
<p>Apprendre • Réviser • Réussir</p>
<strong>Niveau CE3</strong>
</header>

<nav>
<button onclick="show('home')">Accueil</button>
<button onclick="show('courses')">Les matières</button>
<button onclick="show('quiz')">Exercices</button>
<button onclick="show('progress')">Mes points</button>
</nav>

<main>

<section id="home" class="card">
<h2>Bienvenue à Mon École Génie ! 🌟</h2>
<p>Choisis une matière et commence à apprendre.</p>
<div class="subjects">
<div class="subject" onclick="openSubject('math')">
<h2>🔢</h2><h3>Mathématiques</h3>
</div>
<div class="subject" onclick="openSubject('french')">
<h2>📖</h2><h3>Français</h3>
</div>
<div class="subject" onclick="openSubject('svt')">
<h2>🌱</h2><h3>SVT</h3>
</div>
</div>
</section>

<section id="courses" class="card hidden">
<h2>📚 Les matières</h2>
<div class="subjects">
<div class="subject" onclick="openSubject('math')">🔢 Mathématiques</div>
<div class="subject" onclick="openSubject('french')">📖 Français</div>
<div class="subject" onclick="openSubject('svt')">🌱 SVT</div>
</div>
<div id="lesson"></div>
</section>

<section id="quiz" class="card hidden">
<h2>📝 Exercice de mathématiques</h2>
<p>Combien font 25 + 15 ?</p>
<input id="answer" type="number" placeholder="Écris ta réponse">
<button onclick="checkAnswer()">Vérifier</button>
<p id="result"></p>
</section>

<section id="progress" class="card hidden">
<h2>⭐ Ma progression</h2>
<p>Mes points : <strong id="points">0</strong></p>
<p>Continue à apprendre pour gagner des étoiles !</p>
</section>

</main>

<footer>© Mon École Génie - CE3</footer>

<script>
let score=0;

function show(id){
document.querySelectorAll('main section').forEach(s=>{
s.classList.add('hidden');
});
document.getElementById(id).classList.remove('hidden');
}

function openSubject(subject){
show('courses');
let lessons={
math:"<h3>🔢 Mathématiques</h3><p>Les additions, les soustractions, les multiplications et les nombres.</p>",
french:"<h3>📖 Français</h3><p>Les lettres, les mots, les phrases et la lecture.</p>",
svt:"<h3>🌱 SVT</h3><p>Les plantes, les animaux et le corps humain.</p>"
};
document.getElementById('lesson').innerHTML=
"<div class='card'>"+lessons[subject]+"</div>";
}

function checkAnswer(){
let answer=document.getElementById('answer').value;
let result=document.getElementById('result');

if(answer.trim()===""){
result.textContent="Écris une réponse !";
return;
}

if(Number(answer)===40){
result.textContent="Bravo ! Bonne réponse ! ⭐";
score+=10;
document.getElementById('points').textContent=score;
}else{
result.textContent="Essaie encore !";
}
}
</script>

</body>
</html>
