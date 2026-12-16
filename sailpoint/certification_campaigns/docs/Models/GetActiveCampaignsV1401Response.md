---
id: get-active-campaigns-v1401-response
title: GetActiveCampaignsV1401Response
pagination_label: GetActiveCampaignsV1401Response
sidebar_label: GetActiveCampaignsV1401Response
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'GetActiveCampaignsV1401Response', 'GetActiveCampaignsV1401Response'] 
slug: /tools/sdk/python/certification-campaigns/models/get-active-campaigns-v1401-response
tags: ['SDK', 'Software Development Kit', 'GetActiveCampaignsV1401Response', 'GetActiveCampaignsV1401Response']
---

# GetActiveCampaignsV1401Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | **object** | A message describing the error | [optional] 
**error_description** | **str** | A longer description of the error, returned by some services. | [optional] 
}

## Example

```python
from sailpoint.certification_campaigns.models.get_active_campaigns_v1401_response import GetActiveCampaignsV1401Response

get_active_campaigns_v1401_response = GetActiveCampaignsV1401Response(
error=JWT validation failed: JWT is expired,
error_description='Full authentication is required to access this resource'
)

```
[[Back to top]](#) 

