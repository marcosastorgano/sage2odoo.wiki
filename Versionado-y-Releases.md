# Versionado y Releases

## Versionado Semántico (SemVer)
```
MAJOR.MINOR.PATCH
```

## Normas
- MAJOR: Cambios incompatibles con versiones anteriores.
- MINOR: Nuevas funcionalidades sin romper compatibilidad.
- PATCH: Corrección de errores y mejoras menores.

## Proceso de Release
1. Merge de `develop` a `main`:
   ```bash
   git checkout main
   git merge develop
   ```
2. Crear y subir el tag de versión:
   ```bash
   git tag -a v1.0.0 -m "Release 1.0.0"
   git push origin v1.0.0
   ```