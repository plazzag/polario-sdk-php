# ContentRowResponseAdmin

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**access** | [**\OpenAPI\Client\Model\ModelAccess**](ModelAccess.md) | only for static directory (contentRowObjectType &#x3D;&#x3D; null). | [optional]
**access_edit_allowed** | **bool** | only for static directory (contentRowObjectType &#x3D;&#x3D; null). | [optional]
**created_at** | **int** |  | [optional]
**creator** | **string** | account id; for directories of type &#x60;\&quot;Account\&quot;&#x60;,&#x60;\&quot;AccountParty\&quot;&#x60; and&#x60;\&quot;AccountProject\&quot;&#x60;, this is the id of the related account | [optional]
**creator_info** | [**\OpenAPI\Client\Model\ModelObjectCreator**](ModelObjectCreator.md) |  | [optional]
**data** | [**\OpenAPI\Client\Model\ModelDirectoryRowValue[]**](ModelDirectoryRowValue.md) |  | [optional]
**directory_id** | **string** |  | [optional]
**featured** | **bool** |  | [optional]
**history_latest** | [**\OpenAPI\Client\Model\ModelObjectHistoryLatest**](ModelObjectHistoryLatest.md) |  | [optional]
**id** | **string** |  | [optional]
**keyword_ids** | **string[]** |  | [optional]
**last_modified** | **int** |  | [optional]
**own_access** | [**\OpenAPI\Client\Model\ModelOperation**](ModelOperation.md) |  | [optional]
**position** | **int** |  | [optional]
**status** | **string** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
