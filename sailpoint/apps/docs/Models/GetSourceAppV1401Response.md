---
id: get-source-app-v1401-response
title: GetSourceAppV1401Response
pagination_label: GetSourceAppV1401Response
sidebar_label: GetSourceAppV1401Response
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'GetSourceAppV1401Response', 'GetSourceAppV1401Response'] 
slug: /tools/sdk/python/apps/models/get-source-app-v1401-response
tags: ['SDK', 'Software Development Kit', 'GetSourceAppV1401Response', 'GetSourceAppV1401Response']
---

# GetSourceAppV1401Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | **object** | A message describing the error | [optional] 
**error_description** | **str** | A longer description of the error, returned by some services. | [optional] 
}

## Example

```python
from sailpoint.apps.models.get_source_app_v1401_response import GetSourceAppV1401Response

get_source_app_v1401_response = GetSourceAppV1401Response(
error=JWT validation failed: JWT is expired,
error_description='Full authentication is required to access this resource'
)

```
[[Back to top]](#) 

