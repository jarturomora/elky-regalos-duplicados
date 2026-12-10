# Elky al rescate de Papá Noel y los Reyes Magos: cómo detectar regalos duplicados con OCR y búsqueda semántica

Código que acompaña al artículo del mismo nombre, en el que Elky, la mascota de Elastic, ayuda a Papá Noel y a los Reyes Magos. Los niños escriben dos cartas, una a Papá Noel y otra a los Reyes Magos, y nadie sabe si están pidiendo lo mismo dos veces. Este notebook lee las cartas con OCR (`jina-ocr-v1`), guarda un documento por regalo en Elasticsearch con `semantic_text` y marca cada regalo de este año como `nuevo`, `repetido` (pedido a los dos destinatarios) o `historico` (pedido en un año anterior).

Todo corre en tu máquina: Elasticsearch y Kibana en Docker, el OCR y los embeddings a través de la API de Jina AI.

![Carta sintética de ejemplo](docs/carta_ejemplo.png)

## Requisitos

- Docker en marcha.
- Python 3.12 o superior (con el módulo `venv`, incluido en la instalación estándar).
- Una clave de API de Jina AI, que sirve tanto para el OCR como para los embeddings. Se crea en el [panel de API de Jina AI](https://jina.ai/api-dashboard/); al registrarse se incluye una clave gratuita con tokens de prueba, suficiente para esta demo.

## Cómo ejecutarlo

Todo el código Python se ejecuta dentro de un entorno virtual, para no tocar el Python del sistema.

1. Crea el entorno virtual y actívalo, desde esta misma carpeta:

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate        # Linux y macOS
   # .venv\Scripts\activate         # Windows (PowerShell o cmd)
   ```

   Verás `(.venv)` al principio del prompt. Todos los pasos siguientes se hacen con el entorno activado.

2. Instala las dependencias y registra el entorno como kernel de Jupyter:

   ```bash
   pip install -r requirements.txt
   python -m ipykernel install --user --name elky-regalos-duplicados --display-name "Python (elky-regalos-duplicados)"
   ```

3. Levanta Elasticsearch y Kibana con el script `start-local` de Elastic:

   ```bash
   curl -fsSL https://elastic.co/start-local | sh
   ```

   Crea la carpeta `elastic-start-local/` con la URL y la clave de API en su `.env`. Kibana queda en <http://localhost:5601>. La licencia de prueba dura un mes.

4. Copia la plantilla de variables y pon tu clave de Jina:

   ```bash
   cp .env.example .env
   ```

5. Arranca Jupyter desde el entorno activado y abre `elky_regalos_duplicados.ipynb`:

   ```bash
   jupyter lab
   ```

   En el selector de kernel elige "Python (elky-regalos-duplicados)". En VS Code, selecciona el intérprete `.venv` en la esquina superior derecha del notebook. Ejecuta las celdas en orden.

6. Al terminar, la celda de limpieza borra el índice y el endpoint de inferencia. Para parar Elasticsearch y Kibana: `cd elastic-start-local && ./stop.sh`. Para eliminarlo todo: `./uninstall.sh`. Para salir del entorno virtual: `deactivate`.

## Qué deberías ver

Las cartas son sintéticas y los duplicados están plantados a propósito, así que la respuesta correcta se conoce de antemano. De los 36 regalos de 2026:

| Veredicto   | Esperado |
|-------------|---------:|
| `repetido`  | 12 |
| `historico` | 6 |
| `nuevo`     | 18 |

La celda "Lo que se plantó frente a lo que se encontró" compara esos números con lo que devuelve el pipeline y lista cada fallo con su causa: o el OCR cambió el texto, o el umbral de similitud (0,80) se quedó corto. Unos pocos fallos son normales; el umbral se fijó a ojo y conviene calibrarlo con tus propios datos.

## Notas

- El contenedor de Elasticsearch necesita salida a internet, porque los embeddings se calculan llamando a `api.jina.ai` desde el propio clúster. No hace falta nodo de ML ni GPU.
- Las cartas se dibujan con la fuente [Caveat](https://fonts.google.com/specimen/Caveat) (licencia OFL), que se descarga automáticamente. Si la descarga falla, se usa la fuente por defecto de Pillow.
- No subas `.env` ni `elastic-start-local/` a ningún repositorio: contienen claves.

## Versiones

Escrito y probado con Python 3.12, cliente `elasticsearch` 9.x, Elasticsearch y Kibana 9.x, `jina-ocr-v1` y `jina-embeddings-v3`.
