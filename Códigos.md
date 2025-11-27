# **HTML**


## Início do html 
Essa área do código HTML inicia a criação do index e adiciona também os links responsáveis pelo css. Além disso é possível observar uma header com 4 refs: "empresa, equipe, parceiros e contato"

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>GVINES STUDIOS</title>
  <link rel="shortcut icon" href="img/icones/miniathenes.png">
  <link rel="stylesheet" href="css/style.css">
  
</head>
<body>
  <header>
    <img src="img/GVINES.png" alt="GVINES Logo">
    <nav>
      <a href="#empresa">Nossa Empresa</a>
      <a href="#equipe">Nossa Equipe</a>
      <a href="#parceiros">Nossos Parceiros</a>
      <a href="#contato">Contato</a>
    </nav>
  </header>
```


## Meio do html

Essa área é responsavel pelas sections do html, elas contêm o anúncio do jogo Odisseia Solar, a descrição da empresa, os cards de missão, visão e valores, a nossa equipe, a nossa mascote e por fim as empresas parceiras da gvines

```html
<section class="text-hero">
    <h2>EM BREVE</h2>
    <p>Um jogo sobre lutar contra a escuridão.</p>
  </section>

   <section class="hero">
  </section>

 <button onclick="saibaMais()">SAIBA MAIS</button>

  <section class="empresa-section" id="empresa">
    <div class="empresa-text">
      <h3>NOSSA EMPRESA</h3>
      <p><strong>"Uma história, Vários Significados"</strong></p>
      <p>A Gvines Studio é uma empresa que produz jogos por demanda de um cliente, entregando o que pede com objetivo de mostrar nossa criatividade, sempre focando em passar uma mensagem fictícia a o nosso universo de jogos tem. No mercado de jogos temos como objetivo incentivar a parceria como meio para melhor produção e entrega de produtos.</p>
    </div>
    <div class="empresa-logo">
      <img src="img/GVINES.png" alt="GVINES Studio Logo">
    </div>
  </section>

  <section class="cards">
    <div class="card">
      <h4>MISSÃO</h4>
      <p>Desenvolver jogos que construam laços com o público.</p>
    </div>
    <div class="card">
      <h4>VISÃO</h4>
      <p>Ser referência no desenvolvimento de jogos no Brasil.</p>
    </div>
    <div class="card">
      <h4>VALORES</h4>
      <p>Diversidade, Criatividade e Acessibilidade.</p>
    </div>
  </section>

  <section class="equipe-section" id="equipe">
    <div class="equipe-text">
      <h3>NOSSA EQUIPE</h3>
      <p>Nossa equipe é composta por cinco integrantes ocupando as mais diversas funções no desenvolvimento de projetos. Com membros competentes, otimizamos nossos trabalhos designando objetivos individuais para cada membro, garantindo a execução acelerada do projeto. Fundada em 2025, a equipe é composta por Enzo Luciano da Silva, Gabriel Barbosa Soares, Isaque Dias, Nicollas Lemes de Matos e Sabrina Caetano Nascimento.</p>
    </div>
    <div class="equipe-img">
      <img src="/img/Fotita do grupo.jpg" alt="Foto da Equipe GVINES">
    </div>
  </section>

  <section class="mascote-section">
    <h3>NOSSO MASCOTE</h3>
    <div class="mascote-container">
      <img src="img/Athenes.png" alt="Mascote GVINES">
      <div class="texto-Athenes">
      <p>Esta é Athenes, mascote e símbolo de nossa empresa. Ela é uma coruja da raça Jacurutu(Bubo Virginianus) e representa nossa diversidade, adaptação e sabedoria. Ela possui detalhes que a tornam um ser místico e especial, sendo estes sua capa e as constelações observadas em sua roupa e penugem. Sua paleta de cores é definida com base nas cores de nossa empresa, e uma versão simplificada de Athenes é utilizada na nossa logo.
     </p>
      </div>
    </div>
  </section>

  <section class="parceiros-section" id="parceiros">
    <h3>NOSSOS PARCEIROS</h3>
    <div class="carousel">
      <!--<button class="carousel-btn left" onclick="scrollCarousel(-1)">&#10094;</button>-->
      <div class="carousel-track">
        <img src="/img/4GInovattion.png" alt="4GInovattion">
        <img src="/img/Codimbus.png" alt="Codimbus">
        <img src="/img/Cogitare-Path.png" alt="Cogitare-Path">
        <img src="/img/Enotita.png" alt="Enotita">
        <img src="/img/Rapportia.png" alt="Rapportia">

      </div>
      <!--<button class="carousel-btn right" onclick="scrollCarousel(1)">&#10095;</button>-->
    </div>
  </section>
```

## Fim do html

Na parte final do html temos o footer(rodapé) do site, contendo informações de contato da empresa, o selo de Copyright afim de manter os direitos autorais reservados á empresa e a logo da mesma.

```html
<footer id="contato">
    <div class="footer-content">
      <div class="footer-contact">
        <p><img src="img/icones/email (2).png" alt="Email"> <a href="https://mail.google.com/mail/?view=cm&fs=1&to=gvinesstudio@gmail.com">gvinesstudio@gmail.com</a></p>
        <p><img src="img/icones/endere.png" alt="Endereço"> Rua Estela, 515, Vila Mariana, São Paulo - SP</p>
        <p><img src="img/icones/telgv.png" alt="Telefone"> (11) 92057-3636</p>
      </div>
      <div class="footer-logo">
        <img src="img/GVINES.png">
      </div>
    </div>
    <p class="footer-copy">&copy; 2025 Gvines Studio Inc. All rights reserved</p>
  </footer>

  <script src="js/script.js"></script>
</body>
</html>
```

# CSS

## Inicio do css

Estilização da Navigation Bar(Barra de navegação) a partir do css, ajustando principlamente cores e tamanhos de cada objeto presente na área

```css
@layer banner-text, gradiente, banner-img;

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: 'Times New Roman', Times, serif;
}

body {
  background-color: #111;
  color: white;
  font-family: Arial, sans-serif;
}

header {
  background-color: #000;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px 20px;
}

header img {
  height: 40px;
}

nav a {
  color: white;
  margin: 0 15px;
  text-decoration: none;
  border-bottom: 2px solid transparent;
  background-image: none;
}

nav a:hover {
  border-bottom: 2px solid #9b5de5;
}
```

## Meio do css

A área a seguir cuida de estilização das sections e containers da descrição da empresa, equipe, missão, visão e valores, mascote e do banner utilizado para a anunciação do jogo

```css
@layer banner-text{
  .text-hero{
  padding: 60px 20px;
  text-align: left;
  min-height: 300px;
  font-size: 20px;
  color: white;
  position: absolute;
  left: 40px;
  z-index: index 10;
  }
}

@layer gradiente{
  .hero{
    mask-image: linear-gradient(to left ,#222, #22222200);
  }
}

@layer banner-image{
  .hero{
  width: 100%;
  height: 275px;
  background-image: url(/img/Cenas.png);
  background-size: contain;
  position: relative;
  }
}

/*.hero {
  padding: 60px 20px;
  text-align: left;
  min-height: 300px;
  font-size: 20px;   
  background-image: url(/img/Cenas.png);
  background-size: contain;
  mask-image: linear-gradient(to left ,#222, #22222260);
}*/

.text-hero h2 {
  position: relative;
  font-size: 24px;
  margin-bottom: 10px;
  top: 50px;

}

.text-hero p {
  margin-bottom: 20px;
  position: relative;
  top: 50px;

}

button {
  position: relative;
  left: 40px;
  bottom: 140px;
  background-color: #d17fff;
  border: none;
  padding: 15px 25px;
  color: white;
  font-weight: bold;
  cursor: pointer;
}

.empresa-section {
  display: flex;
  padding: 40px 20px;
  align-items: center;
  justify-content: space-around;
}

.empresa-text {
  max-width: 700px;
  font-size: 25px;
  text-align: justify;

}

.empresa-text h3 {
  font-size: 20px;
  border-bottom: 2px solid #9b5de5;
  display: inline-block;
  margin-bottom: 10px;
}

.empresa-logo img {
  width: 450px;
}

.cards {
  display: flex;
  justify-content: center;
  gap: 20px;
  padding: 40px 20px;
}

.card {
  background-color: #9b5de5;
  padding: 40px;
  border-radius: 10px;
  width: 300px;
  font-size: 25px;
  text-align: center;
}

.card h4 {
  font-size: 18px;
  margin-bottom: 10px;
}

.equipe-section {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  padding: 40px 20px;
  gap: 40px;
}

.equipe-text {
  margin-left: 30px;
  text-align: justify;
  max-width: 700px;
  font-size: 30px;
}

.equipe-text h3 {
  font-size: 20px;
  border-bottom: 2px solid #9b5de5;
  display: inline-block;
  margin-bottom: 10px;
}

.equipe-img img {
  position: relative;
  top: 32px;
  max-width: 90%;
  border-radius: 8px;
  float: right;
  margin-right: 30px;
}

.mascote-section {
  padding: 40px 20px;
}

.mascote-section h3 {
  font-size: 20px;
  border-bottom: 2px solid #9b5de5;
  display: inline-block;
  margin-bottom: 20px;
  padding-bottom: 5px;
  color: white;
}

.texto-Athenes {
  text-align: justify;
  max-width: 700px;
  color: white;
  font-size: 30px;
}

.mascote-container {
  display: flex;
  align-items: center;
  gap: 40px;
  flex-wrap: wrap;
}

.mascote-container img {
  width: 400px;
}
```

## Fim do css

A parte final do css constitui-se na estilização do footer(rodapé) do site, ajustando os Id's em cor, tamanho, estilo de texto e outros, além de também contar com o ajuste de imagens

```css

#contato {
  background-color: #222;
  color: #ccc;
  padding: 30px 20px;
}


.footer-content {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  flex-wrap: wrap;
}


.footer-contact p {
  display: flex;
  align-items: center;
  margin: 8px 0;
  font-size: 0.95rem;
}

/* Ícones de contato */
.footer-contact img {
  width: 20px;
  margin-right: 10px;
 
}

/* Links */
.footer-contact a {
  color: #ccc;
  text-decoration: none;
}

.footer-contact a:hover {
  text-decoration: underline;
}

/* Logo */
.footer-logo img {
  height: 80px;
  margin-top: 10px;
}

/* Direitos autorais */
.footer-copy {
  text-align: center;
  margin-top: 20px;
  font-size: 0.85rem;
  color: #aaa;
}

/* Responsivo */
@media (max-width: 768px) {
  .footer-content {
    flex-direction: column;
    align-items: flex-start;
  }

  .footer-logo {
    margin-top: 20px;
  }

  .footer-copy {
    text-align: left;
  }
}

```

# JavaScript
## Função Saiba Mais
O JavaScript foi utilizado apenas para a função "Saiba Mais" gerar um alert mostrando uma mensagem "Em breve" para o usúario

```JavaScript
function saibaMais() {
  alert("Mais informações em breve!");
}
```