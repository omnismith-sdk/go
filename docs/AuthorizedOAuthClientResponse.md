# AuthorizedOAuthClientResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ClientId** | **string** | OAuth client identifier | 
**ClientName** | **string** | Human-readable display name of the OAuth client | 
**Scopes** | **[]string** | Granted OAuth scopes | 
**ProjectIds** | **[]string** | Project UUIDs the user granted this client access to | 
**AuthorizedAt** | **time.Time** | ISO 8601 timestamp when the user first authorized this client | 
**LastUsedAt** | **time.Time** | ISO 8601 timestamp of the most recent token issuance or refresh for this client | 

## Methods

### NewAuthorizedOAuthClientResponse

`func NewAuthorizedOAuthClientResponse(clientId string, clientName string, scopes []string, projectIds []string, authorizedAt time.Time, lastUsedAt time.Time, ) *AuthorizedOAuthClientResponse`

NewAuthorizedOAuthClientResponse instantiates a new AuthorizedOAuthClientResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAuthorizedOAuthClientResponseWithDefaults

`func NewAuthorizedOAuthClientResponseWithDefaults() *AuthorizedOAuthClientResponse`

NewAuthorizedOAuthClientResponseWithDefaults instantiates a new AuthorizedOAuthClientResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetClientId

`func (o *AuthorizedOAuthClientResponse) GetClientId() string`

GetClientId returns the ClientId field if non-nil, zero value otherwise.

### GetClientIdOk

`func (o *AuthorizedOAuthClientResponse) GetClientIdOk() (*string, bool)`

GetClientIdOk returns a tuple with the ClientId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientId

`func (o *AuthorizedOAuthClientResponse) SetClientId(v string)`

SetClientId sets ClientId field to given value.


### GetClientName

`func (o *AuthorizedOAuthClientResponse) GetClientName() string`

GetClientName returns the ClientName field if non-nil, zero value otherwise.

### GetClientNameOk

`func (o *AuthorizedOAuthClientResponse) GetClientNameOk() (*string, bool)`

GetClientNameOk returns a tuple with the ClientName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientName

`func (o *AuthorizedOAuthClientResponse) SetClientName(v string)`

SetClientName sets ClientName field to given value.


### GetScopes

`func (o *AuthorizedOAuthClientResponse) GetScopes() []string`

GetScopes returns the Scopes field if non-nil, zero value otherwise.

### GetScopesOk

`func (o *AuthorizedOAuthClientResponse) GetScopesOk() (*[]string, bool)`

GetScopesOk returns a tuple with the Scopes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScopes

`func (o *AuthorizedOAuthClientResponse) SetScopes(v []string)`

SetScopes sets Scopes field to given value.


### GetProjectIds

`func (o *AuthorizedOAuthClientResponse) GetProjectIds() []string`

GetProjectIds returns the ProjectIds field if non-nil, zero value otherwise.

### GetProjectIdsOk

`func (o *AuthorizedOAuthClientResponse) GetProjectIdsOk() (*[]string, bool)`

GetProjectIdsOk returns a tuple with the ProjectIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectIds

`func (o *AuthorizedOAuthClientResponse) SetProjectIds(v []string)`

SetProjectIds sets ProjectIds field to given value.


### GetAuthorizedAt

`func (o *AuthorizedOAuthClientResponse) GetAuthorizedAt() time.Time`

GetAuthorizedAt returns the AuthorizedAt field if non-nil, zero value otherwise.

### GetAuthorizedAtOk

`func (o *AuthorizedOAuthClientResponse) GetAuthorizedAtOk() (*time.Time, bool)`

GetAuthorizedAtOk returns a tuple with the AuthorizedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthorizedAt

`func (o *AuthorizedOAuthClientResponse) SetAuthorizedAt(v time.Time)`

SetAuthorizedAt sets AuthorizedAt field to given value.


### GetLastUsedAt

`func (o *AuthorizedOAuthClientResponse) GetLastUsedAt() time.Time`

GetLastUsedAt returns the LastUsedAt field if non-nil, zero value otherwise.

### GetLastUsedAtOk

`func (o *AuthorizedOAuthClientResponse) GetLastUsedAtOk() (*time.Time, bool)`

GetLastUsedAtOk returns a tuple with the LastUsedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastUsedAt

`func (o *AuthorizedOAuthClientResponse) SetLastUsedAt(v time.Time)`

SetLastUsedAt sets LastUsedAt field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


