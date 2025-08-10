# iMAT_Project_Fundamentos_Sistemas_Operativos

**Autores:**  
Bertrán Vidal Campos  
Javier Mendoza Guerrero  

**Asignatura:** Fundamentos de los sistemas operativos – 2º curso  
**Grado:** Ingeniería Matemática e Inteligencia Artificial

---

## Contenido

1. Introducción  
2. Instalación de paquetes en Alpine Linux  
3. Script Bash para repositorio y despliegue  
4. Mejoras del proyecto  
5. Script para descarga y procesamiento de datos  
6. Peticiones desde Python  
7. Despliegue en la nube  

---

## 1. Introducción

Este proyecto despliega una aplicación Flask dentro de un entorno virtual en Alpine Linux. Ofrece servicios para análisis y visualización de datos, incluyendo estadísticas, exploración y mapas interactivos. Se aplican conceptos de configuración de máquinas virtuales, instalación de dependencias, creación de entornos virtuales y automatización con scripts Bash. Además, se realiza el despliegue en un servidor en la nube, con seguridad SSH para acceso remoto y optimización de usabilidad.

---

## 2. Instalación de paquetes en Alpine Linux

Se desarrolla un script Bash que verifica e instala paquetes esenciales (python3, git, nano, sudo, bash, gcc, entre otros) usando `apk`. Además, configura permisos sudo para usuarios no root, asegurando un entorno preparado para el proyecto.

---

## 3. Script Bash para repositorio y despliegue

Se crea un script para clonar el repositorio, configurar un entorno virtual, instalar dependencias desde `requirements.txt` y ejecutar la aplicación Flask. Se analizaron los módulos para identificar librerías necesarias, evitando conflictos en Alpine Linux. La ejecución finaliza con el arranque del servidor web.

---

## 4. Mejoras del proyecto

Se recomienda mejorar la documentación con guías claras de instalación, estructura y uso. También incluir manejo de errores en scripts clave mediante bloques try-except para robustez, capturando fallos en carga de archivos o generación de mapas, y proporcionando mensajes claros para facilitar el mantenimiento y colaboración.

---

## 5. Script para descarga y procesamiento de datos

Se automatiza la descarga y descompresión del dataset Gowalla, extrayendo columnas específicas para crear archivos generales y por ciudad. Se calculan estadísticas de usuarios, lugares e interacciones en meses concretos. Para ciudades seleccionadas se generan mapas generales e individuales, almacenándolos para visualización en Flask. También se crea un script en Python para identificar los 5 usuarios más activos y generar sus mapas individuales.

---

## 6. Peticiones desde Python

Se automatizan peticiones POST al servicio Flask con combinaciones de tamaños de entrenamiento y prueba, para entrenar modelos de machine learning. Cada ejecución genera imágenes de resultados que se descargan y guardan con nombres identificativos, facilitando la evaluación sin intervención manual.

---

## 7. Despliegue en la nube

Se genera un par de claves SSH para conexión segura desde Ubuntu a una máquina virtual en Google Cloud, configurando acceso remoto. Se transfiere el proyecto usando WinSCP y se ajusta el `requirements.txt` para evitar conflictos en esta instancia. Finalmente, se ejecutan los scripts de despliegue, logrando poner en marcha la aplicación Flask en la nube con acceso remoto y mapas funcionales.
