# Test Projects for SCA Vulnerabilities

Proyectos de prueba con dependencias vulnerables para testear dependabot.

## Estructura

```
npm_vuln/
├── v2/           # Proyecto npm (package-lock.json v2)
├── yarn/         # Proyecto yarn (yarn.lock)
└── pnpm/         # Proyecto pnpm (pnpm-lock.yaml) - TODO
```

## Dependencias vulnerables en todos:

- axios@0.21.1
- express@4.16.0
- lodash@4.17.15
- minimist@1.2.5
- moment@2.29.1

## Comandos para dependabot dry-run:

### NPM (v2/)
```bash
SECURITY_ADVISORIES='[{"dependency-name":"lodash","affected-versions":["< 4.17.21"]}]' \
bin/dry-run.rb npm_and_yarn USER/REPO --dir="/v2"
```

### Yarn (yarn/)
```bash
SECURITY_ADVISORIES='[{"dependency-name":"lodash","affected-versions":["< 4.17.21"]}]' \
bin/dry-run.rb npm_and_yarn USER/REPO --dir="/yarn"
```

### pnpm (pnpm/) - TODO
```bash
SECURITY_ADVISORIES='[{"dependency-name":"lodash","affected-versions":["< 4.17.21"]}]' \
bin/dry-run.rb npm_and_yarn USER/REPO --dir="/pnpm"
```

