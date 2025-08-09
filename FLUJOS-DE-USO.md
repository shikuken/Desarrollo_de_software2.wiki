H1 – Registro de perfil
Actor: Usuario
Desencadenante: El usuario quiere crear una cuenta.

Flujo principal:

El usuario abre la app.

Selecciona “Registrarse”.

Ingresa nombre, email y teléfono.

Confirma y envía el formulario.

El sistema valida los datos y crea el perfil.

Flujos alternos:

Si el email ya está registrado, se muestra un mensaje para iniciar sesión o recuperar contraseña.
Resultado esperado: Perfil registrado y listo para recibir notificaciones.

H2 – Actualizar datos y foto
Actor: Usuario
Desencadenante: El usuario quiere mantener su información actualizada.

Flujo principal:

El usuario inicia sesión.

Accede a “Mi perfil”.

Modifica nombre, email, teléfono y/o foto.

Guarda cambios.

El sistema confirma la actualización.

Flujos alternos:

Si la foto no cumple requisitos de tamaño o formato, se muestra mensaje de error.
Resultado esperado: Datos del usuario actualizados.

H3 – Inicio de sesión
Actor: Usuario
Desencadenante: El usuario quiere acceder a la app.

Flujo principal:

El usuario abre la app o web.

Ingresa email y contraseña.

El sistema valida credenciales.

Si son correctas, accede al panel principal.

Flujos alternos:

Si son incorrectas, se ofrece opción de reintentar o recuperar contraseña.
Resultado esperado: Acceso seguro a la cuenta.

H4 – Ver restaurantes cercanos
Actor: Usuario
Desencadenante: El usuario quiere buscar opciones de comida.

Flujo principal:

El usuario inicia sesión.

Accede a la sección “Restaurantes”.

El sistema obtiene ubicación (GPS o dirección guardada).

Muestra lista de restaurantes cercanos.

Flujos alternos:

Si la ubicación no está disponible, se solicita ingresarla manualmente.
Resultado esperado: Lista de restaurantes cercanos visible.

H5 – Ver productos y disponibilidad
Actor: Usuario
Desencadenante: El usuario quiere explorar el menú de un restaurante.

Flujo principal:

El usuario selecciona un restaurante.

El sistema carga productos, precios y disponibilidad.
Flujos alternos:

Si un producto está agotado, se indica en la lista.
Resultado esperado: Menú disponible para decidir el pedido.

H6 – Gestión de productos
Actor: Administrador de restaurante
Desencadenante: El administrador quiere actualizar la carta.

Flujo principal:

Inicia sesión en panel de administración.

Accede a “Gestión de productos”.

Crea, edita o elimina un producto.

Guarda cambios.
Flujos alternos:

Si un producto en pedido activo se elimina, el sistema alerta al administrador.
Resultado esperado: Carta actualizada en tiempo real.

H7 – Carrito de compras
Actor: Usuario
Desencadenante: El usuario selecciona productos para comprar.

Flujo principal:

Añade un producto al carrito.

Ve el total actualizado.

Puede quitar o cambiar cantidades.

Confirma el carrito.

Flujos alternos:

Si un producto deja de estar disponible, se notifica antes de pagar.
Resultado esperado: Carrito listo para proceder al pago.

H8 – Selección de dirección u hora de recogida
Actor: Usuario
Desencadenante: El usuario define cómo recibirá el pedido.

Flujo principal:

El usuario accede a “Opciones de entrega”.

Selecciona dirección de entrega o marca “recogida en tienda”.

Si es recogida, elige hora disponible.

Confirma.
Resultado esperado: Método de entrega definido.

H9 – Pago
Actor: Usuario
Desencadenante: El usuario quiere finalizar la compra.

Flujo principal:

El usuario selecciona método de pago.

Ingresa datos de tarjeta débito/crédito.

El sistema procesa el pago.

Muestra confirmación.

Flujos alternos:

Si el pago falla, se ofrece reintentar o cambiar método.
Resultado esperado: Pedido pagado exitosamente.

H10 – Historial de pedidos
Actor: Usuario
Desencadenante: El usuario quiere ver compras anteriores.

Flujo principal:

El usuario accede a “Mis pedidos”.

Ve lista de pedidos pasados.

Puede repetir uno o ver detalles.
Resultado esperado: Historial disponible.

H11 – Registro de repartidor
Actor: Repartidor
Desencadenante: El repartidor quiere unirse a la plataforma.

Flujo principal:

Accede a “Registro de repartidor”.

Ingresa datos personales y documentos.

El sistema valida y aprueba.
Resultado esperado: Repartidor registrado y activo.

H12 – Asignación de pedidos
Actor: Sistema
Desencadenante: Un pedido está listo para ser entregado.

Flujo principal:

El sistema detecta repartidores disponibles y cercanos.

Asigna el pedido automáticamente.

Notifica al repartidor.
Resultado esperado: Pedido asignado al mejor candidato.

H13 – Notificaciones de pedido
Actor: Usuario
Desencadenante: Cambia el estado del pedido.

Flujo principal:

El sistema envía notificación al usuario en cada hito: confirmado, en preparación, en camino, entregado.
Resultado esperado: Usuario informado en tiempo real.

H14 – Calificación
Actor: Usuario
Desencadenante: Pedido entregado.

Flujo principal:

El usuario recibe solicitud para calificar restaurante y repartidor.

Asigna puntaje y comentarios.
Resultado esperado: Opinión registrada.

H15 – Cifrado de datos
Actor: Equipo de plataforma
Desencadenante: Implementación de seguridad.

Flujo principal:

Se configuran protocolos de cifrado TLS para datos en tránsito.

Se habilita cifrado en reposo en bases de datos.
Resultado esperado: Información protegida.

H16 – Autoescalado y caché
Actor: Equipo de plataforma
Desencadenante: Alta demanda.

Flujo principal:

El sistema detecta aumento de tráfico.

Se autoescala infraestructura y aplica caché.
Resultado esperado: Plataforma estable y rápida.

H17 – Monitoreo y alertas
Actor: Equipo de soporte
Desencadenante: Supervisar disponibilidad.

Flujo principal:

Configuran métricas y umbrales de disponibilidad.

El sistema envía alertas si el SLA está en riesgo.
Resultado esperado: SLA del 99.5% mensual cumplido.

H18 – Accesibilidad
Actor: Usuario con discapacidad
Desencadenante: Uso de lector de pantalla.

Flujo principal:

El usuario abre la app con lector de pantalla activo.

La app anuncia elementos y permite navegación accesible.
Resultado esperado: Experiencia inclusiva.

H19 – Acceso multi-dispositivo
Actor: Usuario
Desencadenante: El usuario quiere acceder desde distintos dispositivos.

Flujo principal:

El usuario inicia sesión desde móvil o web.

El sistema sincroniza la experiencia.
Resultado esperado: Acceso consistente desde cualquier dispositivo.

