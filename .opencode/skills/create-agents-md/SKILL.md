---
name: create-agents-md
description: Genera o actualiza el AGENTS.md de un proyecto SDD utilizando plantilla_AGENTS.md, ejemplo_AGENTS.md, plan_proyecto.md y la inspección de la estructura real del repositorio. Usar al configurar las instrucciones de un proyecto nuevo o adaptar AGENTS.md a cambios importantes de arquitectura.
---

# Generate Project AGENTS

## 1. Objetivo

Generar el archivo AGENTS.md en la raíz del proyecto, adaptado a sus
características reales y a su metodología Spec-Driven Development (SDD).

El resultado debe ser un conjunto de instrucciones claras, concretas
y aplicables para que los agentes de IA trabajen correctamente
en el proyecto.

## 2. Fuentes obligatorias

Leer completamente los siguientes archivos:

1. `plantilla_AGENTS.md`
2. `ejemplo_AGENTS.md`
3. `plan_proyecto.md`

Utilizar cada documento de la siguiente manera:

- `plantilla_AGENTS.md`: define la estructura, secciones y aspectos
  que debe contener AGENTS.md.
- `ejemplo_AGENTS.md`: sirve como referencia de redacción,
  profundidad y nivel de detalle.
- `plan_proyecto.md`: proporciona el contexto específico del proyecto,
  sus objetivos, arquitectura, tecnologías y estructura objetivo.

No copiar información específica del ejemplo que no corresponda
al proyecto actual.

Si falta alguno de los tres documentos, detener el proceso e informar
qué archivo falta. No generar un AGENTS.md incompleto.

Si `plan_proyecto.md` existe pero está vacío o incompleto, no detener
el proceso: la información ausente se trata como un hueco a preguntar
al usuario durante la Fase 1, sin inventar contenido.

## 3. Inspección de la estructura real

Examinar el repositorio completo, tomando como base la estructura
SDD existente que utiliza el proyecto.

Identificar:

- Directorios principales y sus responsabilidades.
- Organización de especificaciones.
- Organización de planes técnicos y tareas.
- Documentación general.
- Código fuente y módulos.
- Pruebas.
- Configuraciones.
- Dependencias.
- Archivos de instrucciones para agentes.
- Skills, comandos y agentes configurados en OpenCode.

Leer los archivos relevantes para comprender cómo funciona
la estructura existente.

No asumir responsabilidades basándose únicamente en nombres
de archivos o carpetas.

No modificar ni reorganizar la estructura existente.

## 4. Relación entre estructura actual y plan_proyecto.md

Comparar la estructura real del repositorio con la estructura
descrita en `plan_proyecto.md`.

Distinguir:

- Elementos existentes y verificados.
- Elementos previstos en la arquitectura objetivo.
- Elementos pendientes de implementar.
- Diferencias o inconsistencias entre ambas estructuras.

La estructura real es la base para describir el estado actual.
La estructura de `plan_proyecto.md` representa la organización
objetivo aprobada del proyecto.

No confundir elementos planificados con elementos implementados.

Si existen contradicciones importantes entre los documentos
y el repositorio, identificarlas antes de generar AGENTS.md.

No inventar decisiones para resolver esas contradicciones:
preguntárselas al usuario en la Fase 1 y esperar su decisión
antes de preparar la propuesta.

## 5. Construcción de AGENTS.md
La estructura de `plantilla_AGENTS.md` es obligatoria e inalterable.

Reglas estrictas:

- Mantener todos los títulos y subtítulos originales.
- Mantener exactamente el orden de las secciones.
- No eliminar secciones.
- No fusionar secciones.
- No renombrar títulos ni subtítulos.
- No agregar nuevas secciones.
- No cambiar la jerarquía de encabezados.
- Completar cada sección con información específica del proyecto.
- Si una sección no aplica, indicarlo expresamente y justificarlo.
- Si falta información para completar una sección, preguntársela
  al usuario antes de continuar. No inventar contenido ni dejar
  huecos sin resolver.

Utilizar `ejemplo_AGENTS.md` exclusivamente como referencia
de redacción, profundidad y nivel de detalle.

Utilizar `plan_proyecto.md` y la inspección del repositorio
para adaptar el contenido.

El documento generado debe conservar la estructura de la plantilla
y adaptar únicamente el contenido de sus secciones.

## 6. Reglas SDD obligatorias

AGENTS.md debe respetar el flujo SDD definido por el proyecto.

Como mínimo, debe establecer que:

1. Las funcionalidades nuevas deben tener una especificación.
2. La especificación debe definir requisitos y criterios de aceptación.
3. El diseño técnico debe ser coherente con la especificación.
4. Las tareas deben derivarse del diseño aprobado.
5. La implementación debe respetar las tareas autorizadas.
6. Las pruebas deben verificar los criterios de aceptación.
7. Los cambios deben mantener trazabilidad con sus documentos SDD.
8. Las specs y los planes definen controles de seguridad verificables
   (activos sensibles, límites de confianza, validación de entradas,
   control de acceso, secretos y dependencias), con prueba o evidencia.

Respetar los nombres de archivos, directorios, etapas y mecanismos
de aprobación que realmente utiliza el proyecto.

No imponer una estructura SDD diferente a la existente.

No saltarse las etapas de aprobación establecidas por el proyecto.

## 7. Reglas de calidad del resultado

El AGENTS.md generado debe:

- Ser específico para este proyecto.
- Ser coherente con plan_proyecto.md.
- Reflejar la estructura real del repositorio.
- Diferenciar arquitectura actual y arquitectura objetivo.
- Evitar duplicar documentación que ya existe.
- Contener instrucciones accionables.
- Ser suficientemente claro para un agente que no conoce
  previamente el proyecto.
- Mantener las secciones de la plantilla.

## 8. Procedimiento de trabajo

Trabajar en dos fases.

### Fase 1: análisis y propuesta

1. Leer los tres documentos obligatorios.
2. Examinar la estructura del repositorio.
3. Analizar la metodología SDD existente.
4. Comparar la estructura actual con plan_proyecto.md.
5. Identificar tecnologías, convenciones y restricciones.
6. Detectar contradicciones y decisiones pendientes.
7. Listar todos los huecos de información que no estén resueltos en
   `plan_proyecto.md` ni en la inspección real —en especial stack,
   comandos de ejecución, pruebas, lint y compilación, convenciones,
   reglas de dominio y rutas —y política de seguridad: estándar de
   referencia (p. ej. OWASP ASVS), gestión de secretos, superficie de
   confianza, control de acceso, validación de entradas, cifrado y
   dependencias permitidas— y preguntarlos al usuario de forma
   concreta. No avanzar a la propuesta ni a la Fase 2 mientras queden
   huecos sin responder. Estas reglas se redactan dentro de las secciones
   existentes de `plantilla_AGENTS.md` (Reglas de dominio, Reglas, Límites
   y Verificación), sin añadir secciones nuevas.
8. Con las respuestas del usuario, preparar una propuesta de contenido
   para AGENTS.md.

En esta fase:

- No crear archivos.
- No modificar archivos existentes.
- No escribir código.
- No presentar la propuesta para revisión mientras queden huecos sin
  resolver.
- Presentar los hallazgos y esperar aprobación explícita.

### Fase 2: generación

Después de recibir aprobación:

1. Crear o actualizar `AGENTS.md` en la raíz.
2. Verificar que todas las secciones de la plantilla estén cubiertas.
3. Comprobar la coherencia con plan_proyecto.md.
4. Comprobar que las rutas y comandos mencionados existan
   o estén identificados como planificados.
5. Informar qué secciones fueron generadas y qué decisiones
   quedaron pendientes.

## 9. Restricciones

- Modificar únicamente AGENTS.md.
- No modificar plantilla_AGENTS.md.
- No modificar ejemplo_AGENTS.md.
- No modificar plan_proyecto.md.
- No crear directorios ni archivos adicionales.
- No cambiar la arquitectura del proyecto.
- No implementar funcionalidades.
- No inventar comandos de ejecución o pruebas ni ningún otro dato;
  obtenerlos de las fuentes o de las respuestas del usuario.
- No reemplazar decisiones aprobadas por suposiciones.

El resultado final debe ser un AGENTS.md que sirva como guía
permanente para el desarrollo del proyecto mediante SDD.
