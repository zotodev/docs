# Replacing nuqs with TanStack Router Search Params

## Overview

This document explains how to remove the `nuqs` dependency and replace it with TanStack Router's built-in type-safe search params. TanStack Start has first-class support for validated, type-safe search params via `validateSearch` + Zod, making nuqs redundant.

---

## Current nuqs Usage

nuqs is used in exactly **2 files**:

| File | nuqs Imports |
|------|-------------|
| `src/hooks/use-data-table.ts` | `useQueryState`, `useQueryStates`, `parseAsArrayOf`, `parseAsInteger`, `parseAsString`, `SingleParser`, `UseQueryStateOptions` |
| `src/lib/parsers.ts` | `createParser` from `nuqs/server` |

> **Important:** `useDataTable` is currently **not consumed** by any component. The rest of the codebase already uses TanStack Router's pattern (see `src/hooks/filters/` directory). This makes migration straightforward.

---

## Architecture Comparison

### nuqs Approach (current `useDataTable`)

nuqs manages URL search params independently from the router:

```typescript
// nuqs reads/writes search params directly
const [page, setPage] = useQueryState("page", parseAsInteger.withDefault(1))
const [filterValues, setFilterValues] = useQueryStates(filterParsers)
```

- nuqs owns the URL state and syncs it to/from the URL bar
- Parsers (`parseAsInteger`, `parseAsString`, etc.) handle serialization/deserialization
- `createParser` (in `parsers.ts`) creates custom parsers for complex types like sorting state

### TanStack Router Approach (what to use instead)

TanStack Router validates search params at the route level using Zod:

```typescript
// Route definition
export const Route = createFileRoute("/app/invoices/")({
  validateSearch: invoicesFilterSchema,  // Zod schema
  search: { middlewares: [stripSearchParams(defaultValues)] },
  component: InvoicesPage,
})

// Component reads params via Route.useSearch()
const search = Route.useSearch()

// Component writes params via Route.useNavigate()
const navigate = Route.useNavigate()
navigate({ search: (prev) => ({ ...prev, page: 2 }) })
```

- The router owns URL state; Zod schemas handle validation + defaults
- `Route.useSearch()` returns fully typed, validated params
- `navigate({ search })` updates params with type safety
- `stripSearchParams` middleware strips default values from the URL

---

## File-by-File Migration

### 1. `src/lib/parsers.ts` — Replace `createParser` with plain Zod schemas

**Current code (uses nuqs):**

```typescript
import { createParser } from "nuqs/server"
import { z } from "zod"

export const getSortingStateParser = <TData>(columnIds?: string[] | Set<string>) => {
  const validKeys = columnIds ? (columnIds instanceof Set ? columnIds : new Set(columnIds)) : null

  return createParser({
    parse: (value) => {
      try {
        const parsed = JSON.parse(value)
        const result = z.array(sortingItemSchema).safeParse(parsed)
        if (!result.success) return null
        if (validKeys && result.data.some((item) => !validKeys.has(item.id))) return null
        return result.data as ExtendedColumnSort<TData>[]
      } catch { return null }
    },
    serialize: (value) => JSON.stringify(value),
    eq: (a, b) => a.length === b.length && a.every((item, index) => item.id === b[index]?.id && item.desc === b[index]?.desc)
  })
}
```

**Replacement (pure Zod — no nuqs):**

```typescript
import { z } from "zod"
import { dataTableConfig } from "@/config/data-table"
import type { ExtendedColumnFilter, ExtendedColumnSort } from "@/types/data-table"

const sortingItemSchema = z.object({
  id: z.string(),
  desc: z.boolean()
})

// Use as a Zod schema in validateSearch
// Sorting is stored as a JSON string in the URL: ?sort=[{"id":"name","desc":false}]
export const sortingSearchSchema = z
  .string()
  .transform((value) => {
    try {
      const parsed = JSON.parse(value)
      const result = z.array(sortingItemSchema).safeParse(parsed)
      return result.success ? result.data : []
    } catch {
      return []
    }
  })
  .optional()
  .default("[]")
  .catch([])

// Or, if you prefer storing sorting as a structured object directly:
export const sortingSchema = z
  .array(sortingItemSchema)
  .optional()
  .default([])
  .catch([])

const filterItemSchema = z.object({
  id: z.string(),
  value: z.union([z.string(), z.array(z.string())]),
  variant: z.enum(dataTableConfig.filterVariants),
  operator: z.enum(dataTableConfig.operators),
  filterId: z.string()
})

export type FilterItemSchema = z.infer<typeof filterItemSchema>

export const filtersSearchSchema = z
  .string()
  .transform((value) => {
    try {
      const parsed = JSON.parse(value)
      const result = z.array(filterItemSchema).safeParse(parsed)
      return result.success ? result.data : []
    } catch {
      return []
    }
  })
  .optional()
  .default("[]")
  .catch([])
```

**Why this works:** TanStack Router's `validateSearch` runs Zod schemas against the raw `URLSearchParams`. Using `.transform()` lets you parse JSON strings from the URL into structured data, replacing what `createParser` did.

---

### 2. `src/hooks/use-data-table.ts` — Replace nuqs hooks with TanStack Router navigate

**Current code (uses nuqs):**

```typescript
import {
  parseAsArrayOf, parseAsInteger, parseAsString,
  type SingleParser, type UseQueryStateOptions,
  useQueryState, useQueryStates
} from "nuqs"

// Inside the hook:
const [page, setPage] = useQueryState(pageKey, parseAsInteger.withOptions(queryStateOptions).withDefault(1))
const [perPage, setPerPage] = useQueryState(perPageKey, parseAsInteger.withOptions(queryStateOptions).withDefault(10))
const [sorting, setSorting] = useQueryState(sortKey, getSortingStateParser<TData>(columnIds).withOptions(queryStateOptions).withDefault([]))
const [filterValues, setFilterValues] = useQueryStates(filterParsers)
```

**Replacement (TanStack Router):**

The hook should accept pre-validated search params and a navigate function from the calling component, instead of managing URL state internally:

```typescript
import {
  type ColumnFiltersState,
  getCoreRowModel,
  getFacetedMinMaxValues,
  getFacetedRowModel,
  getFacetedUniqueValues,
  getFilteredRowModel,
  getPaginationRowModel,
  getSortedRowModel,
  type PaginationState,
  type RowSelectionState,
  type SortingState,
  type TableOptions,
  type TableState,
  type Updater,
  useReactTable,
  type VisibilityState
} from "@tanstack/react-table"
import type { NavigateFn } from "@tanstack/react-router"
import * as React from "react"

import { useDebouncedCallback } from "@/hooks/use-debounced-callback"
import type { ExtendedColumnSort } from "@/types/data-table"

const ARRAY_SEPARATOR = ","
const DEBOUNCE_MS = 300

// ---- Zod schema for route-level validateSearch ----
// Use this in your route's validateSearch to define the search params shape.
//
// import { dataTableSearchSchema } from "@/hooks/use-data-table"
//
// export const Route = createFileRoute("/app/invoices/")({
//   validateSearch: dataTableSearchSchema.extend({
//     // additional route-specific params
//     status: z.enum(["DRAFT", "PAID"]).optional().catch(undefined),
//   }),
// })
import { z } from "zod"

export const dataTableSearchSchema = z.object({
  page: z.coerce.number().int().positive().default(1).catch(1),
  perPage: z.coerce.number().int().positive().default(10).catch(10),
  sort: z
    .string()
    .transform((v) => {
      try {
        return JSON.parse(v) as Array<{ id: string; desc: boolean }>
      } catch {
        return []
      }
    })
    .optional()
    .default("[]")
    .catch([])
})

// ---- Search params type ----
export type DataTableSearchParams = z.infer<typeof dataTableSearchSchema>

// ---- Hook props ----
interface UseDataTableProps<TData>
  extends Omit<
      TableOptions<TData>,
      | "state"
      | "pageCount"
      | "getCoreRowModel"
      | "manualFiltering"
      | "manualPagination"
      | "manualSorting"
    >,
    Required<Pick<TableOptions<TData>, "pageCount">> {
  initialState?: Omit<Partial<TableState>, "sorting"> & {
    sorting?: ExtendedColumnSort<TData>[]
  }
  // Search params from Route.useSearch()
  search: DataTableSearchParams
  // Navigate function from Route.useNavigate()
  navigate: NavigateFn
  debounceMs?: number
  enableAdvancedFilter?: boolean
}

export function useDataTable<TData>(props: UseDataTableProps<TData>) {
  const {
    columns,
    pageCount = -1,
    initialState,
    search,
    navigate,
    debounceMs = DEBOUNCE_MS,
    enableAdvancedFilter = false,
    ...tableProps
  } = props

  const [rowSelection, setRowSelection] = React.useState<RowSelectionState>(
    initialState?.rowSelection ?? {}
  )
  const [columnVisibility, setColumnVisibility] = React.useState<VisibilityState>(
    initialState?.columnVisibility ?? {}
  )

  // -- Pagination from search params --
  const pagination: PaginationState = React.useMemo(
    () => ({
      pageIndex: search.page - 1,
      pageSize: search.perPage
    }),
    [search.page, search.perPage]
  )

  const onPaginationChange = React.useCallback(
    (updaterOrValue: Updater<PaginationState>) => {
      const newPagination =
        typeof updaterOrValue === "function"
          ? updaterOrValue(pagination)
          : updaterOrValue

      navigate({
        to: ".",
        search: (prev: Record<string, unknown>) => ({
          ...prev,
          page: newPagination.pageIndex + 1,
          perPage: newPagination.pageSize
        })
      })
    },
    [pagination, navigate]
  )

  // -- Sorting from search params --
  const sorting = (search.sort ?? initialState?.sorting ?? []) as ExtendedColumnSort<TData>[]

  const onSortingChange = React.useCallback(
    (updaterOrValue: Updater<SortingState>) => {
      const newSorting =
        typeof updaterOrValue === "function"
          ? updaterOrValue(sorting)
          : updaterOrValue

      navigate({
        to: ".",
        search: (prev: Record<string, unknown>) => ({
          ...prev,
          sort: JSON.stringify(newSorting)
        })
      })
    },
    [sorting, navigate]
  )

  // -- Column filters --
  const filterableColumns = React.useMemo(() => {
    if (enableAdvancedFilter) return []
    return columns.filter((column) => column.enableColumnFilter)
  }, [columns, enableAdvancedFilter])

  // Build initial column filters from search params
  const initialColumnFilters: ColumnFiltersState = React.useMemo(() => {
    if (enableAdvancedFilter) return []

    return filterableColumns.reduce<ColumnFiltersState>((filters, column) => {
      const id = column.id ?? ""
      const value = (search as Record<string, unknown>)[id]
      if (value !== undefined && value !== null && value !== "") {
        if (typeof value === "string" && column.meta?.options) {
          // Multi-select: split comma-separated values
          filters.push({ id, value: value.split(ARRAY_SEPARATOR) })
        } else if (Array.isArray(value)) {
          filters.push({ id, value })
        } else {
          filters.push({ id, value: [value] })
        }
      }
      return filters
    }, [])
  }, [filterableColumns, search, enableAdvancedFilter])

  const [columnFilters, setColumnFilters] =
    React.useState<ColumnFiltersState>(initialColumnFilters)

  const debouncedNavigate = useDebouncedCallback(
    (updates: Record<string, unknown>) => {
      navigate({
        to: ".",
        search: (prev: Record<string, unknown>) => ({
          ...prev,
          ...updates,
          page: 1
        })
      })
    },
    debounceMs
  )

  const onColumnFiltersChange = React.useCallback(
    (updaterOrValue: Updater<ColumnFiltersState>) => {
      if (enableAdvancedFilter) return

      setColumnFilters((prev) => {
        const next =
          typeof updaterOrValue === "function"
            ? updaterOrValue(prev)
            : updaterOrValue

        const filterUpdates: Record<string, string | string[] | undefined> = {}

        for (const filter of next) {
          if (filterableColumns.find((c) => c.id === filter.id)) {
            filterUpdates[filter.id] = filter.value as string | string[]
          }
        }

        // Set removed filters to undefined
        for (const prevFilter of prev) {
          if (!next.some((f) => f.id === prevFilter.id)) {
            filterUpdates[prevFilter.id] = undefined
          }
        }

        debouncedNavigate(filterUpdates)
        return next
      })
    },
    [debouncedNavigate, filterableColumns, enableAdvancedFilter]
  )

  const table = useReactTable({
    ...tableProps,
    columns,
    initialState,
    pageCount,
    state: {
      pagination,
      sorting,
      columnVisibility,
      rowSelection,
      columnFilters
    },
    defaultColumn: {
      ...tableProps.defaultColumn,
      enableColumnFilter: false
    },
    enableRowSelection: true,
    onRowSelectionChange: setRowSelection,
    onPaginationChange,
    onSortingChange,
    onColumnFiltersChange,
    onColumnVisibilityChange: setColumnVisibility,
    getCoreRowModel: getCoreRowModel(),
    getFilteredRowModel: getFilteredRowModel(),
    getPaginationRowModel: getPaginationRowModel(),
    getSortedRowModel: getSortedRowModel(),
    getFacetedRowModel: getFacetedRowModel(),
    getFacetedUniqueValues: getFacetedUniqueValues(),
    getFacetedMinMaxValues: getFacetedMinMaxValues(),
    manualPagination: true,
    manualSorting: true,
    manualFiltering: true
  })

  return { table }
}
```

---

### 3. Route Definition — How to wire it up

**Current approach (nuqs):** Routes don't need search param validation — nuqs handles it internally.

**New approach (TanStack Router):** Each route using the data table must declare its search params:

```typescript
// src/app/app/invoices/index.tsx
import { createFileRoute, stripSearchParams } from "@tanstack/react-router"
import { z } from "zod"
import { dataTableSearchSchema } from "@/hooks/use-data-table"

// Extend the base data table schema with route-specific filters
const invoicesSearchSchema = dataTableSearchSchema.extend({
  status: z.enum(["DRAFT", "PENDING", "PARTIALLY_PAID", "PAID", "CANCELLED"]).optional().catch(undefined),
  memberId: z.string().optional().catch(undefined),
  q: z.string().optional().catch("")
})

const defaultValues = invoicesSearchSchema.parse({})

export const Route = createFileRoute("/app/invoices/")({
  validateSearch: invoicesSearchSchema,
  search: {
    middlewares: [stripSearchParams(defaultValues)]
  },
  component: InvoicesPage
})
```

---

### 4. Component Usage — How to consume in components

**Current (with nuqs — theoretical, since `useDataTable` is unused):**

```typescript
function InvoicesTable({ data, pageCount }) {
  const { table } = useDataTable({
    columns,
    data,
    pageCount,
    // nuqs manages URL state internally
  })
}
```

**New (with TanStack Router):**

```typescript
function InvoicesTable({ data, pageCount }) {
  const search = Route.useSearch()
  const navigate = Route.useNavigate()

  const { table } = useDataTable({
    columns,
    data,
    pageCount,
    search,        // Pass validated search params
    navigate,      // Pass navigate function
  })

  return (
    <DataTable table={table}>
      <DataTableToolbar table={table} />
    </DataTable>
  )
}
```

---

## Concept Mapping: nuqs → TanStack Router

| nuqs Concept | TanStack Router Equivalent | Notes |
|---|---|---|
| `useQueryState("page", parseAsInteger)` | `Route.useSearch()` + `navigate({ search })` | Validated at route level via `validateSearch` |
| `useQueryStates(parsers)` | `Route.useSearch()` | All params available at once from the route |
| `parseAsInteger` | `z.coerce.number().int()` | Zod handles coercion from string |
| `parseAsString` | `z.string()` | Direct Zod type |
| `parseAsArrayOf(parseAsString, ",")` | `z.string().transform(v => v.split(","))` | Or use `z.array()` with custom coercion |
| `createParser({ parse, serialize })` | `z.string().transform(parse)` | Zod transforms replace custom parsers |
| `.withDefault(value)` | `.default(value).catch(value)` | `.catch()` handles invalid input gracefully |
| `.withOptions({ history: "replace" })` | `navigate({ to: ".", replace: true, search })` | Control history mode per navigation call |
| `.withOptions({ shallow: true })` | Default behavior in TanStack Router | Router navigations are already client-side |
| `debounceMs` / `throttleMs` | Use `useDebouncedCallback` manually | Applied to the `navigate` call |
| `clearOnDefault` | `stripSearchParams(defaults)` middleware | Strips default values from URL |
| `history: "push" \| "replace"` | `navigate({ replace: true })` | Per-navigation call |

---

## Search Param Patterns Already in Use

Your codebase already follows the correct TanStack Router pattern in **21 filter hooks** under `src/hooks/filters/`. Here's the established pattern:

```typescript
// 1. Define Zod schema
export const invoicesFilterSchema = z.object({
  q: z.string().optional().catch(""),
  status: z.enum(["DRAFT", "PAID"]).optional().catch(undefined),
  page: z.coerce.number().int().positive().default(1).catch(1),
  pageSize: z.coerce.number().int().positive().default(10).catch(10)
})

// 2. Create hook that uses TanStack Router
export function useInvoiceFilterParams() {
  const navigate = useNavigate()
  const search = useSearch({ strict: false })
  const filter = invoicesFilterSchema.parse(search)

  const setFilter = (params: Partial<InvoiceFilterParams>) => {
    navigate({
      to: ".",
      search: (prev) => ({ ...prev, ...params })
    })
  }

  const setPage = (page: number) => setFilter({ page })
  const setPageSize = (pageSize: number) => setFilter({ page: 1, pageSize })

  return { filter, setFilter, setPage, setPageSize }
}

// 3. Use in route's validateSearch
export const Route = createFileRoute("/app/invoices/")({
  validateSearch: invoicesFilterSchema,
  component: InvoicesPage
})
```

This is the exact pattern to follow — the `useDataTable` hook should align with it rather than using nuqs.

---

## Migration Steps

### Step 1: Update `src/lib/parsers.ts`

Remove `createParser` import from `nuqs/server`. Replace the parser factory functions with pure Zod schemas (see Section 2 above). The sorting and filter parsers become Zod `.transform()` schemas that can be composed into route-level `validateSearch`.

### Step 2: Rewrite `src/hooks/use-data-table.ts`

Remove all nuqs imports. The hook should accept `search` (from `Route.useSearch()`) and `navigate` (from `Route.useNavigate()`) as props. Use `navigate({ search })` for all URL updates.

### Step 3: Update route files that will use `useDataTable`

Add `validateSearch` with the appropriate Zod schema (extending `dataTableSearchSchema` for data-table pages). Use `stripSearchParams` middleware to keep URLs clean.

### Step 4: Remove nuqs dependency

```bash
pnpm remove nuqs
```

### Step 5: Verify no remaining nuqs imports

```bash
grep -r "nuqs" src/
```

---

## Key Differences to Keep in Mind

1. **State ownership**: nuqs owns state independently. TanStack Router owns state at the route level. The route is the source of truth.

2. **Serialization**: nuqs handles serialization per-parser. TanStack Router uses Zod schemas + `JSON.stringify`/`JSON.parse` for complex types. Simple values (strings, numbers) are handled by `z.coerce`.

3. **Debouncing**: nuqs supports `debounceMs`/`throttleMs` at the parser level. With TanStack Router, wrap `navigate` calls in `useDebouncedCallback` yourself.

4. **Defaults stripping**: nuqs `clearOnDefault` removes default values from the URL. TanStack Router uses `stripSearchParams(defaultValues)` search middleware for the same effect.

5. **Type safety**: Both are fully type-safe. TanStack Router types flow from the `validateSearch` schema through `Route.useSearch()` automatically.
