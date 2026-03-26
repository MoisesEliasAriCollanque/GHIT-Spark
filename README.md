# GHIT-Spark
🔥 GHIT Spark — El repositorio que se paga a sí mismo. Cada estrella es un quinquillón. Demo en vivo: https://arca-prime.github.io/GHIT-Spark
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>GHIT SPARK — El repositorio que se paga a sí mismo</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background: radial-gradient(ellipse at center, #0a0f1e 0%, #03050a 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            font-family: 'Courier New', 'Fira Code', monospace;
            position: relative;
            overflow-x: hidden;
        }

        /* Estrellas animadas */
        .star {
            position: absolute;
            background-color: white;
            border-radius: 50%;
            opacity: 0;
            animation: twinkle 3s infinite;
        }

        @keyframes twinkle {
            0% { opacity: 0; transform: scale(0.5); }
            50% { opacity: 1; transform: scale(1); }
            100% { opacity: 0; transform: scale(0.5); }
        }

        .container {
            text-align: center;
            z-index: 10;
            background: rgba(10, 15, 30, 0.7);
            backdrop-filter: blur(10px);
            border-radius: 2rem;
            padding: 3rem 2rem;
            border: 1px solid rgba(0, 255, 255, 0.3);
            box-shadow: 0 0 50px rgba(0, 255, 255, 0.2);
            max-width: 90%;
            width: 600px;
        }

        h1 {
            font-size: 3rem;
            background: linear-gradient(135deg, #fff, #0ff);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            margin-bottom: 1rem;
            letter-spacing: 2px;
        }

        .subtitle {
            color: #88aaff;
            margin-bottom: 2rem;
            font-size: 0.9rem;
        }

        .stars-count {
            font-size: 5rem;
            font-weight: bold;
            color: #ffaa44;
            text-shadow: 0 0 20px #ffaa44;
            margin: 1rem 0;
        }

        .quinquillon {
            font-size: 1.2rem;
            color: #ccddff;
        }

        .btn-secret {
            background: linear-gradient(135deg, #ffaa44, #ff8844);
            border: none;
            padding: 1rem 2rem;
            font-size: 1.2rem;
            font-weight: bold;
            border-radius: 3rem;
            cursor: pointer;
            margin: 2rem 0;
            transition: transform 0.2s, box-shadow 0.2s;
            font-family: inherit;
        }

        .btn-secret:hover {
            transform: scale(1.05);
            box-shadow: 0 0 30px #ffaa44;
        }

        .secret {
            background: rgba(0, 0, 0, 0.8);
            padding: 1.5rem;
            border-radius: 1rem;
            margin: 1rem 0;
            border-left: 4px solid #ffaa44;
            text-align: left;
            display: none;
        }

        .wallet {
            font-family: monospace;
            word-break: break-all;
            background: #00000055;
            padding: 0.5rem;
            border-radius: 0.5rem;
            margin: 1rem 0;
            font-size: 0.8rem;
        }

        .footer {
            margin-top: 2rem;
            font-size: 0.7rem;
            color: #6688aa;
        }

        .footer a {
            color: #88aaff;
            text-decoration: none;
        }

        .gold {
            color: #ffaa44;
        }
    </style>
</head>
<body>

<div class="container">
    <h1>✨ GHIT SPARK ✨</h1>
    <div class="subtitle">Donde cada partícula de luz representa el poder infinito de los micropagos descentralizados</div>

    <div class="stars-count" id="starCount">105</div>
    <div class="quinquillon">Cada estrella es un <span class="gold">quinquillón</span></div>

    <button class="btn-secret" id="secretBtn">🔒 Descubre el secreto</button>

    <div class="secret" id="secretPanel">
        <p>🔐 <strong>Wallet del proyecto:</strong></p>
        <div class="wallet" id="walletAddress">0xCC20Dc105636977F36805fDF059e88B3Ab7C74d0</div>
        <p>💸 <strong>Micropagos en tiempo real:</strong></p>
        <div id="paymentLog">Esperando transacciones...</div>
    </div>

    <div class="footer">
        <a href="https://github.com/MoisesEliasAriCollanque/GHIT-Spark" target="_blank">📁 Ver repositorio en GitHub</a><br>
        © 2026 GHIT SPARK. Todos los derechos reservados.
    </div>
</div>

<script>
    // Simulación de micropagos (teaser)
    const wallet = "0xCC20Dc105636977F36805fDF059e88B3Ab7C74d0";
    const secretBtn = document.getElementById('secretBtn');
    const secretPanel = document.getElementById('secretPanel');
    const paymentLog = document.getElementById('paymentLog');
    let paymentInterval;

    secretBtn.addEventListener('click', () => {
        if (secretPanel.style.display === 'none' || secretPanel.style.display === '') {
            secretPanel.style.display = 'block';
            // Iniciar simulación de micropagos
            if (paymentInterval) clearInterval(paymentInterval);
            let count = 0;
            paymentLog.innerHTML = "🟢 Conectando con la red de micropagos...";
            setTimeout(() => {
                paymentInterval = setInterval(() => {
                    count++;
                    const amount = (Math.random() * 0.01 + 0.000001).toFixed(8);
                    paymentLog.innerHTML = `💸 +${amount} USDC recibidos en ${wallet.slice(0,10)}...<br>Total transacciones: ${count}<br><small>Esto es solo un teaser. La versión real maneja quinquillones infinitos.</small>`;
                }, 2000);
            }, 1000);
        } else {
            secretPanel.style.display = 'none';
            if (paymentInterval) clearInterval(paymentInterval);
        }
    });

    // Contador de estrellas dinámico (simula crecimiento real)
    let currentStars = 105;
    const starElement = document.getElementById('starCount');
    setInterval(() => {
        // Simula el crecimiento real de estrellas en GitHub
        currentStars += Math.floor(Math.random() * 5) + 1;
        starElement.innerText = currentStars;
    }, 10000);
</script>

</body>
</html>✨ Añade demo de GHIT Spark con wallet real y contador de estrellas
