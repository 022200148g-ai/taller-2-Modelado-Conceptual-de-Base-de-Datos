<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Infografía - La Magia del Sabor</title>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-orange-50 text-gray-900 font-sans">
  <!-- Encabezado -->
  <header class="bg-orange-200 py-6 shadow-md">
    <div class="max-w-5xl mx-auto text-center">
      <h1 class="text-3xl font-bold">Análisis y Requisitos del Sistema — La Magia del Sabor</h1>
      <p class="text-lg mt-2">Gestión digital de pedidos, mesas y facturación en restaurante</p>
      <p class="mt-1">📍 7mo Paradero de San Sebastián, Cusco</p>
    </div>
  </header>

  <!-- Sección 1: Problemas del negocio -->
  <section class="max-w-5xl mx-auto py-10 px-4">
    <h2 class="text-2xl font-semibold mb-6">🔎 Problemas del negocio</h2>
    <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
      <div class="p-4 bg-white shadow rounded-xl">🕑 Gestión manual ineficiente</div>
      <div class="p-4 bg-white shadow rounded-xl">❌ Falta de visibilidad y control</div>
      <div class="p-4 bg-white shadow rounded-xl">🗣️ Comunicación lenta</div>
      <div class="p-4 bg-white shadow rounded-xl">💸 Dificultades en la facturación</div>
      <div class="p-4 bg-white shadow rounded-xl">📊 Análisis limitado</div>
    </div>
  </section>

  <!-- Sección 2: Requisitos -->
  <section class="bg-white py-10 px-4">
    <div class="max-w-5xl mx-auto">
      <h2 class="text-2xl font-semibold mb-6">🛠️ Requisitos del sistema</h2>
      <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
        <div>
          <h3 class="text-xl font-bold mb-4">Requisitos Funcionales</h3>
          <ul class="list-disc list-inside space-y-2">
            <li>RF01: Gestión de clientes</li>
            <li>RF02: Gestión de pedidos</li>
            <li>RF03: Gestión de mesas</li>
            <li>RF04: Control de pagos</li>
            <li>RF05: Notificaciones automáticas</li>
            <li>RF06: Fotos del menú</li>
            <li>RF07: Reportes</li>
          </ul>
        </div>
        <div>
          <h3 class="text-xl font-bold mb-4">Requisitos No Funcionales</h3>
          <ul class="list-disc list-inside space-y-2">
            <li>RNF01: Usabilidad</li>
            <li>RNF02: Accesibilidad móvil</li>
            <li>RNF03: Bajo costo</li>
            <li>RNF04: Conectividad offline</li>
            <li>RNF05: Seguridad básica (roles)</li>
          </ul>
        </div>
      </div>
    </div>
  </section>

  <!-- Sección 3: Modelo de Datos -->
  <section class="max-w-5xl mx-auto py-10 px-4">
    <h2 class="text-2xl font-semibold mb-6">📂 Modelo de Datos</h2>
    <div class="grid grid-cols-2 md:grid-cols-4 gap-4 text-center">
      <div class="bg-orange-100 p-4 rounded-xl">👤 Cliente</div>
      <div class="bg-orange-100 p-4 rounded-xl">🍽️ Mesa</div>
      <div class="bg-orange-100 p-4 rounded-xl">👨‍🍳 Empleado</div>
      <div class="bg-orange-100 p-4 rounded-xl">📋 Menú</div>
      <div class="bg-orange-100 p-4 rounded-xl">🧾 Pedido</div>
      <div class="bg-orange-100 p-4 rounded-xl">🥘 Detalle Pedido</div>
      <div class="bg-orange-100 p-4 rounded-xl">💳 Pago</div>
    </div>
  </section>

  <!-- Sección 4: Base de Datos -->
  <section class="bg-white py-10 px-4">
    <div class="max-w-5xl mx-auto">
      <h2 class="text-2xl font-semibold mb-6">🗃️ Base de Datos</h2>
      <pre class="bg-gray-100 p-4 rounded-lg text-sm overflow-x-auto">
clientes(id_cliente, nombre, telefono, email, fecha_registro)
mesas(id_mesa, numero_mesa, capacidad, estado)
empleados(id_empleado, nombre, rol, usuario, contraseña, id_sucursal)
menu(id_plato, nombre, descripcion, precio, categoria, disponible)
pedidos(id_pedido, id_cliente, id_mesa, fecha_pedido, estado, total, anticipo, fecha_entrega)
detalle_pedido(id_detalle, id_pedido, id_plato, cantidad, precio_unitario)
pagos(id_pago, id_pedido, monto, metodo_pago, fecha, numero_comprobante, fecha)
      </pre>
    </div>
  </section>

  <!-- Sección 5: DER -->
  <section class="max-w-5xl mx-auto py-10 px-4">
    <h2 class="text-2xl font-semibold mb-6">🔗 DER (Diagrama Entidad-Relación)</h2>
    <div class="bg-white shadow p-6 rounded-xl text-center">
      <p class="mb-4">Aquí va tu SVG del diagrama (Crow’s Foot)</p>
      <img src="DER_Restaurante_CrowsFoot_Colored.svg" alt="DER" class="mx-auto" />
    </div>
  </section>

  <!-- Sección 6: Consultas y Reportes -->
  <section class="bg-white py-10 px-4">
    <div class="max-w-5xl mx-auto">
      <h2 class="text-2xl font-semibold mb-6">📊 Consultas y Reportes</h2>
      <ul class="list-disc list-inside space-y-2">
        <li>🔍 Consultas rápidas: estado del pedido, historial de cliente, mesas libres.</li>
        <li>📈 Reportes: ventas, caja, productividad empleados, platos más vendidos, mesas ocupadas.</li>
      </ul>
    </div>
  </section>

  <!-- Footer -->
  <footer class="bg-orange-200 py-6 mt-10 text-center">
    <p class="text-sm">© 2025 La Magia del Sabor — Sistema de Gestión</p>
  </footer>
</body>
</html>
