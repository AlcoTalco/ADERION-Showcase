<a name="readme-top"></a>

<div align="center">

[![Contribuidores](https://img.shields.io/github/contributors/AlcoTalco/ADERION-Showcase?style=for-the-badge&color=2980b9)](https://github.com/AlcoTalco/ADERION-Showcase/graphs/contributors)
[![Forks](https://img.shields.io/github/forks/AlcoTalco/ADERION-Showcase?style=for-the-badge&color=64748b)](https://github.com/AlcoTalco/ADERION-Showcase/forks)
[![Estrellas](https://img.shields.io/github/stars/AlcoTalco/ADERION-Showcase?style=for-the-badge&color=eab308)](https://github.com/AlcoTalco/ADERION-Showcase/stargazers)
[![Issues](https://img.shields.io/github/issues/AlcoTalco/ADERION-Showcase?style=for-the-badge&color=64748b)](https://github.com/AlcoTalco/ADERION-Showcase/issues)

<a href="https://github.com/AlcoTalco/ADERION-Showcase"><img width="230" src="./assets/logo.jpg" alt="ADERION" /></a>

# ADERION

Una exploración sobre cómo construir una inteligencia artificial más confiable.

[Reportar error](https://github.com/AlcoTalco/ADERION-Showcase/issues) · [Sugerir algo](https://github.com/AlcoTalco/ADERION-Showcase/issues)

</div>

<details>
<summary>Tabla de contenidos</summary>

- [¿Por qué nació?](#por-qué-nació)
- [Características principales](#características-principales)
  - [Capturas de pantalla](#capturas-de-pantalla)
- [Arquitectura](#arquitectura)
- [Estado del proyecto](#estado-del-proyecto)
- [Contribuir al proyecto](#contribuir-al-proyecto)
- [Stack tecnológico](#stack-tecnológico)

</details>

## ¿Por qué nació?

¿Por qué a los chatbots les cuesta reconocer cuándo no saben algo? ¿Por qué pueden procesar tanta información, pero a veces tienen dificultades para filtrar lo importante? ¿Por qué su memoria funciona tan diferente a la nuestra?

De esas preguntas nació ADERION. Me interesa entender cómo podemos mejorar el comportamiento de la inteligencia artificial desde la arquitectura que rodea al modelo y cómo podemos aprovechar sus capacidades al interactuar con nuestro entorno.

## Características principales

- **Contexto** — El prototipo observa ventanas y pantalla con permiso del usuario.
- **Confiabilidad** — Distingue entre información observada, inferida y desconocida.
- **Autonomía controlada** — Las acciones admitidas se planifican, requieren autorización y cuentan con verificación del resultado.
- **Memoria** — Me interesa explorar cómo conservar información relevante a lo largo del tiempo. Es una línea de investigación y evolución del proyecto.

### Capturas de pantalla

![Vista inicial de la aplicación de escritorio instalada](./assets/aderion-sin-puntero.png)

*Captura de la aplicación de escritorio en desarrollo, editada para eliminar el cursor.*

<p align="right">(<a href="#readme-top">volver arriba</a>)</p>

## Arquitectura

```mermaid
flowchart TD
  A[Usuario] --> B[Contexto con permiso]
  B --> C[Interpretación del modelo]
  C --> D[Plan y autorización]
  D --> E[Ejecución y verificación]
```

La aplicación de Windows utiliza un núcleo independiente de la plataforma, un conector de observación y ejecución, y una puerta de acceso al modelo. El diseño mantiene las operaciones y la autoridad fuera de las respuestas libres del modelo.

## Estado del proyecto

ADERION es un proyecto personal en desarrollo. Esta presentación pública contiene una descripción de sus motivaciones, arquitectura a alto nivel y evidencia visual del prototipo. Su código fuente, historial y documentación de desarrollo permanecen privados. La memoria a largo plazo forma parte de lo que quiero seguir explorando.

<p align="right">(<a href="#readme-top">volver arriba</a>)</p>

## Contribuir al proyecto

Puedes compartir preguntas, sugerencias e ideas en los issues. El desarrollo interno de ADERION sigue siendo privado. [Abrir un issue](https://github.com/AlcoTalco/ADERION-Showcase/issues).

## Stack tecnológico

| Tecnología | Uso |
|---|---|
| C# y .NET 9 | Núcleo y coordinación |
| WPF | Aplicación de escritorio de Windows |
| Modelos de lenguaje | Interpretación del contexto y la intención |

<p align="right">(<a href="#readme-top">volver arriba</a>)</p>
