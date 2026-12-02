# Borja Lucas – Contexto del repo

Planificación nutricional de un cliente de Guille (NutriLogos). **Repo público** (GitHub Pages). Este repo es la fuente de verdad del plan; se gestiona desde aquí, no desde el chat.

## Estado
**Plan v2**, tras la revisión del 1/12/2026. Dos semanas alternas (A y B) con selector, lunes a jueves comunes, ≈ 450 kcal de déficit con hidratos asegurados, tofu fuera del menú (solo receta opcional) y más legumbre y pescado. Pendiente de confirmar con el cliente la hora real de los partidos (se asume 16:30–17:30).

## Idioma
- Todo en **español** (plan, notas, commits). El plan se redacta en segunda persona ("tu recuperación", "tus gustos").

## Archivos
```
index.html                                    plan del cliente (HTML autónomo, estilo app NutriLogos); se llama index.html para que Pages lo publique
Logo.png                                      icono (apple-touch-icon)
_headers.txt                                  cabeceras de caché (no-cache)
INSTRUCCIONES_NUTRILOGOS_v6.1.txt            guía del plan HTML: estructura, estilo, datos, checklist y plantilla
CLAUDE.md                                     este archivo
```

## Privacidad (repo público)
- Todo lo que está aquí es público, **incluido este `CLAUDE.md`**.
- **No se guardan datos personales ni de salud del cliente en el repo**: ni descripción, perfil, valoraciones (antropometría, bioimpedancia), cuestionarios, lesiones, analíticas ni notas internas. Todo eso vive en la app de Guille. Este archivo solo recoge la estructura y los criterios del plan.
- En `index.html` solo van el objetivo general y las impresiones cualitativas, sin cifras de composición corporal ni datos clínicos.
- No subir PDFs de pruebas. Antes de subir cualquier archivo nuevo, pensar si se publicará por Pages.
- Quitar datos de los archivos actuales no los borra del historial de git ni de las PR anteriores; si hiciera falta borrarlos del todo, hay que decidirlo con Guille (reescribir historial, recrear el repo o hacerlo privado).

## Estructura de `index.html`
Orden: h1 + subtítulo → Objetivo → Impresiones del profesional → **Tu semana (selector A/B)** → Menú semanal de un vistazo (`#printArea`) → Menú desarrollado por días → Lista de compra semanal → Recetas.
- Datos en JS: `daysA[]` y `daysB[]` (7 días; cada comida con `type`, `time`, `name`, `desc` separado por `\n`, `short`, `note`, `libre`), `shopA[]` y `shopB[]` (listas de compra por semana) y `recetas[]`. El objeto `weeks` enlaza cada semana con sus días, su lista y su nota; `days` y `shopCategories` apuntan a la semana activa.
- Selector: dos tarjetas (A: partido el domingo; B: partido el sábado); la elección se guarda en `localStorage` (`borja_semana`). `setWeek()` reconstruye pestañas, menú, tabla, leyendas y lista de compra. El título de la tabla (`#printTitle`) lleva la semana, sin fechas.
- La tabla semanal se genera desde `short` de cada comida (`buildSummary()`); si cambia una comida, actualizar `short`, `desc`, `note` **y** la lista de compra de esa semana.
- Las leyendas las genera `buildLegends()` según las comidas del plan.
- Indicador de receta: si una comida tiene receta abajo, su objeto lleva `recetas: [i, ...]` (índices de `recetas[]`) y `render()` muestra la etiqueta "📖 Receta abajo: …" (`verReceta(i)`). Cada receta lleva un nombre `corto`; las opciones llevan "(opción)".
- Recetas (6): 0 overnight de avena · 1 lentejas estofadas con pollo · 2 cuscús integral hidratado en tupper · 3 tofu marinado con sabor (opcional, sin enlace desde el menú) · 4 tortitas de avena y plátano (opción, desayuno de domingo en semana A) · 5 ensalada de cuscús con gazpacho y pavo (opción, cena del martes).
- Sin suplementación ni batch cooking (los hooks existen en el JS pero no se usan).

## Estilo
- Reglas, datos y checklist: `INSTRUCCIONES_NUTRILOGOS_v6.1.txt`. El CSS y el JS están dentro de `index.html`.
- Tras cualquier cambio: comprobar JS con `node --check` (extrayendo el `<script>`), revisar en móvil (360 y ~430 px) y escritorio, y que el `@media print` siga intacto.

## Semanas A y B (sin fechas)
- **Lunes a jueves: iguales en las dos semanas.** Entreno L, X, J a las 19h; martes descanso.
- **Semana A:** viernes descanso, sábado entreno a las 9:30h, **partido el domingo por la tarde**.
- **Semana B:** viernes entreno a las 19h, **partido el sábado por la tarde**, domingo de recuperación.
- Partidos hacia las 16:30–17:30 (por confirmar). Con pocos minutos de juego, las comidas de partido no deben cargar de más: comida ligera y baja en fibra 3–4 h antes, merienda pre-partido y **cena libre opcional** después (hidrato + proteína + verdura).
- No reflejar en el plan la adherencia de los fines de semana.

## Criterios nutricionales (decididos con Guille)
- **Enfoque:** basado en evidencia; cuanto más vegetal e integral, mejor. Prioridad a integrales, legumbres, frutos secos, fruta y verdura.
- **Energía y macros:** ≈ 2.680 kcal/día de media (≈ −450 kcal respecto al gasto), proteína ≈ 1,6 g/kg, grasa en 20–35 % y el resto en hidratos, priorizándolos en días de entreno y de partido. Cifras estimadas con tablas estándar; la media de cada semana queda en ≈ 2.660–2.670 kcal, P ≈ 149 g.
- **Comidas (5):** desayuno 7:00 (lo prepara él) · almuerzo 11:00 (transportable) · comida 15:00 (en casa) · merienda 17:30 (pre-entreno, portable) · cena 21:30 (en casa). Los fines de semana varían los horarios según entreno y partido.
- **Cantidades y medidas:** gramos con su equivalente en medidas caseras. Pesos en crudo salvo que se indique. La fruta se da en piezas, sin pesar y cuantas más, mejor (fuente de fibra, vitaminas y minerales); en la tabla semanal aparece como "+ fruta" al final de `short`.
- **Arroz integral:** en vasitos precocinados (1 vasito = 125 g; el XL de 200 g también vale). Cuscús integral: se hidrata en un tupper con agua recién hervida (misma cantidad) 20 minutos; aguanta ≈ 3 días en la nevera.
- **Fibra e hidratos:** ahora más integrales y fibra; en la víspera y en las comidas de partido, hidratos de menor fibra (arroz blanco, pasta, patata).
- **Tofu:** fuera del menú. Solo queda la receta opcional de tofu marinado con sabor.
- **Legumbres y pescado:** lentejas, garbanzos y alubias varios días por semana; pescado blanco y azul (caballa, sardinas, lubina, merluza); pollo y pavo como carnes habituales.
- **Desayunos:** se intercalan overnight de avena y tostadas integrales (hummus con aguacate o tomate, mantequilla de cacahuete, mermelada) para ver qué funciona mejor.
- **Almuerzo:** transportable y casi igual cada día: fruta con frutos secos, a veces barrita de dátiles y frutos secos, y algún sándwich de pan integral con fiambre de pavo. **Viernes (fijo, en el bar): medio bocadillo de tortilla de patata con cebolla**; el arroz de la comida y de la cena se ajustan para compensarlo.
- **Pesaje:** las comparaciones de peso se hacen siempre en ayunas.
- **Pendiente:** aversiones que vayan surgiendo, hora real de los partidos y ajuste de cantidades según evolución.

## Reglas de trabajo
- No renombrar archivos del cliente de forma unilateral; si falla un enlace, pedir primero la URL en vivo de GitHub Pages.
- Ramas: desarrollar en la rama asignada a la sesión; no tocar `main` directamente.
- PR y merge: se puede abrir PR siempre que haga falta; **fusionar solo cuando Guille lo diga** en el chat.
