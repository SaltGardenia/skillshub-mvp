# Plan operativo de lanzamiento

## 19–21 de diciembre: repo, CLI, registry y landing

| Fecha | Horas | Entrega |
|---|---|---|
| 19 dic | 09:00–12:00 | Crear repo, licencia, CONTRIBUTING, manifiesto y CI. |
| 19 dic | 13:00–18:00 | Implementar `install`, verificación SHA-256/Ed25519 y cache local. |
| 20 dic | 09:00–13:00 | Implementar `publish`, SemVer, firma y estado pending. |
| 20 dic | 14:00–18:00 | Implementar `fork`, badge y tracking de install/publish. |
| 21 dic | 09:00–13:00 | Importar 50 skills semilla desde `agentic-awesome-skills`, `knolo-core` y `hexstrike-ai`; revisar licencia y procedencia. |
| 21 dic | 14:00–18:00 | Publicar registry, scoring, dependencias y changelog. |
| 21 dic | 19:00–22:00 | Landing con Founding Maintainer $99, Founding Business $499 y waitlist. |

## 22–26 de diciembre: hosted control plane

| Fecha | Horas | Entrega |
|---|---|---|
| 22 dic | 09:00–13:00 | OAuth/OIDC, usuarios, workspaces y roles owner/reviewer/member. |
| 22 dic | 14:00–18:00 | API keys con hash, revocación y límites por workspace. |
| 23 dic | 09:00–13:00 | Secretos cifrados, redacción de logs y auditoría. |
| 23 dic | 14:00–18:00 | Aprobación owner + reviewer y bloqueo de producción. |
| 24 dic | 09:00–13:00 | Versiones inmutables, dependencias y rollback. |
| 24 dic | 14:00–18:00 | Sync semanal, activación, badge e invitaciones. |
| 25 dic | 09:00–13:00 | Checkout de $99/$499, webhooks de suscripción y entitlement. |
| 25 dic | 14:00–18:00 | Fork de un clic y conectores premium de prueba durante 14 días. |
| 26 dic | 09:00–13:00 | Tests de seguridad y permisos. |
| 26 dic | 14:00–18:00 | Deploy staging, migración Postgres y backup. |

## 27–29 de diciembre: preventa

| Fecha | Horas | Entrega |
|---|---|---|
| 27 dic | 09:00–12:00 | Publicar README/demo en GitHub y release v0.1.0. |
| 27 dic | 13:00–18:00 | Feedback request en r/mcp, r/ClaudeAI y comunidades de agentes. |
| 28 dic | 09:00–13:00 | Thread de fundador en X con GIF de install → approval → rollback. |
| 28 dic | 14:00–18:00 | Contactar 100 maintainers y cerrar los primeros 30 equipos Business. |
| 29 dic | 09:00–13:00 | Onboarding de 500 beta workspaces y 100 maintainers. |
| 29 dic | 14:00–18:00 | Corregir fallos del top 10 de skills y medir activación. |

## 30–31 de diciembre: distribución

| Fecha | Horas | Entrega |
|---|---|---|
| 30 dic | 09:00–12:00 | Grabar video nativo de 45–60 segundos. |
| 30 dic | 13:00–16:00 | Brief individual a 50 creadores de conectores. |
| 30 dic | 17:00–20:00 | Entregar enlaces únicos, copy y embargo de publicación. |
| 31 dic | 09:00–13:00 | Ensayo del lanzamiento, scheduler, métricas y rollback de emergencia. |
| 31 dic | 14:00–18:00 | Congelar versión, backup y publicar release candidate. |
| 31 dic | 19:00–22:00 | Confirmar 20–50 republicaciones en las primeras dos horas. |

## 1 de enero de 2027

| Hora | Entrega |
|---|---|
| 08:00 | Post del fundador en X con video nativo y enlace de instalación. |
| 08:00–10:00 | 20–50 creadores publican sus forks, conectores o demos. |
| 08:15 | Publicar Show HN. |
| 08:30 | Publicar feedback request en r/mcp y r/ClaudeAI. |
| 09:00 | Release GitHub, issues etiquetados `good-first-skill` y roadmap público. |
| Cada hora | Medir activaciones, invites, accepted invites, forks, syncs, K-factor y errores. |
| Fin del día | Pausar cualquier conector que cause bloqueos, spam o errores de OAuth. |

## KPIs

- Activación: API key + skill instalada + sync semanal.
- K-factor objetivo: `>1.05`.
- Churn fatal: `>3% mensual`.
- Objetivo previo al lanzamiento: 500 beta workspaces, 100 maintainers, 30 equipos Business.
