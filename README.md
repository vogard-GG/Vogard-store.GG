<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Achados do Dragov</title>
<style>
*{box-sizing:border-box}
body{margin:0;font-family:Arial,sans-serif;background:#fff;color:#111}
header{background:#0b3d91;padding:16px;color:#fff;position:sticky;top:0}
header h1{margin:0 0 10px;font-size:20px}
#busca{width:100%;padding:10px;border:0;border-radius:6px;font-size:16px}
#cats{display:flex;gap:8px;overflow-x:auto;padding:12px}
.cat{white-space:nowrap;padding:8px 14px;border:1px solid #0b3d91;border-radius:20px;background:#fff;color:#0b3d91;font-size:14px}
.cat.ativa{background:#0b3d91;color:#fff}
#grade{display:grid;grid-template-columns:repeat(2,1fr);gap:12px;padding:12px}
@media(min-width:700px){#grade{grid-template-columns:repeat(4,1fr)}}
.card{border:1px solid #ddd;border-radius:10px;overflow:hidden;box-shadow:0 1px 4px rgba(0,0,0,.1);display:flex;flex-direction:column}
.card img{width:100%;aspect-ratio:1/1;object-fit:cover;background:#eee}
.info{padding:10px;display:flex;flex-direction:column;gap:6px;flex:1}
.nome{font-size:14px;font-weight:bold}
.desc{font-size:12px;color:#555}
.preco{color:#0b3d91;font-weight:bold}
.btn{margin-top:auto;display:block;text-align:center;background:#d71920;color:#fff;text-decoration:none;padding:10px;border-radius:6px;font-weight:bold;font-size:14px}
footer{padding:16px;font-size:12px;color:#666;text-align:center}
</style>
</head>
<body>
<header>
<h1>Achados do Dragov</h1>
<input id="busca" type="search" placeholder="Buscar produto...">
</header>
<div id="cats"></div>
<div id="grade"></div>
<footer>Alguns links são de afiliado. Posso receber uma comissão sem custo extra para você.</footer>

<script>
// ===== EDITE AQUI: seus produtos =====
// Para adicionar um produto, copie um bloco inteiro (de { até },) e cole abaixo.
const PRODUTOS = [
  {
    nome: "Produto de exemplo 1",
    descricao: "Uma frase sobre o produto",
    preco: "R$ 99,90",
    categoria: "Beleza",
    foto: "https://via.placeholder.com/300",
    link: "https://www.mercadolivre.com.br"
  },
  {
    nome: "Produto de exemplo 2",
    descricao: "Uma frase sobre o produto",
    preco: "R$ 199,90",
    categoria: "Celulares",
    foto: "https://via.placeholder.com/300",
    link: "https://www.amazon.com.br"
  },
  {
    nome: "Produto de exemplo 3",
    descricao: "Uma frase sobre o produto",
    preco: "R$ 59,90",
    categoria: "Moda",
    foto: "https://via.placeholder.com/300",
    link: "https://shopee.com.br"
  }
];
// Categorias aceitas: Beleza, Celulares, Eletrônicos, Uso diário, Moda
// ===== FIM DA ÁREA DE EDIÇÃO =====

const categorias=['Todos','Beleza','Celulares','Eletrônicos','Uso diário','Moda'];
let catAtual='Todos';

function desenhaCats(){
  const el=document.getElementById('cats');
  el.innerHTML='';
  categorias.forEach(c=>{
    const b=document.createElement('button');
    b.className='cat'+(c===catAtual?' ativa':'');
    b.textContent=c;
    b.onclick=()=>{catAtual=c;desenhaCats();desenhaGrade();};
    el.appendChild(b);
  });
}

function desenhaGrade(){
  const termo=document.getElementById('busca').value.toLowerCase();
  const grade=document.getElementById('grade');
  grade.innerHTML='';
  PRODUTOS.forEach(p=>{
    if(catAtual!=='Todos'&&p.categoria!==catAtual)return;
    if(termo&&!(p.nome+' '+p.descricao).toLowerCase().includes(termo))return;
    const card=document.createElement('div');
    card.className='card';
    card.innerHTML='<img alt=""><div class="info"><div class="nome"></div><div class="desc"></div><div class="preco"></div><a class="btn" target="_blank" rel="noopener sponsored">Ver na loja</a></div>';
    card.querySelector('img').src=p.foto;
    card.querySelector('.nome').textContent=p.nome;
    card.querySelector('.desc').textContent=p.descricao;
    card.querySelector('.preco').textContent=p.preco;
    card.querySelector('.btn').href=p.link;
    grade.appendChild(card);
  });
}

document.getElementById('busca').addEventListener('input',desenhaGrade);
desenhaCats();
desenhaGrade();
</script>
</body>
</html>
