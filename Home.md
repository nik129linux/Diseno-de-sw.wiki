# 🛡️ **DataShield AI – Middleware de Seguridad para LLMs**

**Descripción del Proyecto**
DataShield AI es una aplicación web/middleware diseñada para proteger la información sensible que los empleados puedan enviar a modelos de lenguaje (LLMs) como ChatGPT. La plataforma intercepta y sanitiza los mensajes antes de que salgan de la infraestructura corporativa, evitando fugas de datos confidenciales como correos electrónicos, tarjetas de crédito o información personal.

El sistema permite:

* Interceptar mensajes antes de enviarlos a la API de la IA externa.
* Detectar automáticamente datos sensibles mediante expresiones regulares y reemplazarlos con etiquetas como `[EMAIL_REDACTED]` o `[CARD_REDACTED]`.
* Registrar en MongoDB la interacción completa, incluyendo mensaje original, mensaje sanitizado y respuesta de la IA.
* Ofrecer un panel de auditoría para que administradores de seguridad monitoreen el uso y control de datos sensibles.
* Integrar de manera transparente con la API de la IA (real o simulada), garantizando que los usuarios reciban respuestas precisas y en tiempo real.

La aplicación busca ofrecer una experiencia segura y confiable para el uso de IA corporativa, asegurando la protección de la información, la trazabilidad de los mensajes y la conformidad con estándares de seguridad.

## **Objetivo General**
Permitir el uso seguro de modelos de lenguaje en entornos corporativos, centralizando la detección y gestión de información sensible, y ofreciendo herramientas de auditoría para prevenir riesgos de fuga de datos.

## **Funcionalidades Principales**

* Intercepción y análisis de prompts antes de ser enviados a LLMs.
* Motor de sanitización que aplica reglas de DLP (Data Loss Prevention) mediante expresiones regulares.
* Registro completo de interacciones en MongoDB, incluyendo datos sensibles detectados y etiquetas aplicadas.
* Panel de auditoría para monitoreo de mensajes y revisión de cumplimiento de seguridad.
* Integración con APIs de LLM externas, simuladas o reales.
* Sistema de roles: Empleado (usuario normal) y Administrador de Seguridad.
* Rendimiento optimizado (<200 ms para sanitización) garantizando experiencia de usuario fluida.
* Arquitectura basada en Spring Boot con patrón MVC y persistencia en MongoDB.

## **Documentación del Proyecto (SRS)**
Toda la documentación formal del sistema, incluyendo:

* Especificación de Requerimientos de Software (RF y RNF)
* Historias de Usuario completas
* Diagramas UML (Clases, Componentes, Despliegue)
* Wireframes y mockups de la interfaz de usuario
* Análisis funcional y de seguridad

está disponible en la Wiki del proyecto y lista para la presentación.

## **Autor**

Nicolas Casanova

**Información del Curso / Contexto**

* Materia: Ingeniería de Software / Diseño de Software
* Período Académico: 2026-01

---