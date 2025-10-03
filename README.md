<!DOCTYPE html>
<html lang="ar">
<head>
  <meta charset="UTF-8">
  <title>موقع ألعاب</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <h1>🎮 موقع الألعاب</h1>
  <form action="/login" method="POST">
    <input type="text" name="username" placeholder="اسم المستخدم" required><br>
    <input type="password" name="password" placeholder="كلمة المرور" required><br>
    <button type="submit">تسجيل الدخول</button>
  </form>
  <form action="/register" method="POST">
    <input type="text" name="username" placeholder="اسم مستخدم جديد" required><br>
    <input type="password" name="password" placeholder="كلمة مرور جديدة" required><br>
    <button type="submit">إنشاء حساب</button>
  </form>
</body>
</html>
