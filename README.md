# ISR401-CNRV

Repositorio del equipo CNRV de Ingeniería de Requerimientos (ISR-401), UTEQ, 4.º nivel, paralelo B, SPA 2026–2027.

Integrantes: Cedeño Ávila Winston Damián, Naranjo Alfonzo Anthony Alexander, Rochina Rochina Freddy David y Vélez Vinces Jostin Gustavo.

## GA-SUM-02 (EXP-1): Exposición del primer corte

Herramientas automatizadas de apoyo a la IR: Jira e IA generativa (ChatGPT), con demostración aplicada al caso NEXORA.

- **Carpeta:** `EXP-1/`
- **Archivo principal:** `EXP-1/main.tex` (presentación en Beamer)
- **Bibliografía:** `EXP-1/referencias.bib` (estilo IEEE, `IEEEtran.bst`)
- **PDF compilado:** `EXP-1/main.pdf`

### Dependencias

- Distribución LaTeX: TeX Live 2024 o posterior, o MiKTeX actualizado.
- Compilador: `pdflatex`.
- Bibliografía: `bibtex` con el estilo `IEEEtran` (viene en TeX Live y MiKTeX).
- Paquetes: `beamer`, `inputenc`, `fontenc`, `lmodern`, `babel` (spanish), `graphicx`, `booktabs`, `array`, `tabularx`, `xcolor`, `url`.

### Cómo regenerar el PDF

```bash
cd EXP-1
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

En Overleaf basta con subir la carpeta `EXP-1/` y compilar `main.tex` con pdfLaTeX.
