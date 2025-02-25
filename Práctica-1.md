# Práctica 1: Node.js

![Imagen tienda](https://github.com/dborja2021/LTAW-Practicas/blob/main/P1/wiki/Captura%20desde%202025-02-25%2014-14-58.png)

## Indice
- Documentación Técnica
    - Descripción General
    - Tecnologías Utilizadas
    - Estructura del Servidor
        -Configuración inicial
        - Manejo de solicitudes
        - Gestor de Errores
- Manual de Usuario
    - Requisitos
    - Pasos para Usar el Servidor
    - Solución de Problemas

## Documentación Técnica

### Descripción General

El archivo ```tienda.js``` es un servidor HTTP creado en Node.js que gestiona solicitudes de archivos estáticos desde un directorio público. Su función principal es servir la tienda online alojada en ```index.html``` y otros archivos estáticos.

### Tecnologías Utilizadas

- Node.js: Plataforma de ejecucucuión del servidor.
- Módulo ```http```: Manejo de solicitudes HTTP.
- Módulo ```fs```: Lectura de archivos del sistema.
- Módulo ```path```: Manejo de rutas de archivos.

### Estructura del Servidor

**1. Configuración inicial:**

- Define el puero de escucha (```8001```)
- Define el directorio público (```public```)
- Especifica los tipos MIME para archivos HTML, CSS e imágenes.

**2. Manejo de solicitudes**

- Si la solicitud es ```/```, sirve ```ìndex.htm```.
- Si se solicita otro archivo, lo busca en la carpeta ```public```.
- Si el archivo no existe, responde con ```404.html```.

**3. Gestor de Errores**
- Captura de errores de lectura de archivos.
- Responde con código ```404``` si el archivo no se encuentra.

## Manual de Usuario

### Requisitos
- Tener instalado **Node.js**.
- Contar con los archivos necesarios en la carpeta ```public``` (incluyendo ```index.html```)

### Pasos para Usar el Servidor
1. Abrir un terminal y ubicarse en el directorio donde está ```tienda.js```.
2. Ejecutarel siguiente comando:
```python
    node tienda.js
```
3. Abrir un navegador y acceeder a ```http://localhost:8001```.
4. Navegar por la tienda online y visualizar los productos.

### Solución de Problemas
- **Error "Address already in use"**: El puerto ```8001```ya está ocupado. Intente cambiarlo en ```tienda,js```.
- **Error 404 en la tienda**: Asegúrese de que ``ìndex.html```y los archivos están en la carpeta ```public```.
- **Servdor no responde**: Verifique que ```Node.js``` esté instalado y el archivo ```tienda.js```en la ubicación correcta.
