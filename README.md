# parinda-study

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Parinda Study | Management System</title>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>

<style>
:root{
--primary:#315ee8;--bg:#f3f6fc;--white:#fff;
--text:#172554;--muted:#64748b;--line:#e2e8f0;
}
*{box-sizing:border-box}
body{margin:0;font-family:Arial;background:var(--bg);color:var(--text)}
header{background:linear-gradient(120deg,#315ee8,#6366f1);color:white;padding:22px}
header h1{margin:0}
.container{max-width:1150px;margin:25px auto;padding:15px}
.panel,.card{background:white;border-radius:12px;padding:20px;box-shadow:0 3px 12px #0001}
.panel{margin-top:20px}
.stats{display:grid;grid-template-columns:repeat(auto-fit,minmax(160px,1fr));gap:15px}
.card h2{color:var(--primary);margin-bottom:0}
nav{display:flex;flex-wrap:wrap;gap:8px;margin-top:20px}
button{border:0;padding:11px 15px;border-radius:7px;cursor:pointer;color:white;background:var(--primary);margin:3px}
button:hover{opacity:.85}
.danger{background:#dc2626}
.green{background:#16a34a}
.gray{background:#64748b}
input,select{padding:11px;border:1px solid var(--line);border-radius:7px;margin:5px;max-width:100%}
table{width:100%;border-collapse:collapse;margin-top:15px;background:white}
th,td{padding:12px;border-bottom:1px solid var(--line);text-align:center}
th{background:#eff6ff}
.section{display:none}
.section.active{display:block}
small,.muted{color:var(--muted)}
#loginBox{max-width:420px;margin:60px auto}
#loginBox input{width:95%;margin:8px 0}
#message{color:#dc2626}
.badge{padding:5px 9px;border-radius:20px;background:#e0e7ff}
@media(max-width:600px){
.container{padding:9px}
table{font-size:12px}
th,td{padding:7px 3px}
input,select{max-width:100%;width:95%}
}
</style>
</head>

<body>

<header>
<h1>🐦 Parinda Study</h1>
<p>Student Management System</p>
</header>

<div class="container">

<!-- LOGIN -->
<div class="panel" id="loginBox">
<h2>Welcome to Parinda Study</h2>
<p class="muted">Login or create your account</p>
<input id="email" type="email" placeholder="Email Address">
<input id="password" type="password" placeholder="Password (minimum 6 characters)">
<br>
<button onclick="signup()">Create Account</button>
<button class="green" onclick="login()">Login</button>
<p id="message"></p>
</div>

<!-- APPLICATION -->
<div id="app" style="display:none">

<div class="panel">
Welcome to Parinda Study
<button class="danger" style="float:right" onclick="logout()">Logout</button>
<div style="clear:both"></div>

<nav>
<button onclick="openTab('dashboard')">Dashboard</button>
<button onclick="openTab('students')">Students</button>
<button onclick="openTab('attendance')">Attendance</button>
<button onclick="openTab('fees')">Monthly Fees</button>
<button onclick="openTab('reports')">Reports</button>
</nav>
</div>

<!-- DASHBOARD -->
<div id="dashboard" class="section active">
<h2>Dashboard</h2>
<div class="stats">
<div class="card"><p>Total Students</p><h2 id="total">0</h2></div>
<div class="card"><p>Present Today</p><h2 id="presentCount">0</h2></div>
<div class="card"><p>Absent Today</p><h2 id="absentCount">0</h2></div>
<div class="card"><p>Fees Collected</p><h2 id="collected">₹0</h2></div>
</div>
<div class="panel">
<h3>Welcome to Parinda Study!</h3>
<p>Manage your students, attendance and monthly fees from one place.</p>
<p id="dashboardDate"></p>
</div>
</div>

<!-- STUDENTS -->
<div id="students" class="section">
<div class="panel">
<h2>Student Management</h2>
<input id="studentName" placeholder="Student Name">
<input id="studentFee" type="number" min="0" placeholder="Monthly Fee ₹">
<button onclick="addStudent()">+ Add Student</button>
<br>
<input id="studentSearch" placeholder="Search Student..." oninput="showStudents()">

<div style="overflow-x:auto">
<table>
<thead><tr>
<th>No.</th><th>Name</th><th>Monthly Fee</th><th>Actions</th>
</tr></thead>
<tbody id="studentList"></tbody>
</table>
</div>
</div>
</div>

<!-- ATTENDANCE -->
<div id="attendance" class="section">
<div class="panel">
<h2>Attendance Management</h2>
<input type="date" id="attendanceDate">
<div style="overflow-x:auto">
<table>
<thead><tr>
<th>No.</th><th>Student</th><th>Status</th><th>Mark</th>
</tr></thead>
<tbody id="attendanceList"></tbody>
</table>
</div>
</div>
</div>

<!-- FEES -->
<div id="fees" class="section">
<div class="panel">
<h2>Monthly Fees Collection</h2>
<select id="feeStudent"></select>
<input id="feeAmount" type="number" min="0" placeholder="Amount ₹">
<input id="feeMonth" type="month">
<input id="feeDate" type="date">
<input id="feeNote" placeholder="Payment Note (optional)">
<button class="green" onclick="addFee()">Collect Fee</button>
</div>

<div class="panel">
<h3>Payment History</h3>
<div style="overflow-x:auto">
<table>
<thead><tr>
<th>Student</th><th>Amount</th><th>Month</th><th>Date</th><th>Action</th>
</tr></thead>
<tbody id="feeList"></tbody>
</table>
</div>
</div>
</div>

<!-- REPORTS -->
<div id="reports" class="section">
<div class="panel">
<h2>Reports</h2>
<h3>Fees Summary</h3>
<p>Total Collection: <b id="reportCollection">₹0</b></p>
<p>Total Students: <b id="reportStudents">0</b></p>
<h3>Attendance Summary</h3>
<p>Present: <b id="reportPresent">0</b></p>
<p>Absent: <b id="reportAbsent">0</b></p>
<button onclick="refreshAll()">Refresh Reports</button>
</div>
</div>

</div>
</div>

<script>

// 1. SUPABASE CONNECTION
const SUPABASE_URL = "nyzayyeessptqersipwe";
const SUPABASE_KEY = "sb_publishable_LH5YVdHYmT1_aq6rA1dNKw_9inALC4X";

const db = window.supabase.createClient(
SUPABASE_URL,
SUPABASE_KEY
);

let user = null;
let students = [];
let attendanceRecords = [];
let fees = [];

const $ = id => document.getElementById(id);
const today = () => new Date().toLocaleDateString("en-CA");

$("attendanceDate").value=today();
$("feeDate").value=today();
$("feeMonth").value=today().slice(0,7);
$("dashboardDate").innerText="Date: "+today();

// 2. AUTHENTICATION
async function signup(){
const email=$("email").value.trim();
const password=$("password").value;

if(!email || password.length<6){
$("message").innerText="Enter a valid email and password (minimum 6 characters).";
return;
}

const {data,error}=await db.auth.signUp({email,password});

if(error){$("message").innerText=error.message;return;}

$("message").innerText=data.session
?"Account created! You can now use the website."
:"Account created! Verify your email, then login.";
}

async function login(){
const {data,error}=await db.auth.signInWithPassword({
email:$("email").value.trim(),
password:$("password").value
});

if(error){$("message").innerText=error.message;return;}

user=data.user;
await startApp();
}

async function logout(){
await db.auth.signOut();
user=null;
$("app").style.display="none";
$("loginBox").style.display="block";
}

async function startApp(){
$("loginBox").style.display="none";
$("app").style.display="block";
await refreshAll();
}

db.auth.getSession().then(async({data,error})=>{
if(error){$("message").innerText=error.message;return;}
if(data.session){
user=data.session.user;
await startApp();
}
});

// 3. NAVIGATION
function openTab(id){
document.querySelectorAll(".section").forEach(s=>s.classList.remove("active"));
$(id).classList.add("active");
if(id==="attendance") showAttendance();
if(id==="fees") showFees();
if(id==="reports") showReports();
}

// 4. LOAD DATABASE
async function refreshAll(){
if(!user)return;

const [s,a,f]=await Promise.all([
db.from("students").select("*").order("id"),
db.from("attendance").select("*").order("id"),
db.from("fees").select("*").order("id")
]);

if(s.error || a.error || f.error){
alert("Database Error: "+(s.error||a.error||f.error).message);
return;
}

students=s.data||[];
attendanceRecords=a.data||[];
fees=f.data||[];

showStudents();
showAttendance();
showFees();
showDashboard();
showReports();
}

// 5. STUDENTS
async function addStudent(){
const name=$("studentName").value.trim();
const fee=Number($("studentFee").value)||0;

if(!name){alert("Enter student name");return;}
if(fee<0){alert("Fee cannot be negative");return;}

const {error}=await db.from("students").insert({
name:name,
monthly_fee:fee,
created_by:user.id
});

if(error){alert(error.message);return;}

$("studentName").value="";
$("studentFee").value="";
await refreshAll();
}

async function editStudent(id){
const student=students.find(s=>s.id===id);
if(!student)return;

const name=prompt("Student Name:",student.name);
if(name===null)return;
if(!name.trim()){alert("Name cannot be empty");return;}

const fee=prompt("Monthly Fee:",student.monthly_fee||0);
if(fee===null)return;
if(!Number.isFinite(Number(fee))||Number(fee)<0){
alert("Enter a valid fee");return;
}

const {error}=await db.from("students")
.update({name:name.trim(),monthly_fee:Number(fee)})
.eq("id",id);

if(error){alert(error.message);return;}
await refreshAll();
}

async function deleteStudent(id){
if(!confirm("Delete this student and their attendance and fees?"))return;

const {error}=await db.from("students").delete().eq("id",id);
if(error){alert(error.message);return;}
await refreshAll();
}

function showStudents(){
const search=$("studentSearch").value.toLowerCase();

$("studentList").innerHTML=students
.filter(s=>s.name.toLowerCase().includes(search))
.map((s,i)=>`
<tr>
<td>${i+1}</td>
<td>${esc(s.name)}</td>
<td>₹${Number(s.monthly_fee||0)}</td>
<td>
<button onclick="editStudent(${s.id})">Edit</button>
<button class="danger" onclick="deleteStudent(${s.id})">Delete</button>
</td>
</tr>`).join("");
}

// 6. ATTENDANCE
async function markAttendance(studentId,status){
const date=$("attendanceDate").value;
if(!date){alert("Select a date");return;}

const {error}=await db.from("attendance").upsert({
student_id:studentId,
attendance_date:date,
status:status,
created_by:user.id
},{onConflict:"student_id,attendance_date"});

if(error){alert(error.message);return;}
await refreshAll();
}

function showAttendance(){
const date=$("attendanceDate").value;
$("attendanceList").innerHTML=students.map((s,i)=>{
const record=attendanceRecords.find(a=>
a.student_id===s.id && a.attendance_date===date);
const status=record?record.status:"Not Marked";

return `<tr>
<td>${i+1}</td>
<td>${esc(s.name)}</td>
<td>${status}</td>
<td>
<button class="green" onclick="markAttendance(${s.id},'Present')">Present</button>
<button class="danger" onclick="markAttendance(${s.id},'Absent')">Absent</button>
<button class="gray" onclick="markAttendance(${s.id},'Leave')">Leave</button>
</td>
</tr>`;
}).join("");
}

$("attendanceDate").addEventListener("change",showAttendance);

// 7. FEES
async function addFee(){
const studentId=Number($("feeStudent").value);
const amount=Number($("feeAmount").value);
const month=$("feeMonth").value;
const date=$("feeDate").value;

if(!studentId){alert("Select a student");return;}
if(!Number.isFinite(amount)||amount<=0){alert("Enter a valid amount");return;}
if(!month||!date){alert("Select month and payment date");return;}

const {error}=await db.from("fees").insert({
student_id:studentId,
amount:amount,
payment_month:month,
payment_date:date,
note:$("feeNote").value.trim()||null,
created_by:user.id
});

if(error){alert(error.message);return;}

$("feeAmount").value="";
$("feeNote").value="";
await refreshAll();
alert("Fee payment saved!");
}

async function deleteFee(id){
if(!confirm("Delete this payment record?"))return;

const {error}=await db.from("fees").delete().eq("id",id);
if(error){alert(error.message);return;}
await refreshAll();
}

function showFees(){
$("feeStudent").innerHTML=
'<option value="">Select Student</option>'+
students.map(s=>`<option value="${s.id}">${esc(s.name)}</option>`).join("");

$("feeList").innerHTML=fees.map(f=>{
const s=students.find(x=>x.id===f.student_id);
return `<tr>
<td>${s?esc(s.name):"Unknown"}</td>
<td>₹${Number(f.amount).toFixed(2)}</td>
<td>${esc(f.payment_month)}</td>
<td>${esc(f.payment_date)}</td>
<td><button class="danger" onclick="deleteFee(${f.id})">Delete</button></td>
</tr>`;
}).join("");
}

// 8. DASHBOARD
function showDashboard(){
const date=today();
const todays=attendanceRecords.filter(a=>a.attendance_date===date);

const present=todays.filter(a=>a.status==="Present").length;
const absent=todays.filter(a=>a.status==="Absent").length;
const collected=fees.reduce((sum,f)=>sum+Number(f.amount),0);

$("total").innerText=students.length;
$("presentCount").innerText=present;
$("absentCount").innerText=absent;
$("collected").innerText="₹"+collected.toFixed(2);
}

// 9. REPORTS
function showReports(){
const date=today();
const todays=attendanceRecords.filter(a=>a.attendance_date===date);

$("reportCollection").innerText="₹"+
fees.reduce((sum,f)=>sum+Number(f.amount),0).toFixed(2);

$("reportStudents").innerText=students.length;
$("reportPresent").innerText=todays.filter(a=>a.status==="Present").length;
$("reportAbsent").innerText=todays.filter(a=>a.status==="Absent").length;
}

// 10. HTML SAFETY
function esc(value){
return String(value??"").replace(/[&<>"']/g,c=>({
"&":"&amp;","<":"&lt;",">":"&gt;",
'"':"&quot;","'":"&#39;"
})[c]);
}

</script>
</body>
</html>
