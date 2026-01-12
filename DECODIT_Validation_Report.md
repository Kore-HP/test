# DECODIT Data Model Validation Report

**Generated:** 2026-01-07 13:37:53
**Model File:** `decodit_ontological_model.html`

---

## Executive Summary

| Metric | Value |
|--------|-------|
| **Total Entities** | 50 |
| **Temporal Relations** | 15 |
| **Total Attributes** | 440 |
| **Cross-Domain References** | 9 |
| **Entities with Audit Fields** | 17 |
| **Validation Errors** | 0 |
| **Validation Warnings** | 11 |
| **Informational Notes** | 10 |

### Validation Status

✅ **PASSED** - No critical errors found

---

## 📊 Visual Data Model Diagrams

### Complete Domain Overview

```mermaid
flowchart TB
    subgraph CORE["🎯 CORE Domain"]
        OD[OntologicalDomain]
    end
    
    subgraph FINANCE["💰 Finance Domain"]
        FP[Project]
        FC[Citizen]
        FCA[CitizenAssessment]
        FRP[RenovationProject]
        FRA[RenovationAssessment]
    end
    
    subgraph BRICK["🏗️ Brick Domain"]
        BS[Site]
        BB[Building]
        BST[Storey]
        BA[Apartment]
        BSP[Space]
        BE[Equipment]
        BPT[Point]
        BW[Wall]
        BR[Roof]
        BSL[Slab]
        BD[Door]
        BWN[Window]
    end
    
    subgraph CDT["📈 CDT Domain"]
        CS[Scenario]
        CK[Kpi]
        CKT[KpiTimeseries]
        CF[FileInformation]
    end
    
    subgraph SAREF["📡 SAREF Domain"]
        SD[Device]
    end
    
    subgraph SOSA["🌡️ SOSA Domain"]
        SS[Sensor]
    end
    
    subgraph REC["🏠 REC Domain"]
        RRA[RealEstateAsset]
        REA[EnergyAsset]
    end
    
    %% Cross-domain relationships
    FRP -.->|renovates| BB
    FRP -.->|renovates| BA
    FRP -.->|evaluates| CS
    BB -.->|has scenario| CS
    RRA -.->|links| BB
    RRA -.->|links| BS
    REA -.->|links| BE
    BE -.->|uses| SD
    SS -.->|hosted on| SD
```

### Finance Domain Entity Relationships

```mermaid
erDiagram
    Project ||--o{ ProjectCitizenRelation : "has stakeholders"
    Citizen ||--o{ ProjectCitizenRelation : "participates in"
    Citizen ||--o{ CitizenAssessment : "assessed by"
    
    RenovationProject ||--o{ RenovationProjectBuildingRelation : "targets"
    RenovationProject ||--o{ RenovationProjectApartmentRelation : "targets"
    RenovationProject ||--o{ RenovationScenarioRelation : "evaluates"
    RenovationProject ||--o{ RenovationAssessment : "assessed by"
    
    Project {
        UUID projectId PK
        String projectName
        ProjectTypeEnum projectType
        ProjectStatusEnum projectStatus
        Double totalBudget
        Date startDate
        Date endDate
    }
    
    Citizen {
        UUID citizenId PK
        String firstName
        String lastName
        String email
        CitizenRoleEnum role
        Double incomeYearlyEuro
        Integer creditScore
        KYCStatusEnum kycStatus
    }
    
    RenovationProject {
        UUID renovationId PK
        String projectName
        RenovationTypeEnum renovationType
        Double estimatedCost
        Double expectedSavings
        Double co2Reduction
        FundingStatusEnum fundingStatus
    }
    
    ProjectCitizenRelation {
        UUID relationId PK
        UUID projectId FK
        UUID citizenId FK
        DateTime validFrom
        DateTime validTo
        Boolean isActive
        StakeholderRoleEnum role
    }
```

### Brick Domain - Building Hierarchy

```mermaid
erDiagram
    Site ||--o{ SiteBuildingRelation : contains
    Building ||--o{ SiteBuildingRelation : "located in"
    Building ||--o{ BuildingStoreyRelation : contains
    Storey ||--o{ BuildingStoreyRelation : "part of"
    Storey ||--o{ StoreyApartmentRelation : contains
    Storey ||--o{ StoreySpaceRelation : contains
    Apartment ||--o{ StoreyApartmentRelation : "located on"
    Space ||--o{ StoreySpaceRelation : "located on"
    Apartment ||--o{ ApartmentSpaceRelation : contains
    Space ||--o{ ApartmentSpaceRelation : "part of"
    Apartment ||--o{ ApartmentEquipmentRelation : has
    Equipment ||--o{ ApartmentEquipmentRelation : "installed in"
    Equipment ||--o{ EquipmentPointRelation : has
    Point ||--o{ EquipmentPointRelation : "belongs to"
    
    Site {
        UUID siteId PK
        String siteName
        Address address
        GeoLocation coordinates
        SiteTypeEnum siteType
        Double totalArea
    }
    
    Building {
        UUID buildingId PK
        String buildingName
        BuildingTypeEnum buildingType
        Integer yearBuilt
        Double totalArea
        EnergyClassEnum energyClass
    }
    
    Storey {
        UUID storeyId PK
        String storeyName
        Integer floor
        Double height
        StoreyTypeEnum storeyType
    }
    
    Apartment {
        UUID apartmentId PK
        String apartmentNumber
        ApartmentTypeEnum apartmentType
        Integer bedrooms
        Double area
    }
    
    Space {
        UUID spaceId PK
        String spaceName
        SpaceTypeEnum spaceType
        Double area
        SpaceFunctionEnum function
    }
    
    Equipment {
        UUID equipmentId PK
        String equipmentName
        EquipmentTypeEnum equipmentType
        StatusEnum operationalStatus
        Double powerRating
    }
```

### Cross-Domain Relationships (Temporal)

```mermaid
erDiagram
    RenovationProject ||--o{ RenovationProjectBuildingRelation : targets
    Building ||--o{ RenovationProjectBuildingRelation : receives
    RenovationProject ||--o{ RenovationScenarioRelation : evaluates
    Scenario ||--o{ RenovationScenarioRelation : "evaluated by"
    Building ||--o{ BuildingScenarioRelation : has
    Scenario ||--o{ BuildingScenarioRelation : "applies to"
    RealEstateAsset ||--o{ AssetBuildingRelation : links
    Building ||--o{ AssetBuildingRelation : "linked from"
    RealEstateAsset ||--o{ AssetSiteRelation : links
    Site ||--o{ AssetSiteRelation : "linked from"
    EnergyAsset ||--o{ EnergyAssetEquipmentRelation : links
    Equipment ||--o{ EnergyAssetEquipmentRelation : "linked from"
    
    RenovationProjectBuildingRelation {
        UUID relationId PK
        UUID renovationId FK
        UUID buildingId FK
        String relationType
        DateTime validFrom
        DateTime validTo
        Boolean isActive
    }
    
    BuildingScenarioRelation {
        UUID relationId PK
        UUID buildingId FK
        UUID scenarioId FK
        String relationType
        DateTime validFrom
        DateTime validTo
        Boolean isActive
    }
    
    AssetBuildingRelation {
        UUID relationId PK
        UUID assetId FK
        UUID buildingId FK
        String relationType
        DateTime validFrom
        DateTime validTo
        Boolean isActive
    }
```

### IoT & Sensor Domain

```mermaid
erDiagram
    Device ||--o{ Sensor : "hosts"
    Device ||--o{ Equipment : "linked to"
    Sensor {
        UUID sensorId PK
        UUID deviceRef FK
        String sensorName
        SensorTypeEnum sensorType
        Double accuracy
        Double samplingRate
        String unit
    }
    
    Device {
        UUID deviceId PK
        String deviceName
        String serialNumber
        String manufacturer
        DeviceCategoryEnum deviceCategory
        DeviceStateEnum currentState
        ProtocolEnum communicationProtocol
        DateTime lastSeen
    }
    
    Equipment {
        UUID equipmentId PK
        UUID deviceRef FK
        String equipmentName
        EquipmentTypeEnum equipmentType
        SystemTypeEnum systemType
        StatusEnum operationalStatus
    }
```

### Temporal Relation Pattern

```mermaid
sequenceDiagram
    participant Entity1 as Source Entity
    participant TR as Temporal Relation
    participant Entity2 as Target Entity
    
    Note over TR: validFrom, validTo, isActive
    
    Entity1->>TR: Creates relation (isActive=true)
    TR->>Entity2: Links to target
    
    Note over TR: Time passes...
    
    Entity1->>TR: Update relation (validTo=now, isActive=false)
    Entity1->>TR: Create new relation (validFrom=now, isActive=true)
    TR->>Entity2: New link version
    
    Note over TR: Full history preserved
```

---

## Domain Statistics

| Domain | Entity Count |
|--------|-------------|
| Brick | 20 |
| CDT | 4 |
| CORE | 1 |
| Finance | 9 |
| REC | 5 |
| SAREF | 1 |
| SOSA | 1 |
| UNKNOWN | 9 |

---

## Validation Results

### ❌ Errors (Must Fix)

None - All critical validations passed! ✅

### ⚠️ Warnings (Should Review)

- **OntologicalDomain**: Missing primary key (UUID field ending with "Id")
- **Address**: Missing primary key (UUID field ending with "Id")
- **GeoLocation**: Missing primary key (UUID field ending with "Id")
- **NumericRange**: Missing primary key (UUID field ending with "Id")
- **ThermalZone**: Missing primary key (UUID field ending with "Id")
- **IoTProfile**: Missing primary key (UUID field ending with "Id")
- **TaxInfo**: Missing primary key (UUID field ending with "Id")
- **OwnershipInfo**: Missing primary key (UUID field ending with "Id")
- **WarrantyInfo**: Missing primary key (UUID field ending with "Id")
- **QualityInfo**: Missing primary key (UUID field ending with "Id")
- **GLOBAL**: Complex type referenced but not defined: KYCStatus

> **Note:** The warnings for complex types (Address, GeoLocation, etc.) are expected. These are **value objects**, not entities, and do not require primary keys.

### ℹ️ Informational Notes

- **Address**: Entity does not use DOMAIN::EntityName convention
- **GeoLocation**: Entity does not use DOMAIN::EntityName convention
- **NumericRange**: Entity does not use DOMAIN::EntityName convention
- **ThermalZone**: Entity does not use DOMAIN::EntityName convention
- **IoTProfile**: Entity does not use DOMAIN::EntityName convention
- **TaxInfo**: Entity does not use DOMAIN::EntityName convention
- **OwnershipInfo**: Entity does not use DOMAIN::EntityName convention
- **WarrantyInfo**: Entity does not use DOMAIN::EntityName convention
- **QualityInfo**: Entity does not use DOMAIN::EntityName convention
- **GLOBAL**: Enum type defined but not referenced: KYCStatusEnum

---

## Entity Catalog

### Brick Domain

- **Brick::Apartment** (10 attributes)
- 🔄 **Brick::ApartmentEquipmentRelation** (8 attributes)
- 🔄 **Brick::ApartmentSpaceRelation** (8 attributes)
- **Brick::Building** (9 attributes)
- 🔄 **Brick::BuildingScenarioRelation** (10 attributes)
- 🔄 **Brick::BuildingStoreyRelation** (8 attributes)
- **Brick::Door** (11 attributes)
- **Brick::Equipment** (9 attributes)
- 🔄 **Brick::EquipmentPointRelation** (8 attributes)
- **Brick::Point** (9 attributes)
- **Brick::Roof** (11 attributes)
- **Brick::Site** (10 attributes)
- 🔄 **Brick::SiteBuildingRelation** (8 attributes)
- **Brick::Slab** (11 attributes)
- **Brick::Space** (9 attributes)
- **Brick::Storey** (9 attributes)
- 🔄 **Brick::StoreyApartmentRelation** (8 attributes)
- 🔄 **Brick::StoreySpaceRelation** (8 attributes)
- **Brick::Wall** (11 attributes)
- **Brick::Window** (11 attributes)

### CDT Domain

- **CDT::FileInformation** (5 attributes)
- **CDT::Kpi** (7 attributes)
- **CDT::KpiTimeseries** (7 attributes)
- **CDT::Scenario** (10 attributes)

### CORE Domain

- **OntologicalDomain** (9 attributes)

### Finance Domain

- **Finance::Citizen** (21 attributes)
- **Finance::CitizenAssessment** (9 attributes)
- **Finance::Project** (11 attributes)
- 🔄 **Finance::ProjectCitizenRelation** (10 attributes)
- **Finance::RenovationAssessment** (10 attributes)
- **Finance::RenovationProject** (18 attributes)
- 🔄 **Finance::RenovationProjectApartmentRelation** (10 attributes)
- 🔄 **Finance::RenovationProjectBuildingRelation** (10 attributes)
- 🔄 **Finance::RenovationScenarioRelation** (9 attributes)

### REC Domain

- 🔄 **REC::AssetBuildingRelation** (9 attributes)
- 🔄 **REC::AssetSiteRelation** (9 attributes)
- **REC::EnergyAsset** (11 attributes)
- 🔄 **REC::EnergyAssetEquipmentRelation** (9 attributes)
- **REC::RealEstateAsset** (10 attributes)

### SAREF Domain

- **SAREF::Device** (16 attributes)

### SOSA Domain

- **SOSA::Sensor** (13 attributes)

### UNKNOWN Domain

- **Address** (4 attributes)
- **GeoLocation** (2 attributes)
- **IoTProfile** (3 attributes)
- **NumericRange** (3 attributes)
- **OwnershipInfo** (4 attributes)
- **QualityInfo** (3 attributes)
- **TaxInfo** (4 attributes)
- **ThermalZone** (4 attributes)
- **WarrantyInfo** (4 attributes)

---

## Cross-Domain Reference Map

| Source Entity | Attribute | Target Entity |
|--------------|-----------|---------------|
| Brick::ApartmentEquipmentRelation | apartmentId | Brick::Apartment |
| Brick::ApartmentEquipmentRelation | equipmentId | Brick::Equipment |
| Brick::ApartmentSpaceRelation | apartmentId | Brick::Apartment |
| Brick::ApartmentSpaceRelation | spaceId | Brick::Space |
| Brick::BuildingScenarioRelation | buildingId | Brick::Building |
| Brick::BuildingScenarioRelation | scenarioId | CDT::Scenario |
| Brick::BuildingStoreyRelation | buildingId | Brick::Building |
| Brick::BuildingStoreyRelation | storeyId | Brick::Storey |
| Brick::Door | wallRef | Brick::Wall |
| Brick::Equipment | deviceRef | SAREF::Device |
| Brick::EquipmentPointRelation | equipmentId | Brick::Equipment |
| Brick::EquipmentPointRelation | pointId | Brick::Point |
| Brick::Roof | spaceRef | Brick::Space |
| Brick::SiteBuildingRelation | siteId | Brick::Site |
| Brick::SiteBuildingRelation | buildingId | Brick::Building |
| Brick::Slab | spaceRef | Brick::Space |
| Brick::StoreyApartmentRelation | storeyId | Brick::Storey |
| Brick::StoreyApartmentRelation | apartmentId | Brick::Apartment |
| Brick::StoreySpaceRelation | storeyId | Brick::Storey |
| Brick::StoreySpaceRelation | spaceId | Brick::Space |
| Brick::Wall | spaceRef | Brick::Space |
| Brick::Window | wallRef | Brick::Wall |
| CDT::FileInformation | scenarioId | CDT::Scenario |
| CDT::Kpi | scenarioId | CDT::Scenario |
| CDT::KpiTimeseries | scenarioId | CDT::Scenario |
| Finance::CitizenAssessment | citizenId | Finance::Citizen |
| Finance::ProjectCitizenRelation | projectId | Finance::Project |
| Finance::ProjectCitizenRelation | citizenId | Finance::Citizen |
| Finance::RenovationAssessment | renovationId | Finance::RenovationProject |
| Finance::RenovationProjectApartmentRelation | renovationId | Finance::RenovationProject |
| Finance::RenovationProjectApartmentRelation | apartmentId | Brick::Apartment |
| Finance::RenovationProjectBuildingRelation | renovationId | Finance::RenovationProject |
| Finance::RenovationProjectBuildingRelation | buildingId | Brick::Building |
| Finance::RenovationScenarioRelation | renovationId | Finance::RenovationProject |
| Finance::RenovationScenarioRelation | scenarioId | CDT::Scenario |
| REC::AssetBuildingRelation | assetId | REC::RealEstateAsset |
| REC::AssetBuildingRelation | buildingId | Brick::Building |
| REC::AssetSiteRelation | assetId | REC::RealEstateAsset |
| REC::AssetSiteRelation | siteId | Brick::Site |
| REC::EnergyAssetEquipmentRelation | energyAssetId | REC::EnergyAsset |
| REC::EnergyAssetEquipmentRelation | equipmentId | Brick::Equipment |
| SOSA::Sensor | deviceRef | SAREF::Device |

---

## Temporal Relations Summary

| Relation | From Entity | To Entity | Relation Type |
|----------|-------------|-----------|---------------|
| Brick::ApartmentEquipmentRelation | Brick::Apartment | Brick::Equipment | "APARTMENT_CONTAINS_EQUIPMENT" |
| Brick::ApartmentSpaceRelation | Brick::Apartment | Brick::Space | "APARTMENT_CONTAINS_SPACE" |
| Brick::BuildingScenarioRelation | Brick::Building | CDT::Scenario | "BUILDING_HAS_SCENARIO" |
| Brick::BuildingStoreyRelation | Brick::Building | Brick::Storey | "BUILDING_CONTAINS_STOREY" |
| Brick::EquipmentPointRelation | Brick::Equipment | Brick::Point | "EQUIPMENT_CONTAINS_POINT" |
| Brick::SiteBuildingRelation | Brick::Site | Brick::Building | "SITE_CONTAINS_BUILDING" |
| Brick::StoreyApartmentRelation | Brick::Storey | Brick::Apartment | "STOREY_CONTAINS_APARTMENT" |
| Brick::StoreySpaceRelation | Brick::Storey | Brick::Space | "STOREY_CONTAINS_SPACE" |
| Finance::ProjectCitizenRelation | Finance::Project | Finance::Citizen | "PROJECT_HAS_STAKEHOLDER" |
| Finance::RenovationProjectApartmentRelation | Finance::RenovationProject | Brick::Apartment | "RENOVATION_LINKS_APARTMENT" |
| Finance::RenovationProjectBuildingRelation | Finance::RenovationProject | Brick::Building | "RENOVATION_LINKS_BUILDING" |
| Finance::RenovationScenarioRelation | Finance::RenovationProject | CDT::Scenario | "RENOVATION_EVALUATES_SCENARIO" |
| REC::AssetBuildingRelation | REC::RealEstateAsset | Brick::Building | "ASSET_LINKS_BUILDING" |
| REC::AssetSiteRelation | REC::RealEstateAsset | Brick::Site | "ASSET_LINKS_SITE" |
| REC::EnergyAssetEquipmentRelation | REC::EnergyAsset | Brick::Equipment | "ENERGY_ASSET_LINKS_EQUIPMENT" |

---

## Enum Definitions Status

### Defined Enums in Catalog

- ✅ AccessLevelEnum
- ✅ AccessMethodEnum
- ✅ AffordabilityStatusEnum
- ✅ ApartmentTypeEnum
- ✅ BuildingTypeEnum
- ✅ BuildingUseEnum
- ✅ CitizenRoleEnum
- ✅ CreditHorizonEnum
- ✅ DeviceCategoryEnum
- ✅ DeviceStateEnum
- ✅ DomainEnum
- ✅ EnergyAssetTypeEnum
- ✅ EnergyClassEnum
- ✅ EnergySourceEnum
- ✅ EquipmentTypeEnum
- ✅ FileTypeEnum
- ✅ FinancialRiskClassEnum
- ✅ FundingStatusEnum
- ✅ KYCStatusEnum
- ✅ LifecycleEnum
- ✅ NetworkStatusEnum
- ✅ OccupancyTypeEnum
- ✅ PhaseEnum
- ✅ PointFunctionEnum
- ✅ PointTypeEnum
- ✅ ProjectStatusEnum
- ✅ ProjectTypeEnum
- ✅ ProtocolEnum
- ✅ RealEstateTypeEnum
- ✅ RenovationTypeEnum
- ✅ ScenarioTypeEnum
- ✅ SensorTypeEnum
- ✅ SiteTypeEnum
- ✅ SpaceFunctionEnum
- ✅ SpaceTypeEnum
- ✅ StakeholderRoleEnum
- ✅ StatusEnum
- ✅ StoreyTypeEnum
- ✅ SystemTypeEnum
- ✅ UsageEnum

---

## Complex Type Definitions Status

### Defined Complex Types in Catalog

- ✅ Address
- ✅ GeoLocation
- ✅ IoTProfile
- ✅ NumericRange
- ✅ OwnershipInfo
- ✅ QualityInfo
- ✅ TaxInfo
- ✅ ThermalZone
- ✅ WarrantyInfo

---

## Validation Layers Executed


| Layer | Description | Status |
|-------|-------------|--------|
| 1 | Schema Completeness | ✅ Executed |
| 2 | Cross-Domain Reference Integrity | ✅ Executed |
| 3 | Naming Convention Compliance | ✅ Executed |
| 4 | Temporal Model Consistency | ✅ Executed |
| 5 | Enum Type Completeness | ✅ Executed |
| 6 | Complex Type Completeness | ✅ Executed |
| 7 | Duplicate Entity Detection | ✅ Executed |

---

## 📎 Appendix: Mock Data Available

Sample mock data demonstrating this data model is available in:
- `mock_data/` - JSON sample datasets per domain
- `generate_mock_data.py` - Script to generate realistic test data

See the mock data files for example instances of all entities and their relationships.
