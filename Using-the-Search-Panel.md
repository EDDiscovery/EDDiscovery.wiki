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

Here we are searching for bodies with radius < 300,000 m, and which is also a planet (or moon).  Its found one tiny body in my history.

The drop down selector next to Find gives you a prepared set of conditions to check from. Or you build the expression by adding new items using the + key, and setting the condition using the logical drop down box (And).

Hover over the nRadius to get a tooltip telling you the property type.

The method is to pick your parameter from the drop down list in the condition. You then choose the operation to perform (Equals, Less, greater than etc, and if its a string/numeric comparison) and then enter the value your comparing again.  The tooltip can give you hints on the unit values of the parameter.

Once you hit find, EDD will search your scan history and present results in  the grid below.

Right clicking allows you go to the system on EDSM, go to it on the 3dMap, or view data on entry as a scan display.

From 15.1:

You can use full expressions on either side of the equation, such as nRadius*5

You can refer to the properties of its parent body by: Parent.<attribute>, such as Parent.IsStar

You can refer to the properties of a sibling object by: Sibling[number,1..].<attribute>, such as Sibling[1].IsTerraformable

You can refer to the properties of a child object by: Child[number,1..].<attribute>, such as Child[1].IsTerraformable

You can use inbuilt functions: Abs, Acos , Asin, Atan, Ceiling, Cos, Cosh ,Exp,Floor, Log, Log10 , Sin, Sinh, Sqrt, Tan , Tanh , Truncate, Max, Min, Pow, Round, Sign, Fp, Eval

From 15.1, the list of properties is:

Name | Value
---- | -----
StarTypeImageName | String value
PlanetClassImageName | String value
IsStar | Boolean value, 1 = true, 0 = false
IsBeltCluster | Boolean value, 1 = true, 0 = false
IsPlanet | Boolean value, 1 = true, 0 = false
BodyDesignation | String value
BodyDesignationOrName | String value
ScanType | String value : Scan type, Basic, Detailed, NavBeacon, NavBeaconDetail, AutoScan, may be empty for very old scans
BodyName | String value
BodyID | Integer value : Internal Frontier ID, is empty for older scans
StarSystem | String value
SystemAddress | Integer value : Internal Frontier ID, is empty for older scans
DistanceFromArrivalLS | Floating point value
DistanceFromArrivalm | Floating point value : In meters
DistanceFromArrivalText | String value
nRotationPeriod | Floating point value : Seconds, may be negative indicating reverse rotation
nRotationPeriodDays | Floating point value : Days, may be negative indicating reverse rotation
nSurfaceTemperature | Floating point value : K
nRadius | Floating point value : Meters
nRadiusSols | Floating point value
nRadiusEarths | Floating point value
HasRings | Boolean value, 1 = true, 0 = false
RingsInnerm | Floating point value : Distance of inner ring from planet, Meters, null if no rings
RingsOuterm | Floating point value : Distance of final outer ring from planet, Meters, null if no rings
IsOrbitingBaryCentre | Boolean value, 1 = true, 0 = false
IsOrbitingPlanet | Boolean value, 1 = true, 0 = false
IsOrbitingStar | Boolean value, 1 = true, 0 = false
WasDiscovered | Boolean value, 1 = true, 0 = false
IsNotPreviouslyDiscovered | Boolean value, 1 = true, 0 = false
IsPreviouslyDiscovered | Boolean value, 1 = true, 0 = false
WasMapped | Boolean value, 1 = true, 0 = false
IsNotPreviouslyMapped | Boolean value, 1 = true, 0 = false
IsPreviouslyMapped | Boolean value, 1 = true, 0 = false
StarType | String value : Short Name (K,O etc)
StarTypeID | Enumeration:Unknown, O, B, A, F, G, K, M, L, T, Y, AeBe, TTS, W, WN, WNC, WC, WO, CS, C, CN, CJ, CHd, MS, S, D, DA, DAB, DAO, DAZ, DAV, DB, DBZ, DBV, DO, DOV, DQ, DC, DCV, DX, N, H, X, A_BlueWhiteSuperGiant, F_WhiteSuperGiant, M_RedSuperGiant, M_RedGiant, K_OrangeGiant, RoguePlanet, Nebula, StellarRemnantNebula, SuperMassiveBlackHole, B_BlueWhiteSuperGiant, G_WhiteSuperGiant, OBAFGAKM,LTY,AeBe,N Neutron,H Black Hole,Proto (TTS,AeBe), Wolf (W,WN,WNC,WC,WO), Carbon (CS,C,CN,CJ,CHD), White Dwarfs (D,DA,DAB,DAO,DAZ,DAV,DB,DBZ,DBV,DO,DOV,DQ,DC,DCV,DX), others
StarTypeText | String value : Long Name (Orange Main Sequence..) localised
nStellarMass | Floating point value : Ratio of Sol
nAbsoluteMagnitude | Floating point value
Luminosity | String value : Yerkes Spectral Classification
StarSubclass | Integer value
StarClassification | String value : StarType (long) Subclass Luminosity (K3Vab)
StarClassificationAbv | String value : StarType (Abreviated) Subclass Luminosity (K3Vab)
nAge | Floating point value : Million Years
DistanceAccountingForBarycentre | Floating point value
nSemiMajorAxis | Floating point value : Meters
nSemiMajorAxisAU | Floating point value
SemiMajorAxisLSKM | String value
nEccentricity | Floating point value
nOrbitalInclination | Floating point value : Degrees
nPeriapsis | Floating point value : Degrees
nOrbitalPeriod | Floating point value : Seconds
nOrbitalPeriodDays | Floating point value
nAscendingNode | Floating point value : Degrees
nMeanAnomaly | Floating point value : Degrees
nMassKG | Floating point value
nAxialTilt | Floating point value
nAxialTiltDeg | Floating point value
nTidalLock | Boolean value, 1 = true, 0 = false
PlanetClass | String value : Long text name from journal
PlanetTypeID | Enumeration:Unknown_Body_Type, Metal_rich_body, High_metal_content_body, Rocky_body, Icy_body, Rocky_ice_body, Earthlike_body, Water_world, Ammonia_world, Water_giant, Water_giant_with_life, Gas_giant_with_water_based_life, Gas_giant_with_ammonia_based_life, Sudarsky_class_I_gas_giant, Sudarsky_class_II_gas_giant, Sudarsky_class_III_gas_giant, Sudarsky_class_IV_gas_giant, Sudarsky_class_V_gas_giant, Helium_rich_gas_giant, Helium_gas_giant
PlanetTypeText | String value : Localised Name
AmmoniaWorld | Boolean value, 1 = true, 0 = false
Earthlike | Boolean value, 1 = true, 0 = false
WaterWorld | Boolean value, 1 = true, 0 = false
SudarskyGasGiant | Boolean value, 1 = true, 0 = false
GasGiant | Boolean value, 1 = true, 0 = false
WaterGiant | Boolean value, 1 = true, 0 = false
HeliumGasGiant | Boolean value, 1 = true, 0 = false
GasWorld | Boolean value, 1 = true, 0 = false
TerraformState | String value : Empty, Terraformable, Terraformed, Terraforming
Terraformable | Boolean value, 1 = true, 0 = false
CanBeTerraformable | Boolean value, 1 = true, 0 = false
Atmosphere | String value
AtmosphereID | Enumeration:Unknown, No_atmosphere, Earth_Like, Ammonia, Water, Carbon_dioxide, Methane, Helium, Argon, Neon, Sulphur_dioxide, Nitrogen, Silicate_vapour, Metallic_vapour, Oxygen
AtmosphereProperty | Enumeration:None, Rich, Thick, Thin, Hot
HasAtmosphericComposition | Boolean value, 1 = true, 0 = false
HasPlanetaryComposition | Boolean value, 1 = true, 0 = false
Volcanism | String value
VolcanismID | Enumeration:Unknown, None, Water_Magma, Sulphur_Dioxide_Magma, Ammonia_Magma, Methane_Magma, Nitrogen_Magma Silicate_Magma, Metallic_Magma, Water_Geysers, Carbon_Dioxide_Geysers, Ammonia_Geysers Methane_Geysers, Nitrogen_Geysers, Helium_Geysers, Silicate_Vapour_Geysers, Rocky_Magma
HasMeaningfulVolcanism | Boolean value, 1 = true, 0 = false
VolcanismProperty | Enumeration:None, Minor, Major
nSurfaceGravity | Floating point value : m/s
nSurfaceGravityG | Floating point value
nSurfacePressure | Floating point value : Pascals
nSurfacePressureEarth | Floating point value
nLandable | Boolean value, 1 = true, 0 = false
IsLandable | Boolean value, 1 = true, 0 = false
nMassEM | Floating point value : Earths
nMassMM | Floating point value : Moons
HasMaterials | Boolean value, 1 = true, 0 = false
MaterialList | String value : List of materials, comma separated
ReserveLevel | Enumeration:None, Depleted, Low, Common, Major, Pristine
IsEDSMBody | Boolean value, 1 = true, 0 = false : Body loaded from ESDM
EDSMDiscoveryCommander | String value : EDSM first commander
EDSMDiscoveryUTC | Date Time Value, US format : EDSM first reported time UTC
Mapped | Boolean value, 1 = true, 0 = false
EfficientMapped | Boolean value, 1 = true, 0 = false
EstimatedValue | Integer value
MaximumEstimatedValue | Integer value
EventFilterName | String value : Scan Auto, Scan Basic, Scan Nav, Scan
EventTimeUTC | Date Time in UTC
EventTimeLocal | Date Time in Local time
SyncedEDSM | Synced to EDSM, 1 = yes, 0 = not
Level | Level of body in system, 0 =star, 1 = Planet, 2 = moon, 3 = submoon
JumponiumCount | Number of jumponium materials available
ContainsGeoSignals | Bodies with these signals, 1 = yes, 0 = not
ContainsBioSignals | Bodies with these signals, 1 = yes, 0 = not
ContainsThargoidSignals | Bodies with these signals, 1 = yes, 0 = not
ContainsGuardianSignals | Bodies with these signals, 1 = yes, 0 = not
ContainsHumanSignals | Bodies with these signals, 1 = yes, 0 = not
ContainsOtherSignals | Bodies with these signals, 1 = yes, 0 = not
ContainsUncategorisedSignals | Bodies with these signals, 1 = yes, 0 = not
oneSolRadius_m | Constant
oneEarthRadius_m | Constant
oneAtmosphere_Pa | Constant
oneGee_m_s2 | Constant
oneSol_KG | Constant
oneEarth_KG | Constant
oneMoon_KG | Constant
EarthMoonMassRatio | Constant
oneLS_m | Constant
oneAU_m | Constant
oneAU_LS | Constant
oneDay_s | Constant
oneSolRadius_m | 695700000
oneEarthRadius_m | 6371000
oneAtmosphere_Pa | 101325
oneGee_m_s2 | 9.80665
oneSol_KG | 1.989E+30
oneEarth_KG | 5.972E+24
oneMoon_KG | 7.34767309E+22
EarthMoonMassRatio | 81.2774320094309
oneLS_m | 299792458
oneAU_m | 149597870700
oneAU_LS | 499.004783836156
oneDay_s | 86400

