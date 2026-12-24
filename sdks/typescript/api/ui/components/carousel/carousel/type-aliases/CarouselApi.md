# Type Alias: CarouselApi

> **CarouselApi** = `UseEmblaCarouselType`\[`1`\]

Defined in: [packages/ui/src/components/carousel/carousel.tsx:51](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/carousel/carousel.tsx#L51)

The Embla carousel instance handed back via the [Carousel](../functions/Carousel) `setApi`
callback — the imperative handle for programmatic control (`scrollNext`,
`scrollTo`, `on`, …).

Is `undefined` until Embla has initialized the viewport, so guard every call
(`api?.scrollNext()`); `setApi` is invoked once the instance becomes available.
