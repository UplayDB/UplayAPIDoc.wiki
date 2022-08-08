# Get Get Spaces Parameters
## GET /v1/spaces/:SpaceId/parameters

# Request
> **Method**: `GET`
>
> **NeedAuth**: NO
>
> **Parameters**:
> :SpaceId = SpaceId from Application
>
> **Headers**:
> | **Name** | **Example** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `Ubi-AppId` | *f68a4bb5-608a-4ff2-8123-be8ef797e0a6* | Yes | Uplay Application Id, specially for every usercase |

# Response
> ## 200 OK
> **JSON**:
```
{
    "parameters": {
        "us-simulation": {
            "fields": {
                "timeoffsetminutes": 0
            },
            "relatedPopulation": null
        },
        "us-sdkClientUrls": {
            "fields": {
                "sandboxesBaseUrl": "https://msr-{env}public-ubiservices.ubi.com",
                "allConnections": "https://{env}public-ubiservices.ubi.com/{version}/profiles/connections",
                "allProfilesApplications": "https://msr-{env}public-ubiservices.ubi.com/{version}/profiles/applications",
                "allProfilesEntities": "https://{env}public-ubiservices.ubi.com/{version}/profiles/entities",
                "allProfilesStats": "https://{env}public-ubiservices.ubi.com/{version}/profiles/stats",
                "allSpacesEntities": "https://{env}public-ubiservices.ubi.com/{version}/spaces/entities",
                "allSpacesItems": "https://{env}public-ubiservices.ubi.com/{version}/spaces/items",
                "allSpacesOffers": "https://{env}public-ubiservices.ubi.com/{version}/spaces/offers",
                "applications": "https://{env}public-ubiservices.ubi.com/{version}/applications/{applicationId}/configuration",
                "applicationsMetadata": "https://{env}public-ubiservices.ubi.com/{version}/applications",
                "applicationsParameters": "https://{env}public-ubiservices.ubi.com/{version}/applications/{applicationId}/parameters",
                "challenge": "https://{env}public-ubiservices.ubi.com/{version}/spaces/{spaceId}/challenges",
                "challengeProgression": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/challenges/progressions",
                "configsEvents": "https://{env}public-ubiservices.ubi.com/{version}/spaces/{spaceId}/configs/events",
                "connections": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/connections",
                "events": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/events",
                "friends": "https://msr-{env}public-ubiservices.ubi.com/{version}/profiles/me/friends",
                "gamesPlayed": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/gamesplayed",
                "moderation": "https://{env}public-ubiservices.ubi.com/{version}/spaces/{spaceId}/moderation/{text}",
                "moderationPOST": "https://{env}public-ubiservices.ubi.com/{version}/spaces/{spaceId}/moderation",
                "news": "https://msr-{env}public-ubiservices.ubi.com/{version}/profiles/me/news",
                "policies": "https://{env}public-ubiservices.ubi.com/{version}/policies",
                "profiles": "https://{env}public-ubiservices.ubi.com/{version}/profiles",
                "profilesActions": "https://msr-{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/club/actions",
                "profilesApplications": "https://msr-{env}public-ubiservices.ubi.com/{version}/profiles/me/applications",
                "profilesChallenges": "https://msr-{env}public-ubiservices.ubi.com/{version}/profiles/me/club/challenges",
                "profilesEntities": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/entities",
                "profilesExternal": "https://{env}public-ubiservices.ubi.com/{version}/profiles/external",
                "profilesInventory": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/inventory",
                "profilesInventoryExpiredDetails": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/inventory/expiredDetails",
                "profilesInventoryInstances": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/inventory/instances",
                "profilesInventoryInstancesTransactions": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/inventory/instances/transactions",
                "profilesInventoryPrimarystore": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/inventory/primarystore",
                "profilesInventoryTransactions": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/inventory/transactions",
                "profilesLeaderboard": "https://{env}public-ubiservices.ubi.com/{version}/profiles/ranks",
                "profilesMeBattlepassesSeasons": "https://{env}public-ubiservices.ubi.com/{version}/profiles/me/battlepasses/seasons",
                "profilesMeCommunityChallenges": "https://msr-{env}public-ubiservices.ubi.com/{version}/profiles/me/club/communityChallenges",
                "profilesMeEvents": "https://{env}public-ubiservices.ubi.com/{version}/profiles/me/events",
                "profilesMeInventoryPrimarystore": "https://{env}public-ubiservices.ubi.com/{version}/profiles/me/inventory/primarystore",
                "profilesMeLeaderboard": "https://{env}public-ubiservices.ubi.com/{version}/profiles/me/ranks",
                "profilesNotifications": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/notifications",
                "profilesNotificationsBatch": "https://{env}public-ubiservices.ubi.com/{version}/profiles/notifications",
                "profilesProfileChallenges": "https://msr-{env}public-ubiservices.ubi.com/{version}/profiles/me/club/playerchallenges",
                "profilesPreciseMatchmakingClient": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/matches/precise/clientstate",
                "profilesPreciseMatchmakingMatch": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/matches/precise/matchstate",
                "profilesRewards": "https://msr-{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/club/rewards",
                "profilesSeasonChallenges": "https://msr-{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/club/seasonchallenges?spaceId={spaceId}",
                "profilesStats": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/stats",
                "profilesStatsCard": "https://{env}public-ubiservices.ubi.com/{version}/profiles/statscard",
                "profilesUgcPhotos": "https://{env}public-ubiservices.ubi.com/{version}/profiles/ugc/photos",
                "profilesUgcPhotosOwn": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/ugc/photos",
                "profilesUgcViews": "https://{env}public-ubiservices.ubi.com/{version}/profiles/ugc/{contentId}/views",
                "profilesUgcFavorites": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/ugc/favorites",
                "profilesUgcRatings": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/ugc/ratings",
                "profilesUgcExternalVideos": "https://{env}public-ubiservices.ubi.com/{version}/profiles/ugc/externalvideos",
                "profilesUgcUpdateFavorite": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/ugc/{contentId}/favorites",
                "profilesUgcUpdateRating": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/ugc/{contentId}/ratings",
                "recommendations": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/recommendations",
                "remoteLogs": "https://{env}public-ubiservices.ubi.com/{version}/profiles/me/remotelog",
                "sandboxes": "https://msr-{env}public-ubiservices.ubi.com/{version}/spaces/{spaceId}/sandboxes",
                "spacesActions": "https://msr-{env}public-ubiservices.ubi.com/{version}/spaces/{spaceId}/actions",
                "spacesBattlepasses": "https://{env}public-ubiservices.ubi.com/{version}/spaces/{spaceId}/battlepasses",
                "spacesBattlepassesSeasons": "https://{env}public-ubiservices.ubi.com/{version}/spaces/{spaceId}/battlepasses/seasons",
                "spacesChallengepools": "https://msr-{env}public-ubiservices.ubi.com/{version}/spaces/{spaceId}/club/challengepools",
                "spacesChallenges": "https://msr-{env}public-ubiservices.ubi.com/{version}/spaces/{spaceId}/club/challenges",
                "spacesCommunityChallenges": "https://msr-{env}public-ubiservices.ubi.com/{version}/spaces/{spaceId}/club/communityChallenges",
                "spacesConfigsPrimarystore": "https://{env}public-ubiservices.ubi.com/{version}/spaces/{spaceId}/configs/primarystore",
                "spacesConfigsSsiAttributes": "https://{env}public-ubiservices.ubi.com/{version}/spaces/{spaceId}/configs/secondarystore/instances/attributes",
                "spacesConfigsSsiListsOfAttributes": "https://{env}public-ubiservices.ubi.com/{version}/spaces/{spaceId}/configs/secondarystore/instances/listsOfAttributes",
                "spacesConfigsSsiRules": "https://{env}public-ubiservices.ubi.com/{version}/spaces/{spaceId}/configs/secondarystore/instances/rules",
                "spacesConfigsUgc": "https://{env}public-ubiservices.ubi.com/{version}/spaces/{spaceId}/configs/ugc",
                "spacesEntities": "https://{env}public-ubiservices.ubi.com/{version}/spaces/{spaceId}/entities",
                "spacesItems": "https://{env}public-ubiservices.ubi.com/{version}/spaces/{spaceId}/items",
                "spacesLeaderboard": "https://{env}public-ubiservices.ubi.com/{version}/spaces/{spaceId}/leaderboards",
                "spacesNews": "https://msr-{env}public-ubiservices.ubi.com/{version}/spaces/news",
                "spacesOffers": "https://{env}public-ubiservices.ubi.com/{version}/spaces/{spaceId}/offers",
                "spacesParameters": "https://{env}public-ubiservices.ubi.com/{version}/spaces/{spaceId}/parameters",
                "spacesRewards": "https://msr-{env}public-ubiservices.ubi.com/{version}/spaces/{spaceId}/rewards",
                "spacesSeasonChallenges": "https://msr-{env}public-ubiservices.ubi.com/{version}/spaces/{spaceId}/club/seasonchallenges",
                "spacesStats": "https://{env}public-ubiservices.ubi.com/{version}/spaces/{spaceId}/communitystats",
                "spacesStatsCard": "https://{env}public-ubiservices.ubi.com/{version}/spaces/{spaceId}/communitystatscard",
                "sessions": "https://{env}public-ubiservices.ubi.com/{version}/profiles/sessions",
                "users": "https://{env}public-ubiservices.ubi.com/{version}/users",
                "tLog": "https://tglog.datamore.qq.com/{appId}/report/",
                "voicechatTokenVivox": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/voicechattoken/vivox",
                "voicechatConfigVivox": "https://{env}public-ubiservices.ubi.com/{version}/spaces/{spaceId}/configs/voicechat/vivox",
                "websocketNotifications": "wss://{env}public-ws-ubiservices.ubi.com/{version}/websocket",
                "websocketServer": "wss://{env}public-ws-ubiservices.ubi.com",
                "localization": "https://{env}public-ubiservices.ubi.com/{version}/spaces/{spaceId}/localizations/strings",
                "localizationAll": "https://{env}public-ubiservices.ubi.com/{version}/spaces/{spaceId}/localizations/strings/all",
                "personaProfile": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/persona",
                "personaSpace": "https://{env}public-ubiservices.ubi.com/{version}/profiles/persona",
                "profilesMeBattlepassesSeasonsSeasonId": "https://{env}public-ubiservices.ubi.com/{version}/profiles/me/battlepasses/seasons/{seasonId}",
                "spacesBattlepassesSeasonsSeasonId": "https://{env}public-ubiservices.ubi.com/{version}/spaces/{spaceId}/battlepasses/seasons/{seasonId}",
                "blocklist": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/blocks",
                "blocklistBlockedBy": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/blocks/blockedBy",
                "blocklistUnblock": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/blocks/{blockedProfileId}",
                "eventsDefinitions": "https://{env}public-ubiservices.ubi.com/{version}/spaces/{spaceId}/eventsDefinitions",
                "playerReportsProfile": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/reports",
                "playerReportsSpaceCategories": "https://{env}public-ubiservices.ubi.com/{version}/spaces/{spaceId}/configs/reports/categories",
                "profilesMeRoamingProfiles": "{baseurl_msr}/{version}/users/me/roamingProfiles",
                "secondaryStoreInventoryRulesExecution": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/inventory/rulesexecution",
                "telemetry": "https://{env}public-ubiservices.ubi.com/{version}/spaces/{spaceId}/global/tgdp/telemetry/receiver/telemetry",
                "usersMeOnlineStatuses": "https://{env}public-ubiservices.ubi.com/{version}/users/me/onlineStatuses",
                "usersMeOnlineStatusesManualStatus": "https://{env}public-ubiservices.ubi.com/{version}/users/me/onlineStatuses/manualStatus",
                "usersOnlineStatuses": "https://{env}public-ubiservices.ubi.com/{version}/users/onlineStatuses",
                "profilesFriends": "https://msr-{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/friends",
                "calendar": "https://{env}public-ubiservices.ubi.com/{version}/spaces/{spaceId}/calendarentries",
                "profilesUgcReportContent": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/ugc/{contentId}/reports",
                "profilesUgcRequestReportedContent": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/ugc/reports",
                "tradesGifts": null,
                "groupsInvitationsConfig": "https://{env}public-ubiservices.ubi.com/{version}/groups/{groupId}/configs/groupsinvitations",
                "groupsInvitationsInvites": "https://{env}public-ubiservices.ubi.com/{version}/groups/{groupId}/groupsinvitations/invitations",
                "groupsInvitationsJoinRequests": "https://{env}public-ubiservices.ubi.com/{version}/groups/{groupId}/groupsinvitations/joinrequests",
                "groupsInvitationsLockState": "https://{env}public-ubiservices.ubi.com/{version}/groups/{groupId}/groupsinvitations/lockstate",
                "groupsInvitationsProfiles": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/groupsInvitations",
                "groupsInvitationsUpdateInvite": "https://{env}public-ubiservices.ubi.com/{version}/groups/{groupId}/groupsinvitations/invitations/{inviteeProfileId}/state",
                "groupsInvitationsUpdateJoinRequest": "https://{env}public-ubiservices.ubi.com/{version}/groups/{groupId}/groupsinvitations/joinrequests/{requesterProfileId}/state",
                "tradesItemsGifts": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/trades/itemsgifts",
                "tradesItemsGiftsConfig": "https://{env}public-ubiservices.ubi.com/{version}/spaces/{spaceId}/configs/trades/itemsgifts",
                "profilesBattlepassesSeasons": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/battlepasses/seasons",
                "tradesOfferGifts": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/trades/offergifts",
                "tradesOfferGiftsConfig": "https://{env}public-ubiservices.ubi.com/{version}/spaces/{spaceId}/configs/trades/offergifts",
                "gamesPlayedProfiles": "https://{env}public-ubiservices.ubi.com/{version}/profiles/gamesplayed",
                "playerConsents": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/consents/categories",
                "playerConsentsCategory": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/consents/categories/{categoryName}",
                "groups": "https://{env}public-ubiservices.ubi.com/{version}/groups",
                "profilesBattlepassesSeasonsTiers": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/battlepasses/seasons/{seasonId}/tiers",
                "calendarLists": "https://{env}public-ubiservices.ubi.com/{version}/spaces/{spaceId}/calendarentrylists",
                "groupsMembers": "https://{env}public-ubiservices.ubi.com/{version}/groups/{groupId}/members",
                "groupsRetentionExpiry": "https://{env}public-ubiservices.ubi.com/{version}/groups/{groupId}/policies/retention/expiry",
                "profilesGroups": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/groups",
                "groupType": "https://{env}public-ubiservices.ubi.com/{version}/spaces/{spaceId}/grouptypes/{groupTypeId}",
                "allgroupTypes": "https://{env}public-ubiservices.ubi.com/{version}/spaces/{spaceId}/grouptypes",
                "playerPrivilegesProfile": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/playerprivileges",
                "spacesPlayerPreferencesStandard": "https://{env}public-ubiservices.ubi.com/{version}/spaces/{spaceId}/standardpreferences",
                "profilesPlayerPreferencesStandard": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/standardpreferences",
                "profilesParties": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/parties",
                "profilesToken": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/tokens/{token}",
                "tokenProfile": "https://{env}public-ubiservices.ubi.com/{version}/profiles/{profileId}/tokens",
                "spacesParties": "https://{env}public-ubiservices.ubi.com/{version}/spaces/{spaceId}/parties",
                "spacesPartiesPartyIdMembersProfileId": "https://{env}public-ubiservices.ubi.com/{version}/spaces/{spaceId}/parties/{partyId}/members/{profileId}",
                "tokenSpace": "https://{env}public-ubiservices.ubi.com/{version}/spaces/{spaceId}/tokens",
                "partyXboxSync": "https://msr-{env}public-ubiservices.ubi.com/{version}/spaces/{spaceId}/parties/{partyId}/firstPartyParameters/xblMultiplayerSessionHandleId"
            },
            "relatedPopulation": null
        },
        "us-sdkClientStorm": {
            "fields": {
                "detectConfig": "EnableDebug=false;ValidateDetect=true",
                "detectProvisioningUrl": "https://ncsa-storm.ubi.com/v1/natdetect",
                "traversalProvisioningUrl": "https://ncsa-storm.ubi.com/v1/nattraversal",
                "routerProvisioningUrl": "https://apac-storm.ubi.com/v1/router;https://emea-storm.ubi.com/v1/router;https://ncsa-storm.ubi.com/v1/router;https://ap-southeast-2-storm.ubi.com/v1/router",
                "matchmakingSandboxName": "SM_PC_LNCH_A",
                "matchmakingSandboxSpaceId": "4c29e04e-14d2-4245-a3c4-bf4703461119"
            },
            "relatedPopulation": null
        },
        "us-sdkClientSettingsWebSocketInternal": {
            "fields": {
                "maxCount": 50,
                "connectionPingIntervalSec": 30,
                "retryIncrementFactorMsec": 1500,
                "retryRandomDelayMsec": 5000,
                "retryInitialDelayMsec": 0,
                "retryMaxDelayMsec": 900000,
                "timeoutInitialDelayMsec": 30000,
                "timeoutIncrementFactorMsec": 5000
            },
            "relatedPopulation": null
        },
        "us-sdkClientSettingsWebSocketGame": {
            "fields": {
                "connectionPingIntervalSec": 30,
                "maxCount": 50,
                "retryIncrementFactorMsec": 5000,
                "retryRandomDelayMsec": 5000,
                "retryInitialDelayMsec": 5000,
                "retryMaxDelayMsec": 5000,
                "timeoutInitialDelayMsec": 30000,
                "timeoutIncrementFactorMsec": 5000
            },
            "relatedPopulation": null
        },
        "us-sdkClientSettingsSecondaryStoreSync": {
            "fields": {
                "maxCount": 10,
                "restPeriodMsec": 30000,
                "retryInitialDelayMsec": 5000,
                "retryIncrementFactorMsec": 5000,
                "retryMaxDelayMsec": 3600000,
                "retryRandomDelayMsec": 5000,
                "subscriptionAutomaticSyncPeriodInHoursGDK": 0
            },
            "relatedPopulation": null
        },
        "us-sdkClientSettingsHttpInternal": {
            "fields": {
                "maxCount": 3,
                "retryInitialDelayMsec": 5000,
                "retryIncrementFactorMsec": 5000,
                "retryMaxDelayMsec": 3600000,
                "retryRandomDelayMsec": 5000,
                "timeoutInitialDelayMsec": 30000,
                "timeoutIncrementFactorMsec": 5000
            },
            "relatedPopulation": null
        },
        "us-sdkClientSettingsHttpGame": {
            "fields": {
                "maxCount": 3,
                "retryInitialDelayMsec": 5000,
                "retryIncrementFactorMsec": 5000,
                "retryRandomDelayMsec": 5000,
                "retryMaxDelayMsec": 5000,
                "timeoutInitialDelayMsec": 30000,
                "timeoutIncrementFactorMsec": 5000
            },
            "relatedPopulation": null
        },
        "us-sdkClientSettingsCacheTTL": {
            "fields": {
                "defaultSec": 120,
                "profilesNewsSec": 900,
                "spacesNewsSec": 900,
                "profilesActionsSec": 120,
                "profilesChallengesSec": 120,
                "profilesRewardsSec": 120,
                "friendsListSec": 1800,
                "ssiAttributesAllSec": 86400,
                "ssiListsOfAttributesAllSec": 86400,
                "ssiRulesAllSec": 86400,
                "profilesChallengesStatusSeasonSec": 60,
                "challengesDefinitionSeasonSec": 180,
                "battlepassSeasonProgressionSec": 60
            },
            "relatedPopulation": null
        },
        "us-sdkClientSettings": {
            "fields": {
                "popEventsTimeoutMsec": 5000,
                "primaryStoreSyncDelayMsec": 250,
                "minBackgroundDurationForInventoryInvalidationMsec": 5000,
                "notificationTypesUpdateRandomDelayMsec": 3000,
                "xboxOneResumeFromSuspendedDelayMsec": 5000,
                "createSessionRestPeriodMSec": 3000,
                "createSessionRestRandomMSec": 5000,
                "xboxOneCloseWebsocketOnSuspendingMode": "All",
                "waitRemoteLogCompletionOnDeleteSession": false,
                "createSessionRestPeriodAfterConcurrentConnectDetectedMSec": 60000,
                "secondaryStoreInventoryRulesMode": "Disabled",
                "secondaryStoreInventoryRulesRetryDelayMsec": 2000,
                "enablePartyClientFirstPartyCompliance": false,
                "enableCrossPlayPreferenceSyncForXbox": false,
                "partyClientXblComplianceMethod": "mpsd"
            },
            "relatedPopulation": null
        },
        "us-sdkClientRemoteLogsInternal": {
            "fields": {
                "maxTextLength": 32768,
                "applicationUsed": "None",
                "applicationInformation": "None",
                "async": "None",
                "authentication": "None",
                "battlepass": "Warning",
                "challenge": "None",
                "club": "None",
                "configuration": "None",
                "connection": "None",
                "core": "None",
                "coreNotification": "None",
                "entity": "None",
                "event": "None",
                "friend": "None",
                "http": "None",
                "httpEngine": "None",
                "job": "None",
                "moderation": "Warning",
                "leaderboard": "None",
                "localization": "None",
                "mobileExtension": "None",
                "news": "None",
                "notification": "None",
                "overlay": "Warning",
                "parameters": "Warning",
                "population": "None",
                "primaryStore": "None",
                "profile": "None",
                "remoteLog": "None",
                "scheduler": "None",
                "secondaryStore": "None",
                "secondaryStoreInstantiation": "None",
                "stats": "None",
                "task": "None",
                "test": "None",
                "tLog": "Warning",
                "ugc": "Warning",
                "user": "None",
                "userContent": "None",
                "websocket": "None",
                "gamesPlayed": "None",
                "matchmaking": "None",
                "recommendations": "None",
                "uplay": "None",
                "voicechat": "None",
                "blocklist": "None",
                "mocks": "None",
                "persona": "None",
                "playerOnlineStatus": "None",
                "playerReports": "None",
                "secondaryStoreInventoryRules": "None",
                "telemetry": "None",
                "calendar": "Warning",
                "groupsInvitations": "Warning",
                "trades": "None",
                "playerConsents": "None",
                "remoteGaming": "Warning",
                "groups": "Warning",
                "playerPrivileges": "None",
                "playerPreferences": "None",
                "party": "None",
                "token": "None"
            },
            "relatedPopulation": null
        },
        "us-sdkClientRemoteLogsGame": {
            "fields": {
                "InviteMetrics": "None",
                "Friends": "None",
                "AuthenticationMetrics": "None",
                "EndGame": "None",
                "ContactMetrics": "None",
                "FlowMetrics": "None",
                "AsyncOperationMetrics": "None",
                "PingMetrics": "None",
                "Ping": "None",
                "UbiServicesNotification": "None",
                "RdvNotification": "None",
                "Planner": "None",
                "Quarantine": "None",
                "Leaderboard": "None",
                "LivePerformance": "None",
                "BE": "None",
                "CloudService": "None",
                "Matchmaking": "None",
                "Phoenix": "None",
                "Echo": "None",
                "VoiceChat": "None",
                "NetworkScheduler": "None",
                "AsyncOperation": "None",
                "Services": "None",
                "GameFlow": "None",
                "Authentication": "None",
                "Storm": "None",
                "Storm.engine": "None",
                "Storm.connection": "None",
                "Storm.lanmanager": "None",
                "Online": "None",
                "Network": "None",
                "url": "",
                "maxTextLength": 32768,
                "uncategorized": "None"
            },
            "relatedPopulation": null
        },
        "us-sdkClientNotificationsSpaceIds": {
            "fields": {
                "FriendsService": "45d58365-547f-4b45-ab5b-53ed14cc79ed",
                "BlocklistService": "45d58365-547f-4b45-ab5b-53ed14cc79ed"
            },
            "relatedPopulation": null
        },
        "us-sdkClientNotificationsInternal": {
            "fields": {
                "BATTLEPASS_TIERS_BANKED": true,
                "CLUB_REWARD_PURCHASED": true,
                "CLUB_ACTION_COMPLETED": true,
                "CLUB_CHALLENGE_THRESHOLD_REACHED": true,
                "CLUB_CHALLENGE_PARTICIPATION": true,
                "CLUB_CHALLENGE_BANKED": true,
                "CLUB_BADGE_ACQUIRED": true,
                "CLUB_CHALLENGE_COMPLETED": true,
                "FRIENDS_RELATIONSHIP_UPDATE": true,
                "SSI_INSTANCES_UPDATE": true,
                "US_CLIENT_SECONDARY_STORE_UPDATE": true,
                "US_APP_PARAMS_FULL_UPDATE": true,
                "US_APP_PARAMS_GROUP_UPDATE": true,
                "US_NOTIFICATION_MAINTENANCE": true,
                "US_SPACE_PARAMS_FULL_UPDATE": true,
                "US_SPACE_PARAMS_GROUP_UPDATE": true,
                "CHALLENGES_PROGRESSION_COMPLETED": true,
                "CHALLENGES_REWARDS_BANKED": true,
                "US_CONCURRENT_CONNECT_DETECTED": true,
                "BLOCKLIST_ADD": true,
                "BLOCKLIST_ADDED": true,
                "BLOCKLIST_REMOVE": true,
                "BLOCKLIST_REMOVED": true,
                "FRIENDS_INFO_UPDATED": true,
                "FRIENDS_RELATIONSHIP_TRIGGER": true,
                "GROUPSINVITATIONS_GROUP_UPDATED": true,
                "GROUPSINVITATIONS_GROUP_LOCK_UPDATED": true,
                "GROUPSINVITATIONS_INVITATION_ACCEPTED": true,
                "GROUPSINVITATIONS_INVITATION_CANCELLED": true,
                "GROUPSINVITATIONS_INVITATION_DECLINED": true,
                "GROUPSINVITATIONS_INVITATION_EXPIRED": true,
                "GROUPSINVITATIONS_INVITATION_SENT": true,
                "GROUPSINVITATIONS_JOINREQUEST_ACCEPTED": true,
                "GROUPSINVITATIONS_JOINREQUEST_CANCELLED": true,
                "GROUPSINVITATIONS_JOINREQUEST_DECLINED": true,
                "GROUPSINVITATIONS_JOINREQUEST_EXPIRED": true,
                "GROUPSINVITATIONS_JOINREQUEST_SENT": true,
                "PARTY_PARTY_CREATED": true,
                "PARTY_PARTY_UPDATED": true,
                "PARTY_MEMBER_UPDATED": true,
                "PARTY_PARTY_DELETED": true,
                "PARTY_MEMBER_REMOVED": true,
                "PARTY_INVITATION_SENT": true,
                "PARTY_INVITATION_ACCEPTED": true,
                "PARTY_INVITATION_DECLINED": true,
                "PARTY_INVITATION_CANCELLED": true,
                "PARTY_PARTY_EXPIRY_RENEWED": true,
                "PARTY_PARTY_LOCKSTATE_UPDATED": true,
                "PARTY_INVITATION_WORKFLOW_STARTED": true,
                "PARTY_INVITATION_EXPIRED": true,
                "PARTY_JOINREQUEST_SENT": true,
                "PARTY_JOINREQUEST_ACCEPTED": true,
                "PARTY_JOINREQUEST_DECLINED": true,
                "PARTY_JOINREQUEST_CANCELLED": true,
                "PARTY_JOINREQUEST_EXPIRED": true
            },
            "relatedPopulation": null
        },
        "us-sdkClientNotificationsGame": {
            "fields": {
                "GAMESERVER_CRASHED": true,
                "UBICONNECT_VISUAL_NOTIFICATION": true,
                "PRESENCE_UPDATED": true,
                "NOTIFICATION_PARTY_INVITE": true,
                "MATCH_END": true,
                "ENDGAME_RESPONSE_READY": true,
                "MMR_ROLLBACK": true,
                "REFRESH_CLIENTCONFIG": true,
                "PUBLIC_ANNOUNCEMENT": true,
                "additionalSpaces": []
            },
            "relatedPopulation": null
        },
        "us-sdkClientFeaturesSwitches": {
            "fields": {
                "applicationUsed": true,
                "applicationInformation": true,
                "battlepass": true,
                "challenge": false,
                "clubApplication": true,
                "clubDynamicPanel": true,
                "clubService": true,
                "createSession": true,
                "entitiesProfile": true,
                "entitiesSpace": true,
                "event": true,
                "extendSession": true,
                "firstPartyAccessToMultiplayerInformation": true,
                "friendsLookup": true,
                "friendsRequest": true,
                "friendsUplayProfile": true,
                "httpClient": true,
                "leaderboardMe": true,
                "leaderboardProfiles": true,
                "leaderboardSpaces": true,
                "mobileExtensionProfilesExternal": true,
                "mobileExtensionUsersManagement": true,
                "moderation": true,
                "news": true,
                "notificationDynamicUpdate": true,
                "notificationRequestConnections": true,
                "notificationSend": true,
                "notificationSendBatch": true,
                "notificationSendNoBroker": true,
                "notificationWebsocket": true,
                "notificationRemoteLogReceivedData": false,
                "populations": true,
                "populationsAutomaticUpdate": true,
                "primarySecondaryStoreForceSyncAtLogin": true,
                "primaryStore": true,
                "primaryStoreAutomaticFetch": true,
                "primaryStoreCatalogGetGameMediaType": false,
                "primaryStoreSendEvent": true,
                "profiles": true,
                "secondaryStore": true,
                "secondaryStoreInstantiation": false,
                "secondaryStoreTransactions": true,
                "sessionTicket": true,
                "stats": true,
                "syncOnResumeToForegroundForNintendoSwitch": false,
                "tlog": true,
                "ugc": false,
                "users": true,
                "usersCreateAndLink": true,
                "usersLegalOptins": true,
                "webSocketClient": true,
                "gamesPlayed": true,
                "matchmaking": true,
                "recommendations": true,
                "uplay": true,
                "voicechat": true,
                "localization": true,
                "persona": true,
                "blocklist": true,
                "mocks": false,
                "playerOnlineStatus": true,
                "playerReports": true,
                "secondaryStoreInventoryRules": true,
                "telemetry": false,
                "trades": true,
                "eventsDefinitions": true,
                "friendsSpaceSpecific": false,
                "calendar": true,
                "groupsInvitations": true,
                "playerConsents": true,
                "parameters": true,
                "remoteGaming": true,
                "groups": true,
                "playerPrivileges": true,
                "playerPreferences": true,
                "party": true,
                "token": true
            },
            "relatedPopulation": null
        },
        "uplayPc-clientConfigs": {
            "fields": {
                "crashReportingEnabled": true
            },
            "relatedPopulation": null
        },
        "ubiConnect-microApplicationOverrides": {
            "fields": {
                "addGamePageApplications": [{
                    "appName": "help",
                    "spaceId": "c37b360f-f37a-424a-b9ef-a742ac47f936",
                    "order": 5
                }]
            },
            "relatedPopulation": null
        },
        "r6q-resources": {
            "fields": {
                "dummy": "1",
                "TextChatBadWordsFileCdnDownloadUrls": "https://d12lwku5zw3sy2.cloudfront.net",
                "TextChatBadWordsFileName": "Censorship.txt"
            },
            "relatedPopulation": null
        },
        "r6q-redirections": {
            "fields": {
                "Y0C0_2_C6542201_D1374130_S44307_1247908_PROD": "PIONEER_PROD_TTS",
                "Y0C0_2_C6542201_D1374130_S44307_1247908": "PIONEER_PROD_TTS",
                "beta_C6096366_D1240329_S41944_932249_PROD": "",
                "beta_C6096366_D1240329_S41944_932249": "",
                "Y0C0_1_C6515335_D1368834_S44307_1231363": "PIONEER_STG_VMC",
                "Y0C0_1_C6515335_D1368834_S44307_1231363_PROD": "PIONEER_STG_VMC",
                "Y0C1_1_C6528078_D1371408_S44619_1239915": "PIONEER_PROD_SRM",
                "Y0C1_1_C6528078_D1371408_S44619_1239915_PROD": "PIONEER_PROD_SRM",
                "Y0C0_2_C6552505_D1374130_S44307_1254202": "PIONEER_STG_EVENT",
                "Y0C0_2_C6552505_D1374130_S44307_1254202_PROD": "PIONEER_STG_EVENT",
                "Y0C1_2_1_C6595721_D1380282_S45079_1278136": "PIONEER_STG_EVENT",
                "Y0C1_2_1_C6595721_D1380282_S45079_1278136_PROD": "PIONEER_STG_EVENT",
                "Y0C1_2_1_C6604441_D1380282_S45079_1280144": "PIONEER_STG_EVENT",
                "Y0C1_2_1_C6604441_D1380282_S45079_1280144_PROD": "PIONEER_STG_EVENT",
                "Y0C1_2_1_C6608468_D1380282_S45079_1280979": "PIONEER_STG_EVENT",
                "Y0C1_2_1_C6608468_D1380282_S45079_1280979_PROD": "PIONEER_STG_EVENT"
            },
            "relatedPopulation": null
        },
        "r6q-maintenance": {
            "fields": {
                "main_C4218657_D733977_S35627_152736_Release": {
                    "startDate": "2019-09-16T14:15:00Z",
                    "stopDate": "2019-09-16T14:20:00Z",
                    "countdownTime": "0000D00H15M00s000m",
                    "description": "September 22 - Test1"
                },
                "main_C5673171_D1098308_S39667_684480_Release": {
                    "startDate": "2020-10-05T18:20:00Z",
                    "stopDate": "2020-10-05T18:25:01Z",
                    "countdownTime": "0000D00H05M00s000m",
                    "description": "Testing the notification system"
                },
                "Y0C0_2_C6542201_D1374130_S44307_1247908": {
                    "startDate": "2021-11-08T17:00:00Z",
                    "stopDate": "2021-11-08T17:56:59Z",
                    "countdownTime": "0000D00H00M00s000m",
                    "description": "adding maintenance for the TTSs "
                }
            },
            "relatedPopulation": null
        },
        "r6q-gameserver-ping-urls": {
            "fields": {
                "sa-east-1": "ec2.sa-east-1.amazonaws.com",
                "eu-west-2": "ec2.eu-west-2.amazonaws.com",
                "eu-west-1": "ec2.eu-west-1.amazonaws.com",
                "eu-central-1": "ec2.eu-central-1.amazonaws.com",
                "ca-central-1": "ec2.ca-central-1.amazonaws.com",
                "ap-northeast-1": "ec2.ap-northeast-1.amazonaws.com",
                "ap-southeast-2": "ec2.ap-southeast-2.amazonaws.com",
                "ap-southeast-1": "ec2.ap-southeast-1.amazonaws.com",
                "ap-northeast-2": "ec2.ap-northeast-2.amazonaws.com",
                "ap-south-1": "ec2.ap-south-1.amazonaws.com",
                "us-west-2": "ec2.us-west-2.amazonaws.com",
                "us-west-1": "ec2.us-west-1.amazonaws.com",
                "us-east-1": "ec2.us-east-1.amazonaws.com",
                "us-east-2": "ec2.us-east-2.amazonaws.com"
            },
            "relatedPopulation": null
        },
        "r6q-gameserver-logs": {
            "fields": {
                "NetObject": "{ \"sample\" : 5, \"level\": \"Warning\"}",
                "NetworkScheduler": "{ \"sample\" : 5, \"level\": \"Warning\"}",
                "OnlineServices": "{ \"sample\" : 5, \"level\": \"Warning\"}",
                "NetPlayer": "{ \"sample\" : 5, \"level\": \"Warning\"}",
                "NetSession": "{ \"sample\" : 5, \"level\": \"Warning\"}",
                "Network": "{ \"sample\" : 5, \"level\": \"Warning\"}",
                "GameCommand": "{ \"sample\" : 5, \"level\": \"Warning\"}",
                "MPMonitoring": "{ \"sample\" : 5, \"level\": \"Warning\"}",
                "BloombergMetrics": "{ \"sample\" : 5, \"level\": \"Info\"}",
                "Ubiservices": "{ \"sample\" : 5, \"level\": \"Warning\"}",
                "Hydra": "{ \"sample\" : 5, \"level\": \"Info\"}",
                "CloudService": "{ \"sample\" : 5, \"level\": \"Warning\"}",
                "Echo": "{ \"sample\" : 5, \"level\": \"Error\"}",
                "FX": "{ \"sample\" : 5, \"level\": \"Off\"}",
                "FlowMetrics": "{ \"sample\" : 5, \"level\": \"Info\"}",
                "AsyncOperationMetrics": "{ \"sample\" : 5, \"level\": \"Warning\"}",
                "AI": "{ \"sample\" : 5, \"level\": \"Off\"}",
                "AsyncOperation": "{ \"sample\" : 5, \"level\": \"Off\"}"
            },
            "relatedPopulation": null
        },
        "r6q-gameserver-deployed-regions": {
            "fields": {
                "Y0C0_2_C6542201_D1374130_S44307_1247908": "us-east-1,us-west-2,sa-east-1,eu-central-1,eu-west-1,ap-south-1,ap-southeast-1,ap-northeast-1,ap-southeast-2",
                "Y0C1_2_1_C6608468_D1380282_S45079_1280979": "us-east-1,us-west-2,ap-south-1,ap-northeast-1,ap-southeast-1,ap-southeast-2,eu-central-1,eu-west-1,sa-east-1"
            },
            "relatedPopulation": null
        },
        "r6q-gameserver-config": {
            "fields": {
                "MATCHMAKING.select_map_with_mia_ops_PVE_Quickplay": true,
                "MATCHMAKING.select_map_with_mia_ops_PVE_Crisis": false,
                "MATCHMAKING.select_map_with_mia_ops_PVE_Pandemic": false,
                "ubi_services_logs.DefaultLogLevel": "Warning",
                "UBI_SERVICES_LOGS.EnableVerbose": false,
                "UBI_SERVICES_LOGS.LogLevel": 1,
                "gs_flow.check_mm_session_after_allocation": true,
                "gameserver_flow.check_mm_session_after_allocation": true
            },
            "relatedPopulation": null
        },
        "r6q-feature-switches": {
            "fields": {
                "trial.service_enabled": false,
                "beta.service_enabled": false,
                "reward.service_enabled": true,
                "challenge.service_enabled": true,
                "product.service_enabled": true,
                "recommendation.service_enabled": true,
                "authentication.service_enabled": true,
                "cdn.service_enabled": true,
                "cloud.service_enabled": true,
                "commerce.service_enabled": true,
                "configuration.service_enabled": true,
                "contact.service_enabled": true,
                "endgame.service_enabled": true,
                "event.service_enabled": true,
                "featsofarms.service_enabled": true,
                "friends.service_enabled": true,
                "gameconfig.service_enabled": true,
                "leaderboard.service_enabled": true,
                "livedisplay.service_enabled": true,
                "matchmaking.service_enabled": true,
                "messaging.service_enabled": true,
                "network.service_enabled": true,
                "onlineconsolecommandshop.service_enabled": true,
                "party.service_enabled": true,
                "penalties.service_enabled": true,
                "playerprofile.service_enabled": true,
                "playerStatistics.service_enabled": true,
                "playlist.service_enabled": true,
                "quarantine.service_enabled": true,
                "r6shop.service_enabled": true,
                "r6store.service_enabled": true,
                "r6vivox.service_enabled": true,
                "scryonlinemodule.service_enabled": true,
                "secondarystorage.service_enabled": true,
                "session.service_enabled": true,
                "shop.service_enabled": true,
                "terminal.service_enabled": true,
                "titlestorage.service_enabled": true,
                "uplay.service_enabled": true,
                "achievement.service_enabled": true,
                "userstorage.service_enabled": false,
                "voicechat.service_enabled": true
            },
            "relatedPopulation": null
        },
        "r6q-common-config": {
            "fields": {
                "leaderboard.qualifying_score": 25000,
                "leaderboard.current_ladder_override": [95000, 75000, 50000, 30000, 20000],
                "liveperf.loading_steps_tracking_enabled": true,
                "liveperf.tracking_enabled": true,
                "online.presence_batch_size_notifications": 45,
                "gameplay.idleDurationForAutoIdleKick": 270,
                "online.operation_timeout": "65_s",
                "matchmaking.rejoin_enabled": true
            },
            "relatedPopulation": null
        },
        "r6q-client-urls": {
            "fields": {
                "avatar_image_url_small": "https://uat-ubisoft-avatars.akamaized.net/{userID}/default_146_146.png?appId={yourAppId}",
                "avatar_image_url_medium": "https://uat-ubisoft-avatars.akamaized.net/{userID}/default_256_256.png?appId={yourAppId}",
                "avatar_image_url_large": "https://uat-ubisoft-avatars.akamaized.net/{userID}/default_Tall.png?appId={yourAppId}"
            },
            "relatedPopulation": null
        },
        "r6q-client-config": {
            "fields": {
                "uds.activity_manager_enabled": false,
                "trial.buddy_pass_enabled": false,
                "gameplaytrait.friendlyfire_0x4675d753a5": true,
                "addon.version": "",
                "connect.getRewardsUrl": "/v1/spaces/{spaceId}/global/ubiconnect/rewards/api",
                "connect.getRewardsStatesUrl": "/v1/profiles/{profileId}/global/ubiconnect/rewards/api?spaceId={spaceId}",
                "connect.getChallengesUrl": "/v1/spaces/{spaceId}/global/ubiconnect/challenges/api",
                "connect.getChallengesStatesUrl": "/v1/profiles/{profileId}/global/ubiconnect/challenges/api?spaceId={spaceId}",
                "connect.purchaseRewardUrl": "/v1/profiles/me/global/ubiconnect/rewards/api",
                "planner.events_enabled": true,
                "uds.uds_event_timeout": 1000,
                "news.cross_exposition_enabled": true,
                "matchmaking.select_map_with_mia_ops_PVE_Pandemic": false,
                "shop.redeem_url": "https://uat-redeem.ubisoft.com/rainbow-six-extraction/",
                "planner.current_crisis": 2,
                "party.squad_direct_join_enabled": false,
                "contact.fetch_avatar_enabled": true,
                "connect.app_enabled": true,
                "shop_ui.boosters_is_displayed": false,
                "shop_ui.yearpass_is_displayed": false,
                "connect.getVisualNotificationUrl": "/v1/profiles/{profileId}/global/ubiconnect/games/api/visualnotifications/{visualNotificationType}/{visualNotificationId}?spaceId={spaceId}",
                "shop_ui.weaponcharms_is_displayed": true,
                "shop_ui.weaponskins_is_displayed": true,
                "shop_ui.headgears_is_displayed": true,
                "shop_ui.uniforms_is_displayed": true,
                "shop_ui.reacttech_is_displayed": false,
                "shop_ui.bundles_is_displayed": true,
                "playlist.demo_use_alternative": false,
                "addon.download_urls": "https://addons-data.dev.r6q.ubisoft.com",
                "addon.manager_enabled": false,
                "addon.manifest_download_urls": "https://addons-manifest.dev.r6q.ubisoft.com",
                "avatar.image_url_large": "https://ubisoft-avatars.akamaized.net/{userID}/default_Tall.png?appId={yourAppId}",
                "avatar.image_url_medium": "https://ubisoft-avatars.akamaized.net/{userID}/default_256_256.png?appId={yourAppId}",
                "avatar.image_url_small": "https://ubisoft-avatars.akamaized.net/{userID}/default_146_146.png?appId={yourAppId}",
                "textchat.bad_words_filename": "text-censorship/Censorship.txt",
                "cdn.bad_words_file_cdn_download_urls": "https://gamecdn.r6q.ubisoft.com",
                "datacenter.ping_wait_between_pings_ms": 50,
                "datacenter.ping_sequential": 0,
                "datacenter.ping_timeout_ms": 500,
                "datacenter.ping_min_success": 3,
                "datacenter.num_pings": 10,
                "datacenter.ping_method": 1,
                "matchmaking.max_retries": 1,
                "matchmaking.map_exclusion_quickplay": "[]",
                "matchmaking.select_map_with_mia_ops": false,
                "matchmaking.use_gameservers": true,
                "quarantine.max_rescue_retries": 1,
                "textchat.filter_enabled": true
            },
            "relatedPopulation": null
        },
        "us-tokenServiceLimitsConfig": {
            "fields": {
                "public.maxExpirationInSeconds": 86400,
                "public.maxNumberOfCallsAllowed": 1,
                "public.maxSizeInKb": 2048,
                "public.maxTokenTypes": 10,
                "private.maxExpirationInSeconds": 86400,
                "private.maxNumberOfCallsAllowed": 100,
                "private.maxSizeInKb": 2048,
                "private.maxTokenTypes": 10,
                "public.limited.maxExpirationInSeconds": 15,
                "public.limited.maxNumberOfCallsAllowed": 1,
                "public.limited.maxSizeInKb": 2048,
                "public.limited.maxTokenTypes": 3
            },
            "relatedPopulation": null
        },
        "us-tokenServiceConfig": {
            "fields": {
                "tokenTypes.public.default": {
                    "access": "public",
                    "expirationInSeconds": 300,
                    "numberOfCallsAllowed": 1
                },
                "tokenTypes.public.shortLived": {
                    "access": "public",
                    "expirationInSeconds": 10,
                    "numberOfCallsAllowed": 1
                },
                "tokenTypes.public.longLived": {
                    "access": "public",
                    "expirationInSeconds": 3600,
                    "numberOfCallsAllowed": 1
                },
                "tokenTypes.private.default": {
                    "access": "private",
                    "expirationInSeconds": 300,
                    "numberOfCallsAllowed": 1
                },
                "tokenTypes.private.shortLived": {
                    "access": "private",
                    "expirationInSeconds": 10,
                    "numberOfCallsAllowed": 1
                },
                "tokenTypes.private.longLived": {
                    "access": "private",
                    "expirationInSeconds": 3600,
                    "numberOfCallsAllowed": 1
                },
                "tokenTypes.public.limited.default": {
                    "access": "public.limited",
                    "expirationInSeconds": 10,
                    "numberOfCallsAllowed": 1
                }
            },
            "relatedPopulation": null
        },
        "us-sdkServerMocks": {
            "fields": {
                "Events": "",
                "Moderation": "",
                "Persona": "",
                "PlayerConsents": "",
                "Token": "",
                "PlayerPrivileges": ""
            },
            "relatedPopulation": null
        },
        "us-sdkClientMocks": {
            "fields": {
                "ApplicationUsed": "",
                "Applications": "",
                "Battlepass": "",
                "Blocklist": "",
                "Challenges": "",
                "Club": "",
                "Connections": "",
                "Entities": "",
                "Events": "",
                "EventsDefinitions": "",
                "Friends": "",
                "GamesPlayed": "",
                "Leaderboards": "",
                "Localizations": "",
                "Matchmaking": "",
                "Moderation": "",
                "News": "",
                "Notification": "",
                "Persona": "",
                "PlayerOnlineStatus": "",
                "PlayerReports": "",
                "Population": "",
                "Profiles": "",
                "Recommendations": "",
                "SecondaryStore": "",
                "SecondaryStoreInstanciation": "",
                "SecondaryStoreInventoryRules": "",
                "Stats": "",
                "Telemetry": "",
                "Trades": "",
                "Ugc": "",
                "Users": "",
                "Voicechat": "",
                "Calendar": "",
                "GroupsInvitations": "",
                "PlayerConsents": "",
                "Groups": "",
                "PlayerPrivileges": "",
                "PlayerPreferences": "",
                "Party": "",
                "Token": ""
            },
            "relatedPopulation": null
        },
        "us-profilesRoamingProfiles": {
            "fields": {
                "roamingProfilesEnabled": false
            },
            "relatedPopulation": null
        },
        "us-GlobalSpaceConfig": {
            "fields": {
                "friendsSpaceId": "45d58365-547f-4b45-ab5b-53ed14cc79ed",
                "blocklistSpaceId": "45d58365-547f-4b45-ab5b-53ed14cc79ed"
            },
            "relatedPopulation": null
        },
        "multiplayer-transportClientSettings": {
            "fields": {},
            "relatedPopulation": null
        }
    }
}
```
