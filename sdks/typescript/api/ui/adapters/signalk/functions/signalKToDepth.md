# Function: signalKToDepth()

> **signalKToDepth**(`paths`): `Pick`\<[`DepthGaugeProps`](../../../components/depth-gauge/depth-gauge/interfaces/DepthGaugeProps), `"depth"` \| `"seabed"`\>

Defined in: [packages/ui/src/adapters/signalk.ts:176](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/adapters/signalk.ts#L176)

Accumulated paths → [DepthGaugeProps](../../../components/depth-gauge/depth-gauge/interfaces/DepthGaugeProps), expressed as keel depth against
sounded depth so the instrument's altitude readout becomes under-keel
clearance.

Keel depth is taken from `surfaceToTransducer + transducerToKeel` when the
vessel publishes its offsets, and otherwise reconstructed from
`belowSurface − belowKeel`.

## Parameters

### paths

[`SignalKPaths`](../type-aliases/SignalKPaths)

## Returns

`Pick`\<[`DepthGaugeProps`](../../../components/depth-gauge/depth-gauge/interfaces/DepthGaugeProps), `"depth"` \| `"seabed"`\>
