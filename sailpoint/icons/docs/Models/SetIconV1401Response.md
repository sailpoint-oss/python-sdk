---
id: set-icon-v1401-response
title: SetIconV1401Response
pagination_label: SetIconV1401Response
sidebar_label: SetIconV1401Response
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'SetIconV1401Response', 'SetIconV1401Response'] 
slug: /tools/sdk/python/icons/models/set-icon-v1401-response
tags: ['SDK', 'Software Development Kit', 'SetIconV1401Response', 'SetIconV1401Response']
---

# SetIconV1401Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | **object** | A message describing the error | [optional] 
**error_description** | **str** | A longer description of the error, returned by some services. | [optional] 
}

## Example

```python
from sailpoint.icons.models.set_icon_v1401_response import SetIconV1401Response

set_icon_v1401_response = SetIconV1401Response(
error=JWT validation failed: JWT is expired,
error_description='Full authentication is required to access this resource'
)

```
[[Back to top]](#) 

