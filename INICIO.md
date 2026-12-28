# Inicio: publicar y reutilizar esta plantilla SDD

## 1. Subir esta plantilla a GitHub (una sola vez)

Desde la carpeta de la plantilla (`D:\sdd-project-template-opencode`):

```powershell
git config --global credential.helper manager
git init
git add .
git commit -m "Plantilla SDD base"
git branch -M main
git remote add origin https://github.com/JhonMercado/sdd-project-template-opencode.git
git push -u origin main
```

Notas:
- `specs/.gitkeep` existe para que Git no ignore la carpeta vacía `specs/` (al igual que `src/.gitkeep` y `tests/.gitkeep`).
- `.gitignore` protege secretos (`.env`, claves, credenciales); `.env.example` sí se versiona.
- Si Git no tiene guardadas tus credenciales, la primera vez se abrirá el gestor de credenciales de Windows; usa tu usuario `JhonMercado` y un *Personal Access Token* si te pide contraseña.

## 2. Activarla como plantilla en GitHub

En el repo `JhonMercado/sdd-project-template-opencode`:

**Settings → General → marcar «Template repository» ✔**

Esto habilita el botón **«Use this template»** y permite crear repositorios nuevos con historial limpio (sin arrastrar el historial de la plantilla). Funciona también si el repo es privado.

## 3. Copiarla en cada proyecto nuevo

**Desde la web:** en el repo de la plantilla → **Use this template → Create a new repository** → nombre del proyecto → crear.

**Desde terminal (sin `gh`):**
```powershell
git clone --depth 1 https://github.com/JhonMercado/sdd-project-template-opencode.git mi-proyecto
cd mi-proyecto
Remove-Item -Recurse -Force .git
git init
```

**Con GitHub CLI (si la tienes instalada):**
```powershell
gh repo create mi-proyecto --template JhonMercado/sdd-project-template-opencode --private --clone
```

---

### Al arrancar cada proyecto copiado
Selecciona `@coordinator` en OpenCode con `Shift+Tab` (o `<Leader>+a`) y escribe tu primera funcionalidad o cambio: la fase 0 te pedirá completar `docs/constitution.md`, generar `AGENTS.md` con `@create-agents-md` y, si existe, leer `plan_proyecto.md` para proponerte el primer ítem del sprint (si no existe, no bloquea). Después trabajas una spec a la vez, y el agente explica lo aplicado y para hasta que confirmes antes de avanzar; al cerrar te recuerda hacer `commit` y `git push` (nunca los ejecuta).
