
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Maintenance Report</title>
<style>
*{box-sizing:border-box} body{font-family:Arial,sans-serif;background:#eef2f5;margin:0;padding:10px}
.page{background:#fff;max-width:780px;margin:auto;padding:18px;border-radius:10px}
h1{text-align:center;margin:0;font-size:22px}
.sub{text-align:center;color:#666;font-size:13px;margin:4px 0 12px}
.top{display:flex;justify-content:space-between;background:#f2f6f9;padding:10px;border-radius:8px;font-size:14px}
h2{font-size:15px;background:#0b3d66;color:#fff;padding:8px 10px;border-radius:6px;margin:18px 0 8px}
label{font-size:12px;font-weight:bold;display:block;margin:8px 0 3px}
input,select,textarea{width:100%;padding:9px;border:1px solid #ccc;border-radius:6px;font-size:14px}
textarea{min-height:70px}
.row{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.photos{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.photo{border:2px dashed #aaa;border-radius:8px;padding:8px;text-align:center;font-size:13px}
.photo img{width:100%;max-height:160px;object-fit:cover;display:none;border-radius:6px}
.photo input{border:none;padding:4px}
.sig{border:1px solid #333;border-radius:6px;height:100px;width:100%;touch-action:none}
.sig-row{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.btns{display:flex;gap:8px;flex-wrap:wrap;margin-top:18px}
button{flex:1;padding:12px;border:none;border-radius:8px;font-weight:bold;cursor:pointer;font-size:14px}
.print{background:#007bff;color:#fff}.folder{background:#28a745;color:#fff}.clear{background:#eee}
.small{font-size:12px;color:#666;text-align:center;margin-top:6px}
@media print{body{background:#fff;padding:0}.no-print{display:none!important}.page{max-width:100%;border-radius:0}input,textarea{border:none;border-bottom:1px solid #999;border-radius:0}}
</style>
</head>
<body>
<div class="page">
<h1>MAINTENANCE REPORT</h1>
<div class="sub">General Use</div>
<div class="top"><div><b>Report No:</b> <span id="rNo" style="color:#d00"></span></div><div id="dateNow"></div></div>

<div class="row">
<div><label>Site / Location</label><input type="text"></div>
<div><label>Equipment</label><input type="text"></div>
</div>
<div class="row">
<div><label>Work Order No</label><input type="text"></div>
<div><label>Reported By</label><input type="text"></div>
</div>

<h2>1. NON-CONFORMANCE</h2>
<label>Fault Found</label><textarea placeholder="What is wrong?"></textarea>
<div class="row">
<div><label>Category</label><select><option>Mechanical</option><option>Electrical</option><option>Safety</option><option>Quality</option><option>Other</option></select></div>
<div><label>Risk</label><select><option>Low</option><option>Medium</option><option>High</option><option>Critical</option></select></div>
</div>
<label>Immediate Action</label><textarea placeholder="What was done to make safe?"></textarea>

<h2>2. ACTION & COMMENTS</h2>
<label>Action Required</label><textarea placeholder="What needs to be done?"></textarea>
<div class="row">
<div><label>Allocated To</label><input type="text"></div>
<div><label>Due Date</label><input type="date"></div>
</div>
<label>Comments</label><textarea placeholder="Comments / parts needed"></textarea>

<h2>3. COMPLETED SUMMARY</h2>
<label>Work Done</label><textarea placeholder="What was done? Test result?"></textarea>
<div class="row">
<div><label>Date Completed</label><input type="date"></div>
<div><label>Result</label><select><option>Pass - Back in Service</option><option>Pass - Monitor</option><option>Fail - Further Work</option></select></div>
</div>

<h2>4. PHOTOS (4)</h2>
<div class="photos">
<div class="photo">Photo 1<br><img id="i1"><input type="file" accept="image/*" capture="environment" onchange="prev(this,'i1')"></div>
<div class="photo">Photo 2<br><img id="i2"><input type="file" accept="image/*" capture="environment" onchange="prev(this,'i2')"></div>
<div class="photo">Photo 3<br><img id="i3"><input type="file" accept="image/*" capture="environment" onchange="prev(this,'i3')"></div>
<div class="photo">Photo 4<br><img id="i4"><input type="file" accept="image/*" capture="environment" onchange="prev(this,'i4')"></div>
</div>

<h2>ADDITIONAL INFORMATION</h2>
<div class="no-print" style="border:1px solid #ddd;padding:10px;border-radius:8px;background:#fafafa">
<label>Upload PDF</label><input type="file" id="pdfFile" accept="application/pdf">
<button type="button" style="background:#6f42c1;color:#fff;width:100%;margin-top:8px" onclick="sumPDF()">Summarize PDF to Below</button>
<div id="pdfStatus" class="small"></div>
</div>
<label>Notes</label><textarea id="addInfo" style="min-height:120px" placeholder="PDF summary will appear here, or type notes"></textarea>

<h2>SIGNATURES</h2>
<div class="sig-row">
<div><label>Technician Name</label><input type="text"><label>Signature</label><canvas class="sig" id="s1"></canvas><button type="button" class="no-print clear" style="padding:5px;font-size:12px" onclick="clr('s1')">Clear</button><label>Date</label><input type="date"></div>
<div><label>Supervisor Name</label><input type="text"><label>Signature</label><canvas class="sig" id="s2"></canvas><button type="button" class="no-print clear" style="padding:5px;font-size:12px" onclick="clr('s2')">Clear</button><label>Date</label><input type="date"></div>
</div>

<div class="btns no-print">
<button class="folder" onclick="folder()">📁 Select Folder</button>
<button class="print" onclick="window.print()">🖨️ Print / PDF</button>
<button class="clear" onclick="if(confirm('Clear?'))location.reload()">Clear</button>
</div>
<div id="folderName" class="small no-print">No folder selected - PDF goes to Downloads</div>
</div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>
<script>
pdfjsLib.GlobalWorkerOptions.workerSrc='https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js';
const n=new Date(); const ymd=n.getFullYear()+String(n.getMonth()+1).padStart(2,'0')+String(n.getDate()).padStart(2,'0');
document.getElementById('rNo').textContent='MR-'+ymd+'-'+Math.floor(100+Math.random()*900);
document.getElementById('dateNow').textContent=n.toLocaleDateString('en-GB');
function prev(inp,id){const f=inp.files[0]; if(!f)return; const im=document.getElementById(id); im.src=URL.createObjectURL(f); im.style.display='block';}
function setup(id){const c=document.getElementById(id),x=c.getContext('2d'); function rs(){c.width=c.offsetWidth;c.height=100;x.strokeStyle='#000';x.lineWidth=2;x.lineCap='round'} rs(); addEventListener('resize',rs); let d=false,l=null; function p(e){const r=c.getBoundingClientRect(),t=e.touches?e.touches[0]:e; return {x:t.clientX-r.left,y:t.clientY-r.top}} c.addEventListener('mousedown',e=>{d=true;l=p(e)}); c.addEventListener('mousemove',e=>{if(!d)return;const q=p(e);x.beginPath();x.moveTo(l.x,l.y);x.lineTo(q.x,q.y);x.stroke();l=q}); addEventListener('mouseup',()=>d=false); c.addEventListener('touchstart',e=>{e.preventDefault();d=true;l=p(e)}); c.addEventListener('touchmove',e=>{e.preventDefault();if(!d)return;const q=p(e);x.beginPath();x.moveTo(l.x,l.y);x.lineTo(q.x,q.y);x.stroke();l=q}); c.addEventListener('touchend',()=>d=false);}
setup('s1'); setup('s2'); function clr(id){document.getElementById(id).getContext('2d').clearRect(0,0,999,999);}
async function folder(){try{if(window.showDirectoryPicker){const d=await window.showDirectoryPicker(); document.getElementById('folderName').textContent='Folder: '+d.name}else alert('Use Print > Save as PDF to choose folder');}catch(e){}}
async function sumPDF(){
 const f=document.getElementById('pdfFile').files[0]; const st=document.getElementById('pdfStatus');
 if(!f){alert('Upload PDF first');return} st.textContent='Reading PDF...';
 try{
  const buf=await f.arrayBuffer(); const pdf=await pdfjsLib.getDocument({data:buf}).promise; let txt='';
  for(let i=1;i<=pdf.numPages;i++){const pg=await pdf.getPage(i); const tc=await pg.getTextContent(); txt+=' '+tc.items.map(a=>a.str).join(' ');}
  let sents=txt.split(/(?<=[.!:;])\s+/).filter(s=>s.trim().length>25 && s.length<350);
  const keys=['fail','fault','leak','damage','defect','action','repair','replace','check','test','pass','critical','urgent','recommend','safety','required','issue'];
  let scored=sents.map(s=>{let sc=0; const l=s.toLowerCase(); keys.forEach(k=>{if(l.includes(k))sc++}); return {s:s.trim(),sc}});
  scored.sort((a,b)=>b.sc-a.sc); const top=scored.slice(0,8).map(o=>o.s);
  document.getElementById('addInfo').value='Summary from '+f.name+' ('+pdf.numPages+' pages):\n\n'+top.map((s,i)=>(i+1)+'. '+s).join('\n');
  st.textContent='Done! '+pdf.numPages+' pages summarized.';
 }catch(e){st.textContent='Error: '+e.message}
}
</script>
</body>
</html>
