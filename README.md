# TetraKCGN
busqueda de homologia, sintenia, pseudogenización

Curación de Base de Datos: Se filtraron 17 ensamblajes de genomas de Echinodermata disponibles en NCBI, seleccionando un único representante (priorizando nivel cromosómico) por especie, resultando en 15 genomas diana.

Búsqueda de Ortólogos: Se implementó un pipeline híbrido local. Primero, se utilizaron los Modelos Ocultos de Markov (phmmer) sobre los proteomas anotados. Como estrategia de respaldo (fallback), si el proteoma no estaba disponible, se ejecutó tblastn directamente sobre los scaffolds genómicos.

Filtro Estructural: Se agruparon los hits por proteína diana (Target_ID) y se exigió la presencia de al menos 3 de los 4 dominios de poro originales del erizo de mar para considerar a la proteína como un candidato tetraKCNG.

Extracción Final: Se identificó una única proteína ortóloga en 13 de las especies de equinodermos. Sus secuencias completas fueron descargadas automáticamente vía NCBI E-utilities y empaquetadas junto al query original para el alineamiento (MAFFT) y reconstrucción filogenética (IQ-TREE).

