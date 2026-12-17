<!doctype html>
<html lang="ar" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>علي كرار محمد عادل | الأمن السيبراني وأجزاء الحاسبة</title>
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;700;900&display=swap" rel="stylesheet">
<style>
:root{--bg:#071a24;--card:#0e2a38;--ink:#e8f4f2;--cu:#f2a65a;--pcb:#2fbf8f;--line:#1f4a5c}
*{box-sizing:border-box;margin:0}
html{scroll-behavior:smooth}
body{font-family:Cairo,Tahoma,sans-serif;background:var(--bg);color:var(--ink);line-height:1.8}
nav{position:sticky;top:0;z-index:2;background:var(--bg);border-bottom:1px solid var(--line);padding:10px 5%;display:flex;flex-wrap:wrap;gap:8px 20px;justify-content:space-between}
a{color:var(--cu);text-decoration:none}
header,section,footer{padding:48px 5%;max-width:1150px;margin:auto}
h1{font-size:clamp(2rem,7vw,3.8rem);font-weight:900;line-height:1.35}
h2{font-size:1.7rem;margin-bottom:20px}
header p{max-width:60ch;margin:12px 0 22px}
.btn{display:inline-block;background:var(--cu);color:#071a24;font-weight:700;padding:10px 24px;border-radius:6px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(270px,1fr));gap:18px}
article,.map{background:var(--card);border:1px solid var(--line);border-radius:10px;overflow:hidden}
.pic{height:200px;background:#fff;display:grid;place-items:center;color:#456;text-align:center}
.pic img{width:100%;height:100%;object-fit:contain}
.body,.map{padding:16px}
h3{color:var(--cu)}
.risk{border-top:1px dashed var(--line);margin-top:8px;padding-top:8px;font-size:.93rem}
.risk b{color:var(--pcb)}
.board{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;margin-top:10px;background:#0b4636;padding:12px;border-radius:8px;border:3px solid var(--pcb)}
.board div{background:#06222c;border:1px solid var(--cu);border-radius:4px;padding:10px 4px;text-align:center;font-size:.82rem;min-height:62px;display:grid;place-items:center}
.board .w{grid-column:span 2}.board .f{grid-column:1/-1}
</style>
</head>
<body>
<nav><strong>علي كرار محمد عادل</strong><span><a href="#parts">الأجزاء</a> | <a href="#maps">الخرائط الداخلية</a> | <a href="#safe">الحماية</a></span></nav>
<header>
<h1>افهم حاسبتك من الداخل<br>حتى تحميها</h1>
<p>الأمن السيبراني يبدأ من معرفة العتاد. تعرّف على كل جزء، ماذا يفعل، وما الخطر الذي قد يأتي منه. إعداد: علي كرار محمد عادل.</p>
<a class="btn" href="#parts">استكشف الأجزاء</a>
</header>
<section id="parts"><h2>أجزاء الحاسبة بالصور</h2><div class="grid" id="list"></div></section>
<section id="maps"><h2>خرائط الأجزاء من الداخل</h2><p>مخططات تعليمية مبسطة، ومواقع القطع تختلف من جهاز لآخر.</p><div class="grid" id="mapList" style="margin-top:16px"></div></section>
<section id="safe"><h2>خمس خطوات لحماية جهازك</h2>
<ol>
<li>حدّث نظام التشغيل والتعريفات وBIOS من الموقع الرسمي.</li>
<li>استخدم كلمة مرور قوية ومختلفة لكل حساب، مع التحقق بخطوتين.</li>
<li>فعّل الجدار الناري وبرنامج الحماية.</li>
<li>لا توصل فلاش USB مجهولاً ولا تفتح روابط مشبوهة.</li>
<li>احتفظ بنسخة احتياطية منفصلة عن الجهاز.</li>
</ol></section>
<footer>© 2026 علي كرار محمد عادل — صور الأجزاء من ويكيبيديا / ويكيميديا كومنز.</footer>
<script>
const parts=[
["الكيس (Case)","Computer_case","يحتوي القطع الداخلية ويساعد على تبريدها.","الوصول الفيزيائي للجهاز","اقفله وضعه في مكان آمن."],
["الشاشة (Monitor)","Computer_monitor","تعرض الصورة القادمة من كرت الشاشة.","التلصص على المعلومات","اقفل الشاشة عند مغادرتك (Win+L)."],
["لوحة المفاتيح","Computer_keyboard","لإدخال النصوص والأوامر.","مسجّلات المفاتيح (Keylogger)","افحص المنافذ وحدّث برنامج الحماية."],
["الماوس (الفأرة)","Computer_mouse","يحرك المؤشر بواسطة حساس ضوئي.","أجهزة USB مزيفة تكتب أوامر","لا تستخدم ملحقات مجهولة المصدر."],
["اللوحة الأم","Motherboard","تربط كل القطع ببعضها.","برمجيات خبيثة في BIOS/UEFI","فعّل Secure Boot."],
["المعالج (CPU)","Central_processing_unit","ينفذ تعليمات البرامج.","ثغرات مثل Spectre وMeltdown","ثبّت تحديثات النظام وBIOS."],
["الذاكرة (RAM)","Random-access_memory","تخزن مؤقتاً ما يعمل الآن.","سحب بيانات من الذاكرة","أطفئ الجهاز عند تركه بمكان غير آمن."],
["كرت الشاشة (GPU)","Graphics_card","يعالج الرسوميات.","برامج التعدين الخفية","راقب استهلاكه وحرارته."],
["قرص SSD","Solid-state_drive","تخزين سريع دون أجزاء متحركة.","سرقة البيانات","شفّر القرص (BitLocker)."],
["القرص الصلب (HDD)","Hard_disk_drive","يخزن البيانات على أقراص مغناطيسية.","استعادة الملفات بعد رميه","امسحه مسحاً آمناً قبل التخلص منه."],
["مجهز القدرة (PSU)","Power_supply_unit_(computer)","يوزع الكهرباء على القطع.","انقطاع أو تذبذب التيار","استخدم UPS."],
["كرت الشبكة (NIC)","Network_interface_controller","يوصل الحاسبة بالشبكة.","التجسس على الشبكة","استخدم HTTPS وتشفير WPA3."]];
list.innerHTML=parts.map(p=>`<article><div class="pic" data-w="${p[1]}">${p[0]}<br>(الصورة تحتاج إنترنت)</div><div class="body"><h3>${p[0]}</h3><p>${p[2]}</p><div class="risk"><b>الخطر:</b> ${p[3]}<br><b>الحماية:</b> ${p[4]}</div></div></article>`).join('');
document.querySelectorAll('[data-w]').forEach(async el=>{
 try{const r=await fetch('https://en.wikipedia.org/api/rest_v1/page/summary/'+el.dataset.w);
 const d=await r.json();if(!d.thumbnail)return;
 const i=new Image();i.alt=el.parentNode.querySelector('h3').textContent;
 i.onload=()=>el.replaceChildren(i);i.src=d.thumbnail.source;}catch(e){}
});
// w = عمودان ، f = سطر كامل
const maps={
"داخل الكيس":["f:مجهز القدرة PSU","مروحة خلفية","w:اللوحة الأم","مبرد المعالج","RAM","مراوح أمامية","w:كرت الشاشة","SSD / HDD"],
"اللوحة الأم":["منافذ I/O","مقبس المعالج","فتحات RAM","شريحة الشبكة","VRM منظم الجهد","موصل الطاقة 24","w:فتحة PCIe x16","فتحة M.2","شريحة الصوت","شريحة BIOS","الشرائح Chipset","f:منافذ SATA وبطارية CMOS"],
"شريحة المعالج":["نواة 1","نواة 2","ذاكرة L2","نواة 3","نواة 4","ذاكرة L2","f:ذاكرة L3 المشتركة","متحكم الذاكرة","رسوميات مدمجة","متحكم PCIe"],
"داخل الماوس":["زر أيسر Switch","عجلة التمرير","زر أيمن Switch","شريحة التحكم","حساس ضوئي","LED / ليزر","f:سلك USB أو بطارية ووحدة لاسلكية"],
"داخل لوحة المفاتيح":["f:أغطية المفاتيح Keycaps","f:المفاتيح أو القبب المطاطية","f:طبقات الدوائر أو اللوحة PCB","شريحة التحكم","مؤشرات LED","منفذ USB"],
"داخل الشاشة":["f:طبقة العرض LCD / OLED","f:الإضاءة الخلفية (في LCD)","لوحة التحكم T-Con","اللوحة الرئيسية","لوحة الطاقة"]};
mapList.innerHTML=Object.entries(maps).map(([t,c])=>`<div class="map"><h3>${t}</h3><div class="board">${c.map(x=>{const m=x.match(/^([wf]):(.*)/);return `<div class="${m?m[1]:''}">${m?m[2]:x}</div>`}).join('')}</div></div>`).join('');
</script>
</body>
</html>
