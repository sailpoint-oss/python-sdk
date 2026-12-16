---
id: list-devices-v1401-response
title: ListDevicesV1401Response
pagination_label: ListDevicesV1401Response
sidebar_label: ListDevicesV1401Response
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'ListDevicesV1401Response', 'ListDevicesV1401Response'] 
slug: /tools/sdk/python/devices/models/list-devices-v1401-response
tags: ['SDK', 'Software Development Kit', 'ListDevicesV1401Response', 'ListDevicesV1401Response']
---

# ListDevicesV1401Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | **object** | A message describing the error | [optional] 
**error_description** | **str** | A longer description of the error, returned by some services. | [optional] 
}

## Example

```python
from sailpoint.devices.models.list_devices_v1401_response import ListDevicesV1401Response

list_devices_v1401_response = ListDevicesV1401Response(
error=JWT validation failed: JWT is expired,
error_description='Full authentication is required to access this resource'
)

```
[[Back to top]](#) 

