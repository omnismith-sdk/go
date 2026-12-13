# TemplateResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **string** | Template UUID | [optional] 
**Slug** | Pointer to **NullableString** | Unique template slug identifier | [optional] 
**Name** | Pointer to **string** | Human-readable template name | [optional] 
**Description** | Pointer to **NullableString** | Template description | [optional] 
**Category** | Pointer to **NullableString** | Template category for UI grouping | [optional] 
**AttributeIds** | Pointer to **[]string** | Flat list of associated attribute UUIDs | [optional] 
**Attributes** | Pointer to [**[]TemplateResponseAttributesInner**](TemplateResponseAttributesInner.md) | Template attributes with their per-template default values. | [optional] 
**Groups** | Pointer to [**[]TemplateGroupResponse**](TemplateGroupResponse.md) | Ordered attribute groups for organizing template fields into visual UI sections. | [optional] 
**PinnedMetricIds** | Pointer to **[]string** | Ordered metric attribute UUIDs summarised on the record details view. Empty means the first metrics of the template are shown. | [optional] 
**DisplayAttributeId** | Pointer to **NullableString** | Explicit bound displayable dimension attribute UUID used as the record title, or null if unset. | [optional] 
**CreatedAt** | Pointer to **time.Time** | Creation timestamp | [optional] 
**UpdatedAt** | Pointer to **time.Time** | Last update timestamp | [optional] 
**DeletedAt** | Pointer to **NullableTime** | Deletion timestamp if soft-deleted | [optional] 

## Methods

### NewTemplateResponse

`func NewTemplateResponse() *TemplateResponse`

NewTemplateResponse instantiates a new TemplateResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewTemplateResponseWithDefaults

`func NewTemplateResponseWithDefaults() *TemplateResponse`

NewTemplateResponseWithDefaults instantiates a new TemplateResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *TemplateResponse) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *TemplateResponse) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *TemplateResponse) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *TemplateResponse) HasId() bool`

HasId returns a boolean if a field has been set.

### GetSlug

`func (o *TemplateResponse) GetSlug() string`

GetSlug returns the Slug field if non-nil, zero value otherwise.

### GetSlugOk

`func (o *TemplateResponse) GetSlugOk() (*string, bool)`

GetSlugOk returns a tuple with the Slug field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSlug

`func (o *TemplateResponse) SetSlug(v string)`

SetSlug sets Slug field to given value.

### HasSlug

`func (o *TemplateResponse) HasSlug() bool`

HasSlug returns a boolean if a field has been set.

### SetSlugNil

`func (o *TemplateResponse) SetSlugNil(b bool)`

 SetSlugNil sets the value for Slug to be an explicit nil

### UnsetSlug
`func (o *TemplateResponse) UnsetSlug()`

UnsetSlug ensures that no value is present for Slug, not even an explicit nil
### GetName

`func (o *TemplateResponse) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *TemplateResponse) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *TemplateResponse) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *TemplateResponse) HasName() bool`

HasName returns a boolean if a field has been set.

### GetDescription

`func (o *TemplateResponse) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *TemplateResponse) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *TemplateResponse) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *TemplateResponse) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### SetDescriptionNil

`func (o *TemplateResponse) SetDescriptionNil(b bool)`

 SetDescriptionNil sets the value for Description to be an explicit nil

### UnsetDescription
`func (o *TemplateResponse) UnsetDescription()`

UnsetDescription ensures that no value is present for Description, not even an explicit nil
### GetCategory

`func (o *TemplateResponse) GetCategory() string`

GetCategory returns the Category field if non-nil, zero value otherwise.

### GetCategoryOk

`func (o *TemplateResponse) GetCategoryOk() (*string, bool)`

GetCategoryOk returns a tuple with the Category field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCategory

`func (o *TemplateResponse) SetCategory(v string)`

SetCategory sets Category field to given value.

### HasCategory

`func (o *TemplateResponse) HasCategory() bool`

HasCategory returns a boolean if a field has been set.

### SetCategoryNil

`func (o *TemplateResponse) SetCategoryNil(b bool)`

 SetCategoryNil sets the value for Category to be an explicit nil

### UnsetCategory
`func (o *TemplateResponse) UnsetCategory()`

UnsetCategory ensures that no value is present for Category, not even an explicit nil
### GetAttributeIds

`func (o *TemplateResponse) GetAttributeIds() []string`

GetAttributeIds returns the AttributeIds field if non-nil, zero value otherwise.

### GetAttributeIdsOk

`func (o *TemplateResponse) GetAttributeIdsOk() (*[]string, bool)`

GetAttributeIdsOk returns a tuple with the AttributeIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAttributeIds

`func (o *TemplateResponse) SetAttributeIds(v []string)`

SetAttributeIds sets AttributeIds field to given value.

### HasAttributeIds

`func (o *TemplateResponse) HasAttributeIds() bool`

HasAttributeIds returns a boolean if a field has been set.

### GetAttributes

`func (o *TemplateResponse) GetAttributes() []TemplateResponseAttributesInner`

GetAttributes returns the Attributes field if non-nil, zero value otherwise.

### GetAttributesOk

`func (o *TemplateResponse) GetAttributesOk() (*[]TemplateResponseAttributesInner, bool)`

GetAttributesOk returns a tuple with the Attributes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAttributes

`func (o *TemplateResponse) SetAttributes(v []TemplateResponseAttributesInner)`

SetAttributes sets Attributes field to given value.

### HasAttributes

`func (o *TemplateResponse) HasAttributes() bool`

HasAttributes returns a boolean if a field has been set.

### GetGroups

`func (o *TemplateResponse) GetGroups() []TemplateGroupResponse`

GetGroups returns the Groups field if non-nil, zero value otherwise.

### GetGroupsOk

`func (o *TemplateResponse) GetGroupsOk() (*[]TemplateGroupResponse, bool)`

GetGroupsOk returns a tuple with the Groups field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGroups

`func (o *TemplateResponse) SetGroups(v []TemplateGroupResponse)`

SetGroups sets Groups field to given value.

### HasGroups

`func (o *TemplateResponse) HasGroups() bool`

HasGroups returns a boolean if a field has been set.

### GetPinnedMetricIds

`func (o *TemplateResponse) GetPinnedMetricIds() []string`

GetPinnedMetricIds returns the PinnedMetricIds field if non-nil, zero value otherwise.

### GetPinnedMetricIdsOk

`func (o *TemplateResponse) GetPinnedMetricIdsOk() (*[]string, bool)`

GetPinnedMetricIdsOk returns a tuple with the PinnedMetricIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPinnedMetricIds

`func (o *TemplateResponse) SetPinnedMetricIds(v []string)`

SetPinnedMetricIds sets PinnedMetricIds field to given value.

### HasPinnedMetricIds

`func (o *TemplateResponse) HasPinnedMetricIds() bool`

HasPinnedMetricIds returns a boolean if a field has been set.

### GetDisplayAttributeId

`func (o *TemplateResponse) GetDisplayAttributeId() string`

GetDisplayAttributeId returns the DisplayAttributeId field if non-nil, zero value otherwise.

### GetDisplayAttributeIdOk

`func (o *TemplateResponse) GetDisplayAttributeIdOk() (*string, bool)`

GetDisplayAttributeIdOk returns a tuple with the DisplayAttributeId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplayAttributeId

`func (o *TemplateResponse) SetDisplayAttributeId(v string)`

SetDisplayAttributeId sets DisplayAttributeId field to given value.

### HasDisplayAttributeId

`func (o *TemplateResponse) HasDisplayAttributeId() bool`

HasDisplayAttributeId returns a boolean if a field has been set.

### SetDisplayAttributeIdNil

`func (o *TemplateResponse) SetDisplayAttributeIdNil(b bool)`

 SetDisplayAttributeIdNil sets the value for DisplayAttributeId to be an explicit nil

### UnsetDisplayAttributeId
`func (o *TemplateResponse) UnsetDisplayAttributeId()`

UnsetDisplayAttributeId ensures that no value is present for DisplayAttributeId, not even an explicit nil
### GetCreatedAt

`func (o *TemplateResponse) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *TemplateResponse) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *TemplateResponse) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *TemplateResponse) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetUpdatedAt

`func (o *TemplateResponse) GetUpdatedAt() time.Time`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *TemplateResponse) GetUpdatedAtOk() (*time.Time, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *TemplateResponse) SetUpdatedAt(v time.Time)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *TemplateResponse) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.

### GetDeletedAt

`func (o *TemplateResponse) GetDeletedAt() time.Time`

GetDeletedAt returns the DeletedAt field if non-nil, zero value otherwise.

### GetDeletedAtOk

`func (o *TemplateResponse) GetDeletedAtOk() (*time.Time, bool)`

GetDeletedAtOk returns a tuple with the DeletedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeletedAt

`func (o *TemplateResponse) SetDeletedAt(v time.Time)`

SetDeletedAt sets DeletedAt field to given value.

### HasDeletedAt

`func (o *TemplateResponse) HasDeletedAt() bool`

HasDeletedAt returns a boolean if a field has been set.

### SetDeletedAtNil

`func (o *TemplateResponse) SetDeletedAtNil(b bool)`

 SetDeletedAtNil sets the value for DeletedAt to be an explicit nil

### UnsetDeletedAt
`func (o *TemplateResponse) UnsetDeletedAt()`

UnsetDeletedAt ensures that no value is present for DeletedAt, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


