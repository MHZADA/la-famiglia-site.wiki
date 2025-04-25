<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>La Famiglia | Ristoranti & Marmitaria Italiana</title>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700&family=Open+Sans&display=swap" rel="stylesheet">
  <style>
    body {
      margin: 0;
      font-family: 'Open Sans', sans-serif;
      background-color: #fffaf5;
      color: #333;
    }
    header {
      background-color: #842020;
      color: white;
      text-align: center;
      padding: 2rem 1rem;
    }
    header h1 {
      font-family: 'Playfair Display', serif;
      font-size: 3rem;
      margin: 0;
    }
    nav {
      background-color: #601a16;
      display: flex;
      justify-content: center;
      gap: 2rem;
      padding: 1rem;
    }
    nav a {
      color: white;
      text-decoration: none;
      font-weight: bold;
    }
    .section {
      padding: 2rem 1rem;
      max-width: 900px;
      margin: auto;
    }
    .menu-category {
      margin-bottom: 2rem;
    }
    .menu-category h2 {
      border-bottom: 2px solid #842020;
      padding-bottom: 0.5rem;
      font-family: 'Playfair Display', serif;
      color: #842020;
    }
    .menu-item {
      display: flex;
      justify-content: space-between;
      padding: 0.5rem 0;
      border-bottom: 1px dotted #ccc;
    }
    footer {
      background-color: #601a16;
      color: white;
      text-align: center;
      padding: 1rem;
      margin-top: 2rem;
    }
  </style>
</head>
<body>

<header>
  <h1>La Famiglia</h1>
  <p>Ristoranti / Marmitaria Italiana</p>
</header>

<nav>
  <a href="#antipasti">Antipasti</a>
  <a href="#entrata">Entrata</a>
  <a href="#bevande">Bevande</a>
  <a href="#contato">Contato</a>
</nav>

<main class="section">
  <div class="menu-category" id="antipasti">
    <h2>Antipasti</h2>
    <div class="menu-item"><span>Zuppe do Dia</span><span>R$4</span></div>
    <div class="menu-item"><span>Frutti di Mare</span><span>R$8</span></div>
    <div class="menu-item"><span>Prosciutto di Parma</span><span>R$8</span></div>
    <div class="menu-item"><span>Groviera</span><span>R$6</span></div>
    <div class="menu-item"><span>Mozzarella e Pomodoro</span><span>R$8</span></div>
    <div class="menu-item"><span>Asparagus e Pancetta</span><span>R$10</span></div>
    <div class="menu-item"><span>Insalata d'Agnello</span><span>R$12</span></div>
    <div class="menu-item"><span>Ciabatta e Arugula</span><span>R$11</span></div>
  </div>

  <div class="menu-category" id="entrata">
    <h2>Entrata</h2>
    <div class="menu-item"><span>Penne al Telefono</span><span>R$20</span></div>
    <div class="menu-item"><span>Farfalle alla Genovese</span><span>R$18</span></div>
    <div class="menu-item"><span>Spaghettini alla Bolognese</span><span>R$16</span></div>
    <div class="menu-item"><span>Ciavale Salmone Panini</span><span>R$19</span></div>
    <div class="menu-item"><span>Salsa Tartufata</span><span>R$15</span></div>
    <div class="menu-item"><span>Penne El Magnifico</span><span>R$20</span></div>
  </div>

  <div class="menu-category" id="bevande">
    <h2>Bevande</h2>
    <div class="menu-item"><span>Tè Freddo Limone</span><span>R$2</span></div>
    <div class="menu-item"><span>Tè Freddo Menta</span><span>R$2</span></div>
    <div class="menu-item"><span>Pompelo</span><span>R$2</span></div>
    <div class="menu-item"><span>Uva Nera</span><span>R$2</span></div>
    <div class="menu-item"><span>Água Mineral</span><span>R$2</span></div>
  </div>
</main>

<footer id="contato">
  <p>Avenida Fagundes, 217 - Cravinhos, SP</p>
  <p>Faça seu pedido pelo WhatsApp: (16) 9XXXX-XXXX</p>
  <p>&copy; 2025 La Famiglia</p>
</footer>

</body>
</html>
