# Precios mensuales al productor en Ecuador: arroz, maíz duro y papa

Compilación de los boletines mensuales de precios promedio ponderados al productor que publica el Sistema de Información Pública Agropecuaria (SIPA) del Ministerio de Agricultura y Ganadería. Los boletines son PDF sueltos; aquí están en una sola tabla.

- **Período:** enero de 2018 a diciembre de 2025. El 2018 está incompleto.
- **Registros:** 272
- **Descarga de los boletines:** 15 de diciembre de 2026
- **Compilación:** Cesar Elian Chacha Tapia

## Archivos

| Archivo | Contenido |
|---|---|
| `precios_productor_ecuador.xlsx` | Todo en Excel, en tres hojas |
| `precios_productor_ecuador.csv` | Una fila por mes y producto (la más completa) |
| `precios_productor_ecuador_tabla.csv` | Una fila por mes y una columna por producto |
| `diferencias_entre_boletines.csv` | Los 17 casos en que los boletines no coinciden |

## Columnas de `precios_productor_ecuador.csv`

| Columna | Significado |
|---|---|
| `fecha` | Mes del precio (AAAA-MM) |
| `anio`, `mes` | Lo mismo, separado |
| `producto_id`, `producto` | Código corto y nombre |
| `unidad` | Unidad a la que corresponde el precio |
| `precio_usd` | Precio promedio ponderado al productor, en dólares |
| `de_donde_sale` | `boletin_del_mes`, `boletin_del_mes_siguiente` o `boletin_del_anio_siguiente` |
| `valores_distintos_entre_boletines` | `si` cuando otro boletín da un valor diferente en más de USD 0,05 |

Cada boletín trae tres precios: el del mes, el del mes anterior y el del mismo mes del año anterior. Se usó el del mes; si ese boletín no se podía leer, se tomó de los otros dos.

## Productos

| Código | Producto | Unidad | Desde | Hasta | Meses |
|---|---|---|---|---|---|
| `arroz_cascara_saca200lb` | Arroz en cáscara | saca de 200 libras | 2018-01 | 2025-05 | 79 |
| `arroz_cascara_grano_corto` | Arroz, grano corto | saca de 200 libras | 2024-06 | 2025-12 | 15 |
| `arroz_cascara_grano_largo` | Arroz, grano largo | saca de 200 libras | 2024-06 | 2025-12 | 15 |
| `maiz_duro_seco_qq` | Maíz duro seco | quintal | 2018-01 | 2025-12 | 77 |
| `papa_superchola_qq` | Papa superchola | quintal | 2018-01 | 2025-12 | 86 |

## Antes de usarlos

- **Hay meses sin dato.** No se rellenaron ni se inventaron: faltan porque el boletín tenía la tabla como imagen o no se publicó (enero de 2022).
- **El arroz cambió en junio de 2025.** Desde entonces el SIPA lo separa en grano corto y largo, así que no conviene unir las series.
- **Cambio de cálculo en abril de 2024.** Desde esa fecha los boletines indican que usan el precio estándar para arroz y maíz.
- **Son promedios nacionales al productor**, no precios de mercado mayorista ni de consumidor.
- La extracción fue automática. Para decisiones importantes, revisa el boletín original.

## Cómo citar

Chacha Tapia, C. E. (2026). *Precios mensuales al productor de arroz, maíz duro y papa en Ecuador, 2018–2025* [Conjunto de datos]. Elaborado a partir de los boletines del SIPA, Ministerio de Agricultura y Ganadería. https://sipa.agricultura.gob.ec

Los precios originales pertenecen a su fuente. Cita siempre también al SIPA.
