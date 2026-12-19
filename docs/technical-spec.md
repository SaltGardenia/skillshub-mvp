# SkillsHub MVP: especificación técnica

## Alcance cerrado

El MVP contiene exactamente tres piezas: CLI open-source, registry público basado en GitHub y hosted control plane. El control plane incluye las capacidades de MCP Shield que desbloquean producción: owner + reviewer, secretos cifrados, rollback, auditoría y límites.

## Contrato de manifiesto

`skillshub.json`:

```json
{
  "name": "vendor/skill-name",
  "version": "1.0.0",
  "description": "Short description",
  "repository": "https://github.com/vendor/repo",
  "entry": "src/index.ts",
  "dependencies": ["vendor/base-skill"],
  "integrity": "sha256-...",
  "signature": "base64url-ed25519",
  "publicKey": "-----BEGIN PUBLIC KEY-----..."
}
```

La firma cubre el JSON sin `signature` ni `publicKey`. El CLI rechaza versiones cuya integridad no coincide con el contenido descargado. La versión es inmutable: publicar de nuevo exige incrementar SemVer.

## CLI

| Comando | Comportamiento de aceptación |
|---|---|
| `npx skillshub install <skill>` | Obtiene el manifiesto firmado, verifica firma/integridad, instala en `.skillshub/skills/<name>` y registra `install` + `sync`. |
| `skillshub publish` | Crea o reutiliza una clave Ed25519 local, genera integridad SHA-256, firma y envía el manifiesto al registry. El estado inicial es `pending`. |
| `skillshub fork <skill>` | Crea una copia versionada en un clic, conserva la procedencia y registra `fork`. |
| `skillshub badge <workspace>` | Imprime el enlace público de invitación/badge del workspace. |

No se incluyen editor web, marketplace de pagos para terceros, ejecución arbitraria de código ni facturación por llamada.

## API del control plane

Base URL: `https://api.skillshub.dev`.

| Método | Ruta | Autorización | Resultado |
|---|---|---|---|
| `GET` | `/healthz` | pública | health check |
| `GET` | `/v1/registry/skills` | pública | skills ordenadas por score |
| `GET` | `/v1/registry/skills/:slug` | pública | manifiesto y versión aprobada |
| `POST` | `/v1/registry/skills` | API key | publica versión firmada en `pending` |
| `POST` | `/v1/workspaces` | OAuth session | crea workspace y badge |
| `POST` | `/v1/workspaces/:id/api-keys` | owner | crea API key; el secreto se muestra una vez |
| `POST` | `/v1/activation` | API key | registra skill instalada y sync semanal |
| `POST` | `/v1/skills/:slug/approval` | owner + reviewer | aprueba/rechaza producción |
| `POST` | `/v1/workspaces/:id/rollback` | owner + reviewer | revierte a versión aprobada |
| `POST` | `/v1/invites` | API key | registra invitación y aceptación |
| `POST` | `/v1/forks` | API key | crea fork y ciclo corto de distribución |
| `POST` | `/v1/billing/checkout` | owner | devuelve checkout Founding/Business |
| `GET` | `/w/:id/badge` | pública | badge con invitación a maintainer |
| `GET` | `/v1/metrics` | admin | activaciones, instalaciones y eventos |

## Estado de producción

Una skill no puede ejecutar en producción si no se cumplen todas estas condiciones:

1. El workspace tiene un `owner`.
2. El workspace tiene un `reviewer` distinto del owner.
3. La versión tiene firma e integridad válidas.
4. Existe una aprobación de owner y reviewer.
5. Los secretos del workspace están presentes y descifrables.
6. El workspace tiene plan activo o está dentro de la prueba de 14 días.

La ausencia de cualquiera de las condiciones produce `409 production_locked`.

## Seguridad

- OAuth mediante proveedor compatible con OIDC.
- API keys almacenadas como SHA-256 con prefijo visible; nunca se guarda el token completo.
- Secretos cifrados con envelope encryption: DEK por workspace, KEK en KMS, `nonce` y `key_version` persistidos.
- Redacción obligatoria de tokens, cookies, Authorization headers y claves privadas en logs.
- Rate limit inicial: 120 requests/minuto por API key y 600 requests/minuto por workspace.
- Rollback solo a una versión aprobada y firmada.
- Auditoría de publish, approval, install, fork, invite, sync, rollback y billing.

## Planes

- **Founding Maintainer:** $99/mes, un workspace, 15 seats, sync privado, firma verificada, rollback y 3 conectores premium durante 14 días.
- **Founding Business:** $499/mes, un workspace, 50 seats, SSO posterior al MVP, auditoría de 90 días, 100 skills privadas y soporte prioritario.
- **Free:** registry público y skills open-source; sin producción verificada, sin sync privado y sin rollback alojado.

El contador de uso sirve para rate limiting y abuso. No se factura cada llamada.

## Activación y KPI

Un workspace está activo si tiene una API key válida, al menos una skill instalada y un sync dentro de los últimos siete días. Un cliente de pago es un workspace con suscripción activa y al menos una activación. Un seat es un usuario miembro dentro del workspace; no equivale a un cliente.

K-factor de lanzamiento:

`K = invitaciones enviadas por workspace × conversión de invitaciones`

Objetivo: cinco invitaciones y 21% de aceptación, `K = 5 × 0.21 = 1.05`.

La invitación desbloquea firma verificada, sync privado y conectores premium durante 14 días. El fork en un clic crea el ciclo de menos de 48 horas: instalar → compartir badge → invitar maintainer → fork → publicar versión.

## Ingresos de enero

Con 100,000 workspaces activos:

- 2% de conversión = 2,000 clientes pagos.
- 5% de conversión = 5,000 clientes pagos.
- Si todos pagan $99, MRR = $198,000–$495,000.
- Si todos pagan $499, MRR = $998,000–$2,495,000.
- Rango operativo solicitado de $200K–$2M: usar una mezcla de Founding $99 y Business $499, sin contar consumo por llamada.

## Criterios de aceptación del MVP

- Instalar una skill aprobada en menos de 60 segundos.
- Publicar una skill firmada y verla en `pending` en menos de 10 segundos.
- Aprobar con owner + reviewer y bloquear cualquier otro caso.
- Crear una API key que solo se muestra una vez.
- Guardar un secreto cifrado y nunca devolver el plaintext después de crearlo.
- Hacer rollback a una versión anterior aprobada.
- Generar badge público e invitación desde cada install/publish.
- Hacer fork en un clic y mostrar la procedencia.
- Crear checkout de $99 o $499.
- Medir activación y K-factor sin contar usuarios anónimos como workspaces activos.
