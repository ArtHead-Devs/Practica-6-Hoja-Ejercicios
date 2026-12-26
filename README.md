# Práctica 6: Hoja de Ejercicios 5

Resolución de la Hoja de Ejercicios 5 de la asignatura **Bioinformática en laboratorio** (estructuras 3D de proteínas). Los ejercicios se resuelven en un único cuaderno de Jupyter con [Biopython](https://biopython.org/) y [py3Dmol](https://3dmol.org/).

## Autores

- Pablo Cabeza Lantigua
- Fabio Nesta Arteaga Cabrera

## Contenido de los ejercicios

| Ejercicio | Tema | Qué hace |
|---|---|---|
| 1 | Hemoglobina humana (1A3N) | Visualiza la estructura y calcula una distancia entre átomos, un ángulo diedro y el centro de masas. |
| 2 | Lisozima de gallina (1LYZ) | Visualiza la estructura, cuenta los átomos, calcula un ángulo y localiza el átomo central de la lista. |
| 3 | Orexinas A (1WSO) y B (1CQ0) | Alinea las secuencias, busca homólogos con BLAST en `nr`, construye árboles Neighbor Joining y compara la mayor distancia entre átomos de las dos estructuras. |

## Estructura del repositorio

```
.
├── datos/                      Estructuras (mmCIF) y secuencias (FASTA) del RCSB PDB
├── resultados/                 Salidas de BLAST (XML) y árboles (newick)
├── Ejemplos_08_Estructuras/    Cuaderno y estructuras de ejemplo vistos en clase
├── T06 - ... Hoja de Ejercicios 5.pdf   Enunciado
├── ejercicios.ipynb            Cuaderno con la resolución
├── pyproject.toml              Dependencias
└── uv.lock                     Versiones fijadas
```

## Requisitos

- Python 3.12 o superior.
- [uv](https://docs.astral.sh/uv/) como gestor de entornos y dependencias.
- Dependencias (en `pyproject.toml`): `biopython`, `matplotlib`, `pandas`, `py3dmol` y `python-dotenv`. Para el cuaderno, `ipykernel`, `nbconvert` y `nbformat` (grupo de desarrollo).
- Conexión a internet para ver las estructuras 3D (`py3Dmol` carga su visor de la web) y para volver a descargar los datos si se borran.

No hace falta instalar ningún programa aparte.

## Instalación y ejecución

1. Clona el repositorio y entra en la carpeta.
2. Instala las dependencias con `uv sync`.
3. Abre `ejercicios.ipynb` con el kernel de `.venv`, o ejecútalo entero con:

   ```bash
   uv run python -m nbconvert --to notebook --execute --inplace ejercicios.ipynb
   ```

Todas las rutas son relativas a la raíz del repositorio. Los ficheros de `datos/` y los XML de BLAST no se vuelven a pedir si ya existen. Para repetir una búsqueda, borra su XML de `resultados/` (tarda unos minutos) y crea antes un fichero `.env` en la raíz (está en `.gitignore`) con tu correo, porque el NCBI pide identificarse:

```
NCBI_EMAIL=tu_correo@ejemplo.com
```

GitHub no muestra las vistas 3D: para verlas hay que abrir el cuaderno en Jupyter o VS Code.

## Decisiones y notas

- **Aguas y ligandos.** En el ejercicio 1 el último residuo es el último aminoácido (ARG 141), no una molécula de agua. En el ejercicio 2 la lista de átomos es la completa, aguas incluidas.
- **Hipocretina y orexina.** La hipocretina-1 es la orexina-A y la hipocretina-2, la orexina-B. Buscamos homólogos de las dos.
- **Árboles.** Se usan 13 especies presentes en las dos búsquedas, con las columnas que cubren todas. Se enraízan con el esturión.
- **Modelos de RMN.** 1WSO tiene 30 modelos; la comparación usa el primero, el representativo, y después se comprueba con todos.

## Resultados principales

- Hemoglobina: distancia O-O de 22.228 Å, diedro N-CA-C-O de -25.67° y centro de masas en (14.434, 2.012, 13.187).
- Lisozima: 1102 átomos (del N de LYS 1 al O de HOH 230), ángulo N-CA-C de 118.36° y átomo central en PRO 70 de la cadena A.
- Orexinas: 42.4 % de identidad y 51.5 % de similitud en el alineamiento global.
- La orexina-A tiene la mayor distancia entre átomos: 36.60 Å frente a 34.73 Å.

## Licencia

Consulta el fichero [LICENSE](LICENSE).
