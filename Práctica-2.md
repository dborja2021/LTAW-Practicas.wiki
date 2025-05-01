# Práctica 2: Interacción cliente-servidor. Tienda mejorada

![Portada P2](https://github.com/dborja2021/LTAW-Practicas/blob/main/P2/wiki/Captura%20desde%202025-05-01%2014-26-52.png)

## Índice

- [Documentación Técnica](https://github.com/dborja2021/LTAW-Practicas/wiki/Pr%C3%A1ctica-2#documentaci%C3%B3n-t%C3%A9cnica)
    - [Descripción General](https://github.com/dborja2021/LTAW-Practicas/wiki/Pr%C3%A1ctica-2#descripci%C3%B3n-general)
    - [Estructura de Carpeta](https://github.com/dborja2021/LTAW-Practicas/wiki/Pr%C3%A1ctica-2#estructura-de-carpetas)
    - [Tecnologias Utilizadas](https://github.com/dborja2021/LTAW-Practicas/wiki/Pr%C3%A1ctica-2#tecnolog%C3%ADas-utilizadas)
    - [Estructura del Servidor](https://github.com/dborja2021/LTAW-Practicas/wiki/Pr%C3%A1ctica-2#estructura-del-servidor)
- [Manual de Usuario](https://github.com/dborja2021/LTAW-Practicas/wiki/Pr%C3%A1ctica-2#manual-de-usuario)
    - [Requisitos](https://github.com/dborja2021/LTAW-Practicas/wiki/Pr%C3%A1ctica-2#requisitos)
    - [Pasos para Usar el Servidor](https://github.com/dborja2021/LTAW-Practicas/wiki/Pr%C3%A1ctica-2#pasos-para-usar-el-servidor)
- [Mejoras](https://github.com/dborja2021/LTAW-Practicas/wiki/Pr%C3%A1ctica-2#mejoras)

## Documentación Técnica

### Descripción General

El archivo tienda.js es un servidor HTTP avanzado creado en Node.js que gestiona una tienda online completa con las siguientes funcionalidades:
   - Servicio de archivos  estáticos y dinámicos.
   - Sistema de autenticación de usuarios.
   - Carrito de compras persistente.
   - Procesamiento de pedidos.
   - Guarda los pedidos en la base de datos tienda.json.
   - Busqueda con autocompletado (NO FUNCIONA).

### Estructura de Carpetas

```
/P2
├── tienda.js          # Servidor principal
├── tienda.json        # Base de datos de la tienda (productos, usuarios, pedidos)
├── index.html         # Página principal
├── producto.html      # Página de detalle de producto
├── carrito.html       # Página del carrito de compras
├── procesar-pedido.html # Formulario de pago
├── confirmacion.html  # Página de confirmación de pedido
├── login.html         # Página de autenticación
├── 404.html           # Página de error
├── styles.css         # Estilos principales
├── session.js         # Gestión de sesiones
├── cart.js            # Lógica del carrito
├── search.js          # Búsqueda con autocompletado
├── images/            # Directorio de imágenes
│   ├── producto1.png
│   ├── producto2.png
│   ├── producto3.png
```

### Tecnologías Utilizadas

- Node.js: Plataforma de ejecucucuión del servidor.
- Módulo ```http```: Manejo de solicitudes HTTP.
- Módulo ```fs```: Lectura de archivos del sistema.
- Módulo ```path```: Manejo de rutas de archivos.
- LocalStorage: Para persistencia del carrito en el cliente.

### Estructura del Servidor

**1. Configuración inicial:**
- Puerto de escucha: 8001
- Directorio público: __dirname (directorio actual)
- Archivo JSON principal: tienda.json
- Mapeo de tipos MIME para archivos estáticos (HTML, CSS, JS, imágenes, JSON).

**2. Rutas principales:**
- **/tienda.json:** Devuelve el contenido del archivo JSON.
- **/productos**: Genera HTML dinámico con todos los productos.
- **/carrito.html**: Sirve el archivo estático del carrito.
- **/producto.html**: Maneja páginas de productos (con parámetros opcionales).
- **Archivos estáticos**: Sirve archivos como index.html, CSS, JS o imágenes desde el directorio público.

**3. Endpoints API**
- ```POST /guardar-pedido: Actualiza el archivo ```tienda.json```con nuevos pedidos.

**4. Manejo de Errores**
- Responde con ```404.html```si la ruta no existe.
- Errores 500 para fallos internos (lectura/escritura de archivos).
- Validación de datos endpoint POST.
 
## Manual de Usuario

### Requisitos
- Tener instalado **Node.js**.
- Contar con los archivos necesarios

### Pasos para Usar el Servidor
1. Abrir un terminal y ubicarse en el directorio donde está ```tienda.js```.
2. Ejecutarel siguiente comando:
```python
    node tienda.js
```
3. Abrir un navegador y acceeder a ```http://localhost:8001```.
4. Navegar por la tienda online. Funciones disponibles:
- Registro e inicio de sesión.
- Visualización de productos.
- Añadir productos al carrito.
- Confirmación de compra.

## Mejoras

- Para el Login a demás de pedir un usuario pide también una  contraseña.
- Se pueden añadir o eliminar productos del carrito.
- Los productos del carro se quedan guardados en el usuario al volver a abrir la sesión.
- Se ha añadido una página de confirmación del pedido.