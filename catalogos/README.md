# Catálogos de alimentos CONTROL

Datos de referencia separados de los registros personales. `indice.json` enumera las tablas que consulta la aplicación. Para añadir otra fuente, crear un JSON con `name`, `credit`, `nutrients` (key, label, unit) y `foods` (filas [id, nombre, categoría, valores por 100 g, alias opcional]), y agregar su nombre al índice. Las claves kcal, prot, gluc y lip permiten registrar porciones; valores ausentes permanecen nulos y no se usan como cero.

CIQUAL 2025: Anses. 2025. Ciqual French food composition table. https://doi.org/10.5281/zenodo.17550133. Licencia abierta Etalab 2.0. Transformación de los 67 componentes disponibles en https://github.com/ar11tehau/food/blob/main/data/ciqual.json. Nombres de origen en francés. Los valores con `<` o `tr` se conservan. No contiene datos privados.
