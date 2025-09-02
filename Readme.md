# Analizador de Oraciones en Español (Diseño de Compiladores)

Aplicación web **Flask** que realiza análisis **léxico**, **sintáctico** (con **PLY**) y una capa **semántica** básica sobre oraciones en español, y genera el **árbol sintáctico** con **Graphviz**.

> Probado con **Python 3.10+**. Requiere **Graphviz** instalado a nivel del sistema (binario `dot`).

---

## 📁 Estructura del proyecto

```
.
├─ app.py                    # App Flask (rutas y orquestación)
├─ generar_arbol.py          # Render de árbol sintáctico con Graphviz
├─ lexico.py                 # Analizador léxico (PLY Lex)
├─ sintactico.py             # Gramática y parser (PLY Yacc)
├─ semantico.py              # Capa semántica simple (búsqueda aproximada)
├─ parsetab.py               # Tabla generada automáticamente por PLY (cache)
├─ lexico.json               # Diccionario: palabras y atributos
├─ semantico.json            # Mapeo oraciones -> significado
├─ requirements.txt          # Dependencias de Python
└─ templates/
   └─ index.html             # UI (Tailwind CDN)
```

---

## 🧰 Requisitos

- **Python 3.10 o superior** (recomendado 3.10/3.11).
- **Graphviz** instalado en el sistema (**binario `dot` en PATH**).
- Pip reciente (`pip --version`).

### Instalar Graphviz

- **Windows (PowerShell):**
  ```powershell
  winget install Graphviz.Graphviz
  # Cierra y reabre la terminal. Verifica:
  dot -V
  ```

- **Ubuntu/Debian:**
  ```bash
  sudo apt update && sudo apt install -y graphviz
  dot -V
  ```

- **macOS (Homebrew):**
  ```bash
  brew install graphviz
  dot -V
  ```

> Si `dot -V` no funciona, el binario no está en `PATH`. Agrega la ruta de instalación de Graphviz al PATH de tu sistema.

---

## 🚀 Puesta en marcha (local)

> **Nota importante:** El `requirements.txt` del proyecto está codificado en **UTF‑16**. Si `pip install -r requirements.txt` falla por error de codificación o caracteres nulos, conviértelo a **UTF‑8** (ver sección siguiente).

1) **Clonar o descomprimir el proyecto**
   ```bash
   # Si aún no lo has iniciado como repo:
   git init
   ```

2) **Crear y activar entorno virtual**

   - **Windows (PowerShell):**
     ```powershell
     py -3 -m venv .venv
     .\.venv\Scripts\Activate.ps1
     ```
   - **macOS / Linux:**
     ```bash
     python3 -m venv .venv
     source .venv/bin/activate
     ```

3) **(Opcional pero recomendado) Convertir `requirements.txt` a UTF‑8**  
   Si la instalación falla por codificación, usa **una** de estas opciones:

   - **Python (multiplataforma):**
     ```bash
     python - << 'PY'
     from pathlib import Path
     p = Path("requirements.txt")
     data = p.read_bytes()
     try:
         txt = data.decode("utf-16")
     except UnicodeDecodeError:
         txt = data.decode("utf-8")
     Path("requirements-utf8.txt").write_text(txt, encoding="utf-8")
     print("Generado requirements-utf8.txt en UTF-8")
     PY
     pip install -r requirements-utf8.txt
     ```

   - **Linux/macOS (iconv):**
     ```bash
     iconv -f utf-16 -t utf-8 requirements.txt > requirements-utf8.txt
     pip install -r requirements-utf8.txt
     ```

   - **Windows (PowerShell):**
     ```powershell
     Get-Content -Path requirements.txt | Set-Content -Path requirements-utf8.txt -Encoding utf8
     pip install -r requirements-utf8.txt
     ```

   Si **no** tuviste errores, puedes instalar directamente desde `requirements.txt`:
   ```bash
   pip install -r requirements.txt
   ```

4) **Ejecutar la aplicación**
   ```bash
   python app.py
   # Servirá en http://127.0.0.1:5000 con debug activado
   ```

---

## 🧪 Uso rápido

1. Abre `http://127.0.0.1:5000` en el navegador.
2. Escribe una oración en español.
3. Envía para ver:
   - **Tokens** y categorías léxicas.
   - **Árbol sintáctico** (PNG en `static/arbol.png`).
   - **Significado aproximado** (si existe en `semantico.json`).

### Endpoints

- `GET /` – Página principal (formulario).
- `POST /` – Procesa la oración y genera resultados.
- `GET /frase-ejemplo` – Devuelve una frase de ejemplo al azar a partir de `semantico.json` (JSON).

---

## 🧱 Componentes principales

- **Léxico (`lexico.py`)**: carga `lexico.json`, define `tokens` y reglas con **PLY Lex**.
- **Sintáctico (`sintactico.py`)**: gramática y `parser = yacc.yacc()` (**PLY Yacc**).  
  - Si cambias la gramática, borra `parsetab.py` para que PLY regenere la tabla.
- **Semántico (`semantico.py`)**: búsqueda exacta o aproximada (difflib) en `semantico.json`.
- **Árbol (`generar_arbol.py`)**: usa **graphviz** (Python) + **Graphviz** (sistema) para dibujar.

---

## 📝 Cómo ampliar el diccionario (`lexico.json`)

Estructura de ejemplo (simplificada):
```json
{
  "palabras": {
    "determinante": {
      "el": { "tipo": "DETERMINANTE", "genero": "masculino", "numero": "singular" }
    },
    "sustantivo": {
      "gato": { "tipo": "SUSTANTIVO", "genero": "masculino", "numero": "singular" }
    },
    "verbo": {
      "come": { "tipo": "VERBO", "persona": "3", "tiempo": "presente" }
    }
  }
}
```
- Agrega entradas respetando la categoría (determinante, sustantivo, verbo, adjetivo, conjuncion, pronombre, nombre_propio, adverbio, preposicion, negacion, numero).
- Mantén minúsculas para coincidencia simple.
- Reinicia la app para recargar cambios.

## 📝 Cómo ampliar significados (`semantico.json`)

```json
{
  "phrases": {
    "no estoy enojada": "Estoy muy enojada"
  }
}
```
- La coincidencia es por frase exacta; si no hay, se sugiere la más cercana.
- Puedes usar esto como una “capa semántica” simple para demos.

---

## 🧯 Solución de problemas

- **`graphviz.backend.ExecutableNotFound: failed to execute ['dot']`**  
  Graphviz (sistema) no está instalado o `dot` no está en `PATH`. Instálalo y verifica con `dot -V`.
- **Error instalando `requirements.txt` por caracteres nulos o codificación**  
  Convierte el archivo a **UTF‑8** (ver pasos arriba) y usa `requirements-utf8.txt`.
- **`ImportError: No module named ply`**  
  Reinstala dependencias dentro del entorno virtual: `pip install -r requirements[-utf8].txt`.
- **Cambios en gramática que no se reflejan**  
  Borra `parsetab.py` y vuelve a ejecutar la app para regenerar la tabla PLY.
- **Puerto ocupado (5000)**  
  Ejecuta en otro puerto: `flask run -p 5001` o `python -m flask --app app run -p 5001`.

---

## 📦 Despliegue (opcional)

### Gunicorn (Linux/macOS)
```bash
pip install gunicorn
gunicorn -w 2 -b 0.0.0.0:8000 app:app
```

### Producción en Windows
Usa un servidor como **waitress**:
```powershell
pip install waitress
python - << 'PY'
from waitress import serve
from app import app
serve(app, host="0.0.0.0", port=8000)
PY
```

> No olvides instalar **Graphviz** también en el servidor y exponer `dot` en PATH.

---

## 🔒 Archivos y Git

Incluye un `.gitignore` similar a:
```
# Entornos/artefactos
.venv/
__pycache__/
*.py[cod]
*.log
*.sqlite3
.env
.DS_Store

# Generados
static/arbol*
parsetab.py  # (opcional) si prefieres regenerarlo en cada entorno
```

---

## 🧠 Créditos

- **Flask** (UI/servidor), **PLY** (Lex/Yacc), **Graphviz** (render de árboles).

---

## 📜 Licencia

Define la licencia que prefieras (MIT, Apache-2.0, etc.).
