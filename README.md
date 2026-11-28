# Entrega-Proyecto-Final

# Proyecto C: Curva de luz de un pulsar.
Este proyecto trato sobre el análisis de curva de luz de un pulsar, la cual es una estrella que emite un pulso de luz que se repite cada cierto tiempo. Los datos tienen 1000 periodos, con 1000 puntos cada uno. Al existir tanto ruido, el pulso no se logra ver a simple vista.

Para lograr el ajuste del pulso, se hizo un plegado (folding): se ponen todos los periodos uno encima de otro y se saca el promedio, con lo que el ruido baja y el pulso aparece. Después al perfil promedio se ke ajusto la curva gaussiana y se hicieron los graficos.

## Archivos
- `Proyecto_Pulsar.ipynb`: notebook con todo el codigo, con comentarios en ciertas lineas para dejar calro el razonamiento detras.
- `Resultados_Pulsar-png`: datos en bruto y perfil promedio con el ajuste.
- `Primeros5segundos.png`: cinco periodos con el pulso ajustado sobre el ruido.

## Datos
El archivo csv de datos no esta incluido debido que excede el tamaño maximo para GitHub (+25Mb).

## Cómo ejecutarlo
1. Abrir `pulsar_folding.ipynb` en Google Colab.
2. Subir `datos_C_curvaluz_pulsar.csv` desde el ícono de la carpeta, a la izquierda.
3. Ir a Entorno de ejecución y elegir Ejecutar todo.
