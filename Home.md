---

### EntitySet Definition

```
EntityType: LocationEntity

| Name | Type | Nullable | Key |
| - | - | - | - |
| VaultName | Edm.String | false | **True** |
| VaultServer | Edm.String | false | **True** |
| ClientName | Edm.String | true | False |
---

### DefinitionBaseEntity - EntitySet Definition

```
EntityType: ContentRepositoryDefinitionEntity
EntitySet: DefinitionBaseEntity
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

### EntitySet Definition

```
EntityType: DefinitionBaseEntity

| Name | Type | Nullable | Key |
| - | - | - | - |
| UUID | Edm.String | false | **True** |
| modificationDate | Edm.DateTime | false | False |
| modificationDateSpecified | Edm.Boolean | false | False |
| name | Edm.String | true | False |
| namespaceId | Edm.String | true | False |
| ownerId | Edm.String | true | False |
---

### AttributeEntity - EntitySet Definition

```
EntityType: AttributeReferenceEntity
EntitySet: AttributeEntity
```

| Name | Type | Nullable | Key |
| - | - | - | - |
| mandatory | Edm.Boolean | false | False |
| readonly | Edm.Boolean | false | False |
---

### AttributeReferenceEntity - EntitySet Definition

```
EntityType: RecordAttributeReferenceEntity
EntitySet: AttributeReferenceEntity
```

No properties
---

### AttributeReferenceEntity - EntitySet Definition

```
EntityType: DocumentAttributeReferenceEntity
EntitySet: AttributeReferenceEntity
```

No properties
---

### RecordAttributeReferenceEntity_x005D_ - EntitySet Definition

```
EntityType: RecordDefinitionEntity
EntitySet: RecordAttributeReferenceEntity_x005D_
```

| Name | Type | Nullable | Key |
| - | - | - | - |
| compoundStructureDefinitionUUID | Edm.String | true | False |
---

### DefinitionBaseEntity - EntitySet Definition

```
EntityType: EntityTypeDefinitionEntity_x0060_1_x005B_DoxisPlugin.Entities.Definitions.RecordAttributeReferenceEntity_x005D_
EntitySet: DefinitionBaseEntity
```

| Name | Type | Nullable | Key |
| - | - | - | - |
| allowedTargetObjectTypeUUIDs | Edm.String | true | False |
| allowedTargetRepositorieUUIDs | Edm.String | true | False |
| associatedPrimaryObjectParentTypeUUID | Edm.String | true | False |
| atomic | Edm.Boolean | false | False |
| automaticallyEstablishPrimaryParentConnection | Edm.Boolean | false | False |
| creatorIsOwner | Edm.Boolean | false | False |
| defaultContentRepositoryUUID | Edm.String | true | False |
| final | Edm.Boolean | false | False |
| inheritedPermissionBehaviour | Edm.String | true | False |
| inheritedPermissionBehaviourSpecified | Edm.Boolean | false | False |
| inheritRetentionFromPrimaryParentObject | Edm.String | true | False |
| inheritRetentionFromPrimaryParentObjectSpecified | Edm.Boolean | false | False |
| instancesAreVersioned | Edm.Boolean | false | False |
| minimalLifecycleState | Edm.String | true | False |
| minimalLifecycleStateSpecified | Edm.Boolean | false | False |
| parentUUID | Edm.String | true | False |
| reductionOfMinimalLifecycleStateAllowed | Edm.Boolean | false | False |
| requiresRelationshipForParent | Edm.Boolean | false | False |
| schemaMetaType | Edm.String | true | False |
| schemaMetaTypeSpecified | Edm.Boolean | false | False |
| userIdForInformationObjectOwner | Edm.String | true | False |
---

### DocumentAttributeReferenceEntity_x005D_ - EntitySet Definition

```
EntityType: DocumentDefinitionEntity
EntitySet: DocumentAttributeReferenceEntity_x005D_
```

| Name | Type | Nullable | Key |
| - | - | - | - |
| allowedMimeTypes | Edm.String | true | False |
| allowsUpdateMimeType | Edm.Boolean | false | False |
| mixedMimetypeMode | Edm.String | true | False |
| mixedMimetypeModeSpecified | Edm.Boolean | false | False |
---

### DefinitionBaseEntity - EntitySet Definition

```
EntityType: EntityTypeDefinitionEntity_x0060_1_x005B_DoxisPlugin.Entities.Definitions.DocumentAttributeReferenceEntity_x005D_
EntitySet: DefinitionBaseEntity
```

| Name | Type | Nullable | Key |
| - | - | - | - |
| allowedTargetObjectTypeUUIDs | Edm.String | true | False |
| allowedTargetRepositorieUUIDs | Edm.String | true | False |
| associatedPrimaryObjectParentTypeUUID | Edm.String | true | False |
| atomic | Edm.Boolean | false | False |
| automaticallyEstablishPrimaryParentConnection | Edm.Boolean | false | False |
| creatorIsOwner | Edm.Boolean | false | False |
| defaultContentRepositoryUUID | Edm.String | true | False |
| final | Edm.Boolean | false | False |
| inheritedPermissionBehaviour | Edm.String | true | False |
| inheritedPermissionBehaviourSpecified | Edm.Boolean | false | False |
| inheritRetentionFromPrimaryParentObject | Edm.String | true | False |
| inheritRetentionFromPrimaryParentObjectSpecified | Edm.Boolean | false | False |
| instancesAreVersioned | Edm.Boolean | false | False |
| minimalLifecycleState | Edm.String | true | False |
| minimalLifecycleStateSpecified | Edm.Boolean | false | False |
| parentUUID | Edm.String | true | False |
| reductionOfMinimalLifecycleStateAllowed | Edm.Boolean | false | False |
| requiresRelationshipForParent | Edm.Boolean | false | False |
| schemaMetaType | Edm.String | true | False |
| schemaMetaTypeSpecified | Edm.Boolean | false | False |
| userIdForInformationObjectOwner | Edm.String | true | False |
---

### DefinitionBaseEntity - EntitySet Definition

```
EntityType: StructureDefinitonEntity
EntitySet: DefinitionBaseEntity
```

| Name | Type | Nullable | Key |
| - | - | - | - |
| compoundSchemaMetaType | Edm.String | true | False |
| compoundSchemaMetaTypeSpecified | Edm.Boolean | false | False |
---

### DefinitionBaseEntity - EntitySet Definition

```
EntityType: StructureDefinitonVersionEntity
EntitySet: DefinitionBaseEntity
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

### DefinitionBaseEntity - EntitySet Definition

```
EntityType: FolderNodeEntity
EntitySet: DefinitionBaseEntity
```

| Name | Type | Nullable | Key |
| - | - | - | - |
| nodeMetaType | Edm.String | true | False |
| folderNodeTypeUUID | Edm.String | true | False |
---

### EntitySet Definition

```
EntityType: AttributeEntity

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

### RecordEntity - EntitySet Definition

```
EntityType: ProductRecordClassEntity
EntitySet: RecordEntity
```

No properties
---

### DoxisBaseEntity - EntitySet Definition

```
EntityType: RecordEntity
EntitySet: DoxisBaseEntity
```

| Name | Type | Nullable | Key |
| - | - | - | - |
| CadCategory | Edm.String | true | False |
| CadSpecification | Edm.String | true | False |
| CadEntityMasterId | Edm.Int64 | false | False |
| CadEntityId | Edm.Int64 | false | False |
| CadDateModified | Edm.String | true | False |
| CadSpecificationGerman | Edm.String | true | False |
| CadRevision | Edm.String | true | False |
| CadPartNumber | Edm.String | true | False |
| CadTitle | Edm.String | true | False |
| CadTitleGerman | Edm.String | true | False |
| CadMaterial | Edm.String | true | False |
| CadIdentNumber | Edm.String | true | False |
| CadDescription | Edm.String | true | False |
| CadFileName | Edm.String | true | False |
| CadState | Edm.String | true | False |
| cadReferenceNumber | Edm.String | true | False |
| FolderNodeUuid | Edm.String | true | False |
---

### EntitySet Definition

```
EntityType: DoxisBaseEntity

| Name | Type | Nullable | Key |
| - | - | - | - |
| UUID | Edm.String | false | **True** |
| ClassUuid | Edm.String | true | False |
---

### DocumentEntity - EntitySet Definition

```
EntityType: ProductDocClassEntity
EntitySet: DocumentEntity
```

No properties
---

### DoxisBaseStreamableEntity - EntitySet Definition

```
EntityType: DocumentEntity
EntitySet: DoxisBaseStreamableEntity
```

| Name | Type | Nullable | Key |
| - | - | - | - |
| CadEntityMasterId | Edm.Int64 | false | False |
| CadEntityId | Edm.Int64 | false | False |
| CadCategory | Edm.String | true | False |
| CadState | Edm.String | true | False |
| CadRevision | Edm.String | true | False |
| CadTitle | Edm.String | true | False |
| CadTitleGerman | Edm.String | true | False |
| CadDateModified | Edm.String | true | False |
| CadMaterial | Edm.String | true | False |
| CadIdentNumber | Edm.String | true | False |
| CadDescription | Edm.String | true | False |
| CadSpecification | Edm.String | true | False |
| CadSpecificationGerman | Edm.String | true | False |
| CadFileName | Edm.String | true | False |
| customerOrderNo | Edm.String | true | False |
| inquiryNo | Edm.String | true | False |
| orderNo | Edm.String | true | False |
| offerNo | Edm.String | true | False |
| CadPartNumber | Edm.String | true | False |
| cadReferenceNumber | Edm.String | true | False |
| cadOrigin | Edm.String | true | False |
| RecordUuid | Edm.String | true | False |
| clientName | Edm.String | true | False |
| documentType | Edm.String | true | False |
---

### EntitySet Definition

```
EntityType: DoxisBaseStreamableEntity

| Name | Type | Nullable | Key |
| - | - | - | - |
| UUID | Edm.String | false | **True** |
| ClassUuid | Edm.String | true | False |
| FileName | Edm.String | true | False |
---

### DocumentEntity - EntitySet Definition

```
EntityType: ProductStandardDocClass
EntitySet: DocumentEntity
```

No properties
---
`06/06/2019 14:31:50: Generated on DESKTOP-68BI5MR`