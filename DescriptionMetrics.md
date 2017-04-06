MSBuffer calculates three metrics: area/length, functional area/length, and count features.

## 1 Area (in hectares)/Length (in meters)

The analysis will provide the calculation of the area of the specified variable of interest within each buffer size. To perform the calculation, the MSBuffer clips the variable of interest using the buffer zone, calculates, and sum the area of all the parts of the polygons of the variable of interest which overlaps the buffer. This is valid when the variable of interest is a shapefile whose geometry is "polygon". The same is valid for length, when the variable of interest is a linear shapefile, e.g. representing rivers or roads. The algorithm clips the variable of interest using the buffer zone and calculates the total length of this variable inside the buffer.

![Illustration of forest area analysis inside a buffer around an area of interest.](https://github.com/LEEClab/MSBuffer/blob/master/images/DescriptionMetrics_1_area.png)

## 2 Functional Area (in hectares)/Functional Length (in meters)

The functional area is the total area functionally connected to the buffer even though this area extends outside the buffer limits. To perform the calculation MSBuffer selects the polygons of the variable of interest that intersects the buffer zone and calculates the area of these polygons. The functional area is the sum of the areas of these polygons. Therefore, this metric takes into account the area of the selected polygons that are present inside the buffer zone, but also their parts that extends outside its limits. The same is valid for the functional length, for linear maps.

![Illustration of forest functional area analysis inside a buffer around an area of interest.](https://github.com/LEEClab/MSBuffer/blob/master/images/DescriptionMetrics_2_functional_area.png)

## 3 Count features

The count feature option counts the number of polygons, lines, or points of the variable of interest that intersect the buffer zone.

![Illustration of number of heat foci inside a buffer around an area of interest.](https://github.com/LEEClab/MSBuffer/blob/master/images/DescriptionMetrics_3_count_features.png)

