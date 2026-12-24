# Function: useSidebar()

> **useSidebar**(): `SidebarContextProps`

Defined in: [packages/ui/src/components/sidebar/sidebar.tsx:521](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/sidebar/sidebar.tsx#L521)

Read the sidebar's open/collapsed state and toggles from context.

## Returns

`SidebarContextProps`

The active SidebarContextProps — `open`/`state`, the mobile
  flag, and the `setOpen`/`toggleSidebar` actions.

## Throws

When called outside a [SidebarProvider](./SidebarProvider) (the context is
  `null`). Render the component tree under a provider to satisfy this.
