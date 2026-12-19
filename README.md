<!-- GMERIA-APP-LINK -->
[**Abrir Gmeria**](https://gmeria.retouh223.workers.dev/)

# Gmeria — Presentación técnica

**Proyecto independiente en desarrollo · Gestión del conocimiento y transcripción de audio asistidas por IA**

[English](README.en.md) · [Arquitectura conceptual](docs/architecture.md) · [Decisiones técnicas](docs/decisions.md) · [Portafolio](https://fel-os19.github.io/gmeria.html)

## Motivación

Las reuniones, clases y sesiones de estudio generan información dispersa entre grabaciones, documentos y notas. Gmeria explora un espacio personal que ayude a capturar, organizar y consultar ese conocimiento mediante una aplicación web progresiva.

## Alcance del proyecto

- Captura y transcripción de audio.
- Biblioteca de notas y documentos.
- Organización de información y asistencia mediante inteligencia artificial.

El repositorio público contiene documentación de presentación, no la aplicación ejecutable. El estado individual de estas funciones y la arquitectura permanecen sujetos a validación del repositorio privado.

## Tecnología y diseño

| Componente | Propósito conceptual |
| --- | --- |
| PWA | Interfaz web multidispositivo |
| Cloudflare Workers | Procesamiento serverless |
| D1 | Persistencia relacional |
| R2 | Almacenamiento de archivos previsto en el diseño |
| Servicios de IA | Transcripción y análisis asistido |

## Evidencia y próximos pasos

La arquitectura es conceptual. Se incorporarán capturas con datos ficticios y medidas reproducibles una vez revisada la implementación. No se declaran benchmarks, cifras de usuarios ni auditorías de seguridad sin evidencia.

**Código fuente:** privado. Se puede solicitar una demostración o contacto a través del portafolio; el acceso de prueba no está abierto públicamente.

Autor: Felipe Grandón · [GitHub](https://github.com/fel-os19)
