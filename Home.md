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

### EntitySet Definition

```
EntityType: DefinitionBaseEntity
```

| Name | Type | Nullable | Key |
| - | - | - | - |
| UUID | Edm.String | false | **True** |
| modificationDate | Edm.DateTime | false | False |
| modificationDateSpecified | Edm.Boolean | false | False |
| name | Edm.String | true | False |
| namespaceId | Edm.String | true | False |
| ownerId | Edm.String | true | False |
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

### EntitySet Definition

```
EntityType: EntityTypeDefinitionEntity_x0060_1_x005B_DoxisPlugin.Entities.Definitions.RecordAttributeReferenceEntity_x005D_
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

### EntitySet Definition

```
EntityType: EntityTypeDefinitionEntity_x0060_1_x005B_DoxisPlugin.Entities.Definitions.DocumentAttributeReferenceEntity_x005D_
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
`06/07/2019 11:32:28: Generated on DESKTOP-68BI5MR`