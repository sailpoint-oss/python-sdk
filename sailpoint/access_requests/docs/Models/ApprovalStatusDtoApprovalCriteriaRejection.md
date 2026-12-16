---
id: approval-status-dto-approval-criteria-rejection
title: ApprovalStatusDtoApprovalCriteriaRejection
pagination_label: ApprovalStatusDtoApprovalCriteriaRejection
sidebar_label: ApprovalStatusDtoApprovalCriteriaRejection
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'ApprovalStatusDtoApprovalCriteriaRejection', 'ApprovalStatusDtoApprovalCriteriaRejection'] 
slug: /tools/sdk/python/access-requests/models/approval-status-dto-approval-criteria-rejection
tags: ['SDK', 'Software Development Kit', 'ApprovalStatusDtoApprovalCriteriaRejection', 'ApprovalStatusDtoApprovalCriteriaRejection']
---

# ApprovalStatusDtoApprovalCriteriaRejection

Criteria for rejection.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**calculation_type** | **str** | How the value is calculated. | [optional] 
**value** | **int** | Number or percentage of rejecters needed. | [optional] 
}

## Example

```python
from sailpoint.access_requests.models.approval_status_dto_approval_criteria_rejection import ApprovalStatusDtoApprovalCriteriaRejection

approval_status_dto_approval_criteria_rejection = ApprovalStatusDtoApprovalCriteriaRejection(
calculation_type='COUNT',
value=1
)

```
[[Back to top]](#) 

