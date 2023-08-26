# Type reference (WIP)

This section of the Wiki is work in progress. Information may be incorrect, incomplete or a subject to change.

## Last update: 26.08.2023 (26 August 2023)

## Brief
Here is Ibuki's API. Functions that are called by the application to get the data from the boorus. Each function is marked with an importance level. `Required` functions are required to be implemented in order for the extension to work. `Recommended` functions are not required, but it would be nice to have them. `Optional` functions are not required at all.

## Contents
1. [GetPosts](#getposts)
2. [GetPostChildren](#getpostchildren)
3. [GetUserFavorites](#getuserfavorites)
4. [GetTagsSuggestions](#gettagssuggestions)

## GetPosts
#### Importance: `Required`
```typescript
function GetPosts({ page, limit, search, auth }: IGetPostsParams?): Promise<string>;
```
### Description
Gets posts from the booru

### Parameters
```typescript
interface IGetPostsParams {
    page?: number;
    limit?: number;
    search?: string;
    auth?: string;
}
```
| Name | Type | Default value | Description |
| --- | --- | --- | --- |
| page | number | `1` | Page number |
| limit | number | `20` | Posts per page |
| search | string | `""` | Tags search query |
| auth | string | `":"` | Authorization string in `username:api_key` format |

## GetPostChildren
#### Importance: `Optional`
```typescript
function GetPostChildren({ id, auth }: IGetPostChildrenParams?): Promise<string>;
```
### Description
Gets post's children from the booru.

### Parameters
```typescript
interface IGetPostChildrenParams {
    id: number;
    auth?: string;
}
```
| Name | Type | Default value | Description |
| --- | --- | --- | --- |
| id | number | `0` | Post's ID |
| auth | string | `":"` | Authorization string in `username:api_key` format |

## GetUserFavorites
#### Importance: `Optional`
```typescript
function GetUserFavorites({ page, limit, search, auth }: IGetPostsParams?): Promise<string>;
```
### Description
Gets user's favorites from the booru.

### Parameters
See [GetPosts](#getposts) parameters.

## GetTagsSuggestions
#### Importance: `Recommended`
```typescript
function GetTagsSuggestions({ search, limit, auth }: IGetTagsSuggestionsParams?): Promise<string>;
```
### Description
Gets tags suggestions from the booru. Called each time user inputs anything into a search bar.

### Parameters
```typescript
interface IGetTagsSuggestionsParams {
    search: string;
    limit?: number;
    auth?: string;
}
```
| Name | Type | Default value | Description |
| --- | --- | --- | --- |
| search | string | `""` | Tags search query |
| limit | number | `10` | Tags per page |
| auth | string | `":"` | Authorization string in `username:api_key` format |