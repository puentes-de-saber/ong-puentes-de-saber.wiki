# Versionado y Releases

## Tags

| Tag | Entrega | Descripción |
|-----|---------|-------------|
| `v0.1.0` | C1 | Estructura HTML semántica |
| `v0.2.0` | C2 | CSS |
| `v0.3.0` | C3 | Bootstrap |
| `v1.0.0` | C4 | JavaScript — sitio completo y funcional |

## Cómo crear un release

```bash
git checkout main
git pull origin main
git tag -a v0.1.0 -m "Descripción del release"
git push origin v0.1.0
```

## Convención de versiones

Seguimos [Semantic Versioning](https://semver.org/):
- `v0.x.0` — entregas parciales, sitio en desarrollo
- `v1.0.0` — primera versión completa y funcional