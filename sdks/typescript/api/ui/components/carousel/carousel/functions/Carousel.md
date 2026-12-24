# Function: Carousel()

> **Carousel**(`__namedParameters`): `Element`

Defined in: [packages/ui/src/components/carousel/carousel.tsx:81](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/carousel/carousel.tsx#L81)

Root of the carousel — initializes Embla, tracks scroll state, and provides
it to descendants via context. Forwards `opts`/`plugins` to Embla and exposes
the instance through `setApi` for programmatic control.

## Parameters

### \_\_namedParameters

`CarouselProps` & `ClassAttributes`\<`HTMLDivElement`\> & `HTMLAttributes`\<`HTMLDivElement`\>

## Returns

`Element`

## See

[useCarousel](./useCarousel)
