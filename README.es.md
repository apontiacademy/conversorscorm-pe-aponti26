[Português (Brasil)](README.md) | [English](README.en.md) | **Español**

# Conversor HTML a SCORM 1.2 (Moodle) — APONTI Academy

Herramienta abierta, gratuita y sin dependencias externas de **APONTI Academy** para convertir archivos `.html` individuales, presentaciones, ejercicios o carpetas web completas (HTML, CSS, JS e imágenes) en paquetes **ADL SCORM 1.2 (`.zip`)** listos para **Moodle**.

* **Usar en línea (Español):** [https://apontiacademy.github.io/conversorscorm-pe-aponti26/?lang=es](https://apontiacademy.github.io/conversorscorm-pe-aponti26/?lang=es)
* **Versão em Português:** [https://apontiacademy.github.io/conversorscorm-pe-aponti26/?lang=pt](https://apontiacademy.github.io/conversorscorm-pe-aponti26/?lang=pt)
* **English version:** [https://apontiacademy.github.io/conversorscorm-pe-aponti26/?lang=en](https://apontiacademy.github.io/conversorscorm-pe-aponti26/?lang=en)

---

## Objetivo y Ventajas

* **Objetivo:** Ayudar a docentes y equipos de APONTI Academy / FAP y de la comunidad educativa a publicar contenido HTML en Moodle como paquetes SCORM 1.2 estándar sin herramientas de pago.
* **Función de Actividad Evaluativa (Quiz SCORM 1.2):** Permite agregar preguntas de opción múltiple desde la propia interfaz, definir una nota mínima (`0-100`) y enviar `cmi.core.score.raw` con estado `passed` o `failed` al libro de calificaciones de Moodle.
* **100% en tu navegador:** ningún archivo se envía a servidores externos.
* **Multilingüe (`ES` / `PT-BR` / `EN`) + CLI Python sin dependencias (`conversor_scorm12.py`).**

---

## Uso rápido en Moodle y CLI Python

```bash
# Convertir un HTML con botón de finalización
python conversor_scorm12.py presentacion.html --titulo "Taller IA" --saida taller-scorm12.zip

# Convertir una carpeta en modo Actividad Evaluativa (Quiz, nota mínima 80%)
python conversor_scorm12.py ./mi_carpeta --titulo "Evaluacion Modulo 1" --modo quiz --nota-minima 80 --saida quiz-scorm12.zip
```

1. En Moodle, activa **Modo de edición** -> **Añadir una actividad o recurso** -> **Paquete SCORM**.
2. Arrastra el `.zip` generado al área de carga.
3. Configura **Finalización de actividad** en **Completado** (o **Aprobado** para el modo Quiz) y guarda.

---

## Licencia

Licencia MIT ([LICENSE](./LICENSE)).
