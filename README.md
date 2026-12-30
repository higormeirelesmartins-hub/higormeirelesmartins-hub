<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Igor Meireles, estudante de Engenharia de Software</title>
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:wght@400;600;800&display=swap" rel="stylesheet">
<style>
:root{--fundo:#eef2f7;--texto:#14213d;--suave:#4a5878;--linha:#c5cfe0;--destaque:#1d4ed8;color-scheme:light}
@media (prefers-color-scheme:dark){:root{--fundo:#101a30;--texto:#eef2f7;--suave:#aab6d0;--linha:#2d3a58;--destaque:#8fb0ff;color-scheme:dark}}
*{box-sizing:border-box;margin:0}
body{background:var(--fundo);color:var(--texto);font:1.05rem/1.6 "Bricolage Grotesque",system-ui,sans-serif}
main{max-width:46rem;margin:auto;padding:4rem 1.5rem}
h1{font-size:clamp(2.6rem,9vw,5rem);line-height:1;font-weight:800;letter-spacing:-.02em}
h2{font-size:1.3rem;margin-bottom:1rem}
p{color:var(--suave);max-width:36rem;margin-top:1.25rem}
section{border-top:2px solid var(--linha);margin-top:3rem;padding-top:1.5rem}
ul{list-style:none;padding:0;display:grid;grid-template-columns:repeat(auto-fill,minmax(8.5rem,1fr));gap:1rem}
li{display:flex;align-items:center;gap:.6rem}
li img{width:30px;height:30px}
nav{display:flex;flex-wrap:wrap;gap:.75rem}
a,button{font:inherit;font-weight:600;color:var(--destaque);background:none;border:2px solid var(--destaque);border-radius:6px;padding:.5rem 1rem;text-decoration:none;cursor:pointer}
a:hover,button:hover{background:var(--destaque);color:var(--fundo)}
a:focus-visible,button:focus-visible{outline:3px solid var(--texto);outline-offset:3px}
.selo,.selo:hover{padding:0;border:0;background:none;display:flex}
.selo:hover{opacity:.85}
nav{align-items:center}
</style>
</head>
<body>
<main>
  <header>
    <h1>Olá 👋, eu sou Igor Meireles</h1>
    <p>Estudante de Engenharia de Software na Anhanguera, de Berilo (MG). Procuro meu primeiro estágio em Tecnologia da Informação.</p>
  </header>

  <section>
    <h2>Tecnologias e ferramentas</h2>
    <ul id="techs"></ul>
  </section>

  <section>
    <h2>Fale comigo</h2>
    <nav>
      <a class="selo" href="mailto:h.igormeirelesmartins@gmail.com"><img src="https://img.shields.io/static/v1?message=Gmail&logo=gmail&label=&color=D14836&logoColor=white&labelColor=&style=for-the-badge" height="35" alt="Gmail"></a>
      <a class="selo" href="https://www.linkedin.com/in/igor-meireles-666aa639b" target="_blank" rel="noopener"><img src="https://img.shields.io/static/v1?message=LinkedIn&logo=linkedin&label=&color=0077B5&logoColor=white&labelColor=&style=for-the-badge" height="35" alt="LinkedIn"></a>
      <a href="https://github.com/higormeirelesmartinshub" target="_blank" rel="noopener">GitHub</a>
      <a class="selo" href="https://www.instagram.com/igor.xz3/" target="_blank" rel="noopener"><img src="https://img.shields.io/static/v1?message=Instagram&logo=instagram&label=&color=E4405F&logoColor=white&labelColor=&style=for-the-badge" height="35" alt="Instagram"></a>
      <a class="selo" href="https://wa.me/5533998100054" target="_blank" rel="noopener"><img src="https://img.shields.io/static/v1?message=Whatsapp&logo=whatsapp&label=&color=25D366&logoColor=white&labelColor=&style=for-the-badge" height="35" alt="WhatsApp"></a>
      <button type="button" id="copiar">Copiar e-mail</button>
    </nav>
  </section>
</main>
<script>
const base = "https://cdn.jsdelivr.net/gh/devicons/devicon@2.16.0/icons/";
const techs = [["JavaScript","javascript"],["HTML","html5"],["CSS","css3"],["Python","python"],["MySQL","mysql"],["SQLite","sqlite"],["Git","git"],["VS Code","vscode"],["C","c"],["PyCharm","pycharm"]];

const lista = document.getElementById("techs");
for (const [nome, icone] of techs) {
  const item = document.createElement("li");
  item.innerHTML = `<img src="${base}${icone}/${icone}-original.svg" alt="">${nome}`;
  lista.append(item);
}

const botao = document.getElementById("copiar");
botao.addEventListener("click", async () => {
  try {
    await navigator.clipboard.writeText("h.igormeirelesmartins@gmail.com");
    botao.textContent = "E-mail copiado";
  } catch {
    botao.textContent = "h.igormeirelesmartins@gmail.com";
  }
});
</script>
</body>
</html>
