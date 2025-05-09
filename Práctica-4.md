# Práctica 3: Home Chat

![Captura P4](https://github.com/dborja2021/LTAW-Practicas/blob/main/P4/wiki/Captura_P4.png)

## Índice

- [Documentación Técnica](https://github.com/dborja2021/LTAW-Practicas/wiki/Pr%C3%A1ctica-4#documentaci%C3%B3n-t%C3%A9cnica)
    - [Descripción General](https://github.com/dborja2021/LTAW-Practicas/wiki/Pr%C3%A1ctica-4#descripci%C3%B3n-general)
    - [Estructura de Carpetas](https://github.com/dborja2021/LTAW-Practicas/wiki/Pr%C3%A1ctica-4#estructura-de-carpetas)
    - [Tecnologías Utilizadas](https://github.com/dborja2021/LTAW-Practicas/wiki/Pr%C3%A1ctica-4#tecnolog%C3%ADas-utilizadas)
    - [Arquitectura del Sistema](https://github.com/dborja2021/LTAW-Practicas/wiki/Pr%C3%A1ctica-4#arquitectura-del-sistema)
- [Manual de Usuario](https://github.com/dborja2021/LTAW-Practicas/wiki/Pr%C3%A1ctica-4#manual-de-usuario)
    - [Requisitos](#requisitos)
    - [Instalación y Ejecución](#instalación-y-ejecución)
    - [Funcionalidades del Panel](#funcionalidades-del-panel)
    - [Solución de Problemas](#solución-de-problemas)
- [Mejoras Futuras](#mejoras-futuras)

## Documentación Técnica

### Descripción General

Esta aplicación es un panel de control para un servidor de chat desarrollado con Electron.js. Proporciona una interfaz gráfica para monitorear y gestionar el servidor, mostrando información del sistema, logs de actividad y permitiendo enviar mensajes de prueba.

### Estructura de Carpetas
```
/P4
├── main.js
├── preload.js
├── renderer.js
├── index.html
├── package.json
├── assets
│ ├── styles.css
├── /server
│ ├── server.js (asumido por la estructura)
├── /public
│ ├── chat.html
│ ├── client.js
│ ├── styles.css
│ ├── /sound
| | ├── receive.mp3
```
### Tecnologías Utilizadas

- **Electron.js**: Framework para crear aplicaciones de escritorio multiplataforma con JavaScript, HTML y CSS.
- **Node.js**: Entorno de ejecución para el backend.
- **IPC (Inter-Process Communication)**: Comunicación entre procesos principal y renderer.
- **HTML/CSS/JavaScript**: Para la interfaz de usuario del panel.

### Arquitectura del Sistema

**1. Proceso Principal (main.js):**
- Gestiona la ventana principal de Electron
- Inicia el servidor de chat como proceso hijo
- Maneja la comunicación IPC con el proceso renderer
- Proporciona la dirección IP local para conexiones

**2. Preload (preload.js):**
- Expone API segura entre el proceso principal y el renderer
- Proporciona versiones de Node, Chrome y Electron
- Maneja eventos de logs del servidor

**3. Renderer (renderer.js):**
- Muestra información del sistema y logs
- Proporciona funcionalidad para copiar la URL del servidor
- Permite enviar mensajes de prueba al servidor

**4. Flujo de Comunicación:**
- El proceso principal inicia el servidor como proceso hijo
- Los logs del servidor se capturan y envían al renderer via IPC
- Los mensajes de prueba se envían al servidor via stdin

## Manual de Usuario

### Requisitos

- Node.js instalado (v16 o superior)
- Navegador Chromium (incluido en Electron)
- Módulos npm: `electron`, `express`, `socket.io`

### Instalación y Ejecución

1. Instalar dependencias:
```bash
npm install
```

2.Ejecutar la aplicación:
```bash
npm start
```
### Funcionalidades del Panel

1.Información del Sistema:
    - Muestra versiones de Node.js, Electron y Chrome

2.URL para Clientes:
    - Muestra la dirección IP y puerto del servidor

2. Mensaje de Prueba:
    - Botón para enviar un mensaje de prueba al servidor

### Solución de Problemas
- Servidor no inicia: Verificar que server/server.js existe y tiene los permisos correctos
- No se muestran logs: Verificar que el servidor esté escribiendo a stdout
- Error al copiar URL: Usar el fallback de selección manual (Ctrl+C)
- Problemas de GPU: Ejecutar con ELECTRON_DISABLE_GPU=1

### Mejoras
1. Interfaz mejorada
2. Botón para copiar la URL al portapapeles