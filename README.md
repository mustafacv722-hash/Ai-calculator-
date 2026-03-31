<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Al-Harithiya Calculator</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/decimal.js/10.4.3/decimal.min.js"></script>
<style>
body {
  margin:0;
  padding:0;
  font-family: Arial;
  background: linear-gradient(135deg,#0f0c29,#302b63,#24243e);
  color:white;
  display:flex;
  justify-content:center;
  align-items:center;
  min-height:100vh;
  text-align:center;
}

/* صفحة الترحيب */
#welcome {
  display:flex;
  flex-direction:column;
  justify-content:center;
  align-items:center;
}
#welcome h1 {
  font-size:36px;
  margin-bottom:20px;
}
#welcome button {
  background: rgba(0,0,0,0.7);
  border:none;
  padding:30px 50px;
  font-size:18px;
  border-radius:20px;
  color:white;
  cursor:pointer;
  transition:0.3s;
  max-width:500px;
}
#welcome button:hover { transform: scale(1.05); }
#welcome .description {
  margin-top:20px;
  max-width:500px;
  text-align:center;
  font-size:16px;
}

/* صفحة الحاسبة */
#calculator {
  display:none;
  padding:20px;
  width:100%;
  max-width:600px;
  text-align:center;
  overflow:auto;
  max-height:100vh;
}
input {
  padding:12px;
  width:90%;
  font-size:18px;
  border-radius:10px;
  border:1px solid #555;
  text-align:center;
  background: rgba(0,0,0,0.3);
  color:#fff;
  backdrop-filter: blur(5px);
  margin-bottom:20px;
}

/* مربع الأزرار الرمزية */
#buttons-box {
  background: rgba(0,0,0,0.7);
  padding:15px;
  border-radius:15px;
  display:inline-block;
  margin-bottom:20px;
}

/* مربع النتائج */
#result-box {
  margin:10px auto;
  max-width:90%;
  text-align:center;
}
#result {
  background: rgba(0,255,255,0.2);
  padding:10px;
  border-radius:12px;
  font-size:16px;
  min-height:30px;
  overflow-wrap:break-word;
}
#explain {
  background: rgba(135,206,250,0.2);
  margin-top:5px;
  padding:10px;
  border-radius:12px;
  font-size:14px;
  min-height:50px;
  overflow-wrap:break-word;
}

/* مربع القائمة الفيزيائية */
#physics-box {
  background: rgba(0,0,0,0.7);
  padding:15px;
  border-radius:15px;
  display:inline-block;
  margin-bottom:20px;
  max-width:90%;
}

/* الأزرار */
.button-container, #physics-list {
  display:flex;
  justify-content:center;
  flex-wrap:wrap;
  gap:15px;
}
button.calc {
  padding:12px 18px;
  margin:5px;
  border:none;
  cursor:pointer;
  border-radius:10px;
  color:white;
  background: rgba(135,206,250,0.6);
  backdrop-filter: blur(5px);
  transition:0.2s;
  font-size:18px;
  min-width:60px;
}
button.calc:hover { transform: scale(1.05);}
#physics-list { max-height:0; overflow:hidden; transition:max-height 0.4s ease; margin-top:10px;}
#physics-list.open { max-height:1000px; }

/* Modal */
.modal {
  display:none;
  position:fixed;
  z-index:1000;
  left:0;top:0;
  width:100%;height:100%;
  overflow:auto;
  background-color: rgba(0,0,0,0.8);
}
.modal-content {
  background-color:#222;
  margin:10% auto;
  padding:20px;
  border-radius:15px;
  max-width:400px;
  color:white;
  text-align:center;
}
.modal-content input {
  width:80%;
  margin:10px 0;
  padding:8px;
  font-size:16px;
  border-radius:8px;
  border:1px solid #555;
  background: rgba(0,0,0,0.3);
  color:#fff;
}
.modal-content button {
  padding:10px 20px;
  margin-top:10px;
  font-size:16px;
  border:none;
  border-radius:10px;
  cursor:pointer;
  background: rgba(135,206,250,0.6);
  color:white;
}
</style>
</head>
<body>

<!-- صفحة الترحيب -->
<div id="welcome">
  <h1>Hi!</h1>
  <button onclick="startCalculator()">Start</button>
  <div class="description">
    This is a smart calculator powered by AI, containing the most famous physics and math formulas.<br>
    Designed by: Mustafa Ahmed Shaheed, Ali Saif, and Amir Ghaith Shawqi with assistance from Mustafa Ahmed Khurshid
  </div>
</div>

<!-- صفحة الحاسبة -->
<div id="calculator">
<input id="input" placeholder="Type operation or use buttons">

<!-- مربع الأزرار الرمزية -->
<div id="buttons-box" class="button-container">
  <button class="calc" onclick="addWord('+')">+</button>
  <button class="calc" onclick="addWord('-')">-</button>
  <button class="calc" onclick="addWord('*')">×</button>
  <button class="calc" onclick="addWord('/')">÷</button>
  <button class="calc" onclick="addWord('**')">^</button>
  <button class="calc" onclick="addWord('/100')">%</button>
  <button class="calc" onclick="clearInput()">C</button>
</div>

<!-- مربع القائمة الفيزيائية -->
<div id="physics-box">
  <button class="calc" onclick="togglePhysics()">Physics Formulas ⬇️</button>
  <div id="physics-list">
    <button class="calc" onclick="openModal('Force')">Force</button>
    <button class="calc" onclick="openModal('Pressure')">Pressure</button>
    <button class="calc" onclick="openModal('Energy')">Energy</button>
    <button class="calc" onclick="openModal('Kinetic')">Kinetic</button>
    <button class="calc" onclick="openModal('Gravity')">Gravity</button>
    <button class="calc" onclick="openModal('Ohm')">Ohm</button>
    <button class="calc" onclick="openModal('Work')">Work</button>
    <button class="calc" onclick="openModal('Power')">Power</button>
    <button class="calc" onclick="openModal('Density')">Density</button>
    <button class="calc" onclick="openModal('Momentum')">Momentum</button>
    <button class="calc" onclick="openModal('Acceleration')">Acceleration</button>
    <button class="calc" onclick="openModal('Velocity')">Velocity</button>
    <button class="calc" onclick="openModal('Frequency')">Frequency</button>
  </div>
</div>

<!-- مربع النتائج -->
<div id="result-box">
  <div id="result">Result</div>
  <div id="explain">Explanation</div>
</div>

<!-- زر الحساب -->
<button class="calc" onclick="calculate()">Confirm</button>
</div>

<!-- Modal للقوانين -->
<div id="modal" class="modal">
  <div class="modal-content">
    <div id="modal-title"></div>
    <div id="modal-inputs"></div>
    <button onclick="calculateModal()">Calculate</button>
    <button onclick="closeModal()">Cancel</button>
  </div>
</div>

<script>
function startCalculator(){
  document.getElementById("welcome").style.display="none";
  document.getElementById("calculator").style.display="block";
}
function addWord(w){ document.getElementById("input").value += " "+w+" "; }
function clearInput(){ 
  document.getElementById("input").value="";
  document.getElementById("result").innerText="Result";
  document.getElementById("explain").innerText="Explanation";
}
function togglePhysics(){ document.getElementById("physics-list").classList.toggle("open"); }

// Modal handling
let currentFormula = "";
function openModal(formula){
  currentFormula = formula;
  const modal = document.getElementById("modal");
  const title = document.getElementById("modal-title");
  const inputsDiv = document.getElementById("modal-inputs");
  inputsDiv.innerHTML="";
  
  title.innerText = formula;

  let variables=[];
  switch(formula){
    case "Force": variables=["m","a"]; break;
    case "Pressure": variables=["F","A"]; break;
    case "Energy": variables=["m","c"]; break;
    case "Kinetic": variables=["m","v"]; break;
    case "Gravity": variables=["m1","m2","r"]; break;
    case "Ohm": variables=["I","R"]; break;
    case "Work": variables=["F","d"]; break;
    case "Power": variables=["W","t"]; break;
    case "Density": variables=["m","V"]; break;
    case "Momentum": variables=["m","v"]; break;
    case "Acceleration": variables=["dv","t"]; break;
    case "Velocity": variables=["d","t"]; break;
    case "Frequency": variables=["T"]; break;
  }
  
  variables.forEach(v=>{
    const input = document.createElement("input");
    input.placeholder=v;
    input.id="modal-"+v;
    inputsDiv.appendChild(input);
    inputsDiv.appendChild(document.createElement("br"));
  });
  
  modal.style.display="block";
}
function closeModal(){
  document.getElementById("modal").style.display="none";
}

// الحساب من modal
function calculateModal(){
  let val = "";
  switch(currentFormula){
    case "Force":
      val = Number(document.getElementById("modal-m").value) * Number(document.getElementById("modal-a").value);
      break;
    case "Pressure":
      val = Number(document.getElementById("modal-F").value) / Number(document.getElementById("modal-A").value);
      break;
    case "Energy":
      val = Number(document.getElementById("modal-m").value) * Math.pow(Number(document.getElementById("modal-c").value),2);
      break;
    case "Kinetic":
      val = 0.5 * Number(document.getElementById("modal-m").value) * Math.pow(Number(document.getElementById("modal-v").value),2);
      break;
    case "Gravity":
      val = Number(document.getElementById("modal-m1").value)*Number(document.getElementById("modal-m2").value)/Math.pow(Number(document.getElementById("modal-r").value),2);
      break;
    case "Ohm":
      val = Number(document.getElementById("modal-I").value)*Number(document.getElementById("modal-R").value);
      break;
    case "Work":
      val = Number(document.getElementById("modal-F").value)*Number(document.getElementById("modal-d").value);
      break;
    case "Power":
      val = Number(document.getElementById("modal-W").value)/Number(document.getElementById("modal-t").value);
      break;
    case "Density":
      val = Number(document.getElementById("modal-m").value)/Number(document.getElementById("modal-V").value);
      break;
    case "Momentum":
      val = Number(document.getElementById("modal-m").value)*Number(document.getElementById("modal-v").value);
      break;
    case "Acceleration":
      val = Number(document.getElementById("modal-dv").value)/Number(document.getElementById("modal-t").value);
      break;
    case "Velocity":
      val = Number(document.getElementById("modal-d").value)/Number(document.getElementById("modal-t").value);
      break;
    case "Frequency":
      val = 1/Number(document.getElementById("modal-T").value);
      break;
  }
  
  document.getElementById("result").innerText=val;
  document.getElementById("explain").innerText=currentFormula+" = "+val;
  closeModal();
}

// الحساب الرئيسي
function interpretInput(inputVal){
  return inputVal.toLowerCase()
    .replace(/plus/g,'+')
    .replace(/minus/g,'-')
    .replace(/multiply/g,'*')
    .replace(/divide/g,'/')
    .replace(/percent/g,'/100')
    .replace(/power/g,'**')
    .replace(/\b(n|newton|n)\b/g,''); 
}
function calculate(){
  try{
    let p=interpretInput(document.getElementById("input").value);
    let resultVal = eval(p);
    document.getElementById("result").innerText = resultVal;
    document.getElementById("explain").innerText = document.getElementById("input").value + " = " + resultVal;
  }catch{
    document.getElementById("result").innerText = "Error";
    document.getElementById("explain").innerText = "Check your input";
  }
}
</script>
</body>
</html>
