<div align="center">

# 🛣️ Análisis de la TMAR para proyectos públicos en Colombia

### Autopista al Mar 1 vs. Autopista al Mar 2

**Proyecto final · Ingeniería Económica y Análisis del Riesgo**<br>
Universidad Nacional de Colombia - Sede Bogotá

[![Compilar PDF](https://github.com/cromerosi/Proyecto-Ingeco/actions/workflows/compilar.yml/badge.svg?branch=main)](https://github.com/cromerosi/Proyecto-Ingeco/actions/workflows/compilar.yml)
[![Última versión](https://img.shields.io/github/v/release/cromerosi/Proyecto-Ingeco?label=versi%C3%B3n&color=1f4e79)](https://github.com/cromerosi/Proyecto-Ingeco/releases/latest)
![LaTeX](https://img.shields.io/badge/hecho%20con-LaTeX-008080?logo=latex&logoColor=white)
![Semestre](https://img.shields.io/badge/semestre-2026--II-94c11f)

<br>

<a href="https://github.com/cromerosi/Proyecto-Ingeco/raw/pdf/Proyecto-Ingeco.pdf">
  <img src="https://img.shields.io/badge/📄%20Descargar%20el%20PDF%20más%20reciente-1f4e79?style=for-the-badge" alt="Descargar el PDF más reciente">
</a>

</div>

---

## 🎓 Información académica

| | |
|:--|:--|
| **Universidad** | Universidad Nacional de Colombia - Sede Bogotá |
| **Departamento** | Ingeniería de Sistemas e Industrial |
| **Asignatura** | Ingeniería económica y análisis del riesgo (2025986) |
| **Docente** | Ing. Henry Armando Percy Guzmán |
| **Semestre** | 2026-II |
| **Autores** | S. Franco · J. Foglia · C. Romero |

---

> [!NOTE]
> **TL;DR:** comparamos dos autopistas 4G de Antioquia, Mar 1 y Mar 2, para decidir cuál debería financiar el Estado si solo alcanza para una. Descontamos sus flujos de 2015 a 2040 al 9 % real. Las dos son viables como proyecto APP, y Mar 2 rinde más (VP de 617,1 MM y TIR de 14,99 %, frente a 321,1 MM y 11,68 % de Mar 1). Pero esa rentabilidad viene sobre todo de los pagos del Estado. Desde el egreso fiscal, **Mar 1 le cuesta al Estado 415,4 MM menos** en valor presente. Además tiene la mitad del puntaje de riesgo y menos exposición en el PESTEL. **Recomendamos la Autopista al Mar 1.**

## 📌 El proyecto

Si el Estado solo pudiera financiar una de estas dos concesiones viales 4G, ¿cuál convendría más?

El informe las compara como alternativas mutuamente excluyentes. Los flujos de efectivo van de 2015 a 2040, en pesos constantes de diciembre de 2025, y se descuentan con una TMAR del **9 % efectiva anual real**, la Tasa Social de Descuento del DNP.

| | 🚧 Autopista al Mar 1 | 🚧 Autopista al Mar 2 |
|:--|:--|:--|
| **Contrato** | 014 de 2015 | 018 de 2015 |
| **Concesionario** | Desarrollo Vial al Mar S.A.S. | Autopistas Urabá S.A.S. |
| **Unidades funcionales** | 4 | 6 |
| **Obra principal** | Segundo tubo del Túnel de Occidente | Túnel y variante Fuemia |
| **Valor del contrato**¹ | $2,24 billones | $2,57 billones |

<sub>¹ Pesos constantes de diciembre de 2012. Fuente: partes especiales de los contratos de concesión.</sub>

### 🔍 Metodología

La evaluación usa dos perspectivas:

| Perspectiva | Qué mide | Indicadores |
|:--|:--|:--|
| **Proyecto APP (*F*)** | Si cada concesión es viable | VP, VA, TIR y B/C |
| **Egreso fiscal (*EF*)** | Cuánto le cuesta cada una al Estado; **define la elección** | VP del egreso fiscal |

Se complementa con análisis de **sensibilidad**, de **riesgo** y **PESTEL**.

## 🗂️ Estructura del repositorio

```text
.
├── .github/workflows/
│   └── compilar.yml                 Compila y publica el PDF
├── anexos/
│   ├── imagenes.md                  Descripción de las capturas
│   └── *.png                        Capturas del ANISCOPIO (sobre todo Mar 2)
└── docs/
    ├── main.tex                     Documento principal
    ├── referencias.bib              Bibliografía
    ├── biblio-ieee-javeriana.tex    Ajustes al estilo de citas IEEE
    ├── bitacora_prompts.txt         Bitácora de prompts usados con IA
    └── figurass/
        └── vp_vs_i.png              Gráfica VP vs. i
```

## 🔄 Versiones

Cada push a `main` compila el documento y publica una release numerada (`V1`, `V2`, …) con el PDF adjunto. Las anteriores siguen disponibles en la [lista de releases](https://github.com/cromerosi/Proyecto-Ingeco/releases).

## 🤖 Uso de IA en el proyecto

Los prompts usados con asistentes de IA y sus respuestas quedan registrados en [`docs/bitacora_prompts.txt`](docs/bitacora_prompts.txt).

<details>
<summary><b>Sobre Claude como contribuidor del proyecto</b></summary>

<br>

En la pestaña de contribuidores aparece Claude. Su primer commit, de correcciones de estilo, fue removido del historial de `main`. Para consultarlo desde la terminal:

```bash
# 1. Clonar el repositorio
git clone https://github.com/cromerosi/Proyecto-Ingeco

# 2. Acceder al proyecto
cd Proyecto-Ingeco

# 3. Actualizar referencias remotas
git fetch --all

# 4. Consultar los commits de Claude
git log --all --oneline --author="Claude"
```

<img width="1302" height="449" alt="Commit de Claude en el historial" src="https://github.com/user-attachments/assets/c9693848-2a9e-4b47-af6d-c0c73e739b3f" />

</details>

## 👥 Autores

<div align="center">

**S. Franco** · **J. Foglia** · **C. Romero**

Departamento de Ingeniería de Sistemas e Industrial<br>
Universidad Nacional de Colombia, sede Bogotá

</div>
