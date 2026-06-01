# ☁️ Aprende qué es Google Cloud — Storybook Interactivo

**Versión:** v0.6.0  
**Idioma:** Español (Latinoamérica)  
**Tipo:** Single-page application (HTML/CSS/JS) — Sin dependencias, sin servidor

---

## 📖 ¿Qué es esto?

Un **storybook interactivo** que enseña los fundamentos de Google Cloud Platform (GCP) a través de 12 capítulos visuales con voz narrada, animaciones, efectos y navegación cinematográfica.

Está basado en el contenido oficial de [cloud.google.com/docs/overview](https://cloud.google.com/docs/overview?hl=es).

---

## 🚀 ¿Cómo se usa?

### Abrir directamente
Solo necesitas el archivo `index.html`. No requiere instalación ni servidor.

1. Abrí `index.html` en cualquier navegador moderno (Chrome, Edge, Brave, Arc)
2. Hacé clic en **"Comenzar"** o usá las flechas del teclado
3. Navegá los 12 capítulos con `← →` o haciendo clic en los dots/botones

### Desde GitHub Pages (enlace público)
Una vez subido el repositorio a GitHub, activá **GitHub Pages**:

1. En tu repo, andá a **Settings → Pages**
2. En "Source" seleccioná **"Deploy from a branch"**
3. Branch: `main` / Carpeta: `/ (root)`
4. Guardá y en segundos tendrás un link tipo:
   ```
   https://lankamar.github.io/aprende-que-es-google-cloud/
   ```
5. Ese link lo puede abrir cualquiera desde cualquier dispositivo

---

## 🎮 Controles

| Control | Acción |
|---|---|
| `←` `→` | Navegar entre capítulos |
| `Espacio` | Reproducir voz del capítulo actual |
| `F` | Pantalla completa |
| `Home` / `End` | Ir al primer / último capítulo |
| Clic en toggle **Voz** | Play / Pausa la narración |
| Clic en toggle **Efectos** | Activar / desactivar sonidos |
| Swipe táctil | Navegación con el dedo en móvil |
| Dots inferiores | Saltar a cualquier capítulo |
| Mapa numérico `00 01 02...` | Navegación rápida (solo pantallas grandes) |

---

## 📂 Estructura del proyecto

```
aprende-que-es-google-cloud/
├── index.html              ← App principal (todo en uno)
├── README.md               ← Este archivo
├── audios/
│   ├── 00-portada.mp3      ← Voz narrada (capítulo 0)
│   ├── 01-el-mundo-cloud.mp3
│   ├── ...
│   └── 11-cierre.mp3
├── assets/
│   ├── hero.png
│   ├── regions_zones.png
│   ├── console_project.png
│   ├── tres_formas.png
│   └── cloud_shell.png
└── audios/guias-de-voz.md  ← Guiones de texto para grabar las voces
```

---

## 🧱 Los 12 capítulos

| # | Capítulo | Duración (aprox) |
|---|---|---|
| 00 | **Portada** | 15s |
| 01 | El Mundo Cloud | 30s |
| 02 | Recursos Físicos y Virtuales | 35s |
| 03 | Global, Regional y Zonal | 25s |
| 04 | Proyectos: La Unidad Organizativa | 35s |
| 05 | 3 Formas de Interactuar | 35s |
| 06 | Cuenta Gratuita $300 USD | 40s |
| 07 | Cómo Registrarse | 35s |
| 08 | Alertas de Presupuesto | 35s |
| 09 | Desactivar Facturación | 40s |
| 10 | Cloud Shell | 35s |
| 11 | Cierre | 30s |

**Tiempo total estimado:** ~6 minutos escuchando todo

---

## 🎤 Voces

Las narraciones están grabadas con **Gemini TTS** (Google AI Studio) usando el modelo `gemini-3.1-flash-tts-preview`. Los archivos `.mp3` están en la carpeta `audios/`.

Si falta un archivo de audio, el sistema **fallback automáticamente** a la voz TTS del navegador (Web Speech API).

Para regenerar una voz:
1. Andá a [aistudio.google.com/generate-speech](https://aistudio.google.com/generate-speech?model=gemini-3.1-flash-tts-preview)
2. Pegá el texto de `audios/guias-de-voz.md`
3. Descargá el `.mp3` y reemplazalo en la carpeta `audios/`

---

## 🌐 Subir a GitHub (para Antigravity)

```
git remote add origin https://github.com/lankamar/aprende-que-es-google-cloud.git
git branch -M main
git push -u origin main
```

Luego activar **GitHub Pages** en Settings → Pages → Source: Deploy from branch `main` → `/ (root)`.

---

## 🛠️ Tecnologías

- **HTML5 + CSS3 + JavaScript vanilla** — Sin frameworks
- **Web Speech API** — TTS fallback
- **Web Audio API** — Efectos sonoros
- **Google Fonts** (Inter) — Tipografía
- **Inline SVG** — Gráficos, diagramas e íconos
- **Audio MP3** — Voz narrada pregrabada

---

## 📝 Notas técnicas

- Los audios MP3 se cargan desde `audios/`. Si el archivo no existe, el sistema usa TTS del navegador como respaldo.
- El proyecto es **100% offline** si los audios están descargados.
- Compatible con Chrome, Edge, Brave, Arc, Safari y Firefox (versiones recientes).
- En móvil, el layout colapsa a vertical (visual arriba, texto abajo).

---

## 📦 Licencia

Proyecto educativo de código abierto.
