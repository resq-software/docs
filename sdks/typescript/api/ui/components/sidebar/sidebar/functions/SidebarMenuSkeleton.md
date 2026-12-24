# Function: SidebarMenuSkeleton()

> **SidebarMenuSkeleton**(`showIcon`): `Element`

Defined in: [packages/ui/src/components/sidebar/sidebar.tsx:663](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/sidebar/sidebar.tsx#L663)

Loading placeholder for a menu item. Its text bar takes a random width
(50–90%) chosen once per mount via `Math.random`, so successive renders and
snapshots are non-deterministic by design.

## Parameters

### showIcon

`Readonly`\<`React.ComponentProps`\<`"div"`\> & `object`\>

Also render a square icon placeholder before the text bar.

## Returns

`Element`
