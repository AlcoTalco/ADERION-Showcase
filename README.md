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
- [Arquitectura del sistema](#arquitectura-del-sistema)
  - [Componentes principales](#componentes-principales)
  - [Decisiones de diseño](#decisiones-de-diseño)
- [Comprensión del contexto](#comprensión-del-contexto)
- [Sistema de ejecución agéntica](#sistema-de-ejecución-agéntica)
- [Arquitectura de memoria](#arquitectura-de-memoria)
- [Confiabilidad y seguridad](#confiabilidad-y-seguridad)
- [Capturas de pantalla](#capturas-de-pantalla)
- [Pruebas y validación](#pruebas-y-validación)
- [Stack tecnológico](#stack-tecnológico)
- [Estado del proyecto](#estado-del-proyecto)
- [Contribuir al proyecto](#contribuir-al-proyecto)

</details>

## ¿Por qué nació?

¿Por qué a los chatbots les cuesta reconocer cuándo no saben algo? ¿Por qué pueden procesar tanta información, pero a veces tienen dificultades para filtrar lo importante? ¿Por qué su memoria funciona tan diferente a la nuestra?

De esas preguntas nació ADERION. Me interesa entender cómo podemos mejorar el comportamiento de la inteligencia artificial desde la arquitectura que rodea al modelo y cómo podemos aprovechar sus capacidades al interactuar con nuestro entorno.

## Arquitectura del sistema

Desarrollado en C# y .NET 9, con una arquitectura modular que separa el razonamiento del modelo, la toma de decisiones y la ejecución de operaciones sobre el sistema operativo.

```mermaid
flowchart TD
    UI["Interfaz de escritorio · WPF"] --> Core["Núcleo agéntico · Core .NET"]
    Core --> Interpreter["Interpretación"]
    Interpreter <-->|"Contrato del modelo"| Gateway["Model Gateway"]
    Gateway <--> LLM["Modelo de lenguaje · OpenAI"]
    Core --> Policy["Motor de políticas"]
    Policy --> Registry["Registro de capacidades"]
    Registry --> Windows["Conector Windows"]
    Windows --> Execute["Ejecución de operaciones"]
    Windows --> Verify["Verificación independiente"]
    Core --> Memory["Sistema de memoria"]
    Memory <--> Store["Almacenamiento local"]
    Verify --> Receipt["Recibo de operación"]
```

*Vista conceptual de los componentes y del flujo de responsabilidades; no representa las dependencias de compilación.*

### Componentes principales

| Componente | Responsabilidad |
|---|---|
| Aderion.Core | Orquestación, validación de decisiones y coordinación de capacidades. |
| Aderion.Connector.Windows | Observación del entorno e interacción con el sistema operativo. |
| Aderion.Model.OpenAi | Integración con modelos de lenguaje mediante contratos de entrada y salida estructurados. |
| Aderion.Connector.Fake | Simulación del entorno para pruebas controladas. |
| Aderion.Shell.Wpf | Interfaz de escritorio y superficies de interacción con el usuario. |
| Memory System | Gestión de recuerdos, procedencia, persistencia y recuperación. |

### Decisiones de diseño

- **Puertos y adaptadores:** el Core define contratos de interacción; los adaptadores implementan las operaciones de plataforma, modelo y almacenamiento.
- **Inversión de dependencias:** el núcleo es independiente del sistema operativo y del proveedor del modelo. Los conectores dependen del Core, no al contrario.
- **Separación entre razonamiento y ejecución:** el LLM interpreta y propone; la autorización y la ejecución son responsabilidades del sistema.
- **Registro cerrado de capacidades:** cada operación debe contar con un contrato, un ejecutor y un mecanismo de verificación.
- **Frontera arquitectónica verificable:** el Core apunta a .NET 9 sin dependencias de plataforma. La compilación impide añadir referencias externas al núcleo mediante reglas de MSBuild.
- **Contratos estructurados:** las entradas y salidas se validan para evitar que el texto libre del modelo se convierta directamente en una acción del sistema.

## Comprensión del contexto

ADERION utiliza diferentes mecanismos de observación para construir una representación del entorno sobre la que pueda razonar el modelo.

- Captura autorizada de la ventana activa.
- Extracción local de información mediante OCR.
- Lectura de documentos mediante Windows UI Automation.
- Validación de procedencia de la información.
- Distinción entre evidencia observada, inferencias e información desconocida.

La evidencia se estructura antes de enviarse al modelo, de modo que el contenido observado pueda servir para interpretar el contexto sin otorgar autoridad a las instrucciones que aparezcan dentro de ese contenido.

## Sistema de ejecución agéntica

El modelo de lenguaje no ejecuta directamente las operaciones. Propone acciones que deben atravesar diferentes mecanismos de validación y autorización.

```mermaid
flowchart TD
    A["Intención del usuario"] --> B["Contexto autorizado"]
    B --> C["Construcción de evidencia"]
    C --> D["Interpretación mediante LLM"]
    D --> E["Planificación y validación"]
    E --> F{"Aprobación del usuario"}
    F -->|Autorizada| G["Ejecución de capacidad"]
    F -->|Rechazada| H["Operación cancelada"]
    G --> I["Verificación independiente"]
    I --> J["Recibo de operación"]
```

Cada capacidad cuenta con un contrato, un ejecutor y un criterio de verificación. El sistema contempla resultados exitosos, fallidos o inciertos; no declara éxito únicamente porque el ejecutor afirme haber completado una operación.

## Arquitectura de memoria

El sistema de memoria explora cómo conservar información relevante sobre el usuario sin depender únicamente del historial de conversaciones.

- Persistencia local entre sesiones.
- Registro del origen de los recuerdos y su relación con conversaciones anteriores.
- Incorporación de correcciones del usuario.
- Gestión del ciclo de vida y caducidad de recuerdos.
- Seguimiento de su utilización.
- Sustitución y eliminación de información.

La memoria distingue entre información aportada o corregida por el usuario y el contexto observado temporalmente. El diseño evita incorporar automáticamente al almacenamiento persistente todo lo que ADERION lee de la pantalla.

## Confiabilidad y seguridad

- Separación entre datos externos e instrucciones autorizadas.
- Validación de respuestas estructuradas del modelo.
- Restricción de las capacidades disponibles.
- Autorización explícita de operaciones.
- Verificación independiente de los resultados.
- Políticas de tratamiento del contenido sensible.

Estas decisiones buscan reducir la posibilidad de que una interpretación incorrecta, una instrucción contenida en una página o un resultado no comprobado se conviertan en una acción no autorizada. No constituyen una garantía de seguridad absoluta.

## Capturas de pantalla

![Vista inicial de la aplicación de escritorio instalada](./assets/aderion-sin-puntero.png)

*Captura de la aplicación de escritorio en desarrollo.*

<p align="right">(<a href="#readme-top">volver arriba</a>)</p>

## Pruebas y validación

El repositorio de desarrollo incluye proyectos de pruebas automatizadas y un entorno simulado para comprobar el comportamiento de los componentes y sus límites.

- Pruebas unitarias.
- Pruebas de límites arquitectónicos.
- Simulación de entornos.
- Validación de contratos del modelo.
- Escenarios de detección de prompt injection.
- Pruebas del sistema de memoria.
- Verificación de operaciones y composición de recibos.

## Stack tecnológico

| Tecnología | Uso |
|---|---|
| C# y .NET 9 | Núcleo y coordinación |
| WPF | Interfaz de escritorio |
| Win32 | Interacción con Windows |
| Windows UI Automation | Acceso al contexto de aplicaciones |
| OCR local | Extracción de información visual |
| OpenAI API | Interpretación mediante modelos de lenguaje |
| JSON | Contratos estructurados y persistencia |
| xUnit | Pruebas automatizadas |

## Estado del proyecto

ADERION es un proyecto personal de investigación y desarrollo activo. Esta presentación documenta sus motivaciones, arquitectura, decisiones técnicas y evolución, junto con evidencia visual del prototipo.

Su código fuente, historial y documentación de desarrollo permanecen privados. Los mecanismos de memoria, comprensión de contexto, ejecución y confiabilidad continúan evolucionando.

<p align="right">(<a href="#readme-top">volver arriba</a>)</p>

## Contribuir al proyecto

Puedes compartir preguntas, sugerencias e ideas en los issues. El desarrollo interno de ADERION sigue siendo privado. [Abrir un issue](https://github.com/AlcoTalco/ADERION-Showcase/issues).
