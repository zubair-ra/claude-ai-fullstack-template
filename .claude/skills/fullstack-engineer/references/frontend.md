# Frontend — Next.js App Router

## Directory Structure

```
app/
├── layout.tsx          # Root layout (wraps all pages)
├── page.tsx            # Home page (/)
├── loading.tsx         # Loading UI (Suspense fallback)
├── error.tsx           # Error boundary
├── not-found.tsx       # 404 page
├── globals.css
├── (auth)/             # Route group (no URL segment)
│   ├── login/page.tsx
│   └── register/page.tsx
├── (dashboard)/        # Route group
│   ├── layout.tsx      # Dashboard layout
│   ├── page.tsx
│   └── settings/page.tsx
├── products/
│   ├── page.tsx        # /products
│   ├── [id]/page.tsx   # /products/:id
│   └── new/page.tsx    # /products/new
└── api/                # Route Handlers (API routes)
    └── webhooks/route.ts
```

## Server Components vs Client Components

| Feature | Server Component (default) | Client Component (`"use client"`) |
|---------|---------------------------|-----------------------------------|
| Data fetching | `async/await` directly | useQuery, useEffect |
| State | None | useState, useReducer |
| Events | None | onClick, onChange |
| Browser APIs | None | window, localStorage |
| Prisma/DB | Direct access | Must go through API |
| Bundle size | Zero JS sent | Included in bundle |

**Rule:** Start everything as Server Component. Only add `"use client"` when you need interactivity.

## Server Component — Data Fetching

```tsx
// app/products/page.tsx (Server Component — no "use client")
import { prisma } from '@/utils/prisma';

export default async function ProductsPage() {
  const products = await prisma.product.findMany({
    orderBy: { createdAt: 'desc' },
    take: 20,
  });

  return (
    <main>
      <h1>Products</h1>
      {products.map((p) => (
        <div key={p.id}>
          <h2>{p.name}</h2>
          <p>${Number(p.price)}</p>
        </div>
      ))}
    </main>
  );
}
```

## Client Component — Interactivity

```tsx
'use client';
import { useState } from 'react';

export function SearchBar({ onSearch }: { onSearch: (q: string) => void }) {
  const [query, setQuery] = useState('');

  return (
    <input
      value={query}
      onChange={(e) => setQuery(e.target.value)}
      onKeyDown={(e) => e.key === 'Enter' && onSearch(query)}
      placeholder="Search..."
    />
  );
}
```

## Composition Pattern

```tsx
// Server Component imports Client Component
import { SearchBar } from './search-bar';  // Client
import { ProductList } from './product-list';  // Server

export default async function ProductsPage() {
  const products = await getProducts();
  return (
    <main>
      <SearchBar onSearch={handleSearch} />  {/* Client island */}
      <ProductList products={products} />     {/* Server rendered */}
    </main>
  );
}
```

## Server Actions

```tsx
// app/products/new/page.tsx
import { prisma } from '@/utils/prisma';
import { redirect } from 'next/navigation';
import { revalidatePath } from 'next/cache';

export default function NewProductPage() {
  async function createProduct(formData: FormData) {
    'use server';
    await prisma.product.create({
      data: {
        name: formData.get('name') as string,
        price: Number(formData.get('price')),
      },
    });
    revalidatePath('/products');
    redirect('/products');
  }

  return (
    <form action={createProduct}>
      <input name="name" required />
      <input name="price" type="number" required />
      <button type="submit">Create</button>
    </form>
  );
}
```

## Streaming with Suspense

```tsx
// app/dashboard/page.tsx
import { Suspense } from 'react';

export default function DashboardPage() {
  return (
    <main>
      <h1>Dashboard</h1>
      <Suspense fallback={<p>Loading stats...</p>}>
        <Stats />
      </Suspense>
      <Suspense fallback={<p>Loading recent orders...</p>}>
        <RecentOrders />
      </Suspense>
    </main>
  );
}

async function Stats() {
  const stats = await getStats();  // Can be slow — streams in when ready
  return <div>{stats.totalOrders} orders</div>;
}
```

## Metadata for SEO

```tsx
import type { Metadata } from 'next';

export const metadata: Metadata = {
  title: 'Products | MyApp',
  description: 'Browse our product catalog',
};

// Dynamic metadata
export async function generateMetadata({ params }: { params: { id: string } }): Promise<Metadata> {
  const product = await getProduct(params.id);
  return { title: product.name, description: product.description };
}
```

## Middleware (Auth Redirects)

```typescript
// middleware.ts (root of project)
import { NextResponse } from 'next/server';
import type { NextRequest } from 'next/server';

export function middleware(request: NextRequest) {
  const token = request.cookies.get('session-token');
  if (!token && request.nextUrl.pathname.startsWith('/dashboard')) {
    return NextResponse.redirect(new URL('/login', request.url));
  }
  return NextResponse.next();
}

export const config = { matcher: ['/dashboard/:path*', '/settings/:path*'] };
```
