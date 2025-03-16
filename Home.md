
<html><body>
<!--StartFragment--><h1 data-start="148" data-end="194"><strong data-start="150" data-end="192">Catálogo de Animales - CLM Skills 2021</strong></h1>
<h2 data-start="196" data-end="232"><strong data-start="199" data-end="230">📌 Descripción del Proyecto</strong></h2>
<p data-start="233" data-end="550">Este proyecto es una plataforma web diseñada para la gestión y visualización de un <strong data-start="316" data-end="340">catálogo de animales</strong>. La aplicación permite a los usuarios explorar diferentes especies clasificadas por categorías, ver información detallada de cada animal y, en el caso de administradores, gestionar el contenido del catálogo.</p>
<p data-start="552" data-end="743">El proyecto sigue los requisitos funcionales de <strong data-start="600" data-end="619">CLM Skills 2021</strong> e incorpora tecnologías como <strong data-start="649" data-end="688">PHP, Twig, MySQL, TypeScript y AJAX</strong>, asegurando una experiencia interactiva y eficiente.</p>
<hr data-start="745" data-end="748">
<h2 data-start="750" data-end="789"><strong data-start="753" data-end="787">🚀 Características Principales</strong></h2>
<h3 data-start="791" data-end="817"><strong data-start="795" data-end="815">1️⃣ Zona Pública</strong></h3>
<ul data-start="818" data-end="1904">
<li data-start="818" data-end="988"><strong data-start="820" data-end="867">Página de inicio con categorías de animales</strong> 📌
<ul data-start="875" data-end="988">
<li data-start="875" data-end="922">Imágenes representativas de cada categoría.</li>
<li data-start="925" data-end="988">Botones de acceso a la lista de animales de cada categoría.</li>
</ul>
</li>
<li data-start="989" data-end="1244"><strong data-start="991" data-end="1034">Visualización de animales por categoría</strong> 🦁
<ul data-start="1042" data-end="1244">
<li data-start="1042" data-end="1095">Imágenes y descripciones con taxonomía detallada.</li>
<li data-start="1098" data-end="1158"><strong data-start="1100" data-end="1124">Paginación asíncrona</strong> para mejorar la carga de datos.</li>
<li data-start="1161" data-end="1244">Información ampliada en una <strong data-start="1191" data-end="1214">tarjeta de detalles</strong> al hacer clic en un animal.</li>
</ul>
</li>
<li data-start="1245" data-end="1394"><strong data-start="1247" data-end="1269">Página de Contacto</strong> 📩
<ul data-start="1277" data-end="1394">
<li data-start="1277" data-end="1341">Formulario de contacto validado con <strong data-start="1315" data-end="1338">Bootstrap Validator</strong>.</li>
<li data-start="1344" data-end="1394">Mensaje de confirmación tras el envío exitoso.</li>
</ul>
</li>
<li data-start="1395" data-end="1537"><strong data-start="1397" data-end="1423">Página "Quiénes Somos"</strong> ℹ️
<ul data-start="1431" data-end="1537">
<li data-start="1431" data-end="1537">Implementada con un <strong data-start="1453" data-end="1465">acordeón</strong> para mostrar información detallada sobre el proyecto y sus creadores.</li>
</ul>
</li>
<li data-start="1538" data-end="1727"><strong data-start="1540" data-end="1584">Términos de Uso y Política de Privacidad</strong> 📜
<ul data-start="1592" data-end="1727">
<li data-start="1592" data-end="1659"><strong data-start="1594" data-end="1613">Modal emergente</strong> con los términos de uso antes del registro.</li>
<li data-start="1662" data-end="1727">Página de <strong data-start="1674" data-end="1700">Política de Privacidad</strong> accesible desde el menú.</li>
</ul>
</li>
<li data-start="1728" data-end="1904"><strong data-start="1730" data-end="1752">Gestión de Cookies</strong> 🍪
<ul data-start="1760" data-end="1904">
<li data-start="1760" data-end="1819"><strong data-start="1762" data-end="1783">Banner de cookies</strong> con opción de aceptar o rechazar.</li>
<li data-start="1822" data-end="1904">Almacena la preferencia del usuario para mejorar la experiencia de navegación.</li>
</ul>
</li>
</ul>
<hr data-start="1906" data-end="1909">
<h3 data-start="1911" data-end="1950"><strong data-start="1915" data-end="1948">2️⃣ Autenticación de Usuarios</strong></h3>
<ul data-start="1951" data-end="2423">
<li data-start="1951" data-end="2186"><strong data-start="1953" data-end="1977">Registro de usuarios</strong>
<ul data-start="1982" data-end="2186">
<li data-start="1982" data-end="2049">Validación de campos en el cliente con <strong data-start="2023" data-end="2046">Bootstrap Validator</strong>.</li>
<li data-start="2052" data-end="2129">Verificación de email en tiempo real mediante una consulta <strong data-start="2113" data-end="2126">asíncrona</strong>.</li>
<li data-start="2132" data-end="2186">Encriptación segura de contraseñas con <strong data-start="2173" data-end="2183">bcrypt</strong>.</li>
</ul>
</li>
<li data-start="2187" data-end="2332"><strong data-start="2189" data-end="2209">Inicio de sesión</strong>
<ul data-start="2214" data-end="2332">
<li data-start="2214" data-end="2261">Manejo de sesiones con <strong data-start="2239" data-end="2258">cookies seguras</strong>.</li>
<li data-start="2264" data-end="2332">Mensajes de error dinámicos en caso de credenciales incorrectas.</li>
</ul>
</li>
<li data-start="2333" data-end="2423"><strong data-start="2335" data-end="2355">Cierre de sesión</strong>
<ul data-start="2360" data-end="2423">
<li data-start="2360" data-end="2423">Eliminación de cookies y redirección a la página principal.</li>
</ul>
</li>
</ul>
<hr data-start="2425" data-end="2428">
<h3 data-start="2430" data-end="2463"><strong data-start="2434" data-end="2461">3️⃣ Zona Administrativa</strong></h3>
<ul data-start="2464" data-end="3026">
<li data-start="2464" data-end="2761">
<p data-start="2466" data-end="2496"><strong data-start="2466" data-end="2491">Gestión de Categorías</strong> 📂</p>
<ul data-start="2499" data-end="2761">
<li data-start="2499" data-end="2563">CRUD completo para <strong data-start="2520" data-end="2560">añadir, editar y eliminar categorías</strong>.</li>
<li data-start="2566" data-end="2620">Subida de imágenes en formato <strong data-start="2598" data-end="2606">WebP</strong> optimizado.</li>
<li data-start="2623" data-end="2686">Eliminación de categorías junto con los animales asociados.</li>
<li data-start="2689" data-end="2761">Peticiones <strong data-start="2702" data-end="2710">AJAX</strong> para actualizar la lista sin recargar la página.</li>
</ul>
</li>
<li data-start="2763" data-end="3026">
<p data-start="2765" data-end="2793"><strong data-start="2765" data-end="2788">Gestión de Animales</strong> 🦊</p>
<ul data-start="2796" data-end="3026">
<li data-start="2796" data-end="2858">CRUD de animales con validaciones en <strong data-start="2835" data-end="2855">PHP y JavaScript</strong>.</li>
<li data-start="2861" data-end="2909">Añadir taxonomía y descripciones detalladas.</li>
<li data-start="2912" data-end="2964">Eliminación de animales con confirmación previa.</li>
<li data-start="2967" data-end="3026">Actualización de imágenes optimizadas en base de datos.</li>
</ul>
</li>
</ul>
<hr data-start="3028" data-end="3031">
<h2 data-start="3033" data-end="3068"><strong data-start="3036" data-end="3066">🛠️ Tecnologías Utilizadas</strong></h2>
<div class="overflow-x-auto contain-inline-size">
Tecnología | Uso en el Proyecto
-- | --
PHP | Backend y lógica de negocio
Twig | Motor de plantillas para las vistas
MySQL | Base de datos relacional para almacenar animales y usuarios
TypeScript | Validaciones y mejoras en la interacción del cliente
Bootstrap | Diseño responsivo y estilos predeterminados
AJAX | Peticiones asíncronas para mejorar la experiencia del usuario

</div><!--EndFragment-->
</body>
</html>