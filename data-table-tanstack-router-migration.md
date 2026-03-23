# Data Table Component: nuqs to TanStack Start Migration

This document provides a comprehensive guide for replacing nuqs with TanStack Start's built-in type-safe search params in the data table component.

## Overview

The data table component currently uses `nuqs` for URL state management. This migration guide shows how to replace nuqs with TanStack Start's native `validateSearch` + `useSearch`/`useNavigate` pattern, which is already well-established in the codebase.

## Current nuqs Usage

nuqs is used in **2 files** for the data table:

| File | Usage |
|------|-------|
| `src/hooks/use-data-table.ts` | `useQueryState`, `useQueryStates` for pagination, sorting, and filters |
| `src/lib/parsers.ts` | `createParser` for custom sorting/filter state parsers |

**Important:** The `useDataTable` hook is currently **not consumed** by any component. The rest of the codebase already uses TanStack Router's pattern extensively (see `src/hooks/filters/` directory).

---

## Migration Strategy

### Pattern Comparison

| nuqs Pattern | TanStack Router Pattern |
|--------------|------------------------|
| `useQueryState("page", parseAsInteger)` | `useSearch()` + `navigate()` |
| `useQueryStates(filterParsers)` | Zod schema in `validateSearch` |
| `createParser()` | `z.string().transform()` |
| `.withDefault(value)` | `.default(value).catch(value)` |
| `debounceMs` option | `useDebouncedCallback(navigate, ms)` |
| `clearOnDefault` | `stripSearchParams(defaultValues)` middleware |

---

## File-by-File Replacement

### 1. `src/lib/parsers.ts`

#### Current (nuqs)

```typescript
import { createParser } from "nuqs/server"
import { z } from "zod"
import { dataTableConfig } from "@/config/data-table"
import { ExtendedColumnFilter, ExtendedColumnSort } from "@/types/data-table"

const sortingItemSchema = z.object({
  id: z.string(),
  desc: z.boolean()
})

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

const filterItemSchema = z.object({
  id: z.string(),
  value: z.union([z.string(), z.array(z.string())]),
  variant: z.enum(dataTableConfig.filterVariants),
  operator: z.enum(dataTableConfig.operators),
  filterId: z.string()
})

export const getFiltersStateParser = <TData>(columnIds?: string[] | Set<string>) => {
  const validKeys = columnIds ? (columnIds instanceof Set ? columnIds : new Set(columnIds)) : null

  return createParser({
    parse: (value) => {
      try {
        const parsed = JSON.parse(value)
        const result = z.array(filterItemSchema).safeParse(parsed)
        if (!result.success) return null
        if (validKeys && result.data.some((item) => !validKeys.has(item.id))) return null
        return result.data as ExtendedColumnFilter<TData>[]
      } catch { return null }
    },
    serialize: (value) => JSON.stringify(value),
    eq: (a, b) => a.length === b.length && a.every(...)
  })
}
```

#### Replacement (Pure Zod)

```typescript
import { z } from "zod"
import { dataTableConfig } from "@/config/data-table"

const sortingItemSchema = z.object({
  id: z.string(),
  desc: z.boolean()
})

// Use in route's validateSearch to parse sort param from URL
// URL format: ?sort=[{"id":"name","desc":false}]
export const sortingSearchSchema = z
  .string()
  .optional()
  .default("[]")
  .transform((value) => {
    try {
      const parsed = JSON.parse(value)
      const result = z.array(sortingItemSchema).safeParse(parsed)
      return result.success ? result.data : []
    } catch {
      return []
    }
  })
  .catch([])

// Optional: validate against known column IDs at runtime
export function createSortingSchema(columnIds: Set<string>) {
  return sortingSearchSchema.refine(
    (sorting) => sorting.every((item) => columnIds.has(item.id)),
    { message: "Invalid sort column" }
  )
}

const filterItemSchema = z.object({
  id: z.string(),
  value: z.union([z.string(), z.array(z.string())]),
  variant: z.enum(dataTableConfig.filterVariants),
  operator: z.enum(dataTableConfig.operators),
  filterId: z.string()
})

// URL format: ?filters=[{"id":"status","value":"DRAFT",...}]
export const filtersSearchSchema = z
  .string()
  .optional()
  .default("[]")
  .transform((value) => {
    try {
      const parsed = JSON.parse(value)
      const result = z.array(filterItemSchema).safeParse(parsed)
      return result.success ? result.data : []
    } catch {
      return []
    }
  })
  .catch([])

// Export type for use in schemas
export type FilterItemSchema = z.infer<typeof filterItemSchema>
export type SortingItemSchema = z.infer<typeof sortingItemSchema>
```

---

### 2. `src/hooks/use-data-table.ts`

#### Current (nuqs)

```typescript
import {
  parseAsArrayOf,
  parseAsInteger,
  parseAsString,
  type SingleParser,
  type UseQueryStateOptions,
  useQueryState,
  useQueryStates
} from "nuqs"
import * as React from "react"

export function useDataTable<TData>(props: UseDataTableProps<TData>) {
  const {
    columns,
    pageCount = -1,
    initialState,
    queryKeys,
    history = "replace",
    debounceMs = 300,
    clearOnDefault = false,
    enableAdvancedFilter = false,
    ...tableProps
  } = props

  // nuqs manages URL state
  const [page, setPage] = useQueryState(pageKey, parseAsInteger.withDefault(1))
  const [perPage, setPerPage] = useQueryState(perPageKey, parseAsInteger.withDefault(10))
  const [sorting, setSorting] = useQueryState(sortKey, getSortingStateParser<TData>(columnIds).withDefault([]))
  const [filterValues, setFilterValues] = useQueryStates(filterParsers)
  
  // ... rest of hook
}
```

#### Replacement (TanStack Router)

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
import { z } from "zod"

import { useDebouncedCallback } from "@/hooks/use-debounced-callback"
import type { ExtendedColumnSort } from "@/types/data-table"

const DEBOUNCE_MS = 300

// ---- Base search schema for data tables ----
// Extend this in your route's validateSearch
export const dataTableSearchSchema = z.object({
  page: z.coerce.number().int().positive().default(1).catch(1),
  perPage: z.coerce.number().int().positive().default(10).catch(10),
  sort: z
    .string()
    .optional()
    .default("[]")
    .transform((value) => {
      try {
        return JSON.parse(value) as Array<{ id: string; desc: boolean }>
      } catch {
        return []
      }
    })
    .catch([]),
  filters: z
    .string()
    .optional()
    .default("[]")
    .transform((value) => {
      try {
        return JSON.parse(value) as Array<{
          id: string
          value: string | string[]
          variant: string
          operator: string
          filterId: string
        }>
      } catch {
        return []
      }
    })
    .catch([])
})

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
  // Pass validated search params from Route.useSearch()
  search: DataTableSearchParams & Record<string, unknown>
  // Pass navigate function from Route.useNavigate()
  navigate: NavigateFn
  // Optional: column IDs for validation (computed from columns by default)
  columnIds?: Set<string>
  debounceMs?: number
  enableAdvancedFilter?: boolean
  // Additional filter param names to include in navigation
  filterParamNames?: string[]
}

export function useDataTable<TData>(props: UseDataTableProps<TData>) {
  const {
    columns,
    pageCount = -1,
    initialState,
    search,
    navigate,
    columnIds: providedColumnIds,
    debounceMs = DEBOUNCE_MS,
    enableAdvancedFilter = false,
    filterParamNames = [],
    ...tableProps
  } = props

  const computedColumnIds = React.useMemo(
    () => providedColumnIds ?? new Set(columns.map((column) => column.id).filter(Boolean) as string[]),
    [columns, providedColumnIds]
  )

  // ---- Internal state (not URL-synced) ----
  const [rowSelection, setRowSelection] = React.useState<RowSelectionState>(
    initialState?.rowSelection ?? {}
  )
  const [columnVisibility, setColumnVisibility] = React.useState<VisibilityState>(
    initialState?.columnVisibility ?? {}
  )

  // ---- Pagination from search params ----
  const pagination: PaginationState = React.useMemo(
    () => ({
      pageIndex: search.page - 1, // 0-based for TanStack Table
      pageSize: search.perPage
    }),
    [search.page, search.perPage]
  )

  const onPaginationChange = React.useCallback(
    (updaterOrValue: Updater<PaginationState>) => {
      const newPagination =
        typeof updaterOrValue === "function" ? updaterOrValue(pagination) : updaterOrValue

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

  // ---- Sorting from search params ----
  const sorting = (search.sort ?? initialState?.sorting ?? []) as ExtendedColumnSort<TData>[]

  const onSortingChange = React.useCallback(
    (updaterOrValue: Updater<SortingState>) => {
      const newSorting =
        typeof updaterOrValue === "function" ? updaterOrValue(sorting) : updaterOrValue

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

  // ---- Column filters ----
  const filterableColumns = React.useMemo(() => {
    if (enableAdvancedFilter) return []
    return columns.filter((column) => column.enableColumnFilter)
  }, [columns, enableAdvancedFilter])

  // Build initial column filters from search params
  const initialColumnFilters: ColumnFiltersState = React.useMemo(() => {
    if (enableAdvancedFilter) return []

    const filters: ColumnFiltersState = []

    // From advanced filter format (if present)
    if (search.filters && search.filters.length > 0) {
      for (const filter of search.filters) {
        filters.push({ id: filter.id, value: filter.value })
      }
    }

    // From simple filter params (defined in filterParamNames)
    for (const paramName of filterParamNames) {
      const value = (search as Record<string, unknown>)[paramName]
      if (value !== undefined && value !== null && value !== "") {
        filters.push({
          id: paramName,
          value: typeof value === "string" ? [value] : (value as string[])
        })
      }
    }

    // Also check column enableColumnFilter for simple filter values
    for (const column of filterableColumns) {
      const id = column.id ?? ""
      if (filters.some((f) => f.id === id)) continue // already added

      const columnMeta = column.meta
      const value = (search as Record<string, unknown>)[id]

      if (value !== undefined && value !== null && value !== "") {
        if (typeof value === "string" && columnMeta?.options) {
          // Multi-select: comma-separated or array
          filters.push({ id, value: value.split(",") })
        } else if (Array.isArray(value)) {
          filters.push({ id, value })
        } else {
          filters.push({ id, value: [value as string] })
        }
      }
    }

    return filters
  }, [search, filterParamNames, filterableColumns, enableAdvancedFilter])

  const [columnFilters, setColumnFilters] =
    React.useState<ColumnFiltersState>(initialColumnFilters)

  // Debounced navigation for filter changes
  const debouncedNavigate = useDebouncedCallback(
    (updates: Record<string, unknown>) => {
      navigate({
        to: ".",
        search: (prev: Record<string, unknown>) => ({
          ...prev,
          ...updates,
          page: 1 // Reset to first page on filter change
        })
      })
    },
    debounceMs
  )

  const onColumnFiltersChange = React.useCallback(
    (updaterOrValue: Updater<ColumnFiltersState>) => {
      if (enableAdvancedFilter) return

      setColumnFilters((prev) => {
        const next = typeof updaterOrValue === "function" ? updaterOrValue(prev) : updaterOrValue

        const filterUpdates: Record<string, string | string[] | undefined> = {}

        // Map column filters to URL params
        for (const filter of next) {
          if (filterableColumns.find((c) => c.id === filter.id)) {
            filterUpdates[filter.id] = filter.value as string | string[]
          }
        }

        // Clear removed filters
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

  // ---- Table instance ----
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

### 3. Route Definition

#### How to Wire Up in a Route

```typescript
// src/app/app/invoices/index.tsx
import { useSuspenseQuery } from "@tanstack/react-query"
import { createFileRoute, useNavigate } from "@tanstack/react-router"
import { z } from "zod"
import { dataTableSearchSchema } from "@/hooks/use-data-table"
import { InvoicesTable } from "@/components/tables/invoices/invoices-table"

// Extend base schema with route-specific filters
const invoicesSearchSchema = dataTableSearchSchema.extend({
  q: z.string().optional().catch(""),
  status: z.enum(["DRAFT", "PENDING", "PARTIALLY_PAID", "PAID", "CANCELLED"]).optional().catch(undefined),
  memberId: z.string().optional().catch(undefined),
  startDate: z.string().optional().catch(undefined),
  endDate: z.string().optional().catch(undefined)
})

const defaultValues = invoicesSearchSchema.parse({})

export const Route = createFileRoute("/app/invoices/")({
  validateSearch: invoicesSearchSchema,
  search: {
    middlewares: [stripSearchParams(defaultValues)]
  },
  component: InvoicesPage
})

function InvoicesPage() {
  const search = Route.useSearch()
  const navigate = useNavigate()
  
  // ... component code
}
```

---

### 4. Component Usage

#### Before (nuqs)

```typescript
function InvoicesTable({ data, pageCount }) {
  const { table } = useDataTable({
    columns,
    data,
    pageCount,
    queryKeys: { page: "page", perPage: "pageSize", sort: "sort" },
    // nuqs handles URL state internally
  })
  
  return <DataTable table={table} />
}
```

#### After (TanStack Router)

```typescript
function InvoicesTable({ data, pageCount }) {
  const search = Route.useSearch()
  const navigate = useNavigate()

  const { table } = useDataTable({
    columns,
    data,
    pageCount,
    search,     // Pass validated search params
    navigate,   // Pass navigate function
    filterParamNames: ["status", "memberId"], // Simple filter params
  })

  return <DataTable table={table} />
}
```

---

## Concept Mapping

| nuqs | TanStack Router | Notes |
|------|----------------|-------|
| `useQueryState("page")` | `Route.useSearch().page` | Read from validated search |
| `setPage(2)` | `navigate({ to: ".", search: (prev) => ({ ...prev, page: 2 }) })` | Write via navigate |
| `useQueryStates(parsers)` | `Route.useSearch()` | All params from single object |
| `parseAsInteger` | `z.coerce.number().int()` | Zod coercion handles URL string-to-number |
| `parseAsString` | `z.string()` | Direct Zod type |
| `parseAsArrayOf(x)` | `z.string().transform(v => v.split(","))` | Or use array in schema |
| `createParser()` | `z.string().transform(parseFn)` | Zod transforms replace parsers |
| `.withDefault(x)` | `.default(x).catch(x)` | `.catch()` handles invalid input |
| `.withOptions({ history: "replace" })` | `navigate({ to: ".", replace: true, search })` | Per-call option |
| `debounceMs: 300` | Wrap `navigate` in `useDebouncedCallback` | Manual debounce |
| `clearOnDefault: true` | `stripSearchParams(defaultValues)` middleware | Route-level config |

---

## Migration Steps

### Step 1: Update Parsers

**File:** `src/lib/parsers.ts`

1. Remove `import { createParser } from "nuqs/server"`
2. Replace `getSortingStateParser()` with `sortingSearchSchema` pure Zod schema
3. Replace `getFiltersStateParser()` with `filtersSearchSchema` pure Zod schema
4. Export schemas for use in route `validateSearch`

### Step 2: Update Hook

**File:** `src/hooks/use-data-table.ts`

1. Remove all nuqs imports
2. Export `dataTableSearchSchema` for route use
3. Accept `search` and `navigate` as props instead of managing URL state
4. Use `navigate({ to: ".", search: (prev) => ({ ...prev, ...updates }) })` for all updates

### Step 3: Remove from Package

```bash
pnpm remove nuqs
```

### Step 4: Verify

```bash
grep -r "nuqs" src/
# Should return no results
```

---

## Key Differences to Remember

### 1. State Ownership

- **nuqs:** Owns URL state independently, syncs to/from URL automatically
- **TanStack Router:** Route owns URL state via `validateSearch`, components read/write via hooks

### 2. Serialization

- **nuqs:** `createParser()` handles serialization per-parser
- **TanStack Router:** Zod schemas + `JSON.stringify`/`JSON.parse` for complex types

### 3. Debouncing

- **nuqs:** Built-in `debounceMs`/`throttleMs` options
- **TanStack Router:** Wrap `navigate` calls in `useDebouncedCallback` manually

### 4. Default Values

- **nuqs:** `clearOnDefault` removes defaults from URL
- **TanStack Router:** `stripSearchParams(defaultValues)` middleware does same

### 5. History Mode

- **nuqs:** `history: "push" | "replace"` option
- **TanStack Router:** `navigate({ replace: true })` per-call

---

## Benefits of This Migration

1. **Single source of truth:** Route's `validateSearch` is the single source of truth for URL params
2. **Type safety:** End-to-end types from schema → route → component
3. **Smaller bundle:** Remove nuqs dependency (~10KB)
4. **Consistency:** Matches existing pattern used in `src/hooks/filters/`
5. **Better DX:** Single pattern across entire app, easier to reason about

---

## Example: Complete Migration for Invoice List

```typescript
// 1. Route with extended schema
// src/app/app/invoices/index.tsx
import { createFileRoute, stripSearchParams, useNavigate } from "@tanstack/react-router"
import { z } from "zod"
import { dataTableSearchSchema } from "@/hooks/use-data-table"

const invoiceStatuses = ["DRAFT", "PENDING", "PARTIALLY_PAID", "PAID", "CANCELLED"] as const

const invoicesSearchSchema = dataTableSearchSchema.extend({
  q: z.string().optional().catch(""),
  status: z.enum(invoiceStatuses).optional().catch(undefined),
  memberId: z.string().optional().catch(undefined)
})

type InvoicesSearchParams = z.infer<typeof invoicesSearchSchema>

const defaultValues: InvoicesSearchParams = {
  page: 1,
  perPage: 10,
  sort: "[]",
  filters: "[]",
  q: "",
  status: undefined,
  memberId: undefined
}

export const Route = createFileRoute("/app/invoices/")({
  validateSearch: invoicesSearchSchema,
  search: {
    middlewares: [stripSearchParams(defaultValues)]
  },
  component: InvoicesPage
})

function InvoicesPage() {
  const search = Route.useSearch()
  const navigate = useNavigate()
  
  return (
    <InvoicesTable
      search={search}
      navigate={navigate}
    />
  )
}

// 2. Table component using the hook
// src/components/tables/invoices/invoices-table.tsx
function InvoicesTable({ search, navigate }: { search: InvoicesSearchParams; navigate: NavigateFn }) {
  const columns = useInvoiceColumns()
  
  const { data, pageCount } = useSuspenseQuery(
    orpc.invoices.list.queryOptions({
      input: {
        page: search.page,
        pageSize: search.perPage,
        status: search.status,
        q: search.q
      }
    })
  )

  const { table } = useDataTable({
    columns,
    data: data.rows,
    pageCount,
    search,
    navigate,
    filterParamNames: ["status", "memberId"]
  })

  return (
    <DataTable table={table}>
      <DataTableToolbar table={table} />
      <DataTablePagination table={table} />
    </DataTable>
  )
}
```

---

## Summary

| Aspect | Change Required |
|--------|----------------|
| **Parsers** | Replace `createParser()` with Zod `z.string().transform()` |
| **Hook** | Accept `search`/`navigate` props; use `navigate()` for all URL updates |
| **Routes** | Add `validateSearch` + `stripSearchParams` middleware |
| **Components** | Get `search`/`navigate` from route hooks; pass to `useDataTable` |
| **Debouncing** | Use `useDebouncedCallback()` around `navigate` calls |
| **Defaults** | Use `stripSearchParams(defaultValues)` in route |

The migration removes nuqs dependency while maintaining full type safety and URL synchronization, using TanStack Start's native search params support that's already well-established in your codebase.