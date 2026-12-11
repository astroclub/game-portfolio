# ASTROCLUB · Game Distribution

Portafolio de distribución de juegos: **472 títulos integrados** (Pragmatic Play 238 · Ruby Play 229 · Nexus Originals) corriendo en infraestructura propia.

## Galería pública (GitHub Pages)
Esta misma página se publica como sitio: galería completa con buscador, filtros por estudio y ejecución de cada título en un visor integrado.

## Qué incluye la operación
- Distribución en dominio propio (sin restricciones de framing de terceros)
- Gestión completa de ciclo de vida de sesiones por título
- Control de capacidad del upstream (regulación de tasa, reintentos, cola de prioridad)
- Infraestructura de contenido y media delivery autogestionadas
- Motor de divisas COP/ARS configurable (factor + redondeo)
- Integración de cuentas en tiempo real firmada criptográficamente (débito / crédito / reversa)
- Catálogo unificado en formato estándar: `GET {API}/api/catalogo/multi`

## Despliegue
Sitio estático: sirve este folder en cualquier hosting (GitHub Pages incluido).

```
config.js   → ASTRO_CFG.API = URL del backend de distribución
index.html  → galería + ficha técnica
```

Todo el contenido © ASTROCLUB. Marcas de los estudios pertenecen a sus respectivos propietarios.
