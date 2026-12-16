---
id: get-machine-mapping-target-identity-attributes-v1401-response
title: GetMachineMappingTargetIdentityAttributesV1401Response
pagination_label: GetMachineMappingTargetIdentityAttributesV1401Response
sidebar_label: GetMachineMappingTargetIdentityAttributesV1401Response
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'GetMachineMappingTargetIdentityAttributesV1401Response', 'GetMachineMappingTargetIdentityAttributesV1401Response'] 
slug: /tools/sdk/python/machine-mapping-metadata/models/get-machine-mapping-target-identity-attributes-v1401-response
tags: ['SDK', 'Software Development Kit', 'GetMachineMappingTargetIdentityAttributesV1401Response', 'GetMachineMappingTargetIdentityAttributesV1401Response']
---

# GetMachineMappingTargetIdentityAttributesV1401Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | **object** | A message describing the error | [optional] 
**error_description** | **str** | A longer description of the error, returned by some services. | [optional] 
}

## Example

```python
from sailpoint.machine_mapping_metadata.models.get_machine_mapping_target_identity_attributes_v1401_response import GetMachineMappingTargetIdentityAttributesV1401Response

get_machine_mapping_target_identity_attributes_v1401_response = GetMachineMappingTargetIdentityAttributesV1401Response(
error=JWT validation failed: JWT is expired,
error_description='Full authentication is required to access this resource'
)

```
[[Back to top]](#) 

