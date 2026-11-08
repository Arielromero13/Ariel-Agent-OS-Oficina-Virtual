# Ariel Agent OS — arquitectura híbrida (MVP)

> **Estado: diseño.** La versión anterior de la oficina virtual gamificada se conserva íntegramente en [`legado/`](legado/README.md). Su implementación previa **no es la arquitectura vigente**.

## Propósito

Oficina virtual de ingeniería asistida por IA, con Telegram como interfaz principal y un VPS como servidor. Evitamos comprar una mini PC para la fase inicial. No hay despliegue productivo todavía.

## Arquitectura propuesta

```text
Telegram (usuario autorizado)
    ↓
Hermes Agent (gerente de IA, planificación y delegación)
    ↓ API interna con permisos mínimos
n8n (procedimientos estructurados, auditoría, aprobación)
    ↓
Python (COMTRADE, Fluke, gráficas, DOCX y verificaciones)
    ↔ PostgreSQL / almacenamiento privado
```

- **Hermes:** recibe mensajes, comprende pedidos y elige habilidades y herramientas.
- **n8n:** valida entradas, mantiene estados de trabajos y ejecuta flujos aprobados.
- **Python:** cálculo técnico reproducible y generación de entregables.
- **PostgreSQL:** metadatos, trabajos y trazabilidad; no almacenar secretos en Git.
- **VPS:** Linux + Docker Compose, backups y monitorización; dimensionamiento pendiente.
- **Telegram:** interfaz principal, sin web app propia en el MVP. Los paneles de administración solo por acceso privado.

## Primer caso de uso

1. Recibir un ZIP de registros de calidad de energía de **prueba o autorizados**.
2. Crear un identificador y registrar hashes de archivos.
3. Hermes planifica el análisis y elige una habilidad aprobada.
4. n8n ejecuta scripts Python versionados; generan métricas, gráficas y evidencias.
5. Hermes interpreta solamente resultados sustentados; revisión independiente de consistencia.
6. Generar DOCX con plantilla autorizada, encabezados, tablas, gráficas y TOC nativo.
7. Entregar borrador en Telegram, solicitar aprobación y archivar la versión validada.

## Restricciones del MVP

- No almacenar ni transmitir datos corporativos/confidenciales sin autorización expresa.
- Aislar ejecución de scripts; Hermes sin privilegios de root ni socket Docker.
- Lista de usuarios permitidos de Telegram; acciones sensibles sujetas a aprobación.
- Restringir la API Hermes↔n8n y evitar publicar n8n, SSH o PostgreSQL en Internet.
- Separar secretos y datos del repositorio público; respaldos fuera del VPS.
- Limitar agentes concurrentes, gastos por API y reintentos.
- No desplegar LLM grandes localmente en el VPS.

## Siguientes hitos

1. Documentar decisiones y seleccionar VPS según RAM, vCPU, disco, backups y costo real.
2. Servidor seguro con Docker y acceso administrativo privado.
3. Hermes conectado a Telegram con controles de autorización.
4. n8n y API interna; seguimiento de trabajos y aprobaciones.
5. Primer informe DOCX reproducible con datos de prueba.

## Documentación viva

El **libro Ariel Agent OS en Notion** contiene la visión, decisiones, arquitectura, costos y planificación. GitHub conserva exclusivamente código, scripts, pruebas y documentación técnica versionada.

## Historial anterior

[`legado/`](legado/README.md) contiene una copia completa del árbol anterior (web app gamificada, documentos, aplicaciones y configuraciones). Se preservó como referencia histórica, sin afirmar que sus dependencias o despliegues siguen vigentes. El historial Git también permanece disponible.
