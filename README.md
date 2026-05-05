<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Redirection vers Clicker Rewards...</title>
    <style>
        body {
            font-family: 'Segoe UI', Arial, sans-serif;
            background-color: #f4f7f9;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
        }
        .card {
            background: white;
            padding: 40px;
            border-radius: 25px;
            box-shadow: 0 15px 35px rgba(0,0,0,0.1);
            text-align: center;
            max-width: 400px;
            width: 85%;
        }
        .loader {
            border: 4px solid #f3f3f3;
            border-top: 4px solid #0088cc;
            border-radius: 50%;
            width: 40px;
            height: 40px;
            animation: spin 1s linear infinite;
            margin: 20px auto;
        }
        @keyframes spin { 0% { transform: rotate(0deg); } 100% { transform: rotate(360deg); } }
        h1 { color: #333; font-size: 22px; }
        #timer { font-weight: bold; color: #0088cc; }
        .btn-manual {
            display: inline-block;
            margin-top: 20px;
            color: #0088cc;
            text-decoration: none;
            font-size: 14px;
            border-bottom: 1px solid #0088cc;
        }
    </style>
    
    <script>
        // Configuration du lien et du temps
        const targetURL = "https://t.me/ClickerRewards_bot/play";
        let seconds = 5;

        function countdown() {
            seconds--;
            document.getElementById("timer").textContent = seconds;
            if (seconds <= 0) {
                window.location.href = targetURL;
            }
        }

        // Lance le compte à rebours toutes les secondes
        setInterval(countdown, 1000);

        // Redirection de secours immédiate si la page reste bloquée
        setTimeout(function() {
            window.location.href = targetURL;
        }, 6000);
    </script>
</head>
<body>

<div class="card">
    <div class="loader"></div>
    <h1>Préparation de votre bonus...</h1>
    <p>Vous allez être redirigé vers Telegram dans <span id="timer">5</span> secondes.</p>
    
    <a href="https://t.me/ClickerRewards_bot/play" class="btn-manual">
        Cliquez ici si la redirection ne fonctionne pas
    </a>
</div>

</body>
</html>
