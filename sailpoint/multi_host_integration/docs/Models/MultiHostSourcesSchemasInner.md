---
id: multi-host-sources-schemas-inner
title: MultiHostSourcesSchemasInner
pagination_label: MultiHostSourcesSchemasInner
sidebar_label: MultiHostSourcesSchemasInner
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'MultiHostSourcesSchemasInner', 'MultiHostSourcesSchemasInner'] 
slug: /tools/sdk/python/multi-host-integration/models/multi-host-sources-schemas-inner
tags: ['SDK', 'Software Development Kit', 'MultiHostSourcesSchemasInner', 'MultiHostSourcesSchemasInner']
---

# MultiHostSourcesSchemasInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** |  **Enum** [  'CONNECTOR_SCHEMA' ] | Type of object being referenced. | [optional] 
**id** | **str** | Schema ID. | [optional] 
**name** | **str** | Schema's human-readable display name. | [optional] 
}

## Example

```python
from sailpoint.multi_host_integration.models.multi_host_sources_schemas_inner import MultiHostSourcesSchemasInner

multi_host_sources_schemas_inner = MultiHostSourcesSchemasInner(
type='CONNECTOR_SCHEMA',
id='2c91808568c529c60168cca6f90c1777',
name='MySchema'
)

```
[[Back to top]](#) 

