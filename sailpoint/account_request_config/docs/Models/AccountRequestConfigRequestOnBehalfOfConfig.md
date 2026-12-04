---
id: account-request-config-request-on-behalf-of-config
title: AccountRequestConfigRequestOnBehalfOfConfig
pagination_label: AccountRequestConfigRequestOnBehalfOfConfig
sidebar_label: AccountRequestConfigRequestOnBehalfOfConfig
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'AccountRequestConfigRequestOnBehalfOfConfig', 'AccountRequestConfigRequestOnBehalfOfConfig'] 
slug: /tools/sdk/python/account-request-config/models/account-request-config-request-on-behalf-of-config
tags: ['SDK', 'Software Development Kit', 'AccountRequestConfigRequestOnBehalfOfConfig', 'AccountRequestConfigRequestOnBehalfOfConfig']
---

# AccountRequestConfigRequestOnBehalfOfConfig

Who may request a human account for someone else. Independent of allowRequestForSelf.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**allow_request_on_behalf_of_anyone_by_anyone** | **bool** | When true, any user can request a human account for any other user. | [optional] [default to False]
**allow_request_on_behalf_of_employee_by_manager** | **bool** | When true, a manager can request a human account for a direct report. | [optional] [default to False]
}

## Example

```python
from sailpoint.account_request_config.models.account_request_config_request_on_behalf_of_config import AccountRequestConfigRequestOnBehalfOfConfig

account_request_config_request_on_behalf_of_config = AccountRequestConfigRequestOnBehalfOfConfig(
allow_request_on_behalf_of_anyone_by_anyone=False,
allow_request_on_behalf_of_employee_by_manager=False
)

```
[[Back to top]](#) 

