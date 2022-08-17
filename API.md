# Classes
## SauceNao
> - constructor(dynamicParams: [RequestParams](#RequestParams))
> - SauceNao.find(staticParams: [RequestParams](#RequestParams) | string | URL): Promise\<Response>

### SauceNao.find()

Params:

| Title        | Type                       | Description            |
|--------------|----------------------------|------------------------|
| staticParams | [RequestParams](#RequestParams), string, URL | Static params for find |

return Promise\<Response>

# Types
## RequestParams

| Title    | Required | Type           |
|----------|----------|----------------|
| api_key  | false    | string         |
| testmode | false    | 1              |
| dbmask   | false    | number         |
| dbmaski  | false    | number         |
| db       | false    | number         |
| dbs      | false    | Array\<numbers> |
| numres   | false    | number         |
| dedupe   | false    | 0, 1, 2        |
| hide     | false    | 0, 1, 2, 3     |
| url      | false    | string         |

