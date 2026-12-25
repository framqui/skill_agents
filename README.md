# skill_agents

Skills personales para desarrollar software. Cada skill es una carpeta con instrucciones. El agente la lee cuando la invocas.

El trabajo va en este orden: especificar la idea, armar el plan, construir y documentar.

La carpeta de origen es `skills/`. Este repositorio también trae las skills en `.agents/skills/` y `.cursor/skills/`, que son las carpetas que un agente lee cuando trabaja dentro de este repo.

Copia solo lo que vas a usar.

## Inicio rápido

Instálalas una vez en tu máquina, en la carpeta personal que lee tu agente. `~/.agents/skills/` o `~/.cursor/skills/` sirven las dos. No hace falta copiarlas a las dos si tu agente lee una.

```bash
git clone https://github.com/framqui/skill_agents.git /tmp/skill_agents
mkdir -p ~/.agents/skills
cp -R /tmp/skill_agents/skills/brainstorming ~/.agents/skills/
cp -R /tmp/skill_agents/skills/writing-plans ~/.agents/skills/
cp -R /tmp/skill_agents/skills/development ~/.agents/skills/
cp -R /tmp/skill_agents/skills/documentation ~/.agents/skills/
```

Abre una sesión nueva del agente y escribe `/`. Tienen que aparecer `brainstorming`, `writing-plans`, `development` y `documentation`.

Si una sesión en la nube tiene que leerlas, cópialas al proyecto en `.agents/skills/` o `.cursor/skills/` y deja esos archivos en el repositorio.

## Skills

| Skill | Para qué sirve | Invocación |
|---|---|---|
| [`brainstorming`](skills/brainstorming/) | Especificar y desglosar una idea. No arma el plan y no programa. | `/brainstorming` |
| [`writing-plans`](skills/writing-plans/) | Armar el plan a partir de una especificación aprobada. No ejecuta el desarrollo. | `/writing-plans` |
| [`development`](skills/development/) | Construir el software siguiendo el plan aprobado. Si algo no se entiende o falta definirlo, pregunta. | `/development` |
| [`documentation`](skills/documentation/) | Documentar el repositorio o el proyecto. Escribe o actualiza la documentación a partir de lo que el proyecto ya hace. | `/documentation` |

En un repositorio de software, `brainstorming` guarda el diseño en `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md`. `writing-plans` guarda el plan en `docs/superpowers/plans/YYYY-MM-DD-<feature-name>.md`.

El código, los nombres de archivos, los comandos y las instrucciones de la skill van en inglés. Los textos que ves tú usan el idioma que definas. Si no defines uno, el valor por defecto es español.

## Uso

Especifica la idea:

```text
/brainstorming
Quiero especificar y desglosar esta idea: ...
No armes el plan todavía.
No escribas código.
```

Lee el diseño, corrígelo si hace falta y apruébalo.

Arma el plan:

```text
/writing-plans
Usa la especificación que acabas de aprobar.
Arma solo el plan.
No escribas código.
```

Revisa el plan antes de construir.

Desarrolla:

```text
/development
Ejecuta el plan aprobado.
Si algo no se entiende o falta definirlo, pregúntame antes de seguir.
```

Documenta:

```text
/documentation
Documenta el README.
```

Si pides el README, la skill lee el proyecto y escribe o actualiza `README.md` con lo que el código realmente hace.

## Qué hay en el repositorio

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

.agents/skills/
.cursor/skills/
LICENSE
LICENSE-APACHE-2.0
NOTICE
README.md
```

Copia la carpeta entera. Si copias solo `SKILL.md` de `brainstorming`, la skill queda incompleta.

`.agents/skills/` y `.cursor/skills/` ya incluyen `disable-model-invocation: true` en las cuatro skills, para que el agente las use solo cuando las llamas. Si copias desde `skills/` y quieres lo mismo, añade esa línea en el `SKILL.md` de `brainstorming` y de `writing-plans`. `development` y `documentation` ya la traen.

```yaml
disable-model-invocation: true
```

No cambies el `name`. Tiene que seguir coincidiendo con el nombre de la carpeta.

## Si el agente no las muestra

Revisa que:

- copiaste la carpeta completa
- el nombre de la carpeta coincide con el `name` de `SKILL.md`
- existe `SKILL.md` dentro de esa carpeta
- la carpeta está en `~/.agents/skills/`, `~/.cursor/skills/`, `.agents/skills/` o `.cursor/skills/`
- si el agente trabaja en la nube, las skills del proyecto están en el repositorio
- abriste una sesión nueva después de copiarlas o de subirlas

## Origen

`brainstorming` y `writing-plans` vienen de [obra/superpowers](https://github.com/obra/superpowers), licencia MIT. La copia de origen es el commit `522986dabe61efd8bee711a6ffe30df679cf6195`. Ver `LICENSE` y `NOTICE`.

`documentation` viene de [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins/blob/main/engineering/skills/documentation/SKILL.md), licencia Apache-2.0. La copia de origen es el commit `4fa3cb92e2942d6594200fa8d2c800708e086072`. Esta copia añade la regla de idioma y el flujo para documentar el README cuando se pide. Ver `LICENSE-APACHE-2.0` y `NOTICE`.

`development` se escribió en este repositorio.
