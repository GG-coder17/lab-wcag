# Laboratorio WCAG — Accesibilidad Web
## Metro de Medellín — Programa Estud-IA

### Estructura
```
lab-wcag/
├── laboratorio-wcag.pdf          ← Guía del taller (imprimir)
├── pagina-con-errores/           ← Archivos para el estudiante
│   ├── index.html                ← HTML con 20+ errores WCAG
│   └── styles.css                ← CSS con errores de contraste y foco
└── README.md
```

### Instrucciones
1. Abrir `pagina-con-errores/index.html` en Chrome
2. Seguir la guía PDF fase por fase
3. Corregir los errores directamente en los archivos
4. Verificar con las herramientas después de cada corrección

### Errores intencionales incluidos
- HTML sin lang, título genérico
- <div> en lugar de etiquetas semánticas
- Imágenes sin alt
- Inputs sin label
- Divs como botones (sin keyboard access)
- outline: none (sin foco visible)
- 7 problemas de bajo contraste
- Jerarquía de encabezados rota
- Enlaces sin href
