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

* You can refer to the properties of its first star above a body with Star.<attribute>.

* You can refer to the properties of its second star above a body with Star.Star.<attribute>.

* You can find the level of the body in the system using Level (0 = star, 1 = planet, 2 = moon, 3 = sub moon), Parent.Level and Parent.Parent.Level

* For a body orbiting a barycentre, you can check its doing that using IsOrbitingBaryCentre. You can obtain the parameters of the Barycentre using Parents[1].Barycentre.* variables.  You can see other barycentres in their respective positions in the parents array which list the bodyids and types for each body above the scanned body, with the Parents[1].Type being "Star" "Planet", "PlanetaryRing", "StellarRing", "Station" or "null" (barycentre)

You can use automatic iteration variables Iter1 and Iter2 to iterate through arrays.  Use such as Child[Iter1].IsTerraformable causes the expression to iterate through all children.  if Iter2 is used, it iterates as the inner loop, with Iter1 as the outer loop.

The list of properties are:

Name | Value | Journal Type
---- | ----- | ------------
AmmoniaWorld | Boolean value, 1 = true, 0 = false | Scan
Atmosphere | String value | Scan
AtmosphereID | Enumeration: Unknown, No_atmosphere, Earth_Like, Ammonia, Water, Carbon_dioxide, Methane, Helium, Argon, Neon, Sulphur_dioxide, Nitrogen, Silicate_vapour, Metallic_vapour, Oxygen,  | Scan
AtmosphereProperty | Enumeration: None, Rich, Thick, Thin, Hot | Scan
Body | Integer value | ScanOrganic
BodyDesignation | String value | Scan
BodyDesignationOrName | String value | Scan
BodyID | Integer value : Internal Frontier ID, is empty for older scans | Scan, SAASignalsFound, FSSBodySignals
BodyName | String value | Scan, SAASignalsFound, FSSBodySignals
CanBeTerraformable | Boolean value, 1 = true, 0 = false | Scan
Category | String value | CodexEntry
Category_Localised | String value | CodexEntry
Child.Count | Number of child moons | Scan
ContainsBioSignals | Boolean value, 1 = true, 0 = false | Scan, SAASignalsFound, FSSBodySignals
ContainsGeoSignals | Boolean value, 1 = true, 0 = false | Scan, SAASignalsFound, FSSBodySignals
ContainsGuardianSignals | Boolean value, 1 = true, 0 = false | Scan, SAASignalsFound, FSSBodySignals
ContainsHumanSignals | Boolean value, 1 = true, 0 = false | Scan, SAASignalsFound, FSSBodySignals
ContainsOrganics | Boolean value, 1 = true, 0 = false | Scan
ContainsOtherSignals | Boolean value, 1 = true, 0 = false | Scan, SAASignalsFound, FSSBodySignals
ContainsThargoidSignals | Boolean value, 1 = true, 0 = false | Scan, SAASignalsFound, FSSBodySignals
ContainsUncategorisedSignals | Boolean value, 1 = true, 0 = false | Scan, SAASignalsFound, FSSBodySignals
CountBioSignals | Integer value | Scan, SAASignalsFound, FSSBodySignals
CountCarrierSignals | Integer value | FSSSignalDiscovered
CountConflictZoneSignals | Integer value | FSSSignalDiscovered
CountGeoSignals | Integer value | Scan, SAASignalsFound, FSSBodySignals
CountGuardianSignals | Integer value | Scan, SAASignalsFound, FSSBodySignals
CountHumanSignals | Integer value | Scan, SAASignalsFound, FSSBodySignals
CountInstallationSignals | Integer value | FSSSignalDiscovered
CountNotableStellarPhenomenaSignals | Integer value | FSSSignalDiscovered
CountOrganics | Integer value | Scan
CountOtherSignals | Integer value | Scan, FSSSignalDiscovered, SAASignalsFound, FSSBodySignals
CountResourceExtractionZoneSignals | Integer value | FSSSignalDiscovered
CountStationSignals | Integer value | FSSSignalDiscovered
CountThargoidSignals | Integer value | Scan, SAASignalsFound, FSSBodySignals
CountUncategorisedSignals | Integer value | Scan, SAASignalsFound, FSSBodySignals
CountUSSSignals | Integer value | FSSSignalDiscovered
DistanceAccountingForBarycentre | Floating point value | Scan
DistanceFromArrivalLS | Floating point value | Scan
DistanceFromArrivalm | Floating point value : In meters | Scan
DistanceFromArrivalText | String value | Scan
Earthlike | Boolean value, 1 = true, 0 = false | Scan
EDDBodyId | Integer value | CodexEntry
EDDBodyName | String value | CodexEntry
EDSMDiscoveryCommander | String value : EDSM first commander | Scan
EDSMDiscoveryUTC | Date Time Value, US format : EDSM first reported time UTC | Scan
EfficientMapped | Boolean value, 1 = true, 0 = false | Scan
EntryID | Integer value | CodexEntry
EstimatedValue | Integer value | Scan, ScanOrganic
EventFilterName | String value : Scan Auto, Scan Basic, Scan Nav, Scan | Scan
EventTimeLocal | Date Time in Local time | All
EventTimeUTC | Date Time in UTC | All
GasGiant | Boolean value, 1 = true, 0 = false | Scan
GasWorld | Boolean value, 1 = true, 0 = false | Scan
Genus | String value | ScanOrganic
Genus_Localised | String value | ScanOrganic
HasAtmosphere | Boolean value, 1 = true, 0 = false | Scan
HasAtmosphericComposition | Boolean value, 1 = true, 0 = false | Scan
HasBelts | Boolean value, 1 = true, 0 = false | Scan
HasMaterials | Boolean value, 1 = true, 0 = false | Scan
HasMeaningfulVolcanism | Boolean value, 1 = true, 0 = false | Scan
HasPlanetaryComposition | Boolean value, 1 = true, 0 = false | Scan
HasRings | Boolean value, 1 = true, 0 = false | Scan
HasRingsOrBelts | Boolean value, 1 = true, 0 = false | Scan
HeliumGasGiant | Boolean value, 1 = true, 0 = false | Scan
IsBeltCluster | Boolean value, 1 = true, 0 = false | Scan
IsEDSMBody | Boolean value, 1 = true, 0 = false : Body loaded from ESDM | Scan
IsLandable | Boolean value, 1 = true, 0 = false | Scan
IsNewEntry | Boolean value, 1 = true, 0 = false | CodexEntry
IsNotPreviouslyDiscovered | Boolean value, 1 = true, 0 = false | Scan
IsNotPreviouslyMapped | Boolean value, 1 = true, 0 = false | Scan
IsOrbitingBaryCentre | Boolean value, 1 = true, 0 = false | Scan
IsOrbitingPlanet | Boolean value, 1 = true, 0 = false | Scan
IsOrbitingStar | Boolean value, 1 = true, 0 = false | Scan
IsPlanet | Boolean value, 1 = true, 0 = false | Scan
IsPreviouslyDiscovered | Boolean value, 1 = true, 0 = false | Scan
IsPreviouslyMapped | Boolean value, 1 = true, 0 = false | Scan
IsStar | Boolean value, 1 = true, 0 = false | Scan
JumponiumCount | Number of jumponium materials available | Scan
Latitude | Floating point value | CodexEntry
Level | Level of body in system, 0 =star, 1 = Planet, 2 = moon, 3 = submoon | Scan
Longitude | Floating point value | CodexEntry
Luminosity | String value : Yerkes Spectral Classification | Scan
Mapped | Boolean value, 1 = true, 0 = false | Scan
MaterialList | String value : List of materials, comma separated | Scan
MaximumEstimatedValue | Integer value | Scan
nAbsoluteMagnitude | Floating point value | Scan
nAge | Floating point value : Million Years | Scan
Name | String value | CodexEntry
Name_Localised | String value | CodexEntry
nAscendingNode | Floating point value : Degrees | Scan
nAxialTilt | Floating point value | Scan
nAxialTiltDeg | Floating point value | Scan
NearestDestination | String value | CodexEntry
NearestDestination_Localised | String value | CodexEntry
nEccentricity | Floating point value | Scan
NewTraitsDiscovered | Boolean value, 1 = true, 0 = false | CodexEntry
nLandable | Boolean value, 1 = true, 0 = false | Scan
nMassEM | Floating point value : Earths | Scan
nMassKG | Floating point value | Scan
nMassMM | Floating point value : Moons | Scan
nMeanAnomaly | Floating point value : Degrees | Scan
nOrbitalInclination | Floating point value : Degrees | Scan
nOrbitalPeriod | Floating point value : Seconds | Scan
nOrbitalPeriodDays | Floating point value | Scan
nPeriapsis | Floating point value : Degrees | Scan
nRadius | Floating point value : Meters | Scan
nRadiusEarths | Floating point value | Scan
nRadiusSols | Floating point value | Scan
nRotationPeriod | Floating point value : Seconds, may be negative indicating reverse rotation | Scan
nRotationPeriodDays | Floating point value : Days, may be negative indicating reverse rotation | Scan
nSemiMajorAxis | Floating point value : Meters | Scan
nSemiMajorAxisAU | Floating point value | Scan
nSemiMajorAxisLS | Floating point value | Scan
nStellarMass | Floating point value : Ratio of Sol | Scan
nSurfaceGravity | Floating point value : m/s | Scan
nSurfaceGravityG | Floating point value | Scan
nSurfacePressure | Floating point value : Pascals | Scan
nSurfacePressureEarth | Floating point value | Scan
nSurfaceTemperature | Floating point value : K | Scan
nTidalLock | Boolean value, 1 = true, 0 = false | Scan
oneAtmosphere_Pa | Constant | Constant
oneAU_LS | Constant | Constant
oneAU_m | Constant | Constant
oneDay_s | Constant | Constant
oneEarth_KG | Constant | Constant
oneEarthMoonMassRatio | Constant | Constant
oneEarthRadius_m | Constant | Constant
oneGee_m_s2 | Constant | Constant
oneLS_m | Constant | Constant
oneMoon_KG | Constant | Constant
oneSol_KG | Constant | Constant
oneSolRadius_m | Constant | Constant
Organics.Count | Integer value : Count of items. Use <name>[index, 1..N].itemname for particular item | List Count
Organics[].Body | Integer value | Scan
Organics[].EstimatedValue | Integer value | Scan
Organics[].Genus | String value | Scan
Organics[].Genus_Localised | String value | Scan
Organics[].ScanType | Enumeration: Log, Sample, Analyse | Scan
Organics[].Species | String value | Scan
Organics[].Species_Localised | String value | Scan
Organics[].SystemAddress | Integer value | Scan
Parents.Count | Integer value : Count of items. Use <name>[index, 1..N].itemname for particular item | List Count
Parents[].Barycentre.AscendingNode | Floating point value | Scan
Parents[].Barycentre.BodyID | Integer value | Scan
Parents[].Barycentre.Eccentricity | Floating point value | Scan
Parents[].Barycentre.MeanAnomaly | Floating point value | Scan
Parents[].Barycentre.OrbitalInclination | Floating point value | Scan
Parents[].Barycentre.OrbitalPeriod | Floating point value | Scan
Parents[].Barycentre.OrbitalPeriodDays | Floating point value | Scan
Parents[].Barycentre.Periapsis | Floating point value | Scan
Parents[].Barycentre.SemiMajorAxis | Floating point value | Scan
Parents[].Barycentre.SemiMajorAxisAU | Floating point value | Scan
Parents[].Barycentre.SemiMajorAxisLS | Floating point value | Scan
Parents[].Barycentre.SemiMajorAxisLSKM | String value | Scan
Parents[].Barycentre.StarSystem | String value | Scan
Parents[].Barycentre.SystemAddress | Integer value | Scan
Parents[].BodyID | Integer value | Scan
Parents[].IsBaryCentre | Boolean value, 1 = true, 0 = false | Scan
Parents[].Type | String value | Scan
PlanetClass | String value : Long text name from journal | Scan
PlanetClassImageName | String value | Scan
PlanetTypeID | Enumeration: Unknown_Body_Type, Metal_rich_body, High_metal_content_body, Rocky_body, Icy_body, Rocky_ice_body, Earthlike_body, Water_world, Ammonia_world, Water_giant, Water_giant_with_life, Gas_giant_with_water_based_life, Gas_giant_with_ammonia_based_life, Sudarsky_class_I_gas_giant, Sudarsky_class_II_gas_giant, Sudarsky_class_III_gas_giant, Sudarsky_class_IV_gas_giant, Sudarsky_class_V_gas_giant, Helium_rich_gas_giant, Helium_gas_giant | Scan
PlanetTypeText | String value : Localised Name | Scan
Region | String value | CodexEntry
Region_Localised | String value | CodexEntry
ReserveLevel | Enumeration: None, Depleted, Low, Common, Major, Pristine | Scan
Rings.Count | Integer value : Count of items. Use <name>[index, 1..N].itemname for particular item | Array Count
RingsInnerm | Floating point value : Distance of inner ring from planet, Meters, null if no rings | Scan
RingsOuterm | Floating point value : Distance of final outer ring from planet, Meters, null if no rings | Scan
ScanType | String value : Scan type, Basic, Detailed, NavBeacon, NavBeaconDetail, AutoScan, may be empty for very old scans | Scan, ScanOrganic
SemiMajorAxisLSKM | String value | Scan
Sibling.Count | Number of siblings | Scan
Signals.Count | Integer value : Count of items. Use <name>[index, 1..N].itemname for particular item | List Count, List Count, List Count, List Count
Signals[].ClassOfSignal | Enumeration: Station, Installation, NotableStellarPhenomena, ConflictZone, ResourceExtraction, Carrier, USS, Other | FSSSignalDiscovered
Signals[].Count | Integer value | Scan, SAASignalsFound, FSSBodySignals
Signals[].ExpiryLocal | Date Time Value, US format | FSSSignalDiscovered
Signals[].ExpiryUTC | Date Time Value, US format | FSSSignalDiscovered
Signals[].IsBio | Boolean value, 1 = true, 0 = false | Scan, SAASignalsFound, FSSBodySignals
Signals[].IsGeo | Boolean value, 1 = true, 0 = false | Scan, SAASignalsFound, FSSBodySignals
Signals[].IsGuardian | Boolean value, 1 = true, 0 = false | Scan, SAASignalsFound, FSSBodySignals
Signals[].IsHuman | Boolean value, 1 = true, 0 = false | Scan, SAASignalsFound, FSSBodySignals
Signals[].IsOther | Boolean value, 1 = true, 0 = false | Scan, SAASignalsFound, FSSBodySignals
Signals[].IsStation | Boolean value, 1 = true, 0 = false | FSSSignalDiscovered
Signals[].IsThargoid | Boolean value, 1 = true, 0 = false | Scan, SAASignalsFound, FSSBodySignals
Signals[].IsUncategorised | Boolean value, 1 = true, 0 = false | Scan, SAASignalsFound, FSSBodySignals
Signals[].RecordedUTC | Date Time Value, US format | FSSSignalDiscovered
Signals[].SignalName | String value | FSSSignalDiscovered
Signals[].SignalName_Localised | String value | FSSSignalDiscovered
Signals[].SpawningFaction | String value | FSSSignalDiscovered
Signals[].SpawningFaction_Localised | String value | FSSSignalDiscovered
Signals[].SpawningState | String value | FSSSignalDiscovered
Signals[].SpawningState_Localised | String value | FSSSignalDiscovered
Signals[].SystemAddress | Integer value | FSSSignalDiscovered
Signals[].ThreatLevel | Integer value | FSSSignalDiscovered
Signals[].TimeRemaining | Floating point value | FSSSignalDiscovered
Signals[].Type | String value | Scan, SAASignalsFound, FSSBodySignals
Signals[].Type_Localised | String value | Scan, SAASignalsFound, FSSBodySignals
Signals[].USSType | String value | FSSSignalDiscovered
Signals[].USSTypeLocalised | String value | FSSSignalDiscovered
Species | String value | ScanOrganic
Species_Localised | String value | ScanOrganic
StarClassification | String value : StarType (long) Subclass Luminosity (K3Vab) | Scan
StarClassificationAbv | String value : StarType (Abreviated) Subclass Luminosity (K3Vab) | Scan
StarSubclass | Integer value | Scan
StarSystem | String value | Scan
StarType | String value : Short Name (K,O etc) | Scan
StarTypeID | Enumeration: Unknown, O, B, A, F, G, K, M, L, T, Y, AeBe, TTS, W, WN, WNC, WC, WO, CS, C, CN, CJ, CHd, MS, S, D, DA, DAB, DAO, DAZ, DAV, DB, DBZ, DBV, DO, DOV, DQ, DC, DCV, DX, N, H, X, A_BlueWhiteSuperGiant, F_WhiteSuperGiant, M_RedSuperGiant, M_RedGiant, K_OrangeGiant, RoguePlanet, Nebula, StellarRemnantNebula, SuperMassiveBlackHole, B_BlueWhiteSuperGiant, G_WhiteSuperGiant, OBAFGAKM,LTY,AeBe,N Neutron,H Black Hole,Proto (TTS,AeBe), Wolf (W,WN,WNC,WC,WO), Carbon (CS,C,CN,CJ,CHD), White Dwarfs (D,DA,DAB,DAO,DAZ,DAV,DB,DBZ,DBV,DO,DOV,DQ,DC,DCV,DX), others | Scan
StarTypeImageName | String value | Scan
StarTypeText | String value : Long Name (Orange Main Sequence..) localised | Scan
SubCategory | String value | CodexEntry
SubCategory_Localised | String value | CodexEntry
SudarskyGasGiant | Boolean value, 1 = true, 0 = false | Scan
SyncedEDSM | Synced to EDSM, 1 = yes, 0 = not | All
System | String value | CodexEntry
SystemAddress | Integer value : Internal Frontier ID, is empty for older scans | Scan, SAASignalsFound, FSSBodySignals, CodexEntry, ScanOrganic
Terraformable | Boolean value, 1 = true, 0 = false | Scan
TerraformState | String value : Empty, Terraformable, Terraformed, Terraforming | Scan
Traits.Count | Integer value : Count of items. Use <name>[index, 1..N].itemname for particular item | Array Count
Traits[].Length | Integer value | CodexEntry
Volcanism | String value | Scan
VolcanismID | Enumeration: Unknown, None, Water_Magma, Sulphur_Dioxide_Magma, Ammonia_Magma, Methane_Magma, Nitrogen_Magma, Silicate_Magma, Metallic_Magma, Water_Geysers, Carbon_Dioxide_Geysers, Ammonia_Geysers, Methane_Geysers, Nitrogen_Geysers, Helium_Geysers, Silicate_Vapour_Geysers, Rocky_Magma,  | Scan
VolcanismProperty | Enumeration: None, Minor, Major | Scan
VoucherAmount | Integer value | CodexEntry
WasDiscovered | Boolean value, 1 = true, 0 = false | Scan
WasMapped | Boolean value, 1 = true, 0 = false | Scan
WaterGiant | Boolean value, 1 = true, 0 = false | Scan
WaterWorld | Boolean value, 1 = true, 0 = false | Scan
