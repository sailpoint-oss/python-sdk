---
id: machine-identity-dto-owners-primary-identity
title: MachineIdentityDtoOwnersPrimaryIdentity
pagination_label: MachineIdentityDtoOwnersPrimaryIdentity
sidebar_label: MachineIdentityDtoOwnersPrimaryIdentity
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'MachineIdentityDtoOwnersPrimaryIdentity', 'MachineIdentityDtoOwnersPrimaryIdentity'] 
slug: /tools/sdk/python/machine-identities/models/machine-identity-dto-owners-primary-identity
tags: ['SDK', 'Software Development Kit', 'MachineIdentityDtoOwnersPrimaryIdentity', 'MachineIdentityDtoOwnersPrimaryIdentity']
---

# MachineIdentityDtoOwnersPrimaryIdentity

Defines the identity which is selected as the primary owner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **DtoType** |  | [optional] 
**id** | **str** | ID of the object to which this reference applies | [optional] 
**name** | **str** | Human-readable display name of the object to which this reference applies | [optional] 
}

## Example

```python
from sailpoint.machine_identities.models.machine_identity_dto_owners_primary_identity import MachineIdentityDtoOwnersPrimaryIdentity

machine_identity_dto_owners_primary_identity = MachineIdentityDtoOwnersPrimaryIdentity(
type='IDENTITY',
id='2c91808568c529c60168cca6f90c1313',
name='William Wilson'
)

```
[[Back to top]](#) 

