# Elky al rescate de Papá Noel y los Reyes Magos: cómo detectar regalos duplicados con OCR y búsqueda semántica

![Dos renos delgados, Elky y Rodolfo, trabajan juntos en un escritorio frente a un monitor que muestra un panel de Kibana para comprobar regalos duplicados. Elky aparece sentado a la izquierda, tecleando en el portátil, mientras Rodolfo, sonriente y con una bufanda roja, se levanta a la derecha como si señalara la pantalla. Sobre el escritorio hay una taza con el logotipo de Elastic y varias cartas apiladas. En el monitor puede leerse DUPLICATE CHECK, SANTA CLAUS, REYES MAGOS y ENE DUPLICATE LETTER. La escena tiene un ambiente alegre y festivo, con un suelo en tonos cálidos y decoraciones navideñas en azul, verde y amarillo.](/resources/elky_rodolfo.jpg)

Código que acompaña al artículo del mismo nombre, en el que Elky, la mascota de Elastic, ayuda a Papá Noel y a los Reyes Magos. Los niños escriben dos cartas, una a Papá Noel y otra a los Reyes Magos, y nadie sabe si están pidiendo lo mismo dos veces. Este notebook lee las cartas con OCR (`jina-ocr-v1`), guarda un documento por regalo en Elasticsearch con `semantic_text` y marca cada regalo de este año como `nuevo`, `repetido` (pedido a los dos destinatarios) o `historico` (pedido en un año anterior).

Todo corre en tu máquina: Elasticsearch y Kibana en Docker, el OCR y los embeddings a través de la API de Jina AI.

![Carta manuscrita dirigida a Papá Noel, escrita sobre fondo blanco. En la cabecera dice: Querido Papá Noel. El texto continúa: Soy Aarón y este año me he portado muy bien. Me gustaría que me trajeras: un coche teledirigido rojo, una pelota de fútbol de cuero y un reloj digital. Al final aparecen Muchas gracias y Aarón.](docs/carta_ejemplo.png)

## Requisitos

- Docker en marcha.
- Python 3.10 o superior (probado con 3.12), con el módulo `venv`, incluido en la instalación estándar.
- Una clave de API de Jina AI, que sirve tanto para el OCR como para los embeddings. Se crea en el [panel de API de Jina AI](https://jina.ai/api-dashboard/); al registrarse se incluye una clave gratuita con tokens de prueba, suficiente para esta demo.

## Cómo ejecutarlo

Todo el código Python se ejecuta dentro de un entorno virtual, para no tocar el Python del sistema. El notebook necesita Python 3.10 o superior; el entorno virtual hereda la versión del intérprete con el que se crea, así que primero hay que asegurarse de tener uno adecuado.

### 0. Consigue un Python 3.10 o superior

Comprueba qué tienes:

```bash
python3 --version
```

Si la versión es 3.10 o más, puedes saltar al paso 1 usando `python3`. Si no (en macOS el `python3` del sistema suele ser antiguo), instala uno más nuevo:

- **macOS** (con [Homebrew](https://brew.sh)):

  ```bash
  brew install python@3.12
  python3.12 --version
  ```

- **Ubuntu / Debian** (el paquete `venv` va aparte):

  ```bash
  sudo apt install python3.12 python3.12-venv
  python3.12 --version
  ```

  Si tu distribución no trae 3.12, el PPA [deadsnakes](https://launchpad.net/~deadsnakes/+archive/ubuntu/ppa) lo tiene para Ubuntu.

- **Windows**: instala Python 3.12 desde [python.org](https://www.python.org/downloads/) (marca "Add python.exe to PATH") y usa el lanzador `py`:

  ```powershell
  py -3.12 --version
  ```

- **Cualquier sistema, si manejas varias versiones**: [pyenv](https://github.com/pyenv/pyenv) (o [pyenv-win](https://github.com/pyenv-win/pyenv-win)):

  ```bash
  pyenv install 3.12
  pyenv local 3.12          # fija 3.12 para esta carpeta
  python --version
  ```

En los pasos siguientes, sustituye `python3.12` por el nombre del intérprete que acabes de comprobar (`python3`, `py -3.12`, `python` con pyenv).

### 1. Crea y activa el entorno virtual

Desde esta misma carpeta:

```bash
python3.12 -m venv .venv
source .venv/bin/activate        # Linux y macOS
# .venv\Scripts\activate         # Windows (PowerShell o cmd)
python --version                 # debe mostrar 3.10 o superior
```

Verás `(.venv)` al principio del prompt. Todos los pasos siguientes se hacen con el entorno activado. Si `python --version` muestra una versión antigua, borra `.venv` y vuelve a crearlo con el intérprete correcto.

### 2. Instala las dependencias y registra el entorno como kernel de Jupyter

```bash
pip install -r requirements.txt
python -m ipykernel install --user --name elky-regalos-duplicados --display-name "Python (elky-regalos-duplicados)"
```

### 3. Levanta Elasticsearch y Kibana con el script `start-local` de Elastic

```bash
curl -fsSL https://elastic.co/start-local | sh
```

Crea la carpeta `elastic-start-local/` con la URL y la clave de API en su `.env`. Kibana queda en <http://localhost:5601>. La licencia de prueba dura un mes.

### 4. Copia la plantilla de variables y pon tu clave de Jina

```bash
cp .env.example .env
```

### 5. Arranca Jupyter desde el entorno activado y abre `elky_regalos_duplicados.ipynb`

```bash
jupyter lab
```

En el selector de kernel elige "Python (elky-regalos-duplicados)". En VS Code, selecciona el intérprete `.venv` en la esquina superior derecha del notebook. Ejecuta las celdas en orden.

### 6. Limpia al terminar

La última celda del notebook borra el índice y el endpoint de inferencia. Después:

```bash
cd elastic-start-local && ./stop.sh      # para Elasticsearch y Kibana (./uninstall.sh los elimina del todo)
deactivate                               # sale del entorno virtual
```

## Qué deberías ver

Las cartas son sintéticas y los duplicados están plantados a propósito, así que la respuesta correcta se conoce de antemano. De los 36 regalos de 2026:

| Veredicto   | Esperado |
|-------------|---------:|
| `repetido`  | 12 |
| `historico` | 6 |
| `nuevo`     | 18 |

La celda "Lo que se plantó frente a lo que se encontró" compara esos números con lo que devuelve el pipeline y lista cada fallo con su causa: o el OCR cambió el texto, o el umbral no estaba bien puesto. El umbral (0,64) lo sugiere la celda de calibración de la sección 7 a partir de las puntuaciones reales; con otros datos, vuelve a ejecutarla antes de fiarte del número.

Resultado de referencia con ese umbral: 33 aciertos de 36. Los 12 repetidos salen todos; de los 6 históricos salen 4 ("una pelota de fútbol de cuero" no supera el corte frente a "un balón de fútbol") y se cuela un falso histórico ("un frisbee" frente a "un ajedrez", con 0,657). Si tu ejecución da algo parecido, todo va bien: esos tres casos son el ejemplo que usa el artículo para explicar lo estrecha que es la franja del umbral.

## Notas

- El contenedor de Elasticsearch necesita salida a internet, porque los embeddings se calculan llamando a `api.jina.ai` desde el propio clúster. No hace falta nodo de ML ni GPU.
- Las cartas se dibujan con la fuente [Caveat](https://fonts.google.com/specimen/Caveat) (licencia OFL), que se descarga automáticamente. Si la descarga falla, se usa la fuente por defecto de Pillow.
- No subas `.env` ni `elastic-start-local/` a ningún repositorio: contienen claves.

## Versiones

Escrito y probado con Python 3.12, cliente `elasticsearch` 9.x, Elasticsearch y Kibana 9.x, `jina-ocr-v1` y `jina-embeddings-v3`.
