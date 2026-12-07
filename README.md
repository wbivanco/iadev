# IADev

Kit de coordinación para desarrollar con Cursor, Codex o Claude Code. El motor se instala una vez por máquina. Cada producto guarda solo su memoria en `ai-system/` y su código en la raíz del propio repo.

## Instalar el motor, una vez por máquina

```bash
git clone <url-de-este-repo> ~/herramientas/iadev
~/herramientas/iadev/install.sh
```

`install.sh` enlaza los skills a `~/.agents/skills/` y a `~/.claude/skills/`, los agentes de Codex a `~/.codex/agents/` y los de Claude Code a `~/.claude/agents/`. No copia nada dentro de los productos y no recorre tus repos. Cursor y Codex leen `~/.agents/skills/`. Claude Code lee `~/.claude/skills/`. Los archivos `.toml` los usa Codex y los `.md` de `.claude/agents/` los usa Claude Code, con el modelo de cada rol; Cursor no los necesita. Cada rol está escrito dos veces (`.toml` y `.md`): si cambiás las instrucciones de uno, cambiá el otro.

## Inicializar cada producto

El script queda en el kit. No lo copies. Parado en la raíz del producto:

```bash
cd ~/proyectos/clinica
git init
~/herramientas/iadev/init.sh
```

`init.sh` crea, si no existen:

- `AGENTS.md`, corto, para que el chat arranque como coordinador
- `ai-system/`, con brief, perfil, backlog y estado en borrador
- las exclusiones `ai-system` y `AGENTS.md` en `.dockerignore`

Si un archivo ya existe, lo deja. El perfil queda con `code_root: .`: el código es la raíz de ese repo.

Después se abre el proyecto en el editor y se escribe la idea. El coordinador sigue el skill `aidev-coordinator` y completa `ai-system/` conversando. Esos archivos se commitean. El motor no.

En otra máquina: clonar el kit, correr `install.sh`, clonar el producto. `AGENTS.md` y `ai-system/` ya vienen en ese clone.

## Actualizar

En el kit:

```bash
git pull
```

Un cambio en un skill o agente que ya estaba enlazado se ve en todos los proyectos. Una carpeta nueva no tiene enlace hasta correr `install.sh` otra vez en esa máquina.

## Despliegue

`ai-system/` y `AGENTS.md` viajan en git y no deben publicarse.

- Docker: `init` los agrega a `.dockerignore`.
- Si el pipeline publica solo `dist/`, `build/` o un binario, no entran al artefacto.
- Si el servidor hace `git pull` del repo completo, excluí `ai-system/` y `AGENTS.md` en esa herramienta (por ejemplo `.vercelignore` o `rsync --exclude`). `.dockerignore` en ese caso no actúa.

## Permisos de Claude Code

`init` crea `.claude/settings.json` si no existe. Claude Code edita archivos sin pedir confirmación en cada uno (`acceptEdits`), sigue pidiendo permiso para los comandos de terminal y tiene prohibidos `git push`, `rm -rf` y leer `.env`. El control está en dos puntos: aprobar la tarea antes de empezar y revisar el diff completo al cerrarla.

Agregá en `allow` los comandos de calidad del Perfil para que no pidan confirmación, por ejemplo en Laravel:

```json
"Bash(php artisan test:*)", "Bash(./vendor/bin/pint:*)"
```

Ese archivo se commitea en el producto. Las preferencias personales van en `.claude/settings.local.json`, que no se commitea.

## Proyecto que ya tenía IADev

En la raíz de ese repo:

```bash
~/herramientas/iadev/init.sh
```

`init` lo pasa a la estructura nueva:

- Mueve el contenido de `workspace/` a la raíz. Si ese nombre ya existe en la raíz, no mueve nada y lo dice.
- Une `.gitignore` y `.dockerignore` si hay uno en la raíz y otro en `workspace/`.
- Deja `ai-system/` como está y, si faltaba, escribe `code_root: .`.
- Reemplaza `AGENTS.md` por el corto. El anterior queda en `AGENTS.md.iadev-bak`.
- Quita los skills `aidev-*` y los agentes de IADev copiados en el repo. Un skill con otro nombre se conserva.

No hace commit. Si el repo es git, el renombre del código queda preparado en el index.

## Varias herramientas en un mismo producto

Se puede usar Claude Code para tareas complejas y Cursor para las simples. El Perfil guarda el mapa complejidad→herramienta y cada tarea del Backlog tiene su complejidad; el Coordinador recomienda dónde correrla. `init` crea un `CLAUDE.md` con `@AGENTS.md` para que Claude Code siga el mismo flujo. Detalle en `ai-system/docs/adoption-guide.md`.

## Skill de un solo producto

Va en ese repo, en `.agents/skills/nombre/SKILL.md`, y se commitea ahí. Convive con los skills del home. `install.sh` no lo pisa.

El detalle del ciclo de trabajo está en [ai-system/docs/adoption-guide.md](ai-system/docs/adoption-guide.md).
