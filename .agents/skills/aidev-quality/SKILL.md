---
name: aidev-quality
description: Valida formato, lint, pruebas, convenciones y riesgos técnicos de una tarea IADev antes de cerrarla.
---

# Calidad IADev

Leé el Perfil Tecnológico para encontrar formato, lint y tests. Ejecutá sólo los comandos aplicables y reportá resultados sin ocultar fallos. La evidencia es el comando exacto y el resumen literal de su salida (pruebas ejecutadas, fallos, advertencias); "pasó" sin salida no es evidencia. Si un chequeo no se pudo correr, decilo. Para cambios no triviales, pedí una revisión independiente a `quality-reviewer`.

Si la tarea cambia código, corré `aidev-deuda-tecnica`: si la medición empeoró, la tarea vuelve a implementación.

Si la tarea toca rutas, formularios, permisos, archivos subidos, endpoints públicos o configuración de sesión, corré `aidev-seguridad` con alcance **cambio**; un hallazgo CONFIRMADO de gravedad alta o crítica devuelve la tarea a implementación.

Si la tarea agrega un paso de despliegue (variable obligatoria, servicio, tarea programada, usuario), la guía y el chequeo del proyecto se actualizan en la misma tarea (`aidev-despliegue`).

Priorizá regresiones, seguridad, deuda técnica concreta y pruebas ausentes. Si hay problemas, devolvé la tarea a implementación; no la marques realizada ni hagas commit. Si todo está conforme, entregá evidencia clara al Coordinador.
