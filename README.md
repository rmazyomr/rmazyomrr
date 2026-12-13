# rmazyomrr<html>
<head>
<title>رمزي عمر أبو مشاري</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
</head>
<body style="text-align:center; font-family:Arial; background:#0f0f1a; color:white; padding:20px; direction:rtl;">

<h1 style="color:#FFD700; font-size:28px;">مرحباً بك في موقعنا الرسمي</h1>
<h2 style="font-size:22px;">مرحباً بك ضيفنا الكريم في موقع رمزي عمر أبو مشاري</h2>
<p style="font-size:19px;">نورت موقعنا الرسمي رمزي عمر</p>
<p style="font-size:19px;">نقدم لك تواصل معنا في جميع التطبيقات التاليه 👇🏻</p>

<h2 style="color:#FFD700;">للتواصل</h2>
<a href="https://wa.me/967776361401" style="background:#25D366; color:white; padding:16px 30px; text-decoration:none; border-radius:30px; font-size:21px; font-weight:bold; display:block; max-width:320px; margin:10px auto;">💬 واتساب</a>
<a href="https://t.me/rmazyomr" style="background:#0088cc; color:white; padding:16px 30px; text-decoration:none; border-radius:30px; font-size:21px; font-weight:bold; display:block; max-width:320px; margin:10px auto;">✈️ تيليجرام</a>
<a href="https://www.tiktok.com/@rmazyomr" style="background:#000; color:white; padding:16px 30px; text-decoration:none; border-radius:30px; font-size:21px; font-weight:bold; display:block; max-width:320px; margin:10px auto; border:1px solid #fff;">🎵 تيك توك</a>
<a href="https://www.facebook.com/rmazyomr" style="background:#1877F2; color:white; padding:16px 30px; text-decoration:none; border-radius:30px; font-size:21px; font-weight:bold; display:block; max-width:320px; margin:10px auto;">👍 فيسبوك</a>
<a href="https://mail.google.com/mail/?view=cm&fs=1&to=rmazyomr@gmail.com&su=رسالة لفريق الدعم الفني" style="background:#D93025; color:white; padding:16px 30px; text-decoration:none; border-radius:30px; font-size:21px; font-weight:bold; display:block; max-width:320px; margin:10px auto;">📧 التواصل مع فريق الدعم</a>

<br><hr style="border:1px solid #333; width:85%;"><br>

<h2 style="color:#FFD700; font-size:26px;">🕌 منصة الفتح الإسلامية</h2>
<p style="font-size:14px; color:#ccc;">المحتوى من منصة الفتح - مجاني مع ذكر المصدر</p>

<!-- آية الكرسي -->
<div style="background:white; color:black; padding:20px; border-radius:20px; max-width:560px; margin:15px auto; text-align:center;">
<h3>📖 آية الكرسي</h3>
<p id="kursi" style="font-size:23px; line-height:2;">جاري التحميل...</p>
</div>

<!-- مواقيت الصلاة -->
<div style="background:#1a1a2e; padding:20px; border-radius:20px; max-width:560px; margin:15px auto;">
<h3 style="color:#FFD700; margin:0;">🕋 مواقيت الصلاة - تريم، حضرموت</h3>
<p id="prayer" style="font-size:18px; line-height:2;">جاري التحميل...</p>
<button onclick="loadPrayer()" style="background:#FFD700; color:black; padding:9px 22px; border:none; border-radius:20px; font-weight:bold;">تحديث 🔄</button>
</div>

<!-- المصحف + الصوت -->
<div style="background:white; color:black; padding:20px; border-radius:20px; max-width:560px; margin:15px auto; text-align:center;">
<h3>📖 المصحف الكريم</h3>
<label>اختر السورة:</label><br>
<select id="surahList" onchange="loadSurah()" style="width:95%; padding:12px; margin:10px 0; border-radius:10px; font-size:18px;">
<option value="1">1 - الفاتحة</option>
</select>

<h3 style="margin-top:20px;">🎧 استمع للسورة</h3>
<audio id="player" controls style="width:100%;">
<source id="audioSource" src="" type="audio/mpeg">
متصفحك لا يدعم تشغيل الصوت
</audio>
<p style="font-size:13px; color:#888;">اضغط تشغيل لسماع السورة المختارة</p>

<div id="surahContent" style="font-size:24px; line-height:2.2; margin-top:15px; text-align:right; direction:rtl;">اختر سورة لعرض آياتها هنا</div>
</div>

<!-- حديث + دعاء -->
<div style="background:white; color:black; padding:20px; border-radius:20px; max-width:560px; margin:15px auto; text-align:center;">
<h3>🕌 حديث اليوم</h3>
<p id="hadith" style="font-size:19px; line-height:1.8;">جاري التحميل...</p>
<button onclick="loadHadith()" style="background:#0f0f1a; color:#FFD700; padding:10px 25px; border:none; border-radius:20px; font-weight:bold;">حديث جديد 🔄</button>
</div>

<div style="background:white; color:black; padding:20px; border-radius:20px; max-width:560px; margin:15px auto; text-align:center;">
<h3>🤲 دعاء اليوم</h3>
<p id="dua" style="font-size:19px; line-height:1.8;">جاري التحميل...</p>
<button onclick="loadDua()" style="background:#0f0f1a; color:#FFD700; padding:10px 25px; border:none; border-radius:20px; font-weight:bold;">دعاء جديد 🔄</button>
</div>

<!-- أسماء الله الحسنى -->
<div style="background:white; color:black; padding:20px; border-radius:20px; max-width:560px; margin:15px auto; text-align:center;">
<h3>✨ أسماء الله الحسنى</h3>
<div id="asmaa" style="display:flex; flex-wrap:wrap; gap:8px; justify-content:center;">جاري التحميل...</div>
</div>

<script>
// آية الكرسي
async function loadKursi(){
  try{
    let r = await fetch('https://alfathplatform.vercel.app/api/v1/ayah/2/255');
    let d = await r.json();
    let a = d.data || d;
    document.getElementById('kursi').innerText = a.text || a.ayah || JSON.stringify(a);
  }catch(e){ document.getElementById('kursi').innerText = 'تعذر التحميل'; }
}

// مواقيت الصلاة - تريم
async function loadPrayer(){
  try{
    let r = await fetch('https://alfathplatform.vercel.app/api/v1/prayer-times?lat=15.957&lon=48.776&method=4&tz=Asia/Aden');
    let d = await r.json();
    let p = d.data || d;
    let t = p.timings || p;
    if(t.Fajr){
      document.getElementById('prayer').innerHTML = 'الفجر: ' + t.Fajr + '<br>الشروق: ' + t.Sunrise + '<br>الظهر: ' + t.Dhuhr + '<br>العصر: ' + t.Asr + '<br>المغرب: ' + t.Maghrib + '<br>العشاء: ' + t.Isha;
    } else {
      document.getElementById('prayer').innerText = JSON.stringify(p);
    }
  }catch(e){ document.getElementById('prayer').innerText = 'تعذر تحميل مواقيت الصلاة'; }
}

// قائمة السور
async function loadSurahsList(){
  try{
    let r = await fetch('https://alfathplatform.vercel.app/api/v1/surahs.json');
    let d = await r.json();
    let list = d.data || d.surahs || d;
    let sel = document.getElementById('surahList');
    sel.innerHTML = '';
    if(Array.isArray(list)){
      list.forEach(function(s){
        let num = s.number || s.id;
        let name = s.name || s.arabicName || s.title || ('سورة ' + num);
        let opt = document.createElement('option');
        opt.value = num;
        opt.text = num + ' - ' + name;
        sel.appendChild(opt);
      });
    }
    loadSurah();
  }catch(e){}
}

// تحميل سورة + صوتها
async function loadSurah(){
  let num = document.getElementById('surahList').value;
  if(!num) return;
  document.getElementById('surahContent').innerText = 'جاري تحميل السورة...';
  // الصوت
  let player = document.getElementById('player');
  let src = document.getElementById('audioSource');
  let padded = String(num).padStart(3,'0');
  src.src = 'https://alfathplatform.vercel.app/api/v1/reciters/' + padded + '.mp3';
  player.load();
  try{
    let r = await fetch('https://alfathplatform.vercel.app/api/v1/surah/' + num);
    let d = await r.json();
    let s = d.data || d;
    let ayahs = s.ayahs || s.ayat || s;
    let html = '';
    if(Array.isArray(ayahs)){
      ayahs.forEach(function(a){
        let txt = a.text || a.ayah || a;
        html += txt + ' ﴿' + (a.numberInSurah || a.number || '') + '﴾ ';
      });
      document.getElementById('surahContent').innerHTML = html;
    } else {
      document.getElementById('surahContent').innerText = JSON.stringify(s);
    }
  }catch(e){ document.getElementById('surahContent').innerText = 'تعذر تحميل السورة'; }
}

// حديث
async function loadHadith(){
  try{
    let r = await fetch('https://alfathplatform.vercel.app/api/v1/random/hadith');
    let d = await r.json();
    let h = d.data || d;
    document.getElementById('hadith').innerText = h.text || h.hadith || JSON.stringify(h);
  }catch(e){ document.getElementById('hadith').innerText = 'تعذر التحميل'; }
}

// دعاء
async function loadDua(){
  try{
    let r = await fetch('https://alfathplatform.vercel.app/api/v1/random/dua');
    let d = await r.json();
    let x = d.data || d;
    document.getElementById('dua').innerText = x.text || x.dua || JSON.stringify(x);
  }catch(e){ document.getElementById('dua').innerText = 'تعذر التحميل'; }
}

// أسماء الله الحسنى
async function loadAsmaa(){
  try{
    let r = await fetch('https://alfathplatform.vercel.app/api/v1/asmaa.json');
    let d = await r.json();
    let list = d.data || d.asmaa || d;
    let html = '';
    if(Array.isArray(list)){
      list.forEach(function(item){
        let name = item.name || item.arabic || item;
        html += '<span style="background:#0f0f1a; color:#FFD700; padding:8px 14px; border-radius:15px; font-size:18px;">' + name + '</span>';
      });
    } else { html = JSON.stringify(list); }
    document.getElementById('asmaa').innerHTML = html;
  }catch(e){ document.getElementById('asmaa').innerText = 'تعذر التحميل'; }
}

loadKursi(); loadPrayer(); loadSurahsList(); loadHadith(); loadDua(); loadAsmaa();
</script>

<br>
<p style="font-size:20px; color:#FFD700; font-weight:bold;">الصلاة عماد الدين، حافظ عليها في أوقاتها 🕌</p>
<p style="font-size:17px;">دمتم بخير وعافية ❤️</p>
<p style="font-size:13px; color:#aaa;">المحتوى الإسلامي من منصة الفتح https://alfathplatform.vercel.app</p>

</body>
</html>
