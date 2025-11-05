# 🚀 Guía de Deployment - Flowly (Trunk-Based Development)

## 📊 Arquitectura Trunk-Based

```
main (trunk - producción)
  ↑
  ├── feature/short-lived-1 (1-3 días max)
  ├── feature/short-lived-2 (1-3 días max)
  └── fix/quick-fix (horas)
```

**Principios:**
- Una sola branch principal: `main`
- Feature branches de corta duración (1-3 días)
- Commits pequeños y frecuentes
- CI/CD automático desde `main`
- Deploy continuo a staging → production

---

## 🔄 Flujo de Trabajo

### 1. Desarrollo de Nueva Funcionalidad

```bash
# 1. Crear feature branch desde main (SIEMPRE corta duración)
git checkout main
git pull origin main
git checkout -b feature/nombre-corto

# 2. Hacer cambios pequeños y commits frecuentes
git add .
git commit -m "feat: pequeño cambio incremental"

# 3. Push frecuente (al menos 1 vez al día)
git push -u origin feature/nombre-corto

# 4. Cuando esté listo (1-3 días max), crear PR
# PR → main (con revisión rápida)
```

**En GitHub:**
- Crear PR de `feature/nombre-corto` → `main`
- Esperar checks automáticos (< 5 minutos)
- Revisión rápida (< 1 hora ideal)
- Merge inmediato cuando pase tests

---

### 2. Deploy Automático desde Main

```bash
# Cuando merges a main, el CI/CD se activa automáticamente:
git checkout main
git merge feature/nombre-corto
git push origin main
```

**Pipeline Automático:**
1. ✅ Tests automáticos (backend + frontend)
2. ✅ Build y validación
3. ✅ **Auto-deploy a Staging** (staging.flowly.com)
4. ✅ Smoke tests en staging
5. ⏸️ **Requiere aprobación manual** (1 persona)
6. ✅ **Auto-deploy a Production** (flowly.com)
7. ✅ Health checks en producción
8. ✅ Git tag automático (vYYYY.MM.DD-HHMM)

---

### 3. Hotfixes (Correcciones Urgentes)

En trunk-based, los hotfixes son rápidos:

```bash
# 1. Crear fix branch desde main
git checkout main
git pull origin main
git checkout -b fix/descripcion-bug

# 2. Hacer fix (minutos u horas, no días)
git add .
git commit -m "fix: corrige bug crítico en X"

# 3. Push y PR inmediato
git push -u origin fix/descripcion-bug
# Crear PR → main (fast-track review)
```

**Fast-track:** Los fixes críticos se revisan y mergean en minutos.

---

## 🔐 Configuración de GitHub

### PASO A: GitHub Environments

**En GitHub: Settings → Environments**

#### Environment: `staging`
- Deployment branches: `main` only
- **No requiere aprobación** (auto-deploy)
- Secrets:
  - `STAGING_DATABASE_URL`
  - `STAGING_API_URL`
  - `STAGING_SECRET_KEY`
  - `STAGING_JWT_SECRET`

#### Environment: `production`
- Deployment branches: `main` only
- ✅ **Required reviewers: 1 persona** (tú o tu equipo)
- ✅ **Wait timer: 0 minutos** (opcional: 5 min para seguridad)
- Secrets:
  - `PROD_DATABASE_URL`
  - `PROD_API_URL`
  - `PROD_SECRET_KEY`
  - `PROD_JWT_SECRET`

---

### PASO B: Branch Protection (solo main)

**En GitHub: Settings → Branches → Add rule**

#### Para `main`:
- Branch name pattern: `main`
- ✅ **Require a pull request before merging**
- ✅ **Require approvals: 1**
- ✅ **Require status checks to pass**
  - `test`
  - `Test & Build`
- ✅ **Require branches to be up to date**
- ✅ **Require conversation resolution before merging**
- ✅ **Do not allow bypassing the above settings**

**NO necesitas:**
- ❌ Protección para `develop` (no existe)
- ❌ Protección para `staging` (no existe)

---

### PASO C: Secrets y Variables

**En GitHub: Settings → Secrets and variables → Actions**

#### Repository Secrets (desarrollo local):
```
DATABASE_URL=postgresql://user:pass@localhost:5432/flowly
SECRET_KEY=dev-secret-key
JWT_SECRET_KEY=dev-jwt-secret
```

#### Environment: `staging`
```
STAGING_DATABASE_URL=postgresql://user:pass@staging-db:5432/flowly_staging
STAGING_API_URL=https://staging.flowly.com
STAGING_SECRET_KEY=[generado con: openssl rand -hex 32]
STAGING_JWT_SECRET=[generado con: openssl rand -hex 32]
```

#### Environment: `production`
```
PROD_DATABASE_URL=postgresql://user:pass@prod-db:5432/flowly_prod
PROD_API_URL=https://flowly.com
PROD_SECRET_KEY=[SUPER SEGURO - openssl rand -hex 32]
PROD_JWT_SECRET=[SUPER SEGURO - openssl rand -hex 32]
```

---

## 🔧 Configuración Local

### Variables de Entorno

#### `.env.local` (desarrollo)
```bash
DATABASE_URL=postgresql://user:pass@localhost:5432/flowly_dev
SECRET_KEY=dev-secret-key
JWT_SECRET_KEY=dev-jwt-secret
API_URL=http://localhost:5000
```

#### `.env.staging` (staging environment)
```bash
DATABASE_URL=${STAGING_DATABASE_URL}
SECRET_KEY=${STAGING_SECRET_KEY}
JWT_SECRET_KEY=${STAGING_JWT_SECRET}
API_URL=https://staging.flowly.com
```

#### `.env.production` (production environment)
```bash
DATABASE_URL=${PROD_DATABASE_URL}
SECRET_KEY=${PROD_SECRET_KEY}
JWT_SECRET_KEY=${PROD_JWT_SECRET}
API_URL=https://flowly.com
```

---

## 📝 Comandos Útiles

### Workflow diario
```bash
# Actualizar main
git checkout main
git pull origin main

# Nueva feature (corta!)
git checkout -b feature/quick-feature
# ... hacer cambios ...
git add .
git commit -m "feat: small incremental change"
git push -u origin feature/quick-feature

# En GitHub: Crear PR → main
# Esperar tests → Aprobar → Merge
# CI/CD automático: staging → production
```

### Sincronizar con main (mientras trabajas)
```bash
# Desde tu feature branch
git fetch origin
git rebase origin/main
```

### Ver deployments
```bash
# Verificar workflow en GitHub
gh run list --workflow=main.yml

# Ver últimos tags (releases)
git tag -l
```

### Rollback rápido
```bash
# Ver último tag estable
git tag -l

# Revertir a versión anterior
git checkout v2025.01.05-1430
git push origin main --force  # ⚠️ Solo emergencias
```

---

## ✅ Checklist Pre-Merge a Main

Antes de crear PR a `main`:

- [ ] Tests pasan localmente
- [ ] Frontend build sin errores
- [ ] Feature está **completa** (no código a medio hacer)
- [ ] Si no está completa, usar **Feature Flags**
- [ ] Commit messages son claros
- [ ] Código revisado por ti mismo
- [ ] Sin console.logs o debug code

---

## 🎯 Mejores Prácticas Trunk-Based

### 1. **Feature Branches Cortos**
- ❌ MALO: Feature de 2 semanas
- ✅ BUENO: Feature de 1-3 días
- ✅ MEJOR: Commits directos a main (si tests están completos)

### 2. **Commits Pequeños y Frecuentes**
```bash
# ❌ MALO: 1 commit enorme al final del día
git commit -m "feat: toda la funcionalidad completa"

# ✅ BUENO: Varios commits pequeños durante el día
git commit -m "feat: add database model for users"
git commit -m "feat: add API endpoint for user creation"
git commit -m "feat: add frontend form for user registration"
```

### 3. **Feature Flags para Código Incompleto**
```javascript
// Si una feature toma más de 3 días, usar feature flags
const FEATURE_NEW_DASHBOARD = process.env.FEATURE_NEW_DASHBOARD === 'true';

if (FEATURE_NEW_DASHBOARD) {
  return <NewDashboard />;
} else {
  return <OldDashboard />;
}
```

### 4. **Integración Continua**
- Hacer `git pull origin main` al menos 2 veces al día
- Mergear main a tu feature branch frecuentemente
- Resolver conflictos temprano

### 5. **Code Review Rápido**
- Revisar PRs en < 1 hora (ideal)
- PRs pequeños = reviews más rápidas
- Usar auto-merge cuando tests pasen

---

## 📊 Pipeline de Deployment

```
┌─────────────────────────────────────────────────┐
│  Developer                                      │
│  ├── git commit -m "feat: ..."                 │
│  └── git push origin feature/x                 │
└─────────────────┬───────────────────────────────┘
                  │
┌─────────────────▼───────────────────────────────┐
│  Pull Request → main                            │
│  ├── Auto: Run tests                           │
│  ├── Auto: Build frontend                      │
│  ├── Human: Code review (1 approval)           │
│  └── Auto: Merge when approved                 │
└─────────────────┬───────────────────────────────┘
                  │
┌─────────────────▼───────────────────────────────┐
│  main branch updated                            │
│  Trigger: Trunk CI/CD workflow                 │
└─────────────────┬───────────────────────────────┘
                  │
┌─────────────────▼───────────────────────────────┐
│  Job: Test & Build                              │
│  ├── Run backend tests                         │
│  ├── Run frontend tests                        │
│  └── Build production artifacts                │
└─────────────────┬───────────────────────────────┘
                  │
┌─────────────────▼───────────────────────────────┐
│  Job: Deploy to Staging (auto)                  │
│  ├── Deploy to staging.flowly.com              │
│  ├── Run smoke tests                           │
│  └── Verify health checks                      │
└─────────────────┬───────────────────────────────┘
                  │
┌─────────────────▼───────────────────────────────┐
│  Job: Deploy to Production (manual approval)    │
│  ├── Wait for 1 approval                       │
│  ├── Deploy to flowly.com                      │
│  ├── Run health checks                         │
│  ├── Create git tag (v2025.01.05-1430)         │
│  └── Success! 🎉                                │
└─────────────────────────────────────────────────┘
```

---

## 🔗 Links Útiles

- **Staging:** https://staging.flowly.com
- **Production:** https://flowly.com
- **GitHub Actions:** https://github.com/mauriciosalazarsh/Flowly/actions
- **Releases:** https://github.com/mauriciosalazarsh/Flowly/releases

---

## 🆘 Troubleshooting

### CI/CD falla en tests
```bash
# Correr tests localmente
cd backend && pytest tests/ -v
cd frontend && npm test
```

### Deployment falla
```bash
# Ver logs del workflow
gh run view [run-id] --log

# O en GitHub: Actions → [workflow] → [run] → Logs
```

### Necesito revertir un deploy
```bash
# Opción 1: Revert el commit
git revert HEAD
git push origin main
# Esto triggerea nuevo deploy automático

# Opción 2: Rollback a tag anterior
git tag -l  # Ver tags
git reset --hard v2025.01.05-1200
git push origin main --force  # ⚠️ Solo emergencias
```

---

## 🎓 Ventajas de Trunk-Based para Flowly

✅ **Simplicidad**: Solo 1 branch principal
✅ **Velocidad**: Deploy continuo, sin esperas
✅ **Menos conflictos**: Integración frecuente
✅ **Feedback rápido**: Ves tu código en staging inmediatamente
✅ **Fácil rollback**: Tags claros por deploy
✅ **Moderno**: Usado por Google, Facebook, Netflix

---

**Última actualización:** 2025-11-05
**Mantenido por:** Flowly Team
**Metodología:** Trunk-Based Development
