---
layout: post
title: "Domingo negro de la ciberseguridad"
excerpt: "Varios actores de amenaza aseguran haber vulnerado sistemas sensibles del Estado venezolano, entre ellos el SAIME y el Ministerio de Ciencia y Tecnología."
permalink: /noticias/2026-11-29-domingo-negro-ciberseguridad/
date:   2026-11-29 13:30:00 -0400
type: Alerta
subtype: Aviso de seguridad
topics: ["Ciberseguridad y protección de datos", "Datos personales"]
lang: es
image: /res/post_img/2026-11-29-domingo-negro-ciberseguridad.png
image_alt: "Alerta de VE sin Filtro del 29 de noviembre de 2026: Domingo negro de la ciberseguridad. Alegan hackeos al SAIME, MinCyT e instancias del SIGESP. A la derecha, muestra de huellas dactilares publicada por el actor de amenaza, anonimizada por VE sin Filtro"
image_width: 1600
image_height: 840
---
> Información en desarrollo

Tras varios incidentes de seguridad y filtraciones recientes en instituciones venezolanas, este domingo 29 de noviembre se está convirtiendo en un domingo negro para la ciberseguridad y los datos de los venezolanos.

## Presunto hackeo al SAIME

Un actor de amenaza asegura haber accedido a múltiples sistemas del SAIME y haber cifrado bases de datos clave de la institución, en un aparente ataque de ransomware. Exige el pago de un rescate y amenaza con publicar los datos biométricos de todos los venezolanos si no lo recibe.

Las bases de datos y los documentos cifrados no podrían usarse hasta obtener la llave de cifrado del actor de amenaza, a cambio del pago, o hasta que sean reemplazados por un respaldo no afectado por el ataque.

Esto se conoció a las 4:50 a. m., hora de Venezuela, en un canal del actor de amenaza, que dio un plazo de 15 días para ser contactado antes de empezar a publicar los datos:

> DE NO COMUNICARSE CON NOSTROS EN LOS PROXIMOS 15 DIAS SE COMENZARA A PUBLICAR LA INFORMACION DE LOS DATOS BIOMETRICOS DE TODOS LOS VENEZOLANOS (sic)

Como prueba, publicó una muestra que incluye varias huellas dactilares e información verosímil sobre la infraestructura de servidores y sistemas del SAIME.

![Cuadrícula de archivos de imágenes de huellas dactilares, pixeladas y agrupadas con recuadros de colores en juegos de 10 huellas por persona. Muestra publicada por el actor de amenaza, anonimizada y agrupada por VE sin Filtro](/res/post_img/2026-11-29/muestra-huellas-saime.png)

**Actualización (30 de noviembre):** la muestra publicada por el actor de amenaza correspondería a juegos completos de las 10 huellas dactilares de cada persona. El actor de amenaza también asegura tener acceso a la información de casi 2 millones de pasaportes y a registros de movimientos migratorios, que incluirían:

- Pasaporte
- Fecha
- Vuelos
- Origen y destino
- Puerto de entrada o salida

![Tabla de registros de movimientos migratorios con entradas y salidas por el aeropuerto de Maiquetía, fechas, vuelos y aerolíneas; los datos de identidad están difuminados. Muestra publicada por el actor de amenaza, anonimizada por VE sin Filtro](/res/post_img/2026-11-29/muestra-movimientos-migratorios.png)

La muestra solo incluye entradas y salidas de 2005, pero llama la atención que identifica el aeropuerto de Maiquetía como «Aeropuerto Internacional Simón Bolívar de Maiquetía *Viejo*».

De confirmarse, estaríamos ante una de las exposiciones de datos más graves registradas en Venezuela. El SAIME concentra datos de identidad y migración de los venezolanos: cédulas, pasaportes, huellas, fotos y entradas y salidas del país.

- **El daño sería permanente.** A diferencia de las contraseñas filtradas, que se pueden cambiar, las huellas dactilares son permanentes. Quien tenga el juego completo de huellas de una persona lo tendrá de por vida, en un país donde la huella se usa para autenticar pagos, trámites y otros procesos de verificación de identidad.
- **Afectaría a toda la población.** La amenaza no es contra un grupo de usuarios de un servicio, sino, potencialmente, contra los datos biométricos de todos los venezolanos, incluidos quienes viven fuera del país, si se confirma que esa es la escala.
- **Facilitaría el fraude y la suplantación de identidad** a gran escala, dentro y fuera de Venezuela, con los datos de, potencialmente, casi todos los venezolanos: huellas, fotos y documentos de identidad, como cédulas y pasaportes.
- **Pondría a personas en riesgo.** Los movimientos migratorios permiten reconstruir cuándo y por dónde entró o salió alguien del país, además de su origen y destino. En manos de terceros, esto implica una vulneración de la privacidad que, además, puede exponer especialmente a personas que han huido de abusadores, de acoso y de otras situaciones de riesgo.

El Estado venezolano tiene la responsabilidad de proteger los datos de sus ciudadanos, y de informar con transparencia qué ocurrió y qué datos están comprometidos. Lamentablemente, ante graves filtraciones en el pasado no ha actuado de manera transparente ni responsable.

En este ataque también parecen haber sido comprometidos sistemas de la empresa **Ex-Clé.** Los atacantes también enumeraron múltiples sistemas relacionados con la plataforma **Biopago,** pero se desconoce si fueron vulnerados.

## Sistemas administrativos de alcaldías y fundaciones del Estado

El mismo actor de amenaza desfiguró (*defacement*) las páginas de varias instancias de **SIGESP**, un software de administración y contabilidad usado por instituciones de la administración pública. El actor de amenaza lo hizo público a las 00:08 del domingo.

Los sitios desfigurados incluyen:

- sigesp.sigat.net
- gran-sabana.sigatplus.net
- alcaldiaccs.sigatplus.net

![Página desfigurada con el mensaje «SAIME ha sido cifrado». Captura del sitio alcaldiaccs.sigatplus.net (SIGESP)](/res/post_img/2026-11-29/captura-sigesp-alcaldiaccs.png)

Los hackers aseguran tener acceso a bases de datos de:

- Fundación del Niño
- Alcaldía de Caracas (municipio Libertador)
- Alcaldía del municipio Gran Sabana

## Llaves de firma electrónica extraídas al Centro de Seguridad Informática y Certificación Electrónica

Un actor de amenaza distinto asegura haber obtenido del Centro de Seguridad Informática y Certificación Electrónica llaves criptográficas usadas para firmar electrónicamente documentos, como apostillas, legalizaciones y certificados oficiales, además de firmar código. No hemos podido confirmar esta afirmación, y no está claro su alcance ni cuáles firmas electrónicas estarían comprometidas.

Esta institución es parte de la Fundación Instituto de Ingeniería, adscrita al Ministerio del Poder Popular para Ciencia y Tecnología (MinCyT).

## Datos de empleados del MinCyT y sus familiares

Otro actor de amenaza, posiblemente relacionado con el anterior, publicó datos personales de aproximadamente 15 mil personas, extraídos de sistemas del MinCyT. De forma preliminar, los datos parecen genuinos y probablemente están relacionados con el plan de salud de los empleados del ministerio y sus familiares.
