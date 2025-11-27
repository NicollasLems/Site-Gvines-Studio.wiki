# HTML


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


# Imagens utilizadas

## Icones
1. <img width="60" height="60" alt="miniathenes" src="https://github.com/user-attachments/assets/5def3257-5211-4663-a37c-f3816191d508" />

2. <img width="60" height="60" alt="email (2)" src="https://github.com/user-attachments/assets/b9674fd3-6d9c-44b9-a501-e95b125dfa04" />

3. <img width="60" height="60" alt="endere" src="https://github.com/user-attachments/assets/809b551d-e33f-449e-aa58-c15046330b74" />

4. <img width="60" height="60" alt="telgv" src="https://github.com/user-attachments/assets/baa0b34c-ea72-4b1c-a60a-10827db01ee5" />

## Empresas parceiras

1. <img width="250" height="149" alt="4GInovattion" src="https://github.com/user-attachments/assets/3c4910b5-79f2-4025-af35-b197890c349e" />

2. <img width="250" height="149" alt="Codimbus" src="https://github.com/user-attachments/assets/a29766e4-41c3-48a3-a58e-1986e24ebf62" />

3. <img width="250" height="149" alt="Cogitare-Path" src="https://github.com/user-attachments/assets/58fe41c5-f856-4f60-8b41-d0b153f10e8a" />

4. <img width="250" height="149" alt="Enotita" src="https://github.com/user-attachments/assets/5016251b-39cc-45e2-a5ec-b82bc0db551b" />

5. <img width="250" height="149" alt="Rapportia" src="https://github.com/user-attachments/assets/5232601c-8517-4c51-95d6-27aa614e7310" />

## Gvines

1. <img width="450" height="225" alt="GVINES" src="https://github.com/user-attachments/assets/a145b033-871c-4d56-a2a7-1da4a476afa2" />

2. <img width="300" height="400" alt="Athenes" src="https://github.com/user-attachments/assets/18028ff2-1ac8-483c-8c00-018d6a4b0e28" />

3. <img width="500" height="300" alt="Fotita do grupo2" src="https://github.com/user-attachments/assets/8e4aac7d-efb0-4d14-8014-7265d4ab8fc7" />





 

