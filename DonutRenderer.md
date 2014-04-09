# Introducion
# Options
## Base options:
* **diameter**: [default: computed] The diameter of each cicles of the donut. (be care with multiple dimentions donuts)
* **innerDiameter**: [default: computed] The diameter of the inner circle of the donut.
* **thickness**: [default: computed] The width of each circles of the donut.
* **padding** : [default: 20] padding between the donut and plot edges, legend, etc.
* **sliceMargin**: [default: 0] angular spacing between donut slices in degrees.
* **ringMargin**: [default: computed] pixel distance between rings, or multiple series in a donut plot.
* **fill**: [default: true] whether to fill the slices of the donut.
* **shadowOffset**: 
* **shadowAlpha**:
* **shadowDepth**:
* **highlightMouseOver**:
* **highlightMouseDown**:
* **highlightColors**:
* **dataLabels**: [default: _'percent'_]
* **showDataCategoryOnHover**:
* **dataLabelFormatString**:
* **dataLabelFormatString**:
* **dataLabelThreshold**:
* **dataLabelPositionFactor**
* **dataLabelNudge**:
* **startAngle**:
* **tickRenderer**:


## v2 options:
* showDataLabels:
* rendererOptions{showDataCategoryOnHover} type: boolean
If true then display a tooltip on mouse over. The data displayed in tooltip is the category of the point.
for example: serie1 ["/", 12] -> prints "/" on tooltip.