<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Trang Đăng Nhập Của Bạn</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            margin: 0;
        }
        .login-container {
            background: white;
            padding: 2rem;
            border-radius: 10px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.2);
            width: 350px;
            text-align: center;
        }
        h2 { color: #333; margin-bottom: 1.5rem; }
        input {
            width: 100%;
            padding: 12px;
            margin: 10px 0;
            border: 1px solid #ddd;
            border-radius: 5px;
            box-sizing: border-box;
        }
        button {
            width: 100%;
            padding: 12px;
            background-color: #764ba2;
            color: white;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-size: 16px;
            transition: 0.3s;
        }
        button:hover { background-color: #5a3782; }
        #message { margin-top: 15px; font-size: 14px; }
    </style>
</head>
<body>

<div class="login-container">
    <h2>Đăng Nhập</h2>
    <input type="text" id="username" placeholder="Tên đăng nhập (TK)">
    <input type="password" id="password" placeholder="Mật khẩu (MK)">
    <button onclick="checkLogin()">Vào hệ thống</button>
    <p id="message"></p>
</div>

<script>
    // Thông tin tài khoản bạn yêu cầu
    const validUser = "admin";
    const validPass = "123456";

    function checkLogin() {
        const user = document.getElementById('username').value;
        const pass = document.getElementById('password').value;
        const msg = document.getElementById('message');

        if (user === validUser && pass === validPass) {
            msg.style.color = "green";
            msg.innerHTML = "✅ Đăng nhập thành công! Đang chuyển hướng...";
            // Bạn có thể thêm link chuyển hướng ở đây
            // window.location.href = "https://google.com";
        } else {
            msg.style.color = "red";
            msg.innerHTML = "❌ Sai tài khoản hoặc mật khẩu!";
        }
    }
</script>

</body>
</html>
