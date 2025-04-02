<!DOCTYPE html><html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Serviço de Beta Reader</title>
    <link rel="stylesheet" href="styles.css">
    <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"></script>
</head>
<body>
    <header>
        <h1 class="fade-in">Serviço de Beta Reader</h1>
        <p class="fade-in">Leitura crítica e sugestões para aprimorar seu manuscrito.</p>
    </header><section class="parallax">
    <div class="content">
        <h2>Análise Profunda</h2>
        <p>Receba feedback detalhado sobre seu livro.</p>
    </div>
</section>

<section class="about">
    <h2 class="fade-in">Sobre o Serviço</h2>
    <p class="fade-in">Nosso serviço de Beta Reading oferece análise completa e detalhada do seu texto, focando em narrativa, coerência e estilo.</p>
</section>

<section class="contact">
    <h2 class="fade-in">Entre em Contato</h2>
    <form>
        <input type="text" placeholder="Seu Nome" required>
        <input type="email" placeholder="Seu Email" required>
        <textarea placeholder="Sua Mensagem" required></textarea>
        <button type="submit">Enviar</button>
    </form>
</section>

<script>
    gsap.from('.fade-in', { opacity: 0, y: 50, duration: 1, stagger: 0.3 });
</script>

</body>
</html>
