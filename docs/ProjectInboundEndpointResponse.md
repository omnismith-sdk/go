# ProjectInboundEndpointResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  | 
**Name** | **string** |  | 
**TemplateId** | **string** |  | 
**TemplateName** | **string** |  | 
**TemplateSlug** | **string** |  | 
**Mode** | **string** |  | 
**Preset** | **string** |  | 
**Enabled** | **bool** |  | 
**Url** | **string** |  | 
**LastDelivery** | [**NullableProjectInboundEndpointResponseLastDelivery**](ProjectInboundEndpointResponseLastDelivery.md) |  | 
**LastSignatureFailureAt** | **NullableTime** |  | 

## Methods

### NewProjectInboundEndpointResponse

`func NewProjectInboundEndpointResponse(id string, name string, templateId string, templateName string, templateSlug string, mode string, preset string, enabled bool, url string, lastDelivery NullableProjectInboundEndpointResponseLastDelivery, lastSignatureFailureAt NullableTime, ) *ProjectInboundEndpointResponse`

NewProjectInboundEndpointResponse instantiates a new ProjectInboundEndpointResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewProjectInboundEndpointResponseWithDefaults

`func NewProjectInboundEndpointResponseWithDefaults() *ProjectInboundEndpointResponse`

NewProjectInboundEndpointResponseWithDefaults instantiates a new ProjectInboundEndpointResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *ProjectInboundEndpointResponse) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ProjectInboundEndpointResponse) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ProjectInboundEndpointResponse) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *ProjectInboundEndpointResponse) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ProjectInboundEndpointResponse) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ProjectInboundEndpointResponse) SetName(v string)`

SetName sets Name field to given value.


### GetTemplateId

`func (o *ProjectInboundEndpointResponse) GetTemplateId() string`

GetTemplateId returns the TemplateId field if non-nil, zero value otherwise.

### GetTemplateIdOk

`func (o *ProjectInboundEndpointResponse) GetTemplateIdOk() (*string, bool)`

GetTemplateIdOk returns a tuple with the TemplateId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTemplateId

`func (o *ProjectInboundEndpointResponse) SetTemplateId(v string)`

SetTemplateId sets TemplateId field to given value.


### GetTemplateName

`func (o *ProjectInboundEndpointResponse) GetTemplateName() string`

GetTemplateName returns the TemplateName field if non-nil, zero value otherwise.

### GetTemplateNameOk

`func (o *ProjectInboundEndpointResponse) GetTemplateNameOk() (*string, bool)`

GetTemplateNameOk returns a tuple with the TemplateName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTemplateName

`func (o *ProjectInboundEndpointResponse) SetTemplateName(v string)`

SetTemplateName sets TemplateName field to given value.


### GetTemplateSlug

`func (o *ProjectInboundEndpointResponse) GetTemplateSlug() string`

GetTemplateSlug returns the TemplateSlug field if non-nil, zero value otherwise.

### GetTemplateSlugOk

`func (o *ProjectInboundEndpointResponse) GetTemplateSlugOk() (*string, bool)`

GetTemplateSlugOk returns a tuple with the TemplateSlug field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTemplateSlug

`func (o *ProjectInboundEndpointResponse) SetTemplateSlug(v string)`

SetTemplateSlug sets TemplateSlug field to given value.


### GetMode

`func (o *ProjectInboundEndpointResponse) GetMode() string`

GetMode returns the Mode field if non-nil, zero value otherwise.

### GetModeOk

`func (o *ProjectInboundEndpointResponse) GetModeOk() (*string, bool)`

GetModeOk returns a tuple with the Mode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMode

`func (o *ProjectInboundEndpointResponse) SetMode(v string)`

SetMode sets Mode field to given value.


### GetPreset

`func (o *ProjectInboundEndpointResponse) GetPreset() string`

GetPreset returns the Preset field if non-nil, zero value otherwise.

### GetPresetOk

`func (o *ProjectInboundEndpointResponse) GetPresetOk() (*string, bool)`

GetPresetOk returns a tuple with the Preset field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreset

`func (o *ProjectInboundEndpointResponse) SetPreset(v string)`

SetPreset sets Preset field to given value.


### GetEnabled

`func (o *ProjectInboundEndpointResponse) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *ProjectInboundEndpointResponse) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *ProjectInboundEndpointResponse) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.


### GetUrl

`func (o *ProjectInboundEndpointResponse) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *ProjectInboundEndpointResponse) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *ProjectInboundEndpointResponse) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetLastDelivery

`func (o *ProjectInboundEndpointResponse) GetLastDelivery() ProjectInboundEndpointResponseLastDelivery`

GetLastDelivery returns the LastDelivery field if non-nil, zero value otherwise.

### GetLastDeliveryOk

`func (o *ProjectInboundEndpointResponse) GetLastDeliveryOk() (*ProjectInboundEndpointResponseLastDelivery, bool)`

GetLastDeliveryOk returns a tuple with the LastDelivery field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastDelivery

`func (o *ProjectInboundEndpointResponse) SetLastDelivery(v ProjectInboundEndpointResponseLastDelivery)`

SetLastDelivery sets LastDelivery field to given value.


### SetLastDeliveryNil

`func (o *ProjectInboundEndpointResponse) SetLastDeliveryNil(b bool)`

 SetLastDeliveryNil sets the value for LastDelivery to be an explicit nil

### UnsetLastDelivery
`func (o *ProjectInboundEndpointResponse) UnsetLastDelivery()`

UnsetLastDelivery ensures that no value is present for LastDelivery, not even an explicit nil
### GetLastSignatureFailureAt

`func (o *ProjectInboundEndpointResponse) GetLastSignatureFailureAt() time.Time`

GetLastSignatureFailureAt returns the LastSignatureFailureAt field if non-nil, zero value otherwise.

### GetLastSignatureFailureAtOk

`func (o *ProjectInboundEndpointResponse) GetLastSignatureFailureAtOk() (*time.Time, bool)`

GetLastSignatureFailureAtOk returns a tuple with the LastSignatureFailureAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastSignatureFailureAt

`func (o *ProjectInboundEndpointResponse) SetLastSignatureFailureAt(v time.Time)`

SetLastSignatureFailureAt sets LastSignatureFailureAt field to given value.


### SetLastSignatureFailureAtNil

`func (o *ProjectInboundEndpointResponse) SetLastSignatureFailureAtNil(b bool)`

 SetLastSignatureFailureAtNil sets the value for LastSignatureFailureAt to be an explicit nil

### UnsetLastSignatureFailureAt
`func (o *ProjectInboundEndpointResponse) UnsetLastSignatureFailureAt()`

UnsetLastSignatureFailureAt ensures that no value is present for LastSignatureFailureAt, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


