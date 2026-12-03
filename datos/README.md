# Procedencia de los CSV

Datos de **Open GTA 6 Map (fbritoferreira y colaboradores)**. Se distribuyen bajo [Creative Commons Atribución 4.0 Internacional](https://creativecommons.org/licenses/by/4.0/). [Proyecto original](https://github.com/fbritoferreira/gta6) · [Licencia en la revisión de origen](https://github.com/fbritoferreira/gta6/blob/b57d65c20db2596eb33043724b7246745adc1aa3/LICENSE)

La revisión `b57d65c20db2596eb33043724b7246745adc1aa3` distinguía [ubicaciones](https://github.com/fbritoferreira/gta6/blob/b57d65c20db2596eb33043724b7246745adc1aa3/public/data/locations.json), [lugares](https://github.com/fbritoferreira/gta6/blob/b57d65c20db2596eb33043724b7246745adc1aa3/public/data/places.json) y [categorías](https://github.com/fbritoferreira/gta6/blob/b57d65c20db2596eb33043724b7246745adc1aa3/public/data/categories.json).

La adaptación selecciona nueve campos, traduce los encabezados, añade el nombre de la categoría como tipo cuando el origen carece de él y ordena por categoría e ID. Omite las dos filas que el origen marca con `same_as`, así como los campos de descripción, imágenes y direcciones de lugares reales. El CSV de categorías incluye los recuentos de las categorías presentes en ambas tablas.
