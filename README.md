# Proyecto DevOps con GitHub

## Descripción del proyecto
Este proyecto es una simulación de un flujo básico de DevOps utilizando Git y GitHub. Representa el desarrollo, mantenimiento y despliegue de un sitio web estático mediante scripts locales y control de versiones, preparándolo para una futura integración en la nube.

## Objetivo
El objetivo principal de esta actividad es aplicar buenas prácticas de control de versiones, administrar un repositorio, trabajar con ramas (branches) y simular un flujo de despliegue automatizado sin utilizar, por el momento, servicios en la nube.

## Estructura del repositorio
El proyecto cuenta con la siguiente estructura de directorios y archivos:
- `src/`: Contiene el código fuente del sitio web (`index.html` y `styles.css`).
- `scripts/`: Almacena el script de despliegue simulado (`deploy.sh`).
- `README.md`: Archivo de documentación general del proyecto.
- `.gitignore`: Archivos y carpetas que son ignorados por Git.

## Flujo de trabajo utilizado
Se utilizó un flujo de trabajo colaborativo basado en ramas:
1. Se inició con una rama principal (`main`) con la estructura base y el primer commit.
2. Se simuló el paso a producción mediante un script ejecutable en bash.
3. Se creó una rama paralela (`feature-update`) para desarrollar y aislar nuevas características sin romper el código original.
4. Los cambios se guardaron utilizando commits descriptivos y se sincronizaron con el repositorio remoto en GitHub.

## Comandos Git principales
Durante la realización de esta práctica se utilizaron los siguientes comandos clave:
- `git config`: Para configurar las credenciales de usuario.
- `git clone`: Para clonar el repositorio remoto al entorno local.
- `git add .`: Para pasar los archivos modificados al área de preparación (staging).
- `git commit -m "mensaje"`: Para registrar los cambios en el historial local.
- `git push origin [rama]`: Para enviar los commits locales a GitHub.
- `git checkout -b [rama]`: Para crear y movernos inmediatamente a una nueva rama.