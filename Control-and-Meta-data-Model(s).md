## General Information

Currently the control and meta-data are spread across three text files, a class (filters), and FITS header information. There is substantial "cross-contamination" of intention and name space that needs to be resolved. Also, there needs to be a more clear file naming convention since it would be best to construct file names and paths as automatically as possible.

##Plotting Configuration

The purpose of this configuration file is to provide all metadata needed to create a given plot. This metadata is adjusted according to the intent of the plot and depending on the astronomical targets. This is a text file that is read and instantiated by the class spec_plot_params.

*This file should contain the plot name as the primary key for the plotting parameters* ***and*** *as a pointer to the associated measurements file. Path information should be incorporated solely into the measurements file, along with a pointer to the data list file.*

1. Plot - This is the primary key for a given plot. It appears as the title of the plot and should encapsulate the intention of the plot.
2. X0 - This is the beginning x-axis value for the plot
3. X1 - This is the ending x-axis value for the plot
4. NX - This is the number of ticks along the x-axis
5. Y0 - This is the beginning y-axis value for the plot
6. Y1 - This is the ending y-axis value for the plot
7. NY - This is the number of ticks along the x-axis
8. Ytype - This is the y-axis type, either 'log' or 'lin'
9. ObsType - This is the type of observation. It basically determines whether a line plot is made or a scatter plot without a connecting line. For "broadband", the plot is a scatter plot. For "spectrum", the plot is a line plot.
10. MeasList - This field provides the file name for the measurements to be included in the plot. There may be many measurements of the same object, potentially with different instruments. Or, there may be plots of many objects  for the sake of comparison.

##Measurement Configuration

*This file should be named according to the plot name. It should contain the path information to the data files, e.g., observation data object type, observation data object ID, observation data date.* It should also include a designation for the measurement target object within the observation field. If the observation field primary target is the same as the measurement target, then the observation data object ID will match the designation*

1. StarIdentifier - Intention was to be the identifier for the object to be measured. As hacked, it provides the project **data path** under which the data files lie. Thus, it fills an analagous role to TType in the plotting config file.
2. Target - This is the identifier for the actual measurement within the data file.  It was necessary to provide this level of direction first for double stars imaged simultaneously in an image, but is fully extensible to multiple (unrelated) stars in an observed field. Naming this field "Target" is a name space conflict with it's usage in the plotting configuration file.
3. DateUT - This is the observation date. Since many observations are confined to a single night, this is used for part of the **data path**. However, for data that span multiple nights, especially when deep exposures are used some alternative should be found.  That said, multiple plots for a single object, but different nights is also a use case.
4. Optics - This is a string pointer into optical properties of the system, but is not yet (as of 3/13/2017) implemented. The minimum to be included is the aperture area and a measure of focal length.
5. Camera - This is a string pointer into camera properties. It is currently unused.
6. FileList - This is the name of the local file containing the list of FITS image files to be measured.
7. Xcen - The x-coordinate (floating point) of the central pixel about which the photometric measurement will be made. Ultimately, there should be an additional flag parameter indicating whether this is in sensor or sky coordinates.
8. Ycen - The y-coordinate (floating point) of the central pixel about which the photometric measurement will be made. Ultimately, there should be an additional flag parameter indicating whether this is in sensor or sky coordinates.
9. R1 - This is the innermost radius of the aperture used for photometry.  This encircles the area to be integrated as **signal**.
10. R2 - This is the radius at which the background annulus begins. It should be => R1. **A error should be trapped if the condition R2=>R1 is not met.**
11. R3 - This is the radius at which the background annulus ends. It should be => R2. **A error should be trapped if the condition R3=>R2 is not met.**

##Observations File List

This is a straight list of FITS files all residing within the target data directory. Metadata regarding filter band is taken from the FITS header. Similarly, aperture data could be taken from the header, but better data integrity will be realized if an optics keyword is used to point to a controlled aperture look-up table. However, the current default will be to use the optics keyword in the measurement configuration file.

##Filter Response Class

This is a class encapsulating filter performance indexed by a filter string read from FITS headers. Currently the performance data is somewhat *ad hoc* - in fact inconsistent between filters.  There is plenty of room to extend the contents of this class, but that is dependent on completing work in a **new project on system response**. 