# Práctica 6: Hoja de Ejercicios 5

Resolución de la Hoja de Ejercicios 5 de la asignatura **Bioinformática en laboratorio** (estructuras 3D de proteínas). Los ejercicios se resuelven en un único cuaderno de Jupyter con [Biopython](https://biopython.org/), [py3Dmol](https://3dmol.org/) y [MUSCLE](https://github.com/rcedgar/muscle).

## Autores

- Pablo Cabeza Lantigua
- Fabio Nesta Arteaga Cabrera

## Contenido de los ejercicios

| Ejercicio | Tema | Qué hace |
|---|---|---|
| 1 | Hemoglobina humana (1A3N) | Visualiza la estructura y calcula una distancia entre átomos, un ángulo diedro y el centro de masas. |
| 2 | Lisozima de gallina (1LYZ) | Visualiza la estructura, cuenta los átomos, calcula un ángulo y localiza el átomo central de la lista. |
| 3 | Orexinas A (1WSO) y B (1CQ0) | Alinea las secuencias, busca homólogos de la orexina-A con BLAST en `nr`, construye un árbol Neighbor Joining y compara la mayor distancia entre átomos de las dos estructuras. |

## Estructura del repositorio

```
.
├── datos/                      Estructuras (mmCIF) y secuencias (FASTA) del RCSB PDB
├── resultados/                 Salida de BLAST, secuencias elegidas, su alineamiento y el árbol
├── T06 - ... Hoja de Ejercicios 5.pdf   Enunciado
├── ejercicios.ipynb            Cuaderno con la resolución
├── pyproject.toml              Dependencias
└── uv.lock                     Versiones fijadas
```

## Requisitos

- Python 3.12 o superior.
- [uv](https://docs.astral.sh/uv/) como gestor de entornos y dependencias.
- Dependencias (en `pyproject.toml`): `biopython`, `matplotlib`, `py3dmol` y `python-dotenv`. Para el cuaderno, `ipykernel`, `nbconvert` y `nbformat` (grupo de desarrollo).
- MUSCLE 5.3.
- Conexión a internet para ver las estructuras 3D (`py3Dmol` carga su visor de la web) y para repetir la búsqueda BLAST.

## Instalación de MUSCLE

MUSCLE es un ejecutable independiente, no una librería de Python. Se descarga de <https://github.com/rcedgar/muscle/releases/tag/v5.3> y se guarda **fuera del repositorio**.

### Windows

1. Descarga [`muscle-win64.v5.3.exe`](https://github.com/rcedgar/muscle/releases/download/v5.3/muscle-win64.v5.3.exe).
2. Guárdalo en una carpeta, por ejemplo `C:/dev/BIOINFORMATICA/muscle/`.
3. Comprueba que funciona: `C:/dev/BIOINFORMATICA/muscle/muscle-win64.v5.3.exe -version`.

### Linux

```bash
mkdir -p ~/muscle
curl -L -o ~/muscle/muscle https://github.com/rcedgar/muscle/releases/download/v5.3/muscle-linux-x86.v5.3
chmod +x ~/muscle/muscle
~/muscle/muscle -version
```

En equipos ARM, el fichero es `muscle-aarch64.v5.3`.

## Instalación y ejecución

1. Clona el repositorio y entra en la carpeta.
2. Instala las dependencias con `uv sync`.
3. Crea un fichero `.env` en la raíz (está en `.gitignore`) con la ruta del ejecutable y tu correo:

   ```
   MUSCLE_EXE=C:/dev/BIOINFORMATICA/muscle/muscle-win64.v5.3.exe
   NCBI_EMAIL=tu_correo@ejemplo.com
   ```

   El correo solo hace falta para repetir la búsqueda BLAST, porque el NCBI pide identificarse.

4. Abre `ejercicios.ipynb` con el kernel de `.venv`, o ejecútalo entero con:

   ```bash
   uv run python -m nbconvert --to notebook --execute --inplace ejercicios.ipynb
   ```

BLAST solo se lanza si no existe `resultados/blast_orexina_a.xml` (tarda unos minutos). MUSCLE se ejecuta cada vez. Las estructuras y secuencias de `datos/` se descargan del RCSB PDB solo si no están.

GitHub no muestra las vistas 3D: para verlas hay que abrir el cuaderno en Jupyter o VS Code.

## Decisiones y notas

- **Aguas.** En el ejercicio 1 el último residuo es el último aminoácido (ARG 141), no una molécula de agua. En el ejercicio 2 la lista de átomos es la completa, aguas incluidas.
- **Hipocretina y orexina.** La hipocretina-1 es la orexina-A, así que en BLAST se busca solo esa secuencia.
- **Árbol.** Se usa la secuencia humana y las 9 primeras secuencias distintas de BLAST que la cubren entera.
- **Modelos de RMN.** La comparación de distancias usa el primer modelo de cada estructura.

## Resultados principales

- Hemoglobina: distancia O-O de 22.228 Å, diedro N-CA-C-O de -25.67° y centro de masas en (14.434, 2.012, 13.187).
- Lisozima: 1102 átomos (del N de LYS 1 al O de HOH 230), ángulo N-CA-C de 118.36° y átomo central en PRO 70 de la cadena A.
- Orexinas: 42.4 % de identidad y 51.5 % de similitud (BLOSUM62) en el alineamiento global.
- La orexina-A tiene la mayor distancia entre átomos: 36.60 Å frente a 34.73 Å.

## Licencia

Consulta el fichero [LICENSE](LICENSE).
