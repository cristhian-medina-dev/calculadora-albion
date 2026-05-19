# ⚔️ Calculadora de Crafteo — Albion Online

Una herramienta de escritorio para calcular el costo exacto de craftear armaduras en **Albion Online**, teniendo en cuenta el sistema de devolución de materiales con foco (RRR), el impuesto de mercado y el precio de artefactos.

---

## 📸 Vista previa

### Armaduras de Pecho
![Pecho vacío](screenshots/pecho_vacio.png)
![Pecho con resultados](screenshots/pecho_resultado.png)

### Armaduras de Cabeza y Pies
![Cabeza y Pies vacío](screenshots/cabeza_vacio.png)
![Cabeza y Pies con resultados](screenshots/cabeza_resultado.png)

---

## 🧠 ¿Por qué existe esta herramienta?

En Albion Online, calcular cuántos materiales necesitás comprar para craftear una cantidad exacta de ítems **no es trivial**: el sistema de foco devuelve una parte de los materiales de forma acumulativa, lo que significa que con los mismos recursos podés craftear más ítems si optimizás bien la compra inicial.

Esta calculadora resuelve ese problema de forma precisa, evitando que compres de más o de menos.

---

## ✨ Funcionalidades

- 🛡️ **Pestaña Armaduras de Pecho** — 16 materiales por pieza
- 🪖 **Pestaña Armaduras de Cabeza y Pies** — 8 materiales por pieza
- 📊 Cálculo exacto de materiales mínimos a comprar usando simulación con RRR
- 💰 Impuesto de mercado configurable (Premium: 2.5% / Sin Premium: 5%)
- 🎯 Slider de devolución con foco (RRR) ajustable de 0% a 70%
- 📈 Precios de venta recomendados (+20%, +30%, +40%, +50%)
- 🌙 Interfaz oscura moderna con `customtkinter`

---

## 🚀 Cómo usar

### Opción A — Ejecutar el `.exe` (sin instalar Python)
1. Descargá el `.exe` desde la sección [Releases](../../releases)
2. Doble clic y listo

### Opción B — Ejecutar desde el código fuente
```bash
# 1. Clonar el repositorio
git clone https://github.com/cristhian-medina-dev/calculadora-albion.git
cd calculadora-albion

# 2. Instalar dependencias
pip install customtkinter pillow

# 3. Ejecutar
python calculadora_albion.py
```

---

## 🔧 Compilar el `.exe` vos mismo

```bash
pip install pyinstaller
pyinstaller --onefile --windowed calculadora_albion.py
```

El ejecutable aparece en la carpeta `dist/`.

---

## 📐 ¿Cómo funciona el cálculo?

El algoritmo simula el proceso de crafteo paso a paso:

1. Empezando con `N` materiales, craftea todos los ítems posibles
2. Cada crafteo devuelve `floor(materiales_usados × RRR)` materiales
3. Se repite hasta alcanzar la cantidad objetivo
4. Se busca el mínimo `N` inicial que logre craftear exactamente la cantidad pedida

Esto es más preciso que una simple fórmula porque el `floor()` acumulado genera diferencias reales en cantidades grandes.

---

## 🛠️ Tecnologías usadas

| Librería | Uso |
|---|---|
| `customtkinter` | Interfaz gráfica moderna |
| `Pillow` | Carga del ícono de la app |
| `PyInstaller` | Compilación a `.exe` |
| `math` | Cálculo con `floor()` para la simulación de RRR |

---

## 📁 Estructura del proyecto

```
calculadora-albion/
├── calculadora_albion.py   # Código principal
├── icon.png                # Ícono de la aplicación
├── screenshots/            # Capturas de pantalla
│   ├── pecho_vacio.png
│   ├── pecho_resultado.png
│   ├── cabeza_vacio.png
│   └── cabeza_resultado.png
└── README.md               # Este archivo
```

---

## 🤝 Contribuciones

¿Jugás Albion y querés agregar soporte para armas, monturas u otros ítems? ¡Los PRs son bienvenidos!

---

## 📝 Nota sobre el desarrollo

Este proyecto fue desarrollado con asistencia de IA como herramienta de apoyo, una práctica cada vez más común en el desarrollo de software moderno. La lógica de negocio, el diseño de la herramienta y el conocimiento del juego son propios.

---

## 📄 Licencia

MIT — libre para usar, modificar y distribuir.
