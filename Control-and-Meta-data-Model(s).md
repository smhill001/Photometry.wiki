##Plotting Configuration

This is a text file that is read and instantiated by the class spec_plot_params.

1. Target - This is intended as an identification string for the specific object of interest. However, I've clearly hacked that purpose to also include being the "target" plot output that might be a composite of different objects etc. Naming this field "Target" is a name space conflict with it's usage in the measurement configuration file.
2. TType - This is the target type. Again, ideally, this is the type of object, e.g., "Stars" for a target of "Vega". However, the hacked version is that this simply provides the object type directory for the **data path** and can be cross wired. For example, the data pertaining to the star S-Ori reside in the M42 directory under the object type directory "Nebulae - Diffuse".
3. X0 - This is the beginning x-axis value for the plot
4. X1 - This is the ending x-axis value for the plot
5. NX - This is the number of ticks along the x-axis
6. Y0 - This is the beginning y-axis value for the plot
7. Y1 - This is the ending y-axis value for the plot
8. NY - This is the number of ticks along the x-axis
9. Ytype - This is the y-axis type, either 'log' or 'lin'
10. ObsType - This is the type of observation. It basically determines whether a line plot is made or a scatter plot without a connecting line. For "broadband", the plot is a scatter plot. For "spectrum", the plot is a line plot.
11. Model - This is currently effectively a placeholder. It would provide a pointer to a model file to which the observational data could be compared by overplotting.

##Measurement Configuration

1. StarIdentifier - Intention was to be the identifier for the object to be measured. As hacked, it provides the project **data path** under which the data files lie. Thus, it fills an analagous role to TType in the plotting config file.
2. Target - This is the identifier for the actual measurement within the data file.  It was necessary to provide this level of direction first for double stars imaged simultaneously in an image, but is fully extensible to multiple (unrelated) stars in an observed field. Naming this field "Target" is a name space conflict with it's usage in the plotting configuration file.
3. DateUT
4. Optics
5. Camera
6. FileList
7. Xcen
8. Ycen
9. R1
10. R2
11. R3


Observations File List?
