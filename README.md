# Faizan-ai
This aibwork to same of geminu
<!DOCTYPE html>
<html>
<head>
<title>Faizan AI</title>
<style>
body{
font-family: Arial;
background:#0f172a;
color:white;
text-align:center;
}
#box{
margin-top:100px;
}
input{
width:60%;
padding:10px;
font-size:18px;
}
button{
padding:10px 20px;
font-size:18px;
background:#22c55e;
border:none;
color:white;
}
#answer{
margin-top:20px;
font-size:20px;
}
</style>
</head>

<body>

<h1>Faizan AI 🤖</h1>
<p>Ask anything...</p>

<div id="box">
<input id="question" placeholder="Type your question">
<button onclick="reply()">Ask</button>
</div>

<div id="answer"></div>

<script>
function reply(){

let q=document.getElementById("question").value.toLowerCase();
let a="Sorry mujhe iska answer nahi pata.";

if(q.includes("hello")) a="Hello! Main Faizan AI hoon.";
if(q.includes("tumhara naam")) a="Mera naam Faizan AI hai.";
if(q.includes("india")) a="India ek desh hai jo Asia me hai.";

document.getElementById("answer").innerText=a;

}
</script>

</body>
</html>
