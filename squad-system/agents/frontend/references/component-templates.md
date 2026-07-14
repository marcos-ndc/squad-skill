# Component Templates

Templates prontos para uso nos projetos da N&DC.
Copie, ajuste os nomes e adapte ao contexto.

---

## FormField — Wrapper universal de campo

```typescript
// components/ui/FormField/FormField.tsx
// Uso: <FormField label="Email" error={errors.email?.message} required>
//        <Input {...register('email')} />
//      </FormField>

interface FormFieldProps {
  label:       string
  error?:      string
  hint?:       string          // texto de ajuda abaixo do campo
  required?:   boolean
  children:    React.ReactNode
  className?:  string
}

export function FormField({ label, error, hint, required, children, className }: FormFieldProps) {
  const id = useId()

  return (
    <div className={cn('flex flex-col gap-1.5', className)}>
      <label
        htmlFor={id}
        className="text-sm font-medium text-text-primary"
      >
        {label}
        {required && (
          <span aria-hidden="true" className="text-feedback-error ml-1">*</span>
        )}
      </label>

      {/* Clona o filho injetando id + aria */}
      {React.cloneElement(children as React.ReactElement, {
        id,
        'aria-invalid':      error ? true : undefined,
        'aria-describedby':  error ? `${id}-error` : hint ? `${id}-hint` : undefined,
        'aria-required':     required,
      })}

      {hint && !error && (
        <p id={`${id}-hint`} className="text-xs text-text-secondary">
          {hint}
        </p>
      )}

      {error && (
        <p
          id={`${id}-error`}
          role="alert"
          className="text-xs text-feedback-error flex items-center gap-1"
        >
          <AlertCircle className="w-3 h-3 flex-shrink-0" aria-hidden="true" />
          {error}
        </p>
      )}
    </div>
  )
}
```

---

## DataTable — Tabela completa com sort e seleção

```typescript
// components/patterns/DataTable/DataTable.tsx

interface Column<T> {
  key:        keyof T | string
  header:     string
  sortable?:  boolean
  width?:     string
  render?:    (row: T) => React.ReactNode
}

interface DataTableProps<T extends { id: string }> {
  data:          T[]
  columns:       Column<T>[]
  isLoading?:    boolean
  error?:        string
  onRetry?:      () => void
  emptyState?:   React.ReactNode
  selectable?:   boolean
  onSelect?:     (ids: string[]) => void
  bulkActions?:  React.ReactNode  // aparece quando há seleção
}

export function DataTable<T extends { id: string }>({
  data, columns, isLoading, error, onRetry,
  emptyState, selectable, onSelect, bulkActions
}: DataTableProps<T>) {
  const [sortKey, setSortKey] = useState<string | null>(null)
  const [sortDir, setSortDir] = useState<'asc' | 'desc'>('asc')
  const [selected, setSelected] = useState<Set<string>>(new Set())

  const toggleSort = (key: string) => {
    if (sortKey === key) {
      setSortDir(d => d === 'asc' ? 'desc' : 'asc')
    } else {
      setSortKey(key)
      setSortDir('asc')
    }
  }

  const toggleAll = (e: React.ChangeEvent<HTMLInputElement>) => {
    const next = e.target.checked ? new Set(data.map(r => r.id)) : new Set<string>()
    setSelected(next)
    onSelect?.([...next])
  }

  const toggleRow = (id: string) => {
    const next = new Set(selected)
    next.has(id) ? next.delete(id) : next.add(id)
    setSelected(next)
    onSelect?.([...next])
  }

  if (isLoading) return <DataTableSkeleton columns={columns.length} rows={5} />
  if (error) return (
    <div className="flex flex-col items-center gap-3 py-12 text-center">
      <AlertCircle className="w-8 h-8 text-feedback-error" />
      <p className="text-text-secondary text-sm">{error}</p>
      {onRetry && <Button variant="secondary" size="sm" onClick={onRetry}>Tentar novamente</Button>}
    </div>
  )
  if (!data.length) return emptyState ?? <DefaultEmptyState />

  return (
    <div>
      {/* Bulk actions bar */}
      {selectable && selected.size > 0 && (
        <div
          className="flex items-center gap-3 px-4 py-2 bg-blue-50 border border-blue-200 rounded-lg mb-3"
          role="status"
          aria-live="polite"
        >
          <span className="text-sm font-medium text-blue-700">
            {selected.size} {selected.size === 1 ? 'item selecionado' : 'itens selecionados'}
          </span>
          {bulkActions}
          <Button variant="ghost" size="sm" onClick={() => { setSelected(new Set()); onSelect?.([]) }}>
            Limpar seleção
          </Button>
        </div>
      )}

      <div className="overflow-x-auto rounded-lg border border-border-default">
        <table className="w-full text-sm" aria-label="Tabela de dados">
          <thead className="bg-surface-raised border-b border-border-default">
            <tr>
              {selectable && (
                <th className="w-12 px-4 py-3">
                  <input
                    type="checkbox"
                    checked={selected.size === data.length && data.length > 0}
                    ref={el => {
                      if (el) el.indeterminate = selected.size > 0 && selected.size < data.length
                    }}
                    onChange={toggleAll}
                    aria-label="Selecionar todos"
                    className="rounded border-border-strong"
                  />
                </th>
              )}
              {columns.map(col => (
                <th
                  key={String(col.key)}
                  className={cn(
                    'px-4 py-3 text-left font-semibold text-text-secondary',
                    col.sortable && 'cursor-pointer hover:text-text-primary select-none'
                  )}
                  style={{ width: col.width }}
                  onClick={() => col.sortable && toggleSort(String(col.key))}
                  aria-sort={
                    sortKey === String(col.key)
                      ? sortDir === 'asc' ? 'ascending' : 'descending'
                      : col.sortable ? 'none' : undefined
                  }
                >
                  <span className="flex items-center gap-1.5">
                    {col.header}
                    {col.sortable && (
                      <SortIcon
                        active={sortKey === String(col.key)}
                        direction={sortDir}
                        aria-hidden="true"
                      />
                    )}
                  </span>
                </th>
              ))}
            </tr>
          </thead>
          <tbody className="divide-y divide-border-default">
            {data.map(row => (
              <tr
                key={row.id}
                className={cn(
                  'hover:bg-surface-raised transition-colors',
                  selected.has(row.id) && 'bg-blue-50'
                )}
              >
                {selectable && (
                  <td className="w-12 px-4 py-3">
                    <input
                      type="checkbox"
                      checked={selected.has(row.id)}
                      onChange={() => toggleRow(row.id)}
                      aria-label={`Selecionar linha ${row.id}`}
                      className="rounded border-border-strong"
                    />
                  </td>
                )}
                {columns.map(col => (
                  <td key={String(col.key)} className="px-4 py-3 text-text-primary">
                    {col.render
                      ? col.render(row)
                      : String(row[col.key as keyof T] ?? '—')
                    }
                  </td>
                ))}
              </tr>
            ))}
          </tbody>
        </table>
      </div>
    </div>
  )
}
```

---

## PageHeader — Cabeçalho de página padronizado

```typescript
// components/patterns/PageHeader/PageHeader.tsx

interface Breadcrumb {
  label: string
  href?: string
}

interface PageHeaderProps {
  title:        string
  description?: string
  breadcrumbs?: Breadcrumb[]
  actions?:     React.ReactNode
  badge?:       React.ReactNode
}

export function PageHeader({ title, description, breadcrumbs, actions, badge }: PageHeaderProps) {
  return (
    <div className="flex flex-col gap-4 mb-6">
      {breadcrumbs && breadcrumbs.length > 0 && (
        <nav aria-label="Navegação de caminho">
          <ol className="flex items-center gap-1.5 text-sm text-text-secondary">
            {breadcrumbs.map((crumb, i) => (
              <li key={i} className="flex items-center gap-1.5">
                {i > 0 && <ChevronRight className="w-3.5 h-3.5 flex-shrink-0" aria-hidden="true" />}
                {crumb.href ? (
                  <a href={crumb.href} className="hover:text-text-primary transition-colors">
                    {crumb.label}
                  </a>
                ) : (
                  <span aria-current="page" className="text-text-primary font-medium">
                    {crumb.label}
                  </span>
                )}
              </li>
            ))}
          </ol>
        </nav>
      )}

      <div className="flex items-start justify-between gap-4 flex-wrap">
        <div className="flex flex-col gap-1">
          <div className="flex items-center gap-3">
            <h1 className="text-2xl font-bold text-text-primary tracking-tight">
              {title}
            </h1>
            {badge}
          </div>
          {description && (
            <p className="text-text-secondary text-sm">{description}</p>
          )}
        </div>

        {actions && (
          <div className="flex items-center gap-2 flex-shrink-0">
            {actions}
          </div>
        )}
      </div>
    </div>
  )
}
```

---

## Skeleton — Loading states por contexto

```typescript
// components/ui/Skeleton/Skeleton.tsx

// Base
export function Skeleton({ className }: { className?: string }) {
  return (
    <div
      className={cn(
        'animate-pulse rounded-md bg-surface-overlay',
        className
      )}
      aria-hidden="true"
    />
  )
}

// Skeletons compostos por contexto
export function CardSkeleton() {
  return (
    <div className="p-4 border border-border-default rounded-lg space-y-3">
      <div className="flex items-center gap-3">
        <Skeleton className="w-10 h-10 rounded-full flex-shrink-0" />
        <div className="space-y-2 flex-1">
          <Skeleton className="h-4 w-3/4" />
          <Skeleton className="h-3 w-1/2" />
        </div>
      </div>
      <Skeleton className="h-3 w-full" />
      <Skeleton className="h-3 w-5/6" />
    </div>
  )
}

export function DataTableSkeleton({ columns, rows }: { columns: number; rows: number }) {
  return (
    <div className="rounded-lg border border-border-default overflow-hidden">
      {/* Header */}
      <div className="flex gap-4 px-4 py-3 bg-surface-raised border-b border-border-default">
        {Array.from({ length: columns }).map((_, i) => (
          <Skeleton key={i} className="h-4 flex-1" />
        ))}
      </div>
      {/* Rows */}
      {Array.from({ length: rows }).map((_, i) => (
        <div key={i} className="flex gap-4 px-4 py-3.5 border-b border-border-default last:border-0">
          {Array.from({ length: columns }).map((_, j) => (
            <Skeleton key={j} className="h-4 flex-1" style={{ opacity: 1 - i * 0.12 }} />
          ))}
        </div>
      ))}
    </div>
  )
}
```

---

## useAsync — Hook universal para operações assíncronas

```typescript
// hooks/useAsync.ts

type AsyncStatus = 'idle' | 'loading' | 'success' | 'error'

interface AsyncState<T> {
  status:   AsyncStatus
  data:     T | null
  error:    string | null
}

export function useAsync<T>(
  asyncFn: () => Promise<T>,
  immediate = true
) {
  const [state, setState] = useState<AsyncState<T>>({
    status: 'idle',
    data: null,
    error: null,
  })

  const execute = useCallback(async () => {
    setState({ status: 'loading', data: null, error: null })
    try {
      const data = await asyncFn()
      setState({ status: 'success', data, error: null })
      return data
    } catch (err) {
      const error = err instanceof Error ? err.message : 'Erro inesperado'
      setState({ status: 'error', data: null, error })
      throw err
    }
  }, [asyncFn])

  useEffect(() => {
    if (immediate) execute()
  }, [immediate]) // eslint-disable-line

  return {
    ...state,
    execute,
    isIdle:    state.status === 'idle',
    isLoading: state.status === 'loading',
    isSuccess: state.status === 'success',
    isError:   state.status === 'error',
  }
}
```
