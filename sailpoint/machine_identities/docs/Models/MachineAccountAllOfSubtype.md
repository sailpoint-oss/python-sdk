---
id: machine-account-all-of-subtype
title: MachineAccountAllOfSubtype
pagination_label: MachineAccountAllOfSubtype
sidebar_label: MachineAccountAllOfSubtype
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'MachineAccountAllOfSubtype', 'MachineAccountAllOfSubtype'] 
slug: /tools/sdk/python/machine-identities/models/machine-account-all-of-subtype
tags: ['SDK', 'Software Development Kit', 'MachineAccountAllOfSubtype', 'MachineAccountAllOfSubtype']
---

# MachineAccountAllOfSubtype

The machine account subtype assigned to this machine account.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | ID of the subtype. | [optional] 
**technical_name** | **str** | The technical name of the subtype. | [optional] 
**display_name** | **str** | The display name of the subtype. | [optional] 
}

## Example

```python
from sailpoint.machine_identities.models.machine_account_all_of_subtype import MachineAccountAllOfSubtype

machine_account_all_of_subtype = MachineAccountAllOfSubtype(
id='43bdd144-4b17-4fce-a744-17c7fd3e717b',
technical_name='serviceAccount',
display_name='Service Account'
)

```
[[Back to top]](#) 

