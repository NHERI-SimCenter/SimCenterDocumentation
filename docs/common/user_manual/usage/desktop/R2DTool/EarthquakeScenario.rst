.. _ground_motion_tool:

Earthquake Event Generation
---------------------------

The **Earthquake Event Generation** tool, opened from the **Tools** menu, generates earthquake intensity measures, and optionally selects and scales ground motion records, at a set of sites for earthquake scenarios forecast from an earthquake rupture forecast (ERF) model. The tool's tabs are detailed below, with use cases described in the :ref:`technical manual <lblEQSimulationUseCases>`.

Overview
********

The tool, shown in :numref:`fig-R2DEQSToolOverview`, has six tabs: **Sites**, **Earthquake Rupture**, **Scenario Selection**, **Ground Motion Models**, **Ground Failure Models**, and **Record Selection and Run**. Along the bottom of the tool are the buttons:

- **Load:** Load the inputs of all tabs from a previously saved ``.json`` file (see :ref:`lbl-EQToolSaveLoad`).
- **Save:** Save the inputs of all tabs to a ``.json`` file.
- **Forecast Rupture Scenarios:** Create the site model and forecast the earthquake rupture scenarios for the sites and rupture model defined in the **Sites** and **Earthquake Rupture** tabs (see :ref:`lbl-EQToolForecast`).
- **Run Hazard Simulation:** Compute the intensity measures, ground failure, and ground motion record selection for the selected scenarios (see :ref:`lbl-EQToolRunHazard`).
- **Close:** Close the tool.

.. _fig-R2DEQSToolOverview:

.. figure:: figures/R2DEQSToolOverview.png
  :align: center
  :figclass: align-center

  Earthquake Event Generation tool.

Using the tool is a two step process:

#. Define the sites in the **Sites** tab and the earthquake rupture model in the **Earthquake Rupture** tab, and press **Forecast Rupture Scenarios**. The **Scenario Selection** tab and the tabs that follow it are disabled until the rupture scenarios have been forecast (or restored with **Load**), as their inputs depend on the forecast scenarios.
#. Select the scenario(s) in the **Scenario Selection** tab, define the ground motion models, ground failure models and record selection in the tabs that follow, and press **Run Hazard Simulation**. The **Run Hazard Simulation** button is enabled only once the scenarios have been forecast and, for the **Scenario-specific** selection method, a source and a rupture have been selected. It is disabled while a hazard simulation is running.

Pressing **Forecast Rupture Scenarios** again clears the scenario selections made in the **Scenario Selection** tab, as they refer to the previously forecast ruptures.

.. _lbl-EQToolSaveLoad:

Save and Load
+++++++++++++

**Save** writes the inputs of all the tabs, and the work directory (see :ref:`lbl-EQToolWorkDir`), to a ``.json`` file. If the rupture scenarios have been forecast, the file also records the location of the forecast results (``SimCenterSiteModel.csv`` and ``RupFile.geojson``) and, for the OpenQuake ERF, the full path of the Source Model File.

**Load** reads a saved ``.json`` file back into the tabs. If the forecast results recorded in the file still exist, they are copied into the work directory and the **Scenario Selection** tab and the tabs that follow are enabled, so the hazard simulation can be run without forecasting the rupture scenarios again. As the forecast results are not copied when saving, to keep them between runs copy the files to another location before forecasting again.

Load checks the input in the file. A value that is not valid (e.g., an unknown model name, or a number where text is expected) stops the load with a message in the **Program Output** naming the input. A file referred to in the input that cannot be found (e.g., a raster file, a site file, or a hazard curve file on another computer) is reported and that input is left unchanged.


Sites
*****

The **Sites** tab (:numref:`fig-R2DEQSSitePanel`) defines the geographical locations of the sites and the models used for their seismic site characteristics.

.. _fig-R2DEQSSitePanel:

.. figure:: figures/R2DEQSSitePanel.png
  :align: center
  :figclass: align-center

  Sites tab.

Site Definition Options
+++++++++++++++++++++++

Sites can be defined as a single location, multiple locations on a grid, or a collection of scattered sites provided in a file, as selected in the **Site** box at the top of :numref:`fig-R2DEQSSitePanel`. The available methods are:

#. **Single Location**

   The **Single Location** pane is shown in :numref:`fig-R2DEQSSSiteSinglePane`. A single site where the seismic hazard is analyzed is defined with the following inputs:

   - **Location:** The latitude and longitude of the site.
   - **Vs30 model:** The model of the average shear-wave velocity (m/s) between 0 and 30 meters depth (Vs30).
   - **Z1pt0 model:** The model of depth (m) to where shear-wave velocity = 1.0 km/sec (the first occurrence if more than one depth exists).
   - **Z2pt5 model:** The model of depth (m) to where shear-wave velocity = 2.5 km/sec (the first occurrence if more than one depth exists).
   - The details of the available Vs30, Z1pt0, and Z2pt5 models in R2D are described :ref:`here <lbl-shearWaveVelocity>`.

   .. _fig-R2DEQSSSiteSinglePane:

   .. figure:: figures/R2DEQSSSiteSinglePane.png
     :align: center
     :figclass: align-center

     Single location site definition.

#. **Grid of Locations**

   In the **Grid of Locations** pane, shown in :numref:`fig-R2DEQSSSiteGridPane`, the sites are the nodes of a grid. The grid is defined by:

   - **Latitude Extents:** The minimum and maximum latitude values that the grid will span.
   - **Longitude Extents:** The minimum and maximum longitude values that the grid will span.
   - **Latitude Discretization:** The number of divisions along the latitude direction.
   - **Longitude Discretization:** The number of divisions along the longitude direction.

   A grid with :math:`n` latitude and :math:`m` longitude divisions has :math:`(n+1) \times (m+1)` sites. The grid values can be entered in the pane, defined on a map (see below), or restored with **Load**; the sites used when the rupture scenarios are forecast are created from the grid values shown in the pane. The extents are held to 3 decimal places.

   In addition to the grid, the following inputs are required:

   - **Vs30 model:** Same as for the **Single Location** site definition method.
   - **Z1pt0 model:** The model of depth (m) to where shear-wave velocity = 1.0 km/sec. If the "User-specified" option is selected, the user-specified value will be applied to all grid points.
   - **Z2pt5 model:** The model of depth (m) to where shear-wave velocity = 2.5 km/sec. If the "User-specified" option is selected, the user-specified value will be applied to all grid points.
   - The details of the available Vs30, Z1pt0, and Z2pt5 models in R2D are described :ref:`here <lbl-shearWaveVelocity>`.

   .. _fig-R2DEQSSSiteGridPane:

   .. figure:: figures/R2DEQSSSiteGridPane.png
     :align: center
     :figclass: align-center

     Grid of locations site definition pane.

   To define the grid on a map, click the **Define Grid on Map** button and a **Grid Selection Window** will appear with the grid, as seen in :numref:`fig-R2DEQSSGridSelection`. Click and drag the **Resize** and **Move** handles, shown as blue circles, to resize and move the grid. Changing the latitude and longitude discretization changes the number of grid divisions on the map. The grid extents in the pane are updated as the grid is changed on the map. Once the grid is defined the window can be closed; press **Define Grid on Map** again to view or modify the grid.

   .. _fig-R2DEQSSGridSelection:

   .. figure:: figures/R2DEQSSGridSelection.png
     :align: center
     :figclass: align-center

     Selection of grid on the map.

#. **Scattering Locations**

   In the **Scattering Locations** pane, shown in :numref:`fig-R2DEQSSSiteScatterPane`, the user provides a list of sites in a file. The following inputs are required:

   - **Site File (.csv):** The user-provided file, in ``.csv`` format, which contains the list of sites and corresponding site data. Users can provide user-specified Vs30, Z1pt0 and Z2pt5 values. The conventions to define the ``.csv`` file are described :ref:`here <lbl-siteFileAndSCSiteModel>`.
   - **Sites to Analyze Filter:** A filter to select a subset of the sites in the Site File to analyze. All sites will be analyzed if this field is left empty.
   - **Vs30 model:** The model of the average shear-wave velocity (m/s) between 0 and 30 meters depth (Vs30). With the "User-specified" option, the Vs30 at each site is provided in the Site File (.csv) as described in :ref:`Site File (.csv) definition <lbl-siteFileAndSCSiteModel>`.
   - **Z1pt0 model:** The model of depth (m) to where shear-wave velocity = 1.0 km/sec. If the "User-specified" option is selected, R2D will check if a "z1pt0" column exists in the Site File (.csv). If such a column exists, the values in the Site File (.csv) will be used. Otherwise, the value specified in the **Z1pt0** pane will be applied to all sites.
   - **Z2pt5 model:** The model of depth (m) to where shear-wave velocity = 2.5 km/sec. If the "User-specified" option is selected, R2D will check if a "z2pt5" column exists in the Site File (.csv). If such a column exists, the values in the Site File (.csv) will be used. Otherwise, the value specified in the **Z2pt5** pane will be applied to all sites.
   - The details of the available Vs30, Z1pt0, and Z2pt5 models in R2D are described :ref:`here <lbl-shearWaveVelocity>`.

   .. _fig-R2DEQSSSiteScatterPane:

   .. figure:: figures/R2DEQSSSiteScatterPane.png
     :align: center
     :figclass: align-center

     Scattering sites input pane.


.. _lbl-shearWaveVelocity:

Shear Wave Velocity
+++++++++++++++++++

In seismic hazard analysis, the **Shear Wave Velocity** at a site is of interest
because it gives an indication of whether the expected shaking in response to an
Earthquake Rupture may be higher. For instance, at a bedrock site (high shear-wave
velocity) there will be little amplification of seismic waves, whereas in a sedimentary
basin (low shear-wave velocity) one might expect intense amplification. Vs30, Z1pt0,
and Z2pt5 are several ways that shear-wave velocity data is incorporated into seismic hazard calculations.

#. **Vs30 Model**

   Vs30 stands for the average shear-wave velocity between 0 and 30 meters depth.
   More information is available at the `USGS Global Vs30 Map Server site <https://earthquake.usgs.gov/data/vs30/>`_.
   Some ground motion prediction equations (e.g., Abrahamson, Silva, and Kamai (2014) [AbrahamsonSilvaKamai2014]_) require knowing whether a Vs30 value was
   measured or inferred. Inferred Vs30 values are estimated based on correlations
   with local surface geology or slope and may introduce larger intra-event standard
   deviations. See detailed discussions in [AbrahamsonSilvaKamai2013]_.
   R2D exposes five Vs30 models, all retrieved through the OpenSHA site-data
   API, plus a user-specified method to provide measured Vs30 values. The
   first four are derived from California-specific surveys and only return
   values inside the state; sites outside California fall back to the
   global Wald & Allen model. The unit of Vs30 in R2D is meter per second.

   - Thompson VS30 Map (2022) [California only] [Thompson2022]_

     Latest revision of Thompson's hybrid California Vs30 map. ~92 m
     (3 arc-sec) native resolution, combining Wills et al. (2015) with
     geology- and topography-based proxies where direct measurements
     are unavailable.

   - Thompson VS30 Map (2018) [California only] [Thompson2018]_

     Earlier version of the Thompson hybrid map, retained for
     backward comparison. Native resolution ~230 m (7.5 arc-sec).
     Use the 2022 map unless reproducing prior results.

   - CGS/Wills VS30 Map (2015) [California only] [willsetal2015]_

     California Geological Survey continuous Vs30 map based on
     correlations of Vs30 with geologic units and surface slope.
     Native ~28 m (0.9 arc-sec) resolution, the finest of the
     five options.

   - CGS/Wills Site Classification Map (2006) [California only] [willsclahan2006]_

     Earlier categorical site-class map (NEHRP-style A/B/C/D
     classes) translated to representative Vs30 values via OpenSHA's
     SiteTranslator. Retained for backward comparison with older
     studies.

   - Global Vs30 from Topographic Slope (Wald & Allen 2008) [WaldAllen2007]_

     Global topographic-slope-based Vs30 estimate (Active Tectonic /
     Stable Continent coefficients applied by region). Native ~925 m
     (30 arc-sec) resolution. This is also the fallback used for any
     site where one of the California-only maps above returns NaN.
     Sites with no slope data (e.g., Antarctica) are left without a
     Vs30 value.

   - User-specified

     This method allows the user to input user-specified Vs30 values.
     The user-specified values should be included in the Site File (``.csv``)
     of the **Scattering Locations** method, in a column named "vs30". If the
     user-specified option is selected, users also need to specify if the
     provided "vs30" values are measured or inferred, by providing a "vsInferred"
     column in the ``.csv`` file or by checking/unchecking the "Specified Vs30
     values are inferred" check box.

#. **Z1pt0 Model**

   The depth (m) to where shear-wave velocity = 1.0 km/sec (the first occurrence if more than one depth exists). Z1pt0 and Z2pt5
   are related to long-period site response. Z2pt5 may be more directly related to the long-period site response, but Z1pt0
   is used in many site classifications because it is closer to the traditional geotechnical parameter of "depth to bedrock" and
   is easier to measure for specific projects [AbrahamsonSilvaKamai2014]_. The unit of Z1pt0 in R2D is meter.

   All OpenSHA basin-depth models are California-only. When a model
   returns NaN at a site (either outside its coverage area or where the
   underlying community velocity model has no data), R2D falls back to
   the empirical prediction equation Eq.1 of [ChiouYoungs2014]_ to infer
   Z1pt0 from Vs30.

   - OpenSHA default model *(recommended default)*: Uses the OpenSHA sequenced fallback, returning the first non-NaN
     value among the providers below, in OpenSHA's default order.
     Recommended when you do not have a strong preference for a specific
     community velocity model.
   - USGS SF Bay Area Velocity Model Release 21.1: Latest USGS San Francisco Bay Area velocity model. Recommended
     for portfolios concentrated in the SF Bay Area, since the
     sequenced default may return a value from an older or
     less-region-specific model first.
   - USGS Bay Area Velocity Model Release 8.3.0: Earlier USGS SF Bay model, retained for backward comparison.
   - SCEC Community Velocity Model Version 4, Iteration 26, Basin Depth: SCEC SoCal community velocity model, Version 4 Iteration 26.
   - SCEC Community Velocity Model Version 4, Iteration 26, M01 w/ Taper, Basin Depth: Tapered variant of CVM4i26.
   - SCEC CCA, Iteration 6, Basin Depth: SCEC Central California community velocity model, Iteration 6.
   - SCEC Community Velocity Model Version 4 Basin Depth: Earlier SCEC SoCal community velocity model (CVM4 base).
   - SCEC/Harvard Community Velocity Model Version 11.9.x Basin Depth: SCEC/Harvard CVM-H.
   - SCEC CyberShake Study 18.8 Stitched Basin Depth: Stitched CVM used in SCEC CyberShake Study 18.8.
   - SCEC CyberShake Study 24.8 Stitched Basin Depth: Stitched CVM used in SCEC CyberShake Study 24.8.
   - User-specified: If the **Single Location** or **Grid of Locations** site definition method is selected, the value specified in the **Z1pt0 Model** pane
     will be applied to all the site(s).
     If the **Scattering Locations** site definition method is selected, R2D will check if a "z1pt0" column exists
     in the Site File (.csv). If such a column exists, the values in the Site File (.csv) will be used.
     Otherwise, the value specified in the **Z1pt0** pane will be applied to all sites.

#. **Z2pt5 Model**

   The depth (m) to where shear-wave velocity = 2.5 km/sec (the first occurrence if more than one depth exists). Z1pt0 and Z2pt5
   are related to long-period site response. Z2pt5 may be more directly related to the long-period site response.
   The unit of Z2pt5 in R2D is meter.

   The Z2pt5 model picker exposes the same set of options as the Z1pt0
   picker (see above). When the selected model returns NaN at a site,
   R2D falls back to the empirical prediction equation Eq.33 of
   [CampbellBozorgnia2014]_ to infer Z2pt5 from Vs30.

   - OpenSHA default model *(recommended default)*: sequenced fallback through OpenSHA's default basin-depth provider order.
   - Specific OpenSHA basin-depth providers: same list as for Z1pt0 above (USGS SF Bay Area 21.1; USGS Bay Area 8.3.0; SCEC CVM4i26 with and without M01 taper; SCEC CCA i6; SCEC CVM4; SCEC/Harvard CVM-H; SCEC CyberShake Study 18.8 and 24.8).
   - User-specified: If the **Single Location** or **Grid of Locations** site definition method is selected, the value specified in the **Z2pt5 Model** pane
     will be applied to all the site(s).
     If the **Scattering Locations** site definition method is selected, R2D will check if a "z2pt5" column exists
     in the Site File (.csv). If such a column exists, the values in the Site File (.csv) will be used.
     Otherwise, the value specified in the **Z2pt5** pane will be applied to all sites.

.. _lbl-siteFileAndSCSiteModel:

Site File (.csv) Definition and SimCenterSiteModel.csv
+++++++++++++++++++++++++++++++++++++++++++++++++++++++

The Site File (.csv) is the user-provided file, in ``.csv`` format, that contains the list of sites and corresponding site data.
At a minimum, the Site File (.csv) must contain the station ID, latitude, and longitude of each site.
If the "User-specified" option is selected in the **Vs30 Model**, **Z1pt0 Model**, or **Z2pt5 Model** panes,
corresponding information should also be included in the Site File (.csv). The naming convention for the columns in the Site File (.csv)
is "ID" for station ID, "lat" for latitude, "lon" for longitude, "vs30" for Vs30, "z1pt0" for
depth (m) to where shear-wave velocity = 1.0 km/sec and "z2pt5" for depth (m) to where shear-wave velocity = 2.5 km/sec.
The station ID must be a consecutive sequence starting from 0.
Users can also provide a column of "vsInferred". The value of "vsInferred" can be either 0 (stands for false) or 1 (stands for true).
If such a value is provided, the "vsInferred" defined in the **Vs30 Model** pane will be overwritten.
Similarly, if users provide a column of "z1pt0" or "z2pt5", the values specified in the
**Z1pt0 Model** and **Z2pt5 Model** panes are overwritten by the values in
the Site File (.csv).

When the **Forecast Rupture Scenarios** button is pressed, R2D creates a **SimCenterSiteModel.csv** based on the site locations and the Vs30, Z1pt0 and Z2pt5 models.
This is the output of the **Sites** tab and is used in the subsequent earthquake hazard simulation workflow. The file is
stored in the "Input" folder of the work directory (see :ref:`lbl-EQToolWorkDir`).

.. note:: Users can check the correctness of the defined site model by reading the **SimCenterSiteModel.csv** file. To
   overwrite a value in the **SimCenterSiteModel.csv**, edit the **SimCenterSiteModel.csv** and load it back
   into R2D as a Site File (.csv) with the **Scattering Locations** method. Then select the "User-specified" option for the **Vs30**, **Z1pt0**, and **Z2pt5** models, and
   the values in the edited **SimCenterSiteModel.csv** will be used in the subsequent earthquake hazard simulation workflow.


.. [AbrahamsonSilvaKamai2013]
   Abrahamson, N. A., Silva, W. J., and Kamai, R., 2013. Update of the AS08 Ground Motion Prediction Equations Based on the NGA-West2 Data Set, PEER Report No. 2013/04, Pacific Earthquake Engineering Research Center, University of California, Berkeley.
.. [Thompson2018]
   Thompson, E.M., 2018, An Updated Vs30 Map for California with Geologic and Topographic Constraints: U.S. Geological Survey data release.
.. [Thompson2022]
   Thompson, E.M., 2022, An Updated Vs30 Map for California with Geologic and Topographic Constraints (ver. 2.0, October 2022): U.S. Geological Survey data release, https://doi.org/10.5066/F7JQ108S.
.. [WaldAllen2007]
   Wald, D. J., & Allen, T. I. (2007). Topographic slope as a proxy for seismic site conditions and amplification. Bulletin of the Seismological Society of America, 97(5), 1379-1395.
.. [willsclahan2006]
   Wills, C. J., & Clahan, K. B. (2006). Developing a map of geologically defined site-condition categories for California. Bulletin of the Seismological Society of America, 96(4A), 1483-1501.
.. [willsetal2015]
   Wills, C. J., Gutierrez, C. I., Perez, F. G., & Branum, D. M. (2015). A next generation VS30 map for California based on geology and topography. Bulletin of the Seismological Society of America, 105(6), 3083-3091


Earthquake Rupture
******************

The **Earthquake Rupture** tab is shown in :numref:`fig-R2DEQSERPane`.
This is where the earthquake rupture(s) in the regional hazard analysis are defined.
The available earthquake rupture definition methods are OpenSHA ERF, Point Source,
and OpenQuake ERF. The details of each method are described below.

.. _fig-R2DEQSERPane:

.. figure:: figures/R2DEQSERPane.png
  :align: center
  :figclass: align-center

  Earthquake Rupture tab.

OpenSHA ERF
+++++++++++
This method defines earthquake ruptures from two Earthquake Rupture
Forecast (ERF) models for California, which are implemented in OpenSHA.
The two ERF models are "WGCEP (2007) UCERF2 - Single Branch" ([Field2009]_)
and "Mean UCERF3" ([Field2017]_).

#. WGCEP (2007) UCERF2 - Single Branch ([Field2009]_)

   This ERF model selects a single branch from UCERF2's logic tree based on the Rupture Offset, Floater Type,
   Background Seismicity, Treat Background Seismicity As, and Probability Model options.
   The ERF model is obtained by interfacing the `MeanUCERF2 <https://github.com/opensha/opensha/blob/master/src/main/java/org/opensha/sha/earthquake/rupForecastImpl/WGCEP_UCERF_2_Final/MeanUCERF2/MeanUCERF2.java>`_
   class in OpenSHA.

#. Mean UCERF3 ([Field2017]_)

   Three of the most commonly used logic trees (named presets in OpenSHA) are available in R2D.
   The presets are selected in the "Mean UCERF3 Presets" combo box. The available presets
   are "(POISSON ONLY) Both FM Branch Averaged", "FM3.1 Branch Averaged", and "FM3.2 Branch Averaged".
   For each preset, there are more options to specify how to treat background seismicity,
   what probability model to use, and other parameters. More details of the ERF models
   can be found on the `OpenSHA website <https://opensha.org/>`_.

For both UCERF models, users also need to specify the Maximum Distance (km) between
the centroid of the sites and the earthquake sources (faults) to consider, and
the maximum and minimum magnitudes to consider in the earthquake hazard simulation.
Only the ruptures that satisfy these three criteria will be selected.

The ruptures are generated when the **Forecast Rupture Scenarios** button is pressed (see :ref:`lbl-EQToolForecast`).
They are saved in a file named ``RupFile.geojson`` in the "Output" folder of
the work directory, and are shown on the map in the lower part of the **Earthquake Rupture** tab.

.. note:: The number of ruptures generated by the UCERFs depends on the Fault Grid Spacing,
   whether background seismicity is included, and the maximum and minimum magnitudes considered.
   Numerous scenarios (over tens of thousands) may be generated if the Mean UCERF3
   model is used. Generating, saving, and visualizing such a large number of ruptures can be slow in R2D.
   If scenario-based ground motion simulation is desired after the earthquake rupture
   forecasting, users are recommended to look for their scenarios in OpenSHA's Deterministic
   calculation type and identify their scenario. Afterward, a narrow selection criteria can be specified
   in R2D to reduce the run time.
.. note:: Using other ERF models available in OpenSHA is also possible by directly running the backend application
   codes of R2D. Please contact the developers at the |messageBoard|
   for inquiries and feature requests.

Point Source
+++++++++++++
The **Point Source** pane, shown in :numref:`fig-R2DEQSSSEQRupPointPane`, defines a single
earthquake rupture. The point source may not accurately reflect real fault geometry but it
may be useful for educational and/or academic use.

The required inputs are:

- **Magnitude:** Magnitude of the earthquake.
- **Location and Depth:** Latitude, longitude, and depth of the earthquake rupture.
- **Rupture Geometry:** Average dip and rake of the rupture.

.. _fig-R2DEQSSSEQRupPointPane:

.. figure:: figures/R2DEQSSSEQRupPointPane.png
  :align: center
  :figclass: align-center

  Point source earthquake rupture.

.. _lbl-ERFOpenquake:

OpenQuake Earthquake Rupture Forecasting
++++++++++++++++++++++++++++++++++++++++
The OpenQuake Earthquake Rupture Forecasting (**OpenQuake ERF**) option uses
the Global Earthquake Model Foundation's `OpenQuake Engine <https://www.globalquakemodel.org/product/openquake-engine>`_
to define ruptures from earthquake sources (faults) and estimate the occurrence rate of earthquake
ruptures. In contrast to **OpenSHA ERF**, where the earthquake source models
are built into the UCERFs, users need to provide a Source File (``.xml``) in `OpenQuake's
conventions <https://docs.openquake.org/oq-engine/manual/latest/user-guide/inputs/seismic-source-model-inputs.html#source-typologies>`_.
Note that although R2D allows defining multiple "sourceGroup", defining seismic
source logic trees is not supported now.

The **OpenQuake ERF** pane, shown in :numref:`fig-R2DEQSOpenQuakeERF`, requires the following inputs:

- **OpenQuake Version:** Version of OpenQuake (currently available is 3.17).
- **Source Model (.xml):** A ``.xml`` file (NRML format) defining an earthquake source geometry, magnitude scaling relationship, rupture aspect ratio, and magnitude frequency distribution. Examples of the rupture files can be found in the `demos folder of OpenQuake's GitHub repo <https://github.com/gem/oq-engine/tree/master/demos>`_. The file is copied into the "Input" folder of the work directory when the rupture scenarios are forecast.
- **Rupture Meshsize (km):** Mesh size for line sources.
- **Area Meshsize (km²):** Mesh size for area sources.
- **Maximum Magnitude:** Maximum considered earthquake magnitude.
- **Minimum Magnitude:** Minimum considered earthquake magnitude.
- **Magnitude-Frequency Distribution Bin Width:** Bin width to discretize the Magnitude-Frequency Distribution defined in the Source Model File.

.. TODO: the pane also shows a Maximum Distance (km) input, which is not currently passed to the backend.

.. _fig-R2DEQSOpenQuakeERF:

.. figure:: figures/R2DEQSOpenQuakeERF.png
  :align: center
  :figclass: align-center

  OpenQuake ERF input.

.. [Field2009]
   Field, E. H., Dawson, T. E., Felzer, K. R., Frankel, A. D., Gupta, V., Jordan, T. H., ... & Wills, C. J. (2009). Uniform California earthquake rupture forecast, version 2 (UCERF 2). Bulletin of the Seismological Society of America, 99(4), 2053-2107.

.. [Field2017]
   Field, E. H., Jordan, T. H., Page, M. T., Milner, K. R., Shaw, B. E., Dawson, T. E., ... & Thatcher, W. R. (2017). A synoptic view of the third Uniform California Earthquake Rupture Forecast (UCERF3). Seismological Research Letters, 88(5), 1259-1267.


.. _lbl-EQToolForecast:

Forecast Rupture Scenarios Button
++++++++++++++++++++++++++++++++++
The **Forecast Rupture Scenarios** button is in the row of buttons at the bottom of the tool.
Pressing it clears the "Input" and "Output" folders of the work directory (see :ref:`lbl-EQToolWorkDir`) and the selections in the **Scenario Selection** tab.
R2D then creates a ``SimCenterSiteModel.csv`` in the "Input" folder, containing the locations
and site characteristics defined in the **Sites** tab.

R2D then runs the earthquake rupture forecast model defined in the **Earthquake Rupture** tab.
A file ``RupFile.geojson`` is created in the "Output" folder, containing the basic information of the rupture scenarios
generated by the earthquake rupture forecast model. Users can
inspect the ``SimCenterSiteModel.csv`` and ``RupFile.geojson`` files to check the results of the earthquake
rupture forecast. When the forecast completes, the ruptures are listed in the **Scenario Selection** tab and the **Scenario Selection** tab and the tabs that follow it are enabled.


Scenario Selection
******************
The **Scenario Selection** tab selects the scenario(s) to consider
in the generation of ground motion maps. The tab is enabled once the rupture scenarios have been forecast. The available options are:

Scenario-specific
+++++++++++++++++
This option selects a single earthquake scenario from the results of the earthquake
rupture forecast to generate corresponding ground motion maps to be used in regional seismic
analysis. Note that many ground motion maps can be generated from a single scenario
because of the uncertainties associated with the ground motion prediction equations.
Users need to identify the source ID and the rupture ID of the scenario they would like to
analyze and enter them in the Scenario-specific pane. To identify the source
and rupture IDs, users can view the ruptures in the table in the Scenario-specific pane, as shown in
:numref:`fig-R2DEQSRupVizTableView`, or view the earthquake rupture scenarios created by the ERF by
right-clicking the **Earthquake Ruptures -- RupFile** layer in the map
of the **Earthquake Rupture** tab and opening the attribute table, as shown in :numref:`fig-R2DEQSRupVizAttributeTable`.
Clicking on a row in the rupture table fills in the source ID and rupture ID.
The **Run Hazard Simulation** button is enabled only once both a source ID and a rupture ID are entered.

.. _fig-R2DEQSRupVizTableView:

.. figure:: figures/R2DEQSRupVizTableView.png
  :align: center
  :figclass: align-center

  Rupture table in the Scenario-specific pane.

.. _fig-R2DEQSRupVizAttributeTable:

.. figure:: figures/R2DEQSRupVizAttributeTable.png
  :align: center
  :figclass: align-center

  Rupture visualization using QGIS attribute table.

Conventional Monte Carlo
++++++++++++++++++++++++
This option selects a series of earthquake scenarios from the results of the earthquake
rupture forecast to generate a series of ground motion maps to be used in regional seismic
risk analysis. Similar to the scenario-specific option, users can view the
earthquake rupture scenarios in the table of the Conventional Monte Carlo pane or by
right-clicking the **Earthquake Ruptures -- RupFile** layer in the map
of the **Earthquake Rupture** tab and opening the attribute table, as shown in :numref:`fig-R2DEQSRupVizAttributeTable`.
Users need to specify a range of the scenarios they would like to
analyze by selecting them in the rupture table of the Conventional Monte Carlo pane
or entering them in the Conventional Monte Carlo selection line edit. To select
in the rupture table, when one row is selected in the usual way, the current selection
is cleared and the new row is selected. If the Ctrl key is pressed
when clicking on a row, the clicked row is toggled and all other rows are left untouched.
If the Shift key is pressed while clicking on a row, all rows between the
current row and the clicked row are selected or unselected, depending on the state
of the clicked row. Multiple rows can be selected by dragging the mouse over them.
The range entered is the index of the ruptures in the rupture table.
Note that if the attribute table in :numref:`fig-R2DEQSRupVizAttributeTable`
is used to inspect the rupture index, R2D uses the initial index of the attribute table,
which is sorted by descending MeanAnnualRate. The selection will not
synchronize if the attribute table is reordered or edited (e.g., by sorting the
attribute table based on source-site distance).

.. _fig-R2DEQSMonteCarloPane:

.. figure:: figures/R2DEQSMonteCarloPane.png
  :align: center
  :figclass: align-center

  Conventional Monte Carlo pane.

Hazard Consistent Downsampling
+++++++++++++++++++++++++++++++
Because the number of earthquake scenarios is usually very large in the conventional
Monte Carlo method, there are algorithms to select a subset of all relevant earthquake
scenarios with a scaled occurrence rate to achieve a similar hazard level as the full set of
earthquake scenarios. The **Hazard Consistent Downsampling** pane, shown in :numref:`fig-R2DEQSHazardConsistentPane`, requires:

- **Downsampling Algorithm:** The algorithm used to select the subset, either Manzour & Davidson (2016) [Manzour2016]_ or Wang et al. (2023).
- **Hazard Curve Input:** The hazard curve(s) presenting the true hazard level that the downsampled earthquake scenarios aim to match. Users can select from **Inferred** hazard curves from the full set of earthquake ruptures forecast by the ERF model, **National Seismic Hazard Map** [Peterson2020]_ hazard curves, or **User-defined** hazard curves. An example of the format of user-defined hazard curves is shown in :numref:`fig-UserSpecifiedHazardCurve`.
- **Intensity measure:** The intensity measure (PGA or SA) used to calculate the hazard level. The intensity measure defined here has to be included in the intensity measures selected in the :ref:`Ground Motion Models <lbl-GroundMotionModels>` tab.
- **Hazard curve Sa period:** Period of the response acceleration Sa if the intensity measure type is SA.
- **Earthquake scenario sample size:** The earthquake scenario sample size limit in the downsampled earthquake scenario subset.
- **Ground motion map sample size:** The ground motion map sample size limit in the downsampled earthquake suite.
- **Return periods (yr):** A list of return periods in years, separated by ",", used in minimizing the difference between recovered and reference hazard curves.
- **Set LASSO Tuning Parameter:** Shown for Wang et al. (2023) only. When checked, the LASSO tuning parameter values, separated by ",", are used in the LASSO regression; otherwise they are determined by the algorithm.

Users are encouraged to read the original papers to better understand how to select the parameters used in the algorithms.

.. TODO: add the full reference for Wang et al. (2023).

.. _fig-R2DEQSHazardConsistentPane:

.. figure:: figures/R2DEQSHazardConsistentPane.png
  :align: center
  :figclass: align-center

  Hazard Consistent Downsampling pane.

.. literalinclude:: figures/UserSpecifiedHazardCurve.json
   :language: json
   :linenos:
   :caption: An example of user-defined hazard curves.
   :name: fig-UserSpecifiedHazardCurve

.. note:: The intensity measure selected in the **Hazard Consistent Downsampling**
   must be included in the intensity measures selected in the **Ground Motion Models** tab.
   This is because the Hazard Consistent Downsampling makes use of one of the computed intensity
   measures to compute the hazard level at each site.


.. [Manzour2016]
   Manzour, H., Davidson, R. A., Horspool, N., & Nozick, L. K. (2016). Seismic hazard and loss analysis for spatially distributed infrastructure in Christchurch, New Zealand. Earthquake Spectra, 32(2), 697-712.

.. [Peterson2020]
   Petersen, M. D., Shumway, A. M., Powers, P. M., Mueller, C. S., Moschetti, M. P., Frankel, A. D., ... & Zeng, Y. (2020). The 2018 update of the US National Seismic Hazard Model: Overview of model and implications. Earthquake Spectra, 36(1), 5-41.

.. _lbl-GroundMotionModels:

Ground Motion Models
********************

Intensity Measures and Period Points
++++++++++++++++++++++++++++++++++++

The **Intensity Measure** pane, shown in :numref:`fig-R2DEQSSIMPane`, requires the following inputs:

- **Intensity Measure Type:** One or more of the intensity measures, selected with the check boxes:

  - **PGA (g):** Peak ground acceleration.
  - **SA (g):** Spectral acceleration.
  - **PGV (cm/s):** Peak ground velocity.
  - **DS575H (s):** Significant duration, the time between 5% and 75% of the Arias intensity.
  - **DS595H (s):** Significant duration, the time between 5% and 95% of the Arias intensity.

- **Period Points:** List of periods, in seconds, at which SA is computed. Shown only when SA is selected.

The units of PGA and SA estimated in R2D are the gravitational constant (g), the unit of PGV is centimeter per second (cm/s), and the unit of the durations is second (s).
When more than one intensity measure is selected, a ground motion prediction equation and spatial correlation models are selected for each of them.

.. _fig-R2DEQSSIMPane:

.. figure:: figures/R2DEQSSIMPane.png
  :align: center
  :figclass: align-center

  Intensity measures and period points.

Ground Motion Prediction Equations
++++++++++++++++++++++++++++++++++

Ground motion prediction equations estimate the intensity of ground shaking that may occur at a site. The **Ground Motion Prediction Equation** pane, shown in :numref:`fig-R2DEQSSGMPEPane`, has a combo box for each selected intensity measure. For PGA, SA and PGV the following ground motion prediction equations are available:

- Abrahamson, Silva & Kamai (2014) [AbrahamsonSilvaKamai2014]_
- Boore, Stewart, Seyhan & Atkinson (2014) [BooreEtal2014]_
- Campbell & Bozorgnia (2014) [CampbellBozorgnia2014]_
- Chiou & Youngs (2014) [ChiouYoungs2014]_

and for the durations DS575H and DS595H:

- Bommer, Stafford & Alarcon (2009) [BommerEtal2009]_
- Afshari & Stewart (2016) [AfshariStewart2016]_

.. _fig-R2DEQSSGMPEPane:

.. figure:: figures/R2DEQSSGMPEPane.png
  :align: center
  :figclass: align-center

  Ground motion prediction equations.


Spatial Correlation Models
++++++++++++++++++++++++++

The spatial correlation models, shown in :numref:`fig-R2DEQSSCorrPane`, are selected for each selected intensity measure. Spatial correlation ensures that ground motions at different locations will share similar characteristics. The available Inter-event Spatial Correlation Model is:

- Baker & Bradley (2017) [BakerBradley17]_

and the available Intra-event Spatial Correlation Models are, for PGA and SA:

- Markhvida et al. (2017) [Markhvida17]_
- Jayaram & Baker (2009) [Jayaram09]_
- Loth & Baker (2013) [Loth13]_
- Du & Ning (2021) [DuNing2021]_

and for PGV, DS575H and DS595H:

- Du & Ning (2021) [DuNing2021]_

When more than one intensity measure is selected and different intra-event spatial correlation models are selected for them, the cross correlation of the intra-event residuals between the intensity measures can not be captured. When the hazard simulation is run a warning is shown asking whether to continue.

Special thanks to Dr. Anne Hulsey for sharing the python package `seaturtles <https://github.com/annehulsey/seaturtles>`_, especially for the method of computing the regional ground motion intensity using the Markhvida et al. (2017) correlation model.


.. _fig-R2DEQSSCorrPane:

.. figure:: figures/R2DEQSSCorrPane.png
  :align: center
  :figclass: align-center

  Spatial correlation models.


.. [AbrahamsonSilvaKamai2014]
   Abrahamson, N. A., Silva, W. J., & Kamai, R. (2014). Summary of the ASK14 ground motion relation for active crustal regions. Earthquake Spectra, 30(3), 1025-1055.
.. [BooreEtal2014]
   Boore, D. M., Stewart, J. P., Seyhan, E., & Atkinson, G. M. (2014). NGA-West2 equations for predicting PGA, PGV, and 5% damped PSA for shallow crustal earthquakes. Earthquake Spectra, 30(3), 1057-1085.
.. [CampbellBozorgnia2014]
   Campbell, K. W., & Bozorgnia, Y. (2014). NGA-West2 ground motion model for the average horizontal components of PGA, PGV, and 5% damped linear acceleration response spectra. Earthquake Spectra, 30(3), 1087-1115.
.. [ChiouYoungs2014]
   Chiou, B. S. J., & Youngs, R. R. (2014). Update of the Chiou and Youngs NGA model for the average horizontal component of peak ground motion and response spectra. Earthquake Spectra, 30(3), 1117-1153.
.. [BommerEtal2009]
   Bommer, J. J., Stafford, P. J., & Alarcón, J. E. (2009). Empirical equations for the prediction of the significant, bracketed, and uniform duration of earthquake ground motion. Bulletin of the Seismological Society of America, 99(6), 3217-3233.
.. [AfshariStewart2016]
   Afshari, K., & Stewart, J. P. (2016). Physically parameterized prediction equations for significant duration in active crustal regions. Earthquake Spectra, 32(4), 2057-2081.
.. [Jayaram09]
   Jayaram, N., & Baker, J. W. (2009). Correlation model for spatially distributed ground‐motion intensities. Earthquake Engineering & Structural Dynamics, 38(15), 1687-1708.
.. [Loth13]
   Loth, C., & Baker, J. W. (2013). A spatial cross‐correlation model of spectral accelerations at multiple periods. Earthquake Engineering & Structural Dynamics, 42(3), 397-417.
.. [Markhvida17]
   Markhvida, M., Ceferino, L., & Baker, J. W. (2018). Modeling spatially correlated spectral accelerations at multiple periods using principal component analysis and geostatistics. Earthquake Engineering & Structural Dynamics, 47(5), 1107-1123.
.. [BakerBradley17]
   Baker, J. W., & Bradley, B. A. (2017). Intensity measure correlations observed in the NGA-West2 database, and dependence of correlations on rupture and site parameters. Earthquake Spectra, 33(1), 145-156.
.. [DuNing2021]
   Du, W., & Ning, C. L. (2021). Modeling spatial cross-correlation of multiple ground motion intensity measures (SAs, PGA, PGV, Ia, CAV, and significant durations) based on principal component and geostatistical analyses. Earthquake Spectra, 37(1), 486-504.

Ground Failure Models
*********************
The level 1 liquefaction and landslide models developed in PEER's `OpenSRA project <https://peer.berkeley.edu/opensra>`_ are implemented in R2D. Please refer to
Largent et al. (2023) [OpenSRAFrontiers]_ for the details of the models.

Ground failure models are selected in the **Ground Failure Models** tab, shown in :numref:`fig-R2DEQSGroundFailurePanel`. The ground failure sources are selected with the
**Liquefaction** and **Landslide** check boxes. When a check box is checked, a tab for that ground failure source
(e.g., :numref:`fig-R2DEQSLiquefactionPanel` for liquefaction) is displayed.
The ground failure models require geospatial data input. For example, distance to water bodies and
groundwater depth are required for several liquefaction triggering models. These geospatial
data may be large and are not distributed with R2D by default. When any of the ground failure
source check boxes are checked, R2D checks if the geospatial data exists in the R2D package.
If it does not exist, a window like :numref:`fig-R2DEQGroundFailureDownloadWindow` will pop up.
To use the R2D default database, click "Yes" and wait until
the download completes to continue the analysis. If you do not plan to use the R2D
default database, click "Cancel" and provide the data with custom
GIS files or define the geospatial values in the Site File (.csv) loaded in the **Sites** tab.

.. note:: Default data for landslide induced ground deformation:
   The default slope data ("CA_Slope_30m_WGS84_degree") used in landslide is too big (1.9 Gb) and can not be downloaded
   automatically. To use the default data, go to `https://zenodo.org/records/13357384 <https://zenodo.org/records/13357384>`_ in
   your browser and download the latest version of the "groundFailure.zip" file.
   After the download completes, unzip the "groundFailure.zip" file and place the unzipped folder in R2D's default database folder.

   - For Apple Mac users, the default database folder can be found by right-clicking on R2D in Finder and selecting "Show Package Contents" (see :numref:`fig-R2DEQGroundFailureShowContent`). The default database folder is in "Contents >> MacOS >> Databases". If a "groundFailure" folder exists, move the "CA_Slope_30m_WGS84_degree" folder in the downloaded "groundFailure.zip" to the existing "groundFailure" folder.

   .. _fig-R2DEQGroundFailureShowContent:

   .. figure:: figures/R2DEQGroundFailureShowContent.png
     :align: center
     :scale: 75%
     :figclass: align-center

     Databases location on Apple Mac.

   - For Windows users, the default database folder can be found in "R2D_Windows_Download >> Databases". If a "groundFailure" folder exists, move the "CA_Slope_30m_WGS84_degree" folder in the downloaded "groundFailure.zip" to the existing "groundFailure" folder.

Currently, the permanent ground
deformation (PGD) induced by liquefaction and landslide can be estimated. The PGD induced by earthquake fault displacement will be added in future releases.
The estimated horizontal ground deformation (PGD_h) and vertical ground deformation (PGD_v) are in the units of meter (m).

.. [OpenSRAFrontiers]
   Largent, M., Bray, J., Watson-Lamprey, J., & Abrahamson, N. (2023). Developing software to assess the seismic risk of natural gas infrastructure: OpenSRA. Frontiers in Built Environment, 9, 1176919.

.. _fig-R2DEQSGroundFailurePanel:

.. figure:: figures/R2DEQSGroundFailurePanel.png
  :align: center
  :figclass: align-center

  Ground Failure Models tab.

.. _fig-R2DEQGroundFailureDownloadWindow:

.. figure:: figures/R2DEQGroundFailureDownloadWindow.png
  :scale: 100%
  :align: center
  :figclass: align-center

  Ground failure data download dialog.

Liquefaction-induced Ground Failure
+++++++++++++++++++++++++++++++++++
**Liquefaction Triggering Models** |br|
To estimate liquefaction-induced PGD_h and PGD_v, a triggering model, a lateral spreading model, and a settlement model need to be selected.
The triggering, lateral spreading, and settlement models suitable for regional-scale liquefaction are summarized and
implemented in the `OpenSRA project <https://peer.berkeley.edu/opensra>`_. The OpenSRA Project is a multi-year study to develop open-source seismic risk assessment tools for natural gas infrastructure.
The theories of the ground failure models are described in detail in the `OpenSRA report <https://peer.berkeley.edu/sites/default/files/cec_opensra_task-b_liquefaction-landslide_final_clean_web.pdf>`_.

The liquefaction triggering model estimates the liquefaction susceptibility (liq_susc) and liquefaction probability (liq_prob)
at the sites defined in the **Sites** tab. The following liquefaction triggering models are available:

- Zhu et al. (2017) [Zhu2017]_
- Zhu et al. (2017) susceptibility and Hazus (2020) probability ([Zhu2017]_, [Hazus2020]_)
- Geologic Map and Hazus (2020) [Hazus2020]_

The [Zhu2017]_ triggering model uses geospatial proxies (e.g., distance to water body, groundwater depth) to estimate
liquefaction susceptibility and liquefaction probability. The Geologic Map and Hazus (2020) model uses geologic unit information to define liquefaction susceptibility, and the liquefaction probability
is then calculated based on the liquefaction susceptibility and ground shaking intensities as suggested in section 4.2.2.1.2 of [Hazus2020]_.
The Zhu et al. (2017) susceptibility and Hazus (2020) probability method uses the liquefaction susceptibility
derived from geospatial proxies as suggested in [Zhu2017]_ and then uses the equations in [Hazus2020]_ to evaluate liquefaction probability.

To use the liquefaction triggering models, GIS raster or vector files are required as inputs.
R2D provides several default files that can be used as baselines to estimate liquefaction triggering
in California. The GIS files are produced and published by the `OpenSRA project <https://peer.berkeley.edu/opensra>`_.
They are on state-wide scales and may introduce uncertainties due to limited resolutions.
Users can provide other raster files, or define the proxy values in the Site File (.csv) if
preferred.

The output of the triggering model is the liquefaction susceptibility (liq_susc) and liquefaction
probability (liq_prob). The liq_susc is defined in section 4.2.2.1.1 of [Hazus2020]_ and is
encoded with integer numbers, with 0 standing for "None" and 5 standing for "Very High". liq_susc and liq_prob
will only be saved in the final output if the check boxes at the bottom of the triggering model selection are checked.

.. note:: Possible Errors:
   Besides the geospatial proxies and geologic information, the triggering models also
   require peak ground acceleration (PGA), peak ground velocity (PGV), and earthquake magnitude. As a result,
   PGA and PGV need to be selected in the **Ground Motion Models** tab. Otherwise, the backend Python script will
   return an error and a message of "At least one of 'PGA' and 'PGV' is missing in the selected intensity measures."
   will be printed.

**Lateral Spreading and Settlement Models** |br|
The liquefaction lateral spreading and settlement model available in R2D is:

- Hazus (2020) [Hazus2020]_

Either can also be set to "None" to skip it. The details of the models are described in 4.2.2.1.3.1 of [Hazus2020]_ and the `OpenSRA report <https://peer.berkeley.edu/sites/default/files/cec_opensra_task-b_liquefaction-landslide_final_clean_web.pdf>`_.

The units of the lateral spreading ground deformation (liq_PGD_h) and settlement ground deformation (liq_PGD_v) estimated with R2D are meter (m).
liq_PGD_h and liq_PGD_v will be saved in the final output if the check boxes below the lateral spreading and settlement selection combo boxes are checked.

The output will also contain fields of "PGD_h" and "PGD_v". If only liquefaction models are evaluated, they are equal to "liq_PGD_h" and "liq_PGD_v". If both liquefaction and landslide models are evaluated, the "PGD_h" value will be the sum of ground deformation induced by liquefaction and landslide.

.. [Zhu2017]
   Zhu, J., Baise, L. G., & Thompson, E. M. (2017). An updated geospatial liquefaction model for global application. Bulletin of the Seismological Society of America, 107(3), 1365-1385.
.. [Hazus2020]
   FEMA (2020). Hazus Earthquake Model Technical Manual.


.. _fig-R2DEQSLiquefactionPanel:

.. figure:: figures/R2DEQSLiquefactionPanel.png
  :align: center
  :figclass: align-center

  Liquefaction tab.

Landslide-induced Ground Failure
++++++++++++++++++++++++++++++++
**Landslide Ground Displacement Model** |br|
The model developed by Bray and Macedo (2019) [BrayMacedo2019]_ is implemented in R2D, shown in :numref:`fig-R2DEQLandslidePanel`. This model estimates landslide-induced ground displacement using five model-specific input variables, along with the earthquake magnitude and peak ground acceleration defined/estimated in the **Earthquake Rupture** and **Ground Motion Models** tabs.

The five model-specific variables for the Bray and Macedo (2019) model need to be defined at each site. The five input variables and their corresponding input methods in R2D are:

- Slope (degree):

  - Define with raster (nearest pixel): Use the slope value defined at the nearest pixel to each site in a raster file (e.g., a .tif file).
  - Defined ("slope") in Site File (.csv): A column named "slope" is defined in the Site File (.csv) in the **Sites** tab.

- Slope Thickness:

  - Use constant value (m): Assume a constant slope thickness at all sites. Seismically induced disrupted soil slides are typically shallow, usually 1 – 3 m thick ([GrantEtal2016]_). A value of 2 m is used as the default in R2D.
  - Define with raster (nearest pixel): Use the slope thickness value defined at the nearest pixel to each site in a raster file (e.g., a .tif file).
  - Defined ("slopeThickness") in Site File (.csv): A column named "slopeThickness" is defined in the Site File (.csv) in the **Sites** tab.

- Soil Unit Weight (kN/m^3):

  - Use constant value (kN/m^3): Assume a constant soil unit weight at all sites. A unit weight of 17 kN/m³ is used as the default value in OpenSRA [OpenSRAFrontiers]_. The same default value is used in R2D.
  - Define with raster (nearest pixel): Use the soil unit weight defined at the nearest pixel to each site in a raster file (e.g., a .tif file).
  - Defined ("gammaSoil") in Site File (.csv): A column named "gammaSoil" is defined in the Site File (.csv) in the **Sites** tab.

- Soil Cohesion (kPa):

  - Infer from Geologic Map (Bain et al. 2022): Infer soil cohesion from a geologic map according to Table B.15 in Bain et al. 2022 [BainEtal2022]_. If this option is selected, a field to input the Geologic Map File will appear at the bottom of this tab. The default California state-wide geologic map in R2D is the map developed by Wills et al. (2015) [willsetal2015]_.
  - Use constant value (kPa): Assume a constant soil cohesion value at all sites.
  - Defined ("cohesionSoil") in Site File (.csv): A column named "cohesionSoil" is defined in the Site File (.csv) in the **Sites** tab.

- Soil Friction Angle (degree):

  - Infer from Geologic Map (Bain et al. 2022): Infer the soil friction angle from a geologic map according to Table B.15 in Bain et al. 2022 [BainEtal2022]_. If this option is selected, a field to input the Geologic Map File will appear at the bottom of this tab. The default California state-wide geologic map in R2D is the map developed by Wills et al. (2015) [willsetal2015]_.
  - Use constant value (degree): Assume a constant soil friction angle value at all sites.
  - Defined ("phiSoil") in Site File (.csv): A column named "phiSoil" is defined in the Site File (.csv) in the **Sites** tab.

The unit of the landslide ground deformation (lsd_PGD_h) estimated with R2D is meter (m).
lsd_PGD_h will be saved in the final output if its check box in the **Save Output** box is checked.

The output will also contain a field of "PGD_h". If only the landslide model is evaluated, it is equal to "lsd_PGD_h". If both liquefaction and landslide models are evaluated, the "PGD_h" value will be the sum of ground deformation induced by liquefaction and landslide.

.. _fig-R2DEQLandslidePanel:

.. figure:: figures/R2DEQLandslide.png
  :align: center
  :figclass: align-center

  Landslide tab.

.. [BrayMacedo2019]
   Bray, J. D., & Macedo, J. (2019). Procedure for estimating shear-induced seismic slope displacement for shallow crustal earthquakes. Journal of Geotechnical and Geoenvironmental engineering, 145(12), 04019106.
.. [GrantEtal2016]
   Grant, A., Wartman, J., & Abou-Jaoude, G. (2016). Multimodal method for coseismic landslide hazard assessment. Engineering Geology, 212, 146-160.
.. [BainEtal2022]
   Bain, Chris; Hutabarat, Daniel; Bray, Jonathan D.; Abrahamson, Norman; O’Rourke, Thomas D.;  Lindvall, Scott. 2022. Performance-Based Earthquake Engineering Assessment Tool for Natural Gas Storage and Pipeline Systems, Task B - Enhanced Liquefaction and Ground Deformation Report. California Energy Commission. July 2022.

Record Selection and Run
************************

Ground Motion Record Selection
++++++++++++++++++++++++++++++

The **Record Selection** box of the **Record Selection and Run** tab is shown in :numref:`fig-R2DEQSSGMDBPane`. Ground motion records are selected from a ground motion database, chosen in the **Database** combo box. Currently, only the *PEER NGA West 2* database is available. Alternatively, *None* can be selected to skip ground motion selection altogether. In that case, only the intensity measures will be saved at each location. The other inputs are:

- **Number of ground motions per site:** The number of intensity measure samples, and of ground motion records if a database is selected, at each site.
- **Minimum Scaling Factor** and **Maximum Scaling Factor:** The minimum and maximum scaling factors that the ground motion records can be scaled by during the ground motion selection process. Shown only when a database is selected.

.. _fig-R2DEQSSGMDBPane:

.. figure:: figures/R2DEQSSGMDBPane.png
  :align: center
  :figclass: align-center

  Record Selection and Run tab.

.. _lbl-EQToolWorkDir:

Work Directory
++++++++++++++

The **Work Directory** box, at the bottom of :numref:`fig-R2DEQSSGMDBPane`, is the directory the rupture forecast and hazard simulation are run in. The inputs to the backend applications are written to its "Input" folder and the results to its "Output" folder. By default it is the "HazardSimulation/GroundMotions" folder in the local work directory specified in R2D preferences,
as shown in :numref:`figUI-preferences`. It can be changed by entering a path and pressing Enter, or by pressing **Browse**; the directory is created if it does not exist.

- The "Input" and "Output" folders of the work directory are emptied each time the rupture scenarios are forecast. Other files and folders in the work directory are not changed.
- If the work directory is changed after the rupture scenarios have been forecast, the current "Input" and "Output" folders are copied to the new work directory, so the rupture scenarios do not need to be forecast again.
- The work directory can not be changed while a hazard simulation is running.
- The work directory is saved and loaded with the tool's ``.json`` file. A file without a work directory leaves the current work directory unchanged.

.. _lbl-EQToolRunHazard:

Run Hazard Simulation Button
++++++++++++++++++++++++++++

The **Run Hazard Simulation** button, in the row of buttons at the bottom of the tool, starts the hazard simulation. It is enabled once the rupture scenarios have been forecast and, for the **Scenario-specific** selection method, a source and a rupture have been selected.
The hazard simulation is run via a Python script. When the **Run Hazard Simulation** button is pressed,
text output from the script will appear in the **Program Output** console at the
bottom of the application. When the hazard simulation completes, a dialog, shown in :numref:`fig-R2DEQSRunCompleteDialog`, reports whether it succeeded and, if so, the location of the event file. If it failed, see the **Program Output** for details.

.. _fig-R2DEQSRunCompleteDialog:

.. figure:: figures/R2DEQSRunCompleteDialog.png
  :align: center
  :figclass: align-center

  Hazard simulation complete dialog.

The results of the simulation are in the "Output" folder of the work directory.
If no ground motion record database is selected, the intensity measure outputs are stored in
the "IMs" folder in the "Output" folder. The output is a ``.csv`` file
called ``EventGrid.csv`` containing the site locations and the names of the ``.csv`` files containing
the intensity measure samples at each site. The number of intensity measure samples
at each site is equal to the number of ground motions per site specified in the
**Record Selection** box, as shown in :numref:`fig-R2DEQSSGMDBPane`.
The output of PGA and SA is in the unit of gravitational acceleration (g).

If ground motion record selection is performed, the selected records are downloaded from the database and saved in
``JSON`` format in the "Output" folder. The output includes an ``EventGrid.csv``
file, which contains site locations and the names of the ``.csv`` files containing the selected
ground motion records at each site. Each site is assigned a ``.csv`` file containing
a list of the selected ground motions at the site and their scaling factors.
The ``EventGrid.csv`` is also post-processed, and a new layer containing the
ground motions is added to the map. The grid points are represented
with a cross symbol. Clicking on a grid point will produce a popup with information
about the ground motions at that point.

Video Resources
+++++++++++++++

  .. raw:: html

      <div style="text-align: center;">
         <iframe src="https://www.youtube.com/embed/ARaiTIDkwpI" width="715" height="441" frameborder="5" allowfullscreen="allowfullscreen"></iframe>
      </div>
