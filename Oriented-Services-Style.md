# Estilo Arquitectónico Orientado a Servicios
[![made-with-Markdown](https://img.shields.io/badge/Made%20with-Markdown-1f425f.svg)](http://github.com)

## Fundamentos

> La arquitectura basada en servicios, es considerada un punto intermedio entre la arquitectura orientada a servicios y los microservicios

Las arquitecturas distribuidas suelen presentar un desacoplamiento a nivel de componentes; consideramos el siguiente conjunto de estilos de arquitectura, comenzando por la arquitectura basada en servicios que se muestra a continuación

![image](https://user-images.githubusercontent.com/38108783/140975442-ed6c0afd-1e62-4c5a-8748-ac9074f6ac34.png)
<br>**_Figura 1.1: Esquema arquitectura basada en servicios_**

<br>Aunque los servicios individuales modelan el aislamiento común en los microservicios, la arquitectura sigue utilizando una única base de datos relacional, lo que hace que su arquitectura tenga una puntuación cuántica de uno.
Cuando nos referimos a la arquitectura basada en servicios, no nos referimos a una arquitectura genérica basada en servicios, sino a un estilo específico de arquitectura híbrida que sigue una estructura distribuida en macro capas que consiste en una interfaz de usuario desplegada por separado, servicios remotos de granularidad gruesa desplegados por separado y una base de datos monolítica.

### Beneficios

Las arquitecturas basadas en servicios son objetivos comunes cuando se reestructuran las arquitecturas monolíticas, ya que permiten la descomposición sin alterar los esquemas de las bases de datos y los puntos de integración existentes. En el capítulo 5 se tratan los patrones de descomposición.