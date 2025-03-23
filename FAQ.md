# FAQ - Preguntas Frecuentes

## ❓ ¿Qué pasa si el XML tiene errores?
- El parser detiene la ejecución y muestra el error.
- Revisa el log y corrige el XML.

## ❓ ¿Cómo añado una nueva cuenta de equivalencias?
- Edita el CSV en `mappings/cuentas_equivalencias.csv`.
- Sigue el formato `codigo_sage,codigo_odoo`.

## ❓ ¿Qué hacer si falla el CI?
1. Revisa los logs de GitHub Actions.
2. Ejecuta pytest localmente.
3. Verifica que los archivos de entrada estén correctos.