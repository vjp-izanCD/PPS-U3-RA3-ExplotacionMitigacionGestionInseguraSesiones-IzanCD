# PPS-U3-RA3-ExplotacionMitigacionGestionInseguraSesiones-IzanCD

## 1. Preparación del entorno

1. Situarte en la carpeta del entorno de pruebas LAMP (la que tiene los scripts y el `docker-compose.yml`).
2. Restaurar la configuración original:

   ```bash
   sudo ./restaurarConfiguracionOriginal.sh
   ```

3. Levantar el escenario multicontenedor:

   ```bash
   docker-compose up -d
   ```

---

## 2. Crear el visor de sesión `mostrar_sesion.php`

1. En el directorio `./www/` crear el archivo `mostrar_sesion.php` con este contenido:

   ```php
   <?php
   session_start();

   // Guardar la hora de inicio de la sesión si no está ya establecida
   if (!isset($_SESSION['inicio'])) {
       $_SESSION['inicio'] = time();
   }

   $usuario = $_SESSION['user'] ?? "No autenticado";
   $horaInicio = isset($_SESSION['inicio']) ? date("Y-m-d H:i:s", $_SESSION['inicio']) : "No iniciada";

   echo "<h2> Informacion de la sesion</h2>";
   echo "<ul>";
   echo "<li><strong>Usuario:</strong> " . htmlspecialchars($usuario, ENT_QUOTES, 'UTF-8') . "</li>";
   echo "<li><strong>Sesion activa:</strong> " . (session_status() === PHP_SESSION_ACTIVE ? "Si" : "No") . "</li>";
   echo "<li><strong>Hora de inicio:</strong> " . $horaInicio . "</li>";
   echo "<li><strong>Cookies:</strong><br><pre>" . print_r($_COOKIE, true) . "</pre></li>";
   echo "</ul>";
   // dependiendo  del archivo que estemos probando deberiamos cambiar abajo: sesion.php, sesion1.php, etc.
   echo '<p><a href="session.php"> Volver a sesion.php</a></p>';
   ?>
   ```

2. Esta página te permitirá ver: usuario autenticado, si la sesión está activa, hora de inicio y cookies.

---

## 3. Código vulnerable – `session.php`

1. En `./www/` crear el archivo vulnerable `session.php`:

   ```php
   <?php
   session_start();

   if (isset($_GET['user'])) {
       $_SESSION['user'] = $_GET['user'];
       echo "Sesión iniciada como: " . htmlspecialchars($_SESSION['user']);
       // Enlace al visor de sesión
       echo '<br><a href="mostrar_sesion.php"> Ver detalles de la sesion</a>';
   }
   ?>

   <!DOCTYPE html>
   <html lang="es">
   <head>
       <meta charset="UTF-8">
       <title>Inicio de Sesión Inseguro</title>
   </head>
   <body>
       <h2>Iniciar sesión</h2>
       <form method="GET">
           <label for="user">Usuario:</label>
           <input type="text" id="user" name="user" required>
           <button type="submit">Iniciar sesión</button>
       </form>
   </body>
   </html>
   ```

2. Acceder desde el navegador a:

   - `http://localhost/session.php` (o la ruta equivalente según tu vhost).

3. Probar funcionamiento normal:

   - Introducir un usuario, por ejemplo `admin`.
   - Ver que la URL queda como `http://localhost/session.php?user=admin`.
   - Comprobar el mensaje "Sesión iniciada como: admin" y pulsar el enlace a `mostrar_sesion.php`.

4. Probar vulnerabilidad por manipulación de URL:

   - Cambiar manualmente la URL a `?user=SuperAdmin` y comprobar que asume el nuevo usuario sin autenticación real.

5. Probar inyección de XSS:

   - En el campo usuario introducir: `<script>alert(1)</script>` y comprobar la ejecución del script (si el navegador lo permite).

6. Tomar capturas de:

   - Formulario inicial.
   - Sesión iniciada con `admin`.
   - Sesión manipulada con `SuperAdmin`.
   - Prueba de XSS.

---

## 4. Explotación de Session Hijacking

### 4.1. Obtener la cookie de sesión (navegador)

1. Abrir DevTools (F12) en la página de `session.php`.
2. Ir a la pestaña **Network** → filtro **All**.
3. Recargar la página (F5).
4. Seleccionar la petición a `session.php`.
5. En **Headers → Response Headers**, localizar `Set-Cookie` con `PHPSESSID=...`.
6. Tomar captura donde se vea la cookie de sesión y el host (`localhost`).

### 4.2. Captura por MITM con Wireshark

1. Iniciar Wireshark en el host:

   ```bash
   sudo wireshark
   ```

2. Seleccionar la interfaz con actividad cuando accedes a `http://localhost/session.php`.
3. Aplicar filtro:

   ```text
   http.cookie
   ```

4. Volver a cargar la página vulnerable para generar tráfico.
5. En Wireshark, localizar el paquete con la cabecera `Cookie: PHPSESSID=...`.
6. Abrir los detalles del paquete, desplegar **Hypertext Transfer Protocol** y revisar las cabeceras.
7. Tomar capturas de:

   - Lista de interfaces / tráfico.
   - Paquete filtrado con `http.cookie`.
   - Detalle del paquete con la cookie.

### 4.3. Uso de la cookie robada

1. En el navegador atacante:

   - Abrir DevTools → pestaña **Application** (o **Almacenamiento**) → **Cookies** → `https://localhost` o host que uses.
   - Localizar `PHPSESSID` y modificar su valor por el robado.
   - Refrescar `http://localhost/session.php`.

2. Alternativamente, desde terminal:

   ```bash
   curl -b "PHPSESSID=VALOR_ROBADO" http://localhost/session.php
   ```

3. Tomar capturas de:

   - Modificación de la cookie en Application → Cookies.
   - Resultado de la sesión secuestrada (mismo usuario que la víctima).

---

## 5. Primeras mitigaciones – `session1.php`

### 5.1. Crear `session1.php`

1. En `./www/` crear `session1.php` con este contenido:

   ```php
   <?php

   // Bloquear acceso desde hosts no permitidos
   $hosts_permitidos = ['localhost', 'pps.edu', 'www.pps.edu'];
   // Comprobar si el host actual está en la lista
   if (!in_array($_SERVER['HTTP_HOST'], $hosts_permitidos, true)) {
       die("Acceso no autorizado: este script solo puede ejecutarse en " . implode(', ', $hosts_permitidos));
   }

   // Mostrar errores durante pruebas
   ini_set('display_errors', 1);
   error_reporting(E_ALL);

   // Configuración segura de la cookie de sesión
   session_set_cookie_params([
       'lifetime' => 1800,
       'path' => '/',
       'domain' => 'pps.edu', // IMPORTANTE: sólo funcionará en pps.edu, no en localhost
       'secure' => true,
       'httponly' => true,
       'samesite' => 'Lax'
   ]);

   session_start();
   session_regenerate_id(true); // Prevención de session fixation

   $sesion_valida = true;

   // Validación de IP para evitar Session Hijacking
   if (!isset($_SESSION['ip'])) {
       $_SESSION['ip'] = $_SERVER['REMOTE_ADDR'];
   } elseif ($_SESSION['ip'] !== $_SERVER['REMOTE_ADDR']) {
       session_unset();
       session_destroy();
       $sesion_valida = false;
   }

   // Verificar tiempo de inactividad (30 minutos)
   if ($sesion_valida) {
       if (!isset($_SESSION['last_activity'])) {
           $_SESSION['last_activity'] = time();
       } elseif (time() - $_SESSION['last_activity'] > 1800) {
           session_unset();
           session_destroy();
           $sesion_valida = false;
       } else {
           $_SESSION['last_activity'] = time();
       }
   }

   // Procesar usuario si la sesión es válida
   if ($sesion_valida) {
       if (!isset($_SESSION['user'])) {
           if (isset($_GET['user'])) {
               $_SESSION['user'] = htmlspecialchars($_GET['user'], ENT_QUOTES, 'UTF-8');
           } else {
               $_SESSION['user'] = "Desconocido";
           }
       }
       $mensaje = "Sesión iniciada como: " . $_SESSION['user'];
       // Enlace al visor de sesión
       echo '<br><a href="mostrar_sesion.php">Ver detalles de la sesión</a>';

   } else {
       $mensaje = "Error: sesión inválida por IP no coincidente o inactividad. Vuelve a iniciar sesión.";
   }
   ?>
   <!DOCTYPE html>
   <html lang="es">
   <head>
       <meta charset="UTF-8">
       <title>Inicio de Sesion Seguro</title>
   </head>
   <body>
       <h2>Iniciar sesión</h2>
       <p><?= $mensaje ?></p>
       <form method="GET">
           <label for="user">Usuario:</label>
           <input type="text" id="user" name="user" required>
           <button type="submit">Iniciar sesion</button>
       </form>
   </body>
   </html>
   ```

2. Editar `mostrar_sesion.php` para que el enlace vuelva a `session1.php`:

   ```php
   echo '<p><a href="session1.php"> Volver a sesion1.php</a></p>';
   ```

### 5.2. Pruebas con `session1.php`

1. Configurar el entorno para que el host coincida con uno permitido:

   - Añadir en `/etc/hosts` (host y/o contenedor según tu caso):

     ```text
     127.0.0.1 pps.edu www.pps.edu
     ```

   - Acceder usando `http://pps.edu/session1.php` o similar según configuración actual.

2. Probar:

   - Inicio de sesión con un usuario cualquiera, ver mensaje "Sesión iniciada como: …".
   - Enlace a `mostrar_sesion.php` mostrando IP, hora de inicio, cookies.
   - Comportamiento cuando cambia la IP (si puedes simularlo) o tras 30 min de inactividad (puedes bajar el tiempo en pruebas para verlo antes).

3. Capturas sugeridas:

   - Formulario y mensaje de sesión válida.
   - Detalles de sesión en `mostrar_sesion.php` usando `session1.php`.
   - Mensaje de error por sesión inválida (IP distinta o timeout).

4. Explicar brevemente en tu README (con tus palabras) las mejoras respecto a `session.php`:

   - Regeneración de ID de sesión.
   - Validación de IP.
   - Tiempo de expiración.
   - Parche XSS con `htmlspecialchars`.
   - Configuración más segura de cookies (aunque aquí depende del dominio).

---

## 6. Habilitar HTTPS y vhost `pps.edu`

### 6.1. Crear certificados dentro del contenedor

1. Entrar en el contenedor PHP/Apache:

   ```bash
   docker exec -it lamp-php84 /bin/bash
   ```

2. Crear directorio y certificados:

   ```bash
   mkdir /etc/apache2/ssl
   cd /etc/apache2/ssl
   openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout localhost.key -out localhost.crt
   exit
   ```

### 6.2. Configurar vhost SSL

1. En tu máquina (volumen bind-mount), crear/editar `./config/vhosts/default-ssl.conf`:

   ```conf
   <VirtualHost *:80>

       ServerName www.pps.edu

       ServerAdmin webmaster@localhost
       DocumentRoot /var/www/html

       ErrorLog ${APACHE_LOG_DIR}/error.log
       CustomLog ${APACHE_LOG_DIR}/access.log combined

   </VirtualHost>

   <VirtualHost *:443>
       ServerName www.pps.edu

       DocumentRoot /var/www/html

       #activar uso del motor de protocolo SSL
       SSLEngine on
       SSLCertificateFile /etc/apache2/ssl/localhost.crt
       SSLCertificateKeyFile /etc/apache2/ssl/localhost.key
       <Directory /var/www/html>
           AllowOverride All
           Require all granted
       </Directory>
   </VirtualHost>
   ```

2. Habilitar SSL y recargar Apache:

   ```bash
   docker exec -it lamp-php84 /bin/bash -c "a2enmod ssl; service apache2 reload"
   # añadir pps.edu a /etc/hosts del contenedor
   docker exec -it lamp-php84 /bin/bash -c "echo '127.0.0.1 pps.edu www.pps.edu'>> /etc/hosts"
   ```

3. En el host, añadir también a `/etc/hosts`:

   ```text
   127.0.0.1 pps.edu www.pps.edu
   ```

4. Comprobar acceso en el navegador a:

   - `https://www.pps.edu/session1.php` (o según ruta de tus scripts).

5. Verificar cookie de sesión con flag Secure:

   - DevTools → Application → Storage → Cookies → `pps.edu`.
   - Comprobar que la cookie de PHP tiene `Secure` activo.

6. Capturas:

   - Navegador con `https://pps.edu/...` y candado (aunque sea self-signed).
   - Vista de la cookie con flag Secure.

---

## 7. Código seguro – `session2.php`

### 7.1. Crear `session2.php`

1. En `./www/` crear `session2.php`:

   ```php
   <?php
   // Redirigir HTTP a HTTPS
   if (!isset($_SERVER['HTTPS']) || $_SERVER['HTTPS'] !== 'on') {
       header("Location: https://" . $_SERVER['HTTP_HOST'] . $_SERVER['REQUEST_URI']);
       exit();
   }

   // Configuración segura de cookies
   session_set_cookie_params([
       'lifetime' => 1800,
       'path' => '/',
       'domain' => 'pps.edu',
       'secure' => true,
       'httponly' => true,
       'samesite' => 'Strict'
   ]);

   session_start();

   // Simulación de ataque por fijación de sesión
   if (isset($_GET['fix_session_id'])) {
       session_id($_GET['fix_session_id']); // Sólo demostración
   }

   session_regenerate_id(true);

   // Validación IP + User-Agent
   if (!isset($_SESSION['ip']) || !isset($_SESSION['user_agent'])) {
       $_SESSION['ip'] = $_SERVER['REMOTE_ADDR'];
       $_SESSION['user_agent'] = $_SERVER['HTTP_USER_AGENT'];
   } elseif ($_SESSION['ip'] !== $_SERVER['REMOTE_ADDR'] || $_SESSION['user_agent'] !== $_SERVER['HTTP_USER_AGENT']) {
       session_destroy();
       die("Posible secuestro de sesión detectado.");
   }

   // Expiración por inactividad
   if (!isset($_SESSION['last_activity'])) {
       $_SESSION['last_activity'] = time();
   } elseif (time() - $_SESSION['last_activity'] > 1800) {
       session_unset();
       session_destroy();
       header("Location: session2.php?timeout=1");
       exit();
   } else {
       $_SESSION['last_activity'] = time();
   }

   // Control de intentos (simulado)
   if (!isset($_SESSION['intentos'])) {
       $_SESSION['intentos'] = 0;
   }
   if ($_SESSION['intentos'] >= 5) {
       die("Demasiados intentos. Inténtalo más tarde.");
   }

   // Logout
   if (isset($_GET['logout'])) {
       session_unset();
       session_destroy();
       header("Location: session2.php?loggedout=1");
       exit();
   }

   // Captura de usuario
   if (isset($_GET['user'])) {
       $_SESSION['user'] = htmlspecialchars($_GET['user'], ENT_QUOTES, 'UTF-8');
   }

   $usuario = $_SESSION['user'] ?? null;
   ?>
   <!DOCTYPE html>
   <html lang="es">
   <head>
       <meta charset="UTF-8">
       <title>Inicio de Sesión Seguro</title>
   </head>
   <body>
       <h2>Iniciar sesión</h2>
       <?php if (isset($_GET['timeout'])): ?>
           <p style="color:red;">La sesión ha expirado por inactividad.</p>
       <?php elseif (isset($_GET['loggedout'])): ?>
           <p style="color:green;">Sesión cerrada correctamente.</p>
       <?php endif; ?>

       <?php if ($usuario): ?>
           <p>Sesión iniciada como: <strong><?= $usuario ?></strong></p>
           <p><br><a href="mostrar_sesion.php"> Ver detalles de la sesión</a></br></p>
           <p><a href="?logout=1">Cerrar sesión</a></p>
           <!-- Enlace al visor de sesión -->
       <?php else: ?>
           <form method="GET">
               <label for="user">Usuario:</label>
               <input type="text" id="user" name="user" required>
               <button type="submit">Iniciar sesión</button>
           </form>
       <?php endif; ?>
   </body>
   </html>
   ```

2. Editar `mostrar_sesion.php` para probarlo con `session2.php`:

   ```php
   echo '<p><a href="session2.php"> Volver a sesion2.php</a></p>';
   ```

### 7.2. Pruebas con `session2.php`

1. Acceder con HTTPS:

   - `https://pps.edu/session2.php` (según config).

2. Probar:

   - Inicio de sesión normal con un usuario.
   - Ver que se muestra el botón de "Cerrar sesión".
   - Pulsar en "Cerrar sesión" y comprobar que se destruye la sesión y se muestra el mensaje correspondiente.
   - Ver detalles de la sesión con `mostrar_sesion.php` (IP, user-agent, cookies, etc.).

3. Comprobar que:

   - El navegador siempre redirige HTTP → HTTPS.
   - La cookie de sesión tiene `Secure`, `HttpOnly` y `SameSite=Strict`.

4. Capturas sugeridas:

   - Formulario e inicio de sesión en `session2.php`.
   - Vista de `mostrar_sesion.php` con `session2.php`.
   - Botón de cerrar sesión y pantalla tras logout.
   - Cookie en DevTools mostrando las flags de seguridad.

5. En tu README, con tus palabras, explicar mejoras de `session2.php` frente a `session1.php`:

   - Redirección forzada a HTTPS.
   - `SameSite=Strict`.
   - Validación combinada de IP + user-agent.
   - Control de tiempo de inactividad.
   - Control de intentos.
   - Logout explícito.

---

## 8. Guardar y restaurar configuraciones

1. Al terminar la práctica, guardar configuraciones y restaurar el entorno original:

   ```bash
   sudo ./guardarConfiguraciones.sh GIS
   sudo ./restaurarConfiguracionOriginal.sh
   ```

   - Los archivos se guardarán en `./www/GIS`.

2. Si no vas a seguir usando el entorno, parar los contenedores:

   ```bash
   docker compose down
   ```

---

## 9. Entrega

1. Crear un documento Markdown (por ejemplo el propio `README.md` del repo) donde:

   - Pegues las capturas de pantalla de las pruebas con:
     - `session.php` (vulnerable).
     - `session1.php` (primeras mitigaciones).
     - `session2.php` (código endurecido).

   - Entre capturas expliques brevemente, con tus palabras:
     - Qué vulnerabilidades se observan en `session.php`.
     - Qué mejoras de seguridad introducen `session1.php` y `session2.php` (sesiones, cookies, HTTPS, IP, user-agent, expiración, logout, etc.).

2. Entregar este archivo según modalidad:

   - Online: usarlo en la Tarea de la Unidad 3 indicada.
   - Presencial: subir a la plataforma el Markdown generado.

---

## 10. Resumen rápido de comandos

```bash
# Desde la carpeta del entorno LAMP
sudo ./restaurarConfiguracionOriginal.sh
docker-compose up -d

# Dentro del contenedor para certificados y SSL
docker exec -it lamp-php84 /bin/bash
mkdir /etc/apache2/ssl
cd /etc/apache2/ssl
openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout localhost.key -out localhost.crt
exit

# Habilitar SSL y recargar Apache
docker exec -it lamp-php84 /bin/bash -c "a2enmod ssl; service apache2 reload"
docker exec -it lamp-php84 /bin/bash -c "echo '127.0.0.1 pps.edu www.pps.edu'>> /etc/hosts"

# Analizar tráfico con Wireshark
sudo wireshark

# Probar cookie robada con curl
curl -b "PHPSESSID=VALOR_ROBADO" http://localhost/session.php

# Guardar configuraciones y restaurar
sudo ./guardarConfiguraciones.sh GIS
sudo ./restaurarConfiguracionOriginal.sh

# Apagar el entorno
docker compose down
```
