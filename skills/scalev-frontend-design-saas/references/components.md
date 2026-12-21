## 17. Component Snippets

> Copy-paste-ready. React + Tailwind by default; vanilla HTML provided where the React version would obscure the structural CSS. All examples assume the `tokens.css` and tailwind config from Sections 14 / 15.6 are loaded.

### 17.1 Buttons

#### BTN-PRIMARY

```tsx
<button
  className="inline-flex items-center justify-center gap-1.5
             h-8 px-3 rounded-md text-sm font-medium
             bg-brand-600 text-white
             hover:bg-brand-700
             active:bg-brand-800
             focus-visible:outline-none focus-visible:shadow-focus
             disabled:opacity-50 disabled:cursor-not-allowed
             transition-colors duration-150"
>
  Save changes
</button>
```

#### BTN-SECONDARY

```tsx
<button
  className="inline-flex items-center justify-center gap-1.5
             h-8 px-3 rounded-md text-sm font-medium
             bg-surface text-neutral-900 dark:text-neutral-50
             border border-neutral-200 dark:border-neutral-800
             hover:bg-neutral-50 dark:hover:bg-neutral-800/50
             hover:border-neutral-300 dark:hover:border-neutral-700
             active:bg-neutral-100 dark:active:bg-neutral-800
             focus-visible:outline-none focus-visible:shadow-focus
             disabled:opacity-50 disabled:cursor-not-allowed
             transition-colors duration-150"
>
  Cancel
</button>
```

#### BTN-GHOST

```tsx
<button
  className="inline-flex items-center justify-center gap-1.5
             h-8 px-2.5 rounded-md text-sm font-medium
             bg-transparent text-neutral-700 dark:text-neutral-300
             hover:bg-neutral-100 dark:hover:bg-neutral-800/50
             hover:text-neutral-900 dark:hover:text-neutral-50
             focus-visible:outline-none focus-visible:shadow-focus
             disabled:opacity-50 disabled:cursor-not-allowed
             transition-colors duration-150"
>
  Edit
</button>
```

#### BTN-DESTRUCTIVE

```tsx
<button
  className="inline-flex items-center justify-center gap-1.5
             h-8 px-3 rounded-md text-sm font-medium
             bg-red-600 text-white
             hover:bg-red-700
             active:bg-red-800
             focus-visible:outline-none focus-visible:shadow-focus-error
             disabled:opacity-50 disabled:cursor-not-allowed
             transition-colors duration-150"
>
  Delete project
</button>
```

#### BTN-ICON (square)

```tsx
<button
  aria-label="Settings"
  className="inline-flex items-center justify-center
             w-8 h-8 rounded-md
             bg-transparent text-neutral-600 dark:text-neutral-400
             hover:bg-neutral-100 dark:hover:bg-neutral-800/50
             hover:text-neutral-900 dark:hover:text-neutral-50
             focus-visible:outline-none focus-visible:shadow-focus
             transition-colors duration-150"
>
  <SettingsIcon className="w-4 h-4" strokeWidth={1.75} />
</button>
```

#### BTN-LOADING

```tsx
<button
  disabled
  className="inline-flex items-center justify-center gap-2
             h-8 px-3 rounded-md text-sm font-medium
             bg-brand-600 text-white opacity-80 cursor-progress"
>
  <svg className="w-3.5 h-3.5 animate-spin" viewBox="0 0 16 16" fill="none">
    <circle cx="8" cy="8" r="6" stroke="currentColor" strokeOpacity="0.3" strokeWidth="2" />
    <path d="M14 8a6 6 0 0 0-6-6" stroke="currentColor" strokeWidth="2" strokeLinecap="round" />
  </svg>
  Saving…
</button>
```

#### BTN-LINK

```tsx
<a
  href="/docs"
  className="inline-flex items-center gap-1
             text-sm font-medium text-brand-600 dark:text-brand-fg
             hover:text-brand-700 hover:underline underline-offset-4
             focus-visible:outline-none focus-visible:shadow-focus
             rounded-sm transition-colors duration-150"
>
  Read the docs
  <ArrowRightIcon className="w-3.5 h-3.5" />
</a>
```

#### BTN-SEGMENTED (radio group)

```tsx
<div className="inline-flex p-0.5 bg-neutral-100 dark:bg-neutral-800/50 rounded-md gap-0.5">
  {options.map((opt) => (
    <button
      key={opt.value}
      onClick={() => setValue(opt.value)}
      className={cn(
        'px-2.5 h-7 rounded text-sm font-medium transition-colors duration-100',
        value === opt.value
          ? 'bg-surface text-neutral-900 dark:text-neutral-50 shadow-xs'
          : 'text-neutral-600 dark:text-neutral-400 hover:text-neutral-900'
      )}
    >
      {opt.label}
    </button>
  ))}
</div>
```

### 17.2 Inputs

#### INPUT-TEXT

```tsx
<input
  type="text"
  placeholder="customer@example.com"
  className="block w-full h-8 px-3 rounded-md text-sm
             bg-surface text-neutral-900 dark:text-neutral-50
             placeholder:text-neutral-400 dark:placeholder:text-neutral-500
             border border-neutral-200 dark:border-neutral-800
             hover:border-neutral-300 dark:hover:border-neutral-700
             focus:border-brand-600 focus:outline-none focus:shadow-focus
             disabled:opacity-50 disabled:cursor-not-allowed
             transition-colors duration-150"
/>
```

#### INPUT-WITH-LABEL-HELP

```tsx
<div className="space-y-1.5">
  <label htmlFor="email" className="block text-sm font-medium">
    Work email
  </label>
  <input
    id="email"
    type="email"
    aria-describedby="email-help"
    className="block w-full h-8 px-3 rounded-md text-sm
               bg-surface border border-neutral-200 dark:border-neutral-800
               focus:border-brand-600 focus:outline-none focus:shadow-focus"
  />
  <p id="email-help" className="text-xs text-neutral-500">
    We'll use this for receipts and password resets.
  </p>
</div>
```

#### INPUT-ERROR-STATE

```tsx
<div className="space-y-1.5">
  <label htmlFor="email-err" className="block text-sm font-medium">
    Work email
  </label>
  <input
    id="email-err"
    aria-invalid="true"
    aria-describedby="email-err-msg"
    className="block w-full h-8 px-3 rounded-md text-sm
               bg-surface border border-red-500
               focus:outline-none focus:shadow-focus-error"
  />
  <p id="email-err-msg" role="alert" className="text-xs text-red-600 dark:text-red-400">
    Enter a valid email address.
  </p>
</div>
```

#### INPUT-WITH-LEADING-ICON

```tsx
<div className="relative">
  <SearchIcon className="absolute left-2.5 top-1/2 -translate-y-1/2 w-4 h-4 text-neutral-400" />
  <input
    type="search"
    placeholder="Search customers…"
    className="block w-full h-8 pl-8 pr-3 rounded-md text-sm
               bg-surface border border-neutral-200 dark:border-neutral-800
               focus:border-brand-600 focus:outline-none focus:shadow-focus"
  />
  <kbd className="absolute right-2 top-1/2 -translate-y-1/2 hidden sm:inline-flex
                   items-center gap-0.5 px-1.5 h-5 rounded text-[11px] font-mono
                   text-neutral-500 bg-neutral-100 dark:bg-neutral-800
                   border border-neutral-200 dark:border-neutral-700">
    ⌘K
  </kbd>
</div>
```

#### TEXTAREA

```tsx
<textarea
  rows={4}
  placeholder="What's this for?"
  className="block w-full px-3 py-2 rounded-md text-sm
             bg-surface border border-neutral-200 dark:border-neutral-800
             focus:border-brand-600 focus:outline-none focus:shadow-focus
             resize-y min-h-[80px]
             transition-colors duration-150"
/>
```

#### SELECT (native)

```tsx
<div className="relative">
  <select
    className="appearance-none block w-full h-8 pl-3 pr-9 rounded-md text-sm
               bg-surface text-neutral-900 dark:text-neutral-50
               border border-neutral-200 dark:border-neutral-800
               focus:border-brand-600 focus:outline-none focus:shadow-focus
               transition-colors duration-150"
  >
    <option>USD</option>
    <option>EUR</option>
    <option>GBP</option>
  </select>
  <ChevronDownIcon className="pointer-events-none absolute right-2.5 top-1/2 -translate-y-1/2 w-4 h-4 text-neutral-400" />
</div>
```

#### CHECKBOX

```tsx
<label className="inline-flex items-center gap-2 cursor-pointer select-none">
  <input
    type="checkbox"
    className="peer sr-only"
    checked={checked}
    onChange={(e) => setChecked(e.target.checked)}
  />
  <span
    className="grid place-items-center w-4 h-4 rounded-[4px]
               bg-surface border border-neutral-300 dark:border-neutral-700
               peer-checked:bg-brand-600 peer-checked:border-brand-600
               peer-focus-visible:shadow-focus
               transition-colors duration-100"
  >
    {checked && (
      <svg className="w-3 h-3 text-white" viewBox="0 0 12 12" fill="none">
        <path d="M2.5 6L5 8.5L9.5 4" stroke="currentColor" strokeWidth="1.75" strokeLinecap="round" strokeLinejoin="round" />
      </svg>
    )}
  </span>
  <span className="text-sm">Send email receipts</span>
</label>
```

#### SWITCH (toggle)

```tsx
<button
  role="switch"
  aria-checked={on}
  onClick={() => setOn(!on)}
  className={cn(
    'relative inline-flex items-center w-9 h-5 rounded-full',
    'transition-colors duration-150',
    'focus-visible:outline-none focus-visible:shadow-focus',
    on ? 'bg-brand-600' : 'bg-neutral-300 dark:bg-neutral-700'
  )}
>
  <span
    className={cn(
      'inline-block w-4 h-4 rounded-full bg-white shadow-sm',
      'transition-transform duration-150',
      on ? 'translate-x-[18px]' : 'translate-x-0.5'
    )}
  />
</button>
```

#### RADIO GROUP

```tsx
<div role="radiogroup" aria-label="Plan" className="space-y-2">
  {plans.map((plan) => (
    <label
      key={plan.id}
      className={cn(
        'flex items-start gap-3 p-3 rounded-md border cursor-pointer',
        'transition-colors duration-100',
        value === plan.id
          ? 'border-brand-600 bg-brand-50/50 dark:bg-brand-fg/10'
          : 'border-neutral-200 dark:border-neutral-800 hover:border-neutral-300'
      )}
    >
      <input
        type="radio"
        name="plan"
        value={plan.id}
        checked={value === plan.id}
        onChange={() => setValue(plan.id)}
        className="peer sr-only"
      />
      <span className={cn(
        'mt-0.5 grid place-items-center w-4 h-4 rounded-full border-2',
        value === plan.id ? 'border-brand-600' : 'border-neutral-300 dark:border-neutral-600'
      )}>
        {value === plan.id && (
          <span className="w-1.5 h-1.5 rounded-full bg-brand-600" />
        )}
      </span>
      <span className="flex-1">
        <span className="block text-sm font-medium">{plan.name}</span>
        <span className="block text-xs text-neutral-600 dark:text-neutral-400 mt-0.5">
          {plan.description}
        </span>
      </span>
      <span className="text-sm font-medium tabular-nums">{plan.price}</span>
    </label>
  ))}
</div>
```

### 17.3 Form Row (label-left, input-right)

```tsx
function FormRow({ label, hint, children }: { label: string; hint?: string; children: React.ReactNode }) {
  return (
    <div className="grid grid-cols-1 md:grid-cols-[240px_1fr] gap-2 md:gap-6 py-5
                    border-b border-neutral-200 dark:border-neutral-800 last:border-b-0">
      <div>
        <label className="text-sm font-medium text-neutral-900 dark:text-neutral-50">
          {label}
        </label>
        {hint && (
          <p className="mt-1 text-xs text-neutral-500 dark:text-neutral-400">
            {hint}
          </p>
        )}
      </div>
      <div className="min-w-0">{children}</div>
    </div>
  );
}

// Usage
<form>
  <FormRow label="Display name" hint="Shown to teammates in mentions.">
    <Input value={name} onChange={setName} maxLength={64} />
  </FormRow>
  <FormRow label="Time zone">
    <Select value={tz} onChange={setTz}>{tzOptions}</Select>
  </FormRow>
</form>
```

### 17.4 Cards

#### CARD-DEFAULT

```tsx
<div className="bg-surface border border-neutral-200 dark:border-neutral-800 rounded-lg p-5">
  <div className="flex items-start justify-between mb-3">
    <div>
      <h3 className="text-base font-semibold">API keys</h3>
      <p className="text-xs text-neutral-500 mt-0.5">
        Used to authenticate requests to your account.
      </p>
    </div>
    <Button variant="secondary" size="sm">Create key</Button>
  </div>
  <div className="text-sm">{/* card body */}</div>
</div>
```

#### CARD-KPI (stat tile)

```tsx
<div className="bg-surface border border-neutral-200 dark:border-neutral-800 rounded-lg p-4">
  <div className="flex items-center justify-between">
    <p className="text-xs font-medium text-neutral-500 uppercase tracking-wider">
      Active subscriptions
    </p>
    <UsersIcon className="w-4 h-4 text-neutral-400" />
  </div>
  <div className="mt-2 flex items-baseline gap-2">
    <span className="text-3xl font-semibold tabular-nums tracking-tight">
      1,247
    </span>
    <span className="text-xs font-medium text-green-600 dark:text-green-400">
      +12.4%
    </span>
  </div>
  <p className="mt-0.5 text-xs text-neutral-500">vs. previous 30 days</p>
</div>
```

#### CARD-INTERACTIVE (clickable list item)

```tsx
<button
  className="group w-full text-left
             bg-surface border border-neutral-200 dark:border-neutral-800 rounded-lg p-4
             hover:border-neutral-300 dark:hover:border-neutral-700 hover:shadow-sm
             focus-visible:outline-none focus-visible:shadow-focus
             transition-all duration-150"
>
  <div className="flex items-center gap-3">
    <Avatar src={project.icon} size={32} />
    <div className="flex-1 min-w-0">
      <div className="text-sm font-medium truncate">{project.name}</div>
      <div className="text-xs text-neutral-500 truncate">{project.url}</div>
    </div>
    <ChevronRightIcon className="w-4 h-4 text-neutral-400 group-hover:text-neutral-600 group-hover:translate-x-0.5 transition-all" />
  </div>
</button>
```

### 17.5 Data Table

```tsx
function DataTable({ rows, columns }: Props) {
  return (
    <div className="bg-surface border border-neutral-200 dark:border-neutral-800 rounded-lg overflow-hidden">
      {/* Toolbar */}
      <div className="flex items-center gap-2 p-3 border-b border-neutral-200 dark:border-neutral-800">
        <div className="relative flex-1 max-w-xs">
          <SearchIcon className="absolute left-2.5 top-1/2 -translate-y-1/2 w-4 h-4 text-neutral-400" />
          <input
            type="search"
            placeholder="Search…"
            className="block w-full h-8 pl-8 pr-3 rounded-md text-sm
                       bg-surface border border-neutral-200 dark:border-neutral-800
                       focus:border-brand-600 focus:outline-none focus:shadow-focus"
          />
        </div>
        <Button variant="secondary" size="sm">
          <FilterIcon className="w-3.5 h-3.5" /> Filter
        </Button>
        <div className="ml-auto flex items-center gap-2">
          <Button variant="ghost" size="sm">Export</Button>
        </div>
      </div>

      {/* Table */}
      <div className="overflow-x-auto">
        <table className="w-full text-sm">
          <thead className="bg-neutral-50 dark:bg-neutral-900/50">
            <tr>
              {columns.map((col) => (
                <th
                  key={col.key}
                  scope="col"
                  className={cn(
                    'px-4 py-2.5 font-medium text-neutral-600 dark:text-neutral-400',
                    col.numeric ? 'text-right' : 'text-left',
                    col.sortable && 'cursor-pointer hover:text-neutral-900'
                  )}
                  onClick={() => col.sortable && toggleSort(col.key)}
                >
                  <span className="inline-flex items-center gap-1">
                    {col.label}
                    {col.sortable && sortKey === col.key && (
                      <ChevronDownIcon className={cn('w-3 h-3', sortDir === 'asc' && 'rotate-180')} />
                    )}
                  </span>
                </th>
              ))}
              <th className="w-8 px-4 py-2.5" /> {/* row action column */}
            </tr>
          </thead>
          <tbody>
            {rows.map((row) => (
              <tr
                key={row.id}
                className="group border-t border-neutral-200 dark:border-neutral-800
                           hover:bg-neutral-50 dark:hover:bg-neutral-900/30
                           transition-colors duration-100"
              >
                {columns.map((col) => (
                  <td
                    key={col.key}
                    className={cn(
                      'px-4 py-2.5',
                      col.numeric && 'text-right tabular-nums font-mono text-xs',
                      col.muted && 'text-neutral-500'
                    )}
                  >
                    {col.render ? col.render(row) : row[col.key]}
                  </td>
                ))}
                <td className="px-2 py-2.5">
                  <button
                    aria-label="Row actions"
                    className="opacity-0 group-hover:opacity-100 focus-visible:opacity-100
                               w-7 h-7 rounded grid place-items-center
                               hover:bg-neutral-200 dark:hover:bg-neutral-800
                               transition-opacity duration-100"
                  >
                    <MoreHorizontalIcon className="w-4 h-4" />
                  </button>
                </td>
              </tr>
            ))}
          </tbody>
        </table>
      </div>

      {/* Pagination */}
      <div className="flex items-center justify-between px-4 py-3 border-t border-neutral-200 dark:border-neutral-800 text-xs text-neutral-500">
        <span>Showing 1–25 of <span className="tabular-nums">1,247</span></span>
        <div className="flex items-center gap-1">
          <Button variant="ghost" size="sm" disabled>Previous</Button>
          <Button variant="ghost" size="sm">Next</Button>
        </div>
      </div>
    </div>
  );
}
```

#### TABLE-SKELETON-ROW

```tsx
function TableSkeleton({ rows = 8, cols = 5 }: { rows?: number; cols?: number }) {
  return (
    <tbody>
      {Array.from({ length: rows }).map((_, i) => (
        <tr key={i} className="border-t border-neutral-200 dark:border-neutral-800">
          {Array.from({ length: cols }).map((__, j) => (
            <td key={j} className="px-4 py-3">
              <div
                className="h-4 rounded skeleton"
                style={{ width: `${40 + Math.random() * 50}%` }}
              />
            </td>
          ))}
        </tr>
      ))}
    </tbody>
  );
}
```

### 17.6 Navigation

#### SIDEBAR

```tsx
function Sidebar() {
  return (
    <aside className="hidden lg:flex flex-col w-64 shrink-0 border-r border-neutral-200 dark:border-neutral-800 bg-canvas">
      {/* Workspace switcher */}
      <button className="flex items-center gap-2 m-2 p-2 rounded-md hover:bg-neutral-100 dark:hover:bg-neutral-800/50 transition-colors">
        <div className="w-6 h-6 rounded bg-brand-600 grid place-items-center text-white text-xs font-semibold">
          A
        </div>
        <span className="flex-1 text-left text-sm font-medium truncate">Acme Corp</span>
        <ChevronsUpDownIcon className="w-3.5 h-3.5 text-neutral-400" />
      </button>

      {/* Nav */}
      <nav className="flex-1 overflow-y-auto px-2 pb-2">
        <SidebarSection label="Workspace">
          <SidebarItem icon={<HomeIcon />} href="/" active>Dashboard</SidebarItem>
          <SidebarItem icon={<UsersIcon />} href="/customers" badge="247">Customers</SidebarItem>
          <SidebarItem icon={<FileTextIcon />} href="/invoices">Invoices</SidebarItem>
        </SidebarSection>

        <SidebarSection label="Settings">
          <SidebarItem icon={<SettingsIcon />} href="/settings">General</SidebarItem>
          <SidebarItem icon={<KeyIcon />} href="/settings/api-keys">API keys</SidebarItem>
        </SidebarSection>
      </nav>

      {/* User menu */}
      <button className="flex items-center gap-2 m-2 p-2 rounded-md hover:bg-neutral-100 dark:hover:bg-neutral-800/50 transition-colors">
        <Avatar size={24} src={user.avatar} />
        <div className="flex-1 text-left min-w-0">
          <div className="text-sm font-medium truncate">{user.name}</div>
          <div className="text-xs text-neutral-500 truncate">{user.email}</div>
        </div>
      </button>
    </aside>
  );
}

function SidebarSection({ label, children }: { label: string; children: React.ReactNode }) {
  return (
    <div className="mt-4 first:mt-2">
      <div className="px-2 py-1 text-[11px] font-medium uppercase tracking-wider text-neutral-500">
        {label}
      </div>
      <div className="space-y-0.5">{children}</div>
    </div>
  );
}

function SidebarItem({ icon, href, active, badge, children }: SidebarItemProps) {
  return (
    <a
      href={href}
      className={cn(
        'group flex items-center gap-2 px-2 h-8 rounded-md text-sm font-medium',
        'transition-colors duration-100',
        active
          ? 'bg-brand-50 dark:bg-brand-fg/10 text-brand-700 dark:text-brand-fg'
          : 'text-neutral-700 dark:text-neutral-300 hover:bg-neutral-100 dark:hover:bg-neutral-800/50 hover:text-neutral-900 dark:hover:text-neutral-50'
      )}
    >
      <span className={cn('shrink-0', active ? 'text-brand-600 dark:text-brand-fg' : 'text-neutral-500')}>
        {React.cloneElement(icon as React.ReactElement, { className: 'w-4 h-4', strokeWidth: 1.75 })}
      </span>
      <span className="flex-1 truncate">{children}</span>
      {badge && (
        <span className="text-xs text-neutral-500 tabular-nums">{badge}</span>
      )}
    </a>
  );
}
```

#### TOPBAR

```tsx
function Topbar() {
  return (
    <header className="h-12 shrink-0 flex items-center gap-2 px-4 border-b border-neutral-200 dark:border-neutral-800 bg-surface">
      <button aria-label="Toggle sidebar" className="lg:hidden p-1.5 rounded hover:bg-neutral-100">
        <MenuIcon className="w-4 h-4" />
      </button>

      <button
        onClick={openCommand}
        className="hidden md:inline-flex items-center gap-2 flex-1 max-w-md
                   h-8 px-3 rounded-md text-sm
                   bg-neutral-50 dark:bg-neutral-900 text-neutral-500
                   border border-neutral-200 dark:border-neutral-800
                   hover:border-neutral-300 transition-colors"
      >
        <SearchIcon className="w-4 h-4" />
        <span>Search or jump to…</span>
        <kbd className="ml-auto px-1.5 h-5 rounded text-[11px] font-mono
                        bg-surface border border-neutral-200 dark:border-neutral-700">⌘K</kbd>
      </button>

      <div className="ml-auto flex items-center gap-1">
        <IconButton aria-label="Notifications"><BellIcon /></IconButton>
        <IconButton aria-label="Help"><HelpCircleIcon /></IconButton>
        <Avatar size={28} src={user.avatar} />
      </div>
    </header>
  );
}
```

#### BREADCRUMB

```tsx
function Breadcrumb({ items }: { items: Array<{ label: string; href?: string }> }) {
  return (
    <nav aria-label="Breadcrumb" className="flex items-center text-xs text-neutral-500">
      {items.map((item, i) => (
        <React.Fragment key={i}>
          {i > 0 && <ChevronRightIcon className="w-3 h-3 mx-1 text-neutral-300" />}
          {item.href && i < items.length - 1 ? (
            <a href={item.href} className="hover:text-neutral-900 dark:hover:text-neutral-50 transition-colors">
              {item.label}
            </a>
          ) : (
            <span className={i === items.length - 1 ? 'text-neutral-900 dark:text-neutral-50 font-medium' : ''}>
              {item.label}
            </span>
          )}
        </React.Fragment>
      ))}
    </nav>
  );
}
```

#### TABS

```tsx
<div role="tablist" className="flex items-center gap-1 border-b border-neutral-200 dark:border-neutral-800">
  {tabs.map((tab) => (
    <button
      key={tab.id}
      role="tab"
      aria-selected={active === tab.id}
      onClick={() => setActive(tab.id)}
      className={cn(
        'relative px-3 h-9 text-sm font-medium',
        'focus-visible:outline-none focus-visible:shadow-focus rounded-t-md',
        'transition-colors duration-150',
        active === tab.id
          ? 'text-neutral-900 dark:text-neutral-50'
          : 'text-neutral-500 hover:text-neutral-700 dark:hover:text-neutral-300'
      )}
    >
      {tab.label}
      {tab.count !== undefined && (
        <span className="ml-1.5 text-xs text-neutral-400 tabular-nums">{tab.count}</span>
      )}
      {active === tab.id && (
        <span className="absolute -bottom-px left-0 right-0 h-0.5 bg-brand-600 rounded-t" />
      )}
    </button>
  ))}
</div>
```

#### DROPDOWN MENU

```tsx
// Using Radix UI primitives (recommended) or headlessui
<DropdownMenu>
  <DropdownMenuTrigger asChild>
    <IconButton aria-label="More"><MoreHorizontalIcon /></IconButton>
  </DropdownMenuTrigger>
  <DropdownMenuContent
    align="end"
    className="min-w-[180px] bg-elevated rounded-lg shadow-md
               border border-neutral-200 dark:border-neutral-800 p-1
               animate-popover-enter"
  >
    <DropdownMenuItem className="flex items-center gap-2 px-2 h-8 rounded text-sm
                                  cursor-pointer hover:bg-neutral-100 dark:hover:bg-neutral-800/50
                                  focus:bg-neutral-100 focus:outline-none">
      <EditIcon className="w-3.5 h-3.5 text-neutral-500" />
      Edit
    </DropdownMenuItem>
    <DropdownMenuItem className="flex items-center gap-2 px-2 h-8 rounded text-sm
                                  cursor-pointer hover:bg-neutral-100">
      <CopyIcon className="w-3.5 h-3.5 text-neutral-500" />
      Duplicate
      <kbd className="ml-auto text-[10px] text-neutral-400 font-mono">⌘D</kbd>
    </DropdownMenuItem>
    <DropdownMenuSeparator className="h-px bg-neutral-200 dark:bg-neutral-800 my-1" />
    <DropdownMenuItem className="flex items-center gap-2 px-2 h-8 rounded text-sm
                                  text-red-600 dark:text-red-400
                                  cursor-pointer hover:bg-red-50 dark:hover:bg-red-950/30">
      <Trash2Icon className="w-3.5 h-3.5" />
      Delete
    </DropdownMenuItem>
  </DropdownMenuContent>
</DropdownMenu>
```

### 17.7 Modal / Dialog

```tsx
// Using Radix Dialog or headlessui
<Dialog open={open} onOpenChange={setOpen}>
  <DialogOverlay
    className="fixed inset-0 bg-neutral-900/40 backdrop-blur-[2px]
               data-[state=open]:animate-fade-in"
  />
  <DialogContent
    className="fixed left-1/2 top-1/2 -translate-x-1/2 -translate-y-1/2
               w-full max-w-md bg-elevated rounded-xl shadow-xl
               border border-neutral-200 dark:border-neutral-800
               data-[state=open]:animate-dialog-enter"
  >
    <div className="flex items-start justify-between p-5 pb-3">
      <div>
        <DialogTitle className="text-base font-semibold">
          Delete invoice INV-1024?
        </DialogTitle>
        <DialogDescription className="mt-1 text-sm text-neutral-600 dark:text-neutral-400">
          This action cannot be undone. The invoice and its payment history will be permanently removed.
        </DialogDescription>
      </div>
      <DialogClose className="-mr-1 -mt-1 p-1.5 rounded hover:bg-neutral-100 dark:hover:bg-neutral-800">
        <XIcon className="w-4 h-4" />
      </DialogClose>
    </div>

    <div className="px-5 pb-3">
      <label className="block text-sm font-medium mb-1.5">
        Type <code className="font-mono text-xs bg-neutral-100 dark:bg-neutral-800 px-1 py-0.5 rounded">INV-1024</code> to confirm
      </label>
      <Input value={confirm} onChange={setConfirm} autoFocus />
    </div>

    <div className="flex items-center justify-end gap-2 p-4 border-t border-neutral-200 dark:border-neutral-800">
      <Button variant="secondary" size="sm" onClick={() => setOpen(false)}>Cancel</Button>
      <Button variant="destructive" size="sm" disabled={confirm !== 'INV-1024'}>Delete invoice</Button>
    </div>
  </DialogContent>
</Dialog>
```

#### SHEET (slide-over)

```tsx
<Sheet open={open} onOpenChange={setOpen}>
  <SheetOverlay className="fixed inset-0 bg-neutral-900/30 backdrop-blur-[2px]" />
  <SheetContent
    side="right"
    className="fixed right-0 top-0 bottom-0 w-full max-w-xl
               bg-elevated border-l border-neutral-200 dark:border-neutral-800
               shadow-xl flex flex-col
               data-[state=open]:animate-slide-in-right"
  >
    <div className="flex items-center justify-between p-5 border-b border-neutral-200 dark:border-neutral-800">
      <SheetTitle className="text-base font-semibold">New customer</SheetTitle>
      <SheetClose className="p-1.5 rounded hover:bg-neutral-100">
        <XIcon className="w-4 h-4" />
      </SheetClose>
    </div>

    <div className="flex-1 overflow-y-auto p-5 space-y-4">
      {/* form body */}
    </div>

    <div className="flex items-center justify-end gap-2 p-4 border-t border-neutral-200 dark:border-neutral-800">
      <Button variant="secondary" size="sm" onClick={() => setOpen(false)}>Cancel</Button>
      <Button variant="primary" size="sm">Create customer</Button>
    </div>
  </SheetContent>
</Sheet>
```

### 17.8 Toast

```tsx
function Toast({ variant, title, description, action, onDismiss }: ToastProps) {
  const tone = {
    success: { icon: CheckCircleIcon, color: 'text-green-600 dark:text-green-400' },
    error:   { icon: AlertCircleIcon, color: 'text-red-600 dark:text-red-400' },
    info:    { icon: InfoIcon,        color: 'text-blue-600 dark:text-blue-400' },
    loading: { icon: LoaderIcon,      color: 'text-neutral-500 animate-spin' },
  }[variant];

  return (
    <div
      role={variant === 'error' ? 'alert' : 'status'}
      className="flex items-start gap-3 w-[360px] p-3 pr-2
                 bg-elevated rounded-lg shadow-lg
                 border border-neutral-200 dark:border-neutral-800
                 animate-toast-enter"
    >
      <tone.icon className={cn('w-4 h-4 mt-0.5 shrink-0', tone.color)} strokeWidth={1.75} />
      <div className="flex-1 min-w-0">
        <p className="text-sm font-medium">{title}</p>
        {description && (
          <p className="text-xs text-neutral-600 dark:text-neutral-400 mt-0.5">
            {description}
          </p>
        )}
        {action && (
          <button
            onClick={action.onClick}
            className="mt-1.5 text-xs font-medium text-brand-600 dark:text-brand-fg hover:underline"
          >
            {action.label}
          </button>
        )}
      </div>
      <button
        onClick={onDismiss}
        aria-label="Dismiss"
        className="shrink-0 p-1 -m-1 rounded text-neutral-400 hover:text-neutral-700 hover:bg-neutral-100 dark:hover:bg-neutral-800"
      >
        <XIcon className="w-3.5 h-3.5" />
      </button>
    </div>
  );
}
```

Toaster container (fixed position):
```tsx
<div className="fixed bottom-4 right-4 z-50 flex flex-col-reverse gap-2 pointer-events-none">
  {toasts.map((t) => (
    <div key={t.id} className="pointer-events-auto">
      <Toast {...t} />
    </div>
  ))}
</div>
```

### 17.9 Empty State

```tsx
function EmptyState({
  icon: Icon,
  title,
  description,
  primaryAction,
  secondaryAction,
}: EmptyStateProps) {
  return (
    <div className="flex flex-col items-center justify-center py-16 px-6 text-center">
      <div className="mb-4 text-neutral-300 dark:text-neutral-600">
        <Icon size={48} strokeWidth={1.5} />
      </div>
      <h3 className="text-base font-semibold text-neutral-900 dark:text-neutral-50">
        {title}
      </h3>
      {description && (
        <p className="mt-1 text-sm text-neutral-600 dark:text-neutral-400 max-w-sm">
          {description}
        </p>
      )}
      {(primaryAction || secondaryAction) && (
        <div className="mt-6 flex items-center gap-2">
          {primaryAction && (
            <Button variant="primary" size="sm" onClick={primaryAction.onClick}>
              {primaryAction.label}
            </Button>
          )}
          {secondaryAction && (
            <Button variant="ghost" size="sm" onClick={secondaryAction.onClick}>
              {secondaryAction.label}
            </Button>
          )}
        </div>
      )}
    </div>
  );
}
```

### 17.10 Loading States

#### SKELETON

```css
.skeleton {
  display: block;
  background: linear-gradient(
    90deg,
    var(--neutral-100) 25%,
    var(--neutral-200) 50%,
    var(--neutral-100) 75%
  );
  background-size: 200% 100%;
  animation: shimmer 1.5s ease-in-out infinite;
  border-radius: 4px;
}
.dark .skeleton {
  background: linear-gradient(
    90deg,
    rgba(255, 255, 255, 0.04) 25%,
    rgba(255, 255, 255, 0.08) 50%,
    rgba(255, 255, 255, 0.04) 75%
  );
  background-size: 200% 100%;
}
@keyframes shimmer {
  from { background-position: 200% 0; }
  to   { background-position: -200% 0; }
}
```

Skeleton card:
```tsx
<div className="bg-surface border border-neutral-200 dark:border-neutral-800 rounded-lg p-5">
  <div className="h-4 w-1/3 skeleton mb-3" />
  <div className="h-3 w-2/3 skeleton mb-1.5" />
  <div className="h-3 w-1/2 skeleton" />
</div>
```

#### SPINNER

```tsx
function Spinner({ size = 16 }: { size?: number }) {
  return (
    <svg
      width={size}
      height={size}
      viewBox="0 0 16 16"
      fill="none"
      className="animate-spin"
      style={{ animationDuration: '750ms' }}
      aria-hidden="true"
    >
      <circle cx="8" cy="8" r="6" stroke="currentColor" strokeOpacity="0.25" strokeWidth="2" />
      <path d="M14 8a6 6 0 0 0-6-6" stroke="currentColor" strokeWidth="2" strokeLinecap="round" />
    </svg>
  );
}
```

#### PROGRESS BAR (determinate)

```tsx
function Progress({ value, max = 100, tone = 'brand' }: ProgressProps) {
  const pct = Math.min(100, Math.max(0, (value / max) * 100));
  const fill =
    tone === 'warning' ? 'bg-yellow-500' :
    tone === 'error'   ? 'bg-red-500' :
    'bg-brand-600';
  return (
    <div
      role="progressbar"
      aria-valuenow={value}
      aria-valuemin={0}
      aria-valuemax={max}
      className="h-1.5 rounded-full bg-neutral-100 dark:bg-neutral-800 overflow-hidden"
    >
      <div
        className={cn('h-full transition-[width] duration-500 ease-out', fill)}
        style={{ width: `${pct}%` }}
      />
    </div>
  );
}
```

### 17.11 Badges

```tsx
function Badge({ tone = 'neutral', dot, children }: BadgeProps) {
  const tones = {
    neutral: 'bg-neutral-100 text-neutral-700 dark:bg-neutral-800 dark:text-neutral-300',
    brand:   'bg-brand-50 text-brand-700 dark:bg-brand-fg/15 dark:text-brand-fg',
    success: 'bg-green-50 text-green-700 dark:bg-green-950/40 dark:text-green-400',
    warning: 'bg-yellow-50 text-yellow-700 dark:bg-yellow-950/40 dark:text-yellow-400',
    error:   'bg-red-50 text-red-700 dark:bg-red-950/40 dark:text-red-400',
    info:    'bg-blue-50 text-blue-700 dark:bg-blue-950/40 dark:text-blue-400',
  };
  const dotTones = {
    neutral: 'bg-neutral-400',
    brand:   'bg-brand-600',
    success: 'bg-green-500',
    warning: 'bg-yellow-500',
    error:   'bg-red-500',
    info:    'bg-blue-500',
  };
  return (
    <span className={cn(
      'inline-flex items-center gap-1 px-1.5 py-0.5 rounded text-xs font-medium',
      tones[tone]
    )}>
      {dot && <span className={cn('w-1.5 h-1.5 rounded-full', dotTones[tone])} />}
      {children}
    </span>
  );
}

// Usage
<Badge tone="success" dot>Active</Badge>
<Badge tone="warning" dot>Trial ending</Badge>
<Badge tone="error" dot>Failed</Badge>
```

### 17.12 Tooltip

```tsx
// Using Radix Tooltip — apply these styles to the content
<TooltipContent
  side="top"
  sideOffset={4}
  className="z-50 px-2 py-1 rounded text-xs font-medium
             bg-neutral-900 text-neutral-50 dark:bg-neutral-50 dark:text-neutral-900
             shadow-md
             data-[state=delayed-open]:animate-popover-enter"
>
  {label}
  {shortcut && (
    <span className="ml-2 text-neutral-400 dark:text-neutral-500 font-mono">{shortcut}</span>
  )}
</TooltipContent>
```

Delay: 300ms hover before showing. Tooltips fire on focus too.

### 17.13 Avatar

```tsx
function Avatar({ src, name, size = 32 }: AvatarProps) {
  const initials = name?.split(' ').map((s) => s[0]).slice(0, 2).join('').toUpperCase();
  return (
    <span
      className="inline-grid place-items-center rounded-full overflow-hidden
                 bg-neutral-200 dark:bg-neutral-800 text-neutral-700 dark:text-neutral-300
                 font-medium shrink-0"
      style={{ width: size, height: size, fontSize: Math.round(size * 0.4) }}
    >
      {src ? (
        <img src={src} alt="" className="w-full h-full object-cover" />
      ) : (
        <span>{initials || '?'}</span>
      )}
    </span>
  );
}

// Avatar group with overlap
<div className="flex -space-x-1.5">
  {users.slice(0, 3).map((u) => (
    <Avatar key={u.id} {...u} size={24} className="ring-2 ring-surface" />
  ))}
  {users.length > 3 && (
    <span className="grid place-items-center w-6 h-6 rounded-full
                     bg-neutral-100 dark:bg-neutral-800 ring-2 ring-surface
                     text-[10px] font-medium text-neutral-600">
      +{users.length - 3}
    </span>
  )}
</div>
```

### 17.14 KPI Strip

```tsx
<div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3">
  {kpis.map((kpi) => (
    <div
      key={kpi.label}
      className="bg-surface border border-neutral-200 dark:border-neutral-800 rounded-lg p-4"
    >
      <p className="text-xs font-medium text-neutral-500 uppercase tracking-wider">
        {kpi.label}
      </p>
      <div className="mt-2 flex items-baseline gap-2">
        <span className="text-2xl font-semibold tabular-nums tracking-tight">
          {kpi.value}
        </span>
        {kpi.delta && (
          <span className={cn(
            'text-xs font-medium',
            kpi.delta > 0 ? 'text-green-600 dark:text-green-400' : 'text-red-600 dark:text-red-400'
          )}>
            {kpi.delta > 0 ? '+' : ''}{kpi.delta}%
          </span>
        )}
      </div>
      {kpi.subtitle && (
        <p className="mt-0.5 text-xs text-neutral-500">{kpi.subtitle}</p>
      )}
    </div>
  ))}
</div>
```

### 17.15 Pagination

```tsx
function Pagination({ page, total, perPage, onChange }: PaginationProps) {
  const from = (page - 1) * perPage + 1;
  const to = Math.min(page * perPage, total);
  const lastPage = Math.ceil(total / perPage);
  return (
    <div className="flex items-center justify-between px-4 py-3 text-xs text-neutral-500">
      <span>
        Showing <span className="tabular-nums">{from}–{to}</span> of{' '}
        <span className="tabular-nums">{total.toLocaleString()}</span>
      </span>
      <div className="flex items-center gap-1">
        <Button variant="ghost" size="sm" disabled={page <= 1} onClick={() => onChange(page - 1)}>
          <ChevronLeftIcon className="w-3.5 h-3.5" /> Previous
        </Button>
        <Button variant="ghost" size="sm" disabled={page >= lastPage} onClick={() => onChange(page + 1)}>
          Next <ChevronRightIcon className="w-3.5 h-3.5" />
        </Button>
      </div>
    </div>
  );
}
```

### 17.16 Command Palette (using `cmdk`)

```tsx
import { Command } from 'cmdk';

function CommandPalette({ open, onOpenChange }: Props) {
  return (
    <Dialog open={open} onOpenChange={onOpenChange}>
      <DialogOverlay className="fixed inset-0 bg-neutral-900/40 backdrop-blur-[4px]" />
      <DialogContent
        className="fixed left-1/2 top-[20vh] -translate-x-1/2 w-full max-w-xl
                   bg-elevated rounded-xl shadow-xl
                   border border-neutral-200 dark:border-neutral-800
                   data-[state=open]:animate-dialog-enter overflow-hidden"
      >
        <Command className="flex flex-col">
          <div className="flex items-center gap-2 px-4 border-b border-neutral-200 dark:border-neutral-800">
            <SearchIcon className="w-4 h-4 text-neutral-400" />
            <Command.Input
              placeholder="Type a command or search…"
              className="flex-1 h-12 bg-transparent text-sm
                         placeholder:text-neutral-400 focus:outline-none"
            />
            <kbd className="text-[10px] text-neutral-400 px-1.5 py-0.5 rounded
                            bg-neutral-100 dark:bg-neutral-800 font-mono">esc</kbd>
          </div>

          <Command.List className="max-h-[400px] overflow-y-auto p-2">
            <Command.Empty className="py-8 text-center text-sm text-neutral-500">
              No results.
            </Command.Empty>

            <Command.Group heading="Actions" className="cmdk-group">
              <Command.Item className="cmdk-item">
                <PlusIcon className="w-4 h-4 text-neutral-500" />
                <span>Create customer</span>
                <kbd className="ml-auto text-[10px] text-neutral-400 font-mono">⌘ N C</kbd>
              </Command.Item>
              {/* … */}
            </Command.Group>

            <Command.Group heading="Navigation" className="cmdk-group">
              <Command.Item className="cmdk-item">
                <HomeIcon className="w-4 h-4 text-neutral-500" />
                <span>Go to dashboard</span>
                <kbd className="ml-auto text-[10px] text-neutral-400 font-mono">⌘ G D</kbd>
              </Command.Item>
              {/* … */}
            </Command.Group>
          </Command.List>

          <div className="flex items-center justify-between gap-2 px-3 py-2
                          border-t border-neutral-200 dark:border-neutral-800
                          text-[11px] text-neutral-500">
            <div className="flex items-center gap-3">
              <span className="flex items-center gap-1">
                <kbd className="font-mono">↑↓</kbd> navigate
              </span>
              <span className="flex items-center gap-1">
                <kbd className="font-mono">↵</kbd> select
              </span>
            </div>
          </div>
        </Command>
      </DialogContent>
    </Dialog>
  );
}
```

Required CSS for `cmdk` items:
```css
.cmdk-group [cmdk-group-heading] {
  padding: 8px;
  font-size: 11px;
  font-weight: 500;
  text-transform: uppercase;
  letter-spacing: 0.04em;
  color: var(--text-subtle);
}
.cmdk-item {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 0 8px;
  height: 36px;
  border-radius: 6px;
  font-size: 13px;
  cursor: pointer;
  color: var(--text-primary);
}
.cmdk-item[data-selected="true"] {
  background: var(--brand-bg-subtle);
  color: var(--brand-fg);
}
.cmdk-item[data-selected="true"] svg { color: currentColor; }
```

### 17.17 Sticky Save Bar (Vercel-style)

```tsx
{isDirty && (
  <div className="fixed bottom-4 left-1/2 -translate-x-1/2 z-40
                  animate-popover-enter">
    <div className="flex items-center gap-3 pl-4 pr-2 py-2
                    bg-neutral-900 dark:bg-neutral-50 text-neutral-50 dark:text-neutral-900
                    rounded-full shadow-xl">
      <span className="text-sm">You have unsaved changes</span>
      <button
        onClick={onReset}
        className="text-sm text-neutral-400 hover:text-neutral-50 dark:hover:text-neutral-900 transition-colors"
      >
        Reset
      </button>
      <Button variant="primary" size="sm" onClick={onSave}>Save changes</Button>
    </div>
  </div>
)}
```
