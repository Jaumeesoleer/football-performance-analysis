# Football Performance Analysis - Tottenham Hotspur 2015-2016

Análisis avanzado del rendimiento del Tottenham Hotspur durante la temporada 2015-2016, utilizando métricas de Expected Goals (xG), goles, tiros y rendimiento ajustado por minutos. Este proyecto incluye análisis de equipo y de jugadores, así como visualizaciones que ayudan a entender el impacto de cada jugador y el dominio del equipo en los partidos.

## Estructura del proyecto

football-performance-analysis/
│
├── data/
│ ├── raw/ # Archivos originales de partidos, lineups, etc.
│ ├── processed/ # Datos limpios y transformados listos para análisis
│
├── notebooks/
│ ├── 01_data_collection.ipynb
│ ├── 02_data_cleaning.ipynb
│ ├── 03_eda.ipynb
│ ├── 04_team_analysis.ipynb
│ ├── 05_player_analysis.ipynb
│ ├── 06_visualizations.ipynb
│
├── README.md
└── .gitignore

---

## Contenido de los notebooks

1. **01_data_collection.ipynb**: Carga de datos de partidos, alineaciones y estadísticas de jugadores.
2. **02_data_cleaning.ipynb**: Limpieza y transformación de los datos para análisis.
3. **03_eda.ipynb**: Exploración inicial de datos y métricas básicas.
4. **04_team_analysis.ipynb**: Análisis del rendimiento del equipo, xG generado vs concedido, eficiencia ofensiva y defensiva.
5. **05_player_analysis.ipynb**: Análisis del rendimiento individual de jugadores, contribución total y ajustada por minutos.
6. **06_visualizations.ipynb**: Visualizaciones finales para entender patrones, eficiencia y desempeño tanto de jugadores como del equipo.

---

## Conclusiones clave

- **Núcleo del equipo**: Kane, Delle Alli, Eriksen, Toby Alderweireld y Walker son los jugadores con más minutos (≈3000+).
- **Liderazgo en producción total**: Kane, Delle Alli y Eriksen lideran métricas como xG, goles y tiros.
- **Revulsivos efectivos**: Lamela y Son, pese a jugar menos minutos, muestran gran eficiencia.
- **Dominio de partidos**: Tottenham genera consistentemente más xG de lo que concede, especialmente en casa.
- **Impacto individual ajustado por 90 minutos**: Kane lidera en xG/90 y goles/90; jugadores como Son y Delle Alli también destacan.

---

## Requisitos

- Python >= 3.8
- Librerías:
  - pandas
  - matplotlib
  - seaborn
- Jupyter Notebook o JupyterLab

Instalar librerías con:

```bash
pip install pandas matplotlib seaborn

Licencia
Este proyecto es solo para fines educativos y de análisis de datos.
```
