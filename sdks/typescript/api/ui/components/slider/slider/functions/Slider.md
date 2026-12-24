# Function: Slider()

> **Slider**(`__namedParameters`): `Element`

Defined in: [packages/ui/src/components/slider/slider.tsx:91](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/slider/slider.tsx#L91)

Single- or multi-thumb range slider.

Radix puts `role="slider"` on each **thumb**, not on the root, and that role
carries no implicit accessible name. A thumb is a `span`, so it is not a
labelable element and `<Label htmlFor>` cannot name it — only `aria-label` or
`aria-labelledby` on the thumb itself will. The thumbs are rendered inside
this component, so name them through `thumbAriaLabels` /
`thumbAriaLabelledBy`; both are indexed by thumb.

Radix supplies a fallback name only once there are two or more thumbs
("Minimum" / "Maximum", then "Value n of m"). A single-thumb slider is
nameless unless the caller names it — assistive technology announces a bare
"slider, 50", a number with no subject, and axe-core fails it under
`aria-input-field-name`.

Prefer `thumbAriaLabelledBy` pointing at the visible caption over duplicating
that copy into `thumbAriaLabels`, so the seen and the announced name cannot
drift. Give each thumb of a range an end-specific name: the same name on both
says nothing about which bound is moving.

## Parameters

### \_\_namedParameters

`Readonly`\<`React.ComponentProps`\<*typeof* `SliderPrimitive.Root`\> & `object`\>

## Returns

`Element`

## Example

```tsx
<span id="altitude-limit">Drone altitude limit</span>
<Slider max={12} thumbAriaLabelledBy={["altitude-limit"]} value={value} />
```
