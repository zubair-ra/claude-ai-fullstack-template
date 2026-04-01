# Data Layer — Prisma, Redux Toolkit, RTK Query

## Prisma Client Singleton

```typescript
// utils/prisma.ts
import { PrismaClient } from '@prisma/client';
const globalForPrisma = globalThis as unknown as { prisma: PrismaClient };
export const prisma = globalForPrisma.prisma || new PrismaClient();
if (process.env.NODE_ENV !== 'production') globalForPrisma.prisma = prisma;
```

## Redux Toolkit Store Setup

```typescript
// store/store.ts
import { configureStore } from '@reduxjs/toolkit';
import { apiSlice } from './api/apiSlice';
import uiReducer from './slices/uiSlice';

export const store = configureStore({
  reducer: {
    [apiSlice.reducerPath]: apiSlice.reducer,
    ui: uiReducer,
  },
  middleware: (getDefaultMiddleware) =>
    getDefaultMiddleware().concat(apiSlice.middleware),
});

export type RootState = ReturnType<typeof store.getState>;
export type AppDispatch = typeof store.dispatch;
```

### Typed Hooks

```typescript
// store/hooks.ts
import { useDispatch, useSelector } from 'react-redux';
import type { RootState, AppDispatch } from './store';

export const useAppDispatch = useDispatch.withTypes<AppDispatch>();
export const useAppSelector = useSelector.withTypes<RootState>();
```

### Store Provider

```tsx
// providers/store-provider.tsx
'use client';
import { Provider } from 'react-redux';
import { store } from '@/store/store';

export function StoreProvider({ children }: { children: React.ReactNode }) {
  return <Provider store={store}>{children}</Provider>;
}
```

```tsx
// app/layout.tsx
import { StoreProvider } from '@/providers/store-provider';

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html>
      <body>
        <StoreProvider>{children}</StoreProvider>
      </body>
    </html>
  );
}
```

## RTK Query — API Slice

```typescript
// store/api/apiSlice.ts
import { createApi, fetchBaseQuery } from '@reduxjs/toolkit/query/react';

export const apiSlice = createApi({
  reducerPath: 'api',
  baseQuery: fetchBaseQuery({
    baseUrl: process.env.NEXT_PUBLIC_API_URL || 'http://localhost:3001/api/v1',
    prepareHeaders: (headers) => {
      const token = localStorage.getItem('token');
      if (token) headers.set('Authorization', `Bearer ${token}`);
      return headers;
    },
  }),
  tagTypes: ['Product', 'User', 'Order'],
  endpoints: () => ({}),  // Extended in feature slices
});
```

## RTK Query — Feature Endpoints

```typescript
// store/api/productsApi.ts
import { apiSlice } from './apiSlice';

interface Product {
  id: string;
  name: string;
  price: number;
  createdAt: string;
}

interface CreateProductInput {
  name: string;
  price: number;
}

export const productsApi = apiSlice.injectEndpoints({
  endpoints: (builder) => ({
    getProducts: builder.query<{ data: Product[] }, void>({
      query: () => '/products',
      providesTags: (result) =>
        result
          ? [...result.data.map(({ id }) => ({ type: 'Product' as const, id })), 'Product']
          : ['Product'],
    }),

    getProduct: builder.query<{ data: Product }, string>({
      query: (id) => `/products/${id}`,
      providesTags: (_result, _err, id) => [{ type: 'Product', id }],
    }),

    createProduct: builder.mutation<{ data: Product }, CreateProductInput>({
      query: (body) => ({ url: '/products', method: 'POST', body }),
      invalidatesTags: ['Product'],
    }),

    updateProduct: builder.mutation<{ data: Product }, { id: string; data: Partial<CreateProductInput> }>({
      query: ({ id, data }) => ({ url: `/products/${id}`, method: 'PATCH', body: data }),
      invalidatesTags: (_result, _err, { id }) => [{ type: 'Product', id }],
    }),

    deleteProduct: builder.mutation<void, string>({
      query: (id) => ({ url: `/products/${id}`, method: 'DELETE' }),
      invalidatesTags: (_result, _err, id) => [{ type: 'Product', id }],
    }),
  }),
});

export const {
  useGetProductsQuery,
  useGetProductQuery,
  useCreateProductMutation,
  useUpdateProductMutation,
  useDeleteProductMutation,
} = productsApi;
```

## Using RTK Query in Components

```tsx
'use client';
import { useGetProductsQuery, useCreateProductMutation } from '@/store/api/productsApi';

export function ProductList() {
  const { data, isLoading, error } = useGetProductsQuery();
  const [createProduct, { isLoading: isCreating }] = useCreateProductMutation();

  if (isLoading) return <p>Loading...</p>;
  if (error) return <p>Error loading products</p>;

  return (
    <div>
      <button
        onClick={() => createProduct({ name: 'New Product', price: 9.99 })}
        disabled={isCreating}
      >
        Add Product
      </button>
      <ul>
        {data?.data.map((product) => (
          <li key={product.id}>{product.name} — ${product.price}</li>
        ))}
      </ul>
    </div>
  );
}
```

## RTK Query — Optimistic Updates

```typescript
updateProduct: builder.mutation<{ data: Product }, { id: string; data: Partial<CreateProductInput> }>({
  query: ({ id, data }) => ({ url: `/products/${id}`, method: 'PATCH', body: data }),
  async onQueryStarted({ id, data }, { dispatch, queryFulfilled }) {
    // Optimistically update the cache
    const patchResult = dispatch(
      productsApi.util.updateQueryData('getProduct', id, (draft) => {
        Object.assign(draft.data, data);
      })
    );
    try {
      await queryFulfilled;
    } catch {
      patchResult.undo();  // Revert on failure
    }
  },
  invalidatesTags: (_result, _err, { id }) => [{ type: 'Product', id }],
}),
```

## Redux Toolkit — Feature Slice (UI State)

```typescript
// store/slices/uiSlice.ts
import { createSlice, PayloadAction } from '@reduxjs/toolkit';

interface UIState {
  sidebarOpen: boolean;
  theme: 'light' | 'dark';
}

const initialState: UIState = {
  sidebarOpen: true,
  theme: 'light',
};

const uiSlice = createSlice({
  name: 'ui',
  initialState,
  reducers: {
    toggleSidebar(state) {
      state.sidebarOpen = !state.sidebarOpen;
    },
    setTheme(state, action: PayloadAction<'light' | 'dark'>) {
      state.theme = action.payload;
    },
  },
});

export const { toggleSidebar, setTheme } = uiSlice.actions;
export default uiSlice.reducer;
```

### Using Slices in Components

```tsx
'use client';
import { useAppSelector, useAppDispatch } from '@/store/hooks';
import { toggleSidebar, setTheme } from '@/store/slices/uiSlice';

export function ThemeToggle() {
  const theme = useAppSelector((state) => state.ui.theme);
  const dispatch = useAppDispatch();

  return (
    <button onClick={() => dispatch(setTheme(theme === 'light' ? 'dark' : 'light'))}>
      Current: {theme}
    </button>
  );
}
```

## Server State vs Client State

| Data Type | Solution | Example |
|-----------|----------|---------|
| Server data (products, users) | RTK Query | `useGetProductsQuery()` |
| UI state (sidebar, theme) | Redux Toolkit slice | `useAppSelector(s => s.ui.theme)` |
| Form state | react-hook-form | `useForm()` |
| Auth session | Auth.js / Context | `useSession()` |
| URL state | Next.js router | `useSearchParams()` |

**Critical rule:** Use RTK Query for all server data. It handles caching, deduplication, polling, and invalidation automatically. Use slices only for client-only UI state.

## react-hook-form + Zod

```tsx
'use client';
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';
import { useCreateProductMutation } from '@/store/api/productsApi';

const schema = z.object({
  name: z.string().min(1, 'Name required'),
  email: z.string().email('Invalid email'),
  price: z.coerce.number().positive('Must be positive'),
});

type FormData = z.infer<typeof schema>;

export function ProductForm() {
  const { register, handleSubmit, formState: { errors }, reset } = useForm<FormData>({
    resolver: zodResolver(schema),
  });
  const [createProduct, { isLoading }] = useCreateProductMutation();

  const onSubmit = async (data: FormData) => {
    await createProduct(data).unwrap();
    reset();
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register('name')} />
      {errors.name && <p>{errors.name.message}</p>}
      <input {...register('email')} />
      {errors.email && <p>{errors.email.message}</p>}
      <input {...register('price')} type="number" />
      {errors.price && <p>{errors.price.message}</p>}
      <button type="submit" disabled={isLoading}>Submit</button>
    </form>
  );
}
```

## RTK Query — Polling & Prefetching

```typescript
// Auto-polling every 30 seconds
const { data } = useGetProductsQuery(undefined, { pollingInterval: 30000 });

// Prefetch on hover
const dispatch = useAppDispatch();
const prefetchProduct = productsApi.usePrefetch('getProduct');

<li onMouseEnter={() => prefetchProduct(product.id)}>
  {product.name}
</li>
```
