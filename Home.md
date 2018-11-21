Welcome to the R_Model wiki
*Basic Graphics
1). Histogram
2). Bar / Line Chart
3). Box plot
4). Scatter plot
 
*Advance Graphics
1). Heat Map
2). Mosaic Map
3). Map Visualization
4). 3D Graphs
5). Correlogram

1). Histogram
Histogram is basically a plot that breaks the data into bins (or breaks) and shows frequency distribution of these bins.  You can change the breaks also and see the effect it has data visualization in terms of understand ability.
par(mfrow=c(2,5)) command to fit multiple graphs in same page for sake of clarity( see the code below).
The main option sets the Title of Graph and the col option calls in the color pallete from RColorBrewer (library(RColorBrewer)) to set the colors.
line chart showing the increase in air passengers over given time period. Line Charts are commonly preferred when we are to analyse a trend spread over a time period. Furthermore, line plot is also suitable to plots where we need to compare relative changes in quantities across some variable (like time).
Bar Plots are suitable for showing comparison between cumulative totals across several groups.  Stacked Plots are used for bar plots for various categories.






