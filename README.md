# dynamodb-expression-builder

Build DynamoDB update, condition, filter, and key condition expressions with automatic `ExpressionAttributeNames` / `ExpressionAttributeValues` aliasing. Generate runnable requests for the JavaScript SDK v3 (low-level or DocumentClient), AWS CLI, boto3 (Python), Java, Go, .NET, Rust, Kotlin, PHP, Ruby, PartiQL, or [dynamodb-toolbox](https://github.com/dynamodb-toolbox/dynamodb-toolbox). Zero dependencies.

When you write a DynamoDB expression by hand, you have to keep the expression string in sync with its `#name` aliases and typed `:value` placeholders. An attribute name that matches any of DynamoDB's 573 reserved words needs an alias. AWS ships expression builders in its SDKs for [Go](https://docs.aws.amazon.com/sdk-for-go/) and [Java](https://docs.aws.amazon.com/sdk-for-java/). See the [request for a JavaScript SDK v3 builder](https://github.com/aws/aws-sdk-js-v3/issues/3165). This builder also turns a structured request into code you can paste into your chosen SDK or CLI.

Tag values with their DynamoDB type (`S`/`N`/`B`/`BOOL`/`SS`/`NS`/`BS`/`NULL`). The tag tells the builder how to encode the value. For example, `marshall('5')` writes a string. Tag the value as a number to store it as a number.

## Install

```sh
npm install dynamodb-expression-builder
```

ESM and CJS, browser-safe, no dependencies.

## Thirty seconds

```ts
import {buildRequest, emitSdkV3, emitCli, emitBoto3} from 'dynamodb-expression-builder';

const request = buildRequest({
  operation: 'Query',
  tableName: 'orders',
  hashKey: {field: 'customerId', type: 'S', value: 'CUST#42'},
  rangeKey: {field: 'orderDate', type: 'S', operator: 'begins_with', value: '2026-08'},
  filters: [{field: 'status', type: 'S', operator: '=', value: 'shipped'}]
});

emitSdkV3(request);
// new QueryCommand({
//   "TableName": "orders",
//   "KeyConditionExpression": "#hashKey = :hashKeyValue AND begins_with(#rangeKey, :rangeKeyValue)",
//   "FilterExpression": "#filter0 = :filterValue0",
//   "ExpressionAttributeNames": {
//     "#hashKey": "customerId",
//     "#rangeKey": "orderDate",
//     "#filter0": "status"
//   },
//   "ExpressionAttributeValues": {
//     ":hashKeyValue": { "S": "CUST#42" },
//     ":rangeKeyValue": { "S": "2026-08" },
//     ":filterValue0": { "S": "shipped" }
//   }
// })
```

Pass the same `request` to any emitter. `emitCli(request)` generates an `aws dynamodb query \ …` command, and `emitBoto3(request)` generates Python code. `emitJava` / `emitGo` / `emitDotnet` / `emitRust` / `emitKotlin` / `emitPhp` use the SDKs' typed AttributeValue constructors. `emitDocClient` / `emitRuby` use native values that their SDKs marshal. `emitPartiql(request)` returns the equivalent `SELECT` statement when PartiQL can express it and `{ok: false, reason}` otherwise.

Update expressions compile from a list of actions:

```ts
import {buildUpdateExpression, makeTypedValue} from 'dynamodb-expression-builder';

buildUpdateExpression([
  {kind: 'SET', field: 'status', setOp: 'assign', value: makeTypedValue('S', 'shipped')},
  {kind: 'ADD', field: 'loginCount', value: makeTypedValue('N', '1')},
  {kind: 'REMOVE', field: 'legacyFlag'}
]);
// {
//   expression: 'SET #upd0 = :updValue0 REMOVE #upd2 ADD #upd1 :updValue1',
//   names: {'#upd0': 'status', '#upd1': 'loginCount', '#upd2': 'legacyFlag'},
//   typedValues: {':updValue0': {type: 'S', value: 'shipped'}, ':updValue1': {type: 'N', value: '1'}}
// }
```

SET supports `assign`, `if_not_exists`, atomic counters (`add`/`subtract`), and `list_append`/`list_prepend`. The builder also supports `REMOVE`, including list elements by index, and `ADD`/`DELETE` for numbers and sets.

`emitQueryProgram(config, format)` generates a complete Query or Scan program with client setup, the request, and a `LastEvaluatedKey` pagination loop. Set `format` to one of `'sdk' | 'docclient' | 'cli' | 'boto3' | 'partiql' | 'java' | 'go' | 'dotnet' | 'rust' | 'kotlin' | 'php' | 'ruby' | 'ddbtoolbox'`. Each paginated program uses its SDK's pagination API, such as `paginateQuery`, `into_paginator()`, `queryPaginated` flows, `getPaginator`, or pageable responses.

Set `config.region` to make the generated request use a specific region. The emitter sets it through the target's API, such as `new DynamoDBClient({ region })`, `boto3.client("dynamodb", region_name=…)`, `DynamoDbClient.builder().region(Region.of(…))`, `config.WithRegion(…)`, `RegionEndpoint.GetBySystemName(…)`, `Region::new(…)`, `fromEnvironment { region = … }`, or `--region`. Leave it unset to use the target's usual region resolution, which can read `AWS_REGION` from the environment. The PartiQL emitter outputs statement text only and ignores the region.

## API

Three layers, each usable on its own:

| Layer    | Exports                                                                                                                                                                            |
| -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Model    | `TypedValue`, `makeTypedValue`, `FilterRow`, `KeyAttr`, `RangeKeyCondition`, `UpdateAction`, the `FILTER_OPERATORS` registry + per-type compatibility helpers                       |
| Builders | `buildRequest(config)` → one `CanonicalRequest` for any of GetItem/Query/Scan/Update/Put/Delete · `buildFilterExpressions` · `buildKeyConditionExpression` · `buildUpdateExpression` |
| Emitters | `emitSdkV3` · `emitDocClient` · `emitCli` · `emitBoto3` · `emitJava` · `emitGo` · `emitDotnet` · `emitRust` · `emitKotlin` · `emitPhp` · `emitRuby` · `emitPartiql` · `emitDdbToolboxProgram` · `emitQueryProgram` · `typedMapToAvMap` (tag-driven marshal) |

Keys use `#hashKey`/`#rangeKey`, filters use `#filter{i}`, write conditions use `#cond{i}`, and updates use `#upd{i}`. The separate namespaces let all four expressions share a request without alias collisions.

If PartiQL or a program target cannot express the request, the emitter returns `{ok: false, reason}`.

## Build one in the browser

The same engine powers two interactive tools: the [DynamoDB expression builder](https://dynotable.com/tools/dynamodb-expression-builder) (expression syntax for all six operations) and the [DynamoDB query builder](https://dynotable.com/tools/dynamodb-query-builder) (complete Query/Scan requests with the pagination loop). Reserved-word aliasing is the same problem our [dynamodb-reserved-words](https://github.com/dynotable/dynamodb-reserved-words) package solves as data.

## License

MIT © [DynoTable](https://dynotable.com)
