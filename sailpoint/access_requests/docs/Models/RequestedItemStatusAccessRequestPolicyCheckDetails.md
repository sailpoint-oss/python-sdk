---
id: requested-item-status-access-request-policy-check-details
title: RequestedItemStatusAccessRequestPolicyCheckDetails
pagination_label: RequestedItemStatusAccessRequestPolicyCheckDetails
sidebar_label: RequestedItemStatusAccessRequestPolicyCheckDetails
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'RequestedItemStatusAccessRequestPolicyCheckDetails', 'RequestedItemStatusAccessRequestPolicyCheckDetails'] 
slug: /tools/sdk/python/access-requests/models/requested-item-status-access-request-policy-check-details
tags: ['SDK', 'Software Development Kit', 'RequestedItemStatusAccessRequestPolicyCheckDetails', 'RequestedItemStatusAccessRequestPolicyCheckDetails']
---

# RequestedItemStatusAccessRequestPolicyCheckDetails

Result of the access request policy check for this item, if a policy check ran.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**outcome** | **str** | Outcome of the policy check. | [optional] 
}

## Example

```python
from sailpoint.access_requests.models.requested_item_status_access_request_policy_check_details import RequestedItemStatusAccessRequestPolicyCheckDetails

requested_item_status_access_request_policy_check_details = RequestedItemStatusAccessRequestPolicyCheckDetails(
outcome='PASSED'
)

```
[[Back to top]](#) 

