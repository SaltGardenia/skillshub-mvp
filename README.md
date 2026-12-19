# SkillsHub MVP

MVP de 12 días para un registro open-source de skills/MCP con hosted control plane.

## Piezas

- `packages/cli`: `npx skillshub install <skill>`, `publish` y `fork`.
- `packages/control-plane`: API mínima para registry, workspaces, owners/reviewers, API keys, versiones, rollback y billing.
- `registry/`: manifiestos públicos firmados.
- `db/schema.sql`: contrato Postgres para producción.
- `docs/technical-spec.md`: especificación exacta y criterios de aceptación.

## Ejecutar

```bash
npm install
npm run dev:control-plane
# en otra terminal
npm run dev:cli -- install agentic-awesome-skills
```

El servidor MVP usa memoria para desarrollo. La migración a Postgres, OAuth/Stripe y KMS está especificada en `docs/technical-spec.md` y `db/schema.sql`.
