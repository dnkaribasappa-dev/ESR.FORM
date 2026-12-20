<!DOCTYPE html>
<html lang="en"><head><meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>BEO Office Sorab</title>
<style>*{box-sizing:border-box;font-family:Arial,sans-serif}body{margin:0;background:#eef2f7;padding:10px}
.header{background:#0B3D91;color:#fff;text-align:center;padding:20px 10px;border-radius:12px}
.header h1{margin:0;font-size:26px}.header p{margin:8px 0 0;font-size:14px}
.top{display:flex;flex-wrap:wrap;gap:8px;justify-content:center;margin:12px 0}
button{padding:10px 14px;border:0;border-radius:8px;background:#0B3D91;color:#fff;font-weight:bold;cursor:pointer}
button.green{background:#0a7a42}button.orange{background:#e67e22}button.red{background:#c0392b}button.gold{background:#d4a017}
.card{background:#fff;border-radius:12px;padding:15px;margin-bottom:12px;box-shadow:0 2px 8px #0001}
.card h3{margin:0 0 10px;color:#0B3D91;border-bottom:2px solid #0B3D91;padding-bottom:6px}
label{font-size:13px;font-weight:bold;display:block;margin-top:10px}
input,select,textarea{width:100%;padding:10px;margin-top:4px;border:1px solid #ccc;border-radius:8px;font-size:14px}
input.kn{background:#fffde7;border-color:#f0c040}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:10px}
@media(max-width:600px){.grid{grid-template-columns:1fr}}
.note{background:#fff3cd;border:2px solid #ffcc00;padding:12px;border-radius:10px;font-size:14px;line-height:1.6;margin:12px 0}
/* ===== OPTION CHANGE - VIDEO RITI ===== */
.tabs{display:flex;flex-wrap:wrap;gap:8px;justify-content:center;margin:12px 0}
.tabs button{padding:12px 14px;border-radius:20px;font-size:13px;background:#0B3D91;opacity:0.85;transition:0.2s}
.tabs button:hover{opacity:1;transform:scale(1.03)}
.tabs button.active{background:#c0392b !important;opacity:1;box-shadow:0 0 0 3px #ffcc00,0 4px 10px #0003;transform:scale(1.05)}
.tabs button.active-green{background:#0a7a42 !important;box-shadow:0 0 0 3px #ffcc00}
.tabs button.active-orange{background:#e67e22 !important;box-shadow:0 0 0 3px #ffcc00}
.footer{text-align:center;font-weight:bold;padding:14px;line-height:1.8;background:#4a1a1a;color:#fff;border-radius:12px}
.footer span{background:#000;padding:4px 12px;border-radius:20px;border:1px solid gold}
img.prev{width:120px;height:140px;object-fit:cover;border:1px solid #ccc;border-radius:8px;margin-top:8px;display:none}
table{width:100%;border-collapse:collapse;font-size:13px}td,th{border:1px solid #ddd;padding:6px;text-align:left}th{background:#0B3D91;color:#fff}
.box{border:1px solid #ddd;padding:10px;border-radius:8px;margin-bottom:8px}
.photo-box{width:140px;height:170px;border:2px dashed #999;display:flex;align-items:center;justify-content:center;text-align:center;font-size:12px;color:#666;background:#fff;border-radius:8px;overflow:hidden}
.photo-box img{width:100%;height:100%;object-fit:cover;display:none}
.part{display:none}
.part.show{display:block;animation:fadeIn 0.3s}
@keyframes fadeIn{from{opacity:0;transform:translateY(8px)}to{opacity:1;transform:translateY(0)}}
</style></head><body>

<div class="header"><h1>ಕ್ಷೇತ್ರ ಶಿಕ್ಷಣಾಧಿಕಾರಿಗಳ ಕಾರ್ಯಾಲಯ ಸೊರಬ ಶಿವಮೊಗ್ಗ ಜಿಲ್ಲೆ</h1><p>KARNATAKA HRMS 2.0 — COMPLETE 17-PAGE e-SERVICE REGISTER (ESR) PORTAL</p></div>

<div class="top">
<button onclick="saveDraft()">💾 Save Draft</button><button class="gold" onclick="loadDraft()">📂 Load Draft</button><button class="orange" onclick="window.print()">📄 Download PDF</button><button class="green" onclick="downloadSheet()">📊 Download Sheet + Photos (.xlsx)</button><button onclick="unlockAdmin()">🔐 Admin: All Data & Photos</button><button onclick="submitData()">☁ Submit Data</button><button class="red" onclick="clearForm()">Clear Form</button>
</div>

<div class="note"><b>ಸೂಚನೆ:</b> Fill ESR fields in English — Name & Address fields translate/transliterate into ಕನ್ನಡ (Kannada) in the next column and can be edited directly. The .xlsx export generates a clean Excel workbook with embedded photos sized inside cells so you can easily right-click to copy or save any image.</div>

<!-- ===== OPTION CHANGE - VIDEO RITI - CLICK MADIDRE COLOUR CHANGE + PART CHANGE ===== -->
<div class="tabs" id="tabBar">
<button id="btn-p1a" onclick="showPart('p1a',this)" class="active">Part I-A: Personal & Father</button>
<button id="btn-p1bc" onclick="showPart('p1bc',this)">Part I-B & C: Spouse & Hometown</button>
<button id="btn-p2" onclick="showPart('p2',this)">Part II: Education, Exams, Family & Nominee</button>
<button id="btn-p3" onclick="showPart('p3',this)">Part III: Previous & Foreign Service</button>
<button id="btn-p4" onclick="showPart('p4',this)">Part IV (1-4): Appointment, Probation, Promo & Cadre</button>
<button id="btn-up" onclick="showPart('up',this)" style="background:#0a7a42">📎 Upload Documents & Downloads</button>
<button id="btn-all" onclick="showPart('all',this)" style="background:#e67e22">👁️ View All</button>
</div>

<form id="f">

<div class="card part show" id="p1a"><h3>PART I : A. PERSONAL INFORMATION (ವೈಯಕ್ತಿಕ ಮಾಹಿತಿ) - Pages 1–2</h3>
<table><tr><th>Particulars / ವಿವರಗಳು</th><th>English (Bold Entry)</th><th>ಕನ್ನಡ (Editable)</th></tr>
<tr><td>KGID / Employee ID</td><td><input data-label="KGID" id="kgid" placeholder="KGID / Employee ID"></td><td><input data-label="KGID Kannada" class="kn" placeholder="ಕೆಜಿಐಡಿ ಸಂಖ್ಯೆ"></td></tr>
<tr><td>1. Name of the Government Servant *</td><td><input data-label="Name" id="ename" placeholder="Full Name in English"></td><td><input data-label="Name Kannada" id="kname" class="kn" placeholder="ಹೆಸರು - Kannada Keyboard inda Type Madi"></td></tr>
<tr><td colspan="3"><b>2. Residence (ಪ್ರಸ್ತುತ ವಾಸಸ್ಥಳ)</b></td></tr>
<tr><td>2(i). Address *</td><td><input data-label="Address" placeholder="House / Street / Ward"></td><td><input data-label="Address Kannada" class="kn" placeholder="ಮನೆ / ಬೀದಿ / ವಾರ್ಡ್"></td></tr>
<tr><td>2(ii). Revenue District *</td><td><input data-label="District" placeholder="District"></td><td><input data-label="District Kannada" class="kn" placeholder="ಜಿಲ್ಲೆ"></td></tr>
<tr><td>2(iii). Revenue Block / Taluka *</td><td><input data-label="Taluka" placeholder="Taluka"></td><td><input data-label="Taluka Kannada" class="kn" placeholder="ತಾಲ್ಲೂಕು"></td></tr>
<tr><td>2(iv). City / Village Name *</td><td><input data-label="Village" placeholder="City / Village"></td><td><input data-label="Village Kannada" class="kn" placeholder="ಗ್ರಾಮ / ನಗರ"></td></tr>
<tr><td>2(v). Pincode *</td><td><input data-label="Pincode" placeholder="6-digit Pincode"></td><td><input placeholder="ಪಿನ್ ಕೋಡ್"></td></tr>
<tr><td>2(vi). Mobile Number *</td><td><input data-label="Mobile" placeholder="10-digit Mobile"></td><td><input placeholder="Alternate Mobile"></td></tr>
<tr><td>2(vii). Landline Number and STD Code</td><td><input data-label="Landline" placeholder="STD Code & Landline"></td><td><input placeholder=""></td></tr>
<tr><td>2(viii). E-mail Id</td><td><input data-label="Email" placeholder="Email Address"></td><td><input placeholder=""></td></tr>
<tr><td colspan="3"><b>3 & 4. Father's Name & Residence</b></td></tr>
<tr><td>3. Father's First Name *</td><td><input data-label="Father Name" placeholder="Father's Name"></td><td><input data-label="Father Name Kannada" class="kn" placeholder="ತಂದೆಯ ಹೆಸರು"></td></tr>
<tr><td>4(i). Father Residence Address *</td><td><input data-label="Father Address" placeholder="Father Address"></td><td><input data-label="Father Address Kannada" class="kn" placeholder="ತಂದೆಯ ವಿಳಾಸ"></td></tr>
<tr><td>4(ii). Father Revenue District *</td><td><input data-label="Father District" placeholder="District"></td><td><input data-label="Father District Kannada" class="kn" placeholder="ಜಿಲ್ಲೆ"></td></tr>
<tr><td>4(iii). Father Revenue Block / Taluka *</td><td><input data-label="Father Taluka" placeholder="Taluka"></td><td><input data-label="Father Taluka Kannada" class="kn" placeholder="ತಾಲ್ಲೂಕು"></td></tr>
<tr><td>4(iv). Father City / Village Name *</td><td><input data-label="Father Village" placeholder="City / Village"></td><td><input data-label="Father Village Kannada" class="kn" placeholder="ಗ್ರಾಮ / ನಗರ"></td></tr>
<tr><td>4(v). Father Pincode *</td><td><input data-label="Father Pincode" placeholder="Pincode"></td><td><input placeholder=""></td></tr>
<tr><td>4(vi). Father Mobile Number *</td><td><input data-label="Father Mobile" placeholder="Mobile Number"></td><td><input placeholder=""></td></tr>
<tr><td>4(vii). Father Landline Number and STD Code</td><td><input data-label="Father Landline" placeholder="STD & Landline"></td><td><input placeholder=""></td></tr>
<tr><td>4(viii). Father E-mail Id</td><td><input data-label="Father Email" placeholder="Father Email"></td><td><input placeholder=""></td></tr>
</table>
<h3 style="margin-top:12px">5. Other Details & Employee Photo (≤ 100 KB)</h3>
<div class="grid"><div><label>5(i). Gender *</label><select data-label="Gender"><option>-- Select --</option><option>Male</option><option>Female</option><option>Other</option></select></div><div><label>5(ii). Religion</label><input data-label="Religion" placeholder="Religion"></div><div><label>5(iii). Nationality *</label><input data-label="Nationality" placeholder="e.g., Indian"></div><div><label>5(iv). Social Category *</label><select data-label="Category"><option>-- Select Category --</option><option>GM</option><option>SC</option><option>ST</option><option>OBC</option><option>Cat-1</option><option>Cat-2A</option><option>Cat-2B</option><option>Cat-3A</option><option>Cat-3B</option></select></div><div><label>5(iv.1) Caste Cert No.</label><input data-label="Caste Cert No" placeholder="Certificate Number"></div><div><label>5(v). Date of Birth *</label><input data-label="DOB" type="date"></div><div><label>5(vi). Date of Birth in Words</label><input data-label="DOB Words" placeholder="DOB in Words"></div><div><label>5(vii). Date of Birth in Shaka Era</label><input data-label="DOB Shaka" placeholder="Shaka Era"></div><div><label>5(viii). Height in Centimeters Only</label><input data-label="Height" placeholder="Height in cm"></div><div><label>5(viii-b). Blood Group *</label><select data-label="Blood Group"><option>-- Select --</option><option>A+</option><option>A-</option><option>B+</option><option>B-</option><option>O+</option><option>O-</option><option>AB+</option><option>AB-</option></select></div><div><label>5(ix). Marital Status *</label><select data-label="Marital Status"><option>-- Select --</option><option>Married</option><option>Unmarried</option><option>Widowed</option><option>Divorced</option></select></div></div>
<label>5(x). Employee Upload Photo (≤ 100 KB JPG) *</label>
<div style="display:flex;gap:12px;flex-wrap:wrap;align-items:flex-start">
<div class="photo-box"><span id="txt1">Employee Photo<br>(≤ 100 KB)</span><img id="pp1"></div>
<div><input type="file" id="empPhoto" accept="image/*" onchange="pv(this,'pp1','txt1')"><div class="top"><button type="button" class="gold" onclick="document.getElementById('empPhoto').click()">📁 Upload Photo</button><button type="button" class="green" onclick="openCamera('empPhoto')">📷 Capture Photo</button><button type="button" class="red" onclick="removePhotoBtn(this,'empPhoto','pp1','txt1')">Remove Photo</button></div><p style="font-size:12px">Automatically compressed & resized under 100 KB (.JPG)</p></div>
</div>
<h3>6. Personal Mark of Identification</h3><label>6(i). Identification Mark 1 *</label><div class="grid"><input data-label="ID Mark 1 EN" placeholder="Identification Mark 1 - English"><input data-label="ID Mark 1 KN" class="kn" placeholder="ಗುರುತಿನ ಚಿಹ್ನೆ 1"></div><label>6(ii). Identification Mark 2 *</label><div class="grid"><input data-label="ID Mark 2 EN" placeholder="Identification Mark 2 - English"><input data-label="ID Mark 2 KN" class="kn" placeholder="ಗುರುತಿನ ಚಿಹ್ನೆ 2"></div><label>6(iii). Identification Mark 3</label><div class="grid"><input data-label="ID Mark 3 EN" placeholder="Identification Mark 3 - English"><input data-label="ID Mark 3 KN" class="kn" placeholder="ಗುರುತಿನ ಚಿಹ್ನೆ 3"></div>
</div>

<div class="card part" id="p1bc"><h3>PART I : B. SPOUSE DETAILS - Pages 2–3</h3>
<table><tr><th>Particulars</th><th>English</th><th>ಕನ್ನಡ (Editable)</th></tr>
<tr><td>3(a)(i). Husband Name / Wife Name *</td><td><input data-label="Spouse Name" placeholder="Spouse Name"></td><td><input data-label="Spouse Name Kannada" class="kn" placeholder="ಪತಿ / ಪತ್ನಿಯ ಹೆಸರು"></td></tr>
<tr><td>3(a)(iv). Spouse First Name *</td><td><input data-label="Spouse First Name" placeholder="Spouse First Name"></td><td><input data-label="Spouse First Kannada" class="kn" placeholder="ಮೊದಲ ಹೆಸರು"></td></tr>
<tr><td>3(b)(i). Spouse Residence Address *</td><td><input data-label="Spouse Address" placeholder="Spouse Address"></td><td><input data-label="Spouse Address Kannada" class="kn" placeholder="ವಿಳಾಸ"></td></tr>
<tr><td>3(b)(ii). Revenue District *</td><td><input data-label="Spouse District" placeholder="District"></td><td><input data-label="Spouse District Kannada" class="kn" placeholder="ಜಿಲ್ಲೆ"></td></tr>
<tr><td>3(b)(iii). Revenue Block / Taluka *</td><td><input data-label="Spouse Taluka" placeholder="Taluka"></td><td><input data-label="Spouse Taluka Kannada" class="kn" placeholder="ತಾಲ್ಲೂಕು"></td></tr>
<tr><td>3(b)(iv). City / Village Name *</td><td><input data-label="Spouse Village" placeholder="City / Village"></td><td><input data-label="Spouse Village Kannada" class="kn" placeholder="ಗ್ರಾಮ / ನಗರ"></td></tr>
<tr><td>3(b)(v). Pincode *</td><td><input data-label="Spouse Pincode" placeholder="Spouse Pincode"></td><td><input placeholder=""></td></tr>
<tr><td>3(b)(vi). Mobile Number *</td><td><input data-label="Spouse Mobile" placeholder="Spouse Mobile"></td><td><input placeholder=""></td></tr>
<tr><td>3(b)(vii). Landline Number and STD Code</td><td><input data-label="Spouse Landline" placeholder="STD & Landline"></td><td><input placeholder=""></td></tr>
<tr><td>3(b)(viii). E-mail Id</td><td><input data-label="Spouse Email" placeholder="Spouse Email"></td><td><input placeholder=""></td></tr>
<tr><td>3(c). Whether Spouse Working? *</td><td><select data-label="Spouse Working"><option>No</option><option>Yes</option></select></td><td><input data-label="Spouse Working In" placeholder="Spouse working in"></td></tr>
<tr><td>3(c)(iii). Spouse Designation</td><td><input data-label="Spouse Designation" placeholder="Designation"></td><td><input data-label="Spouse Designation Kannada" class="kn" placeholder="ಹುದ್ದೆ"></td></tr>
<tr><td>3(c)(iv). Spouse Department</td><td><input data-label="Spouse Dept" placeholder="Department"></td><td><input data-label="Spouse Dept Kannada" class="kn" placeholder="ಇಲಾಖೆ"></td></tr>
<tr><td>3(c)(v). Spouse Office Address</td><td><input data-label="Spouse Office" placeholder="Office Address"></td><td><input data-label="Spouse Office Kannada" class="kn" placeholder="ಕಚೇರಿ ವಿಳಾಸ"></td></tr>
<tr><td>3(c)(vi). Spouse Office Pincode</td><td><input data-label="Spouse Office Pincode" placeholder="Office Pincode"></td><td><input placeholder=""></td></tr>
<tr><td>Marriage Certificate Number</td><td><input data-label="Marriage Cert No" placeholder="Certificate Number"></td><td><input placeholder=""></td></tr>
</table>
<label>Family Photo Upload (≤ 100 KB JPG) *</label>
<div style="display:flex;gap:12px;flex-wrap:wrap"><div class="photo-box"><span id="txt2">Family Photo<br>(≤ 100 KB)</span><img id="pp2"></div><div><input type="file" id="famPhoto" accept="image/*" onchange="pv(this,'pp2','txt2')"><div class="top"><button type="button" class="gold" onclick="document.getElementById('famPhoto').click()">📁 Upload Family Photo</button><button type="button" class="green" onclick="openCamera('famPhoto')">📷 Capture Family Photo</button><button type="button" class="red" onclick="removePhotoBtn(this,'famPhoto','pp2','txt2')">Remove Photo</button></div></div></div>
<h3 style="margin-top:15px">PART I : C. HOMETOWN & PERMANENT HOME ADDRESS - Pages 3–4</h3>
<label>Permanent Address *</label><div class="grid"><textarea data-label="Permanent Address EN" placeholder="Permanent Address - English"></textarea><textarea data-label="Permanent Address KN" class="kn" placeholder="ಶಾಶ್ವತ ವಿಳಾಸ - Kannada"></textarea></div>
<div class="grid"><div><label>State * & District *</label><input data-label="Perm State" placeholder="State"><input data-label="Perm District" placeholder="District"></div><div><label>Kannada - State & District</label><input data-label="Perm State KN" class="kn" placeholder="ರಾಜ್ಯ"><input data-label="Perm District KN" class="kn" placeholder="ಜಿಲ್ಲೆ"></div><div><label>Taluka * & City/Village *</label><input data-label="Perm Taluka" placeholder="Taluka"><input data-label="Perm Village" placeholder="City / Village"></div><div><label>Kannada - Taluka & Village</label><input data-label="Perm Taluka KN" class="kn" placeholder="ತಾಲ್ಲೂಕು"><input data-label="Perm Village KN" class="kn" placeholder="ಗ್ರಾಮ / ನಗರ"></div></div>
<label>Home Town Details</label><div class="grid"><div><label>Home State * & Home District *</label><input data-label="Home State" placeholder="Home State"><input data-label="Home District" placeholder="Home District"></div><div><label>Home Taluka * & Home City/Village *</label><input data-label="Home Taluka" placeholder="Home Taluka"><input data-label="Home Village" placeholder="Home City/Village"></div></div>
</div>

<div class="card part" id="p2"><h3>PART II : EDUCATION / EXAMS / FAMILY / NOMINEE - Pages 4–8</h3><div id="edu"></div><button type="button" class="green" onclick="addEdu()">+ Add Qualification</button><div id="exam"></div><button type="button" class="green" onclick="addExam()">+ Add Exam / Training</button><label>Entry Cert & Medical Exam Cert</label><textarea data-label="Entry Cert" placeholder="Entry Cert & Medical Exam Cert Details"></textarea><label>Character / Oath</label><textarea data-label="Character Oath" placeholder="Character / Oath"></textarea><label>Marital Status & Home Town Declaration</label><textarea data-label="Marital Declaration" placeholder="Details"></textarea><label>Verification of entries in Part-1 Certificate</label><textarea data-label="Verification" placeholder="Verification Details"></textarea><div id="fam"></div><button type="button" class="green" onclick="addFam()">+ Add Family Member</button><div id="nom"></div><button type="button" class="green" onclick="addNom()">+ Add Nominee</button></div>

<div class="card part" id="p3"><h3>PART III : PREVIOUS & FOREIGN SERVICE - Pages 8–10</h3><div class="grid"><div><label>Previous Applicable? * & Post Held</label><select data-label="Prev Applicable"><option>-- Select --</option><option>Yes</option><option>No</option></select><input data-label="Prev Post" placeholder="Post Held"></div><div><label>Group & Department *</label><input data-label="Prev Group" placeholder="Group"><input data-label="Prev Dept" placeholder="Department"></div><div><label>Office Address & Purpose</label><input data-label="Prev Office" placeholder="Office Address"><input data-label="Prev Purpose" placeholder="Purpose"></div><div><label>GO No. & GO Date</label><input data-label="Prev GO No" placeholder="GO Number"><input data-label="Prev GO Date" type="date"></div><div><label>Foreign Applicable? * & From Date</label><select data-label="Foreign Applicable"><option>-- Select --</option><option>Yes</option><option>No</option></select><input data-label="Foreign From" type="date"></div><div><label>Foreign Post & Employer</label><input data-label="Foreign Post" placeholder="Post Held"><input data-label="Foreign Employer" placeholder="Foreign Employer"></div><div><label>Contribution & Challan</label><input data-label="Foreign Contribution" placeholder="Amount Received"><input data-label="Foreign Challan" placeholder="Challan No. & Date"></div><div><label>Remarks</label><input data-label="Foreign Remarks" placeholder="Remarks"></div></div></div>

<div class="card part" id="p4"><h3>PART IV : APPOINTMENT / PROBATION / PROMOTION / CADRE - Pages 10–17</h3><div class="grid"><div><label>Appointment Order * & Order Date *</label><input data-label="Appt Order" placeholder="Appointment Order No."><input data-label="Appt Date" type="date"></div><div><label>Notification & Mode of Entry *</label><input data-label="Notification" placeholder="Notification Details"><input data-label="Mode of Entry" placeholder="Mode of Entry"></div><div><label>Appointing Authority *</label><input data-label="Appointing Authority" placeholder="Appointing Authority"></div><div><label>Date of Entry into Govt Service * & Time</label><input data-label="Entry Govt Service" type="date"><select data-label="Entry Time"><option>-- Select --</option><option>FN</option><option>AN</option></select></div><div><label>Present Cadre & Organogram Cadre</label><input data-label="Present Cadre" placeholder="Present Cadre"><input data-label="Organogram Cadre" placeholder="Organogram Cadre"></div><div><label>Office * & Scale Category *</label><input data-label="Office" placeholder="Office / School"><input data-label="Scale" placeholder="Scale Category"></div><div><label>Payscale & Basic Pay *</label><input data-label="Payscale" placeholder="Payscale"><input data-label="Basic Pay" placeholder="Basic Pay"></div><div><label>Group & Post Type *</label><select data-label="Group"><option>-- Group --</option><option>A</option><option>B</option><option>C</option><option>D</option></select><select data-label="Post Type"><option>-- Post Type --</option><option>Permanent</option><option>Temporary</option></select></div><div><label>Date of Next Increment * & Date of Entry to Service Book</label><input data-label="Next Increment" type="date"><input data-label="SB Entry Date" type="date"></div></div><h3 style="margin-top:15px">Probation Details</h3><div class="grid"><div><label>Dept Exam Clearance & Date</label><select data-label="Dept Exam"><option>-- Select --</option><option>Cleared</option><option>Not Cleared</option><option>Exempted</option></select><input data-label="Dept Exam Date" type="date"></div><div><label>Probation Declared? & Extended Upto</label><select data-label="Probation"><option>-- Select --</option><option>Yes</option><option>No</option></select><input data-label="Probation Extended" placeholder="Probation Extended Upto"></div><div><label>Effective Date & Increment Date</label><input data-label="Probation Effective" type="date"><input data-label="Probation Increment" type="date"></div><div><label>Probation Order No. & Order Date</label><input data-label="Probation Order" placeholder="Order No."><input data-label="Probation Order Date" type="date"></div><div><label>Date of Entry to Service Book & Remarks</label><input data-label="Probation SB Date" type="date"><input data-label="Probation Remarks" placeholder="Remarks"></div></div><h3 style="margin-top:15px">Promotion / Demotion / Cadre Change</h3><div id="promo"></div><button type="button" class="green" onclick="addPromo()">+ Add Promotion / Cadre Entry</button></div>

<div class="card part" id="up"><h3>📎 UPLOAD DOCUMENTS & EMPLOYEE DOWNLOADS</h3><div class="top"><button type="button" class="orange" onclick="window.print()">📄 Download PDF</button><button type="button" class="green" onclick="downloadSheet()">📊 Download Sheet + Photos (.xlsx)</button></div>
<label>1. SSLC MARKS CARD</label><div style="display:flex;gap:8px;align-items:center;flex-wrap:wrap"><input type="file" id="sslc" style="flex:1"><button type="button" class="green" onclick="openCamera('sslc')">📷 Rear Cam</button><button type="button" onclick="openCamera('sslc')">📷 Front Cam</button><button type="button" class="red" onclick="removePhotoBtn(this,'sslc','','')">Remove</button></div>
<label>2. PUC MARKS CARD</label><div style="display:flex;gap:8px;align-items:center;flex-wrap:wrap"><input type="file" id="puc" style="flex:1"><button type="button" class="green" onclick="openCamera('puc')">📷 Rear Cam</button><button type="button" onclick="openCamera('puc')">📷 Front Cam</button><button type="button" class="red" onclick="removePhotoBtn(this,'puc','','')">Remove</button></div>
<label>3. DEGREE MARKS CARD / CONVOCATION</label><div style="display:flex;gap:8px;align-items:center;flex-wrap:wrap"><input type="file" id="deg" style="flex:1"><button type="button" class="green" onclick="openCamera('deg')">📷 Rear Cam</button><button type="button" onclick="openCamera('deg')">📷 Front Cam</button><button type="button" class="red" onclick="removePhotoBtn(this,'deg','','')">Remove</button></div>
<label>4. OTHER DOCUMENTS</label><input type="file" id="oth"><button type="button" class="green">+ Upload Others Documents</button></div>

<div class="card"><h3>🔐 ADMIN ONLY — ALL EMPLOYEES DATA & PHOTO DOWNLOAD</h3><button type="button" onclick="unlockAdmin()">Unlock Admin</button><p>Restricted area. Enter Administrator Passcode to view and download all submitted employee records and photos.</p><label>🔑 Enter Admin Passcode</label><input type="password" id="pass" placeholder="Enter Admin Passcode"><div id="adminBox" style="display:none;margin-top:10px"><p>Admin Unlocked!</p><button type="button" class="green" onclick="downloadSheet()">Download All Data - Excel</button><button type="button" onclick="downloadAllStorage()">Download All Stored Employees - Excel</button></div></div>

</form>
<div class="footer"><span>Designed by: KARIBASAPPA DODDAJJARA GANESH P N (Mob: 9886201982, 9686376237)</span><br>Support and Guidance : PUSHPA R BEO & KSPSTA SORAB</div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js"></script>
<script src="https://www.google.com/jsapi"></script>
<script>
// ===== OPTION CHANGE - VIDEO RITI - CLICK MADIDRE COLOUR + PART CHANGE =====
function showPart(id, btn){
  var parts=['p1a','p1bc','p2','p3','p4','up'];
  // 1. Ella Button galinda Active tege
  document.querySelectorAll('#tabBar button').forEach(function(b){ b.classList.remove('active'); });
  // 2. Click madida Button ge Active haki - RED + YELLOW Border - Video RITI
  if(btn){ btn.classList.add('active'); }
  // 3. View All andre Ella Show
  if(id=='all'){
    parts.forEach(function(p){ var el=document.getElementById(p); if(el){ el.classList.add('show'); el.style.display='block'; } });
    window.scrollTo({top:0, behavior:'smooth'});
    return;
  }
  // 4. Bere ella Part Hide, Click madida Part matra Show - Video RITI
  parts.forEach(function(p){
    var el=document.getElementById(p);
    if(el){
      if(p==id){ el.classList.add('show'); el.style.display='block'; }
      else { el.classList.remove('show'); el.style.display='none'; }
    }
  });
  var t=document.getElementById(id);
  if(t){ t.scrollIntoView({behavior:'smooth', block:'start'}); }
}
// ===== GOOGLE TRANSLITERATION - KANNADA BOX =====
google.load("elements", "1", {packages: "transliteration"});
function onTransLoad(){
  var opt={sourceLanguage: google.elements.transliteration.LanguageCode.ENGLISH, destinationLanguage: [google.elements.transliteration.LanguageCode.KANNADA], shortcutKey: 'ctrl+g', transliterationEnabled: true};
  var ctrl = new google.elements.transliteration.TransliterationControl(opt);
  var ids=[];
  document.querySelectorAll('.kn').forEach(function(el,i){ if(!el.id){el.id='kn_'+i;} ids.push(el.id); });
  ctrl.makeTransliteratable(ids);
}
google.setOnLoadCallback(onTransLoad);
function pv(el,id,txt){if(!el.files||!el.files[0])return;var r=new FileReader();r.onload=function(e){var im=document.getElementById(id);if(im){im.src=e.target.result;im.style.display='block'}var t=document.getElementById(txt);if(t)t.style.display='none'};r.readAsDataURL(el.files[0])}
function openCamera(id){var inp=document.getElementById(id);if(inp){inp.setAttribute('capture','environment');inp.click();}}
function removePhotoBtn(btn,inputId,imgId,txtId){var inp=document.getElementById(inputId);if(inp){var newInp=inp.cloneNode(true);newInp.value='';if(imgId){newInp.onchange=function(){pv(this,imgId,txtId)};}inp.parentNode.replaceChild(newInp,inp);newInp.id=inputId;}if(imgId){var im=document.getElementById(imgId);if(im){im.src='';im.style.display='none';im.removeAttribute('src');}}if(txtId){var t=document.getElementById(txtId);if(t)t.style.display='block';}alert('Photo Removed ✅');}
function getAllData(){var rows=[];document.querySelectorAll('input,select,textarea').forEach(function(e){if(e.type=='password'||e.type=='file')return;var label=e.getAttribute('data-label')||e.placeholder||e.type||'Field';rows.push({Field:label,Value:e.value||''});});return rows;}
function saveDraft(){var data={};document.querySelectorAll('input,select,textarea').forEach(function(e,i){if(e.type!='file'&&e.type!='password')data[i]=e.value});localStorage.setItem('esr_sorab_all',JSON.stringify(data));var kg=document.getElementById('kgid').value||'NO_KGID';var nm=document.getElementById('ename').value||'NO_NAME';var all=JSON.parse(localStorage.getItem('esr_all_employees')||'{}');var rec={};rec.name=nm;rec.data=data;rec.dt=new Date().toLocaleString();all[kg]=rec;localStorage.setItem('esr_all_employees',JSON.stringify(all));alert('Draft Saved! ✅');}
function loadDraft(){var d=JSON.parse(localStorage.getItem('esr_sorab_all')||'{}');document.querySelectorAll('input,select,textarea').forEach(function(e,i){if(d[i]!=undefined&&e.type!='file'&&e.type!='password')e.value=d[i]});alert('Draft Loaded! ✅');}
function clearForm(){if(confirm('Clear Form?')){document.getElementById('f').reset();['empPhoto','famPhoto','sslc','puc','deg','oth'].forEach(function(id){var el=document.getElementById(id);if(el)el.value='';});['pp1','pp2'].forEach(function(id){var im=document.getElementById(id);if(im){im.src='';im.style.display='none';}});['txt1','txt2'].forEach(function(id){var t=document.getElementById(id);if(t)t.style.display='block';});localStorage.removeItem('esr_sorab_all');alert('Form Cleared ✅');}}
function submitData(){saveDraft();alert('Data Submitted / Saved! ✅ Thank You!')}
function downloadSheet(){var kg=document.getElementById('kgid').value||'';var nm=document.getElementById('ename').value||'';var rows=getAllData();var ws_data=[["ESR - SORAB - ALL DATA"],["KGID",kg],["Name",nm],["Date",new Date().toLocaleString()],[],["Field","Value"]];rows.forEach(function(r){ws_data.push([r.Field,r.Value]);});var ws=XLSX.utils.aoa_to_sheet(ws_data);ws['!cols']=[{wch:35},{wch:60}];var wb=XLSX.utils.book_new();XLSX.utils.book_append_sheet(wb,ws,"ESR Data");XLSX.writeFile(wb,(nm||'ESR')+'_'+(kg||'SORAB')+'_ALL_DATA.xlsx');alert('Excel Downloaded! ✅');}
function downloadAllStorage(){var all=JSON.parse(localStorage.getItem('esr_all_employees')||'{}');var ws_data=[["KGID","Name","Date","All Fields"]];Object.keys(all).forEach(function(k){ws_data.push([k,all[k].name,all[k].dt,JSON.stringify(all[k].data)]);});var ws=XLSX.utils.aoa_to_sheet(ws_data);var wb=XLSX.utils.book_new();XLSX.utils.book_append_sheet(wb,ws,"All Employees");XLSX.writeFile(wb,'ALL_EMPLOYEES_SORAB.xlsx');alert('All Employees Excel Downloaded! ✅');}
function unlockAdmin(){var p=document.getElementById('pass').value||prompt('Enter Admin Passcode');if(p=='1984'){document.getElementById('adminBox').style.display='block';alert('Admin Unlocked')}else alert('Wrong Passcode')}
function addEdu(){document.getElementById('edu').insertAdjacentHTML('beforeend','<div class="box"><b>Qualification</b> <button type="button" onclick="this.parentElement.remove()">Remove</button><div class="grid"><input data-label="Course" placeholder="Course"><input data-label="Course Type" placeholder="Course Type, Mode & Year"><input data-label="Reg No" placeholder="Reg. No. & Languages"><input data-label="Subjects" placeholder="Core Subjects & Medium"><input data-label="Marks" placeholder="% Marks, State & Board"><input data-label="Cert No" placeholder="Certificate Number"></div></div>')}
function addExam(){document.getElementById('exam').insertAdjacentHTML('beforeend','<div class="box"><b>Exam / Training</b> <button type="button" onclick="this.parentElement.remove()">Remove</button><div class="grid"><input data-label="Exam Name" placeholder="Exam / Training Name"><input data-label="Exam Year" placeholder="Year, Session, Date & Reg No"><input data-label="Exam Cert" placeholder="Certificate No., Cadre & Institution"></div></div>')}
function addFam(){document.getElementById('fam').insertAdjacentHTML('beforeend','<div class="box"><b>Family Member</b> <button type="button" onclick="this.parentElement.remove()">Remove</button><div class="grid"><input data-label="Family Member" placeholder="Relation & Name"><input data-label="Family DOB" placeholder="Gender, DOB & Dependent"><input data-label="Family Income" placeholder="Working In, Income & Disability"><input data-label="Family Address" placeholder="Address, District, Taluka, Village, Pincode, Mobile"></div></div>')}
function addNom(){document.getElementById('nom').insertAdjacentHTML('beforeend','<div class="box"><b>Nomination</b> <button type="button" onclick="this.parentElement.remove()">Remove</button><div class="grid"><input data-label="Nomination For" placeholder="Nomination For, Policy No., Share %"><input data-label="Nominee Name" placeholder="Nominee Name, Relation, Gender & DOB"><input data-label="Nomination Date" placeholder="Date of Nomination"><input data-label="Nominee Address" placeholder="Nominee Address & Alternative Nominee"></div></div>')}
function addPromo(){document.getElementById('promo').insertAdjacentHTML('beforeend','<div class="box"><b>Promotion / Cadre</b> <button type="button" onclick="this.parentElement.remove()">Remove</button><div class="grid"><input data-label="Promo Type" placeholder="Type & Effective Date"><input data-label="Promo Before" placeholder="Before: Dept, Payscale & Basic"><input data-label="Promo After" placeholder="After: Dept, Payscale & New Basic"><input data-label="Promo Order" placeholder="Inc., Pay, Next Inc., Order No/Date"></div></div>')}
addEdu();addEdu();addEdu();addExam();addFam();addNom();addPromo();
setInterval(function(){var d={};document.querySelectorAll('input,select,textarea').forEach(function(e,i){if(e.type!='file'&&e.type!='password')d[i]=e.value});localStorage.setItem('esr_sorab_all',JSON.stringify(d));},30000);
</script></body></html>
