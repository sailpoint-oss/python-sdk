---
id: get-multi-host-integrations-list-v1401-response
title: GetMultiHostIntegrationsListV1401Response
pagination_label: GetMultiHostIntegrationsListV1401Response
sidebar_label: GetMultiHostIntegrationsListV1401Response
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'GetMultiHostIntegrationsListV1401Response', 'GetMultiHostIntegrationsListV1401Response'] 
slug: /tools/sdk/python/multi-host-integration/models/get-multi-host-integrations-list-v1401-response
tags: ['SDK', 'Software Development Kit', 'GetMultiHostIntegrationsListV1401Response', 'GetMultiHostIntegrationsListV1401Response']
---

# GetMultiHostIntegrationsListV1401Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | **object** | A message describing the error | [optional] 
**error_description** | **str** | A longer description of the error, returned by some services. | [optional] 
}

## Example

```python
from sailpoint.multi_host_integration.models.get_multi_host_integrations_list_v1401_response import GetMultiHostIntegrationsListV1401Response

get_multi_host_integrations_list_v1401_response = GetMultiHostIntegrationsListV1401Response(
error=JWT validation failed: JWT is expired,
error_description='Full authentication is required to access this resource'
)

```
[[Back to top]](#) 

