This sub panel of the search panel allows you to perform searches for interesting objects in your scans.  Open the search panel from the selector and select the globe icon to get to this sub panel.

[[/panelimages/searchscans.png|Scan Finder]]

The icon bar allows you to set up a search. From the left:

The drop down selector next to find icon gives you a set of built in and user defined set of searches to perform. Selecting a search updates the search condition area with the search expressions. 

You can create or alter an existing search by editing the conditions or values in the search condition area. You can build up complicated set of conditions which are And or Or together to produce the search you want.

The find button executes the search in the search condition area and fills in the grid with results.

You can save the current search condition and name it using the save button. It then will appear as a selectable search in the drop down selector, and be usable in the [[Surveyor|Using-the-Surveyor-Panel]] and [[Discoveries|Using-the-Discoveries-Panel]].  

If you have a user defined expression selected, you can delete it with the delete button.

The excel button outputs the contents of the current grid results.

The final search details help button will allow you to debug the search. Click once to enable debugging, then click find. Then click again to see the report on the search.  It will list errors and results in text.  
It will show up variables not found, which may be due to a mistype of the name in the search condition, or it is probably due to the journal event not having the variable. Skill is needed to decode this.

## Grid

The grid results support right clicking on a row, giving you the options to see the system on EDSM, go to it on the 3dMap, or view data on entry as a scan display.

## Search Expressions

Conditions consists of a set of conditional expressions And or Or together, then groups of expressions which are And then ORed together. 

You build the expression by adding new items using the + button, either the + at the end of a group to add a new entry to the group, or the + at the bottom to add a new group.  

Each group has a selector to determine if the conditions inside the group are Ored or Anded.

Each group set has a selector to determine if the group is Ored or Anded with the above group.

Using the drop down button on the left expression gives you a list of properties you can use to search scans.  These are mostly from the scan event, some are extra additions by the search system.

The method is to pick your parameter from the drop down list in the condition. You then choose the operation to perform (Equals, Less, greater than etc, and if its a string/numeric comparison) and then enter the value your comparing again.  The tooltip can give you hints on the unit values of the parameter.

You can use full C style expressions on either side of the equation, such as nRadius*5, or (nRadius+10)*5. 

Expressions support the following inbuilt functions: Abs, Acos , Asin, Atan, Ceiling, Cos, Cosh ,Exp,Floor, Log, Log10 , Sin, Sinh, Sqrt, Tan , Tanh , Truncate, Max, Min, Pow, Round, Sign, Fp (or Float or Double), Eval

## Journal event Properties

Using the variables listed in the drop down button will refer to the current journal event being searched.

These work with journal scans only:

* You can refer to the properties of its parent body by: Parent.<attribute>, such as Parent.IsStar, Parent.IsLandable

* You can refer to the properties of a grandfather body by: Parent.Parent.<attribute>, such as Parent.Parent.IsStar, Parent.Parent.IsPlanet

* You can refer to the properties of a sibling object by: Sibling[number,1..].<attribute>, such as Sibling[1].IsTerraformable

* You can refer to the properties of a child object by: Child[number,1..].<attribute>, such as Child[1].IsTerraformable

* You can find out how many children a scan has by Child.Count, or siblings by Sibling.Count

* You can find the level of the body in the system using Level (0 = star, 1 = planet, 2 = moon, 3 = sub moon), Parent.Level and Parent.Parent.Level

* For a body orbiting a barycentre, you can check its doing that using IsOrbitingBaryCentre. You can obtain the parameters of the Barycentre using Parents[1]_Barycentre_* variables.  You can see other barycentres in their respective positions in the parents array which list the bodyids and types for each body above the scanned body, with the Parents[1]_Type being "Star" "Planet", "PlanetaryRing", "StellarRing", "Station" or "null" (barycentre)

You can use automatic iteration variables Iter1 and Iter2 to iterate through arrays.  Use such as Child[Iter1].IsTerraformable causes the expression to iterate through all children.  if Iter2 is used, it iterates as the inner loop, with Iter1 as the outer loop.

The list of properties are:

Name | Value
---- | -----
AmmoniaWorld | Boolean value, 1 = true, 0 = false
Atmosphere | String value
AtmosphereID | Enumeration: Unknown, No_atmosphere, Earth_Like, Ammonia, Water, Carbon_dioxide, Methane, Helium, Argon, Neon, Sulphur_dioxide, Nitrogen, Silicate_vapour, Metallic_vapour, Oxygen, 
AtmosphereProperty | Enumeration: None, Rich, Thick, Thin, Hot
BodyDesignation | String value
BodyDesignationOrName | String value
BodyID | Integer value : Internal Frontier ID, is empty for older scans
BodyName | String value
CanBeTerraformable | Boolean value, 1 = true, 0 = false
Child.Count | Number of child moons
ContainsBioSignals | Bodies with these signals, 1 = yes, 0 = not
ContainsGeoSignals | Bodies with these signals, 1 = yes, 0 = not
ContainsGuardianSignals | Bodies with these signals, 1 = yes, 0 = not
ContainsHumanSignals | Bodies with these signals, 1 = yes, 0 = not
ContainsOtherSignals | Bodies with these signals, 1 = yes, 0 = not
ContainsThargoidSignals | Bodies with these signals, 1 = yes, 0 = not
ContainsUncategorisedSignals | Bodies with these signals, 1 = yes, 0 = not
DistanceAccountingForBarycentre | Floating point value
DistanceFromArrivalLS | Floating point value
DistanceFromArrivalm | Floating point value : In meters
DistanceFromArrivalText | String value
Earthlike | Boolean value, 1 = true, 0 = false
EDSMDiscoveryCommander | String value : EDSM first commander
EDSMDiscoveryUTC | Date Time Value, US format : EDSM first reported time UTC
EfficientMapped | Boolean value, 1 = true, 0 = false
EstimatedValue | Integer value
EventFilterName | String value : Scan Auto, Scan Basic, Scan Nav, Scan
EventTimeLocal | Date Time in Local time
EventTimeUTC | Date Time in UTC
GasGiant | Boolean value, 1 = true, 0 = false
GasWorld | Boolean value, 1 = true, 0 = false
HasAtmosphere | Boolean value, 1 = true, 0 = false
HasAtmosphericComposition | Boolean value, 1 = true, 0 = false
HasBelts | Boolean value, 1 = true, 0 = false
HasMaterials | Boolean value, 1 = true, 0 = false
HasMeaningfulVolcanism | Boolean value, 1 = true, 0 = false
HasPlanetaryComposition | Boolean value, 1 = true, 0 = false
HasRings | Boolean value, 1 = true, 0 = false
HasRingsOrBelts | Boolean value, 1 = true, 0 = false
HeliumGasGiant | Boolean value, 1 = true, 0 = false
IsBeltCluster | Boolean value, 1 = true, 0 = false
IsEDSMBody | Boolean value, 1 = true, 0 = false : Body loaded from ESDM
IsLandable | Boolean value, 1 = true, 0 = false
IsNotPreviouslyDiscovered | Boolean value, 1 = true, 0 = false
IsNotPreviouslyMapped | Boolean value, 1 = true, 0 = false
IsOrbitingBaryCentre | Boolean value, 1 = true, 0 = false
IsOrbitingPlanet | Boolean value, 1 = true, 0 = false
IsOrbitingStar | Boolean value, 1 = true, 0 = false
IsPlanet | Boolean value, 1 = true, 0 = false
IsPreviouslyDiscovered | Boolean value, 1 = true, 0 = false
IsPreviouslyMapped | Boolean value, 1 = true, 0 = false
IsStar | Boolean value, 1 = true, 0 = false
JumponiumCount | Number of jumponium materials available
Level | Level of body in system, 0 =star, 1 = Planet, 2 = moon, 3 = submoon
Luminosity | String value : Yerkes Spectral Classification
Mapped | Boolean value, 1 = true, 0 = false
MaterialList | String value : List of materials, comma separated
MaximumEstimatedValue | Integer value
nAbsoluteMagnitude | Floating point value
nAge | Floating point value : Million Years
nAscendingNode | Floating point value : Degrees
nAxialTilt | Floating point value
nAxialTiltDeg | Floating point value
nEccentricity | Floating point value
nLandable | Boolean value, 1 = true, 0 = false
nMassEM | Floating point value : Earths
nMassKG | Floating point value
nMassMM | Floating point value : Moons
nMeanAnomaly | Floating point value : Degrees
nOrbitalInclination | Floating point value : Degrees
nOrbitalPeriod | Floating point value : Seconds
nOrbitalPeriodDays | Floating point value
nPeriapsis | Floating point value : Degrees
nRadius | Floating point value : Meters
nRadiusEarths | Floating point value
nRadiusSols | Floating point value
nRotationPeriod | Floating point value : Seconds, may be negative indicating reverse rotation
nRotationPeriodDays | Floating point value : Days, may be negative indicating reverse rotation
nSemiMajorAxis | Floating point value : Meters
nSemiMajorAxisAU | Floating point value
nStellarMass | Floating point value : Ratio of Sol
nSurfaceGravity | Floating point value : m/s
nSurfaceGravityG | Floating point value
nSurfacePressure | Floating point value : Pascals
nSurfacePressureEarth | Floating point value
nSurfaceTemperature | Floating point value : K
nTidalLock | Boolean value, 1 = true, 0 = false
oneAtmosphere_Pa | Constant
oneAU_LS | Constant
oneAU_m | Constant
oneDay_s | Constant
oneEarth_KG | Constant
oneEarthMoonMassRatio | Constant
oneEarthRadius_m | Constant
oneGee_m_s2 | Constant
oneLS_m | Constant
oneMoon_KG | Constant
oneSol_KG | Constant
oneSolRadius_m | Constant
Parents[]_Barycentre_AscendingNode | Floating point value
Parents[]_Barycentre_BodyID | Integer value
Parents[]_Barycentre_Eccentricity | Floating point value
Parents[]_Barycentre_MeanAnomaly | Floating point value
Parents[]_Barycentre_OrbitalInclination | Floating point value
Parents[]_Barycentre_OrbitalPeriod | Floating point value
Parents[]_Barycentre_OrbitalPeriodDays | Floating point value
Parents[]_Barycentre_Periapsis | Floating point value
Parents[]_Barycentre_SemiMajorAxis | Floating point value
Parents[]_Barycentre_SemiMajorAxisAU | Floating point value
Parents[]_Barycentre_SemiMajorAxisLSKM | String value
Parents[]_Barycentre_StarSystem | String value
Parents[]_Barycentre_SystemAddress | Integer value
Parents[]_BodyID | Integer value
Parents[]_IsBaryCentre | Boolean value, 1 = true, 0 = false
Parents[]_Type | String value
Parents_Count | Integer value : Count of items. Use <name>[index, 1..N]_itemname for particular item
PlanetClass | String value : Long text name from journal
PlanetClassImageName | String value
PlanetTypeID | Enumeration: Unknown_Body_Type, Metal_rich_body, High_metal_content_body, Rocky_body, Icy_body, Rocky_ice_body, Earthlike_body, Water_world, Ammonia_world, Water_giant, Water_giant_with_life, Gas_giant_with_water_based_life, Gas_giant_with_ammonia_based_life, Sudarsky_class_I_gas_giant, Sudarsky_class_II_gas_giant, Sudarsky_class_III_gas_giant, Sudarsky_class_IV_gas_giant, Sudarsky_class_V_gas_giant, Helium_rich_gas_giant, Helium_gas_giant
PlanetTypeText | String value : Localised Name
ReserveLevel | Enumeration: None, Depleted, Low, Common, Major, Pristine
Rings_Count | Integer value : Count of items. Use <name>[index, 1..N]_itemname for particular item
RingsInnerm | Floating point value : Distance of inner ring from planet, Meters, null if no rings
RingsOuterm | Floating point value : Distance of final outer ring from planet, Meters, null if no rings
ScanType | String value : Scan type, Basic, Detailed, NavBeacon, NavBeaconDetail, AutoScan, may be empty for very old scans
SemiMajorAxisLSKM | String value
Sibling.Count | Number of siblings
StarClassification | String value : StarType (long) Subclass Luminosity (K3Vab)
StarClassificationAbv | String value : StarType (Abreviated) Subclass Luminosity (K3Vab)
StarSubclass | Integer value
StarSystem | String value
StarType | String value : Short Name (K,O etc)
StarTypeID | Enumeration: Unknown, O, B, A, F, G, K, M, L, T, Y, AeBe, TTS, W, WN, WNC, WC, WO, CS, C, CN, CJ, CHd, MS, S, D, DA, DAB, DAO, DAZ, DAV, DB, DBZ, DBV, DO, DOV, DQ, DC, DCV, DX, N, H, X, A_BlueWhiteSuperGiant, F_WhiteSuperGiant, M_RedSuperGiant, M_RedGiant, K_OrangeGiant, RoguePlanet, Nebula, StellarRemnantNebula, SuperMassiveBlackHole, B_BlueWhiteSuperGiant, G_WhiteSuperGiant, OBAFGAKM,LTY,AeBe,N Neutron,H Black Hole,Proto (TTS,AeBe), Wolf (W,WN,WNC,WC,WO), Carbon (CS,C,CN,CJ,CHD), White Dwarfs (D,DA,DAB,DAO,DAZ,DAV,DB,DBZ,DBV,DO,DOV,DQ,DC,DCV,DX), others
StarTypeImageName | String value
StarTypeText | String value : Long Name (Orange Main Sequence..) localised
SudarskyGasGiant | Boolean value, 1 = true, 0 = false
SyncedEDSM | Synced to EDSM, 1 = yes, 0 = not
SystemAddress | Integer value : Internal Frontier ID, is empty for older scans
Terraformable | Boolean value, 1 = true, 0 = false
TerraformState | String value : Empty, Terraformable, Terraformed, Terraforming
Volcanism | String value
VolcanismID | Enumeration: Unknown, None, Water_Magma, Sulphur_Dioxide_Magma, Ammonia_Magma, Methane_Magma, Nitrogen_Magma, Silicate_Magma, Metallic_Magma, Water_Geysers, Carbon_Dioxide_Geysers, Ammonia_Geysers, Methane_Geysers, Nitrogen_Geysers, Helium_Geysers, Silicate_Vapour_Geysers, Rocky_Magma, 
VolcanismProperty | Enumeration: None, Minor, Major
WasDiscovered | Boolean value, 1 = true, 0 = false
WasMapped | Boolean value, 1 = true, 0 = false
WaterGiant | Boolean value, 1 = true, 0 = false
WaterWorld | Boolean value, 1 = true, 0 = false
