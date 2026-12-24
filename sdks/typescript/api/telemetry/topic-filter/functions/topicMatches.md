# Function: topicMatches()

> **topicMatches**(`filter`, `topic`): `boolean`

Defined in: [topic-filter.ts:71](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/topic-filter.ts#L71)

Whether an MQTT topic name matches a topic filter.

Implements the wildcard rules from MQTT 3.1.1 §4.7:

- `+` matches exactly one level, and requires that level to exist.
- `#` matches zero or more levels but must be the final level, so `sport/#`
  matches `sport` as well as `sport/tennis/player1`.
- A filter starting with a wildcard never matches a `$`-prefixed topic, which
  keeps broker `$SYS` traffic out of a `#` subscription.

A filter with a non-terminal `#` is malformed and matches nothing. So is a
zero-length filter, and a zero-length topic name is invalid: §4.7.3 requires
at least one character in each, so either one matches nothing.

## Parameters

### filter

`string`

### topic

`string`

## Returns

`boolean`

## Example

```ts
topicMatches("uagv/v2/+/+/state", "uagv/v2/resq/AGV-7/state"); // true
topicMatches("#", "$SYS/broker/uptime");                       // false
```
