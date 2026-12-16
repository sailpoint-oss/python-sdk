---
id: get-password-sync-groups-v1401-response
title: GetPasswordSyncGroupsV1401Response
pagination_label: GetPasswordSyncGroupsV1401Response
sidebar_label: GetPasswordSyncGroupsV1401Response
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'GetPasswordSyncGroupsV1401Response', 'GetPasswordSyncGroupsV1401Response'] 
slug: /tools/sdk/python/password-sync-groups/models/get-password-sync-groups-v1401-response
tags: ['SDK', 'Software Development Kit', 'GetPasswordSyncGroupsV1401Response', 'GetPasswordSyncGroupsV1401Response']
---

# GetPasswordSyncGroupsV1401Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | **object** | A message describing the error | [optional] 
**error_description** | **str** | A longer description of the error, returned by some services. | [optional] 
}

## Example

```python
from sailpoint.password_sync_groups.models.get_password_sync_groups_v1401_response import GetPasswordSyncGroupsV1401Response

get_password_sync_groups_v1401_response = GetPasswordSyncGroupsV1401Response(
error=JWT validation failed: JWT is expired,
error_description='Full authentication is required to access this resource'
)

```
[[Back to top]](#) 

