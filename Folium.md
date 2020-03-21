|  What  |  How  |
|----|----|
| Import Folium | `import folium` |
| Generate a world map | `world_map = folium.Map(location=[48.15, 17.11], zoom_start=4, tiles='Map Style')` |
| Choropeth map | `map.choropleth(geo_data=geo, data=df, columns=['Neighborhood', 'Count'], key_on='feature.properties.DISTRICT', fill_color='YlOrRd', fill_opacity=0.7, line_opacity=0.2, legend_name='Crime Rate in San Francisco')` |

Some examples are [here](https://labs.cognitiveclass.ai/tools/jupyterlab/lab/tree/labs/DV0101EN/DV0101EN-3-5-1-Generating-Maps-in-Python-py-v2.0.ipynb)