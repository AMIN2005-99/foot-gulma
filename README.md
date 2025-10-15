<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>تسجيل - مسابقة كرة القدم</title>
  <style>
    :root{
      --brand:#0b72a8;
      --accent:#10b981;
    }
    body{
      font-family: "Cairo", sans-serif;
      background: linear-gradient(135deg,#0b72a8 0%, #6dd5ed 100%);
      margin:0;
      min-height:100vh;
      display:flex;
      align-items:center;
      justify-content:center;
      padding:24px;
      color:#fff;
    }
    .card{
      width:100%;
      max-width:520px;
      background:rgba(255,255,255,0.95);
      color:#0b2b3a;
      border-radius:12px;
      padding:20px;
      box-shadow:0 10px 30px rgba(0,0,0,0.15);
    }
    h1{ margin:0 0 6px; font-size:1.4rem; text-align:center; color:var(--brand) }
    p.lead{ margin:0 0 18px; color:#375a6a; text-align:center }

    label{ display:block; margin-top:10px; font-weight:600 }
    input[type="text"], input[type="tel"]{
      width:100%;
      padding:12px;
      margin-top:6px;
      border-radius:8px;
      border:1px solid #d6e7ee;
      font-size:1rem;
      outline:none;
      box-sizing:border-box;
    }

    .row{ display:flex; gap:10px; }
    .row .flex{ flex:1; }

    button{
      width:100%;
      padding:12px;
      margin-top:16px;
      border-radius:10px;
      border:none;
      background:linear-gradient(90deg,var(--brand),#17657a);
      color:white;
      font-weight:700;
      cursor:pointer;
      font-size:1rem;
    }
    button[disabled]{ opacity:0.7; cursor:not-allowed }

    .msg{
      margin-top:12px;
      padding:10px;
      border-radius:8px;
      display:none;
      font-weight:700;
      text-align:center;
    }
    .msg.success{ background:var(--accent); color:#013220 }
    .msg.error{ background:#ef4444; color:white }

    .small{ font-size:0.9rem; color:#376274; margin-top:8px; text-align:center }

    @media (max-width:520px){
      .row{ flex-direction:column }
    }
  </style>
</head>
<body>
  <div class="card" role="main">
    <h1>تسجيل مسابقة كرة القدم</h1>
    <p class="lead">توات — قالمة ⚽ — أدخل بياناتك للمشاركة</p>

    <!-- استبدل action برابط Formspree الخاص بك -->
    <form id="regForm" action="https://formspree.io/f/mvgwdaea" method="POST" autocomplete="off">
      <label for="first">الاسم</label>
      <input id="first" name="first" type="text" placeholder="أدخل الاسم" required>

      <label for="last">اللقب</label>
      <input id="last" name="last" type="text" placeholder="أدخل اللقب" required>

      <label for="phone">رقم الهاتف</label>
      <input id="phone" name="phone" type="tel" placeholder="مثال: 0555123456 أو +21355123456" required>

      <button id="submitBtn" type="submit">✅ إرسال التسجيل</button>

      <div id="message" class="msg"></div>
      <div class="small">لن نشارك أرقام الهواتف مع أي طرف ثالث — فقط للاستخدام الإداري.</div>
    </form>
  </div>

  <script>
    // تكوين
    const FORM_ENDPOINT = document.getElementById('regForm').action; // استبدل في HTML أو هنا مباشرة
    const form = document.getElementById('regForm');
    const btn = document.getElementById('submitBtn');
    const msg = document.getElementById('message');

    // تحقق بسيط للاسم (حروف ومسافات) — يسمح بالحروف العربية واللاتينية والمسافات
    function validName(s){
      return /^[\p{L}\s'.-]{2,60}$/u.test(s);
    }

    // تحقق بسيط من شكل الهاتف (أرقام، قد تبدأ +)
    function validPhone(p){
      return /^[+\d][\d\s\-]{6,20}$/.test(p);
    }

    // منع التسجيل بنفس الرقم من نفس المتصفح (اختياري)
    function isPhoneRegisteredLocally(phone){
      const arr = JSON.parse(localStorage.getItem('registeredPhones') || '[]');
      return arr.includes(phone);
    }
    function markPhoneRegisteredLocally(phone){
      const arr = JSON.parse(localStorage.getItem('registeredPhones') || '[]');
      arr.push(phone);
      localStorage.setItem('registeredPhones', JSON.stringify(arr));
    }

    // عرض رسالة
    function showMessage(text, type='success'){
      msg.textContent = text;
      msg.className = 'msg ' + (type==='success' ? 'success' : 'error');
      msg.style.display = 'block';
      if(type === 'success'){
        setTimeout(()=> msg.style.display = 'none', 4500);
      }
    }

    // إرسال باستخدام fetch (Formspree يقبل Accept: application/json)
    form.addEventListener('submit', async (e) => {
      e.preventDefault();

      const first = document.getElementById('first').value.trim();
      const last = document.getElementById('last').value.trim();
      const phone = document.getElementById('phone').value.trim();

      // تحقق الحقول
      if(!validName(first) || !validName(last)){
        showMessage('الرجاء إدخال اسم ولقب صالحين (حروف ومسافات).', 'error');
        return;
      }
      if(!validPhone(phone)){
        showMessage('الرجاء إدخال رقم هاتف صالح.', 'error');
        return;
      }

      // تحقق محلي من التكرار (اختياري)
      if(isPhoneRegisteredLocally(phone)){
        showMessage('لقد سجّلت هذا الرقم من قبل على هذا الجهاز.', 'error');
        return;
      }

      // تبديل الزر لحالة تحميل
      const origText = btn.textContent;
      btn.textContent = '⏳ جاري الإرسال...';
      btn.disabled = true;

      try {
        // إرسال POST إلى Formspree
        const response = await fetch(FORM_ENDPOINT, {
          method: 'POST',
          headers: {
            'Accept': 'application/json',
            'Content-Type': 'application/json'
          },
          body: JSON.stringify({
            first,
            last,
            phone
          })
        });

        if(response.ok){
          // نجاح
          showMessage('✅ تم إرسال تسجيلك بنجاح. سنتواصل معك إذا لزم الأمر.', 'success');

          // علم محليًا أن هذا الرقم قد سجّل
          markPhoneRegisteredLocally(phone);

          // إعادة تعيين النموذج
          form.reset();
        } else {
          const data = await response.json().catch(()=>({}));
          const errorMsg = data.error || 'فشل الإرسال — حاول لاحقًا.';
          showMessage(errorMsg, 'error');
        }
      } catch (err) {
        console.error(err);
        showMessage('خطأ في الشبكة — تحقق من اتصالك وحاول مرة أخرى.', 'error');
      } finally {
        btn.textContent = origText;
        btn.disabled = false;
      }
    });
  </script>
</body>
</html>
