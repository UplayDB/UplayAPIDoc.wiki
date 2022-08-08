# Get Applications Parameters
## GET /v1/applications/:AppId/parameters

# Request
> **Method**: `GET`
>
> **NeedAuth**: NO
>
> **Parameters**:
> :AppId = Same as header AppId
>
> **Headers**:
> | **Name** | **Example** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `Ubi-AppId` | *f68a4bb5-608a-4ff2-8123-be8ef797e0a6* | Yes | Uplay Application Id, specially for every usercase (!!Demux!!) |

# Response
> ## 200 OK
> **JSON**:
```
{
    "parameters": {
        "us-usersSecurityRecaptcha": {
            "fields": {
                "recaptchaMandatoryCreateUser": false,
                "recaptchaMandatoryResetPassword": false,
                "recaptchaMandatoryUpdateUserEmailValidationCode": false,
                "recaptchaMandatoryCreateUserEmailValidationCode": false
            },
            "relatedPopulation": null
        },
        "us-staging": {
            "fields": {
                "spaceId": "e17be87d-2996-4f3b-97c4-19bb2dae2933"
            },
            "relatedPopulation": null
        },
        "us-profilesSecurityTwoFactorAuthentication": {
            "fields": {
                "twoFactorAuthenticationEnabled": true,
                "rememberDeviceEnabled": true
            },
            "relatedPopulation": null
        },
        "us-profilesSecurityRecaptcha": {
            "fields": {
                "recaptchaMandatoryLogin": true,
                "recaptchaMandatorySend2fa": false
            },
            "relatedPopulation": null
        },
        "virtual-event": {
            "fields": {
                "populations": ["VirtualEventPopulations.Host"],
                "spaceId": "dd22d322-bda6-4447-9944-fe921665f3eb"
            },
            "relatedPopulation": null
        },
        "uplayPc-clientConfigs": {
            "fields": {
                "ubisoftConnectOverlayUrl": "https://{env}overlay.cdn.ubisoft.com/default/?microApp={microApp}&microAppParams={microAppParams}&spaceId={spaceId}&applicationId={applicationId}&profileId={profileId}&platform={platform}&locale={locale}&ubiTicket={ubiTicket}&env={environment}&deviceType=desktop&playerSessionId={playerSessionId}&country={country}"
            },
            "relatedPopulation": null
        },
        "us-usersSecurityEmailValidation": {
            "fields": {
                "emailValidationCodeEnabled": false
            },
            "relatedPopulation": null
        },
        "us-sdkServerUrlsPlaceholders": {
            "fields": {
                "baseurl_aws": {
                    "Standard": "https://ue1-{env}s2s-ubiservices.ubi.com",
                    "China": "https://s2s-ubiservices.ubisoft.cn"
                },
                "baseurl_msr": {
                    "Standard": "https://{env}s2s-ubiservices.ubi.com",
                    "China": "https://s2s-ubiservices.ubisoft.cn"
                }
            },
            "relatedPopulation": null
        },
        "us-sdkClientUrlsPlaceholders": {
            "fields": {
                "baseurl_aws": {
                    "Standard": "https://{env}public-ubiservices.ubi.com",
                    "China": "https://public-ubiservices.ubisoft.cn",
                    "China_GAAP": "https://gaap.ubiservices.ubi.com:12000"
                },
                "baseurl_msr": {
                    "Standard": "https://msr-{env}public-ubiservices.ubi.com",
                    "China": "https://public-ubiservices.ubisoft.cn",
                    "China_GAAP": "https://gaap.ubiservices.ubi.com:12000"
                },
                "baseurl_ws": {
                    "Standard": "wss://{env}public-ws-ubiservices.ubi.com",
                    "China": "wss://public-ws-ubiservices.ubisoft.cn/",
                    "China_GAAP": "wss://gaap.ubiservices.ubi.com:16000"
                }
            },
            "relatedPopulation": null
        },
        "us-sdkClientUrls": {
            "fields": {
                "populations": "https://{env}public-ubiservices.ubi.com/{version}/profiles/me/populations"
            },
            "relatedPopulation": null
        },
        "us-sdkClientUplay": {
            "fields": {
                "ps5UplayUrl": "https://{env}overlay.cdn.ubisoft.com/default/?microApp={microApp}&microAppParams={microAppParams}&spaceId={spaceId}&applicationId={applicationId}&profileId={profileId}&platform={platform}&locale={locale}&sdkVersion={sdkVersion}&ubiTicket={ubiTicket}&firstPartyToken={firstPartyToken}&env={environment}&deviceType=tv&playerSessionId={playerSessionId}",
                "scarlettUplayWebCompletionUrl": "about:blank",
                "scarlettUplayUWPLaunchUrl": "Ms-xbl-55C5EE27://default?isUbisoftConnect=true&baseURL={env}overlay.cdn.ubisoft.com/default/&microApp={microApp}&microAppParams={microAppParams}&spaceId={spaceId}&applicationId={applicationId}&profileId={profileId}&platform={platform}&locale={locale}&sdkVersion={sdkVersion}&env={environment}&deviceType=tv&playerSessionId={playerSessionId}",
                "scarlettUplayWebLaunchUrl": "https://{env}overlay.cdn.ubisoft.com/default/?microApp={microApp}&microAppParams={microAppParams}&spaceId={spaceId}&applicationId={applicationId}&profileId={profileId}&platform={platform}&locale={locale}&sdkVersion={sdkVersion}&ubiTicket={ubiTicket}&firstPartyToken={firstPartyToken}&env={environment}&deviceType=tv&playerSessionId={playerSessionId}",
                "xoneUplayUWPLaunchUrl": "Ms-xbl-55C5EE27://default?isUbisoftConnect=true&baseURL={env}overlay.cdn.ubisoft.com/default/&microApp={microApp}&microAppParams={microAppParams}&spaceId={spaceId}&applicationId={applicationId}&profileId={profileId}&platform={platform}&locale={locale}&sdkVersion={sdkVersion}&env={environment}&deviceType=tv&playerSessionId={playerSessionId}",
                "xoneUplayWebLaunchUrl": "https://{env}overlay.cdn.ubisoft.com/default/?microApp={microApp}&microAppParams={microAppParams}&spaceId={spaceId}&applicationId={applicationId}&profileId={profileId}&platform={platform}&locale={locale}&sdkVersion={sdkVersion}&ubiTicket={ubiTicket}&firstPartyToken={firstPartyToken}&env={environment}&deviceType=tv&playerSessionId={playerSessionId}",
                "xoneUplayWebCompletionUrl": "about:blank",
                "ps4UplayUrl": "https://{env}overlay.cdn.ubisoft.com/default/?microApp={microApp}&microAppParams={microAppParams}&spaceId={spaceId}&applicationId={applicationId}&profileId={profileId}&platform={platform}&locale={locale}&sdkVersion={sdkVersion}&ubiTicket={ubiTicket}&firstPartyToken={firstPartyToken}&env={environment}&deviceType=tv&playerSessionId={playerSessionId}&psEnterButton={psEnterButton}",
                "psnUplayClientId": "171ca84a-371e-412b-a807-6531f3f1e454",
                "androidUplayWebCompletionUrl": "ubisoftconnectscheme:",
                "androidUplayWebLaunchUrl": "https://{env}overlay.cdn.ubisoft.com/default/?microApp={microApp}&microAppParams={microAppParams}&spaceId={spaceId}&applicationId={applicationId}&platform={platform}&locale={locale}&sdkVersion={sdkVersion}&ticket={ticket}&env={environment}&playerSessionId={playerSessionId}&deviceType=phone&isStandalone=false",
                "iosUplayWebCompletionUrl": "ubisoftconnectscheme:",
                "iosUplayWebLaunchUrl": "https://{env}overlay.cdn.ubisoft.com/default/?microApp={microApp}&microAppParams={microAppParams}&spaceId={spaceId}&applicationId={applicationId}&platform={platform}&locale={locale}&sdkVersion={sdkVersion}&ticket={ticket}&env={environment}&playerSessionId={playerSessionId}&deviceType=phone&isStandalone=false"
            },
            "relatedPopulation": null
        },
        "us-sdkClientRemoteGaming": {
            "fields": {
                "remoteGamingNetworkDelayTTLSec": 1
            },
            "relatedPopulation": null
        },
        "us-sdkClientLogin": {
            "fields": {
                "populationHttpRequestOptimizationEnabled": true,
                "populationHttpRequestOptimizationRetryCount": 0,
                "populationHttpRequestOptimizationRetryTimeoutIntervalMsec": 5000,
                "populationHttpRequestOptimizationRetryTimeoutIncrementMsec": 1000
            },
            "relatedPopulation": null
        },
        "us-sdkClientGlobalAppConfig": {
            "fields": {
                "mobileDeviceEmailsDaysTTL": 90
            },
            "relatedPopulation": null
        },
        "us-sdkClientFleet": {
            "fields": {
                "title": "",
                "profiles": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/title/{title}/",
                "profiles_all": "https://{env}public-ubiservices.ubi.com/{version}/profiles/title/{title}/",
                "spaces": "https://{env}public-ubiservices.ubi.com/{version}/spaces/{spaceId}/title/{title}/",
                "spaces_all": "https://{env}public-ubiservices.ubi.com/{version}/spaces/title/{title}/",
                "applications": "https://{env}public-ubiservices.ubi.com/{version}/applications/{applicationId}/title/{title}/",
                "applications_all": "https://{env}public-ubiservices.ubi.com/{version}/applications/title/{title}/"
            },
            "relatedPopulation": null
        },
        "us-sdkClientFeaturesSwitches": {
            "fields": {
                "populationsAutomaticUpdate": true,
                "forcePrimarySecondaryStoreSyncOnReturnFromBackground": true
            },
            "relatedPopulation": null
        },
        "us-sdkClientClub": {
            "fields": {
                "dynamicPanelUrl": "https://{env}public-ubiservices.ubi.com/v1/profiles/{profileId}/club/dynamicPanel/MyProfile.png?spaceId={spaceId}&noRedirect=true",
                "ps4ClubWebsite": "https://static8.cdn.ubi.com/u/sites/uplay/index.html",
                "ps4ClubWebsiteArguments": "url=/games/{deepLink}&spaceId={spaceId}&applicationId={applicationId}&context={context}&env={clubEnvName}&genomeid={applicationId}&actioncompleted={actionCompletedList}&ussdkversion={usSdkVersionName}&debug={debug}{geometry}&ticket={ticket}&profileid={profileId}",
                "ps4PsnoLaunchPath": "psno://localhost/?response_type=code&client_id=171ca84a-371e-412b-a807-6531f3f1e454&scope=psn%3As2s&redirect_uri={ps4ClubWebsiteUrlEncoded}&state={ps4ClubWebsiteArgumentsPsnoEncoded}",
                "xoneLaunchPath": "Ms-xbl-55C5EE27://default?url=/games/{deepLink}&context={context}&titleid={gameTitleId}&env={clubEnvName}&genomeid={applicationId}&actioncompleted={actionCompletedList}&debug={debug}&spaceId={spaceId}&applicationId={applicationId}",
                "switchClubWebsiteUrl": "https://static8.cdn.ubi.com/u/sites/UbisoftClub/NintendoSwitch/index.html?url=/games/{deepLink}&ussdkversion={usSdkVersionName}&env={clubEnvName}&actioncompleted={actionCompletedList}&forceLang={forceLang}&profileId={profileId}&ticket={ticket}&context={context}&debug={debug}&spaceId={spaceId}&applicationId={applicationId}",
                "stadiaClubWebsiteUrl": "https://static8.cdn.ubi.com/u/sites/UbisoftClub/Stadia/index.html?url=/games/{deepLink}&spaceId={spaceId}&applicationId={applicationId}&profileId={profileId}&env={env}&displayMode={displayMode}&locale={locale}&actioncompleted={actionCompletedList}&jotunVersion={jotunVersion}&jotunBinaryVersion={jotunBinaryVersion}&ticket={ticket}",
                "psApiClubWebsite": "https://static8.cdn.ubi.com/u/sites/uplay/index.html",
                "psApiClubWebsiteArguments": "url=/games/{deepLink}&spaceId={spaceId}&applicationId={applicationId}&context={context}&env={clubEnvName}&genomeid={applicationId}&actioncompleted={actionCompletedList}&ussdkversion={usSdkVersionName}&debug={debug}{geometry}&ticket={ticket}&profileId={profileId}&psEnterButton={psEnterButton}",
                "psApiPsnoLaunchPath": "psno://localhost/?response_type=code&client_id=171ca84a-371e-412b-a807-6531f3f1e454&scope=psn%3As2s&redirect_uri={psApiClubWebsiteUrlEncoded}&state={psApiClubWebsiteArgumentsPsnoEncoded}"
            },
            "relatedPopulation": null
        },
        "us-sdkClientChina": {
            "fields": {
                "tLogApplicationId": "",
                "tLogApplicationKey": "",
                "tLogApplicationName": "",
                "websocketHost": "public-ws-ubiservices.ubi.com"
            },
            "relatedPopulation": null
        }
    }
}
```