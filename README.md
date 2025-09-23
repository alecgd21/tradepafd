<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TRADE PAFD - Plataforma de Gestión de Divisas</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        /* RESET Y ESTILOS GENERALES */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background-color: #f5f7fa;
            color: #333;
            line-height: 1.6;
        }
        
        .container {
            width: 90%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 15px;
        }
        
        /* ESTILOS DE AUTENTICACIÓN */
        #auth-container {
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background: linear-gradient(135deg, #1a2a6c, #b21f1f, #fdbb2d);
        }
        
        .auth-box {
            background: white;
            padding: 40px;
            border-radius: 10px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
            width: 100%;
            max-width: 450px;
        }
        
        .auth-header {
            text-align: center;
            margin-bottom: 30px;
        }
        
        .auth-header h1 {
            color: #1a2a6c;
            margin-bottom: 10px;
            font-size: 28px;
        }
        
        .auth-header p {
            color: #666;
            font-size: 16px;
        }
        
        .form-group {
            margin-bottom: 20px;
        }
        
        label {
            display: block;
            margin-bottom: 8px;
            font-weight: 600;
            color: #444;
        }
        
        input, select {
            width: 100%;
            padding: 12px 15px;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-size: 16px;
            transition: border 0.3s;
        }
        
        input:focus, select:focus {
            border-color: #1a2a6c;
            outline: none;
            box-shadow: 0 0 0 2px rgba(26,42,108,0.2);
        }
        
        button {
            padding: 12px;
            background: #1a2a6c;
            color: white;
            border: none;
            border-radius: 5px;
            font-size: 16px;
            font-weight: 600;
            cursor: pointer;
            transition: background 0.3s;
            width: 100%;
        }
        
        button:hover {
            background: #152256;
        }
        
        .auth-toggle {
            text-align: center;
            margin-top: 20px;
        }
        
        .auth-toggle a {
            color: #1a2a6c;
            text-decoration: none;
            font-weight: 600;
        }
        
        .auth-toggle a:hover {
            text-decoration: underline;
        }
        
        .error-message, .success-message {
            text-align: center;
            margin-top: 15px;
            display: none;
            padding: 10px;
            border-radius: 5px;
            border: 1px solid;
        }
        
        .error-message {
            color: #e74c3c;
            background-color: #ffeaea;
            border-color: #e74c3c;
        }
        
        .success-message {
            color: #2ecc71;
            background-color: #e8f7ef;
            border-color: #2ecc71;
        }
        
        /* ESTILOS DE LA APLICACIÓN PRINCIPAL */
        #main-container {
            display: none;
        }
        
        header {
            background: #1a2a6c;
            color: white;
            padding: 20px 0;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            position: sticky;
            top: 0;
            z-index: 100;
        }
        
        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .logo {
            display: flex;
            align-items: center;
        }
        
        .logo h1 {
            font-size: 24px;
            margin-left: 10px;
        }
        
        .logo-icon {
            font-size: 28px;
            background: #fdbb2d;
            color: #1a2a6c;
            width: 40px;
            height: 40px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
        }
        
        nav ul {
            display: flex;
            list-style: none;
        }
        
        nav ul li {
            margin-left: 20px;
        }
        
        nav a {
            color: white;
            text-decoration: none;
            font-weight: 500;
            transition: color 0.3s;
            padding: 5px 10px;
            border-radius: 4px;
        }
        
        nav a:hover {
            color: #fdbb2d;
            background: rgba(255,255,255,0.1);
        }
        
        .user-actions {
            display: flex;
            align-items: center;
        }
        
        .logout-btn {
            background: #e74c3c;
            padding: 8px 15px;
            border-radius: 5px;
            margin-left: 15px;
            width: auto;
        }
        
        .logout-btn:hover {
            background: #c0392b;
        }
        
        .user-info {
            display: flex;
            align-items: center;
            cursor: pointer;
        }
        
        .user-avatar {
            width: 35px;
            height: 35px;
            border-radius: 50%;
            background: #fdbb2d;
            color: #1a2a6c;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            margin-right: 10px;
        }
        
        /* CONTENIDO PRINCIPAL */
        .main-content {
            padding: 40px 0;
        }
        
        .hero {
            background: linear-gradient(135deg, #1a2a6c, #152256);
            color: white;
            padding: 60px 0;
            text-align: center;
            border-radius: 10px;
            margin-bottom: 40px;
        }
        
        .hero h2 {
            font-size: 36px;
            margin-bottom: 20px;
        }
        
        .hero p {
            font-size: 18px;
            max-width: 800px;
            margin: 0 auto 30px;
        }
        
        .cta-button {
            display: inline-block;
            background: #fdbb2d;
            color: #1a2a6c;
            padding: 12px 30px;
            border-radius: 5px;
            text-decoration: none;
            font-weight: 600;
            transition: background 0.3s;
            margin: 5px;
        }
        
        .cta-button:hover {
            background: #f7a90d;
            transform: translateY(-2px);
        }
        
        .features {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
            margin-bottom: 40px;
        }
        
        .feature-card {
            background: white;
            padding: 25px;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.05);
            transition: transform 0.3s;
            text-align: center;
        }
        
        .feature-card:hover {
            transform: translateY(-5px);
        }
        
        .feature-icon {
            font-size: 40px;
            color: #1a2a6c;
            margin-bottom: 15px;
        }
        
        .feature-card h3 {
            margin-bottom: 15px;
            color: #1a2a6c;
        }
        
        .feature-button {
            display: inline-block;
            background: #1a2a6c;
            color: white;
            padding: 8px 15px;
            border-radius: 4px;
            text-decoration: none;
            margin-top: 15px;
            font-size: 14px;
            transition: background 0.3s;
        }
        
        .feature-button:hover {
            background: #152256;
        }
        
        .stats {
            background: white;
            padding: 40px;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.05);
            margin-bottom: 40px;
        }
        
        .stats h2 {
            text-align: center;
            margin-bottom: 30px;
            color: #1a2a6c;
        }
        
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 30px;
        }
        
        .stat-item {
            text-align: center;
        }
        
        .stat-value {
            font-size: 36px;
            font-weight: 700;
            color: #1a2a6c;
            margin-bottom: 5px;
        }
        
        .stat-label {
            color: #666;
            font-size: 16px;
        }
        
        .section {
            background: white;
            padding: 40px;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.05);
            margin-bottom: 40px;
        }
        
        .section h2 {
            color: #1a2a6c;
            margin-bottom: 20px;
            text-align: center;
        }
        
        .resource-links {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 15px;
            margin-top: 30px;
        }
        
        .resource-link {
            display: inline-block;
            background: #1a2a6c;
            color: white;
            padding: 10px 20px;
            border-radius: 5px;
            text-decoration: none;
            transition: background 0.3s;
        }
        
        .resource-link:hover {
            background: #152256;
        }
        
        /* FORMULARIO INTERLEDGER */
        .interledger-form {
            max-width: 600px;
            margin: 0 auto;
            padding: 30px;
            background: #f9f9f9;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.05);
        }
        
        .form-row {
            display: flex;
            gap: 20px;
            margin-bottom: 20px;
        }
        
        .form-group-full {
            flex: 1;
        }
        
        .interledger-result {
            margin-top: 30px;
            padding: 20px;
            background: #e8f4fd;
            border-radius: 8px;
            border-left: 4px solid #1a2a6c;
            display: none;
        }
        
        .interledger-result.success {
            background: #e8f7ef;
            border-left-color: #2ecc71;
        }
        
        .interledger-result.error {
            background: #fde8e8;
            border-left-color: #e74c3c;
        }
        
        .interledger-info {
            margin-top: 30px;
            padding: 20px;
            background: #f0f7ff;
            border-radius: 8px;
            border-left: 4px solid #3498db;
        }
        
        /* PERFIL DE USUARIO */
        .profile-section {
            max-width: 600px;
            margin: 0 auto;
            padding: 30px;
            background: #f9f9f9;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.05);
        }
        
        .profile-header {
            display: flex;
            align-items: center;
            margin-bottom: 30px;
        }
        
        .profile-avatar {
            width: 80px;
            height: 80px;
            border-radius: 50%;
            background: #1a2a6c;
            color: white;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 36px;
            margin-right: 20px;
        }
        
        .profile-info h3 {
            color: #1a2a6c;
            margin-bottom: 5px;
        }
        
        .profile-info p {
            color: #666;
        }
        
        .profile-stats {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            gap: 20px;
            margin-bottom: 30px;
        }
        
        .profile-stat {
            text-align: center;
            padding: 15px;
            background: white;
            border-radius: 8px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.05);
        }
        
        .profile-stat-value {
            font-size: 24px;
            font-weight: 700;
            color: #1a2a6c;
            margin-bottom: 5px;
        }
        
        .profile-stat-label {
            color: #666;
            font-size: 14px;
        }
        
        /* SECCIONES DE MONEDA */
        .currency-section {
            margin-bottom: 30px;
        }
        
        .currency-card {
            background: #f8f9fa;
            border-radius: 10px;
            padding: 20px;
            margin-bottom: 20px;
            box-shadow: 0 3px 10px rgba(0,0,0,0.05);
        }
        
        .currency-card h3 {
            color: #1a2a6c;
            margin-bottom: 15px;
            display: flex;
            align-items: center;
        }
        
        .currency-card h3 i {
            margin-right: 10px;
        }
        
        .currency-info {
            display: flex;
            justify-content: space-between;
            flex-wrap: wrap;
        }
        
        .currency-detail {
            flex: 1;
            min-width: 200px;
            margin-bottom: 15px;
        }
        
        .currency-detail strong {
            display: block;
            color: #555;
            margin-bottom: 5px;
        }
        
        .currency-value {
            font-size: 18px;
            font-weight: 600;
            color: #1a2a6c;
        }
        
        .exchange-table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 20px;
        }
        
        .exchange-table th, .exchange-table td {
            padding: 12px 15px;
            text-align: left;
            border-bottom: 1px solid #e0e0e0;
        }
        
        .exchange-table th {
            background-color: #f1f3f5;
            color: #1a2a6c;
            font-weight: 600;
        }
        
        .exchange-table tr:hover {
            background-color: #f8f9fa;
        }
        
        .currency-flag {
            width: 24px;
            height: 16px;
            margin-right: 10px;
            vertical-align: middle;
            border: 1px solid #ddd;
        }
        
        .currency-code {
            font-weight: 600;
            color: #1a2a6c;
        }
        
        .positive-change {
            color: #2ecc71;
        }
        
        .negative-change {
            color: #e74c3c;
        }
        
        /* FOOTER */
        footer {
            background: #1a2a6c;
            color: white;
            padding: 30px 0;
            text-align: center;
            margin-top: 40px;
        }
        
        .footer-links {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 20px;
            margin: 20px 0;
        }
        
        .footer-link {
            color: #fdbb2d;
            text-decoration: none;
        }
        
        .footer-link:hover {
            text-decoration: underline;
        }
        
        /* RESPONSIVE */
        @media (max-width: 768px) {
            .header-content {
                flex-direction: column;
                text-align: center;
            }
            
            nav ul {
                margin-top: 15px;
                justify-content: center;
                flex-wrap: wrap;
            }
            
            nav ul li {
                margin: 5px 10px;
            }
            
            .user-actions {
                margin-top: 15px;
                flex-direction: column;
            }
            
            .logout-btn {
                margin-left: 0;
                margin-top: 10px;
            }
            
            .hero h2 {
                font-size: 28px;
            }
            
            .hero p {
                font-size: 16px;
            }
            
            .resource-links {
                flex-direction: column;
                align-items: center;
            }
            
            .form-row {
                flex-direction: column;
                gap: 0;
            }
            
            .profile-header {
                flex-direction: column;
                text-align: center;
            }
            
            .profile-avatar {
                margin-right: 0;
                margin-bottom: 15px;
            }
            
            .exchange-table {
                font-size: 14px;
            }
            
            .exchange-table th, .exchange-table td {
                padding: 8px 10px;
            }
        }
    </style>
</head>
<body>
    <!-- CONTENEDOR DE AUTENTICACIÓN -->
    <div id="auth-container">
        <!-- FORMULARIO DE LOGIN -->
        <div class="auth-box" id="login-box">
            <div class="auth-header">
                <h1>TRADE PAFD</h1>
                <p>Plataforma de gestión inteligente de divisas</p>
            </div>
            <form id="loginForm">
                <div class="form-group">
                    <label for="username">Usuario:</label>
                    <input type="text" id="username" name="username" required placeholder="Ingresa tu usuario">
                </div>
                <div class="form-group">
                    <label for="password">Contraseña:</label>
                    <input type="password" id="password" name="password" required placeholder="Ingresa tu contraseña">
                </div>
                <div class="form-group">
                    <label for="country">País:</label>
                    <select id="country" name="country" required>
                        <option value="">Selecciona tu país</option>
                        <option value="US">Estados Unidos</option>
                        <option value="MX">México</option>
                        <option value="ES">España</option>
                        <option value="AR">Argentina</option>
                        <option value="CO">Colombia</option>
                        <option value="PE">Perú</option>
                        <option value="CL">Chile</option>
                        <option value="BR">Brasil</option>
                        <option value="UY">Uruguay</option>
                        <option value="VE">Venezuela</option>
                        <option value="GT">Guatemala</option>
                        <option value="EC">Ecuador</option>
                        <option value="BO">Bolivia</option>
                        <option value="PY">Paraguay</option>
                        <option value="CR">Costa Rica</option>
                        <option value="PA">Panamá</option>
                        <option value="DO">República Dominicana</option>
                        <option value="HN">Honduras</option>
                        <option value="SV">El Salvador</option>
                        <option value="NI">Nicaragua</option>
                        <option value="CU">Cuba</option>
                        <option value="PR">Puerto Rico</option>
                        <option value="FR">Francia</option>
                        <option value="IT">Italia</option>
                        <option value="DE">Alemania</option>
                        <option value="UK">Reino Unido</option>
                        <option value="CA">Canadá</option>
                        <option value="AU">Australia</option>
                        <option value="JP">Japón</option>
                        <option value="CN">China</option>
                        <option value="IN">India</option>
                        <option value="RU">Rusia</option>
                        <option value="ZA">Sudáfrica</option>
                    </select>
                </div>
                <button type="submit">Iniciar Sesión</button>
            </form>
            <div class="auth-toggle">
                <p>¿No tienes una cuenta? <a href="#" id="showRegister">Regístrate aquí</a></p>
            </div>
            <div class="error-message" id="loginErrorMessage">Usuario o contraseña incorrectos.</div>
        </div>
        
        <!-- FORMULARIO DE REGISTRO -->
        <div class="auth-box" id="register-box" style="display:none">
            <div class="auth-header">
                <h1>Crear Cuenta</h1>
                <p>Únete a TRADE PAFD</p>
            </div>
            <form id="registerForm">
                <div class="form-group">
                    <label for="fullname">Nombre completo:</label>
                    <input type="text" id="fullname" name="fullname" required placeholder="Ingresa tu nombre completo">
                </div>
                <div class="form-group">
                    <label for="email">Correo electrónico:</label>
                    <input type="email" id="email" name="email" required placeholder="Ingresa tu correo electrónico">
                </div>
                <div class="form-group">
                    <label for="newUsername">Usuario:</label>
                    <input type="text" id="newUsername" name="newUsername" required placeholder="Elige un nombre de usuario">
                </div>
                <div class="form-group">
                    <label for="newPassword">Contraseña:</label>
                    <input type="password" id="newPassword" name="newPassword" required placeholder="Crea una contraseña segura">
                </div>
                <div class="form-group">
                    <label for="confirmPassword">Confirmar contraseña:</label>
                    <input type="password" id="confirmPassword" name="confirmPassword" required placeholder="Repite tu contraseña">
                </div>
                <div class="form-group">
                    <label for="registerCountry">País:</label>
                    <select id="registerCountry" name="registerCountry" required>
                        <option value="">Selecciona tu país</option>
                        <option value="US">Estados Unidos</option>
                        <option value="MX">México</option>
                        <option value="ES">España</option>
                        <option value="AR">Argentina</option>
                        <option value="CO">Colombia</option>
                        <option value="PE">Perú</option>
                        <option value="CL">Chile</option>
                        <option value="BR">Brasil</option>
                        <option value="UY">Uruguay</option>
                        <option value="VE">Venezuela</option>
                        <option value="GT">Guatemala</option>
                        <option value="EC">Ecuador</option>
                        <option value="BO">Bolivia</option>
                        <option value="PY">Paraguay</option>
                        <option value="CR">Costa Rica</option>
                        <option value="PA">Panamá</option>
                        <option value="DO">República Dominicana</option>
                        <option value="HN">Honduras</option>
                        <option value="SV">El Salvador</option>
                        <option value="NI">Nicaragua</option>
                        <option value="CU">Cuba</option>
                        <option value="PR">Puerto Rico</option>
                        <option value="FR">Francia</option>
                        <option value="IT">Italia</option>
                        <option value="DE">Alemania</option>
                        <option value="UK">Reino Unido</option>
                        <option value="CA">Canadá</option>
                        <option value="AU">Australia</option>
                        <option value="JP">Japón</option>
                        <option value="CN">China</option>
                        <option value="IN">India</option>
                        <option value="RU">Rusia</option>
                        <option value="ZA">Sudáfrica</option>
                    </select>
                </div>
                <button type="submit">Crear Cuenta</button>
            </form>
            <div class="auth-toggle">
                <p>¿Ya tienes una cuenta? <a href="#" id="showLogin">Inicia sesión aquí</a></p>
            </div>
            <div class="error-message" id="registerErrorMessage">Las contraseñas no coinciden o el usuario ya existe.</div>
            <div class="success-message" id="registerSuccessMessage">¡Cuenta creada exitosamente! Ahora puedes iniciar sesión.</div>
        </div>
    </div>
    
    <!-- APLICACIÓN PRINCIPAL -->
    <div id="main-container">
        <!-- HEADER -->
        <header>
            <div class="container">
                <div class="header-content">
                    <div class="logo">
                        <div class="logo-icon">$</div>
                        <h1>TRADE PAFD</h1>
                    </div>
                    <nav>
                        <ul>
                            <li><a href="#inicio">Inicio</a></li>
                            <li><a href="#tasas">Tasas de Cambio</a></li>
                            <li><a href="#moneda-local">Mi Moneda</a></li>
                            <li><a href="#tipos-cambio">Tipos de Cambio</a></li>
                            <li><a href="#interledger">Billetera Interledger</a></li>
                            <li><a href="#coberturas">Coberturas</a></li>
                            <li><a href="#perfil">Mi Perfil</a></li>
                        </ul>
                    </nav>
                    <div class="user-actions">
                        <div class="user-info" id="userProfileBtn">
                            <div class="user-avatar" id="userAvatar">U</div>
                            <span id="userName">Usuario</span>
                        </div>
                        <button class="logout-btn" id="logoutBtn">Cerrar Sesión</button>
                    </div>
                </div>
            </div>
        </header>
        
        <!-- CONTENIDO PRINCIPAL -->
        <div class="main-content container">
            <!-- SECCIÓN INICIO -->
            <section id="inicio" class="hero">
                <h2>Gestión Inteligente de Divisas para Comercio Internacional</h2>
                <p>Optimiza tu flujo de pagos internacionales y reduce pérdidas por variaciones cambiarias con nuestra plataforma avanzada.</p>
                <a href="#tasas" class="cta-button">Ver Tasas en Tiempo Real</a>
                <a href="https://www.xe.com/es/" class="cta-button" target="_blank">Consultar Divisas (XE.com)</a>
                <a href="https://www.oanda.com/currency-converter/es/" class="cta-button" target="_blank">Conversor (OANDA)</a>
            </section>
            
            <!-- SECCIÓN CARACTERÍSTICAS -->
            <section class="features">
                <div class="feature-card">
                    <div class="feature-icon"><i class="fas fa-chart-line"></i></div>
                    <h3>Reducción de Costos Cambiarios</h3>
                    <p>Hasta 3-5% de ahorro en tus operaciones internacionales gracias a nuestras tasas optimizadas.</p>
                    <a href="https://www.investopedia.com/terms/f/foreign-exchange.asp" class="feature-button" target="_blank">Aprende sobre Forex</a>
                </div>
                <div class="feature-card">
                    <div class="feature-icon"><i class="fas fa-robot"></i></div>
                    <h3>Automatización de Pagos</h3>
                    <p>Gestiona tus pagos internacionales de forma eficiente con nuestra plataforma automatizada.</p>
                    <a href="https://wise.com/es" class="feature-button" target="_blank">Transferencias Wise</a>
                </div>
                <div class="feature-card">
                    <div class="feature-icon"><i class="fas fa-shield-alt"></i></div>
                    <h3>Gestión de Riesgos</h3>
                    <p>Protege tu negocio de la volatilidad cambiaria con nuestras herramientas de cobertura automática.</p>
                    <a href="https://www.investopedia.com/terms/h/hedge.asp" class="feature-button" target="_blank">Qué es Hedging</a>
                </div>
            </section>
            
            <!-- SECCIÓN ESTADÍSTICAS -->
            <section class="stats">
                <h2>Impacto Cuantitativo de TRADE PAFD</h2>
                <div class="stats-grid">
                    <div class="stat-item">
                        <div class="stat-value">70%</div>
                        <div class="stat-label">Reducción de errores humanos</div>
                    </div>
                    <div class="stat-item">
                        <div class="stat-value">5%</div>
                        <div class="stat-label">Ahorro en costos cambiarios</div>
                    </div>
                    <div class="stat-item">
                        <div class="stat-value">50%</div>
                        <div class="stat-label">Ahorro en tiempo de gestión</div>
                    </div>
                    <div class="stat-item">
                        <div class="stat-value">99.99%</div>
                        <div class="stat-label">Transacciones seguras</div>
                    </div>
                </div>
            </section>
            
            <!-- SECCIÓN TASAS DE CAMBIO -->
            <section id="tasas" class="section">
                <h2>Tasas de Cambio en Tiempo Real</h2>
                <p>Accede a las mejores tasas de cambio del mercado integradas desde múltiples fuentes financieras.</p>
                <div class="resource-links">
                    <a href="https://www.xe.com/es/currencyconverter/" class="resource-link" target="_blank">XE Currency Converter</a>
                    <a href="https://www.bloomberg.com/markets/currencies" class="resource-link" target="_blank">Bloomberg Forex</a>
                    <a href="https://www.investing.com/currencies/" class="resource-link" target="_blank">Investing.com Forex</a>
                    <a href="https://www.reuters.com/business/currencies" class="resource-link" target="_blank">Reuters Currency News</a>
                </div>
            </section>
            
            <!-- SECCIÓN MONEDA LOCAL -->
            <section id="moneda-local" class="section">
                <h2>Mi Moneda Local</h2>
                <p>Información sobre la moneda de tu país y su relación con las principales divisas internacionales.</p>
                <div id="local-currency-info" class="currency-section">
                    <!-- La información de la moneda local se cargará aquí dinámicamente -->
                </div>
            </section>
            
            <!-- SECCIÓN TIPOS DE CAMBIO -->
            <section id="tipos-cambio" class="section">
                <h2>Tipos de Cambio Internacionales</h2>
                <p>Consulta los tipos de cambio de las principales monedas del mundo.</p>
                <div class="currency-section">
                    <div class="currency-card">
                        <h3><i class="fas fa-globe-americas"></i> Principales Divisas</h3>
                        <div id="major-currencies-table">
                            <!-- La tabla de divisas principales se cargará aquí dinámicamente -->
                        </div>
                    </div>
                    <div class="currency-card">
                        <h3><i class="fas fa-chart-line"></i> Monedas Latinoamericanas</h3>
                        <div id="latin-currencies-table">
                            <!-- La tabla de monedas latinoamericanas se cargará aquí dinámicamente -->
                        </div>
                    </div>
                    <div class="currency-card">
                        <h3><i class="fas fa-euro-sign"></i> Monedas Europeas</h3>
                        <div id="european-currencies-table">
                            <!-- La tabla de monedas europeas se cargará aquí dinámicamente -->
                        </div>
                    </div>
                </div>
            </section>
            
            <!-- SECCIÓN INTERLEDGER -->
            <section id="interledger" class="section">
                <h2>Billetera Interledger</h2>
                <p>Realiza pagos internacionales instantáneos y sin fronteras utilizando la tecnología Interledger.</p>
                <div class="interledger-form">
                    <div class="interledger-logo">
                        <h3>Solicitud de Pago Interledger</h3>
                    </div>
                    <form id="interledgerForm">
                        <div class="form-row">
                            <div class="form-group form-group-full">
                                <label for="amount">Monto:</label>
                                <input type="number" id="amount" name="amount" min="0.01" step="0.01" required placeholder="Ej: 100.00">
                            </div>
                        </div>
                        <div class="form-row">
                            <div class="form-group form-group-full">
                                <label for="currency">Divisa:</label>
                                <select id="currency" name="currency" required>
                                    <option value="USD">Dólar Estadounidense (USD)</option>
                                    <option value="EUR">Euro (EUR)</option>
                                    <option value="GBP">Libra Esterlina (GBP)</option>
                                    <option value="JPY">Yen Japonés (JPY)</option>
                                    <option value="MXN">Peso Mexicano (MXN)</option>
                                </select>
                            </div>
                        </div>
                        <div class="form-row">
                            <div class="form-group form-group-full">
                                <label for="receiverWallet">URL de la Billetera Receptora:</label>
                                <input type="url" id="receiverWallet" name="receiverWallet" required placeholder="https://wallet.interledger-test.dev/..." value="https://wallet.interledger-test.dev/">
                            </div>
                        </div>
                        <div class="form-row">
                            <div class="form-group form-group-full">
                                <label for="description">Descripción del pago:</label>
                                <input type="text" id="description" name="description" required placeholder="Ej: Pago por servicios de consultoría">
                            </div>
                        </div>
                        <button type="submit" style="width:100%">Generar Solicitud de Pago</button>
                    </form>
                    <div id="interledgerResult" class="interledger-result">
                        <h4>Solicitud Generada</h4>
                        <p id="resultMessage"></p>
                        <div id="paymentLinkContainer" style="margin-top:15px"></div>
                    </div>
                </div>
                <div class="interledger-info">
                    <h4>¿Qué es Interledger?</h4>
                    <p>Interledger es un protocolo abierto que permite realizar pagos entre diferentes redes de pago, incluyendo diferentes monedas y sistemas financieros. Con nuestra integración, puedes enviar y recibir pagos internacionales de forma rápida y con tarifas mínimas.</p>
                    <div class="resource-links">
                        <a href="https://interledger.org/" class="resource-link" target="_blank">Sitio Oficial de Interledger</a>
                        <a href="https://wallet.interledger-test.dev/" class="resource-link" target="_blank">Billetera Interledger Test</a>
                        <a href="https://interledger.org/rfcs/0027-interledger-protocol-4/" class="resource-link" target="_blank">Documentación ILPv4</a>
                    </div>
                </div>
            </section>
            
            <!-- SECCIÓN COBERTURAS -->
            <section id="coberturas" class="section">
                <h2>Coberturas de Riesgo Cambiario</h2>
                <p>Protege tu negocio contra la volatilidad de las divisas con instrumentos financieros avanzados.</p>
                <div class="resource-links">
                    <a href="https://www.cmegroup.com/trading/fx/" class="resource-link" target="_blank">CME Group Forex</a>
                    <a href="https://www.icemarkets.com/forex.html" class="resource-link" target="_blank">ICE Forex</a>
                    <a href="https://www.investopedia.com/terms/f/foreign-exchange-market.asp" class="resource-link" target="_blank">Mercado Forex</a>
                    <a href="https://www.bbva.com/es/" class="resource-link" target="_blank">BBVA Divisas</a>
                </div>
            </section>
            
            <!-- SECCIÓN PERFIL -->
            <section id="perfil" class="section">
                <h2>Mi Perfil</h2>
                <div class="profile-section">
                    <div class="profile-header">
                        <div class="profile-avatar" id="profileAvatar">U</div>
                        <div class="profile-info">
                            <h3 id="profileName">Nombre de Usuario</h3>
                            <p id="profileEmail">usuario@ejemplo.com</p>
                            <p>Miembro desde: <span id="memberSince">2024</span></p>
                            <p>País: <span id="profileCountry">No especificado</span></p>
                        </div>
                    </div>
                    <div class="profile-stats">
                        <div class="profile-stat">
                            <div class="profile-stat-value" id="transactionsCount">0</div>
                            <div class="profile-stat-label">Transacciones Realizadas</div>
                        </div>
                        <div class="profile-stat">
                            <div class="profile-stat-value" id="totalAmount">$0.00</div>
                            <div class="profile-stat-label">Total en Transacciones</div>
                        </div>
                        <div class="profile-stat">
                            <div class="profile-stat-value" id="savingsAmount">$0.00</div>
                            <div class="profile-stat-label">Ahorro Estimado</div>
                        </div>
                    </div>
                    <h3>Configuración de Billetera Interledger</h3>
                    <form id="walletConfigForm">
                        <div class="form-group">
                            <label for="defaultWalletUrl">URL de Billetera Predeterminada:</label>
                            <input type="url" id="defaultWalletUrl" name="defaultWalletUrl" placeholder="https://wallet.interledger-test.dev/..." value="https://wallet.interledger-test.dev/">
                        </div>
                        <button type="submit">Guardar Configuración</button>
                    </form>
                    <div class="success-message" id="walletConfigSuccess" style="margin-top:15px">Configuración guardada exitosamente.</div>
                </div>
            </section>
        </div>
        
        <!-- FOOTER -->
        <footer>
            <div class="container">
                <p>TRADE PAFD &copy; 2024 - Plataforma de gestión inteligente de divisas para comercio internacional</p>
                <div class="footer-links">
                    <a href="https://www.fixer.io/" class="footer-link" target="_blank">Fixer.io API</a>
                    <a href="https://openexchangerates.org/" class="footer-link" target="_blank">Open Exchange Rates</a>
                    <a href="https://currencylayer.com/" class="footer-link" target="_blank">CurrencyLayer</a>
                    <a href="https://interledger.org/" class="footer-link" target="_blank">Interledger Protocol</a>
                    <a href="https://www.swift.com/" class="footer-link" target="_blank">SWIFT</a>
                </div>
                <p>Tecnologías: React.js, Node.js, AWS, APIs bancarias, Interledger</p>
            </div>
        </footer>
    </div>

    <script>
        // =============================================
        // SISTEMA DE GESTIÓN DE USUARIOS
        // =============================================
        
        // Obtener usuarios del almacenamiento local o inicializar array vacío
        let users = JSON.parse(localStorage.getItem('tradePafdUsers')) || [];
        let currentUser = null;
        
        // Mapeo de países a monedas
        const countryCurrencyMap = {
            'US': { code: 'USD', name: 'Dólar Estadounidense', symbol: '$', flag: '🇺🇸' },
            'MX': { code: 'MXN', name: 'Peso Mexicano', symbol: '$', flag: '🇲🇽' },
            'ES': { code: 'EUR', name: 'Euro', symbol: '€', flag: '🇪🇸' },
            'AR': { code: 'ARS', name: 'Peso Argentino', symbol: '$', flag: '🇦🇷' },
            'CO': { code: 'COP', name: 'Peso Colombiano', symbol: '$', flag: '🇨🇴' },
            'PE': { code: 'PEN', name: 'Sol Peruano', symbol: 'S/', flag: '🇵🇪' },
            'CL': { code: 'CLP', name: 'Peso Chileno', symbol: '$', flag: '🇨🇱' },
            'BR': { code: 'BRL', name: 'Real Brasileño', symbol: 'R$', flag: '🇧🇷' },
            'UY': { code: 'UYU', name: 'Peso Uruguayo', symbol: '$', flag: '🇺🇾' },
            'VE': { code: 'VES', name: 'Bolívar Soberano', symbol: 'Bs.', flag: '🇻🇪' },
            'GT': { code: 'GTQ', name: 'Quetzal Guatemalteco', symbol: 'Q', flag: '🇬🇹' },
            'EC': { code: 'USD', name: 'Dólar Estadounidense', symbol: '$', flag: '🇪🇨' },
            'BO': { code: 'BOB', name: 'Boliviano', symbol: 'Bs.', flag: '🇧🇴' },
            'PY': { code: 'PYG', name: 'Guaraní Paraguayo', symbol: '₲', flag: '🇵🇾' },
            'CR': { code: 'CRC', name: 'Colón Costarricense', symbol: '₡', flag: '🇨🇷' },
            'PA': { code: 'PAB', name: 'Balboa Panameño', symbol: 'B/.', flag: '🇵🇦' },
            'DO': { code: 'DOP', name: 'Peso Dominicano', symbol: '$', flag: '🇩🇴' },
            'HN': { code: 'HNL', name: 'Lempira Hondureño', symbol: 'L', flag: '🇭🇳' },
            'SV': { code: 'USD', name: 'Dólar Estadounidense', symbol: '$', flag: '🇸🇻' },
            'NI': { code: 'NIO', name: 'Córdoba Nicaragüense', symbol: 'C$', flag: '🇳🇮' },
            'CU': { code: 'CUP', name: 'Peso Cubano', symbol: '$', flag: '🇨🇺' },
            'PR': { code: 'USD', name: 'Dólar Estadounidense', symbol: '$', flag: '🇵🇷' },
            'FR': { code: 'EUR', name: 'Euro', symbol: '€', flag: '🇫🇷' },
            'IT': { code: 'EUR', name: 'Euro', symbol: '€', flag: '🇮🇹' },
            'DE': { code: 'EUR', name: 'Euro', symbol: '€', flag: '🇩🇪' },
            'UK': { code: 'GBP', name: 'Libra Esterlina', symbol: '£', flag: '🇬🇧' },
            'CA': { code: 'CAD', name: 'Dólar Canadiense', symbol: '$', flag: '🇨🇦' },
            'AU': { code: 'AUD', name: 'Dólar Australiano', symbol: '$', flag: '🇦🇺' },
            'JP': { code: 'JPY', name: 'Yen Japonés', symbol: '¥', flag: '🇯🇵' },
            'CN': { code: 'CNY', name: 'Yuan Chino', symbol: '¥', flag: '🇨🇳' },
            'IN': { code: 'INR', name: 'Rupia India', symbol: '₹', flag: '🇮🇳' },
            'RU': { code: 'RUB', name: 'Rublo Ruso', symbol: '₽', flag: '🇷🇺' },
            'ZA': { code: 'ZAR', name: 'Rand Sudafricano', symbol: 'R', flag: '🇿🇦' }
        };
        
        // Datos de ejemplo para tipos de cambio (en una aplicación real, estos vendrían de una API)
        const exchangeRates = {
            'USD': { 'EUR': 0.92, 'GBP': 0.79, 'JPY': 150.25, 'MXN': 17.05, 'CAD': 1.35, 'AUD': 1.52, 'CNY': 7.20, 'CHF': 0.88 },
            'EUR': { 'USD': 1.09, 'GBP': 0.86, 'JPY': 163.50, 'MXN': 18.55, 'CAD': 1.47, 'AUD': 1.65, 'CNY': 7.85, 'CHF': 0.96 },
            'GBP': { 'USD': 1.27, 'EUR': 1.16, 'JPY': 190.00, 'MXN': 21.55, 'CAD': 1.71, 'AUD': 1.92, 'CNY': 9.12, 'CHF': 1.12 },
            'MXN': { 'USD': 0.059, 'EUR': 0.054, 'GBP': 0.046, 'JPY': 8.82, 'CAD': 0.079, 'AUD': 0.089, 'CNY': 0.42, 'ARS': 8.75 },
            'ARS': { 'USD': 0.0012, 'EUR': 0.0011, 'GBP': 0.00094, 'MXN': 0.11, 'BRL': 0.006, 'CLP': 1.05, 'PEN': 0.0045, 'COP': 4.75 },
            'BRL': { 'USD': 0.20, 'EUR': 0.18, 'GBP': 0.16, 'ARS': 166.67, 'MXN': 3.40, 'CLP': 175.50, 'PEN': 0.75, 'COP': 792.50 },
            'CLP': { 'USD': 0.0011, 'EUR': 0.0010, 'GBP': 0.00086, 'ARS': 0.95, 'BRL': 0.0057, 'MXN': 0.019, 'PEN': 0.0043, 'COP': 4.52 },
            'PEN': { 'USD': 0.27, 'EUR': 0.25, 'GBP': 0.21, 'ARS': 222.22, 'BRL': 1.33, 'CLP': 232.56, 'MXN': 4.60, 'COP': 1050.00 },
            'COP': { 'USD': 0.00026, 'EUR': 0.00024, 'GBP': 0.00021, 'ARS': 0.21, 'BRL': 0.0013, 'CLP': 0.22, 'PEN': 0.00095, 'MXN': 0.0044 }
        };
        
        // =============================================
        // ELEMENTOS DEL DOM
        // =============================================
        
        // Contenedores principales
        const authContainer = document.getElementById('auth-container');
        const mainContainer = document.getElementById('main-container');
        
        // Elementos de autenticación
        const loginBox = document.getElementById('login-box');
        const registerBox = document.getElementById('register-box');
        const loginForm = document.getElementById('loginForm');
        const registerForm = document.getElementById('registerForm');
        const showRegister = document.getElementById('showRegister');
        const showLogin = document.getElementById('showLogin');
        const loginErrorMessage = document.getElementById('loginErrorMessage');
        const registerErrorMessage = document.getElementById('registerErrorMessage');
        const registerSuccessMessage = document.getElementById('registerSuccessMessage');
        
        // Elementos de la aplicación principal
        const logoutBtn = document.getElementById('logoutBtn');
        const userProfileBtn = document.getElementById('userProfileBtn');
        const userName = document.getElementById('userName');
        const userAvatar = document.getElementById('userAvatar');
        const profileName = document.getElementById('profileName');
        const profileEmail = document.getElementById('profileEmail');
        const profileAvatar = document.getElementById('profileAvatar');
        const memberSince = document.getElementById('memberSince');
        const profileCountry = document.getElementById('profileCountry');
        const transactionsCount = document.getElementById('transactionsCount');
        const totalAmount = document.getElementById('totalAmount');
        const savingsAmount = document.getElementById('savingsAmount');
        
        // Elementos de Interledger
        const interledgerForm = document.getElementById('interledgerForm');
        const interledgerResult = document.getElementById('interledgerResult');
        const resultMessage = document.getElementById('resultMessage');
        const paymentLinkContainer = document.getElementById('paymentLinkContainer');
        
        // Elementos de configuración
        const walletConfigForm = document.getElementById('walletConfigForm');
        const walletConfigSuccess = document.getElementById('walletConfigSuccess');
        const defaultWalletUrl = document.getElementById('defaultWalletUrl');
        
        // Elementos de moneda
        const localCurrencyInfo = document.getElementById('local-currency-info');
        const majorCurrenciesTable = document.getElementById('major-currencies-table');
        const latinCurrenciesTable = document.getElementById('latin-currencies-table');
        const europeanCurrenciesTable = document.getElementById('european-currencies-table');

        // =============================================
        // EVENT LISTENERS
        // =============================================
        
        // Mostrar/ocultar formularios de autenticación
        showRegister.addEventListener('click', (e) => {
            e.preventDefault();
            loginBox.style.display = 'none';
            registerBox.style.display = 'block';
        });
        
        showLogin.addEventListener('click', (e) => {
            e.preventDefault();
            registerBox.style.display = 'none';
            loginBox.style.display = 'block';
        });

        // Login
        loginForm.addEventListener('submit', (e) => {
            e.preventDefault();
            const username = document.getElementById('username').value;
            const password = document.getElementById('password').value;
            const country = document.getElementById('country').value;
            
            const user = users.find(u => u.username === username && u.password === password);
            if (user) {
                currentUser = user;
                // Actualizar el país si se ha cambiado en el login
                if (country && country !== user.country) {
                    currentUser.country = country;
                    const userIndex = users.findIndex(u => u.username === currentUser.username);
                    if (userIndex !== -1) {
                        users[userIndex] = currentUser;
                        localStorage.setItem('tradePafdUsers', JSON.stringify(users));
                    }
                }
                localStorage.setItem('currentUser', JSON.stringify(currentUser));
                showMainApp();
            } else {
                loginErrorMessage.style.display = 'block';
            }
        });

        // Registro
        registerForm.addEventListener('submit', (e) => {
            e.preventDefault();
            const fullname = document.getElementById('fullname').value;
            const email = document.getElementById('email').value;
            const newUsername = document.getElementById('newUsername').value;
            const newPassword = document.getElementById('newPassword').value;
            const confirmPassword = document.getElementById('confirmPassword').value;
            const country = document.getElementById('registerCountry').value;
            
            if (newPassword !== confirmPassword) {
                registerErrorMessage.style.display = 'block';
                return;
            }
            
            if (users.find(u => u.username === newUsername)) {
                registerErrorMessage.style.display = 'block';
                return;
            }
            
            const newUser = {
                fullname,
                email,
                username: newUsername,
                password: newPassword,
                country: country,
                joinDate: new Date().getFullYear(),
                transactions: 0,
                totalAmount: 0,
                savings: 0,
                defaultWallet: 'https://wallet.interledger-test.dev/'
            };
            
            users.push(newUser);
            localStorage.setItem('tradePafdUsers', JSON.stringify(users));
            
            registerSuccessMessage.style.display = 'block';
            registerErrorMessage.style.display = 'none';
            
            setTimeout(() => {
                registerBox.style.display = 'none';
                loginBox.style.display = 'block';
                registerForm.reset();
                registerSuccessMessage.style.display = 'none';
            }, 2000);
        });

        // Cerrar sesión
        logoutBtn.addEventListener('click', () => {
            currentUser = null;
            localStorage.removeItem('currentUser');
            mainContainer.style.display = 'none';
            authContainer.style.display = 'flex';
            loginBox.style.display = 'block';
            registerBox.style.display = 'none';
            loginForm.reset();
        });

        // Formulario Interledger
        interledgerForm.addEventListener('submit', (e) => {
            e.preventDefault();
            const amount = document.getElementById('amount').value;
            const currency = document.getElementById('currency').value;
            const receiverWallet = document.getElementById('receiverWallet').value;
            const description = document.getElementById('description').value;
            
            // Simular generación de solicitud de pago
            const paymentRequest = {
                amount,
                currency,
                receiver: receiverWallet,
                description,
                timestamp: new Date().toLocaleString(),
                id: Math.random().toString(36).substr(2, 9)
            };
            
            resultMessage.textContent = `Solicitud de pago generada para ${amount} ${currency}. ${description}`;
            interledgerResult.className = 'interledger-result success';
            interledgerResult.style.display = 'block';
            
            // Actualizar estadísticas del usuario
            currentUser.transactions += 1;
            currentUser.totalAmount += parseFloat(amount);
            currentUser.savings += parseFloat(amount) * 0.05; // 5% de ahorro estimado
            
            // Guardar cambios
            const userIndex = users.findIndex(u => u.username === currentUser.username);
            if (userIndex !== -1) {
                users[userIndex] = currentUser;
                localStorage.setItem('tradePafdUsers', JSON.stringify(users));
                localStorage.setItem('currentUser', JSON.stringify(currentUser));
                
                // Actualizar UI
                transactionsCount.textContent = currentUser.transactions;
                totalAmount.textContent = `$${currentUser.totalAmount.toFixed(2)}`;
                savingsAmount.textContent = `$${currentUser.savings.toFixed(2)}`;
            }
            
            // Limpiar formulario
            interledgerForm.reset();
            document.getElementById('receiverWallet').value = currentUser.defaultWallet || 'https://wallet.interledger-test.dev/';
        });

        // Configuración de billetera
        walletConfigForm.addEventListener('submit', (e) => {
            e.preventDefault();
            const walletUrl = defaultWalletUrl.value;
            
            currentUser.defaultWallet = walletUrl;
            
            // Guardar cambios
            const userIndex = users.findIndex(u => u.username === currentUser.username);
            if (userIndex !== -1) {
                users[userIndex] = currentUser;
                localStorage.setItem('tradePafdUsers', JSON.stringify(users));
                localStorage.setItem('currentUser', JSON.stringify(currentUser));
            }
            
            walletConfigSuccess.style.display = 'block';
            setTimeout(() => {
                walletConfigSuccess.style.display = 'none';
            }, 3000);
        });

        // =============================================
        // FUNCIONES DE LA APLICACIÓN
        // =============================================
        
        // Mostrar aplicación principal
        function showMainApp() {
            authContainer.style.display = 'none';
            mainContainer.style.display = 'block';
            
            // Actualizar información del usuario
            userName.textContent = currentUser.fullname;
            userAvatar.textContent = currentUser.fullname.charAt(0).toUpperCase();
            profileName.textContent = currentUser.fullname;
            profileEmail.textContent = currentUser.email;
            profileAvatar.textContent = currentUser.fullname.charAt(0).toUpperCase();
            memberSince.textContent = currentUser.joinDate;
            
            // Obtener nombre del país
            const countrySelect = document.getElementById('country');
            const countryOption = countrySelect.querySelector(`option[value="${currentUser.country}"]`);
            profileCountry.textContent = countryOption ? countryOption.textContent : 'No especificado';
            
            transactionsCount.textContent = currentUser.transactions;
            totalAmount.textContent = `$${currentUser.totalAmount.toFixed(2)}`;
            savingsAmount.textContent = `$${currentUser.savings.toFixed(2)}`;
            defaultWalletUrl.value = currentUser.defaultWallet || 'https://wallet.interledger-test.dev/';
            
            // Actualizar las secciones de moneda
            updateLocalCurrencyInfo();
            updateExchangeRatesTables();
        }

        // Actualizar información de moneda local
        function updateLocalCurrencyInfo() {
            if (!currentUser || !currentUser.country) return;
            
            const currencyInfo = countryCurrencyMap[currentUser.country];
            if (!currencyInfo) return;
            
            const rates = exchangeRates[currencyInfo.code];
            if (!rates) return;
            
            let html = `
                <div class="currency-card">
                    <h3><i class="fas fa-money-bill-wave"></i> ${currencyInfo.flag} ${currencyInfo.name} (${currencyInfo.code})</h3>
                    <div class="currency-info">
                        <div class="currency-detail">
                            <strong>Código ISO:</strong>
                            <div class="currency-value">${currencyInfo.code}</div>
                        </div>
                        <div class="currency-detail">
                            <strong>Símbolo:</strong>
                            <div class="currency-value">${currencyInfo.symbol}</div>
                        </div>
                        <div class="currency-detail">
                            <strong>País:</strong>
                            <div class="currency-value">${document.getElementById('country').options[document.getElementById('country').selectedIndex].text}</div>
                        </div>
                    </div>
                    <h4 style="margin-top: 20px;">Tipos de cambio principales (1 ${currencyInfo.code})</h4>
                    <table class="exchange-table">
                        <thead>
                            <tr>
                                <th>Divisa</th>
                                <th>Tipo de Cambio</th>
                                <th>Variación</th>
                            </tr>
                        </thead>
                        <tbody>
            `;
            
            // Principales divisas para mostrar
            const majorCurrencies = ['USD', 'EUR', 'GBP', 'JPY', 'CAD', 'AUD', 'CHF', 'CNY'];
            
            majorCurrencies.forEach(currency => {
                if (currency !== currencyInfo.code && rates[currency]) {
                    const change = (Math.random() * 0.1 - 0.05).toFixed(4); // Simulación de variación
                    const changeClass = change >= 0 ? 'positive-change' : 'negative-change';
                    const changeSymbol = change >= 0 ? '↑' : '↓';
                    
                    html += `
                        <tr>
                            <td><span class="currency-code">${currency}</span></td>
                            <td>${rates[currency].toFixed(4)}</td>
                            <td class="${changeClass}">${changeSymbol} ${Math.abs(change)}%</td>
                        </tr>
                    `;
                }
            });
            
            html += `
                        </tbody>
                    </table>
                </div>
            `;
            
            localCurrencyInfo.innerHTML = html;
        }

        // Actualizar tablas de tipos de cambio
        function updateExchangeRatesTables() {
            // Tabla de divisas principales
            let majorHtml = `
                <table class="exchange-table">
                    <thead>
                        <tr>
                            <th>Divisa</th>
                            <th>USD</th>
                            <th>EUR</th>
                            <th>GBP</th>
                            <th>JPY</th>
                        </tr>
                    </thead>
                    <tbody>
            `;
            
            const majorCurrencies = ['USD', 'EUR', 'GBP', 'JPY', 'CAD', 'AUD', 'CHF', 'CNY'];
            majorCurrencies.forEach(currency => {
                majorHtml += `
                    <tr>
                        <td>${countryCurrencyMap[getCountryByCurrency(currency)]?.flag || ''} <span class="currency-code">${currency}</span></td>
                        <td>${exchangeRates.USD[currency] ? exchangeRates.USD[currency].toFixed(4) : '1.0000'}</td>
                        <td>${exchangeRates.EUR[currency] ? exchangeRates.EUR[currency].toFixed(4) : '1.0000'}</td>
                        <td>${exchangeRates.GBP[currency] ? exchangeRates.GBP[currency].toFixed(4) : '1.0000'}</td>
                        <td>${exchangeRates.JPY[currency] ? exchangeRates.JPY[currency].toFixed(4) : '1.0000'}</td>
                    </tr>
                `;
            });
            
            majorHtml += `</tbody></table>`;
            majorCurrenciesTable.innerHTML = majorHtml;
            
            // Tabla de monedas latinoamericanas
            let latinHtml = `
                <table class="exchange-table">
                    <thead>
                        <tr>
                            <th>Divisa</th>
                            <th>USD</th>
                            <th>EUR</th>
                            <th>MXN</th>
                            <th>BRL</th>
                        </tr>
                    </thead>
                    <tbody>
            `;
            
            const latinCurrencies = ['MXN', 'BRL', 'ARS', 'CLP', 'PEN', 'COP'];
            latinCurrencies.forEach(currency => {
                latinHtml += `
                    <tr>
                        <td>${countryCurrencyMap[getCountryByCurrency(currency)]?.flag || ''} <span class="currency-code">${currency}</span></td>
                        <td>${exchangeRates.USD[currency] ? exchangeRates.USD[currency].toFixed(4) : 'N/A'}</td>
                        <td>${exchangeRates.EUR[currency] ? exchangeRates.EUR[currency].toFixed(4) : 'N/A'}</td>
                        <td>${exchangeRates.MXN[currency] ? exchangeRates.MXN[currency].toFixed(4) : '1.0000'}</td>
                        <td>${exchangeRates.BRL[currency] ? exchangeRates.BRL[currency].toFixed(4) : 'N/A'}</td>
                    </tr>
                `;
            });
            
            latinHtml += `</tbody></table>`;
            latinCurrenciesTable.innerHTML = latinHtml;
            
            // Tabla de monedas europeas
            let europeanHtml = `
                <table class="exchange-table">
                    <thead>
                        <tr>
                            <th>Divisa</th>
                            <th>USD</th>
                            <th>EUR</th>
                            <th>GBP</th>
                            <th>CHF</th>
                        </tr>
                    </thead>
                    <tbody>
            `;
            
            const europeanCurrencies = ['EUR', 'GBP', 'CHF', 'SEK', 'NOK', 'DKK', 'PLN', 'CZK'];
            europeanCurrencies.forEach(currency => {
                europeanHtml += `
                    <tr>
                        <td>${countryCurrencyMap[getCountryByCurrency(currency)]?.flag || ''} <span class="currency-code">${currency}</span></td>
                        <td>${exchangeRates.USD[currency] ? exchangeRates.USD[currency].toFixed(4) : 'N/A'}</td>
                        <td>${exchangeRates.EUR[currency] ? exchangeRates.EUR[currency].toFixed(4) : '1.0000'}</td>
                        <td>${exchangeRates.GBP[currency] ? exchangeRates.GBP[currency].toFixed(4) : 'N/A'}</td>
                        <td>${exchangeRates.CHF[currency] ? exchangeRates.CHF[currency].toFixed(4) : 'N/A'}</td>
                    </tr>
                `;
            });
            
            europeanHtml += `</tbody></table>`;
            europeanCurrenciesTable.innerHTML = europeanHtml;
        }

        // Función auxiliar para obtener país por código de moneda
        function getCountryByCurrency(currencyCode) {
            for (const country in countryCurrencyMap) {
                if (countryCurrencyMap[country].code === currencyCode) {
                    return country;
                }
            }
            return null;
        }

        // =============================================
        // INICIALIZACIÓN DE LA APLICACIÓN
        // =============================================
        
        // Verificar si hay un usuario logueado al cargar la página
        window.addEventListener('DOMContentLoaded', () => {
            const savedUser = localStorage.getItem('currentUser');
            if (savedUser) {
                currentUser = JSON.parse(savedUser);
                // Establecer el país en el selector de login
                if (currentUser.country) {
                    document.getElementById('country').value = currentUser.country;
                }
                showMainApp();
            }
        });
    </script>
</body>
</html>               
