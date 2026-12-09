# RJU+: cambios pendientes

Registro de los cambios que todavía no se implementaron. Cada punto se anota con su fecha y su origen; al implementarse, se indica la versión que lo incorpora y la remisión a la bitácora.

Registro abierto el 27/11/2026. Antes de trabajar en cada punto, confirmar la versión vigente en el encabezado del archivo principal.

## Revisión de la redacción de las pantallas (27/11/2026)

Origen: `Informes y revisiones/redaccion-pantallas/rju-parte-1.md` y `rju-parte-2.md`. Los cambios sin duda se aplicaron en la copia de trabajo 0.3.2 (`en-curso/rju-plus.user.js`; véase la bitácora, "Versión 0.3.2 (27/11/2026), en curso"). Los puntos siguientes conservan el texto actual hasta la decisión del autor.

### Términos comunes pendientes de decisión para toda la suite

| N° | Punto | Texto actual en RJU+ | Estado |
|---|---|---|---|
| 1 | "pulsar", "presionar" o "clic" | Se conserva "clic" en "se debe hacer clic nuevamente" y en "la fila en la que se hizo clic". | Pendiente de decisión del autor. |
| 2 | Leyendas (title) en infinitivo o en tercera persona | "Cerrar: RJU+ deja de preparar fichas automáticamente hasta recargar la página". El informe propone "Cierra el panel y suspende la preparación automática hasta recargar la página". | Pendiente de decisión del autor. Solo se reemplazó "solo" por "automáticamente". |
| 3 | "..." o "…" | "En espera de la carga de las páginas..." y "Armando página N de M...". | Pendiente de decisión del autor. |

### Casos dudosos de los informes

| N° | Punto | Texto actual | Estado |
|---|---|---|---|
| 4 | Encabezado del script: `@name` ("RJU+ - Bajar ficha del Registro de Juicios Universales"), repetido en `APP.nombre`, y `@description` ("Baja en PDF ..."). Se ven en Tampermonkey, no en las pantallas del sitio. | Sin cambio. `@name` no se modifica por regla de esta revisión. | Pendiente de decisión del autor sobre `@description` y, en su caso, `@name`. |
| 5 | Mensaje sin número de página: "no se pudo copiar la imagen de la página " queda con espacio antes del punto. La corrección requiere separar el caso sin número al armar el texto. | Sin cambio. | Pendiente: requiere cambiar código. |
| 6 | Versión en el pie sin rótulo: "beta 0.3.2". Alternativa: "Versión beta 0.3.2". | Sin cambio. | Pendiente de decisión del autor. |
| 7 | "no alcanzó la memoria para armar el PDF". Alternativa: "memoria insuficiente para armar el PDF". | Sin cambio. | Pendiente de decisión del autor. |
| 8 | Leyenda de la pastilla minimizada: muestra el último mensaje de estado y no indica que un clic restaura el panel. | Sin cambio. | Pendiente de decisión del autor. |
| 9 | Leyenda "Minimizar" en RJU+ y Lex+ Jornada frente a "Minimizar o restaurar" en EJE+ y SADE+. | Sin cambio. | Pendiente de decisión del autor para toda la suite. |
| 10 | Ícono de minimizar con la entidad `&#8211;` (semirraya), visible en pantalla. | Sin cambio (ícono funcional). | Pendiente de decisión del autor, por la regla que excluye las rayas. |
| 11 | "Guardado cancelado. El PDF armado sigue disponible para guardar." Alternativa del informe: "Guardado cancelado. El PDF se conserva para guardarlo después." | Aplicada la forma principal del informe. | Pendiente de confirmación del autor. |

## Decisiones aprobadas por el autor (27/11/2026)

Origen: `Informes y revisiones/interfaz-pantallas/DECISIONES-APROBADAS.md` (se aprueban las opciones recomendadas de `redaccion-pantallas/DECISIONES-PENDIENTES.md` y de `GLOSARIO-UNIFICADO.md`). Aplicadas en la copia en curso 0.3.2; véase la bitácora, apartado 6 de la versión 0.3.2.

| N° | Estado |
|---|---|
| 1 | Resuelto (punto 8 (a)): "hacer clic", que RJU+ ya usaba. Sin cambio de texto. |
| 2 | Implementado (punto 7 (a)): leyendas en tercera persona ("Minimiza el panel", "Maximiza o restaura el panel", "Cierra el panel y suspende la preparación automática hasta recargar la página"). |
| 3 | Implementado: "…" en los dos mensajes de proceso; "Armando página" pasa a "Generando la página". |
| 4 | Implementado (punto 26 (a)): `@name` se conserva; cambian `@description` y `APP.nombre` ("RJU+ · Descargar ficha del Registro de Juicios Universales"). |
| 5 | Sigue pendiente: requiere cambiar código y la lista no lo resuelve. |
| 6 | Sigue pendiente del autor: la versión del pie corresponde a la sección "Para la venta" (punto 5), que no se cambia en esta etapa. |
| 7 | Parcial: se aplicó "generar" en lugar de "armar" ("no alcanzó la memoria para generar el PDF"); la alternativa "memoria insuficiente" sigue a decisión del autor. |
| 8 | Sigue pendiente: la lista no resuelve la leyenda de la pastilla minimizada. |
| 9 | Resuelto: en RJU+ el botón solo minimiza, por lo que la leyenda es "Minimiza el panel" (glosario, "Leyenda de minimizar"). |
| 10 | Resuelto (punto 9 (a)): se conserva como ícono funcional. Queda a criterio del autor si la semirraya del ícono alcanza la regla de las rayas. |
| 11 | Ajustado al glosario: "Guardado cancelado. El PDF generado sigue disponible para guardar."; la alternativa del informe sigue a confirmación del autor. |

Pendientes del autor que esta etapa no toca: sección A de `DECISIONES-PENDIENTES.md` ("Para la venta"): licencia, autoría y contacto del pie (puntos 1, 4 y 5).

## Implementados

- Puntos 2, 3 y 4, y el glosario ("generar", "PDF generado"): copia en curso 0.3.2, decisiones del 27/11/2026 (bitácora, versión 0.3.2, apartado 6). La versión vigente 0.3.1 no cambió.
