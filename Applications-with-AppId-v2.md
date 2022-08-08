# Get Applications with AppId v2
## GET /v2/applications/:AppId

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
> | **Name** | **Example** | **Description** |
> |:---|:---|:---|
> | `applicationId` | *f68a4bb5-608a-4ff2-8123-be8ef797e0a6* | Same as before, always same appId what you requested |
> | `TODO` | *TODO* | `TODO` |