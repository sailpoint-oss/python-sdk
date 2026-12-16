---
id: get-access-request-recommendations-v1401-response
title: GetAccessRequestRecommendationsV1401Response
pagination_label: GetAccessRequestRecommendationsV1401Response
sidebar_label: GetAccessRequestRecommendationsV1401Response
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'GetAccessRequestRecommendationsV1401Response', 'GetAccessRequestRecommendationsV1401Response'] 
slug: /tools/sdk/python/iai-access-request-recommendations/models/get-access-request-recommendations-v1401-response
tags: ['SDK', 'Software Development Kit', 'GetAccessRequestRecommendationsV1401Response', 'GetAccessRequestRecommendationsV1401Response']
---

# GetAccessRequestRecommendationsV1401Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | **object** | A message describing the error | [optional] 
**error_description** | **str** | A longer description of the error, returned by some services. | [optional] 
}

## Example

```python
from sailpoint.iai_access_request_recommendations.models.get_access_request_recommendations_v1401_response import GetAccessRequestRecommendationsV1401Response

get_access_request_recommendations_v1401_response = GetAccessRequestRecommendationsV1401Response(
error=JWT validation failed: JWT is expired,
error_description='Full authentication is required to access this resource'
)

```
[[Back to top]](#) 

