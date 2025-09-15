<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Yūkyu no Hana - 悠久の花</title>
  <style>
    body {
      margin: 0;
      font-family: "Georgia", serif;
      background-color: #fdfcf8;
      color: #111;
    }

    header {
      background: linear-gradient(to right, #000, #222);
      color: white;
      text-align: center;
      padding: 40px 20px;
      position: relative;
    }

    header img {
      width: 140px;
      border-radius: 50%;
      border: 3px solid gold;
    }

    header h1 {
      font-size: 2.5em;
      margin: 10px 0 0;
      color: gold;
    }

    header p {
      font-size: 1.2em;
      font-style: italic;
      margin-top: 5px;
    }

    section {
      padding: 50px 20px;
      max-width: 900px;
      margin: auto;
    }

    h2 {
      text-align: center;
      font-size: 2em;
      margin-bottom: 20px;
      color: #c59fc9; /* rosa */
    }

    .menu {
      background: #fff;
      border: 2px solid #e6e6e6;
      padding: 20px;
      border-radius: 10px;
    }

    .menu h3 {
      color: #d4af37; /* dorado */
      border-bottom: 1px solid #ddd;
      padding-bottom: 5px;
    }

    .menu ul {
      list-style: none;
      padding: 0;
    }

    .menu li {
      margin: 8px 0;
      font-size: 1.1em;
    }

    .reviews, .reservaciones {
      background: #faf6f2;
      border: 1px solid #e5e5e5;
      border-radius: 8px;
      padding: 20px;
    }

    footer {
      background: #111;
      color: #fff;
      text-align: center;
      padding: 15px;
      font-size: 0.9em;
      margin-top: 40px;
    }
  </style>
</head>
<body>

  <!-- Encabezado -->
  <header>
    <img src="logo-koi.jpeg" alt="Logo Yūkyu no Hana">
    <h1>悠久の花 - Yūkyu no Hana</h1>
    <p>🌸 Restaurante con Estrella Michelin 🌸</p>
  </header>

  <!-- Menú -->
  <section class="menu">
    <h2>MENÚ</h2>

    <h3>HINODE 🌅 (Salida del sol)</h3>
    <ul>
      <li>Arroz</li>
      <li>Chawanmushi</li>
      <li>Miso Kyju</li>
      <li>Tai no sashimi</li>
    </ul>

    <h3>SHOGŌ ☀️ (Medio día)</h3>
    <ul>
      <li>Hamachi</li>
      <li>Onigiri de salmón</li>
      <li>Onigiri de unagi</li>
      <li>Flor sakura con té</li>
    </ul>

    <h3>YŪYAKE 🌇 (Atardecer)</h3>
    <ul>
      <li>Yakizakana — €58</li>
      <li>Wagyu beef — €120</li>
      <li>Matcha Yuyake roll — €130</li>
    </ul>

    <h3>YŪGURE 🌙 (Entrada de la luna)</h3>
    <ul>
      <li>Sake</li>
      <li>Vino de temporada</li>
      <li>Limonadas minerales — €10</li>
    </ul>
  </section>

  <!-- Reseñas -->
  <section class="reviews">
    <h2>Valoraciones Internacionales</h2>
    <p>⭐⭐⭐⭐⭐ — “Una experiencia sublime, el arte japonés llevado a la mesa.”</p>
    <p>⭐⭐⭐⭐⭐ — “La perfección en cada detalle, desde el atardecer hasta el último sorbo de sake.”</p>
  </section>

  <!-- Reservaciones -->
  <section class="reservaciones">
    <h2>Reservaciones</h2>
    <p>📌 Contamos únicamente con reservaciones.  
    Cupo limitado a <strong>50 personas</strong>.</p>
    <form>
      <label>Nombre: <input type="text" required></label><br><br>
      <label>Correo: <input type="email" required></label><br><br>
      <label>Fecha: <input type="date" required></label><br><br>
      <label>Personas: <input type="number" min="1" max="50" required></label><br><br>
      <button type="submit">Reservar</button>
    </form>
  </section>

  <!-- Footer -->
  <footer>
    <p>Yūkyu no Hana 🌸 | Restaurante con Estrella Michelin</p>
    <p>&copy; 2025 Todos los derechos reservados</p>
  </footer>

</body>
</html> 
