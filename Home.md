---

### Locations - EntitySet Definition

```
EntityType: LocationEntity
EntitySet: Locations

```

| Name | Type | Nullable | Key |
| - | - | - | - |
| VaultName | Edm.String | false | **True** |
| VaultServer | Edm.String | false | **True** |
| ClientName | Edm.String | true | False |
---

### ContentRepositoryDefinitions - EntitySet Definition

```
EntityType: ContentRepositoryDefinitionEntity
EntitySet: ContentRepositoryDefinitions

```

| Name | Type | Nullable | Key |
| - | - | - | - |
| aipActivated | Edm.String | true | False |
| aipActivatedSpecified | Edm.Boolean | false | False |
| internal | Edm.Boolean | false | False |
| attributeDefinitionUUIDs | Edm.String | true | False |
| cachingAllowed | Edm.Boolean | false | False |
| contentRepositoryMetaType | Edm.String | true | False |
| contentRepositoryMetaTypeSpecified | Edm.Boolean | false | False |
| denyAgentTrigger | Edm.Boolean | false | False |
| denyObjectSubscriptions | Edm.Boolean | false | False |
| fulltextCountry | Edm.String | true | False |
| fulltextDocCount | Edm.String | true | False |
| fulltextDocCountSpecified | Edm.Boolean | false | False |
| fulltextEngine | Edm.String | true | False |
| fulltextEngineSpecified | Edm.Boolean | false | False |
| fulltextLanguage | Edm.String | true | False |
| fulltextLocaleCountry | Edm.String | true | False |
| fulltextLocaleLanguage | Edm.String | true | False |
| informationObjectTypeIds | Edm.String | true | False |
| logModificationsStatus | Edm.String | true | False |
| minCountOfReplications | Edm.Int32 | false | False |
| partitionIds | Edm.String | true | False |
| repositoryUUIDForPrimaryParentObjects | Edm.String | true | False |
| retentionMode | Edm.String | true | False |
| retentionModeSpecified | Edm.Boolean | false | False |
| shortName | Edm.String | true | False |
---

---

### RecordDefinitions - EntitySet Definition

```
EntityType: AttributeReferenceEntity
EntitySet: RecordDefinitions

```

| Name | Type | Nullable | Key |
| - | - | - | - |
| mandatory | Edm.Boolean | false | False |
| readonly | Edm.Boolean | false | False |
---

### RecordDefinitions - EntitySet Definition

```
EntityType: RecordAttributeReferenceEntity
EntitySet: RecordDefinitions

```

No properties
---

### DocumentDefinitions - EntitySet Definition

```
EntityType: DocumentAttributeReferenceEntity
EntitySet: DocumentDefinitions

```

No properties
---

### RecordDefinitions - EntitySet Definition

```
EntityType: RecordDefinitionEntity
EntitySet: RecordDefinitions

```

| Name | Type | Nullable | Key |
| - | - | - | - |
| compoundStructureDefinitionUUID | Edm.String | true | False |
---

---

### DocumentDefinitions - EntitySet Definition

```
EntityType: DocumentDefinitionEntity
EntitySet: DocumentDefinitions

```

| Name | Type | Nullable | Key |
| - | - | - | - |
| allowedMimeTypes | Edm.String | true | False |
| allowsUpdateMimeType | Edm.Boolean | false | False |
| mixedMimetypeMode | Edm.String | true | False |
| mixedMimetypeModeSpecified | Edm.Boolean | false | False |
---

---

### StructureDefinitons - EntitySet Definition

```
EntityType: StructureDefinitonEntity
EntitySet: StructureDefinitons

```

| Name | Type | Nullable | Key |
| - | - | - | - |
| compoundSchemaMetaType | Edm.String | true | False |
| compoundSchemaMetaTypeSpecified | Edm.Boolean | false | False |
---

### StructureVersionDefinitons - EntitySet Definition

```
EntityType: StructureDefinitonVersionEntity
EntitySet: StructureVersionDefinitons

```

| Name | Type | Nullable | Key |
| - | - | - | - |
| compoundSchemaMetaType | Edm.String | true | False |
| compoundSchemaMetaTypeSpecified | Edm.Boolean | false | False |
| folderNodesInitialized | Edm.Boolean | false | False |
| rootFolderNodeReferenceUUID | Edm.String | true | False |
| validFrom | Edm.DateTime | false | False |
| validFromSpecified | Edm.Boolean | false | False |
| validTo | Edm.DateTime | false | False |
| validToSpecified | Edm.Boolean | false | False |
| completeStructureModificationDate | Edm.DateTime | false | False |
| completeStructureModificationDateSpecified | Edm.Boolean | false | False |
| versionNumber | Edm.String | true | False |
---

### FolderNodes - EntitySet Definition

```
EntityType: FolderNodeEntity
EntitySet: FolderNodes

```

| Name | Type | Nullable | Key |
| - | - | - | - |
| nodeMetaType | Edm.String | true | False |
| folderNodeTypeUUID | Edm.String | true | False |
---

### AttributeDefintions - EntitySet Definition

```
EntityType: AttributeEntity
EntitySet: AttributeDefintions

```

| Name | Type | Nullable | Key |
| - | - | - | - |
| UUID | Edm.String | false | **True** |
| additionalItemType | Edm.String | true | False |
| additionalItemTypeSpecified | Edm.Boolean | false | False |
| attributeAuditRelevance | Edm.String | true | False |
| attributeAuditRelevanceSpecified | Edm.Boolean | false | False |
| attributeDataType | Edm.String | true | False |
| attributeDataTypeSpecified | Edm.Boolean | false | False |
| attributeScope | Edm.String | true | False |
| attributeScopeSpecified | Edm.Boolean | false | False |
| defaultValue | Edm.String | true | False |
| formatString | Edm.String | true | False |
| fulltextUsage | Edm.String | true | False |
| fulltextUsageSpecified | Edm.Boolean | false | False |
| length | Edm.Int32 | false | False |
| multivalueType | Edm.String | true | False |
| multivalueTypeSpecified | Edm.Boolean | false | False |
| protectionLevel | Edm.String | true | False |
| protectionLevelSpecified | Edm.Boolean | false | False |
| shortName | Edm.String | true | False |
| name | Edm.String | true | False |
| valueType | Edm.String | true | False |
---

### ProductRecordClasses - EntitySet Definition

```
EntityType: ProductRecordClassEntity
EntitySet: ProductRecordClasses

```

No properties
---

---

---

### ProductDocClasses - EntitySet Definition

```
EntityType: ProductDocClassEntity
EntitySet: ProductDocClasses

```

No properties
---

---

---

### ProductStandardDocClasses - EntitySet Definition

```
EntityType: ProductStandardDocClass
EntitySet: ProductStandardDocClasses

```

No properties
---
`06/11/2019 08:57:29: Generated on DESKTOP-68BI5MR`