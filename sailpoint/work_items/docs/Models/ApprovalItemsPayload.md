---
id: approval-items-payload
title: ApprovalItemsPayload
pagination_label: ApprovalItemsPayload
sidebar_label: ApprovalItemsPayload
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'ApprovalItemsPayload', 'ApprovalItemsPayload'] 
slug: /tools/sdk/python/work-items/models/approval-items-payload
tags: ['SDK', 'Software Development Kit', 'ApprovalItemsPayload', 'ApprovalItemsPayload']
---

# ApprovalItemsPayload

The approval items of the work item to decide.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**approval_item_ids** | **[]str** | IDs of the approval items to approve or reject. The IDs must belong to the work item in the path. | [optional] 
}

## Example

```python
from sailpoint.work_items.models.approval_items_payload import ApprovalItemsPayload

approval_items_payload = ApprovalItemsPayload(
approval_item_ids=["1a453d4d756240ac8a68ee829899f083","2b564e5e867351bd9b79ff939900a194"]
)

```
[[Back to top]](#) 

