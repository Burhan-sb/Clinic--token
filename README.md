<!DOCTYPE html>
<html lang="ur" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>مدنی کلینک</title>
<style>
body{font-family:'Noto Nastaliq Urdu',Tahoma,sans-serif;background:#f2f5f3;margin:0;padding:12px}
.box{max-width:380px;margin:0 auto}
.head{background:#1b7a4b;color:#fff;padding:16px;border-radius:12px;text-align:center;margin-bottom:12px}
.form{background:#fff;padding:16px;border-radius:12px}
label{display:block;font-size:14px;margin:10px 0 4px}
input,textarea{width:100%;box-sizing:border-box;padding:10px;border:1px solid #ccc;border-radius:8px;font-size:16px}
button,a.wa{display:block;width:100%;box-sizing:border-box;margin-top:14px;padding:12px;border:0;border-radius:8px;background:#1b7a4b;color:#fff;font-size:16px;text-align:center;text-decoration:none}
.tok{background:#e3f3ea;border-radius:12px;padding:16px;margin-top:12px;text-align:center;display:none}
.tok b{font-size:36px;color:#1b7a4b}
.err{color:#c00;font-size:14px;margin-top:8px}
</style>
</head>
<body>
<div class="box">
  <div class="head">
    <div style="font-size:22px">مدنی کلینک</div>
    <div>ڈاکٹر عبدالرحمان</div>
  </div>
  <form class="form" id="f">
    <label>مریض کا نام</label>
    <input id="name" required>
    <label>فون نمبر</label>
    <input id="phone" type="tel" required>
    <label>تاریخ</label>
    <input id="date" type="date" required>
    <label>مسئلہ</label>
    <textarea id="issue" rows="3"></textarea>
    <button type="submit">ٹوکن حاصل کریں</button>
    <div class="err" id="err"></div>
  </form>
  <div class="tok" id="tok">
    <div>آپ کا ٹوکن نمبر</div>
    <b id="num"></b>
    <div id="info"></div>
    <a class="wa" id="wa" target="_blank">ڈاکٹر کو واٹس ایپ پر بھیجیں</a>
  </div>
</div>
<script>
var DOCTOR = '923001234567';
var d = document.getElementById('date');
d.value = new Date().toISOString().slice(0, 10);

document.getElementById('f').addEventListener('submit', function (e) {
  e.preventDefault();
  try {
    var name = document.getElementById('name').value.trim();
    var phone = document.getElementById('phone').value.trim();
    var date = d.value;
    var issue = document.getElementById('issue').value.trim();
    var key = 'madani_tokens_' + date;
    var n = (parseInt(localStorage.getItem(key)) || 0) + 1;
    localStorage.setItem(key, n);

    var msg = 'مدنی کلینک - نیا ٹوکن\n' 'ٹوکن نمبر: ' + n + '\n' 'نام: ' + name + '\n' 'فون: ' + phone + '\n' 'تاریخ: ' + date + '\n' 'مسئلہ: ' + issue;

    document.getElementById('num').textContent = '#' + n;
    document.getElementById('info').textContent = name + ' - ' + date;
    document.getElementById('wa').href =
      'https://wa.me/' + DOCTOR + '?text=' + encodeURIComponent(msg);
    document.getElementById('tok').style.display = 'block';
    document.getElementById('err').textContent = '';
  } catch (x) {
    document.getElementById('err').textContent = 'خرابی: ' + x.message;
  }
});
</script>
</body>
</html>
