[index.html](https://github.com/user-attachments/files/22625044/index.html)
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Awesome Mini App</title>
    <!-- Подключаем SDK Telegram -->
    <script src="https://telegram.org/js/telegram-web-app.js"></script>
    <style>
        body {
            font-family: sans-serif;
            text-align: center;
            margin: 0;
            padding: 20px;
            /* Важно: Фон подстраивается под тему Telegram */
            background-color: var(--tg-theme-bg-color, #ffffff);
            color: var(--tg-theme-text-color, #000000);
        }
        
        button {
            background-color: var(--tg-theme-button-color, #50a8eb);
            color: var(--tg-theme-button-text-color, #ffffff);
            border: none;
            padding: 10px 20px;
            border-radius: 10px;
            cursor: pointer;
        }
    </style>
</head>

<body>
    <h1>Привет, мир!</h1>
    <p>Это мой первый Mini App в Telegram!</p>
    <button onclick="showUserData()">Кто я?</button>
    <p id="user-data"></p>

    <script>
        // Инициализируем Mini App
        let tg = window.Telegram.WebApp;

        // Показываем главную кнопку (внизу экрана)
        tg.MainButton.setText("Сделать что-то крутое").show();

        // Функция, которая сработает при нажатии на главную кнопку
        tg.MainButton.onClick(() => {
            tg.showPopup({
                title: "Ура!",
                message: "Главная кнопка нажата! Данные можно отправить боту."
            });
            // tg.sendData("Данные для бота"); // Можно отправить данные боту и закрыть приложение
        });

        // Наша кастомная функция для кнопки "Кто я?"
        function showUserData() {
            const user = tg.initDataUnsafe.user; // Получаем данные пользователя
            if (user) {
                document.getElementById('user-data').innerText = Тебя зовут $ {
                    user.first_name
                }(@$ {
                    user.username
                });
            } else {
                document.getElementById('user-data').innerText = Не удалось получить данные.Открой меня через бота!;
            }
        }

        // Расширяем приложение на весь экран (опционально)
        tg.expand();
    </script>
</body>

</html>
