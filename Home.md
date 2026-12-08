<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Denis Sanou</title>
<style>
  :root { --bg:#0e0f14; --card:#171923; --text:#e6e8ef; --muted:#9aa0b4; --accent:#6c63ff; }
  * { box-sizing:border-box; margin:0; padding:0; }
  body { background:var(--bg); color:var(--text); font-family:system-ui,sans-serif; line-height:1.6; }
  header { padding:48px 20px 32px; text-align:center; }
  header h1 { font-size:2rem; }
  header p { color:var(--muted); margin-top:8px; }
  nav { display:flex; justify-content:center; gap:20px; padding:12px; position:sticky; top:0; background:var(--bg); border-bottom:1px solid #222536; }
  nav a { color:var(--muted); text-decoration:none; }
  nav a:hover { color:var(--accent); }
  section { max-width:700px; margin:0 auto; padding:32px 20px; }
  h2 { color:var(--accent); margin-bottom:16px; }
  .card { background:var(--card); border-radius:12px; padding:16px; margin-bottom:12px; }
  .card h3 { margin-bottom:4px; }
  .card p { color:var(--muted); }
  blockquote { border-left:3px solid var(--accent); padding-left:12px; margin-bottom:14px; color:var(--text); }
  button { background:var(--accent); color:#fff; border:0; border-radius:8px; padding:10px 16px; font-size:1rem; }
  footer { text-align:center; color:var(--muted); padding:32px 20px; font-size:.85rem; }
</style>
</head>
<body>

<header>
  <h1>Denis Sanou</h1>
  <p>Apprendre, créer, progresser chaque jour.</p>
</header>

<nav>
  <a href="#apropos">À propos</a>
  <a href="#presentations">Présentations</a>
  <a href="#motivation">Motivation</a>
</nav>

<section id="apropos">
  <h2>À propos</h2>
  <p>Je suis en train d'apprendre l'informatique : Termux, Python et la cybersécurité. Ce site rassemble mes présentations et mes idées pour rester motivé.</p>
</section>

<section id="presentations">
  <h2>Présentations</h2>
  <div class="card">
    <h3>Ma première présentation</h3>
    <p>Décris ici ton projet en une ou deux phrases.</p>
  </div>
  <div class="card">
    <h3>Mon parcours en informatique</h3>
    <p>Ce que j'apprends et mes objectifs.</p>
  </div>
</section>

<section id="motivation">
  <h2>Motivation</h2>
  <blockquote id="citation">Un petit pas chaque jour vaut mieux qu'un grand pas jamais.</blockquote>
  <button onclick="nouvelle()">Une autre idée</button>
</section>

<footer>© 2026 Denis Sanou</footer>

<script>
  const idees = [
    "Un petit pas chaque jour vaut mieux qu'un grand pas jamais.",
    "Chaque erreur est une leçon, pas un échec.",
    "Commence là où tu es, avec ce que tu as.",
    "La régularité bat le talent.",
    "Apprendre une chose par jour, c'est 365 choses par an."
  ];
  function nouvelle() {
    const i = Math.floor(Math.random() * idees.length);
    document.getElementById("citation").textContent = idees[i];
  }
</script>
</body>
</html>