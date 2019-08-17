> **[vsts-wiki-upload](../README.md)**

[Globals](../globals.md) / [WikiUploadFileService](wikiuploadfileservice.md) /

# Class: WikiUploadFileService

## Hierarchy

* **WikiUploadFileService**

## Index

### Constructors

* [constructor](wikiuploadfileservice.md#constructor)

### Properties

* [absolutePath](wikiuploadfileservice.md#absolutepath)
* [client](wikiuploadfileservice.md#client)
* [filePath](wikiuploadfileservice.md#filepath)
* [wikiId](wikiuploadfileservice.md#optional-wikiid)
* [wikiService](wikiuploadfileservice.md#wikiservice)

### Methods

* [createFile](wikiuploadfileservice.md#createfile)
* [createFolder](wikiuploadfileservice.md#createfolder)
* [createSubfolders](wikiuploadfileservice.md#createsubfolders)
* [getAbsolutePath](wikiuploadfileservice.md#getabsolutepath)
* [getPageVersion](wikiuploadfileservice.md#getpageversion)
* [getSubfoldersForFile](wikiuploadfileservice.md#getsubfoldersforfile)
* [getSubfoldersForFolder](wikiuploadfileservice.md#getsubfoldersforfolder)
* [getwikiPath](wikiuploadfileservice.md#getwikipath)
* [listFolderItems](wikiuploadfileservice.md#listfolderitems)
* [run](wikiuploadfileservice.md#run)
* [setWikiMasterId](wikiuploadfileservice.md#setwikimasterid)
* [updateFile](wikiuploadfileservice.md#updatefile)
* [uploadFolder](wikiuploadfileservice.md#uploadfolder)
* [uploadSingleFile](wikiuploadfileservice.md#uploadsinglefile)

## Constructors

###  constructor

\+ **new WikiUploadFileService**(`__namedParameters`: object): *[WikiUploadFileService](wikiuploadfileservice.md)*

*Defined in [index.ts:13](https://github.com/MiguelSavignano/vsts-wiki-upload/blob/5389f5e/src/index.ts#L13)*

**Parameters:**

▪ **__namedParameters**: *object*

Name | Type | Default |
------ | ------ | ------ |
`apiToken` | any | - |
`filePath` | any | - |
`organizationName` | any | - |
`projectName` | any | - |
`wikiId` | any |  null |

**Returns:** *[WikiUploadFileService](wikiuploadfileservice.md)*

## Properties

###  absolutePath

• **absolutePath**: *string*

*Defined in [index.ts:10](https://github.com/MiguelSavignano/vsts-wiki-upload/blob/5389f5e/src/index.ts#L10)*

___

###  client

• **client**: *`AxiosInstance`*

*Defined in [index.ts:12](https://github.com/MiguelSavignano/vsts-wiki-upload/blob/5389f5e/src/index.ts#L12)*

___

###  filePath

• **filePath**: *string*

*Defined in [index.ts:9](https://github.com/MiguelSavignano/vsts-wiki-upload/blob/5389f5e/src/index.ts#L9)*

___

### `Optional` wikiId

• **wikiId**? : *string*

*Defined in [index.ts:11](https://github.com/MiguelSavignano/vsts-wiki-upload/blob/5389f5e/src/index.ts#L11)*

___

###  wikiService

• **wikiService**: *[WikiApiService](wikiapiservice.md)*

*Defined in [index.ts:13](https://github.com/MiguelSavignano/vsts-wiki-upload/blob/5389f5e/src/index.ts#L13)*

## Methods

###  createFile

▸ **createFile**(`__namedParameters`: object): *`Promise<void>`*

*Defined in [index.ts:148](https://github.com/MiguelSavignano/vsts-wiki-upload/blob/5389f5e/src/index.ts#L148)*

**Parameters:**

▪ **__namedParameters**: *object*

Name | Type |
------ | ------ |
`filePath` | any |
`wikiPath` | any |

**Returns:** *`Promise<void>`*

___

###  createFolder

▸ **createFolder**(`wikiPath`: any): *`Promise<AxiosResponse<any>>`*

*Defined in [index.ts:130](https://github.com/MiguelSavignano/vsts-wiki-upload/blob/5389f5e/src/index.ts#L130)*

**Parameters:**

Name | Type |
------ | ------ |
`wikiPath` | any |

**Returns:** *`Promise<AxiosResponse<any>>`*

___

###  createSubfolders

▸ **createSubfolders**(`subfolders`: any): *`Promise<void>`*

*Defined in [index.ts:83](https://github.com/MiguelSavignano/vsts-wiki-upload/blob/5389f5e/src/index.ts#L83)*

**Parameters:**

Name | Type |
------ | ------ |
`subfolders` | any |

**Returns:** *`Promise<void>`*

___

###  getAbsolutePath

▸ **getAbsolutePath**(`filePath`: any): *string*

*Defined in [index.ts:180](https://github.com/MiguelSavignano/vsts-wiki-upload/blob/5389f5e/src/index.ts#L180)*

**Parameters:**

Name | Type |
------ | ------ |
`filePath` | any |

**Returns:** *string*

___

###  getPageVersion

▸ **getPageVersion**(`wikiPath`: string): *`Promise<any>`*

*Defined in [index.ts:161](https://github.com/MiguelSavignano/vsts-wiki-upload/blob/5389f5e/src/index.ts#L161)*

**Parameters:**

Name | Type |
------ | ------ |
`wikiPath` | string |

**Returns:** *`Promise<any>`*

___

###  getSubfoldersForFile

▸ **getSubfoldersForFile**(`filePath`: string): *any[]*

*Defined in [index.ts:106](https://github.com/MiguelSavignano/vsts-wiki-upload/blob/5389f5e/src/index.ts#L106)*

**Parameters:**

Name | Type | Default |
------ | ------ | ------ |
`filePath` | string | "" |

**Returns:** *any[]*

___

###  getSubfoldersForFolder

▸ **getSubfoldersForFolder**(`filePath`: string): *any*

*Defined in [index.ts:122](https://github.com/MiguelSavignano/vsts-wiki-upload/blob/5389f5e/src/index.ts#L122)*

**Parameters:**

Name | Type | Default |
------ | ------ | ------ |
`filePath` | string | "" |

**Returns:** *any*

___

###  getwikiPath

▸ **getwikiPath**(`filePath`: any): *any*

*Defined in [index.ts:176](https://github.com/MiguelSavignano/vsts-wiki-upload/blob/5389f5e/src/index.ts#L176)*

**Parameters:**

Name | Type |
------ | ------ |
`filePath` | any |

**Returns:** *any*

___

###  listFolderItems

▸ **listFolderItems**(`folderPath`: any): *any[]*

*Defined in [index.ts:93](https://github.com/MiguelSavignano/vsts-wiki-upload/blob/5389f5e/src/index.ts#L93)*

**Parameters:**

Name | Type |
------ | ------ |
`folderPath` | any |

**Returns:** *any[]*

___

###  run

▸ **run**(): *`Promise<void>`*

*Defined in [index.ts:33](https://github.com/MiguelSavignano/vsts-wiki-upload/blob/5389f5e/src/index.ts#L33)*

**Returns:** *`Promise<void>`*

___

###  setWikiMasterId

▸ **setWikiMasterId**(): *`Promise<string>`*

*Defined in [index.ts:168](https://github.com/MiguelSavignano/vsts-wiki-upload/blob/5389f5e/src/index.ts#L168)*

**Returns:** *`Promise<string>`*

___

###  updateFile

▸ **updateFile**(`__namedParameters`: object): *`Promise<void>`*

*Defined in [index.ts:138](https://github.com/MiguelSavignano/vsts-wiki-upload/blob/5389f5e/src/index.ts#L138)*

**Parameters:**

▪ **__namedParameters**: *object*

Name | Type |
------ | ------ |
`filePath` | any |
`versionEtag` | any |
`wikiPath` | any |

**Returns:** *`Promise<void>`*

___

###  uploadFolder

▸ **uploadFolder**(`folderPath`: any): *`Promise<void>`*

*Defined in [index.ts:42](https://github.com/MiguelSavignano/vsts-wiki-upload/blob/5389f5e/src/index.ts#L42)*

**Parameters:**

Name | Type |
------ | ------ |
`folderPath` | any |

**Returns:** *`Promise<void>`*

___

###  uploadSingleFile

▸ **uploadSingleFile**(`filePath`: any): *`Promise<unknown>`*

*Defined in [index.ts:57](https://github.com/MiguelSavignano/vsts-wiki-upload/blob/5389f5e/src/index.ts#L57)*

**Parameters:**

Name | Type |
------ | ------ |
`filePath` | any |

**Returns:** *`Promise<unknown>`*