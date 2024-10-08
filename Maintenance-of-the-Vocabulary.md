This page is dedicated to the procedures used to maintain the vocabulary.

# Vocabulary Definitions
The vocabulary and its definitions is located [here](https://github.com/D-WIS/DDHub-Semantic-Interoperability/tree/main/docs/vocabulary_development/definitions).

The vocabulary is decomposed in several files related to a specific topic like:
* ADCS
* AdvisorySystemAdvice
* ContextualData
* DataDependencies
* DataFlow
* DataProviders
* DataTransmission
* DataValidity
* DrillingDataSemantics
* _DrillingEquipment_
* DrillingIncident
* DrillingLimit
* DrillingObjective
* DrillingProcedure
* DWISSemantics
* EndPoints
* Hydraulics
* _MeasurableQuantityTypes_
* MechanicalModel
* Mechanics
* Model
* PhysicalLocation
* Quantities
* _QuantityTypes_
* SignalPrototypes
* TimeManagement
* Uncertainty
* _UnitTypes_

The files in italic are actually automatically generated from other sources. For instance, _DrillingEquipment_ is generated from `DrillingEquipment.xls` while _QuantityTypes_, _MeasurableQuantityTypes_ and _UnitTypes_ are generated from the content the quantities and units defined in [`https://github.com/Open-Source-Drilling-Community/UnitConversion`](https://github.com/Open-Source-Drilling-Community/UnitConversion). 

If you edit one of the files in non-italic and commit and push to github, then a series of actions are triggered that generate an expanded documentation and update the [d-wis.org](https://d-wis.org/) web site. The actions can be found here: [`https://github.com/D-WIS/DDHub-Semantic-Interoperability/actions`](https://github.com/D-WIS/DDHub-Semantic-Interoperability/actions).

The formatted vocabulary can be found here: [`https://github.com/D-WIS/DDHub-Semantic-Interoperability/tree/main/docs/vocabulary_development/auto-generated/md/definition-files`](https://github.com/D-WIS/DDHub-Semantic-Interoperability/tree/main/docs/vocabulary_development/auto-generated/md/definition-files).

If new versions of the nugets `OSDC.UnitConversion.Conversion` and `OSDC.UnitConversion.Conversion.DrillingEngineering` shall be used, one need to update the referred nugets in the project [`DWIS.Vocabulary.Utils`](https://github.com/D-WIS/DDHub-Semantic-Interoperability/tree/main/src/DWIS-Vocabulary/DWIS-Vocabulary/VocabularyUtils) of the solution [`DWIS.Vocabulary`](https://github.com/D-WIS/DDHub-Semantic-Interoperability/blob/main/src/DWIS-Vocabulary/DWIS-Vocabulary/DWIS.Vocabulary.sln). After committing and pushing the update, then the actions are triggered and the modifications made in `OSDC.UnitConversion.Conversion` and `OSDC.UnitConversion.Conversion.DrillingEngineering` will be incorporated in the new version of the vocabulary.

The actions also generate a new version of the following nugets:
* [DWIS.Vocabulary.Development](https://www.nuget.org/packages/DWIS.Vocabulary.Development)
* [DWIS.Vocabulary.Utils](https://www.nuget.org/packages/DWIS.Vocabulary.Utils)
* [DWIS.Vocabulary.OWL](https://www.nuget.org/packages/DWIS.Vocabulary.OWL)
* [DWIS.Vocabulary.Schemas](https://www.nuget.org/packages/DWIS.Vocabulary.Schemas)
* [DWIS.Vocabulary.Standard](https://www.nuget.org/packages/DWIS.Vocabulary.Standard)

If the vocabulary modifications are to be used in semantic definitions written as attributes in .Net code, one shall also update the nuget versions of `DWIS.Vocabulary.Schemas` in [`https://github.com/D-WIS/DDHub-DSID-WP2-Common/tree/main/src/DWIS.Vocabulary.OPCUA/DWIS.Client.ReferenceImplementation`](https://github.com/D-WIS/DDHub-DSID-WP2-Common/tree/main/src/DWIS.Vocabulary.OPCUA/DWIS.Client.ReferenceImplementation) and then update the nuget version of `DWIS.Client.ReferenceImplementation` in [`https://github.com/Open-Source-Drilling-Community/DotNetLibraries/tree/main/OSDC.DotnetLibraries.General/OSDC.DotnetLibraries.Drilling.DrillingProperties`](https://github.com/Open-Source-Drilling-Community/DotNetLibraries/tree/main/OSDC.DotnetLibraries.General/OSDC.DotnetLibraries.Drilling.DrillingProperties).



