
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SSC CGL 2028 Exam Centre</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;background:#0b1120;color:#edf3ff;
 font-family:Arial,sans-serif;padding:20px
}
.container{max-width:1000px;margin:auto}
.card{
 background:#121c30;border:1px solid #293750;
 border-radius:15px;padding:22px;margin-bottom:18px
}
header{
 display:flex;justify-content:space-between;
 align-items:center;margin-bottom:20px
}
h1,h2{margin-top:0}
.blue{color:#62a5ff}
.timer{
 background:#35232c;color:#ff9ca8;
 padding:12px 18px;border-radius:10px;font-weight:bold
}
button{
 background:#1c2b43;color:white;border:1px solid #354963;
 padding:11px 16px;border-radius:9px;cursor:pointer;
 font-weight:bold
}
button:hover{border-color:#62a5ff}
.primary{background:#327ee0}
.danger{background:#9c3042}
button:disabled{opacity:.4;cursor:not-allowed}
select{
 background:#18243b;color:white;padding:12px;
 border:1px solid #354963;border-radius:8px;width:100%
}
.question{font-size:21px;font-weight:bold;margin:22px 0}
.option{
 display:block;width:100%;text-align:left;
 margin:10px 0;padding:14px;background:#18243b
}
.option.selected{border:2px solid #62a5ff;background:#203858}
.layout{
 display:grid;grid-template-columns:1fr 260px;gap:18px
}
.palette{
 display:grid;grid-template-columns:repeat(5,1fr);gap:8px
}
.palette button{padding:10px 0}
.answered{background:#176447}
.review{background:#80601d}
.current{outline:2px solid #62a5ff}
.progress{
 height:7px;background:#293750;border-radius:10px;margin:18px 0
}
.progress div{height:100%;background:#62a5ff;width:0}
.hidden{display:none}
.stats{
 display:grid;grid-template-columns:repeat(4,1fr);gap:10px
}
.stat{
 background:#18243b;padding:15px;border-radius:10px
}
.stat strong{font-size:25px;display:block}
.correct{color:#36c98a}
.wrong{color:#ff6b78}
.muted{color:#9aa9c2}
.review-item{border-bottom:1px solid #293750;padding:15px 0}
@media(max-width:700px){
 .layout{grid-template-columns:1fr}
 .stats{grid-template-columns:repeat(2,1fr)}
}
</style>
</head>
<body>
<div class="container">

<header>
 <div>
  <b>SSC CGL <span class="blue">2028</span></b>
  <div class="muted">ONLINE EXAM CENTRE</div>
 </div>
 <div id="timer" class="timer hidden">20:00</div>
</header>

<!-- START SCREEN -->
<section id="startScreen" class="card">
 <h1>Topic Wise Test</h1>
 <p class="muted">25 Questions | SSC Marking Pattern</p>

 <label>Select Subject / Topic</label><br><br>
 <select id="topic">
  <option value="number">Number System</option>
  <option value="reasoning">Reasoning - Analogy</option>
  <option value="english">English - Noun</option>
  <option value="history">History</option>
 </select>

 <br><br>
 <label>Test Duration</label><br><br>
 <select id="duration">
  <option value="10">10 Minutes</option>
  <option value="15">15 Minutes</option>
  <option value="20" selected>20 Minutes</option>
  <option value="30">30 Minutes</option>
 </select>

 <br><br>
 <p>Correct: +2 | Wrong: -0.50 | Skipped: 0</p>
 <button class="primary" onclick="startTest()">START TEST →</button>
</section>

<!-- EXAM SCREEN -->
<section id="examScreen" class="hidden">
 <div class="layout">

  <div class="card">
   <div class="muted" id="questionNumber"></div>
   <div class="progress"><div id="progressBar"></div></div>

   <div class="question" id="questionText"></div>
   <div id="options"></div>

   <br>
   <button onclick="previousQuestion()">← Previous</button>
   <button onclick="markReview()">☆ Review</button>
   <button onclick="clearAnswer()">Clear</button>
   <button class="primary" onclick="nextQuestion()">Next →</button>
  </div>

  <div class="card">
   <h3>Question Palette</h3>
   <p class="muted">Green = Answered</p>
   <div class="palette" id="palette"></div>
   <br>
   <button class="danger" style="width:100%" onclick="submitTest()">SUBMIT TEST</button>
  </div>

 </div>
</section>

<!-- RESULT SCREEN -->
<section id="resultScreen" class="hidden">
 <div class="card">
  <h1>Test Result</h1>
  <h2 class="blue" id="score"></h2>
  <div class="stats">
   <div class="stat"><strong class="correct" id="correct"></strong>Correct</div>
   <div class="stat"><strong class="wrong" id="wrong"></strong>Wrong</div>
   <div class="stat"><strong id="skipped"></strong>Skipped</div>
   <div class="stat"><strong id="accuracy"></strong>Accuracy</div>
  </div>
  <br>
  <h3>Performance Analysis</h3>
  <p id="analysis"></p>
  <p id="timeUsed" class="muted"></p>
  <button onclick="downloadCSV()">Download Result CSV</button>
  <button class="primary" onclick="location.reload()">New Test</button>
 </div>

 <div class="card">
  <h2>Answer Review</h2>
  <div id="answerReview"></div>
 </div>
</section>

</div>

<script>

// QUESTION BANK
// Add your own questions here.
// answer: 0=A, 1=B, 2=C, 3=D

const questions = {

number:[
{q:"Smallest prime number?",o:["0","1","2","3"],a:2,e:"2 is the smallest prime number."},
{q:"HCF of 24 and 36?",o:["6","8","12","18"],a:2,e:"HCF is 12."},
{q:"LCM of 8 and 12?",o:["16","20","24","36"],a:2,e:"LCM is 24."},
{q:"Which number is divisible by 9?",o:["124","234","343","451"],a:1,e:"Digit sum of 234 is 9."},
{q:"Remainder when 47 is divided by 5?",o:["1","2","3","4"],a:1,e:"47 = 5 × 9 + 2."},
{q:"Which is irrational?",o:["0.5","√2","3/4","0.25"],a:1,e:"√2 is irrational."},
{q:"Product of two odd numbers?",o:["Even","Odd","Prime","Zero"],a:1,e:"Odd × Odd = Odd."},
{q:"Factors of a prime number?",o:["1","2","3","4"],a:1,e:"A prime has exactly two positive factors."},
{q:"LCM of 2, 3 and 5?",o:["15","20","30","60"],a:2,e:"LCM is 30."},
{q:"Greatest two-digit prime?",o:["89","91","93","97"],a:3,e:"97 is prime."},
{q:"Sum of first 10 natural numbers?",o:["45","50","55","60"],a:2,e:"10 × 11 / 2 = 55."},
{q:"Square of 13?",o:["156","159","169","179"],a:2,e:"13 × 13 = 169."},
{q:"Cube of 4?",o:["16","32","48","64"],a:3,e:"4 × 4 × 4 = 64."},
{q:"Which is a factor of 48?",o:["5","7","8","11"],a:2,e:"48 divided by 8 is 6."},
{q:"25% of 200?",o:["25","40","50","75"],a:2,e:"25/100 × 200 = 50."},
{q:"Smallest number?",o:["-3","0","2","-1"],a:0,e:"-3 is the smallest."},
{q:"Successor of 999?",o:["998","999","1000","1001"],a:2,e:"Successor means next integer."},
{q:"Predecessor of 100?",o:["98","99","100","101"],a:1,e:"100 - 1 = 99."},
{q:"Equivalent fraction of 3/4?",o:["6/10","9/12","12/20","15/24"],a:1,e:"3/4 = 9/12."},
{q:"Which is divisible by 4?",o:["12","14","18","22"],a:0,e:"12 is divisible by 4."},
{q:"Place value of 7 in 573214?",o:["7000","70000","700000","700"],a:1,e:"7 is in the ten-thousands place."},
{q:"Which is a whole number?",o:["-1","0","1","2"],a:1,e:"Whole numbers include zero."},
{q:"Which is divisible by both 2 and 3?",o:["10","12","14","16"],a:1,e:"12 is divisible by 6."},
{q:"If 5x = 45, x = ?",o:["5","7","8","9"],a:3,e:"45 / 5 = 9."},
{q:"Square of 15?",o:["125","200","225","250"],a:2,e:"15 × 15 = 225."}
],

reasoning:[
{q:"Book : Reading :: Fork : ?",o:["Writing","Eating","Drawing","Walking"],a:1,e:"Fork is used for eating."},
{q:"Bird : Nest :: Bee : ?",o:["Cave","Hive","Web","Stable"],a:1,e:"Bee lives in a hive."},
{q:"Doctor : Hospital :: Teacher : ?",o:["Court","School","Bank","Farm"],a:1,e:"Teacher works in a school."},
{q:"2 : 4 :: 5 : ?",o:["10","15","20","25"],a:0,e:"Double the number."},
{q:"Eye : See :: Ear : ?",o:["Touch","Hear","Smell","Taste"],a:1,e:"Ear is used to hear."}
],

english:[
{q:"Which is a proper noun?",o:["City","River","Delhi","Country"],a:2,e:"Delhi is a proper noun."},
{q:"Which is an abstract noun?",o:["Table","Honesty","Bottle","Garden"],a:1,e:"Honesty is an abstract noun."},
{q:"Plural of Child?",o:["Childs","Childes","Children","Childrens"],a:2,e:"Children is the correct plural."},
{q:"Which is a collective noun?",o:["Team","Player","Run","Quickly"],a:0,e:"Team represents a group."},
{q:"Identify material noun.",o:["Gold","Beauty","Crowd","Delhi"],a:0,e:"Gold is a material noun."}
],

history:[
{q:"The Great Bath was discovered at?",o:["Harappa","Mohenjo-daro","Lothal","Kalibangan"],a:1,e:"It was found at Mohenjo-daro."},
{q:"Who was the 24th Tirthankara?",o:["Rishabhanatha","Parshvanatha","Mahavira","Ajitanatha"],a:2,e:"Mahavira was the 24th Tirthankara."},
{q:"Who founded the Maurya Empire?",o:["Ashoka","Bindusara","Chandragupta Maurya","Bimbisara"],a:2,e:"Chandragupta Maurya founded it."},
{q:"Oldest Veda?",o:["Samaveda","Rigveda","Yajurveda","Atharvaveda"],a:1,e:"Rigveda is the oldest Veda."},
{q:"Capital of Maurya Empire?",o:["Taxila","Ujjain","Pataliputra","Kausambi"],a:2,e:"Pataliputra was the capital."}
]

};

let data=[],answers={},reviews=new Set();
let current=0,time=1200,interval=null,startedAt=0;

function startTest(){
 let topic=document.getElementById("topic").value;
 let bank=questions[topic];
 data=Array.from({length:25},(_,i)=>bank[i%bank.length]);
 answers={};reviews.clear();current=0;

 time=Number(document.getElementById("duration").value)*60;
 startedAt=Date.now();

 document.getElementById("startScreen").classList.add("hidden");
 document.getElementById("examScreen").classList.remove("hidden");
 document.getElementById("timer").classList.remove("hidden");

 render();
 interval=setInterval(()=>{
  time--;
  let m=Math.floor(time/60),s=time%60;
  document.getElementById("timer").textContent=
  `${String(m).padStart(2,"0")}:${String(s).padStart(2,"0")}`;
  if(time<=0)submitTest(true);
 },1000);
}

function render(){
 let q=data[current];
 document.getElementById("questionNumber").textContent=
 `QUESTION ${current+1} OF 25`;
 document.getElementById("questionText").textContent=q.q;

 let box=document.getElementById("options");
 box.innerHTML="";

 q.o.forEach((option,i)=>{
  let b=document.createElement("button");
  b.className="option"+(answers[current]===i?" selected":"");
  b.textContent=String.fromCharCode(65+i)+". "+option;
  b.onclick=()=>{answers[current]=i;render()};
  box.appendChild(b);
 });

 document.getElementById("progressBar").style.width=
 (Object.keys(answers).length/25*100)+"%";

 let p=document.getElementById("palette");
 p.innerHTML="";

 data.forEach((_,i)=>{
  let b=document.createElement("button");
  b.textContent=i+1;
  if(answers[i]!==undefined)b.classList.add("answered");
  if(reviews.has(i))b.classList.add("review");
  if(i===current)b.classList.add("current");
  b.onclick=()=>{current=i;render()};
  p.appendChild(b);
 });
}

function nextQuestion(){
 if(current<24){current++;render()}
}
function previousQuestion(){
 if(current>0){current--;render()}
}
function clearAnswer(){
 delete answers[current];render();
}
function markReview(){
 if(reviews.has(current))reviews.delete(current);
 else reviews.add(current);
 render();
}

function submitTest(auto=false){
 if(!auto&&!confirm("Are you sure you want to submit?"))return;
 clearInterval(interval);

 let correct=0,wrong=0,skip=0;

 data.forEach((q,i)=>{
  if(answers[i]===undefined)skip++;
  else if(answers[i]===q.a)correct++;
  else wrong++;
 });

 let score=correct*2-wrong*.5;
 let accuracy=(correct+wrong)?correct/(correct+wrong)*100:0;
 let max=50;

 document.getElementById("examScreen").classList.add("hidden");
 document.getElementById("timer").classList.add("hidden");
 document.getElementById("resultScreen").classList.remove("hidden");

 document.getElementById("score").textContent=
 score.toFixed(2)+" / "+max;
 document.getElementById("correct").textContent=correct;
 document.getElementById("wrong").textContent=wrong;
 document.getElementById("skipped").textContent=skip;
 document.getElementById("accuracy").textContent=accuracy.toFixed(1)+"%";

 document.getElementById("analysis").textContent=
 accuracy>=85?"Excellent performance!":
 accuracy>=65?"Good attempt. Revise your incorrect answers.":
 "Revise the topic and practise more questions.";

 document.getElementById("timeUsed").textContent=
 "Time used: "+Math.floor((Date.now()-startedAt)/60000)+" minutes";

 let review=document.getElementById("answerReview");
 review.innerHTML="";

 data.forEach((q,i)=>{
  let status=answers[i]===undefined?"Unattempted":
  answers[i]===q.a?"Correct":"Incorrect";

  let div=document.createElement("div");
  div.className="review-item";
  div.innerHTML=`<b>Q${i+1}. ${q.q}</b><br>
  Your answer: ${answers[i]===undefined?"Not attempted":q.o[answers[i]]}<br>
  Correct answer: ${q.o[q.a]}<br>
  <span class="${status==="Correct"?"correct":status==="Incorrect"?"wrong":""}">${status}</span><br>
  <small>${q.e}</small>`;
  review.appendChild(div);
 });

 window.testResult={correct,wrong,skip,score,accuracy};
}

function downloadCSV(){
 if(!window.testResult)return;
 let r=window.testResult;
 let csv="Correct,Wrong,Skipped,Score,Accuracy\n"+
 `${r.correct},${r.wrong},${r.skip},${r.score},${r.accuracy.toFixed(2)}%`;
 let a=document.createElement("a");
 a.href=URL.createObjectURL(new Blob([csv],{type:"text/csv"}));
 a.download="SSC-CGL-Result.csv";
 a.click();
}

</script>
</body>
</html>
