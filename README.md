# Dear-Naveed.
for my favorite person. no pressure, no expectations. just a reminder that you're never alone.
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>for my naveed ♡</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,Helvetica,sans-serif;
}

body{
background:#fff7fb;
display:flex;
justify-content:center;
align-items:center;
height:100vh;
overflow:hidden;
padding:20px;
}

.card{
background:white;
width:360px;
padding:35px;
border-radius:25px;
box-shadow:0 15px 40px rgba(0,0,0,.08);
text-align:center;
transition:.3s;
}

h2{
margin-bottom:15px;
color:#ff5d93;
}

#message{
min-height:70px;
line-height:1.6;
font-size:17px;
color:#555;
margin-bottom:25px;
}

button{
padding:15px 30px;
border:none;
border-radius:50px;
background:#ff5d93;
color:white;
font-size:16px;
cursor:pointer;
transition:.25s;
}

button:hover{
transform:scale(1.05);
}

.progress{
margin-top:18px;
font-size:14px;
color:#888;
}

.final{
animation:pop .6s;
}

@keyframes pop{
0%{transform:scale(.6);}
70%{transform:scale(1.08);}
100%{transform:scale(1);}
}
</style>

</head>
<body>

<div class="card">

<h2>tap here ♡</h2>

<div id="message">
hi handsome.<br>
keep tapping... i have something for u 💗
</div>

<button onclick="nextTap()">tap me</button>

<div class="progress" id="progress">
0 / 100 taps
</div>

</div>

<script>

let tap=0;

const surprises={
5:"good boy 🤏🏻",
10:"drink some water first.",
15:"i'm proud of u.",
20:"don't skip meals okay?",
25:"ur doing better than u think.",
30:"one more lecture!!",
35:"remember... breathe.",
40:"im cheering for u.",
45:"my hardworking husband.",
50:"halfway!! 💗",
55:"im smiling while making this.",
60:"hope today wasn't too tiring.",
65:"i know studying is exhausting.",
70:"but every lecture brings u closer to ur dream.",
75:"and i'll always support u.",
80:"u're stronger than yesterday.",
85:"im lucky to have u.",
90:"almost thereee 🤏🏻",
95:"five more taps...",
100:"💗 surprise!!<br><br>dear naveed,<br><br>if you're reading this, it means u didn't give up.<br><br>i know these days have been exhausting, but i'm so proud of u. thank u for working hard for our future and for keeping ur promise.<br><br>whenever u feel tired, remember that someone in indonesia is always praying for u, cheering for u, and waiting to celebrate every little victory with u.<br><br>i love u so much. now go make me proud. 🤍"
};

function nextTap(){

tap++;

document.getElementById("progress").innerHTML=tap+" / 100 taps";

if(surprises[tap]){
document.getElementById("message").innerHTML=surprises[tap];
}

if(tap>=100){
document.querySelector(".card").classList.add("final");
document.querySelector("button").style.display="none";
}

}

</script>

</body>
</html>
