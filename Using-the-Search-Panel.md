This panel allows you to perform different kind of searches:

# Search for Stars

[[/panelimages/searchstars.png|Star Finder]]

* Look up a set of stars within X light years from that star using EDSM
* Look up systems of the same name (using a lazy match) from EDDiscovery System DB (if downloaded)
* Look up systems of the same name (using a lazy match) from your visited star list

Enter either a star name, or an X/Y/Z position to select the search point.

The cube selector allows you to determine if the distance is indicated a spherical distance, or is a 1/2 length of a cube of space.

Right clicking allows you go to the system on EDSM, go to it on the 3dMap, or view data on entry as a scan display.

# Search For Materials And Commodities

[[/panelimages/searchmats.png|Material Finder]]

You can search your history for places where you found a material/commodity. You can AND or OR up to two items

Right clicking allows you go to the system on EDSM, go to it on the 3dMap, view data on entry as a scan display, or jump the history panel to that entry.

# Search Scans

[[/panelimages/searchscans.png|Scan Finder]]

You can search your history for places where a scan has a certain property.

The drop down selector next to Find gives you a prepared set of conditions to check from. Or you build the expression by adding new items using the + key, and setting the condition using the logical drop down box (And).

Here we are searching for bodies with radius < 300,000 m, and which is also a planet (or moon).  Its found one tiny body in my history.

Hover over the nRadius to get a tooltip telling you the property type.

The method is to pick your parameter from the drop down list in the condition. You then choose the operation to perform (Equals, Less, greater than etc, and if its a string/numeric comparison) and then enter the value your comparing again.  The tooltip can give you hints on the unit values of the parameter.

Once you hit find, EDD will search your scan history and present results in  the grid below.

Right clicking allows you go to the system on EDSM, go to it on the 3dMap, or view data on entry as a scan display.

Each Scan has many variables you can filter on:

Name | Value
---- | -----
EventClass_IsStar | Boolean value, 1 = true, 0 = false
EventClass_IsBeltCluster | Boolean value, 1 = true, 0 = false
EventClass_IsPlanet | Boolean value, 1 = true, 0 = false
EventClass_BodyDesignation | String value
EventClass_BodyDesignationOrName | String value
EventClass_ScanType | String value : Scan type, Basic, Detailed, NavBeacon, NavBeaconDetail, AutoScan, may be empty for very old scans
EventClass_BodyName | String value
EventClass_BodyID | Integer value : Internal Frontier ID, is empty for older scans
EventClass_RingsOuterm | Floating point value : Distance of final outer ring from planet, Meters, null if no rings (15.1)
EventClass_RingsInnerm | Floating point value : Distance of inner ring from planet, Meters, null if no rings (15.1)
EventClass_StarSystem | String value
EventClass_SystemAddress | Integer value : Internal Frontier ID, is empty for older scans
EventClass_DistanceFromArrivalLS | Floating point value
EventClass_DistanceFromArrivalm | Floating point value : In meters
EventClass_DistanceFromArrivalText | String value
EventClass_nRotationPeriod | Floating point value : Seconds
EventClass_nRotationPeriodDays | Floating point value
EventClass_nSurfaceTemperature | Floating point value : K
EventClass_nRadius | Floating point value : Meters
EventClass_nRadiusSols | Floating point value
EventClass_nRadiusEarths | Floating point value
EventClass_HasRings | Boolean value, 1 = true, 0 = false
EventClass_Rings | String value : Rings[1 to N] _Name, _RingClass, _MassMT, _InnerRad (m), _OuterRad. Also RingCount
EventClass_Parents | String value : Parents[1 to N] _Type (Null=Barycentre, Star, Planet), _BodyID. Also ParentsCount. First is nearest body
EventClass_IsOrbitingBaryCentre | Boolean value, 1 = true, 0 = false
EventClass_IsOrbitingPlanet | Boolean value, 1 = true, 0 = false
EventClass_IsOrbitingStar | Boolean value, 1 = true, 0 = false
EventClass_WasDiscovered | Boolean value, 1 = true, 0 = false
EventClass_IsNotPreviouslyDiscovered | Boolean value, 1 = true, 0 = false
EventClass_IsPreviouslyDiscovered | Boolean value, 1 = true, 0 = false
EventClass_WasMapped | Boolean value, 1 = true, 0 = false
EventClass_IsNotPreviouslyMapped | Boolean value, 1 = true, 0 = false
EventClass_IsPreviouslyMapped | Boolean value, 1 = true, 0 = false
EventClass_StarType | String value : Short Name (K,O etc)
EventClass_StarTypeID | Enumeration:Unknown, O, B, A, F, G, K, M, L, T, Y, AeBe, TTS, W, WN, WNC, WC, WO, CS, C, CN, CJ, CHd, MS, S, D, DA, DAB, DAO, DAZ, DAV, DB, DBZ, DBV, DO, DOV, DQ, DC, DCV, DX, N, H, X, A_BlueWhiteSuperGiant, F_WhiteSuperGiant, M_RedSuperGiant, M_RedGiant, K_OrangeGiant, RoguePlanet, Nebula, StellarRemnantNebula, SuperMassiveBlackHole, B_BlueWhiteSuperGiant, G_WhiteSuperGiant : Summary OBAFGAKM,LTY,AeBe,N Neutron,H Black Hole,Proto (TTS,AeBe), Wolf (W,WN,WNC,WC,WO), Carbon (CS,C,CN,CJ,CHD), White Dwarfs (D,DA,DAB,DAO,DAZ,DAV,DB,DBZ,DBV,DO,DOV,DQ,DC,DCV,DX), others
EventClass_StarTypeText | String value : Long Name (Orange Main Sequence..) localised
EventClass_nStellarMass | Floating point value : Ratio of Sol
EventClass_nAbsoluteMagnitude | Floating point value
EventClass_Luminosity | String value : Yerkes Spectral Classification
EventClass_StarSubclass | Integer value
EventClass_StarClassification | String value : StarType (long) Subclass Luminosity (K3Vab)
EventClass_StarClassificationAbv | String value : StarType (Abreviated) Subclass Luminosity (K3Vab)
EventClass_nAge | Floating point value : Million Years
EventClass_DistanceAccountingForBarycentre | Floating point value
EventClass_nSemiMajorAxis | Floating point value : Meters
EventClass_nSemiMajorAxisAU | Floating point value
EventClass_SemiMajorAxisLSKM | String value
EventClass_nEccentricity | Floating point value
EventClass_nOrbitalInclination | Floating point value : Radians
EventClass_nPeriapsis | Floating point value : Radians
EventClass_nOrbitalPeriod | Floating point value : Seconds
EventClass_nOrbitalPeriodDays | Floating point value
EventClass_nAxialTilt | Floating point value : Radians
EventClass_nAxialTiltDeg | Floating point value
EventClass_nTidalLock | Boolean value, 1 = true, 0 = false
EventClass_PlanetClass | String value : Long text name from journal
EventClass_PlanetTypeID | Enumeration:Unknown_Body_Type, Metal_rich_body, High_metal_content_body, Rocky_body, Icy_body, Rocky_ice_body, Earthlike_body, Water_world, Ammonia_world, Water_giant, Water_giant_with_life, Gas_giant_with_water_based_life, Gas_giant_with_ammonia_based_life, Sudarsky_class_I_gas_giant, Sudarsky_class_II_gas_giant, Sudarsky_class_III_gas_giant, Sudarsky_class_IV_gas_giant, Sudarsky_class_V_gas_giant, Helium_rich_gas_giant, Helium_gas_giant
EventClass_PlanetTypeText | String value : Localised Name
EventClass_AmmoniaWorld | Boolean value, 1 = true, 0 = false
EventClass_Earthlike | Boolean value, 1 = true, 0 = false
EventClass_WaterWorld | Boolean value, 1 = true, 0 = false
EventClass_SudarskyGasGiant | Boolean value, 1 = true, 0 = false
EventClass_GasGiant | Boolean value, 1 = true, 0 = false
EventClass_WaterGiant | Boolean value, 1 = true, 0 = false
EventClass_HeliumGasGiant | Boolean value, 1 = true, 0 = false
EventClass_TerraformState | String value : Empty, Terraformable, Terraformed, Terraforming
EventClass_Terraformable | Boolean value, 1 = true, 0 = false
EventClass_Atmosphere | String value
EventClass_AtmosphereID | Enumeration:Unknown, No_atmosphere, Suitable_for_water_based_life, Ammonia_and_oxygen, Ammonia, Water, Carbon_dioxide, Methane, Helium, Argon, Neon, Sulphur_dioxide, Nitrogen, Silicate_vapour, Metallic_vapour, Oxygen
EventClass_AtmosphereProperty | Enumeration:None, Rich, Thick, Thin, Hot
EventClass_HasAtmosphericComposition | Boolean value, 1 = true, 0 = false
EventClass_AtmosphereComposition | Dictionary Class (String,Double) : Not Searchable
EventClass_PlanetComposition | Dictionary Class (String,Double) : Not Searchable
EventClass_HasPlanetaryComposition | Boolean value, 1 = true, 0 = false
EventClass_Volcanism | String value
EventClass_VolcanismID | Enumeration:Unknown, None, Water_Magma, Sulphur_Dioxide_Magma, Ammonia_Magma, Methane_Magma, Nitrogen_Magma, Silicate_Magma, Metallic_Magma, Water_Geysers, Carbon_Dioxide_Geysers, Ammonia_Geysers, Methane_Geysers, Nitrogen_Geysers, Helium_Geysers, Silicate_Vapour_Geysers, Rocky_Magma
EventClass_HasMeaningfulVolcanism | Boolean value, 1 = true, 0 = false
EventClass_VolcanismProperty | Enumeration:None, Minor, Major
EventClass_nSurfaceGravity | Floating point value : m/s
EventClass_nSurfaceGravityG | Floating point value
EventClass_nSurfacePressure | Floating point value : Pascals
EventClass_nSurfacePressureEarth | Floating point value
EventClass_nLandable | Boolean value, 1 = true, 0 = false
EventClass_IsLandable | Boolean value, 1 = true, 0 = false
EventClass_nMassEM | Floating point value : Earths
EventClass_nMassMM | Floating point value : Moons
EventClass_HasMaterials | Boolean value, 1 = true, 0 = false
EventClass_Materials | Dictionary Class (String,Double) : Not Searchable
EventClass_MaterialList | String value : List of materials, comma separated
EventClass_ReserveLevel | Enumeration:None, Depleted, Low, Common, Major, Pristine
EventClass_IsEDSMBody | Boolean value, 1 = true, 0 = false : Body loaded from ESDM
EventClass_EDSMDiscoveryCommander | String value : EDSM first commander
EventClass_EDSMDiscoveryUTC | Date Time Value, US format : EDSM first reported time UTC
EventClass_Mapped | Boolean value, 1 = true, 0 = false
EventClass_EfficientMapped | Boolean value, 1 = true, 0 = false
EventClass_EstimatedValue | Integer value
EventClass_EventFilterName | String value : Scan Auto, Scan Basic, Scan Nav, Scan

From 15.1:

Constants are defined:

Name | Value
---- | -----
oneSolRadius_m | 695700000
oneSOLRadius_m | 695700000
oneEarthRadius_m | 6371000
oneAtmosphere_Pa | 101325
oneGee_m_s2 | 9.80665
oneSOL_KG | 1.989E+30
oneEarth_KG | 5.972E+24
oneMoon_KG | 7.34767309E+22
EarthMoonMassRatio | 81.2774320094309
oneLS_m | 299792458
oneAU_m | 149597870700
oneAU_LS | 499.004783836156
oneDay_s | 86400

You can use full expressions on either side of the equation, such as nRadius*5

You can refer to the properties of its parent body by: Parent.<attribute>, such as Parent.IsStar.

You can use inbuilt functions:

Abs, Acos , Asin, Atan, Ceiling, Cos, Cosh ,Exp,Floor, Log, Log10 , Sin, Sinh, Sqrt, Tan , Tanh , Truncate, Max, Min, Pow, Round, Sign, Fp, Eval


