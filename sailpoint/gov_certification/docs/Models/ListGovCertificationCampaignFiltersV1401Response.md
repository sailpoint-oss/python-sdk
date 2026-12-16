---
id: list-gov-certification-campaign-filters-v1401-response
title: ListGovCertificationCampaignFiltersV1401Response
pagination_label: ListGovCertificationCampaignFiltersV1401Response
sidebar_label: ListGovCertificationCampaignFiltersV1401Response
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'ListGovCertificationCampaignFiltersV1401Response', 'ListGovCertificationCampaignFiltersV1401Response'] 
slug: /tools/sdk/python/gov-certification/models/list-gov-certification-campaign-filters-v1401-response
tags: ['SDK', 'Software Development Kit', 'ListGovCertificationCampaignFiltersV1401Response', 'ListGovCertificationCampaignFiltersV1401Response']
---

# ListGovCertificationCampaignFiltersV1401Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | **object** | A message describing the error | [optional] 
**error_description** | **str** | A longer description of the error, returned by some services. | [optional] 
}

## Example

```python
from sailpoint.gov_certification.models.list_gov_certification_campaign_filters_v1401_response import ListGovCertificationCampaignFiltersV1401Response

list_gov_certification_campaign_filters_v1401_response = ListGovCertificationCampaignFiltersV1401Response(
error=JWT validation failed: JWT is expired,
error_description='Full authentication is required to access this resource'
)

```
[[Back to top]](#) 

