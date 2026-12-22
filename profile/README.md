# Gustagua

Plataforma de gestión de operaciones para piscinas (piletería). Los pileteros y los supervisores de piletería tienen cada uno su aplicación, apoyada en un backend Supabase donde la **RLS es la autoridad de permisos**.

## Repositorios

### Aplicaciones

| Repositorio | Quién la usa y para qué | Stack |
|---|---|---|
| [front-pileteria-pileteros-mobile](https://github.com/Gustagua/front-pileteria-pileteros-mobile) | Pileteros: reportes de visita en campo, con mediciones y fotos; funciona sin conexión | Flutter (Android e iOS) · Hive |
| [front-pileteria-supervisores-web](https://github.com/Gustagua/front-pileteria-supervisores-web) | Supervisores de piletería: revisión de reportes, alertas y tendencias | Flutter Web |

### Base compartida

| Repositorio | Qué es | Stack |
|---|---|---|
| [backend-supabase](https://github.com/Gustagua/backend-supabase) | Migraciones, RLS, RPCs y Edge Functions | Supabase |
| [lib-core](https://github.com/Gustagua/lib-core) | Cliente Supabase, configuración de entorno y modelos comunes | Dart |
| [lib-ui](https://github.com/Gustagua/lib-ui) | Design System: temas y widgets | Flutter |

### Documentación

| Repositorio | Qué es | Stack |
|---|---|---|
| [docs-organizacion](https://github.com/Gustagua/docs-organizacion) | Documentación transversal *(privado)* | Markdown |
| [.github](https://github.com/Gustagua/.github) | Este perfil | Markdown |

## La re-arquitectura

- **De monorepo a multi-repo.** Hay un repo por artefacto desplegable, nombrado `capa-usuario[-plataforma]`: la capa es `front`, `backend` o `lib` (`bff` queda reservada); el usuario es quien usa la app (puede llevar delante el dominio, como en `pileteria-pileteros`) y la plataforma va solo en `front`.
- **Librerías compartidas por tag.** Las apps consumen `lib-core` y `lib-ui` como dependencias git con tag `vX.Y.Z`, sin pub.dev. Un cambio llega a una app cuando esta sube el tag.
- **Sincronización nueva en el mobile (offline-first).** Todo lo que sube va a una sola cola persistente, que corre con la app abierta. El reporte se envía antes que sus fotos, nada se borra del teléfono hasta que el servidor confirma y el piletero ve qué falta subir.
- **Fotos en Cloudflare R2, detrás de Supabase.** Las fotos son privadas y ninguna app conoce las credenciales de R2: la subida y la lectura se autorizan desde Supabase.
- **Sin BFF por ahora.** Las apps hablan directo con Supabase; un BFF por aplicación queda como destino diferido.

## Cómo se conecta

```mermaid
flowchart LR
  M[front-pileteria-pileteros-mobile] --> S[(backend-supabase)]
  W[front-pileteria-supervisores-web] --> S
  S --> R[(Cloudflare R2: fotos)]
  M -.usa por tag git.-> C[lib-core / lib-ui]
  W -.usa por tag git.-> C
```

## Dónde está la documentación

La documentación transversal vive en `docs-organizacion`, que es privado: estos enlaces dan 404 si no sos miembro.

- [Índice](https://github.com/Gustagua/docs-organizacion/blob/main/docs/README.md) y [arquitectura](https://github.com/Gustagua/docs-organizacion/blob/main/docs/arquitectura.md)
- [Decisiones de arquitectura (ADR)](https://github.com/Gustagua/docs-organizacion/blob/main/docs/decisiones/README.md): multi-repo (ADR-001), BFF diferido (ADR-002), sincronización (ADR-005 a ADR-007) y fotos (ADR-009), entre otras
- [Historias de usuario](https://github.com/Gustagua/docs-organizacion/blob/main/docs/historias/README.md)
- Contratos y datos: [contrato de sincronización del mobile](https://github.com/Gustagua/docs-organizacion/blob/main/docs/contrato-sync.md) y [esquema de datos](https://github.com/Gustagua/docs-organizacion/blob/main/docs/backend/schema.md)

Lo técnico de cada repositorio (cómo correrlo y su arquitectura interna) está en su propio `README.md` y, cuando existe, en su carpeta `docs/`.

## Ramas

En los repos de código, `feature/* → develop → staging → production`: a `develop` se entra por PR con revisión, y el pase a `staging` y a `production` se hace por tag de promoción o a pedido del responsable. `production` es la rama default. Los repos de documentación usan solo `main`.
