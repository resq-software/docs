# Function: SidebarMenuButton()

> **SidebarMenuButton**(`tooltip`): `Element`

Defined in: [packages/ui/src/components/sidebar/sidebar.tsx:603](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/sidebar/sidebar.tsx#L603)

Primary nav-item button. Must render under a [SidebarProvider](./SidebarProvider) — it
reads state via [useSidebar](./useSidebar), which throws otherwise.

## Parameters

### tooltip

`Readonly`\<`React.ComponentProps`\<`"button"`\> & `VariantProps`\<*typeof* `sidebarMenuButtonVariants`\> & `object`\>

When set, wraps the button in a tooltip that is shown *only*
  while the sidebar is collapsed on desktop. A `string` is treated as the
  tooltip label; an object is spread onto the underlying `TooltipContent`.

## Returns

`Element`
