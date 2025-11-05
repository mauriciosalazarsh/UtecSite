# 🚀 Guía de Deployment - Flowly

## 📊 Arquitectura de Branches

```
main (production)          ← Solo código en producción
  ↑
staging (pre-production)   ← Testing antes de producción
  ↑
develop (development)      ← Desarrollo activo
  ↑
feature/* (features)       ← Nuevas funcionalidades
hotfix/* (hotfixes)        ← Correcciones urgentes
```

---

## 🔄 Flujo de Trabajo (GitFlow)

### 1. Desarrollo de Nueva Funcionalidad

```bash
# 1. Crear feature branch desde develop
git checkout develop
git pull origin develop
git checkout -b feature/nombre-funcionalidad

# 2. Hacer cambios y commits
git add .
git commit -m "feat: descripción del cambio"

# 3. Push y crear Pull Request
git push -u origin feature/nombre-funcionalidad
```

**En GitHub:**
- Crear PR de `feature/nombre-funcionalidad` → `develop`
- Esperar checks automáticos
- Obtener code review
- Merge cuando esté aprobado

---

### 2. Deploy a Development

```bash
# Los cambios mergeados a develop se despliegan automáticamente
git checkout develop
git merge feature/nombre-funcionalidad
git push origin develop
```

**Automático:**
- ✅ GitHub Actions corre tests
- ✅ Build del frontend
- ✅ Deploy a environment: development
- 🔗 URL: https://dev.flowly.com

---

### 3. Deploy a Staging (Pre-producción)

```bash
# Cuando develop está estable, promover a staging
git checkout staging
git pull origin staging
git merge develop
git push origin staging
```

**Automático:**
- ✅ Corre todos los tests
- ✅ Linting y validaciones
- ✅ Build optimizado
- ⏸️ **Requiere 1 aprobación** manual
- ✅ Deploy a environment: staging
- 🔗 URL: https://staging.flowly.com

**En GitHub:**
- Ve a Actions → Staging deployment
- Click en "Review deployments"
- Aprobar el deployment

---

### 4. Deploy a Production

```bash
# Cuando staging está probado y validado
git checkout main
git pull origin main
git merge staging
git push origin main
```

**Automático:**
- ✅ Tests completos + coverage
- ✅ Security scanning (bandit, npm audit)
- ✅ Lint y validaciones
- ⏸️ **Requiere 2 aprobaciones** + wait time
- ✅ Backup automático
- ✅ Deploy a environment: production
- ✅ Health checks post-deployment
- ✅ Git tag automático (vYYYY.MM.DD-HHMM)
- 🔗 URL: https://flowly.com

**En GitHub:**
- Ve a Actions → Production deployment
- Click en "Review deployments"
- **2 personas** deben aprobar
- Esperar timer de seguridad (5 min)
- Deploy se ejecuta automáticamente

---

## 🔐 Configuración de GitHub

### PASO A: Protección de Branches

**En GitHub: Settings → Branches → Add rule**

#### Para `main`:
- Branch name pattern: `main`
- ✅ Require a pull request before merging
- ✅ Require approvals: 2
- ✅ Require status checks to pass
  - `test`
  - `lint-and-test`
- ✅ Require branches to be up to date
- ✅ Do not allow bypassing the above settings
- ✅ Restrict who can push: Admin only

#### Para `staging`:
- Branch name pattern: `staging`
- ✅ Require a pull request before merging
- ✅ Require approvals: 1
- ✅ Require status checks to pass
  - `test`

#### Para `develop`:
- Branch name pattern: `develop`
- ✅ Require a pull request before merging
- ✅ Require approvals: 1
- ✅ Require status checks to pass
  - `lint-and-test`

---

### PASO B: GitHub Environments

**En GitHub: Settings → Environments**

#### Environment: `development`
- Deployment branches: `develop` only
- No protection rules (deploy inmediato)

#### Environment: `staging`
- Deployment branches: `staging` only
- ✅ Required reviewers: 1 persona
- Secrets:
  - `STAGING_DATABASE_URL`
  - `STAGING_API_URL`

#### Environment: `production`
- Deployment branches: `main` only
- ✅ Required reviewers: 2 personas
- ✅ Wait timer: 5 minutes
- Secrets:
  - `PROD_DATABASE_URL`
  - `PROD_API_URL`
  - `PROD_SECRET_KEY`
  - `PROD_JWT_SECRET`

---

### PASO C: Secrets y Variables

**En GitHub: Settings → Secrets and variables → Actions**

#### Repository Secrets (compartidos):
```
DATABASE_URL
SECRET_KEY
JWT_SECRET_KEY
```

#### Environment-specific Secrets:
- **Development:**
  - `DEV_DATABASE_URL`
  - `DEV_API_URL`

- **Staging:**
  - `STAGING_DATABASE_URL`
  - `STAGING_API_URL`

- **Production:**
  - `PROD_DATABASE_URL`
  - `PROD_API_URL`
  - `PROD_SECRET_KEY`
  - `PROD_JWT_SECRET`

---

## 🔧 Configuración Local

### Variables de Entorno por Ambiente

#### `.env.development`
```bash
DATABASE_URL=postgresql://user:pass@localhost:5432/flowly_dev
SECRET_KEY=dev-secret-key
JWT_SECRET_KEY=dev-jwt-secret
API_URL=http://localhost:5000
```

#### `.env.staging`
```bash
DATABASE_URL=postgresql://user:pass@staging-db:5432/flowly_staging
SECRET_KEY=${STAGING_SECRET_KEY}
JWT_SECRET_KEY=${STAGING_JWT_SECRET}
API_URL=https://staging.flowly.com
```

#### `.env.production`
```bash
DATABASE_URL=${PROD_DATABASE_URL}
SECRET_KEY=${PROD_SECRET_KEY}
JWT_SECRET_KEY=${PROD_JWT_SECRET}
API_URL=https://flowly.com
```

---

## 📝 Comandos Útiles

### Verificar estado de branches
```bash
git branch -a
git log --oneline --graph --all --decorate
```

### Sincronizar con remoto
```bash
git fetch --all --prune
```

### Ver deployments activos
```bash
# En GitHub web: Actions → Deployments
# O usar gh CLI:
gh run list --workflow=production.yml
```

### Rollback en caso de emergencia
```bash
# En production
git revert HEAD
git push origin main

# O revertir a commit específico
git revert <commit-hash>
git push origin main
```

---

## 🚨 Hotfixes (Correcciones Urgentes)

Cuando hay un bug crítico en producción:

```bash
# 1. Crear hotfix desde main
git checkout main
git pull origin main
git checkout -b hotfix/descripcion-bug

# 2. Hacer fix y commit
git add .
git commit -m "hotfix: descripción del fix"

# 3. Push y crear PR directo a main
git push -u origin hotfix/descripcion-bug
```

**Luego:**
- Crear PR de `hotfix/*` → `main`
- Fast-track approval (solo 1 reviewer)
- Merge y deploy
- **IMPORTANTE:** Mergear el hotfix de vuelta a staging y develop:
  ```bash
  git checkout staging
  git merge main
  git push origin staging

  git checkout develop
  git merge staging
  git push origin develop
  ```

---

## ✅ Checklist de Deployment

### Antes de deploy a Staging:
- [ ] Todos los tests pasan localmente
- [ ] Frontend build sin errores
- [ ] Migrations de BD revisadas
- [ ] Environment variables actualizadas
- [ ] Code review completado

### Antes de deploy a Production:
- [ ] Staging completamente probado
- [ ] Tests E2E ejecutados
- [ ] Performance testing OK
- [ ] Security scan sin vulnerabilidades críticas
- [ ] Backup de BD producción realizado
- [ ] Rollback plan preparado
- [ ] Team notificado del deployment
- [ ] Documentación actualizada

---

## 📊 Monitoreo Post-Deployment

### Health checks automáticos:
- Backend: `https://flowly.com/api/health`
- Frontend: `https://flowly.com`
- Database connectivity: Verificado en deployment

### Logs en tiempo real:
```bash
# Docker logs
docker-compose logs -f backend
docker-compose logs -f frontend

# Sistema
journalctl -u flowly -f
```

### Métricas a monitorear:
- Response time API
- Error rate
- Database connections
- Memory/CPU usage
- User traffic

---

## 🎯 Mejores Prácticas

1. **Nunca hacer push directo a main**
   - Siempre usar Pull Requests
   - Esperar aprobaciones requeridas

2. **Commits semánticos:**
   ```
   feat: nueva funcionalidad
   fix: corrección de bug
   docs: documentación
   style: formateo
   refactor: refactorización
   test: tests
   chore: tareas de mantenimiento
   ```

3. **Testing antes de merge:**
   - Tests unitarios locales
   - Build del frontend exitoso
   - Linting sin errores

4. **Code review:**
   - Al menos 1 reviewer en develop/staging
   - Al menos 2 reviewers en production
   - Revisar cambios de seguridad cuidadosamente

5. **Comunicación:**
   - Notificar al team antes de deploy a production
   - Documentar cambios en CHANGELOG
   - Actualizar documentación técnica

---

## 🔗 Links Útiles

- **Development:** https://dev.flowly.com
- **Staging:** https://staging.flowly.com
- **Production:** https://flowly.com
- **GitHub Actions:** https://github.com/[user]/flowly/actions
- **Documentation:** README.md

---

## 🆘 Troubleshooting

### Deployment falla en tests:
```bash
# Correr tests localmente
cd backend && pytest tests/ -v
cd frontend && npm test
```

### Deployment falla en build:
```bash
# Verificar build localmente
cd frontend && npm run build
```

### Environment secrets faltantes:
```bash
# Verificar en GitHub: Settings → Environments → [env] → Secrets
```

### Rollback necesario:
```bash
# Ver último tag de producción
git tag -l
# Revertir a tag anterior
git checkout v2024.11.04-1430
git push origin main --force  # ⚠️ Solo en emergencias
```

---

**Última actualización:** 2025-11-05
**Mantenido por:** Flowly Team
