# 📈 Stock Analysis & Email Automation Bot

Notebook que automatiza el análisis de una acción bursátil y el envío de un correo electrónico con los resultados, simulando el flujo de trabajo de un analista financiero.

## 🧠 ¿Qué hace?

1. **Obtiene datos históricos** de una acción (en este caso, AAPL) de los últimos 6 meses usando la API de Yahoo Finance.
2. **Calcula estadísticas clave** del precio de cierre: cotización máxima, mínima y media.
3. **Automatiza el envío de un correo electrónico** con los resultados del análisis, controlando el navegador y el teclado/mouse mediante `pyautogui`.

## 🛠️ Tecnologías

- **Python**
- [`yfinance`](https://pypi.org/project/yfinance/) — descarga de datos financieros
- **pandas** (vía `yfinance`) — manejo de series de tiempo
- **matplotlib** — visualización de datos
- [`pyautogui`](https://pypi.org/project/PyAutoGUI/) — automatización de mouse/teclado
- [`pyperclip`](https://pypi.org/project/pyperclip/) — manejo del portapapeles
- `webbrowser`, `time`, `os` — librerías estándar de Python

## ⚠️ Requisitos importantes

> Este notebook **requiere ejecución local** (no funciona en Google Colab ni en entornos sin acceso a pantalla/mouse real).

- Tener una cuenta de Gmail abierta en el navegador predeterminado.
- Ajustar las coordenadas de `pyautogui.click(x, y)` según la resolución de tu pantalla. Las incluidas en el notebook corresponden a 1920x1080 en Windows.
- Puedes obtener tus propias coordenadas ejecutando `pyautogui.position()` mientras posicionas el mouse sobre el botón deseado.

## 🚀 Cómo ejecutarlo

```bash
# Clonar el repositorio
git clone https://github.com/alejocrus/tu-repositorio.git
cd tu-repositorio

# Instalar dependencias
pip install yfinance matplotlib pyautogui pyperclip

# Abrir el notebook
jupyter notebook stock_analysis_email_bot.ipynb
```

Luego, ejecuta las celdas en orden. Al llegar a la sección de envío de correo, el script abrirá Gmail y completará destinatario, asunto y cuerpo automáticamente.

## 📂 Estructura del análisis

| Métrica | Descripción |
|---|---|
| Cotización máxima | Precio de cierre más alto en los últimos 6 meses |
| Cotización mínima | Precio de cierre más bajo en los últimos 6 meses |
| Cotización media | Promedio del precio de cierre en el período |

## 📝 Notas

- El destinatario del correo está definido como variable editable dentro del notebook (no se solicita por consola, para evitar problemas de compatibilidad con `input()` en algunos entornos de Jupyter).
- Este proyecto fue desarrollado como ejercicio práctico de automatización con Python, combinando análisis de datos financieros con RPA (automatización robótica de procesos) básica.

## 👤 Autor

Alejandro Cruz Castañeda
Estudiante de Ingenieria de Sistemas — Minuto de Dios
