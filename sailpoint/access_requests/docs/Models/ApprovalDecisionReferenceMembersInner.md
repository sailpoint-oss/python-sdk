---
id: approval-decision-reference-members-inner
title: ApprovalDecisionReferenceMembersInner
pagination_label: ApprovalDecisionReferenceMembersInner
sidebar_label: ApprovalDecisionReferenceMembersInner
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'ApprovalDecisionReferenceMembersInner', 'ApprovalDecisionReferenceMembersInner'] 
slug: /tools/sdk/python/access-requests/models/approval-decision-reference-members-inner
tags: ['SDK', 'Software Development Kit', 'ApprovalDecisionReferenceMembersInner', 'ApprovalDecisionReferenceMembersInner']
---

# ApprovalDecisionReferenceMembersInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | Type of the member. | [optional] 
**id** | **str** | ID of the member. | [optional] 
**name** | **str** | Display name of the member. | [optional] 
}

## Example

```python
from sailpoint.access_requests.models.approval_decision_reference_members_inner import ApprovalDecisionReferenceMembersInner

approval_decision_reference_members_inner = ApprovalDecisionReferenceMembersInner(
type='IDENTITY',
id='2c3780a46faadee4016fb4e018c20652',
name='Allen Albertson'
)

```
[[Back to top]](#) 

