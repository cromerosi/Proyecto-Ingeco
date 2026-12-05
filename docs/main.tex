% =====================================================================
%  Proyecto Final Ingeniería Económica 2026-2
%  Análisis de la TMAR para proyectos públicos en Colombia
%  (Autopista al Mar 1 vs. Autopista al Mar 2)
%
%  Conversión a LaTeX del documento Word "Proyecto_Fina_IEEE.docx".
%  El texto es el del grupo, sin cambios de redacción. Los comentarios
%  "% TODO" marcan lo que falta, lo ambiguo y el texto de la plantilla
%  IEEE de Word que quedó en el documento original.
%
%  Compilar:  latexmk -pdf main.tex
%  (pdflatex + biber; en Overleaf funciona tal cual)
% =====================================================================
\documentclass[11pt,letterpaper]{article}

% ---------- Idioma y codificación ----------
\usepackage[T1]{fontenc}
\usepackage[utf8]{inputenc}
\usepackage[spanish,es-noshorthands,es-tabla]{babel}
\usepackage[autostyle=false,style=english]{csquotes}

% ---------- Fuente y página ----------
% El enunciado pide Times 10/11 e interlineado 1.15 (máx. 15 páginas).
\usepackage{mathptmx} % Times
\usepackage[margin=2.5cm]{geometry}
\usepackage{setspace}
\setstretch{1.15}

% ---------- Paquetes generales ----------
\usepackage{amsmath}
\usepackage{graphicx}
\usepackage{booktabs}
\usepackage{caption}
\usepackage{xurl}
\usepackage[hidelinks]{hyperref}

% ---------- Títulos de sección estilo IEEE (I., A., 1)) ----------
\usepackage{titlesec}
\renewcommand{\thesection}{\Roman{section}}
\renewcommand{\thesubsection}{\Alph{subsection}}
\renewcommand{\thesubsubsection}{\arabic{subsubsection})}
\titleformat{\section}{\centering\normalsize\scshape}{\thesection.}{0.5em}{}
\titleformat{\subsection}{\normalsize\itshape}{\thesubsection.}{0.5em}{}
\titleformat{\subsubsection}[runin]{\normalsize\itshape}{\thesubsubsection}{0.5em}{}[:]
\titlespacing*{\section}{0pt}{1.2ex plus .5ex}{0.8ex}
\titlespacing*{\subsection}{0pt}{1ex plus .3ex}{0.5ex}

% ---------- Bibliografía IEEE (Manual IEEE Javeriana Cali) ----------
\usepackage[style=ieee,backend=biber,sorting=none]{biblatex}
\addbibresource{referencias.bib}
\input{biblio-ieee-javeriana}

% ---------- Autores ----------
\usepackage{authblk}
\renewcommand\Authfont{\normalsize}
\renewcommand\Affilfont{\small}
\setlength{\affilsep}{0.5em}

\title{Análisis de la TMAR Para Proyectos Públicos en Colombia\\[0.3em]
  \large Proyecto Final Ingeniería Económica}
\author[1]{S. Franco}
\author[1]{J. Foglia}
\author[1]{C. Romero}
\affil[1]{\textit{Estudiante de Ingeniería de Sistemas Universidad Nacional de Colombia}\\
  Departamento de Ingeniería de Sistemas e Industrial\\
  Bogotá, Colombia\\
  \href{mailto:sofrancos@unal.edu.co}{sofrancos@unal.edu.co},
  \href{mailto:jfoglia@unal.edu.co}{jfoglia@unal.edu.co},
  \href{mailto:cromerosi@unal.edu.co}{cromerosi@unal.edu.co}}
\date{}

\begin{document}
\maketitle

% ---------------------------------------------------------------------
\noindent\textbf{\textit{Abstract}---Este informe evalúa financieramente dos concesiones
viales 4G de la ANI, Autopista al Mar 1 y Autopista al Mar 2, como
proyectos mutuamente excluyentes. Se construyen las series de flujos de
efectivo a partir de los contratos de concesión y se descuentan con una
TMAR de 9~\% efectiva anual real, la Tasa Social de Descuento adoptada
por el DNP. Se calculan valor presente, valor anual, tasa interna de
retorno y relación beneficio/costo, y se analiza la posibilidad de
múltiples TIR. La sensibilidad entre 6~\% y 12~\% y el análisis de riesgo
muestran [resultado]. % TODO: completar [resultado]
Un análisis PESTEL complementa la evaluación. Se
concluye que [proyecto recomendado] % TODO: completar [proyecto recomendado]
es la alternativa más conveniente.}

\medskip
\noindent\textbf{\textit{Keywords---TMAR, tasa social de descuento, valor presente neto, tasa
interna de retorno, beneficio/costo, análisis de sensibilidad,
PESTEL.}}
% TODO: el enunciado pide un resumen de máximo 200 palabras; revisar
% si este Abstract es ese resumen. ¿"Abstract"/"Keywords" o
% "Resumen"/"Palabras clave"?

% =====================================================================
\section{Introducción}

% TODO (ortografía, sin corregir): "colombia" -> "Colombia".
La brecha de infraestructura vial en colombia ha representado
históricamente un rezago respecto a países aledaños, que ha limitado su
competitividad como país. Con el propósito de cerrar la brecha, el
Gobierno nacional lanzó en 2013 el programa 4G de concesiones viales, el
cual se pretendía fuera ejecutado por la ANI financiado entre el sector
público y privado. Se buscaba mantener, construir, operar las vías con
financiamiento privado a cambio de aportes de los peajes \cite{conpes3760}.

% TODO (sin corregir): "176 Km" y "254 kM" -> unidad "km"; ". conectando"
% empieza en minúscula tras punto; la longitud de Mar 1 se cita con [8]
% (contrato de Mar 2): ¿debería citarse también el contrato 014 de 2015?
Algunos de los proyectos de este programa son las autopistas al mar 1 y
2, cuyos contratos son respectivamente el 014 y 018 de 2015
\cite{ani2015contrato014}, \cite{ani2015contrato018}. Mar 1 se extiende
176 Km y Mar 2 de Cañasgordas a Necoclí, con
254 kM \cite{ani2015contrato018}. conectando Medellín y Antioquia con la zona Caribe del
país.

Inicialmente trabajaremos bajo el supuesto de que solo será posible
escoger una de las alternativas para financiarla con el presupuesto
público, por lo que en este documento se pretende determinar cuál de las
dos es la más conveniente y beneficiosa económicamente para el país
(para varios ámbitos, no solo el económico, y estos aspectos se
determinarán mediante un análisis PESTEL que abarca desde 2015 hasta el
2026).

Se utilizarán herramientas como la Tasa Social de Descuento del país, en
este caso una tasa del 9\% adoptada por el DNP \cite{dnp2022res1092}, además de análisis
y cálculos de flujos de efectivo con sus respectivos valores presentes,
valores anuales, TIR, relaciones B/C, análisis de sensibilidad y de
riesgo, y gráficas para mejor ilustrar la sensibilidad de parámetros en
el análisis.

% =====================================================================
\section{Marco de Referencia}

% TODO: los títulos de subsección de abajo son de la plantilla IEEE de
% Word ("Selecting a Template (Heading 2)", "Maintaining the Integrity of
% the Specifications"). Se dejan comentados; poner los títulos propios.
% \subsection{Selecting a Template (Heading 2)}
% TODO (nota del grupo): 200 palabras, TMAR 9%, métodos VP, VA, TIR, B/C
% TODO: aquí deberían citarse las referencias sobre la TSD que hoy no
% se citan en el texto (Piraquive et al. 2018, DNP Doc. 490, Rodríguez
% 2007, Campos et al. 2016). Mientras tanto se incluyen con \nocite al
% final para que aparezcan en Referencias.

% \subsection{Maintaining the Integrity of the Specifications}

% =====================================================================
\section{Descripción de Proyectos Utilizados}

% TODO (nota del grupo): Datos de cada contrato y cosas imprtantes de
% los documentos de MAR1 y MAR2

% TODO: subsecciones de la plantilla IEEE ("Abbreviations and Acronyms",
% "Units", "Equations"); se dejan comentadas.
% \subsection{Abbreviations and Acronyms}
% \subsection{Units}
% TODO (nota del grupo bajo "Units"): INDEXADOS
% \subsection{Equations}
% Plantilla para ecuaciones numeradas (el estilo IEEE usa "(1)", no "Eq. (1)"):
% \begin{equation}
%   VP = \sum_{t=0}^{n} \frac{F_t}{(1+i)^t}
%   \label{eq:vp}
% \end{equation}

% =====================================================================
\section{Metodología}

% TODO (nota del grupo): Cómo se construyeron los flujos, los supuestos,
% mención del anexo de google sheets

% TODO: el .docx tenía aquí varios párrafos de instrucciones de la
% plantilla IEEE ("Component heads identify...", "Text heads organize...",
% "Figures and Tables", "Positioning Figures and Tables", "Table Type
% Styles", "Figure Labels"). No son texto del grupo y no se copiaron.
% Plantillas LaTeX equivalentes:
%
% Tabla (el título va ARRIBA de la tabla):
% \begin{table}[htbp]
%   \centering
%   \caption{Título de la tabla}
%   \label{tab:ejemplo}
%   \begin{tabular}{lrr}
%     \toprule
%     Concepto & Mar 1 & Mar 2 \\
%     \midrule
%     VP (COP)  & --- & --- \\
%     \bottomrule
%   \end{tabular}
% \end{table}
%
% Figura (el pie va ABAJO; citar como "Fig.~\ref{fig:vp}"):
% \begin{figure}[htbp]
%   \centering
%   \includegraphics[width=0.8\linewidth]{figuras/vp_vs_i.pdf}
%   \caption{VP en función de la tasa de interés.}
%   \label{fig:vp}
% \end{figure}

% =====================================================================
\section{Resultados}

% TODO: en el .docx estos cinco puntos eran una lista A.--E.; se pasaron
% a subsecciones. Contenido pendiente.
% TODO (sin corregir): "pisibilidad" -> "posibilidad".
\subsection{Flujos de Efectivo}
\subsection{VP o VF y VA}
\subsection{TIR y pisibilidad de múltiples TIR}
\subsection{B/C}
\subsection{Gráficas VP vs i}

% =====================================================================
% TODO: las cuatro secciones siguientes tienen el mismo texto
% provisional ("Análisis de sensiblidad y de riesgo"), copiado del .docx;
% parece un marcador de posición. "sensiblidad" sin corregir.
\section{Análisis de Sensibilidad}

Análisis de sensiblidad y de riesgo

\section{Análisis Pestel}

Análisis de sensiblidad y de riesgo

\section{Evaluación de Alternativas}

Análisis de sensiblidad y de riesgo

\section{Conclusiones}

Análisis de sensiblidad y de riesgo

% =====================================================================
% Referencias del .docx que aún no se citan en el texto.
% TODO: citarlas donde corresponda (probablemente en el Marco de
% Referencia) y borrar este \nocite. El .docx también tenía una
% referencia [9] vacía; no se incluyó.
\nocite{piraquive2018harberger,dnp2018ambientales,rodriguez2007reestimacion,campos2016tasa}

\printbibliography[title={Referencias}]

\end{document}

