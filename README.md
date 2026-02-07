# Valentine<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Valentine Website</title>
    <style>
        body {
            background-color: #fce4ec; /* Pink background */
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
            font-family: sans-serif;
            overflow: hidden;
            text-align: center;
        }
        .container { width: 90%; }
        img { width: 150px; border-radius: 15px; margin-bottom: 10px; }
        h1 { font-size: 24px; color: #333; margin-bottom: 20px; }
        .btn-group { display: flex; justify-content: center; gap: 15px; position: relative; height: 60px; }
        button {
            padding: 12px 25px;
            font-size: 18px;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            font-weight: bold;
        }
        #yesBtn { background-color: #e91e63; color: white; transition: 0.2s; }
        #noBtn { background-color: #eee; color: #333; position: absolute; }
    </style>
</head>
<body>

<div class="container">
    <img id="gif" src="https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExOHIycGg3ZzR4ZzR4ZzR4ZzR4ZzR4ZzR4ZzR4ZzR4ZzR4ZzR4/l41lTfG/giphy.gif">
    <h1>Nirali, will you be my Valentine?</h1>
    <div class="btn-group">
        <button id="yesBtn" onclick="celebrate()">Yes</button>
        <button id="noBtn" onmouseover="moveButton()" onclick="moveButton()">No</button>
    </div>
</div>

<script>
    let yesScale = 1;
    function moveButton() {
        const noBtn = document.getElementById('noBtn');
        const yesBtn = document.getElementById('yesBtn');
        
        // No button ko bhagao
        const x = Math.random() * (window.innerWidth - noBtn.offsetWidth);
        const y = Math.random() * (window.innerHeight - noBtn.offsetHeight);
        noBtn.style.left = x + 'px';
        noBtn.style.top = y + 'px';

        // Yes button ko bada karo
        yesScale += 0.2;
        yesBtn.style.transform = `scale(${yesScale})`;
    }

    function celebrate() {
        document.body.innerHTML = `
            <div class="container">
                <h1>Omkar will you be my valentine ? </h1> See you then!</h1>
                <img src="https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExOHIycGg3ZzR4ZzR4ZzR4ZzR4ZzR4ZzR4ZzR4ZzR4ZzR4ZzR4/3o7TKoWXm3okO1kgHC/giphy.gif" style="width: 250px;">
            </div>
        `;
    }
</script>
</body>
</html>
