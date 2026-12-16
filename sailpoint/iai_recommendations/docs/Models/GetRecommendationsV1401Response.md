---
id: get-recommendations-v1401-response
title: GetRecommendationsV1401Response
pagination_label: GetRecommendationsV1401Response
sidebar_label: GetRecommendationsV1401Response
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'GetRecommendationsV1401Response', 'GetRecommendationsV1401Response'] 
slug: /tools/sdk/python/iai-recommendations/models/get-recommendations-v1401-response
tags: ['SDK', 'Software Development Kit', 'GetRecommendationsV1401Response', 'GetRecommendationsV1401Response']
---

# GetRecommendationsV1401Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | **object** | A message describing the error | [optional] 
**error_description** | **str** | A longer description of the error, returned by some services. | [optional] 
}

## Example

```python
from sailpoint.iai_recommendations.models.get_recommendations_v1401_response import GetRecommendationsV1401Response

get_recommendations_v1401_response = GetRecommendationsV1401Response(
error=JWT validation failed: JWT is expired,
error_description='Full authentication is required to access this resource'
)

```
[[Back to top]](#) 

