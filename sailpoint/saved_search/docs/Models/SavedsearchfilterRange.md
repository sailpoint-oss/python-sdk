---
id: savedsearchfilter-range
title: SavedsearchfilterRange
pagination_label: SavedsearchfilterRange
sidebar_label: SavedsearchfilterRange
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'SavedsearchfilterRange', 'SavedsearchfilterRange'] 
slug: /tools/sdk/python/saved-search/models/savedsearchfilter-range
tags: ['SDK', 'Software Development Kit', 'SavedsearchfilterRange', 'SavedsearchfilterRange']
---

# SavedsearchfilterRange

The range of values to be filtered. This is null when the filter type is not `RANGE`.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**lower** | [**Bound**](bound) | The lower bound of the range. This is null when the range has no lower bound. | [optional] 
**upper** | [**Bound**](bound) | The upper bound of the range. This is null when the range has no upper bound. | [optional] 
}

## Example

```python
from sailpoint.saved_search.models.savedsearchfilter_range import SavedsearchfilterRange

savedsearchfilter_range = SavedsearchfilterRange(
lower=sailpoint.saved_search.models.bound.Bound(
                    value = '1', 
                    inclusive = False, ),
upper=sailpoint.saved_search.models.bound.Bound(
                    value = '1', 
                    inclusive = False, )
)

```
[[Back to top]](#) 

