# skill_agents

Repositorio de skills para agentes. Aquí están las carpetas que un proyecto puede descargar y copiar para que un agente las lea.

Una skill no es un programa. Es una carpeta con instrucciones. La unidad que se descarga es la carpeta completa.

## Skills incluidas

| Skill | Para qué sirve | Invocación explícita |
|---|---|---|
| [`brainstorming`](skills/brainstorming/) | Especificar y desglosar una idea | `/brainstorming` |
| [`writing-plans`](skills/writing-plans/) | Armar el plan a partir de una especificación aprobada | `/writing-plans` |
| [`development`](skills/development/) | Construir el software siguiendo el plan aprobado | `/development` |
| [`documentation`](skills/documentation/) | Documentar el repositorio o el proyecto | `/documentation` |

Orden de uso:

1. Llamas a `brainstorming` y cierras la especificación.
2. Apruebas esa especificación.
3. Llamas a `writing-plans` y obtienes el plan.
4. Apruebas el plan.
5. Llamas a `development` para construir.
6. Llamas a `documentation` cuando quieras documentar el repositorio o el proyecto.

`brainstorming` no arma el plan y no programa. `writing-plans` no ejecuta el desarrollo. `development` no inventa requisitos: si algo no se entiende o falta definirlo, pregunta. `documentation` no cambia el código: escribe o actualiza la documentación a partir de lo que el proyecto ya hace.

## Origen

`brainstorming` y `writing-plans` vienen de [obra/superpowers](https://github.com/obra/superpowers), licencia MIT. La copia de origen es el commit `522986dabe61efd8bee711a6ffe30df679cf6195`.

`documentation` viene de [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins/blob/main/engineering/skills/documentation/SKILL.md), licencia Apache-2.0. La copia de origen es el commit `4fa3cb92e2942d6594200fa8d2c800708e086072`.

`development` se escribió en este repositorio.

## Qué hay en cada carpeta

```text
skills/
├── brainstorming/
│   ├── SKILL.md
│   ├── builder-check-prompt.md
│   ├── visual-companion.md
│   └── scripts/
│       ├── frame-template.html
│       ├── helper.js
│       ├── server.cjs
│       ├── start-server.sh
│       └── stop-server.sh
├── writing-plans/
│   └── SKILL.md
├── development/
│   └── SKILL.md
└── documentation/
    └── SKILL.md
```

Copia la carpeta entera. Si copias solo `SKILL.md` de `brainstorming`, la skill queda incompleta.

## Cómo usarlas desde cero

### 1. Clona este repo

```bash
git clone https://github.com/framqui/skill_agents.git /tmp/skill_agents
```

### 2. Entra al proyecto donde el agente va a trabajar

```bash
cd /ruta/a/tu-proyecto
```

### 3. Copia las carpetas al directorio que lee el agente

Para Cursor, Grok Build o Codex:

```bash
mkdir -p .agents/skills
cp -R /tmp/skill_agents/skills/brainstorming .agents/skills/
cp -R /tmp/skill_agents/skills/writing-plans .agents/skills/
cp -R /tmp/skill_agents/skills/development .agents/skills/
cp -R /tmp/skill_agents/skills/documentation .agents/skills/
```

Si usas Claude Code:

```bash
mkdir -p .claude/skills
cp -R /tmp/skill_agents/skills/brainstorming .claude/skills/
cp -R /tmp/skill_agents/skills/writing-plans .claude/skills/
cp -R /tmp/skill_agents/skills/development .claude/skills/
cp -R /tmp/skill_agents/skills/documentation .claude/skills/
```

Para tenerlas en todos tus proyectos de esa máquina:

```bash
mkdir -p ~/.agents/skills
cp -R /tmp/skill_agents/skills/brainstorming ~/.agents/skills/
cp -R /tmp/skill_agents/skills/writing-plans ~/.agents/skills/
cp -R /tmp/skill_agents/skills/development ~/.agents/skills/
cp -R /tmp/skill_agents/skills/documentation ~/.agents/skills/
```

### 4. Haz que solo se usen cuando tú las llames

Por defecto, un agente puede activar una skill sola si cree que encaja. Para evitar eso, abre el `SKILL.md` de cada skill copiada y añade esto en el bloque inicial, entre las dos líneas `---`:

```yaml
disable-model-invocation: true
```

No cambies el `name`. Tiene que seguir coincidiendo con el nombre de la carpeta.

### 5. Abre una sesión nueva del agente

El agente descubre las skills al empezar. Si la sesión ya estaba abierta, ciérrala y vuelve a abrirla en ese proyecto.

### 6. Comprueba que las lee

Escribe `/` en el chat. Tienen que aparecer `brainstorming`, `writing-plans`, `development` y `documentation`.

### 7. Especifica la idea

```text
/brainstorming
Quiero especificar y desglosar esta idea: ...
No armes el plan todavía.
No escribas código.
```

Lee el diseño, corrígelo si hace falta y apruébalo. El resultado de este paso es la especificación.

### 8. Arma el plan

```text
/writing-plans
Usa la especificación que acabas de aprobar.
Arma solo el plan.
No escribas código.
```

El resultado de este paso es el plan de tareas. Revísalo antes de construir.

### 9. Desarrolla

```text
/development
Ejecuta el plan aprobado.
Si algo no se entiende o falta definirlo, pregúntame antes de seguir.
```

### 10. Documenta

```text
/documentation
Documenta el README.
```

Si pides el README, la skill lee el proyecto y escribe o actualiza `README.md` con lo que el código realmente hace. El texto visible queda en el idioma que definas. Si no defines uno, el valor por defecto es español.

## Dónde lee las skills cada agente

| Agente | Carpeta del proyecto | Carpeta personal |
|---|---|---|
| Cursor / Grok Build | `.agents/skills/` o `.cursor/skills/` | `~/.agents/skills/` o `~/.cursor/skills/` |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| Codex | `.agents/skills/` | `~/.agents/skills/` |

Claude Code no lee `.agents/skills/`. Si usas Claude Code, copia las carpetas a `.claude/skills/`.

## Si el agente no las muestra

Revisa que:

- copiaste la carpeta completa
- el nombre de la carpeta coincide con el `name` de `SKILL.md`
- existe `SKILL.md` dentro de esa carpeta
- la carpeta está en el directorio de skills de ese agente
- abriste una sesión nueva después de copiarlas
