# Práctica 3: Chat
![Captura P·](https://github.com/dborja2021/LTAW-Practicas/blob/main/P3/wiki/P3.png)

## Índice

- [Documentación Técnica](https://github.com/dborja2021/LTAW-Practicas/wiki/Pr%C3%A1ctica-3#documentaci%C3%B3n-t%C3%A9cnica)
    - [Descripción General](https://github.com/dborja2021/LTAW-Practicas/wiki/Pr%C3%A1ctica-3#descripci%C3%B3n-general)
    - [Estructura de Carpeta](https://github.com/dborja2021/LTAW-Practicas/wiki/Pr%C3%A1ctica-3#estructura-de-carpetas)
    - [Tecnologias Utilizadas](https://github.com/dborja2021/LTAW-Practicas/wiki/Pr%C3%A1ctica-3#tecnolog%C3%ADas-utilizadas)
    - [Estructura del Servidor](https://github.com/dborja2021/LTAW-Practicas/wiki/Pr%C3%A1ctica-3#estructura-del-servidor)
- [Manual de Usuario](https://github.com/dborja2021/LTAW-Practicas/wiki/Pr%C3%A1ctica-3#manual-de-usuario)
    - [Requisitos](https://github.com/dborja2021/LTAW-Practicas/wiki/Pr%C3%A1ctica-3#requisitos)
    - [Pasos para Usar el Servidor](https://github.com/dborja2021/LTAW-Practicas/wiki/Pr%C3%A1ctica-3#pasos-para-usar-el-servidor)
    - [Comandos](https://github.com/dborja2021/LTAW-Practicas/wiki/Pr%C3%A1ctica-3#comandos-disponibles) 
    -[Solución de Problemas](https://github.com/dborja2021/LTAW-Practicas/wiki/Pr%C3%A1ctica-3#soluci%C3%B3n-de-problemas)
- [Mejoras](https://github.com/dborja2021/LTAW-Practicas/wiki/Pr%C3%A1ctica-3#mejoras)

## Documentación Técnica

### Descripción General

Esta aplicación es un chat en tiempo real desarrollado con Node.js y Socket.IO que permite a múltiples usuarios comunicarse a través de un navegador web. El servidor gestiona las conexiones, mensajes y comandos especiales, mientras que el cliente proporciona una interfaz intuitiva para la interacción.

### Estructura de Carpetas
```
/P3
├── server.js
├── README.md
├── package-lock.json
├── package.json
├── public
│   ├── index.html
|   ├── client.js
|   ├── styles.css
│   ├── sounds
│   │   ├── receive.mp3
```

### Tecnologías Utilizadas

- Node.js: Plataforma de ejecucucuión del servidor.
- Express: Framework para el servidor web.
- Socket.IO: Biblioteca para comunicación bidireccional en tiempo real.
- HTML/CSS/JavaScript: Para la interfaz de usuario del cliente.

### Estructura del Servidor

**1. Configuración inicial:**

- Define el puero de escucha (```3000```)
- Servidor HTTP creado con Express y Socket.IO

**2. Gestión de conexiones**

- Registro de nicknames y usuarios conectados
- Contador de usuarios en tiempo real
- Mensajes de bienvenida y notificaciones de conexión/desconexión

**3. Manejo de mensajes**
- Procesamiento de mensajes normales (reenviados a todos)
- Procesamiento de comandos especiales (respuesta privada)

**4. Eventos principales**
- ```connection```: Nuevo cliente conectado
- ```chatMessage```: Recepción de menajes
- ```dissconect```: Cliente desconectado

### Flujo de comunicación
1. Cliente se conecta al servidor
2. Servidor solicita nickname
3. Mensajes normales se envían a todos los usuarios
4. Comandos (que comienzan con /) se procesan privadamente
5. Eventos de conexión/desconexión se notifican a todos

## Manual de Usuario

### Requisitos
- Navegador web moderno (Chrome, Firefox, Edge)
- Tener instalado **Node.js**
- Tener instalados los **módulos necesarios** (express, http, socket.io, colors)

### Pasos para Usar el Servidor
1. Abrir un terminal y ubicarse en el directorio donde está ```server.js```.
2. Iniciar el servidor con el comando:
```python
    node server.js
```
3. Abrir el cliente en un navegador mediente ```http://localhost:3000```.
4. Establecer el nickname que se solicita mediante un prompt
5. Escribir en el camppo de texto y presionar Enter o el botón "Enviar" para enviar mensajes.
6. Escribir comandos que comienzan con / (ver sección siguiente).

### Comandos Disponibles
Comando	Descripción	Ejemplo
/help	Muestra todos los comandos disponibles
/list	Muestra número y lista de usuarios conectados
/hello	Recibe un saludo del servidor
/date	Muestra la fecha y hora actual
/color	Cambia el color de tus mensajes

| Comando  |              Descripción                      | 
|----------|-----------------------------------------------|
|  /help   | Muestra todos los comandos disponibles        |
|  /list   | Muestra número y lista de usuarios conectados | 
|  /hello  | Recibe un saludo del servidor                 | 
| /date    | Muestra la fecha y hora actual                |
| /color   | Cambia el color de tus mensajes               |

### Solución de Problemas
- **Error de conexión**: Verificar que el servidor esté ejecutándose (node server.js)
- **Nickname no aceptado**: Asegurarse de introducir un nickname válido (no vacío)
- **Comandos no funcionan**: Verificar que comienzan con / y están escritos correctamente
- **Sonidos no funcionan**: Verificar que el navegador no bloquea la reproducción automática

## Mejoras

- Sistema de nicknames personalizados:
    - Los usuarios pueden establecer su propio nickname al conectarse
    - Los nicknames se muestran junto a cada mensaje
- Contador de usuarios conectados
- Sistema de colores personalizados:
    - Comando /color para cambiar el color de los mensajes
- Sistema de sonidos:
    - Sonido al recibir mensajes nuevos
    - Botón para activar/desactivar sonidos
- Mejoras de interfaz:
    - Estilos diferenciados para mensajes propios y ajenos
    - Indicadores visuales para mensajes del sistema
    - Indicador usuario escribiendo
    - Diseño responsive que funciona en móviles