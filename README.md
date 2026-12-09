<div align="center">

# Análisis de la TMAR para proyectos públicos en Colombia

**Autopista al Mar 1 vs. Autopista al Mar 2**

Proyecto final de Ingeniería Económica · 2026-2<br>
Universidad Nacional de Colombia, sede Bogotá

[![Compilar PDF](https://github.com/cromerosi/Proyecto-Ingeco/actions/workflows/compilar.yml/badge.svg?branch=main)](https://github.com/cromerosi/Proyecto-Ingeco/actions/workflows/compilar.yml)
[![Última versión](https://img.shields.io/github/v/release/cromerosi/Proyecto-Ingeco?label=versi%C3%B3n&color=1f4e79)](https://github.com/cromerosi/Proyecto-Ingeco/releases/latest)

### [Descargar el PDF más reciente](https://github.com/cromerosi/Proyecto-Ingeco/raw/pdf/Proyecto-Ingeco.pdf)

</div>

---

> **TL;DR:** comparamos dos autopistas 4G de Antioquia, Mar 1 y Mar 2, para decidir cuál debería financiar el Estado si solo alcanza para una. Descontamos sus flujos de 2015 a 2040 al 9 % real y elegimos según el costo fiscal. Los resultados están en elaboración.

## El proyecto

Si el Estado solo pudiera financiar una de estas dos concesiones viales 4G, ¿cuál convendría más?

El informe las compara como alternativas mutuamente excluyentes. Los flujos de efectivo van de 2015 a 2040, en pesos constantes de diciembre de 2025, y se descuentan con una TMAR del **9 % efectiva anual real**, la Tasa Social de Descuento del DNP.

| | Autopista al Mar 1 | Autopista al Mar 2 |
|:--|:--|:--|
| **Contrato** | 014 de 2015 | 018 de 2015 |
| **Concesionario** | Desarrollo Vial al Mar S.A.S. | Autopistas Urabá S.A.S. |
| **Unidades funcionales** | 4 | 6 |
| **Obra principal** | Segundo tubo del Túnel de Occidente | Túnel y variante Fuemia |
| **Valor del contrato**¹ | $2,24 billones | $2,57 billones |

<sub>¹ Pesos constantes de diciembre de 2012. Fuente: partes especiales de los contratos de concesión.</sub>

La evaluación usa dos perspectivas:

- **Proyecto APP (*F*)**: verifica si cada concesión es viable, con VP, VA, TIR y B/C.
- **Egreso fiscal (*EF*)**: mide cuánto le cuesta cada una al Estado y define la elección.

Se complementa con análisis de sensibilidad, de riesgo y PESTEL.

## Estructura y versiones

```text
.
├── .github/workflows/
│   └── compilar.yml                 Compila y publica el PDF
└── docs/
    ├── main.tex                     Documento principal
    ├── referencias.bib              Bibliografía
    └── biblio-ieee-javeriana.tex    Ajustes al estilo de citas IEEE
```

Cada push a `main` compila el documento y publica una release numerada (`V1`, `V2`, …) con el PDF adjunto. Las anteriores siguen disponibles en la [lista de releases](https://github.com/cromerosi/Proyecto-Ingeco/releases).


## Sobre Claude como contribuidor del proyecto:

Se encuentra en la pestaña de contribuidores una vista disponible que permite ver que solo realizó un commit. Para obtener información respecto a este, en terminal se puede realizar:


# 1. Clonar el repositorio
git clone https://github.com/cromerosi/Proyecto-Ingeco

# 2. Acceder al proyecto
cd Proyecto-Ingeco

# 3. Actualizar referencias remotas
git fetch --all

# 4. Consultar información del commit
git log --all --oneline --author="Claude"

En este momento el commit no aparece en el historial de cambios de main debido a que la contribución fue removida, 
se había utilizado originalmente para correcciones de estilo.

<img width="1302" height="449" alt="image" src="https://github.com/user-attachments/assets/c9693848-2a9e-4b47-af6d-c0c73e739b3f" />




## Autores

**S. Franco** · **J. Foglia** · **C. Romero**

Departamento de Ingeniería de Sistemas e Industrial
