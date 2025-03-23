# Manual de Uso

## Requisitos Previos
- Python 3.10+
- Entorno virtual (recomendado)
- Dependencias (`requirements.txt`)

## Pasos básicos
```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

## Ejecutar el parser
```bash
python -m scripts.main   --input_folder data   --output_folder output   --facturas_file MovimientosFacturas.xml   --asientos_file MovimientosAsientos.xml
```

## Ejecutar tests
```bash
pytest
```