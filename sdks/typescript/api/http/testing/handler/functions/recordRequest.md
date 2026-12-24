# Function: recordRequest()

> **recordRequest**(`parts`): [`RecordedRequest`](../interfaces/RecordedRequest)

Defined in: packages/http/src/testing/handler.ts:104

Freezes `parts` into a [RecordedRequest](../interfaces/RecordedRequest); `parts.body` must be a private copy.

## Parameters

### parts

[`RequestParts`](../interfaces/RequestParts)

## Returns

[`RecordedRequest`](../interfaces/RecordedRequest)
