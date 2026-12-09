# CosasSG-General — Documentación y Empaquetado

Repositorio central de documentación operativa, manuales de usuario, dependencias comunes y archivos `.spec` de la suite de herramientas internas.

> **Categoría:** Documentación Técnica · DevOps Interno  
> **Stack principal:** Python 3 · PyInstaller · Markdown / DOCX  
> **Autor:** Daniel San Miguel López  
> **Portfolio:** https://danielsanmiguel.vercel.app

---

## 1. Funcionalidades principales

1. **Manuales y guías de uso:**
   - Documentación paso a paso para usuarios finales (`Manual_Usuario_Envio_Masivo.docx`, `Manual_Usuario_Gestor_Invitaciones.docx`).
   - Guía técnica de flujos de trabajo en `como_hago_las_cosas.md`.
2. **Estandarización de builds:**
   - Dependencias unificadas en `requirements.txt` y especificaciones PyInstaller (`CongresosSG_1.0.spec`, `unir_videos.spec`).

---

## 2. Arquitectura del repositorio

```text
CosasSG-General/
├── .gitignore
├── CongresosSG_1.0.spec
├── Manual_Usuario_Envio_Masivo.docx
├── Manual_Usuario_Gestor_Invitaciones.docx
├── como_hago_las_cosas.md
├── requirements.txt
└── unir_videos.spec
```

---

## 3. Puesta en marcha

```bash
# Clonar el repositorio
git clone https://github.com/Dvni9/CosasSG-General.git
cd CosasSG-General

# Ejecutar
pip install -r requirements.txt
```

---

## 4. Tecnologías utilizadas

| Capa | Tecnología | Uso |
|---|---|---|
| Dependencias | Python / pip | Entorno común reproducible |
| Empaquetado | PyInstaller | Recetas `.spec` de compilación |
| Documentación | Markdown & Word | Manuales técnicos y de usuario |
