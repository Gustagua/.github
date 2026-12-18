# Gustagua

Plataforma de gestión de operaciones para piscinas, stock, trabajos y clientes. Cada rol tiene su propia aplicación, apoyada en un backend Supabase donde la **RLS es la autoridad de permisos**.

## Aplicaciones por usuario

Todas se apoyan en la [base compartida](#base-compartida). Hoy las apps hablan directo con Supabase; un BFF por aplicación queda como destino diferido.

### Pileteros — visitan las piscinas y cargan reportes en campo

| Repositorio | Rol | Stack |
|---|---|---|
| [front-pileteria-pileteros-mobile](https://github.com/Gustagua/front-pileteria-pileteros-mobile) | App móvil offline-first | Flutter |

### Supervisores de piletería — revisan reportes y alertas

| Repositorio | Rol | Stack |
|---|---|---|
| [front-pileteria-supervisores-web](https://github.com/Gustagua/front-pileteria-supervisores-web) | Panel web | Flutter Web |

### Gestores de stock · Trabajadores · Clientes

| Repositorio | Rol | Stack |
|---|---|---|
| [front-stock-gestores-web](https://github.com/Gustagua/front-stock-gestores-web) | Gestor de stock *(esqueleto)* | Flutter Web |
| [front-trabajos-trabajadores-web](https://github.com/Gustagua/front-trabajos-trabajadores-web) | Gestor de trabajos *(esqueleto)* | Flutter Web |
| [front-clientes-web](https://github.com/Gustagua/front-clientes-web) | Portal de clientes *(esqueleto)* | Flutter Web |

## Base compartida

| Repositorio | Rol | Stack |
|---|---|---|
| [backend-supabase](https://github.com/Gustagua/backend-supabase) | Migraciones, RLS, RPCs y Edge Functions | Supabase |
| [lib-core](https://github.com/Gustagua/lib-core) | Cliente Supabase y modelos compartidos | Dart |
| [lib-ui](https://github.com/Gustagua/lib-ui) | Design System | Flutter |
| [lib-iot-client](https://github.com/Gustagua/lib-iot-client) | Cliente WebSocket IoT | Dart |
| [docs-organizacion](https://github.com/Gustagua/docs-organizacion) | Documentación *(privado, interno)* | Markdown |
| [.github](https://github.com/Gustagua/.github) | Perfil de la organización | Markdown |

Los repos se nombran `capa-usuario[-plataforma]` (`front`, `backend`, `lib`; el usuario es quien usa la app). Una plataforma nueva de la misma app es un repo `front` nuevo.

## Cómo se conecta

```mermaid
flowchart LR
  M[front-…-mobile] --> S[(backend-supabase)]
  W[front-…-web] --> S
  M -.usa por tag git.-> C[lib-core / lib-ui]
  W -.usa por tag git.-> C
```

## Documentación

La arquitectura, las decisiones (ADR) y el esquema de datos viven en `docs-organizacion` (privado: los enlaces dan 404 si no sos miembro). Lo técnico de cada repo, en su propio `docs/`.

## Ramas

`feature/* → develop → staging → production`, siempre por PR; `production` es la rama default.
