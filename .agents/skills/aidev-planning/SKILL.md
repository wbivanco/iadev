---
name: aidev-planning
description: Genera o ajusta un backlog modular aprobado a partir del Brief y Perfil Tecnológico de IADev.
---

# Planificación IADev

Requiere Brief y Perfil aprobados. Resolvé la memoria como indica `aidev-coordinator`. Delegá en `planner` si está disponible. Editá `ai-system/specs/backlog.md`, relativo a la carpeta que contiene `ai-system/`: agrupá por módulos y usá tareas pequeñas, ordenadas y verificables. Cada tarea debe incluir estado `[ ]`, complejidad, revisión, alcance, aceptación, validación, dependencias y decisiones diferidas pertinentes.

Tamaño: una tarea tiene que poder revisarse de una sentada; como guía, menos de ~400 líneas de diff sin contar tests ni archivos generados. Si se estima más, partila.

Revisión (`detallada` o `rápida`): detallada si toca lógica de negocio, permisos, migraciones, dinero, datos personales o seguridad; rápida para CRUD simple, vistas, estilos y textos. Le dice al usuario dónde poner la atención al cerrar.

Complejidad (`baja`, `media` o `alta`): baja = cambio local, texto, configuración o pruebas simples; media = una funcionalidad acotada; alta = varios módulos, arquitectura, lógica de negocio delicada o migraciones. Sirve para recomendar la herramienta de codificación según el Perfil.

No implementes código. Mostrá backlog, riesgos y decisiones pendientes; pedí aprobación explícita antes de actualizar estado, fecha e Historial.
