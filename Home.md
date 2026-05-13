# 🛡️ DataShield AI (Prevención de Fuga de Datos para LLMs)

## Descripción del Proyecto

Este proyecto es un middleware de seguridad corporativa (DLP - Data Loss Prevention) para modelos de lenguaje.

- Interceptar los prompts de los empleados antes de que lleguen a una IA externa.
- Sanitizar y enmascarar automáticamente datos confidenciales (correos electrónicos, tarjetas de crédito) usando Expresiones Regulares (Regex).
- Registrar la auditoría de los intentos de envío de información sensible en una base de datos NoSQL.
- Retornar la respuesta de la IA al empleado manteniendo un flujo de chat transparente.

La aplicación ofrece una experiencia ágil y segura sin violar políticas de ciberseguridad.

---

## Objetivo General

Proteger la información confidencial de la empresa mediante la creación de un sistema intermediario automatizado que detecte, oculte y audite datos sensibles en los prompts enviados a modelos de lenguaje (LLMs) públicos.

---

## Funcionalidades Principales

- Interfaz de chat estilo "ChatGPT" para los empleados.
- Motor de detección de datos sensibles.
- Enmascaramiento automático de los datos detectados.
- Registro de logs de seguridad y auditoría en tiempo real.
- Comunicación de backend con la API de OpenAI (o un mock/simulador).

---

## Documentación del Proyecto (SRS)

La Especificación de Requerimientos de Software (SRS), las historias de usuario y los diagramas de arquitectura se encuentran divididos en las secciones laterales de la Wiki.

---

## Autor

**Nicolas Casanova**

---

## Información del Curso

- **Materia**: Diseño de Software
- **Stack Tecnológico**: Java, Spring Boot, MongoDB