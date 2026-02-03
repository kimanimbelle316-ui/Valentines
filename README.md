<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Valentine Surprise</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, sans-serif;
}

body{
    height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    background:linear-gradient(135deg,#ff9a9e,#fad0c4);
    overflow:hidden;
    transition:background 0.8s ease;
}

.screen{
    text-align:center;
    padding:20px;
}

h1{
    font-size:2rem;
    margin-bottom:10px;
}

p{
    margin-bottom:20px;
}

button{
    padding:12px 28px;
    font-size:1rem;
    border:none;
    border-radius:25px;
    cursor:pointer;
    margin:10px;
    transition:all 0.3s ease;
}

.refresh{
    background:#222;
    color:white;
}

.yes{
    background:#ff4d6d;
    color:white;
}

.no{
    background:#555;
    color:white;
    position:relative;
}

.hidden{
    display:none;
}

.fade-out{
    opacity:0;
    transform:scale(0.9);
}

.message{
    margin-top:20px;
    font-weight:bold;
}

canvas{
    position:fixed;
    top:0;
    left:0;
    pointer-events:none;
}
</style>
</head>

<body>

<canvas id="confetti"></canvas>

<!-- 404 Screen -->
<div class="screen" id="screen404">
    <h1>404</h1>
    <p>Page Not Found</p>
    <button class="refresh" onclick="showValentine()">Refresh</button>
</div>

<!-- Valentine Screen -->
<div class="screen hidden" id="valentine">
    <h1>Will you be my Valentine? <span id="emoji">💔</span></h1>

    <div id="buttons">
        <button class="yes" onclick="yesClicked()">YES</button>
        <button class="no" id="noBtn" onclick="noClicked()">NO</button>
    </div>

    <div class="message hidden" id="yesMessage">
        By clicking YES you agree to:<br>
        You didn't have any other option you fool 😂!
    </div>
</div>

<script>
const screen404 = document.getElementById("screen404");
const valentine = document.getElementById("valentine");
const noBtn = document.getElementById("noBtn");
const emoji = document.getElementById("emoji");
const buttons = document.getElementById("buttons");
const yesMessage = document.getElementById("yesMessage");

let noClicks = 0;

function showValentine(){
    screen404.classList.add("hidden");
    valentine.classList.remove("hidden");
}

function yesClicked(){
    yesMessage.classList.remove("hidden");

    setTimeout(()=>{
        buttons.classList.add("fade-out");
    },1000);

    startConfetti();
    setTimeout(stopConfetti,5000);
}

function noClicked(){
    noClicks++;

    const x = Math.random
