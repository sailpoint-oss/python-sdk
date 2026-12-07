---
id: jit-ticket-validate-reference-response
title: JITTicketValidateReferenceResponse
pagination_label: JITTicketValidateReferenceResponse
sidebar_label: JITTicketValidateReferenceResponse
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'JITTicketValidateReferenceResponse', 'JITTicketValidateReferenceResponse'] 
slug: /tools/sdk/python/jit-access/models/jit-ticket-validate-reference-response
tags: ['SDK', 'Software Development Kit', 'JITTicketValidateReferenceResponse', 'JITTicketValidateReferenceResponse']
---

# JITTicketValidateReferenceResponse

Validation outcome. Invalid input is still HTTP 200 with valid false. message is null when the reference is accepted. 

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**valid** | **bool** | True when the parameter or reference can be used. | [required]
**message** | **str** | Reason the reference was rejected. Null when valid is true. | [optional] 
}

## Example

```python
from sailpoint.jit_access.models.jit_ticket_validate_reference_response import JITTicketValidateReferenceResponse

jit_ticket_validate_reference_response = JITTicketValidateReferenceResponse(
valid=True,
message='SPS reference is already linked to a ticket config for this tenant.'
)

```
[[Back to top]](#) 

