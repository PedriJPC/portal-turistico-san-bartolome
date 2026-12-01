San Bartolomé: portal de turismo y cultura

Autor: [ Pedro Jorge ]
Centro: IES San Bartolomé
Proyecto: Portal de cultura de San Bartolomé.
1. ## Descripción del proyecto
El proyecto consiste en crear una aplicación web dedicada al turismo y la cultura del municipio de San Bartolomé

La página permite conocer los lugares más importantes del municipio. Además, incluye un mapa interactivo para localizar los diferentes puntos de interés y facilitar la visita a estos lugares

2. ## Arquitectura de los servicios desplegados
El proyecto utiliza Docker Compose para desplegar diferentes servicios que permiten ejecutar la aplicación web.

Los servicios utilizados son:
Servicio	Función	Puerto
Apache + PHP	Permite ejecutar la página web	8081
MySQL	Almacena los datos de la aplicación	3306
phpMyAdmin	Permite administrar la base de datos	8082
Redis	Servicio de almacenamiento en memoria	6379

3. ## Tema y extensiones utilizadas
CMS: WordPress.

Tema: [Nombre del tema instalado].

Extensión principal:

- Leaflet Map: permite incorporar mapas interactivos en WordPress.

Esta extensión permite mostrar mapas donde los usuarios pueden acercar, alejar y desplazarse para localizar los diferentes puntos de interés del municipio.

Esto se puede ver desde: 
- http://localhost:8081
- http://localhost:8082 (phpMyAdmin).

## Tecnologías utilizadas

- Docker y Docker Compose.
- WordPress.
- Apache.
- PHP.
- MySQL.
- phpMyAdmin.
- Redis.
- Git y GitHub.

## Requisitos del proyecto

Para ejecutar la aplicación se necesita:

- Tener Docker instalado.
- Tener Docker Compose disponible.
- Disponer de conexión a Internet para descargar las imágenes necesarias.
- Tener los puertos 8081 y 8082 libres.

Autoría
Proyecto realizado por [Pedro Jorge], alumno del IES San Bartolomé.

El objetivo del proyecto es desarrollar un portal web turístico y cultural para dar a conocer los lugares más representativos del municipio de San Bartolomé.