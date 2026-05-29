<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>TokuSato · La esencia del Tokusatsu Japonés</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background: linear-gradient(145deg, #0a0f1f 0%, #141a2c 100%);
            font-family: 'Segoe UI', 'Poppins', 'Arial', system-ui, -apple-system, 'Helvetica Neue', sans-serif;
            padding: 2rem 1rem;
            color: #f0f3fa;
        }
        .tokusatsu-container {
            max-width: 1200px;
            margin: 0 auto;
            background: rgba(8, 12, 25, 0.65);
            backdrop-filter: blur(2px);
            border-radius: 3rem;
            padding: 2rem 2rem 3rem;
            box-shadow: 0 25px 45px rgba(0, 0, 0, 0.5), inset 0 1px 2px rgba(255, 255, 255, 0.08);
            border: 1px solid rgba(255, 215, 0, 0.2);
            transition: all 0.3s;
        }
        .hero-title {
            text-align: center;
            font-size: clamp(2.2rem, 7vw, 4.8rem);
            font-weight: 800;
            letter-spacing: 4px;
            text-transform: uppercase;
            background: linear-gradient(135deg, #FFD966, #FF5E00, #E60012, #FFD966);
            background-size: 300% auto;
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            animation: shineTokusatsu 5s linear infinite;
            margin-bottom: 0.75rem;
            text-shadow: 0 0 8px rgba(255, 80, 40, 0.4);
            font-family: 'Impact', 'Arial Black', sans-serif;
        }

        @keyframes shineTokusatsu {
            0% { background-position: 0% center; }
            100% { background-position: 200% center; }
        }

        .hero-sub {
            text-align: center;
            font-size: 1.1rem;
            font-weight: 500;
            color: #FFE8C5;
            background: rgba(0, 0, 0, 0.6);
            display: inline-block;
            width: auto;
            margin: 0 auto 2rem;
            padding: 0.4rem 1.8rem;
            border-radius: 60px;
            backdrop-filter: blur(4px);
            letter-spacing: 1px;
            border-left: 4px solid #ff4d4d;
            border-right: 4px solid #ffaa33;
        }
        .section {
            margin-bottom: 2.8rem;
            border-radius: 1.8rem;
            overflow: hidden;
            transition: transform 0.2s ease, box-shadow 0.2s;
            background: rgba(15, 20, 35, 0.75);
            backdrop-filter: blur(4px);
            border: 1px solid rgba(255, 100, 50, 0.5);
            box-shadow: 0 15px 25px -12px rgba(0, 0, 0, 0.4);
        }

        .section:hover {
            transform: translateY(-6px);
            box-shadow: 0 22px 30px -12px black;
            border-color: #ff9900;
        }

        .section-header {
            background: linear-gradient(95deg, #c9202a, #9b1d2c, #2b0f1f);
            padding: 0.9rem 1.8rem;
            border-bottom: 3px solid #FFD966;
            position: relative;
        }

        .section-header h2 {
            font-size: 1.9rem;
            font-weight: 800;
            letter-spacing: 1px;
            text-transform: uppercase;
            margin: 0;
            display: inline-block;
            background: linear-gradient(120deg, #FFF2CC, #FFB347);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            text-shadow: 0 2px 3px rgba(0,0,0,0.3);
        }

        .section-header::after {
            content: "⚡";
            position: absolute;
            right: 20px;
            top: 12px;
            font-size: 1.8rem;
            opacity: 0.8;
            filter: drop-shadow(0 0 4px gold);
        }

        .section-content {
            padding: 1.7rem 2rem;
            font-size: 1.1rem;
            line-height: 1.5;
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            align-items: center;
            gap: 1.8rem;
        }

        .text-block {
            flex: 2;
            min-width: 220px;
        }

        .text-block p {
            margin-bottom: 0.8rem;
            color: #f0eef7;
            font-weight: 500;
            text-shadow: 0 1px 1px black;
        }

        .img-block {
            flex: 1;
            display: flex;
            justify-content: center;
            transition: all 0.2s;
        }

        .img-block img {
            max-width: 100%;
            height: auto;
            border-radius: 28px;
            box-shadow: 0 12px 28px rgba(0,0,0,0.6), 0 0 0 2px rgba(255, 200, 100, 0.3);
            transition: transform 0.25s ease, filter 0.2s;
            background: #00000033;
        }

        .img-block img:hover {
            transform: scale(1.02) rotate(1deg);
            filter: brightness(1.08) drop-shadow(0 0 8px #ff9900);
        }

        /* Galería de héroes: estilo lucha / sentai */
        .gallery-heroes {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 2rem;
            margin-top: 1rem;
            margin-bottom: 0.5rem;
        }

        .hero-card {
            background: rgba(0, 0, 0, 0.55);
            backdrop-filter: blur(8px);
            border-radius: 2rem;
            padding: 1rem 1rem 0.8rem;
            width: 180px;
            text-align: center;
            transition: all 0.25s;
            border: 1px solid rgba(255, 170, 0, 0.6);
            box-shadow: 0 12px 18px -8px black;
        }

        .hero-card:hover {
            transform: scale(1.05);
            border-color: #ff6600;
            background: rgba(0, 0, 0, 0.75);
            box-shadow: 0 0 15px #ffaa33;
        }

        .hero-card img {
            width: 100%;
            max-height: 150px;
            object-fit: contain;
            border-radius: 20px;
            background: #05070e;
            padding: 0.2rem;
        }

        .hero-card span {
            display: block;
            margin-top: 12px;
            font-weight: bold;
            font-size: 1.2rem;
            background: linear-gradient(135deg, #ffc285, #ff4d4d);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            letter-spacing: 1px;
        }

        .hero-card small {
            font-size: 0.7rem;
            color: #ffdd99;
        }

        .special-quote {
            background: radial-gradient(circle at 10% 20%, #1e1b2e, #04020f);
            border-left: 8px solid #f0b429;
            padding: 1.2rem 2rem;
            border-radius: 60px 20px 60px 20px;
            font-size: 1rem;
            text-align: center;
            margin-top: 2rem;
            font-style: italic;
            font-weight: bold;
            color: #FFE4B5;
            box-shadow: inset 0 0 8px #ff993322, 0 8px 20px black;
        }
        .tokusatsu-footer {
            margin-top: 3rem;
            text-align: center;
            font-size: 0.85rem;
            color: #aaadcc;
            border-top: 1px dashed #ffaa4455;
            padding-top: 1.5rem;
            letter-spacing: 1px;
        }

        /* ========== NUEVA SECCIÓN DE CONTACTO ========== */
        .contact-section {
            margin-top: 2rem;
            margin-bottom: 1rem;
        }
        .contact-form {
            display: flex;
            flex-direction: column;
            gap: 1.2rem;
            width: 100%;
            max-width: 700px;
            margin: 0 auto;
        }
        .form-group {
            display: flex;
            flex-direction: column;
            text-align: left;
            gap: 0.5rem;
        }
        .form-group label {
            font-weight: bold;
            font-size: 0.95rem;
            letter-spacing: 1px;
            color: #FFE0A3;
            display: flex;
            align-items: center;
            gap: 8px;
        }
        .form-group label i {
            font-style: normal;
            font-size: 1.2rem;
        }
        .form-group input, 
        .form-group textarea {
            background: rgba(0, 0, 0, 0.65);
            border: 1px solid #ffaa55;
            border-radius: 2rem;
            padding: 0.8rem 1.2rem;
            font-size: 1rem;
            color: #fff3e0;
            font-family: inherit;
            transition: all 0.2s;
            outline: none;
            resize: vertical;
        }
        .form-group input:focus,
        .form-group textarea:focus {
            border-color: #ff6600;
            box-shadow: 0 0 12px rgba(255, 102, 0, 0.5);
            background: rgba(0, 0, 0, 0.85);
        }
        .form-group input::placeholder,
        .form-group textarea::placeholder {
            color: #c0b9aa;
            font-weight: 400;
        }
        .submit-btn {
            background: linear-gradient(95deg, #e62e2e, #b81b1b);
            border: none;
            padding: 0.9rem 1.8rem;
            font-size: 1.2rem;
            font-weight: bold;
            text-transform: uppercase;
            letter-spacing: 2px;
            color: #FFF2CC;
            border-radius: 3rem;
            cursor: pointer;
            transition: all 0.2s;
            margin-top: 0.5rem;
            box-shadow: 0 5px 12px rgba(0,0,0,0.4);
            font-family: inherit;
        }
        .submit-btn:hover {
            background: linear-gradient(95deg, #ff4545, #d62828);
            transform: scale(1.02);
            box-shadow: 0 0 15px #ff884d;
            color: white;
        }
        .form-message {
            margin-top: 1rem;
            padding: 0.8rem;
            border-radius: 2rem;
            text-align: center;
            font-weight: bold;
            background: rgba(0,0,0,0.6);
            backdrop-filter: blur(8px);
            display: none;
        }
        .form-message.success {
            background: #0f3b2ccc;
            border-left: 5px solid #6aff9e;
            color: #c6ffc9;
            display: block;
        }
        .form-message.error {
            background: #6a1a1acc;
            border-left: 5px solid #ff7b72;
            color: #ffcfcf;
            display: block;
        }
        .info-contacto {
            text-align: center;
            margin-bottom: 1.2rem;
            font-size: 0.9rem;
            color: #ffd966;
            background: rgba(0,0,0,0.4);
            border-radius: 3rem;
            padding: 0.5rem 1rem;
            width: fit-content;
            margin-left: auto;
            margin-right: auto;
        }
        .btn-effect {
            display: inline-block;
            background: #e62e2e;
            padding: 4px 14px;
            border-radius: 30px;
            font-size: 0.7rem;
            font-weight: bold;
            color: #fff0bb;
        }

        @media (max-width: 700px) {
            .tokusatsu-container {
                padding: 1rem;
            }
            .section-content {
                flex-direction: column;
                text-align: center;
            }
            .section-header h2 {
                font-size: 1.4rem;
            }
            .hero-card {
                width: 140px;
            }
            .contact-form {
                width: 100%;
            }
        }
        .sparkle-bg {
            position: relative;
        }
        .sparkle-bg::before {
            content: "🔥";
            font-size: 60px;
            position: absolute;
            opacity: 0.05;
            pointer-events: none;
            bottom: 10px;
            left: 20px;
        }
    </style>
</head>
<body>

<div class="tokusatsu-container sparkle-bg">
    <!-- Título principal con estilo heroico -->
    <div class="hero-title">⚡ TOKU SATO ⚡</div>
    <div style="text-align: center;">
        <div class="hero-sub">▸ EL ARTE DE LOS HÉROES CON TRAJE Y EXPLOSIONES PRÁCTICAS ◂</div>
    </div>
    <div class="section">
        <div class="section-header">
            <h2>🐉 EL ORIGEN · GODZILLA</h2>
        </div>
        <div class="section-content">
            <div class="text-block">
                <p>✨ <strong>El género Tokusatsu</strong> (特效撮影, "efectos especiales") nació con la leyenda <strong>Godzilla</strong> en 1954, dirigida por Ishirō Honda. Popularizó el uso de <strong>efectos prácticos</strong> descomunales: actores en trajes de goma (suits), maquetas detalladas, explosiones en miniatura y stop motion pionero.</p>
                <p>🔥 La franquicia de Godzilla no solo definió el <strong>kaiju eiga</strong>, sino que inspiró décadas de artesanía visual donde cada chispa y rugido eran reales, sin CGI. ¡La esencia del tokusatsu es la pasión palpable!</p>
                <div class="btn-effect">#EfectosPrácticos</div>
            </div>
            <div class="img-block">
                <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRxiE8P603UW-3JysBqZ3AJBwMIBx-SRpi0Sw&s" alt="Godzilla clásico tokusatsu">
            </div>
        </div>
    </div>
    <div class="section">
        <div class="section-header">
            <h2>⚡ TRINIDAD HEROICA ⚡</h2>
        </div>
        <div class="section-content" style="flex-direction: column;">
            <div class="text-block" style="text-align: center; width: 100%;">
                <p>🌟 El género evolucionó y floreció en la televisión japonesa con tres pilares eternos: <strong>ULTRAMAN</strong> (gigante de luz), <strong>SUPER SENTAI</strong> (equipos de colores y mechas) y <strong>KAMEN RIDER</strong> (héroes insectoides/motociclistas). Cada serie conserva el alma del tokusatsu: efectos especiales artesanales, valores de amistad y coreografías explosivas.</p>
                <p>🎬 Desde los años 70 hasta hoy, estas franquicias definen la cultura pop japonesa e inspiraron a <strong>Power Rangers</strong> en occidente. ¡La pasión por las máscaras, transformaciones y justicia!</p>
            </div>
            <div class="gallery-heroes">
                <div class="hero-card">
                    <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS_GAhiR3POFfNCxxZS9lUHKEKMUg6cTWUgyQ&s" alt="Ultraman clásico">
                    <span>ULTRAMAN</span>
                    <small>🛸 1966 ~ Especie de Nebula M78</small>
                </div>
                <div class="hero-card">
                    <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcR_-mSz_6NTEFuaJxE-JWpv8elXeJsdr6SyIg&s" alt="Super Sentai">
                    <span>SUPER SENTAI</span>
                    <small>⚡ 1975 ~ 46+ equipos</small>
                </div>
                <div class="hero-card">
                    <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6QechydO850KaNMf5W_pk4xLtLRiAmwqLYw&s" alt="Kamen Rider">
                    <span>KAMEN RIDER</span>
                    <small>🏍️ 1971 ~ insecto cíborg</small>
                </div>
            </div>
        </div>
    </div>
    <div class="section">
        <div class="section-header">
            <h2>🎬 IMPACTO Y LEGADO</h2>
        </div>
        <div class="section-content">
            <div class="text-block">
                <p>📺 <strong>TokuSato</strong> no es solo un género; es una estética de valentía. Desde las explosiones de <strong>Godzilla (1954)</strong> hasta la saga Reiwa de Kamen Rider, el tokusatsu representa la tradición artesanal frente a lo digital. El término "TokuSato" celebra el <strong>Sato</strong> (sabiduría/estilo) del entretenimiento japonés con héroe en cada esquina.</p>
                <p>💥 Películas como <em>Shin Godzilla</em> (2016) y series como <em>Ultraman Z</em> demuestran que la esencia práctica sigue viva, combinando técnicas modernas y clásicas. ¡Larga vida a los trajes de goma, microexplosiones y transformaciones!</p>
            </div>
            <div class="img-block">
                <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQxebCLpIlx-cAm-Wte8G5QYnqLLiPEYMOTiA&s" alt="Acción tokusatsu explosión práctica">
            </div>
        </div>
    </div>
    
    <!-- ========== NUEVA SECCIÓN DE CONTACTO (PHP + MySQL) ========== -->
    <div class="section contact-section">
        <div class="section-header">
            <h2>📨 CONEXIÓN HEROICA</h2>
        </div>
        <div class="section-content" style="flex-direction: column;">
            <div class="info-contacto">
                ✨ ¿Te apasiona el tokusatsu? Déjanos un mensaje y forma parte de nuestra comunidad. ✨
            </div>
            <!-- Formulario que enviará datos a "guardar_contacto.php" (archivo aparte) -->
            <form class="contact-form" id="tokusatsuContactForm" method="POST" action="guardar_contacto.php">
                <div class="form-group">
                    <label><i>👤</i> Nombre o alias</label>
                    <input type="text" name="nombre" placeholder="Ej: UltramanFan, GodzillaRider" required>
                </div>
                <div class="form-group">
                    <label><i>📧</i> Correo electrónico</label>
                    <input type="email" name="email" placeholder="tu@ejemplo.com" required>
                </div>
                <div class="form-group">
                    <label><i>💬</i> Mensaje (serie favorita, sugerencia, etc.)</label>
                    <textarea name="mensaje" rows="4" placeholder="Cuéntanos tu experiencia con el tokusatsu, qué serie te inspira o cualquier consulta..." required></textarea>
                </div>
                <button type="submit" class="submit-btn">⚡ ENVIAR HENSHIN ⚡</button>
                <div id="formResponseMessage" class="form-message"></div>
            </form>
            <p style="font-size: 0.75rem; text-align: center; margin-top: 1rem; opacity: 0.8;">
                🔥 Tus datos se guardarán en nuestra base de datos MySQL para que podamos contactarte y compartir más contenido tokusatsu. Nunca compartiremos tu información.
            </p>
        </div>
    </div>

    <div class="special-quote">
        💢 "El tokusatsu nos enseña que con efectos hechos a mano, corazones valientes y un grito de transformación, ¡podemos vencer a cualquier kaiju!" 💢
        <div style="margin-top: 8px; font-size: 0.8rem;">— Espíritu Henshin —</div>
    </div>
    <div class="tokusatsu-footer">
        🎌 <strong>¿Qué es el TokuSato?</strong> · Un homenaje al género de efectos especiales japoneses · Godzilla · Ultraman · Super Sentai · Kamen Rider 🎌<br>
        🌟 Artesanía visual, trajes heroicos, pasión y explosiones artesanales 🌟<br>
        <span style="font-size: 0.75rem;">© 2025 · Legado Tokusatsu · desde 1954 rugiendo en la cultura pop</span>
    </div>
</div>

<!-- Script para mostrar feedback simulando respuestas AJAX (opcional) 
     Además permite enviar con fetch si el archivo PHP existe. Pero mantiene la acción post tradicional.
     También damos feedback sin recargar mediante fetch si es compatible (mejor UX) -->
<script>
    (function() {
        const form = document.getElementById('tokusatsuContactForm');
        const responseDiv = document.getElementById('formResponseMessage');
        
        if (form) {
            form.addEventListener('submit', async function(e) {
                // Prevenimos envío tradicional para manejar con fetch y mostrar mensajes sin perder datos.
                e.preventDefault();
                
                const formData = new FormData(form);
                responseDiv.style.display = 'none';
                responseDiv.className = 'form-message';
                
                // Indicador de carga
                const originalBtn = form.querySelector('.submit-btn');
                const btnText = originalBtn.innerHTML;
                originalBtn.innerHTML = '⚡ ENVIANDO... ⚡';
                originalBtn.disabled = true;
                
                try {
                    // Intento de conexión al script PHP (asegurarse que guardar_contacto.php existe)
                    const response = await fetch(form.action, {
                        method: 'POST',
                        body: formData
                    });
                    
                    const result = await response.json();
                    if (result.status === 'success') {
                        responseDiv.textContent = result.message || '¡Mensaje recibido! El espíritu tokusatsu te responderá pronto.';
                        responseDiv.classList.add('success');
                        form.reset(); // limpia campos
                    } else {
                        responseDiv.textContent = result.message || 'Error al enviar. Revisa la conexión con la base de datos.';
                        responseDiv.classList.add('error');
                    }
                } catch (error) {
                    console.warn('Error de red o PHP no accesible:', error);
                    // Fallback: Mostrar mensaje amigable y simular almacenamiento (por si el backend no está listo)
                    responseDiv.textContent = '⚠️ No se pudo conectar con el servidor PHP/MySQL. Asegúrate de configurar "guardar_contacto.php" y la BD. Los datos se almacenarían localmente de demostración.';
                    responseDiv.classList.add('error');
                    
                    // Opcional: guardar en localStorage para simular (modo desarrollo)
                    const contactoDemo = {
                        nombre: formData.get('nombre'),
                        email: formData.get('email'),
                        mensaje: formData.get('mensaje'),
                        fecha: new Date().toISOString()
                    };
                    let contactos = JSON.parse(localStorage.getItem('tokusatsu_contactos_demo') || '[]');
                    contactos.push(contactoDemo);
                    localStorage.setItem('tokusatsu_contactos_demo', JSON.stringify(contactos));
                    console.log('Demo guardado en localStorage:', contactoDemo);
                    // No limpiamos el formulario para que intente después si se configura el backend
                } finally {
                    originalBtn.innerHTML = btnText;
                    originalBtn.disabled = false;
                    // auto ocultar mensaje después de 6 segundos
                    setTimeout(() => {
                        if(responseDiv) {
                            responseDiv.style.opacity = '0';
                            setTimeout(() => {
                                responseDiv.style.display = 'none';
                                responseDiv.style.opacity = '1';
                            }, 600);
                        }
                    }, 5500);
                }
            });
        }
    })();
</script>

<!-- NOTA: Se debe crear el archivo "guardar_contacto.php" en el mismo directorio con el siguiente código propuesto:
    
    <?php
    header('Content-Type: application/json');
    $servername = "localhost";
    $username = "root";
    $password = "";
    $dbname = "tokusatsu_db";
    
    $conn = new mysqli($servername, $username, $password, $dbname);
    if ($conn->connect_error) {
        echo json_encode(["status"=>"error", "message"=>"Error de conexión: " . $conn->connect_error]);
        exit;
    }
    
    $nombre = trim($_POST['nombre'] ?? '');
    $email = trim($_POST['email'] ?? '');
    $mensaje = trim($_POST['mensaje'] ?? '');
    
    if(empty($nombre) || empty($email) || empty($mensaje)){
        echo json_encode(["status"=>"error", "message"=>"Todos los campos son obligatorios"]);
        exit;
    }
    if(!filter_var($email, FILTER_VALIDATE_EMAIL)){
        echo json_encode(["status"=>"error", "message"=>"Correo inválido"]);
        exit;
    }
    
    $stmt = $conn->prepare("INSERT INTO contactos_tokusatsu (nombre, email, mensaje, fecha) VALUES (?, ?, ?, NOW())");
    $stmt->bind_param("sss", $nombre, $email, $mensaje);
    if($stmt->execute()){
        echo json_encode(["status"=>"success", "message"=>"¡Mensaje recibido! Pronto contacto tokusatsu."]);
    } else {
        echo json_encode(["status"=>"error", "message"=>"Error al guardar: " . $stmt->error]);
    }
    $stmt->close();
    $conn->close();
    ?>
    
    Y estructura SQL sugerida:
    CREATE DATABASE tokusatsu_db;
    USE tokusatsu_db;
    CREATE TABLE contactos_tokusatsu (
        id INT AUTO_INCREMENT PRIMARY KEY,
        nombre VARCHAR(100) NOT NULL,
        email VARCHAR(120) NOT NULL,
        mensaje TEXT NOT NULL,
        fecha DATETIME NOT NULL
    );
-->
</body>
</html>
