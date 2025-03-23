# GitFlow y Estrategias de Ramas

## Estructura de ramas principales
| Rama       | Propósito                                                |
|------------|----------------------------------------------------------|
| `main`     | Rama estable para producción y releases oficiales.       |
| `develop`  | Rama de integración continua donde se prueban cambios.   |

## Ramas de trabajo
- Se crean desde `develop`.
- No tienen prefijos estrictos.
- Recomendamos incluir el número de Issue.

### Ejemplo
```
parser-asientos-mejora-#45
correccion-ci-tests-#33
```

## Flujo de trabajo
1. Crear rama desde `develop`.
2. Trabajar y commitear cambios.
3. PR hacia `develop`.
4. Merge de `develop` a `main` para release.
5. Tag en `main`.

## Ejemplo de comandos
```bash
git checkout develop
git pull origin develop
git checkout -b parser-asientos-mejora-#45

# Trabajar y subir
git add .
git commit -m "[Feature]: Añadido parser asientos #45"
git push origin parser-asientos-mejora-#45

# Crear PR a develop
```