---
id: load-bulk-source-subtypes-v1401-response
title: LoadBulkSourceSubtypesV1401Response
pagination_label: LoadBulkSourceSubtypesV1401Response
sidebar_label: LoadBulkSourceSubtypesV1401Response
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'LoadBulkSourceSubtypesV1401Response', 'LoadBulkSourceSubtypesV1401Response'] 
slug: /tools/sdk/python/machine-account-subtypes/models/load-bulk-source-subtypes-v1401-response
tags: ['SDK', 'Software Development Kit', 'LoadBulkSourceSubtypesV1401Response', 'LoadBulkSourceSubtypesV1401Response']
---

# LoadBulkSourceSubtypesV1401Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | **object** | A message describing the error | [optional] 
**error_description** | **str** | A longer description of the error, returned by some services. | [optional] 
}

## Example

```python
from sailpoint.machine_account_subtypes.models.load_bulk_source_subtypes_v1401_response import LoadBulkSourceSubtypesV1401Response

load_bulk_source_subtypes_v1401_response = LoadBulkSourceSubtypesV1401Response(
error=JWT validation failed: JWT is expired,
error_description='Full authentication is required to access this resource'
)

```
[[Back to top]](#) 

