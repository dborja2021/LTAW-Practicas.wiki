# Práctica 1: Node.js

![Imagen tienda](https://github.com/dborja2021/LTAW-Practicas/blob/main/P1/wiki/Captura%20desde%202025-02-25%2014-14-58.png)

## Índice

- [Documentación Técnica](https://github.com/dborja2021/LTAW-Practicas/wiki/Pr%C3%A1ctica-1#documentaci%C3%B3n-t%C3%A9cnica)
    - [Descripción General](https://github.com/dborja2021/LTAW-Practicas/wiki/Pr%C3%A1ctica-1#descripci%C3%B3n-general)
    - [Estructura de Carpeta](https://github.com/dborja2021/LTAW-Practicas/wiki/Pr%C3%A1ctica-1#descripci%C3%B3n-general)
    - [Tecnologias Utilizadas](https://github.com/dborja2021/LTAW-Practicas/wiki/Pr%C3%A1ctica-1#tecnolog%C3%ADas-utilizadas)
    - [Estructura del Servidor](https://github.com/dborja2021/LTAW-Practicas/wiki/Pr%C3%A1ctica-1#estructura-del-servidor)
- [Manual de Usuario](https://github.com/dborja2021/LTAW-Practicas/wiki/Pr%C3%A1ctica-1#manual-de-usuario)
    - [Requisitos](https://github.com/dborja2021/LTAW-Practicas/wiki/Pr%C3%A1ctica-1#requisitos)
    - [Pasos para Usar el Servidor](https://github.com/dborja2021/LTAW-Practicas/wiki/Pr%C3%A1ctica-1#pasos-para-usar-el-servidor)
    - [Solución de Problemas](https://github.com/dborja2021/LTAW-Practicas/wiki/Pr%C3%A1ctica-1#soluci%C3%B3n-de-problemas)
- [Mejoras](https://github.com/dborja2021/LTAW-Practicas/wiki/Pr%C3%A1ctica-1#mejoras)
## Documentación Técnica

### Descripción General

El archivo ```tienda.js``` es un servidor HTTP creado en Node.js que gestiona solicitudes de archivos estáticos desde un directorio público. Su función principal es servir la tienda online alojada en ```index.html``` y otros archivos estáticos.

### Estructura de Carpetas
```
/P1
├── tienda.js
├── public
│   ├── index.html
|   ├── producto1.html
|   ├── producto2.html
|   ├── producto3.html
|   ├── 404.html
│   ├── styles.css
|   ├── favicon.ico
│   ├── images
│   │   ├── producto1.png
│   │   ├── producto2.png
│   │   ├── producto3.png
│   ├── 404.html

```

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

## Mejoras

- Se ha añadido favicon.ico
- Al colocar el cursor sobre la imagen de un producto en la página principal esta se aumenta ligeramente, dando un aspecto más dinámico.