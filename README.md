<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Important Question 😄</title>

    <style>
        body {
            margin: 0;
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #ff9a9e, #fad0c4);
            overflow: hidden;
        }
.hide {
    display: none;
}
        .container {
            text-align: center;
            background: white;
            padding: 50px 60px;
            border-radius: 20px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.2);
            position: relative;
            min-width: 320px;
        }

        h1 {
            margin-bottom: 40px;
            font-size: 28px;
            color: #333;
        }

        .btn {
            padding: 12px 28px;
            font-size: 18px;
            border: none;
            border-radius: 30px;
            cursor: pointer;
            transition: all 0.3s ease;
            margin: 10px;
        }

        .yes-btn {
            background: #4CAF50;
            color: white;
            box-shadow: 0 8px 15px rgba(76, 175, 80, 0.3);
        }

        .yes-btn:hover {
            transform: scale(1.1);
            box-shadow: 0 12px 20px rgba(76, 175, 80, 0.4);
        }

        .no-btn {
            background: #f44336;
            color: white;
            position: absolute;
            box-shadow: 0 8px 15px rgba(244, 67, 54, 0.3);
        }

        #resultMessage {
            margin-top: 30px;
            font-size: 20px;
            color: #4CAF50;
            font-weight: bold;
            display: none;
            animation: fadeIn 0.6s ease forwards;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>

<body>
    <div class="container" id="mainpa">
        <h1>Will you be my Valentine? 😁</h1>
        <button class="btn yes-btn" onclick="sayYes()">Yes</button>
        <button class="btn no-btn" id="noBtn">No</button>

        <div id="resultMessage">You take good decision!! Meet you soon 🎉</div>
    </div>

    <script>
        const noBtn = document.getElementById("noBtn");

        function moveButton() {
            const container = document.querySelector(".container");
            const maxX = container.clientWidth - noBtn.offsetWidth;
            const maxY = container.clientHeight - noBtn.offsetHeight;

            const randomX = Math.floor(Math.random() * maxX);
            const randomY = Math.floor(Math.random() * maxY);

            noBtn.style.left = randomX + "px";
            noBtn.style.top = randomY + "px";
        }

        function sayYes() {
    document.getElementById("resultMessage").style.display = "block";
    $("#mainpa").addClass("hide");
}

        noBtn.addEventListener("mouseover", moveButton);
    </script>
</body>
</html>
