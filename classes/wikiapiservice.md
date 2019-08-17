> **[vsts-wiki-upload](../README.md)**

[Globals](../globals.md) / [WikiApiService](wikiapiservice.md) /

# Class: WikiApiService

## Hierarchy

* **WikiApiService**

## Index

### Constructors

* [constructor](wikiapiservice.md#constructor)

### Properties

* [client](wikiapiservice.md#client)

### Methods

* [create](wikiapiservice.md#create)
* [get](wikiapiservice.md#get)
* [list](wikiapiservice.md#list)
* [update](wikiapiservice.md#update)

## Constructors

###  constructor

\+ **new WikiApiService**(`client`: `AxiosInstance`): *[WikiApiService](wikiapiservice.md)*

*Defined in [WikiApiService.ts:4](https://github.com/MiguelSavignano/vsts-wiki-upload/blob/5389f5e/src/WikiApiService.ts#L4)*

**Parameters:**

Name | Type |
------ | ------ |
`client` | `AxiosInstance` |

**Returns:** *[WikiApiService](wikiapiservice.md)*

## Properties

###  client

• **client**: *`AxiosInstance`*

*Defined in [WikiApiService.ts:5](https://github.com/MiguelSavignano/vsts-wiki-upload/blob/5389f5e/src/WikiApiService.ts#L5)*

## Methods

###  create

▸ **create**(`wikiId`: string, `data`: object, `params`: object): *`AxiosPromise<any>`*

*Defined in [WikiApiService.ts:7](https://github.com/MiguelSavignano/vsts-wiki-upload/blob/5389f5e/src/WikiApiService.ts#L7)*

**Parameters:**

▪ **wikiId**: *string*

▪ **data**: *object*

Name | Type |
------ | ------ |
`content` | string |

▪ **params**: *object*

Name | Type |
------ | ------ |
`path` | string |

**Returns:** *`AxiosPromise<any>`*

___

###  get

▸ **get**(`wikiId`: string, `params`: object): *`AxiosPromise<any>`*

*Defined in [WikiApiService.ts:43](https://github.com/MiguelSavignano/vsts-wiki-upload/blob/5389f5e/src/WikiApiService.ts#L43)*

**Parameters:**

▪ **wikiId**: *string*

▪`Default value`  **params**: *object*=  {}

Name | Type |
------ | ------ |
`path?` | string |

**Returns:** *`AxiosPromise<any>`*

___

###  list

▸ **list**(): *`AxiosPromise<any>`*

*Defined in [WikiApiService.ts:39](https://github.com/MiguelSavignano/vsts-wiki-upload/blob/5389f5e/src/WikiApiService.ts#L39)*

**Returns:** *`AxiosPromise<any>`*

___

###  update

▸ **update**(`wikiId`: string, `versionEtag`: string, `data`: object, `params`: object): *`AxiosPromise<any>`*

*Defined in [WikiApiService.ts:21](https://github.com/MiguelSavignano/vsts-wiki-upload/blob/5389f5e/src/WikiApiService.ts#L21)*

**Parameters:**

▪ **wikiId**: *string*

▪ **versionEtag**: *string*

▪ **data**: *object*

Name | Type |
------ | ------ |
`content` | string |

▪ **params**: *object*

Name | Type |
------ | ------ |
`path` | string |

**Returns:** *`AxiosPromise<any>`*