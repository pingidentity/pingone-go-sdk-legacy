# LogoutSettings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Environment** | Pointer to [**ObjectEnvironment**](ObjectEnvironment.md) |  | [optional] 
**EnableCrossProtocolSLO** | **bool** | Enables or disables cross protocol single logout (SLO). Defaults to &#x60;false&#x60;. If enabled, and PingOne receives one of the following supported protocol logout requests - an OpenID Connect (OIDC) relying party (RP)-initiated logout at &#x60;/as/signoff&#x60;, a WS-Federation wa&#x3D;wsignout1.0 request at &#x60;/wsf/prp/{appId}&#x60;, a SAML 2.0 SLO request from a SAML application at &#x60;/saml20/idp/slo&#x60;, a SAML 2.0 SLO request from a SAML IdP at &#x60;/saml20/sp/slo&#x60;, or an HTTP GET request at &#x60;/saml20/startslo&#x60; - PingOne sends the following logout requests to applications and IdPs associated with the same session - OIDC front-channel logout requests to OIDC-based applications, WS-Federation wa&#x3D;wsignoutcleanup1.0 cleanup requests to WS-FED applications, SAML 2.0 SLO to and from SAML applications, and SAML 2.0 SLO to and from SAML IdPs. PingOne sends asynchronous OIDC and WS-Federation logout messages first, followed by SAML 2.0 logout messages. | 
**EnableAltOidcPostLogoutUriValidation** | **bool** | When set to &#x60;true&#x60;, enables validation of the &#x60;post_logout_redirect_uri&#x60; parameter for Post Signoff (Cross-Protocol) against the values for the &#x60;postLogoutRedirectUris&#x60; property. This is applicable only when the request does not include the &#x60;id_token_hint&#x60; parameter or includes one, but without a valid ID token as its value. When enabled, PingOne uses these redirect URIs instead of the application&#39;s signoff URLs. Note that when cross-protocol logout is enabled, this setting is automatically enabled and can&#39;t be disabled. | 
**PostLogoutRedirectUris** | Pointer to **[]string** | The URLs that the browser can be redirected to after logout. Each entry must be an absolute URL, and cannot contain a fragment component. Case-insensitive matching is used to determine whether the URI in the request is allowed. Wildcards are not accepted. PingOne always validates &#x60;post_logout_redirect_uri&#x60; values against this list for requests sent to &#x60;/as/signoff&#x60; and &#x60;/saml20/startslo&#x60;. If there is no match, PingOne aborts the logout requests. If &#x60;enableAltOidcPostLogoutUriValidation&#x60; is enabled, the &#x60;post_logout_redirect_uri&#x60; value must match one of these URLs exactly when the OIDC RP-initiated request does not include the &#x60;id_token_hint&#x60; parameter or includes one without a valid ID token as its value, and the request includes the &#x60;post_logout_redirect_uri&#x60; parameter. For WS-Federation sign-off requests to &#x60;/wsf/prp/&lt;appId&gt;&#x60;, PingOne always validates the &#x60;wreply&#x60; value against this list. If there is no match, PingOne aborts the logout requests. | [optional] [default to []]

## Methods

### NewLogoutSettings

`func NewLogoutSettings(enableCrossProtocolSLO bool, enableAltOidcPostLogoutUriValidation bool, ) *LogoutSettings`

NewLogoutSettings instantiates a new LogoutSettings object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewLogoutSettingsWithDefaults

`func NewLogoutSettingsWithDefaults() *LogoutSettings`

NewLogoutSettingsWithDefaults instantiates a new LogoutSettings object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEnvironment

`func (o *LogoutSettings) GetEnvironment() ObjectEnvironment`

GetEnvironment returns the Environment field if non-nil, zero value otherwise.

### GetEnvironmentOk

`func (o *LogoutSettings) GetEnvironmentOk() (*ObjectEnvironment, bool)`

GetEnvironmentOk returns a tuple with the Environment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvironment

`func (o *LogoutSettings) SetEnvironment(v ObjectEnvironment)`

SetEnvironment sets Environment field to given value.

### HasEnvironment

`func (o *LogoutSettings) HasEnvironment() bool`

HasEnvironment returns a boolean if a field has been set.

### GetEnableCrossProtocolSLO

`func (o *LogoutSettings) GetEnableCrossProtocolSLO() bool`

GetEnableCrossProtocolSLO returns the EnableCrossProtocolSLO field if non-nil, zero value otherwise.

### GetEnableCrossProtocolSLOOk

`func (o *LogoutSettings) GetEnableCrossProtocolSLOOk() (*bool, bool)`

GetEnableCrossProtocolSLOOk returns a tuple with the EnableCrossProtocolSLO field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnableCrossProtocolSLO

`func (o *LogoutSettings) SetEnableCrossProtocolSLO(v bool)`

SetEnableCrossProtocolSLO sets EnableCrossProtocolSLO field to given value.


### GetEnableAltOidcPostLogoutUriValidation

`func (o *LogoutSettings) GetEnableAltOidcPostLogoutUriValidation() bool`

GetEnableAltOidcPostLogoutUriValidation returns the EnableAltOidcPostLogoutUriValidation field if non-nil, zero value otherwise.

### GetEnableAltOidcPostLogoutUriValidationOk

`func (o *LogoutSettings) GetEnableAltOidcPostLogoutUriValidationOk() (*bool, bool)`

GetEnableAltOidcPostLogoutUriValidationOk returns a tuple with the EnableAltOidcPostLogoutUriValidation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnableAltOidcPostLogoutUriValidation

`func (o *LogoutSettings) SetEnableAltOidcPostLogoutUriValidation(v bool)`

SetEnableAltOidcPostLogoutUriValidation sets EnableAltOidcPostLogoutUriValidation field to given value.


### GetPostLogoutRedirectUris

`func (o *LogoutSettings) GetPostLogoutRedirectUris() []string`

GetPostLogoutRedirectUris returns the PostLogoutRedirectUris field if non-nil, zero value otherwise.

### GetPostLogoutRedirectUrisOk

`func (o *LogoutSettings) GetPostLogoutRedirectUrisOk() (*[]string, bool)`

GetPostLogoutRedirectUrisOk returns a tuple with the PostLogoutRedirectUris field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPostLogoutRedirectUris

`func (o *LogoutSettings) SetPostLogoutRedirectUris(v []string)`

SetPostLogoutRedirectUris sets PostLogoutRedirectUris field to given value.

### HasPostLogoutRedirectUris

`func (o *LogoutSettings) HasPostLogoutRedirectUris() bool`

HasPostLogoutRedirectUris returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


