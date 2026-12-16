---
id: approval-status-dto-approval-criteria-approval
title: ApprovalStatusDtoApprovalCriteriaApproval
pagination_label: ApprovalStatusDtoApprovalCriteriaApproval
sidebar_label: ApprovalStatusDtoApprovalCriteriaApproval
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'ApprovalStatusDtoApprovalCriteriaApproval', 'ApprovalStatusDtoApprovalCriteriaApproval'] 
slug: /tools/sdk/python/access-requests/models/approval-status-dto-approval-criteria-approval
tags: ['SDK', 'Software Development Kit', 'ApprovalStatusDtoApprovalCriteriaApproval', 'ApprovalStatusDtoApprovalCriteriaApproval']
---

# ApprovalStatusDtoApprovalCriteriaApproval

Criteria for approval.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**calculation_type** | **str** | How the value is calculated. | [optional] 
**value** | **int** | Number or percentage of approvers needed. | [optional] 
}

## Example

```python
from sailpoint.access_requests.models.approval_status_dto_approval_criteria_approval import ApprovalStatusDtoApprovalCriteriaApproval

approval_status_dto_approval_criteria_approval = ApprovalStatusDtoApprovalCriteriaApproval(
calculation_type='COUNT',
value=1
)

```
[[Back to top]](#) 

