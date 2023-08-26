# Type reference (WIP)

This section of the Wiki is work in progress. Information may be incorrect, incomplete or a subject to change.

## Last update: 26.08.2023 (26 August 2023)

## Brief
These are the types and functions that are used in Extension Scripts. 

## Contents
1. [Types](#types)
    1. [UserAgent](#useragent)
    2. [ExtensionKind](#extensionkind)
    3. [ExtensionType](#extensiontype)
    4. [Extension](#extension)
    5. [TagType](#tagtype)
    6. [Tag](#tag)
    7. [Tags](#tags)
    8. [Score](#score)
    9. [Information](#information)
    10. [Post](#post)
2. [Functions](#functions)
    1. [url](#url)

# Types
## UserAgent
```typescript
const UserAgent = "Aster/1.0.0 Ibuki/1.0.0 (by LilyStilson on e621)"
```
### Description
A UserAgent provided by the Ibuki itself. It's recommended to use it in your extension as some boorus will block your requests without it. Please, don't try to override it with your own agent unless the default one is blocked. In that case, please open an issue.

## ExtensionKind
```typescript
enum ExtensionKind {
    SFW = "sfw", 
    NSFW = "nsfw"
}
```

## ExtensionType
```typescript
enum ExtensionType {
    XML = "xml", 
    JSON = "json"
}
```

## Extension
```typescript
type Extension = {
    name: string;
    kind: ExtensionKind;
    api_type: ExtensionType;
    base_url: string;
    tags_separator: string | null;
    rate_limit: number;
    network_access: boolean;
    version: string;
    icon: string;
}
```
### Fields
| Name | Type | Description |
| --- | --- | --- |
| `name` | `string` | Name of the extension. |
| `kind` | [`ExtensionKind`](#extensionkind) | Kind of the extension. |
| `api_type` | [`ExtensionType`](#extensiontype) | Type of the API.  |
| `base_url` | `string` | Base URL of the booru. |
| `tags_separator` | `string` | Tags separator. Mostly used internally by the extension script. If booru API returns tags as string, used in `split()` function. (Subject to remove) |
| `rate_limit` | `number` | Rate limit of the booru in milliseconds. "*Two requests per second*" mean `500` ms delay. Used by Ibuki internally, no need to wait in extension script. |
| `network_access` | `boolean` | Whether the extension has access to the network. `false` would completely disable any network capabilities. (Subject to remove) |
| `version` | `string` | Version of the extension. Does not support semver yet. Follows pattern `major.minor.patch.build` |
| `icon` | `string` | URL or base64 encoded image of the extension icon. If `null` or empty - default icon placeholder would be used. |

## TagType
```typescript
enum TagType {
    General = "general",
    Artist = "artist",
    Copyright = "copyright",
    Character = "character",
    Meta = "meta",
    Lore = "lore",
    Species = "species",
    Pool = "pool",
    Unknown = "unknown",
}
```

## Tag
```typescript
type Tag = {
    Name: string;
    DisplayName?: string;
    Type: TagType;
}
```

### Fields
| Name | Type | Description |
| --- | --- | --- |
| `Name` | `string` | The tag itself |
| `DisplayName` | `string` | Display name of the tag. Without underscores, etc. |
| `Type` | [`TagType`](#tagtype) | Type of the tag |

## Tags
```typescript
type Tags = {
    CopyrightTags: Tag[] | null;
    CharacterTags: Tag[] | null;
    SpeciesTags: Tag[] | null;
    ArtistTags: Tag[] | null;
    LoreTags: Tag[] | null;
    GeneralTags: Tag[] | null;
    MetaTags: Tag[] | null;
}
```
Refer to [Tag](#tag) for more information.

## Score
```typescript
type Score = {
    UpVotes: number;
    DownVotes: number;
    FavoritesCount: number;
}
```

## Information
```typescript
type Information = {
    UploaderID?: number;
    Score: Score | null;
    Source?: string;
    ParentID?: number;
    HasChildren?: boolean;
    CreatedAt: string | any | null;
    UploadedAt: string | any | null;
    FileExtension?: string;
    FileSize?: number;
    ImageWidth?: number;
    ImageHeight?: number;
}
```

## Post
```typescript
type Post = {
    ID: number;
    PreviewFileURL: string;
    LargeFileURL: string;
    OriginalFileURL: string,
    DirectURL: string;
    Tags: Tags;
    Information: Information;
}
```

### Fields
| Name | Type | Description |
| --- | --- | --- |
| `ID` | `number` | ID of the post |
| `PreviewFileURL` | `string` | URL of the preview file. Should be the smallest available file size that's quick to load. |
| `LargeFileURL` | `string` | URL of the large file. Bigger file size, used as preview in Image Viewer. |
| `OriginalFileURL` | `string` | URL of the original file. The biggest file size, this one is being downloaded. |
| `DirectURL` | `string` | Direct URL to the post |
| `Tags` | [`Tags`](#tags) | Object containing all tags |
| `Information` | [`Information`](#information) | Object containing all information |

# Functions
## url
```typescript
function url(params: { 
    base: string,
    path: string,
    query: Array<{ key: string, value: any }> 
}): string
```
### Parameters
| Name | Type | Description |
| --- | --- | --- |
| `base` | `string` | Base URL |
| `path` | `string` | Path to the resource |
| `query` | `Array<{ key: string, value: any }>` | Array of query parameters |
### Returns
`string` - Processed URL
### Example
```javascript
let link = url({
    base: "https://danbooru.donmai.us",
    path: "/posts.json",
    query: [
        { "tags": "rating:safe" },
        { "limit": 10 }
    ]
})
// will result in https://danbooru.donmai.us/posts.json?tags=rating:safe&limit=10
```