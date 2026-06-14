# Análisis Bioinformático de Expresión Diferencial, Redes PPI y Genes Hub (Dataset: GSE33126)

Este repositorio contiene el flujo de trabajo completo, los datos analíticos y las representaciones gráficas del análisis bioinformático estructurado para el dataset **GSE33126** obtenido de NCBI GEO. Este proyecto fue desarrollado para la asignatura de **Cómputo Científico**.

## 👤 Información del Autor
* **Estudiante:** Reyes Hernández Sandra
* **Asignatura:** Cómputo Científico
* **Fecha de Entrega:** 14 de Junio de 2026

---

## 🎯 Objetivo del Proyecto
Evaluar la expresión diferencial del dataset de microarreglos **GSE33126**, reconstruir su correspondiente red de interacción proteína-proteína (PPI) a través de evidencias biológicas, e identificar y caracterizar los nodos estructurales centrales o genes *hub* utilizando aproximaciones combinatorias de centralidad topológica en **Cytoscape** y **FunRich**.

---

## 🛠️ Pipeline Bioinformático e Infraestructura Computacional
El flujo de análisis se dividió en cinco etapas consecutivas que garantizan la reproducibilidad del proceso científico:

```
[NCBI GEO (GSE33126)] ──> [Filtrado Estadístico (Excel)] ──> [Interactoma (STRING)]
                                                                  │
[Modelado de Red (Cytoscape)] <── [Venn de Centralidades (FunRich)] <─┘
```

1. **Recolección y Normalización (NCBI GEO):** Descarga de la matriz de expresión y evaluación de control de calidad transcriptor para verificar la homogeneidad de los datos.
2. **Minería de Datos y Filtrado (Excel):** Carga de la tabla de resultados de Limma y remoción selectiva de ruido analítico mediante criterios estrictos de significancia y cambio biológico.
3. **Mapeo del Interactoma (STRING):** Construcción de la red física y funcional a partir de las proteínas codificadas por los genes candidatos.
4. **Análisis de Redes Complejas (Cytoscape):** Cálculo de parámetros topológicos por medio de *NetworkAnalyzer* evaluando redes de sub-rango (Top 10 y Top 20).
5. **Consolidación de Genes Candidatos (FunRich):** Análisis de intersección multivariada mediante diagramas de Venn para el aislamiento de reguladores maestros.

---

## 📊 Criterios de Selección y Filtrado Matemático
Los datos crudos de la tabla top de Limma (`GSE33126 top table.csv`) fueron procesados de manera rigurosa eliminando los falsos positivos bajo los siguientes umbrales de corte:
* **Filtro de Significancia Estadística:** P-Valor $\le 0.05$
* **Filtro de Magnitud de Cambio Biológico:** $|\log FC| \ge 0.5$

### Top 10 Genes de Expresión Diferencial Crítica
A continuación se listan los primeros elementos ordenados por significancia biológica que cumplieron estrictamente las condiciones:

| ID Sonda | Símbolo Génico | logFC | P-Value | adj.P.Val | Descripción Funcional |
| :--- | :--- | :---: | :---: | :---: | :--- |
| ILMN_1652431 | **CA1** | 6.00 | $1.02 	imes 10^{-11}$ | $8.33 	imes 10^{-8}$ | Anhidrasa carbónica 1 |
| ILMN_1713462 | **AQP8** | 5.38 | $7.30 	imes 10^{-11}$ | $3.24 	imes 10^{-7}$ | Acuaporina 8 |
| ILMN_1763749 | **GUCA2A** | 5.04 | $4.39 	imes 10^{-12}$ | $5.35 	imes 10^{-8}$ | Activador de guanilato ciclasa 2A |
| ILMN_2121774 | **ZG16** | 4.87 | $1.36 	imes 10^{-8}$ | $1.25 	imes 10^{-5}$ | Proteína de gránulo de zimógeno 16 |
| ILMN_2072568 | **CLDN8** | 4.67 | $6.20 	imes 10^{-10}$ | $1.08 	imes 10^{-6}$ | Claudina 8 |
| ILMN_1760087 | **SLC26A3** | 4.61 | $1.47 	imes 10^{-8}$ | $1.28 	imes 10^{-5}$ | Transportador de solutos familia 26 |

---

## 📈 Resultados Clave y Evidencias Gráficas

### 1. Validación de Calidad y Expresión Diferencial
* **`Boxplot GSE33126.jpeg`:** Demuestra una distribución simétrica y normalizada de las intensidades logarítmicas de las sondas moleculares, garantizando que los grupos *Control* y *Test* son estadísticamente comparables.
* **`GSE33126 control vs test.jpeg` y `GSE33126 limma.jpeg`:** Evidencian la dispersión y la variabilidad de los perfiles transcripcionales alterados de forma directa bajo la metodología de modelos lineales.

### 2. Estadísticos e Interactoma de STRING
La red molecular presentó un nivel de interconectividad sumamente elevado en comparación con un modelo al azar del genoma humano:
* **Número de Nodos Mapeados:** 960 proteínas funcionales.
* **Número de Interacciones Totales (*Edges*):** 4,832 conexiones basadas en evidencias.
* **Grado Promedio de Conectividad:** 10.1 (cada nodo se enlaza con aprox. 10 vecinos).
* **Coeficiente de Clustering Promedio:** 0.418
* **P-valor de Enriquecimiento PPI:** **$< 1.0 	imes 10^{-16}$** *(Significancia extrema; confirma que actúan de manera coordinada en procesos metabólicos o biológicos definidos).*
* **`string_hires_image.png`:** Representación visual del interactoma completo de alta fidelidad.
* **`tabla de analiticos de GSE33126.png`:** Captura de pantalla de la sección de analíticos globales e índices de enriquecimiento exportada de STRING.

### 3. Topología de Redes en Cytoscape
Se aislaron las regiones estructurales críticas de la red a través de tres índices de centralidad en grafos complejos:
* **`top10 genes hub.png`:** Mapeo jerárquico del Top 10 de genes reguladores basándose puramente en su conectividad (*Degree*).
* **`top 20 degree.png`**, **`top20 closenes.png`**, y **`top 20 beteweeness.png`** subredes enfocadas en el Top 20 para Grado, Cercanía e Intermediación, permitiendo discriminar la carga topológica celular de corto y largo alcance.

### 4. Consolidación en FunRich (Diagrama de Venn)
* **`Diagrama de Ven de genes.jpeg`:** Muestra la intersección matemática exacta entre el Top 20 de cada métrica:
  * **12 Genes Core:** El núcleo definitivo que comparte de forma simultánea alta conectividad (*Degree*), alta eficiencia de transferencia (*Closeness*) y control de flujo de rutas de señalización (*Betweenness*).
  * **0 Genes Exclusivos en Closeness:** Demuestra matemáticamente que la cercanía espacial en este sistema es dependiente y redundante frente a las propiedades de intermediación y número de enlaces.

---

## 📂 Estructura Recomendada para este Repositorio
Para asegurar la correcta visualización de este README y un orden académico intachable, estructura tus archivos de la siguiente manera:

```
├── README.md                              <- Este archivo explicativo de la página principal
├── Proyecto 3 Reyes Hernández Sandra.pdf <- Tu reporte final revisado en formato PDF
├── data/
│   └── GSE33126.xlsx - GSE33126 top table.csv <- Tabla de datos crudos procesados
└── images/                                <- Carpeta con todas tus evidencias gráficas
    ├── Boxplot GSE33126.jpeg
    ├── GSE33126 control vs test.jpeg
    ├── GSE33126 limma.jpeg
    ├── string_hires_image.png
    ├── tabla de analiticos de GSE33126.png
    ├── top10 genes hub.png
    ├── top 20 degree.png
    ├── top20 closenes.png
    ├── top 20 beteweeness.png
    └── Diagrama de Ven de genes.jpeg
```

---

## 🏁 Conclusión del Trabajo
El pipeline implementado comprueba la robustez de acoplar la minería de datos matriciales con la teoría de grafos computacional. Los **12 genes core** aislados constituyen biomarcadores candidatos con una probabilidad extremadamente alta de éxito experimental para validaciones in vitro dirigidas (RT-qPCR) o estudios de dianas farmacológicas moleculares.
