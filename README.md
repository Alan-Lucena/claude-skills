# alan-skills

Marketplace de skills de Claude Code.

## Skills

- **remediar**: remediacion segura de hallazgos de auditoria/pentest. Triage por
  severidad e irreversibilidad, plan antes de tocar auth o borrar infra,
  verificacion re-ejecutando el exploit, chequeo de regresion, tests de guardrail
  y auto-chequeos contra fixes decorativos. Se invoca con `/remediar` o se dispara
  solo al decir "remediar vulnerabilidades", "corregir los hallazgos", etc.

## Instalar

En Claude Code:

```
/plugin marketplace add Alan-Lucena/claude-skills
/plugin install remediar@alan-skills
```

Reemplaza `Alan-Lucena/claude-skills` por tu `usuario/repo` de GitHub si lo
publicas en otra cuenta. Tambien funciona con la URL completa del repo o una ruta
local.

## Estructura

```
claude-skills/
├── .claude-plugin/
│   └── marketplace.json      # manifiesto del marketplace (lista de plugins)
└── remediar/
    ├── .claude-plugin/
    │   └── plugin.json        # manifiesto del plugin
    └── skills/
        └── remediar/
            └── SKILL.md       # el skill
```

Para agregar otra skill: crea otra carpeta plugin con su `plugin.json` y
`skills/<nombre>/SKILL.md`, y registrala en `plugins` de `marketplace.json`.
