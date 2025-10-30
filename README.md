# 200-Redux-Toolkit-Interview-Preparation-Questions-With-Answers
### Prepare your Redux Toolkit Interview questions From Basic To Advance


## 🧠 1. What is Redux? Why do we use it in React applications?

### 🔹 Explanation:

Redux is a **state management library** for JavaScript apps.
It helps you **manage and share the application state** (data) across multiple components in a predictable way.

In React, each component has its own local state using `useState`, but when many components need to **share or modify the same data**, managing that becomes complex.

Redux provides:

* A **single source of truth** (global store)
* **Predictable state updates** (via reducers)
* **Easier debugging and maintenance**

### 🔹 Example:

Imagine you have an e-commerce app with:

* A product list component
* A cart component
* A checkout component

All of them need access to the **cart data**.
Instead of passing props deeply, you store the cart data in **Redux**, and all components can read or update it easily.

```js
// store.js
import { configureStore } from '@reduxjs/toolkit';
import cartReducer from './cartSlice';

export const store = configureStore({
  reducer: { cart: cartReducer },
});
```



## 🧠 2. What are the core principles of Redux?

### 🔹 Explanation:

Redux is based on **three core principles**:

1. **Single Source of Truth:**
   The entire state of your app is stored in one central object (store).

2. **State is Read-Only:**
   You can’t modify the state directly; instead, you dispatch an **action** that describes what happened.

3. **Changes are Made with Pure Functions:**
   Reducers are pure functions that take the current state and an action, and return a new state.

### 🔹 Example:

```js
// Example of a pure reducer
function counterReducer(state = { value: 0 }, action) {
  if (action.type === 'INCREMENT') {
    return { value: state.value + 1 }; // returns new state
  }
  return state;
}
```



## 🧠 3. What problems does Redux solve?

### 🔹 Problems in React:

* **Prop drilling:** Passing data through multiple levels of components.
* **State synchronization:** Keeping related data in sync across components.
* **Debugging:** Hard to track how state changes over time.

### 🔹 Redux solves:

✅ Centralized global store
✅ Predictable state updates
✅ Easy debugging (Redux DevTools)
✅ Easier testing and maintenance



## 🧠 4. What is Redux Toolkit (RTK)?

### 🔹 Explanation:

Redux Toolkit (RTK) is the **official, recommended way** to write Redux logic.
It’s a **wrapper around Redux** that removes boilerplate and simplifies common tasks.

### 🔹 Benefits:

* Less code, fewer bugs
* Built-in tools for actions and reducers
* Includes `Immer` for immutable updates automatically
* Includes `Thunk` middleware for async logic


## 🧠 5. How is Redux Toolkit different from traditional Redux?

| Traditional Redux                                                  | Redux Toolkit                                 |
| ------------------------------------------------------------------ | --------------------------------------------- |
| More boilerplate code (actions, action types, reducers separately) | Less boilerplate (all inside `createSlice()`) |
| Manual immutability                                                | Automatic immutability (using Immer)          |
| Manual store setup                                                 | Simplified with `configureStore()`            |
| Middleware setup manually                                          | Automatically includes `redux-thunk`          |


## 🧠 6. Why was Redux Toolkit introduced?

Because **traditional Redux** was **too verbose and repetitive**.
Developers had to:

* Create constants for action types
* Write separate action creators
* Write large switch statements for reducers

RTK solves this by **bundling everything together** using `createSlice()` and **making Redux beginner-friendly**.


## 🧠 7. What is a slice in Redux Toolkit?

### 🔹 Explanation:

A **slice** is a part of the Redux store that manages one piece of state (e.g., cart, user, posts).

Each slice contains:

* **name** (identifier)
* **initial state**
* **reducers** (functions that modify the state)
* **automatically generated actions**

### 🔹 Example:

```js
// cartSlice.js
import { createSlice } from '@reduxjs/toolkit';

const cartSlice = createSlice({
  name: 'cart',
  initialState: [],
  reducers: {
    addItem: (state, action) => {
      state.push(action.payload); // Immer handles immutability
    },
    removeItem: (state, action) => {
      return state.filter(item => item.id !== action.payload);
    },
  },
});

export const { addItem, removeItem } = cartSlice.actions;
export default cartSlice.reducer;
```


## 🧠 8. What is a store in Redux?

### 🔹 Explanation:

The **store** is a central place that holds the entire state of your app.

It:

* Keeps track of state
* Allows access via `getState()`
* Allows updating via `dispatch(action)`
* Registers listeners via `subscribe()`



## 🧠 9. How do you configure a store in Redux Toolkit?

```js
import { configureStore } from '@reduxjs/toolkit';
import cartReducer from './cartSlice';

export const store = configureStore({
  reducer: {
    cart: cartReducer,
  },
});
```

Then, wrap your app in a `<Provider>` component:

```js
import { Provider } from 'react-redux';
import { store } from './store';

<Provider store={store}>
  <App />
</Provider>
```


## 🧠 10. What is the purpose of the configureStore() method?

`configureStore()` simplifies store creation by:

* Automatically adding middleware like `redux-thunk`
* Enabling Redux DevTools
* Allowing easy reducer combination

It’s the modern replacement for `createStore()`.



## 🧠 11. What is the difference between createStore and configureStore?

| Feature     | createStore           | configureStore                 |
| ----------- | --------------------- | ------------------------------ |
| Boilerplate | Requires manual setup | Simplifies setup               |
| Middleware  | Manual                | Auto-includes thunk            |
| DevTools    | Manual                | Auto-enabled                   |
| Recommended | ❌ No                  | ✅ Yes (Officially recommended) |



## 🧠 12. What is an action and a reducer in Redux Toolkit?

* **Action:** An object that describes *what happened*.
  Example: `{ type: 'cart/addItem', payload: { id: 1 } }`
* **Reducer:** A function that takes current state and action, and returns new state.



## 🧠 13. How do you create an action in RTK?

Actions are **automatically generated** by `createSlice()`.

```js
export const { addItem, removeItem } = cartSlice.actions;
```

Then, you can dispatch:

```js
dispatch(addItem({ id: 1, name: 'Apple' }));
```



## 🧠 14. What is the purpose of createSlice()?

`createSlice()` bundles:

* The **state**
* The **reducers**
* The **action creators**

All in one place — reducing code duplication.



## 🧠 15. How does createSlice() simplify reducer logic?

Without RTK:

```js
function reducer(state, action) {
  switch (action.type) {
    case 'ADD_ITEM':
      return [...state, action.payload];
  }
}
```

With RTK:

```js
addItem: (state, action) => { state.push(action.payload); }
```

No need for switch statements or immutability handling — Immer does it automatically.

 

## 🧠 16. What are reducers in Redux Toolkit?

Reducers are **functions** inside a slice that describe **how state changes** based on an action.

Example:

```js
reducers: {
  increment: (state) => { state.value += 1; },
  decrement: (state) => { state.value -= 1; },
}
```



## 🧠 17. How do you combine multiple slices in Redux Toolkit?

You can combine multiple slices (e.g., `user`, `cart`, `products`) by passing them to `configureStore`:

```js
import { configureStore } from '@reduxjs/toolkit';
import userReducer from './userSlice';
import cartReducer from './cartSlice';

export const store = configureStore({
  reducer: {
    user: userReducer,
    cart: cartReducer,
  },
});
```


## 🧠 18. How do you access state from Redux Toolkit in a React component?

Use the **`useSelector` hook**.

```js
import { useSelector } from 'react-redux';

const cartItems = useSelector(state => state.cart);
```

This selects and subscribes to part of the state from the Redux store.



## 🧠 19. What are the useSelector and useDispatch hooks used for?

| Hook            | Purpose               | Example                                         |
| --------------- | --------------------- | ----------------------------------------------- |
| `useSelector()` | Read state from store | `const cart = useSelector(state => state.cart)` |
| `useDispatch()` | Send actions to store | `dispatch(addItem({ id: 1 }))`                  |



## 🧠 20. What is the Provider component used for in Redux?

The `Provider` component from `react-redux` makes the Redux store available to all React components in your app.

```js
import { Provider } from 'react-redux';
import { store } from './store';

<Provider store={store}>
  <App />
</Provider>
```

Without `Provider`, your components won’t be able to access Redux state.



## 🧩 21. How does Redux Toolkit handle immutability internally?

### 🔹 Explanation:

In Redux, **state must be immutable** — you can’t directly modify it, you must create a copy and then update it.

Traditionally, you had to do this manually:

```js
return { ...state, value: state.value + 1 };
```

Redux Toolkit (RTK) uses **Immer.js internally**, which allows you to **write mutable-looking code** that’s actually immutable behind the scenes.

### 🔹 Example:

```js
const counterSlice = createSlice({
  name: 'counter',
  initialState: { value: 0 },
  reducers: {
    increment: (state) => {
      state.value++; // looks mutable, but Immer makes it immutable
    },
  },
});
```

Here, Immer tracks changes to `state` and produces a new immutable copy automatically.



## 🧩 22. What is Immer.js, and how does it relate to RTK?

### 🔹 Explanation:

**Immer.js** is a library that helps you **write immutable state updates using mutable syntax**.

Redux Toolkit uses Immer **under the hood** in `createSlice()` and `createReducer()`.
When you “mutate” state (like `state.value++`), Immer records the change and returns a **new, updated state object**.

### 🔹 Example:

```js
import produce from 'immer';

const nextState = produce({ value: 0 }, draft => {
  draft.value++;
});

console.log(nextState); // { value: 1 }
```

RTK automatically applies this logic — you don’t have to import Immer manually.



## 🧩 23. How do you write asynchronous logic in Redux Toolkit?

Use the **`createAsyncThunk`** method — it helps you handle **API calls or async operations** cleanly, without manually writing thunks.



## 🧩 24. What is createAsyncThunk used for?

### 🔹 Explanation:

`createAsyncThunk` simplifies writing async actions (like fetching data from an API).
It automatically generates three action types:

* `pending` – when the request starts
* `fulfilled` – when the request succeeds
* `rejected` – when the request fails

### 🔹 Example:

```js
import { createAsyncThunk, createSlice } from '@reduxjs/toolkit';

// 1️⃣ Define the async thunk
export const fetchUsers = createAsyncThunk('users/fetch', async () => {
  const response = await fetch('https://jsonplaceholder.typicode.com/users');
  return response.json();
});
```



## 🧩 25. How do you handle pending, fulfilled, and rejected states in createAsyncThunk?

You use **`extraReducers`** inside your slice.

### 🔹 Example:

```js
const usersSlice = createSlice({
  name: 'users',
  initialState: { data: [], loading: false, error: null },
  reducers: {},
  extraReducers: (builder) => {
    builder
      .addCase(fetchUsers.pending, (state) => {
        state.loading = true;
        state.error = null;
      })
      .addCase(fetchUsers.fulfilled, (state, action) => {
        state.loading = false;
        state.data = action.payload;
      })
      .addCase(fetchUsers.rejected, (state, action) => {
        state.loading = false;
        state.error = action.error.message;
      });
  },
});
```



## 🧩 26. What is the structure of a thunk in Redux Toolkit?

A thunk is a **function that returns another function** which can perform asynchronous logic and dispatch actions manually.

### 🔹 Example (manually written thunk):

```js
const fetchDataThunk = () => async (dispatch) => {
  dispatch(fetchStart());
  try {
    const res = await fetch('/api/data');
    const data = await res.json();
    dispatch(fetchSuccess(data));
  } catch (err) {
    dispatch(fetchError(err));
  }
};
```

`createAsyncThunk` automates this entire process.



## 🧩 27. How do you dispatch multiple actions in Redux Toolkit?

You can dispatch multiple actions in sequence using `useDispatch`.

### 🔹 Example:

```js
dispatch(clearCart());
dispatch(showToast('Cart cleared!'));
```

Or inside a thunk:

```js
export const checkout = () => (dispatch, getState) => {
  dispatch(startCheckout());
  const total = getState().cart.total;
  dispatch(processPayment(total));
  dispatch(clearCart());
};
```



## 🧩 28. What are extraReducers, and when would you use them?

### 🔹 Explanation:

`extraReducers` handle **actions that are not defined in the slice’s own reducers** — mainly used for async thunks or actions from other slices.

### 🔹 Example:

```js
extraReducers: (builder) => {
  builder.addCase(fetchUsers.fulfilled, (state, action) => {
    state.users = action.payload;
  });
}
```



## 🧩 29. What’s the difference between reducers and extraReducers?

| Feature  | reducers                             | extraReducers                                          |
| -------- | ------------------------------------ | ------------------------------------------------------ |
| Handles  | Actions defined **within** the slice | Actions defined **outside** (e.g., `createAsyncThunk`) |
| Use case | Synchronous state changes            | Asynchronous logic or cross-slice actions              |
| Example  | `increment`                          | `fetchUsers.fulfilled`                                 |



## 🧩 30. How do you handle errors in createAsyncThunk?

You can catch errors in the `rejected` case.

### 🔹 Example:

```js
builder.addCase(fetchUsers.rejected, (state, action) => {
  state.error = action.error.message || 'Something went wrong';
});
```

You can also use **`rejectWithValue()`** for custom error messages:

```js
export const fetchData = createAsyncThunk(
  'data/fetch',
  async (_, { rejectWithValue }) => {
    try {
      const res = await fetch('/api/data');
      if (!res.ok) throw new Error('Failed to fetch');
      return await res.json();
    } catch (error) {
      return rejectWithValue(error.message);
    }
  }
);
```


## 🧩 31. How can you cancel a running thunk?

`createAsyncThunk` provides a **`signal`** parameter for cancellation.

### 🔹 Example:

```js
export const fetchPosts = createAsyncThunk('posts/fetch', async (_, { signal }) => {
  const controller = new AbortController();
  signal.addEventListener('abort', () => controller.abort());
  const res = await fetch('/api/posts', { signal: controller.signal });
  return res.json();
});
```

You can cancel by:

```js
const promise = dispatch(fetchPosts());
promise.abort();
```



## 🧩 32. How do you handle loading and success states in Redux Toolkit?

You typically maintain flags like `loading` and `success` in your slice.

```js
initialState: { data: [], loading: false, success: false }

builder
  .addCase(fetchData.pending, (state) => {
    state.loading = true;
    state.success = false;
  })
  .addCase(fetchData.fulfilled, (state, action) => {
    state.loading = false;
    state.success = true;
    state.data = action.payload;
  });
```


## 🧩 33. What is the role of middleware in Redux Toolkit?

Middleware in Redux intercepts actions before they reach reducers.
They are used for:

* Async logic (e.g., Thunks)
* Logging
* Error handling
* Analytics


## 🧩 34. What are some default middlewares added by configureStore()?

`configureStore()` automatically adds:

1. **redux-thunk** – for async logic
2. **serializableStateInvariantMiddleware** – warns if state isn’t serializable
3. **immutableStateInvariantMiddleware** – detects accidental state mutations


## 🧩 35. How do you disable Redux Toolkit’s serializable check warning?

You can disable it in `configureStore`:

```js
const store = configureStore({
  reducer: rootReducer,
  middleware: (getDefaultMiddleware) =>
    getDefaultMiddleware({
      serializableCheck: false,
    }),
});
```


## 🧩 36. How do you persist state in Redux Toolkit?

Use **redux-persist** to store state in `localStorage` or `sessionStorage`.

### 🔹 Example:

```js
import storage from 'redux-persist/lib/storage';
import { persistReducer, persistStore } from 'redux-persist';

const persistConfig = {
  key: 'root',
  storage,
};

const persistedReducer = persistReducer(persistConfig, rootReducer);
const store = configureStore({ reducer: persistedReducer });
export const persistor = persistStore(store);
```



## 🧩 37. How do you reset the Redux store to its initial state?

You can reset by returning the **initial state** in a reducer:

```js
reset: () => initialState
```

Or by listening to a global `LOGOUT` action in the root reducer:

```js
if (action.type === 'LOGOUT') {
  return appReducer(undefined, action);
}
```



## 🧩 38. What is the difference between local component state and Redux global state?

| Aspect      | Local State (`useState`)   | Redux Global State       |
| ----------- | -------------------------- | ------------------------ |
| Scope       | Component only             | Shared across app        |
| Persistence | Lost on unmount            | Persistent               |
| Best for    | UI states (modals, inputs) | Global data (user, cart) |



## 🧩 39. When should you not use Redux Toolkit?

Avoid RTK when:

* The app is **small** with minimal shared state.
* State is **local** and **not reused**.
* Using **React Query** or **Zustand** already handles async data effectively.



## 🧩 40. What are selectors, and how do they improve performance?

Selectors are **functions that read specific parts of the Redux state**.
They help avoid redundant re-renders by **memoizing** computed data.

```js
export const selectCartTotal = (state) =>
  state.cart.reduce((total, item) => total + item.price, 0);
```



## 🧩 41. How do you use createSelector from Reselect in RTK?

`createSelector` memoizes the result — it only recomputes if inputs change.

### 🔹 Example:

```js
import { createSelector } from '@reduxjs/toolkit';

const selectItems = (state) => state.cart;
export const selectTotalPrice = createSelector(
  [selectItems],
  (items) => items.reduce((sum, item) => sum + item.price, 0)
);
```

This boosts performance for large state trees.



## 🧩 42. How do you debug Redux Toolkit applications?

Use:

1. **Redux DevTools Extension** – inspect actions, state changes.
2. **Logger middleware** – log actions and state.
3. **console.log** in reducers (for small debugging only).



## 🧩 43. What is Redux DevTools, and how does RTK support it by default?

**Redux DevTools** lets you:

* Inspect dispatched actions
* Time-travel between states
* See state diffs

RTK’s `configureStore()` automatically enables DevTools, no setup required.



## 🧩 44. Can you explain the flow of data in Redux Toolkit from dispatch to UI update?

### 🔹 Flow Diagram:

```
Component → dispatch(action) 
→ Middleware (thunks, logger)
→ Reducer updates state
→ Store notifies React-Redux
→ useSelector re-renders component
```

### 🔹 Example:

```js
dispatch(fetchUsers());
```

→ triggers `pending`, then `fulfilled`,
→ updates store,
→ component re-renders with new user data.



## 🧩 45. How do you test slices and reducers in Redux Toolkit?

You can test reducers like pure functions:

```js
import reducer, { increment } from './counterSlice';

test('should handle increment', () => {
  const initialState = { value: 0 };
  const newState = reducer(initialState, increment());
  expect(newState.value).toBe(1);
});
```

You can also mock API calls when testing thunks with Jest.



## 🔵 46. How does Redux Toolkit simplify state management compared to Context API?

### 🔹 Context API:

* Best for **small global states** (like theme, user).
* Causes **re-renders** of all components using that context when the value changes.
* Lacks **middleware**, **DevTools**, and **performance optimizations**.

### 🔹 Redux Toolkit:

* Centralized store with **predictable state updates**.
* Uses **memoized selectors** to prevent unnecessary re-renders.
* Built-in tools for **async logic**, **DevTools**, **middleware**, and **performance tuning**.

### 🔹 Example:

If you manage user authentication:

* Context API: Entire app re-renders when user changes.
* RTK: Only components using `useSelector(state => state.user)` re-render.



## 🔵 47. Explain the concept of “mutating state” inside reducers and why it works in RTK.

RTK uses **Immer.js**, which allows you to “mutate” the draft state directly inside reducers.
Immer records changes and produces a **new immutable state** automatically.

### Example:

```js
reducers: {
  addTodo: (state, action) => {
    state.todos.push(action.payload); // Looks mutable, but Immer tracks changes
  },
}
```

✅ No mutation actually happens — Immer creates a new copy internally.



## 🔵 48. What are the performance benefits of using Redux Toolkit?

1. **Reduced boilerplate** → fewer re-renders, smaller codebase.
2. **Memoized selectors** with `createSelector`.
3. **Immer optimization** → efficient structural sharing.
4. **RTK Query caching** → avoids redundant API calls.
5. **Middleware batching** → avoids unnecessary dispatch overhead.



## 🔵 49. How would you optimize Redux Toolkit for large applications?

### Techniques:

* **Code split slices** (lazy load reducers)
* Use **RTK Query** for API caching
* Use **`createSelector`** for derived data
* Keep **state normalized** using `createEntityAdapter`
* Avoid large nested states
* Use **feature-based folder structure**

```
src/
 ├── features/
 │    ├── user/
 │    │   ├── userSlice.js
 │    │   ├── userAPI.js
 │    ├── cart/
 │    │   ├── cartSlice.js
 │    │   ├── cartAPI.js
```



## 🔵 50. Explain how createEntityAdapter works and when to use it.

### 🔹 Explanation:

`createEntityAdapter` helps manage **normalized state** for lists of items (e.g., posts, users, products).
It stores data as an object with `ids` and `entities` — improving lookup speed and updates.

### 🔹 Example:

```js
import { createSlice, createEntityAdapter } from '@reduxjs/toolkit';

const usersAdapter = createEntityAdapter();

const userSlice = createSlice({
  name: 'users',
  initialState: usersAdapter.getInitialState(),
  reducers: {
    addUser: usersAdapter.addOne,
    updateUser: usersAdapter.updateOne,
    removeUser: usersAdapter.removeOne,
  },
});
```

Resulting state:

```js
{
  ids: ['1', '2'],
  entities: {
    '1': { id: 1, name: 'Alice' },
    '2': { id: 2, name: 'Bob' }
  }
}
```



## 🔵 51. What is createListenerMiddleware, and what are its use cases?

### 🔹 Explanation:

`createListenerMiddleware` listens for **specific actions** and reacts with **side effects** — similar to event listeners.

### 🔹 Example:

```js
import { createListenerMiddleware } from '@reduxjs/toolkit';
import { addToCart } from './cartSlice';

const listenerMiddleware = createListenerMiddleware();

listenerMiddleware.startListening({
  actionCreator: addToCart,
  effect: (action, listenerApi) => {
    console.log('Product added:', action.payload);
    localStorage.setItem('cart', JSON.stringify(listenerApi.getState().cart));
  },
});
```

✅ Use cases:

* Logging
* Analytics
* Auto-saving data
* Triggering follow-up actions



## 🔵 52. How would you handle API polling or WebSocket data using Redux Toolkit?

### 🔹 Polling Example:

```js
const startPolling = () => (dispatch) => {
  const interval = setInterval(() => dispatch(fetchData()), 5000);
  return () => clearInterval(interval);
};
```

### 🔹 WebSocket Example:

You can dispatch actions inside a socket listener:

```js
socket.on('message', (data) => {
  dispatch(newMessageReceived(data));
});
```

RTK Query also supports **automatic polling**:

```js
useGetUsersQuery(undefined, { pollingInterval: 5000 });
```



## 🔵 53. How do you handle authentication and token refresh with Redux Toolkit?

### Approach:

1. Store tokens in Redux or secure storage.
2. Use `createAsyncThunk` for login.
3. Use RTK Query’s `baseQuery` to intercept API requests and refresh tokens automatically.

### Example:

```js
const baseQuery = fetchBaseQuery({
  baseUrl: '/api',
  prepareHeaders: (headers, { getState }) => {
    const token = getState().auth.token;
    if (token) headers.set('authorization', `Bearer ${token}`);
    return headers;
  },
});
```


## 🔵 54. How can you structure your Redux Toolkit store for modularity?

Follow a **feature-based modular structure**:

```
src/
 ├── app/
 │    ├── store.js
 ├── features/
 │    ├── auth/
 │    │   ├── authSlice.js
 │    ├── cart/
 │    │   ├── cartSlice.js
 │    ├── products/
 │        ├── productsSlice.js
```

Each slice manages its **own state and actions**, combined in the main store.


## 🔵 55. How do you split Redux logic into feature-based slices?

Each feature (auth, user, product, cart) has:

* Its own slice file
* Optional async thunks
* Optional selectors

Then you combine:

```js
const store = configureStore({
  reducer: {
    auth: authReducer,
    cart: cartReducer,
    products: productsReducer,
  },
});
```



## 🔵 56. What are the trade-offs of using Redux Toolkit Query (RTK Query)?

| Pros                            | Cons                               |
| ------------------------------- | ---------------------------------- |
| Automatic caching               | Learning curve                     |
| Built-in loading/error handling | Less flexibility for complex logic |
| Fewer API requests              | Not ideal for non-API state        |
| Auto refetching                 | Tied closely to Redux              |



## 🔵 57. What is RTK Query, and how is it different from createAsyncThunk?

| Feature      | RTK Query             | createAsyncThunk    |
| ------------ | --------------------- | ------------------- |
| Purpose      | API fetching, caching | General async logic |
| Caching      | ✅ Built-in            | ❌ Manual            |
| Auto-refetch | ✅ Yes                 | ❌ No                |
| Boilerplate  | Very low              | Moderate            |
| Use case     | APIs only             | Any async task      |

### Example:

```js
const api = createApi({
  baseQuery: fetchBaseQuery({ baseUrl: '/api' }),
  endpoints: (builder) => ({
    getUsers: builder.query({
      query: () => '/users',
    }),
  }),
});
```



## 🔵 58. How does RTK Query handle caching automatically?

RTK Query stores each API response in a cache.
If the same query is called again with identical parameters, it **returns cached data** instead of refetching.

You can control cache lifetime:

```js
useGetUsersQuery(undefined, { refetchOnMountOrArgChange: true });
```



## 🔵 59. What are tags in RTK Query, and how are they used for cache invalidation?

Tags help **invalidate** (refresh) cached data automatically after a mutation.

### Example:

```js
endpoints: (builder) => ({
  getPosts: builder.query({
    query: () => '/posts',
    providesTags: ['Posts'],
  }),
  addPost: builder.mutation({
    query: (newPost) => ({ url: '/posts', method: 'POST', body: newPost }),
    invalidatesTags: ['Posts'],
  }),
});
```

When `addPost` runs, RTK Query auto-refetches `getPosts`.


## 🔵 60. How can RTK Query reduce network requests?

* **Caches results** → avoids duplicate API calls.
* **Shares results** across components.
* **Batch refetches** using tags.
* **Smart polling** → refetch only when visible or necessary.



## 🔵 61. How do you integrate Redux Toolkit with TypeScript?

You type everything: store, dispatch, state, and thunks.

```ts
export const store = configureStore({ reducer: rootReducer });
export type RootState = ReturnType<typeof store.getState>;
export type AppDispatch = typeof store.dispatch;
```

Usage:

```ts
const dispatch = useDispatch<AppDispatch>();
const state = useSelector((state: RootState) => state.user);
```


## 🔵 62. How do you type a Redux slice in TypeScript?

```ts
interface CounterState {
  value: number;
}

const initialState: CounterState = { value: 0 };

const counterSlice = createSlice({
  name: 'counter',
  initialState,
  reducers: {
    increment: (state) => { state.value += 1; },
  },
});
```



## 🔵 63. How do you handle non-serializable values (like Dates or Functions) in Redux Toolkit?

RTK enforces serializable data for predictability.
To handle non-serializable values (e.g., Date objects):

```js
const store = configureStore({
  reducer,
  middleware: (getDefaultMiddleware) =>
    getDefaultMiddleware({
      serializableCheck: {
        ignoredPaths: ['user.sessionTime'],
        ignoredActions: ['nonSerializableAction'],
      },
    }),
});
```

Or convert values to strings before storing.



## 🔵 64. How do you persist Redux state in localStorage or sessionStorage?

```js
store.subscribe(() => {
  localStorage.setItem('reduxState', JSON.stringify(store.getState()));
});

const persistedState = JSON.parse(localStorage.getItem('reduxState') || '{}');
const store = configureStore({ reducer, preloadedState: persistedState });
```

Or use **redux-persist**.



## 🔵 65. How would you implement dark/light mode using Redux Toolkit?

### Example:

```js
const themeSlice = createSlice({
  name: 'theme',
  initialState: { mode: 'light' },
  reducers: {
    toggleTheme: (state) => {
      state.mode = state.mode === 'light' ? 'dark' : 'light';
    },
  },
});

export const { toggleTheme } = themeSlice.actions;
```

Then use:

```js
const mode = useSelector(state => state.theme.mode);
document.body.className = mode;
```



## 🔵 66. How do you manage nested state structures in Redux Toolkit?

Use **Immer’s support for deep updates**:

```js
updateProfile: (state, action) => {
  state.user.profile.address.city = action.payload;
}
```

Or better — **normalize the data** using `createEntityAdapter` for large nested states.



## 🔵 67. What is the difference between RTK Query and React Query?

| Feature           | RTK Query                | React Query        |
| ----------------- | ------------------------ | ------------------ |
| Library           | Built into Redux Toolkit | Independent        |
| State management  | Uses Redux store         | Uses React Context |
| Cache control     | Tags, invalidation       | Query keys         |
| Integration       | For Redux apps           | For any React app  |
| Global state sync | ✅                        | ⚠️ Manual          |



## 🔵 68. Can you use multiple middlewares in Redux Toolkit? How?

Yes! You can add custom middleware easily.

```js
const store = configureStore({
  reducer,
  middleware: (getDefaultMiddleware) =>
    getDefaultMiddleware().concat(loggerMiddleware, apiMiddleware),
});
```



## 🔵 69. How does RTK support lazy loading of slices?

You can **inject reducers dynamically** when a component loads.

### Example:

```js
store.injectReducer('comments', commentsReducer);
```

This helps with **code splitting** in large applications — loading only what’s needed.



## 🔵 70. How would you migrate an existing Redux project to Redux Toolkit?

### Steps:

1. Replace `createStore()` with `configureStore()`.
2. Convert reducers to `createSlice()`.
3. Replace manual thunks with `createAsyncThunk()`.
4. Simplify middleware setup.
5. Optionally integrate RTK Query for API calls.

✅ Gradual migration works — you don’t need to rewrite the entire app at once.


## 🔴 Scenario-Based Redux Toolkit Questions (Highly Detailed + Examples)



### **71. You have a `userSlice` and `postsSlice`. How do you fetch posts after a user logs in using Redux Toolkit?**

✅ **Explanation:**
You can use a **listener middleware** or a **chained `createAsyncThunk`** to trigger fetching posts automatically after the user logs in.



**Example:**

```js
// userSlice.js
export const loginUser = createAsyncThunk("user/loginUser", async (credentials) => {
  const response = await fetch("/api/login", {
    method: "POST",
    body: JSON.stringify(credentials),
  });
  return await response.json();
});

// postsSlice.js
export const fetchPosts = createAsyncThunk("posts/fetchPosts", async (userId) => {
  const response = await fetch(`/api/posts?userId=${userId}`);
  return await response.json();
});
```

**Option 1 — Trigger inside a listener middleware:**

```js
// listenerMiddleware.js
import { createListenerMiddleware } from "@reduxjs/toolkit";
import { loginUser } from "./userSlice";
import { fetchPosts } from "./postsSlice";

const listenerMiddleware = createListenerMiddleware();

listenerMiddleware.startListening({
  actionCreator: loginUser.fulfilled,
  effect: async (action, listenerApi) => {
    const userId = action.payload.id;
    listenerApi.dispatch(fetchPosts(userId));
  },
});
```

This ensures posts are fetched **after** a successful login.


### **72. How would you show a loading spinner while fetching data using `createAsyncThunk`?**

✅ **Explanation:**
Use the `pending`, `fulfilled`, and `rejected` states of the thunk in your slice to update a `loading` flag.


**Example:**

```js
const postsSlice = createSlice({
  name: "posts",
  initialState: { items: [], loading: false, error: null },
  extraReducers: (builder) => {
    builder
      .addCase(fetchPosts.pending, (state) => {
        state.loading = true;
      })
      .addCase(fetchPosts.fulfilled, (state, action) => {
        state.loading = false;
        state.items = action.payload;
      })
      .addCase(fetchPosts.rejected, (state, action) => {
        state.loading = false;
        state.error = action.error.message;
      });
  },
});
```

**In Component:**

```jsx
const { items, loading } = useSelector((state) => state.posts);

return loading ? <Spinner /> : <PostsList posts={items} />;
```



### **73. Suppose your API fails — how do you show an error message from Redux state?**

✅ **Explanation:**
You store the error from `action.error.message` inside the `rejected` case of your thunk.

 

**Example:**

```js
builder.addCase(fetchPosts.rejected, (state, action) => {
  state.loading = false;
  state.error = action.error.message || "Failed to fetch posts";
});
```

**Component:**

```jsx
const { error } = useSelector((state) => state.posts);
{error && <p className="text-red-500">{error}</p>}
```

 

### **74. You have multiple components that depend on the same data — how do you avoid refetching?**

✅ **Explanation:**
Use **RTK Query** for built-in caching, or store the data in Redux once and reuse it using selectors.

 

**Example with RTK Query:**

```js
const postsApi = createApi({
  reducerPath: "postsApi",
  baseQuery: fetchBaseQuery({ baseUrl: "/api" }),
  endpoints: (builder) => ({
    getPosts: builder.query({
      query: () => "/posts",
    }),
  }),
});

export const { useGetPostsQuery } = postsApi;
```

**Component:**

```jsx
const { data, isLoading } = useGetPostsQuery();
```

👉 RTK Query automatically caches and reuses data between components.

 

### **75. You need to update only one post in a list — how would you handle that?**

✅ **Explanation:**
Find the post by ID and update it immutably (RTK allows “mutating” syntax via Immer).

 

**Example:**

```js
builder.addCase(updatePost.fulfilled, (state, action) => {
  const updatedPost = action.payload;
  const index = state.items.findIndex((p) => p.id === updatedPost.id);
  if (index !== -1) {
    state.items[index] = updatedPost;
  }
});
```

 

### **76. You want to log every dispatched action for debugging — how would you do this?**

✅ **Explanation:**
You can add a custom **middleware** in Redux Toolkit.

 

**Example:**

```js
const loggerMiddleware = (store) => (next) => (action) => {
  console.log("Dispatching:", action.type);
  return next(action);
};

const store = configureStore({
  reducer: rootReducer,
  middleware: (getDefault) => getDefault().concat(loggerMiddleware),
});
```

 

### **77. You want to persist only the user’s theme preference — how do you achieve that?**

✅ **Explanation:**
Use Redux Persist and whitelist only the `theme` slice.

 

**Example:**

```js
import storage from 'redux-persist/lib/storage';
import { persistReducer } from 'redux-persist';

const persistConfig = {
  key: 'root',
  storage,
  whitelist: ['theme'],
};

const persistedReducer = persistReducer(persistConfig, rootReducer);
```

 

### **78. How do you structure your Redux state for a shopping cart system?**

✅ **Explanation:**
Create separate slices:

* `productsSlice` → for product list.
* `cartSlice` → for cart items and total price.

 

**Example:**

```js
// cartSlice.js
const cartSlice = createSlice({
  name: "cart",
  initialState: { items: [], total: 0 },
  reducers: {
    addToCart: (state, action) => {
      const item = action.payload;
      const existing = state.items.find((i) => i.id === item.id);
      if (existing) existing.quantity += 1;
      else state.items.push({ ...item, quantity: 1 });
      state.total += item.price;
    },
    removeFromCart: (state, action) => {
      const itemId = action.payload;
      const item = state.items.find((i) => i.id === itemId);
      if (item) {
        state.total -= item.price * item.quantity;
        state.items = state.items.filter((i) => i.id !== itemId);
      }
    },
  },
});
```

 

### **79. You want to show a toast notification after a successful API call — how would you do that?**

✅ **Explanation:**
Dispatch a UI action or call a toast inside the `fulfilled` case.

 

**Example:**

```js
builder.addCase(fetchPosts.fulfilled, (state, action) => {
  state.items = action.payload;
  toast.success("Posts loaded successfully!");
});
```

 

### **80. How do you reset only a specific slice state while keeping others intact?**

✅ **Explanation:**
Define a `reset` reducer inside that slice.

 

**Example:**

```js
const userSlice = createSlice({
  name: "user",
  initialState,
  reducers: {
    resetUser: () => initialState,
  },
});
```

Then:

```js
dispatch(resetUser());
```



### **81. How do you share state between unrelated slices?**

✅ **Explanation:**
Use **listener middleware** or **selectors**.

 

**Example:**

If `cartSlice` needs `user.id` from `userSlice`:

```js
const userId = useSelector((state) => state.user.id);
```

Or:

```js
listenerMiddleware.startListening({
  actionCreator: userLoggedIn,
  effect: (action, listenerApi) => {
    const userId = action.payload.id;
    listenerApi.dispatch(fetchUserCart(userId));
  },
});
```

 

### **82. What would you do if a component doesn’t re-render after the Redux state changes?**

✅ **Checklist:**

* Ensure you’re using `useSelector`.
* Make sure state updates immutably.
* Verify the component is wrapped with `<Provider>`.



### **83. You have an API that returns paginated data — how would you handle infinite scrolling?**

✅ **Explanation:**
Store `page` in the slice and append new data on each fetch.



**Example:**

```js
builder.addCase(fetchPosts.fulfilled, (state, action) => {
  state.items = [...state.items, ...action.payload];
  state.page += 1;
});
```



### **84. How do you deal with API rate-limiting issues?**

✅ **Explanation:**
Use `createListenerMiddleware` to throttle or debounce API calls.



**Example:**

```js
listenerMiddleware.startListening({
  actionCreator: searchUsers,
  effect: debounce(async (action, listenerApi) => {
    listenerApi.dispatch(fetchUsers(action.payload));
  }, 500),
});
```



### **85. You need to fetch data from multiple APIs and combine results.**

✅ **Explanation:**
Use multiple thunks and merge their results in the store.



**Example:**

```js
export const fetchCombinedData = createAsyncThunk(
  "data/fetchCombined",
  async () => {
    const [users, posts] = await Promise.all([
      fetch("/api/users").then(r => r.json()),
      fetch("/api/posts").then(r => r.json()),
    ]);
    return { users, posts };
  }
);
```



### **86. How would you trigger one thunk from another thunk?**

✅ **Explanation:**
Use `dispatch()` inside another thunk.



**Example:**

```js
export const loginAndFetchPosts = createAsyncThunk(
  "auth/loginAndFetch",
  async (credentials, { dispatch }) => {
    const user = await dispatch(loginUser(credentials)).unwrap();
    await dispatch(fetchPosts(user.id));
  }
);
```



### **87. How do you test asynchronous thunks in Redux Toolkit?**

✅ **Explanation:**
Mock API calls and use Jest to verify state transitions.



**Example:**

```js
test("fetchPosts should return posts", async () => {
  const dispatch = jest.fn();
  const thunk = fetchPosts();
  await thunk(dispatch, () => {}, undefined);
  expect(dispatch).toHaveBeenCalledWith(expect.objectContaining({ type: "posts/fetchPosts/pending" }));
});
```


### **88. How would you implement optimistic UI updates?**

✅ **Explanation:**
Update state immediately, then revert on failure.



**Example:**

```js
builder.addCase(updatePost.pending, (state, action) => {
  const temp = action.meta.arg;
  const index = state.items.findIndex(p => p.id === temp.id);
  if (index !== -1) state.items[index] = temp; // optimistic update
});
builder.addCase(updatePost.rejected, (state, action) => {
  state.error = "Failed to update post";
});
```



### **89. Your Redux store has grown large — how would you refactor it?**

✅ **Explanation:**

* Split into **feature-based slices**
* Use **RTK Query** for API data
* Introduce **selectors**
* Lazy load slices dynamically
* Use **combineReducers**





## 🧠 **Bonus – Concept Reinforcement & Trick Questions (with Detailed Explanations & Examples)**



### **90. Why can you “mutate” state directly in Redux Toolkit reducers?**

✅ **Explanation:**
Normally, in Redux, **you must not mutate the state** directly — you need to return a new copy of it.
But in **Redux Toolkit**, you *can* write code like:

```js
state.value += 1;
```

…and it still works correctly.

That’s because Redux Toolkit uses **Immer.js** internally.

**Immer.js** creates a “draft” copy of your state.
When you “mutate” the draft, Immer tracks those changes and produces a **new immutable state** under the hood.



**Example:**

```js
const counterSlice = createSlice({
  name: "counter",
  initialState: { value: 0 },
  reducers: {
    increment: (state) => {
      // Looks like mutation, but Immer makes it immutable
      state.value += 1;
    },
  },
});
```

Under the hood, Immer translates this into:

```js
return { ...state, value: state.value + 1 };
```

✅ **Key Point:**
You’re not *actually* mutating the state — Immer handles immutability automatically.



### **91. Can you use Redux Toolkit without React?**

✅ **Explanation:**
Yes. Redux Toolkit is **UI-agnostic**, meaning it doesn’t depend on React at all.

You can use RTK with:

* **React** (most common)
* **Vue**
* **Angular**
* **Node.js**
* Or even plain JavaScript

Redux Toolkit is just a **state management library**.
React is only used for binding Redux to UI through `react-redux`’s `<Provider>`, `useDispatch`, and `useSelector`.



**Example in plain Node.js:**

```js
import { configureStore, createSlice } from "@reduxjs/toolkit";

const counterSlice = createSlice({
  name: "counter",
  initialState: { value: 0 },
  reducers: {
    increment: (state) => { state.value += 1; },
  },
});

const store = configureStore({ reducer: counterSlice.reducer });

store.subscribe(() => console.log(store.getState()));
store.dispatch(counterSlice.actions.increment());
```

✅ Output:

```
{ value: 1 }
```

No React involved!



### **92. What is the default middleware set provided by Redux Toolkit?**

✅ **Explanation:**
When you create a store with `configureStore()`, Redux Toolkit automatically includes some **useful middlewares** for you.

**Default middlewares are:**

1. **redux-thunk** → for async logic (like `createAsyncThunk`)
2. **serializableCheck** → warns if you store non-serializable values in the state
3. **immutableCheck** → warns if you mutate state directly
4. **logger (optional)** → only if you add it manually



**Example:**

```js
const store = configureStore({
  reducer: rootReducer,
});
```

Internally adds:

```js
middleware: (getDefaultMiddleware) => getDefaultMiddleware()
```

You can also customize:

```js
const store = configureStore({
  reducer: rootReducer,
  middleware: (getDefault) =>
    getDefault({ serializableCheck: false, immutableCheck: false }),
});
```



### **93. What’s the difference between thunk and middleware?**

✅ **Explanation:**

* **Middleware:** A function that runs **between dispatching an action and reaching the reducer**.
  It can intercept, modify, or stop actions.
* **Thunk:** A **special type of middleware function** used to handle asynchronous logic.

Redux Thunk **is itself a middleware** that allows you to dispatch functions instead of plain objects.



**Example:**

```js
// Thunk: async function that dispatches multiple actions
export const fetchUser = () => async (dispatch) => {
  dispatch(startLoading());
  const data = await fetch("/api/user").then((r) => r.json());
  dispatch(setUser(data));
};
```

Without the thunk middleware, Redux wouldn’t know how to handle a “function” as an action.


### **94. How do you delay an action using middleware in Redux Toolkit?**

✅ **Explanation:**
You can create a **custom middleware** that uses `setTimeout` before dispatching.


**Example:**

```js
const delayActionMiddleware = (store) => (next) => (action) => {
  if (action.type === "DELAY_ACTION") {
    setTimeout(() => {
      store.dispatch({ type: "ACTUAL_ACTION" });
    }, 2000);
  } else {
    next(action);
  }
};
```

Then add it:

```js
const store = configureStore({
  reducer: rootReducer,
  middleware: (getDefault) => getDefault().concat(delayActionMiddleware),
});
```

✅ This is useful for animations, delayed UI feedback, or API rate-limiting.



### **95. What is the “slice reducer” pattern?**

✅ **Explanation:**
A “slice reducer” means dividing the global Redux store into **smaller, manageable slices**, each responsible for one domain (feature).

Each slice:

* Has its own **name**
* Has **initialState**
* Defines **reducers**
* Exports **actions** and **reducer**



**Example:**

```js
// userSlice.js
const userSlice = createSlice({
  name: "user",
  initialState: { info: null },
  reducers: {
    setUser: (state, action) => { state.info = action.payload; },
  },
});
```

Then combine:

```js
const store = configureStore({
  reducer: {
    user: userSlice.reducer,
    posts: postsSlice.reducer,
  },
});
```

✅ This pattern promotes modularity and scalability.



### **96. Can you dispatch multiple thunks in parallel?**

✅ **Explanation:**
Yes — thunks are **just async functions**, so you can run them concurrently using `Promise.all()`.



**Example:**

```js
export const fetchData = () => async (dispatch) => {
  await Promise.all([
    dispatch(fetchUsers()),
    dispatch(fetchPosts()),
    dispatch(fetchComments())
  ]);
};
```

✅ This runs all three API calls in parallel — faster and more efficient.



### **97. How do you prevent unnecessary re-renders in components using Redux Toolkit?**

✅ **Explanation:**
Components re-render whenever `useSelector()` detects a change in the selected part of the state.

To prevent extra re-renders:

1. Select **only what you need**
2. Use **memoized selectors** with Reselect (`createSelector`)
3. Wrap components with `React.memo`



**Example:**

```js
const selectUserName = (state) => state.user.name;
const userName = useSelector(selectUserName);
```

If you use:

```js
const user = useSelector((state) => state.user);
```

➡️ Your component re-renders even if only `user.email` changes.

✅ Best Practice: Select narrow and memoized slices of state.



### **98. Can you explain the Redux Toolkit data flow in your own words?**

✅ **Explanation:**
Here’s the **step-by-step data flow**:

1. **UI Dispatches an Action:**

   ```js
   dispatch(fetchPosts());
   ```

2. **Middleware Layer:**
   Redux Toolkit middlewares (like thunk) intercept it.
   If it’s a thunk, async logic runs and may dispatch more actions.

3. **Reducer Execution:**
   The appropriate slice reducer receives the action and updates the store.

4. **Store Updates:**
   Redux updates the global state tree immutably.

5. **UI Re-renders:**
   Components subscribed via `useSelector()` re-render with the new state.

---

**Visual Flow:**

```
UI → dispatch(action)
     ↓
Middleware (e.g., thunk)
     ↓
Reducer updates state
     ↓
Store notifies subscribers
     ↓
React component re-renders
```



### **100. What are the benefits of using Redux Toolkit with React over Context API for large-scale apps?**

✅ **Explanation:**
Both Redux Toolkit and Context API provide state management — but they serve **different scales** of application.

| Feature                 | Redux Toolkit                              | Context API                           |
| ----------------------- | ------------------------------------------ | ------------------------------------- |
| **Scalability**         | Handles complex, large-scale apps          | Suitable for small apps               |
| **Performance**         | Uses selectors, avoids unnecessary renders | Triggers re-renders for all consumers |
| **Middleware Support**  | Built-in (Thunk, Logger, etc.)             | None                                  |
| **DevTools**            | Advanced Redux DevTools                    | Limited debugging                     |
| **Async Handling**      | Built-in with `createAsyncThunk`           | Manual handling required              |
| **Code Structure**      | Slices for modular design                  | Manually managed context providers    |
| **Caching & API Layer** | `RTK Query` for caching, fetching          | Needs manual setup                    |



**Example Use Case:**

* Use **Context API** for small settings (e.g., dark/light theme).
* Use **Redux Toolkit** for **app-wide, complex data flow** like authentication, shopping cart, or chat data.

✅ **In short:**
RTK = optimized, scalable, testable, and structured.
Context = simple but less efficient for large-scale state management.





## 🟠 101. What is RTK Query, and how does it enhance Redux Toolkit?

**RTK Query** is a powerful **data fetching and caching tool** built into Redux Toolkit.
It simplifies handling **API requests**, **loading states**, **caching**, **re-fetching**, and **normalization** — all with minimal boilerplate.

### ✳️ Without RTK Query

You would need to:

* Write `createAsyncThunk` for each API call
* Handle `loading`, `error`, and `success` states manually
* Store fetched data in slices
* Manage cache or refetch logic yourself

That’s a lot of code! 😩

### ✳️ With RTK Query

All of that is automatic:

* Automatically fetches and caches data
* Reuses cached data across components
* Handles refetching and invalidation
* Supports mutations (POST, PUT, DELETE)

✅ **Example**

```js
import { createApi, fetchBaseQuery } from '@reduxjs/toolkit/query/react';

export const userApi = createApi({
  reducerPath: 'userApi',
  baseQuery: fetchBaseQuery({ baseUrl: '/api' }),
  endpoints: (builder) => ({
    getUsers: builder.query({
      query: () => '/users',
    }),
  }),
});

export const { useGetUsersQuery } = userApi;
```

Then in your component:

```js
const { data, isLoading, error } = useGetUsersQuery();
```



## 🟠 102. How does RTK Query differ from createAsyncThunk?

| Feature          | createAsyncThunk        | RTK Query                                 |
| ---------------- | ----------------------- | ----------------------------------------- |
| Handles          | Asynchronous logic only | Full data fetching, caching, revalidation |
| State Management | Manual                  | Automatic                                 |
| Boilerplate      | More                    | Less                                      |
| Caching          | No                      | Built-in                                  |
| Refetching       | Manual                  | Automatic                                 |

🧩 **Example**

```js
// createAsyncThunk: must manage slice + actions
const fetchUsers = createAsyncThunk('users/fetch', async () => {
  const res = await fetch('/api/users');
  return res.json();
});

// RTK Query: simpler
const userApi = createApi({ ... });
```



## 🟠 103. What problem does RTK Query solve that Redux Toolkit alone doesn’t?

👉 **Data fetching complexity**.
In Redux Toolkit, you still need to:

* Write boilerplate for async thunks
* Store data manually
* Handle caching manually
* Write reducers for loading/error

RTK Query **automates** all of this — it’s **data fetching + caching made declarative**.



## 🟠 104. How do you create an API service using RTK Query?

You use the `createApi()` function.

### ✅ Example

```js
import { createApi, fetchBaseQuery } from '@reduxjs/toolkit/query/react';

export const postApi = createApi({
  reducerPath: 'postApi',
  baseQuery: fetchBaseQuery({ baseUrl: 'https://jsonplaceholder.typicode.com' }),
  endpoints: (builder) => ({
    getPosts: builder.query({
      query: () => '/posts',
    }),
  }),
});

export const { useGetPostsQuery } = postApi;
```

Then add `postApi.reducer` and `postApi.middleware` to your store.

 

## 🟠 105. What does `createApi()` do in RTK Query?

`createApi()`:

* Defines all **endpoints** (queries and mutations)
* Creates **hooks** (like `useGetPostsQuery`)
* Automatically generates reducers, actions, and middleware

It’s your API “slice”.

 

## 🟠 106. What is the purpose of `fetchBaseQuery()`?

`fetchBaseQuery()` is a lightweight wrapper around the `fetch()` API.

It defines how requests are made — like a **base query function**.

✅ **Example**

```js
baseQuery: fetchBaseQuery({ baseUrl: 'https://api.github.com' })
```

You can also add headers or tokens:

```js
fetchBaseQuery({
  baseUrl: '/api',
  prepareHeaders: (headers, { getState }) => {
    const token = getState().auth.token;
    if (token) headers.set('authorization', `Bearer ${token}`);
    return headers;
  },
});
```



## 🟠 107. How does RTK Query automatically manage caching?

RTK Query stores fetched data in the Redux store under the **reducerPath**.
When the same query is requested again, it:

* Checks if data is cached
* Returns cached data instantly
* Skips a new network call (unless invalidated)

⏱️ Example: Fetching `/users` twice will use cache the second time.



## 🟠 108. What is the `reducerPath` property used for in RTK Query?

`reducerPath` specifies **where** the RTK Query state will live inside Redux.

Example:

```js
reducerPath: 'userApi'
```

Your store will contain:

```js
state.userApi
```

This helps RTK Query know where to store cache, loading states, etc.


## 🟠 109. How does RTK Query reduce boilerplate code compared to traditional data fetching?

Traditional Redux:

* Actions
* Thunks
* Reducers
* Loading/error management

RTK Query:

* Define an endpoint → automatically generates everything:

  * Hooks (`useGetPostsQuery`)
  * Actions
  * Caching
  * Refetching

🚀 You write less code but get more functionality.


## 🟠 110. What are endpoints in RTK Query?

Endpoints are **API operations** (fetch, create, update, delete) defined inside `createApi()`.

```js
endpoints: (builder) => ({
  getUsers: builder.query({ query: () => '/users' }),
  addUser: builder.mutation({ query: (body) => ({ url: '/users', method: 'POST', body }) }),
})
```



## 🟠 111. How do you define query and mutation endpoints?

* **Query** → GET requests (fetch data)
* **Mutation** → POST/PUT/DELETE requests (modify data)

✅ **Example**

```js
endpoints: (builder) => ({
  getTodos: builder.query({ query: () => '/todos' }),
  addTodo: builder.mutation({
    query: (todo) => ({
      url: '/todos',
      method: 'POST',
      body: todo,
    }),
  }),
})
```



## 🟠 112. How do you call a query from a React component?

RTK Query auto-generates hooks.

Example:

```js
const { data, error, isLoading } = useGetTodosQuery();
```

For mutations:

```js
const [addTodo, { isLoading }] = useAddTodoMutation();
```



## 🟠 113. What is the difference between `useQuery` and `useMutation` hooks?

| Hook          | Purpose                  | Example                |
| ------------- | ------------------------ | ---------------------- |
| `useQuery`    | Fetch (GET)              | `useGetUsersQuery()`   |
| `useMutation` | Modify (POST/PUT/DELETE) | `useAddUserMutation()` |

---

## 🟠 14. How do you trigger a manual refetch in RTK Query?

Each query hook returns a `refetch` function.

```js
const { data, refetch } = useGetPostsQuery();
<button onClick={() => refetch()}>Refetch</button>
```



## 🟠 115. What are tags in RTK Query?

Tags are **labels** used for cache invalidation and refetching.

They let RTK Query know **which data to refresh** after mutations.

Example:

```js
getPosts: builder.query({
  query: () => '/posts',
  providesTags: ['Post']
}),
addPost: builder.mutation({
  query: (post) => ({ url: '/posts', method: 'POST', body: post }),
  invalidatesTags: ['Post']
})
```



## 🟠 116. How do tags help with cache invalidation?

When a mutation invalidates a tag, RTK Query automatically **refetches** any query that “provides” that tag.

Example:

* `addPost` invalidates `'Post'`
* `getPosts` provides `'Post'`
  → RTK Query refetches `getPosts` automatically. 🔄



## 🟠 117. Explain the difference between `providesTags` and `invalidatesTags`.

| Property          | Used in  | Purpose                                       |
| ----------------- | -------- | --------------------------------------------- |
| `providesTags`    | Query    | Declares what data is provided                |
| `invalidatesTags` | Mutation | Declares what data becomes stale after update |



## 🟠 118. How does RTK Query automatically refetch data when invalidated?

When a mutation invalidates a tag, RTK Query checks all cached queries that provide that tag and re-runs them automatically.

Example:

* `updateUser` invalidates `['User']`
* `getUser` provides `['User']`
  → RTK Query re-fetches user data.


## 🟠 119. How do you configure caching duration in RTK Query?

Use `keepUnusedDataFor` (in seconds).

```js
getPosts: builder.query({
  query: () => '/posts',
  keepUnusedDataFor: 30, // cache for 30s
})
```

If a component unmounts and no one else uses the query, the cache is cleared after that time.



## 🟠 120. How do you skip a query conditionally in RTK Query?

Use the `skip` option.

Example:

```js
const userId = 5;
const { data } = useGetUserQuery(userId, { skip: !userId });
```

If `skip: true`, the query won’t execute.


## 🟩 121. What is the purpose of `skip` and `refetchOnMountOrArgChange` options?

### 🧩 `skip`

Used to **conditionally skip** an API request.
If `skip: true`, the query **won’t run**.

**Example:**

```js
const { data } = useGetUserQuery(userId, { skip: !userId });
```

Here, the query runs **only if `userId` exists**.



### 🧩 `refetchOnMountOrArgChange`

Used to **automatically refetch** data when:

* The component remounts, or
* The query argument changes.

**Example:**

```js
const { data } = useGetPostsQuery('news', { refetchOnMountOrArgChange: true });
```

So if you re-enter the page or change `'news'` to `'sports'`, the data refetches automatically.

✅ **Why it’s useful:**
Keeps data fresh when users revisit a page or change filters.



## 🟩 122. How do you handle loading and error states in RTK Query?

RTK Query automatically provides:

* `isLoading` → First load
* `isFetching` → Refetching
* `isError` → On error
* `error` → Error object

**Example:**

```js
const { data, isLoading, isError, error } = useGetPostsQuery();

if (isLoading) return <p>Loading...</p>;
if (isError) return <p>Error: {error.message}</p>;

return <div>{data.map(post => <p>{post.title}</p>)}</div>;
```

 

## 🟩 123. How do you update cached data after a successful mutation?

Use **`invalidatesTags`** or **manual cache updates**.

**Example with invalidation:**

```js
addPost: builder.mutation({
  query: (post) => ({ url: '/posts', method: 'POST', body: post }),
  invalidatesTags: ['Post'],
}),
```

If your `getPosts` query provides `['Post']`, it will **auto-refetch** after a post is added.

 

## 🟩 124. Can you manually update the cache in RTK Query? If yes, how?

✅ Yes!
Use the `updateQueryData` function inside `onQueryStarted`.

**Example:**

```js
addPost: builder.mutation({
  query: (post) => ({ url: '/posts', method: 'POST', body: post }),
  async onQueryStarted(post, { dispatch, queryFulfilled }) {
    const patch = dispatch(
      postApi.util.updateQueryData('getPosts', undefined, (draft) => {
        draft.push(post); // Optimistic cache update
      })
    );

    try {
      await queryFulfilled;
    } catch {
      patch.undo(); // Revert if failed
    }
  },
});
```

👉 This enables **optimistic UI updates** — showing new data before the server confirms it.

 

## 🟩 125. How do you handle multiple dependent API calls in RTK Query?

You can:

1. Chain calls using `useEffect`, or
2. Use `useLazyQuery` to trigger the second query manually.

**Example:**

```js
const { data: user } = useGetUserQuery(userId);
const [getPosts, { data: posts }] = useLazyGetPostsQuery();

useEffect(() => {
  if (user?.id) getPosts(user.id);
}, [user]);
```

Here, `getPosts` runs **only after** user data is available.

 

## 🟩 126. How can you poll data periodically using RTK Query?

Use the `pollingInterval` option (in milliseconds).

**Example:**

```js
const { data, isFetching } = useGetNotificationsQuery(null, {
  pollingInterval: 10000, // fetch every 10 seconds
});
```

💡 Perfect for dashboards or live feeds.

 

## 🟩 127. What is the `selectFromResult` option in RTK Query used for?

It allows you to **select only part of the cached data**.
This helps prevent unnecessary re-renders.

**Example:**

```js
const { data } = useGetUsersQuery();

const { name } = useGetUsersQuery(undefined, {
  selectFromResult: ({ data }) => ({ name: data?.name }),
});
```

Only the `name` field will trigger re-renders, not the entire user object.

 

## 🟩 128. How does `selectFromResult` help with performance optimization?

It limits component re-renders to **specific pieces of data**.

* Without it → Component re-renders whenever *any* part of `data` changes.
* With it → Re-renders **only if the selected field changes**.

This drastically improves performance in large applications.

 

## 🟩 129. How can you use `onQueryStarted` for optimistic UI updates?

`onQueryStarted` allows you to:

* Update UI *before* API confirmation.
* Roll back if the request fails.

**Example:**

```js
likePost: builder.mutation({
  query: (id) => ({ url: `/posts/${id}/like`, method: 'POST' }),
  async onQueryStarted(id, { dispatch, queryFulfilled }) {
    const patch = dispatch(
      postApi.util.updateQueryData('getPosts', undefined, (draft) => {
        const post = draft.find((p) => p.id === id);
        if (post) post.likes += 1;
      })
    );

    try {
      await queryFulfilled;
    } catch {
      patch.undo();
    }
  },
});
```

Result → Instant “like” feedback 🩷 with rollback on failure.



## 🟩 130. How does RTK Query simplify server-state management?

It automates:

* Fetching
* Caching
* Re-fetching
* Invalidating
* Staleness management

✅ You no longer need separate actions, reducers, or thunks.

It’s like having **React Query + Redux integration out-of-the-box**.



## 🟩 131. Can RTK Query work with WebSockets or streaming APIs?

Yes, but indirectly — via **custom baseQuery** or **createListenerMiddleware**.

**Example (conceptual):**

```js
baseQuery: async () => {
  const socket = new WebSocket('wss://example.com');
  return new Promise((resolve) => {
    socket.onmessage = (event) => resolve({ data: JSON.parse(event.data) });
  });
}
```

You can also use **middleware** to handle streaming updates and dispatch cache updates.



## 🟩 132. How do you integrate authentication tokens (e.g., JWT) with RTK Query requests?

Use `prepareHeaders` inside `fetchBaseQuery`.

**Example:**

```js
baseQuery: fetchBaseQuery({
  baseUrl: '/api',
  prepareHeaders: (headers, { getState }) => {
    const token = getState().auth.token;
    if (token) headers.set('Authorization', `Bearer ${token}`);
    return headers;
  },
});
```

Now all requests automatically include the token.

 

## 🟩 133. How do you handle API errors globally in RTK Query?

Use the **`baseQuery` wrapper**.

**Example:**

```js
const baseQuery = fetchBaseQuery({ baseUrl: '/api' });

const baseQueryWithErrorHandling = async (args, api, extraOptions) => {
  const result = await baseQuery(args, api, extraOptions);
  if (result.error && result.error.status === 401) {
    api.dispatch(logoutUser());
  }
  return result;
};

export const api = createApi({
  baseQuery: baseQueryWithErrorHandling,
  endpoints: () => ({}),
});
```

✅ Centralized error handling for all endpoints.

 
## 🟩 134. How do you test RTK Query endpoints?

You can test:

1. The **API slice logic** using mock services.
2. The **React hooks** using React Testing Library + MSW (Mock Service Worker).

**Example:**

```js
test('fetches users', async () => {
  const { result, waitForNextUpdate } = renderHook(() => useGetUsersQuery());
  await waitForNextUpdate();
  expect(result.current.data).toBeDefined();
});
```

 

## 🟩 135. How does RTK Query handle re-fetching when a component re-mounts?

By default:

* RTK Query reuses **cached data** if it’s still valid.
* If the cache expired (`keepUnusedDataFor` timeout), it automatically **refetches**.

You can override this:

```js
useGetPostsQuery(undefined, { refetchOnMountOrArgChange: true });
```

 

## 🟩 136. How does RTK Query handle network status changes?

When the network reconnects after being offline, RTK Query can **refetch automatically** if `refetchOnReconnect: true`.

**Example:**

```js
useGetUsersQuery(undefined, { refetchOnReconnect: true });
```

Great for offline-first apps.

 

## 🟩 137. What’s the difference between `useLazyQuery` and `useQuery`?

| Hook           | Behavior         | Use Case                           |
| -------------- | ---------------- | ---------------------------------- |
| `useQuery`     | Runs immediately | Static data (posts, users)         |
| `useLazyQuery` | Runs on demand   | Conditional data (search, filters) |

**Example:**

```js
const [trigger, { data }] = useLazyGetUserQuery();
<button onClick={() => trigger(1)}>Fetch User</button>
```

 

## 🟩 138. How do you handle pagination in RTK Query?

You can pass the page number as an argument.

**Example:**

```js
getPosts: builder.query({
  query: (page = 1) => `/posts?page=${page}`,
  providesTags: ['Post'],
});
```

Usage:

```js
const { data } = useGetPostsQuery(currentPage);
```

RTK Query will **cache each page separately**.

 

## 🟩 139. How do you prefetch data in RTK Query before navigation?

Use the `usePrefetch()` hook.

**Example:**

```js
const prefetchPost = postApi.usePrefetch('getPost');

<Link
  to={`/post/${id}`}
  onMouseEnter={() => prefetchPost(id)}
>
  View Post
</Link>
```

✅ When the user navigates, data is already cached → **instant load**.

 

## 🟩 140. How can RTK Query be integrated with React Router for route-based fetching?

Use **React Router params** with RTK Query hooks.

**Example:**

```js
function PostDetails() {
  const { id } = useParams();
  const { data, isLoading } = useGetPostQuery(id);

  if (isLoading) return <p>Loading...</p>;
  return <div>{data.title}</div>;
}
```

Combine this with **prefetching** for seamless transitions.

## 🧩 141. How do you strongly type your Redux store in TypeScript?

### 🧠 Explanation:

When using TypeScript, you must define types for:

1. **RootState** → overall structure of your store (from all slices).
2. **AppDispatch** → the dispatch type (used by `useDispatch`).
3. **Typed Hooks** → custom `useSelector` and `useDispatch` hooks.

### ✅ Example:

```ts
// store.ts
import { configureStore } from '@reduxjs/toolkit'
import userReducer from './userSlice'
import postsReducer from './postsSlice'

export const store = configureStore({
  reducer: {
    user: userReducer,
    posts: postsReducer,
  },
})

// ✅ Strongly typed types
export type RootState = ReturnType<typeof store.getState>
export type AppDispatch = typeof store.dispatch
```

Now, these types can be reused anywhere.



## 🧩 142. What is the correct way to define the RootState and AppDispatch types?

### 🧠 Explanation:

They are derived **automatically** from your store — never hardcode them.

### ✅ Example:

```ts
export type RootState = ReturnType<typeof store.getState>
export type AppDispatch = typeof store.dispatch
```

This ensures TypeScript always knows the correct shape of your state and dispatch types even when slices change.

 

## 🧩 143. How do you type your useSelector and useDispatch hooks?

### ✅ Example:

```ts
import { TypedUseSelectorHook, useDispatch, useSelector } from 'react-redux'
import type { RootState, AppDispatch } from './store'

// ✅ Typed versions
export const useAppDispatch: () => AppDispatch = useDispatch
export const useAppSelector: TypedUseSelectorHook<RootState> = useSelector
```

Then in your component:

```tsx
const user = useAppSelector(state => state.user)
const dispatch = useAppDispatch()
```

Now you get **type-safe autocompletion** for all slices and actions.

 

## 🧩 144. How do you type a createSlice() reducer?

### ✅ Example:

```ts
import { createSlice, PayloadAction } from '@reduxjs/toolkit'

interface UserState {
  name: string
  age: number
}

const initialState: UserState = { name: '', age: 0 }

const userSlice = createSlice({
  name: 'user',
  initialState,
  reducers: {
    setName(state, action: PayloadAction<string>) {
      state.name = action.payload
    },
    setAge(state, action: PayloadAction<number>) {
      state.age = action.payload
    },
  },
})

export default userSlice.reducer
export const { setName, setAge } = userSlice.actions
```

Here, `UserState` defines the shape, and `PayloadAction<T>` enforces payload type.

 

## 🧩 145. How do you type createAsyncThunk arguments and return values?

### ✅ Example:

```ts
import { createAsyncThunk } from '@reduxjs/toolkit'

interface Post {
  id: number
  title: string
}

export const fetchPosts = createAsyncThunk<Post[], number>(
  'posts/fetch',
  async (userId) => {
    const res = await fetch(`/api/users/${userId}/posts`)
    return (await res.json()) as Post[]
  }
)
```

Here:

* `Post[]` → return type
* `number` → argument type (userId)

 

## 🧩 146. How do you handle rejected actions with TypeScript types?

You can use the **`RejectedAction` type** or handle `action.error` in extraReducers.

### ✅ Example:

```ts
extraReducers: builder => {
  builder
    .addCase(fetchPosts.fulfilled, (state, action) => {
      state.posts = action.payload
    })
    .addCase(fetchPosts.rejected, (state, action) => {
      state.error = action.error.message ?? 'Something went wrong'
    })
}
```

`action.error.message` is automatically typed as `string | undefined`.

 

## 🧩 147. How do you define and type initial state properly in TypeScript?

### ✅ Example:

```ts
interface AuthState {
  user: string | null
  token: string | null
  loading: boolean
}

const initialState: AuthState = {
  user: null,
  token: null,
  loading: false,
}
```

This enforces all properties and helps avoid undefined bugs.

 

## 🧩 148. How do you use interfaces with slices in TypeScript?

You define interfaces for complex entities (e.g., users, posts) and reuse them.

### ✅ Example:

```ts
interface Post {
  id: number
  title: string
  content: string
}

interface PostsState {
  posts: Post[]
  loading: boolean
}

const initialState: PostsState = {
  posts: [],
  loading: false,
}
```

 

## 🧩 149. What are the best practices for organizing types in a Redux Toolkit project?

### ✅ Best Practices:

1. Create a `types/` folder or `types.ts` file.
2. Keep entity interfaces (User, Post) separated.
3. Import from a single source.
4. Avoid circular dependencies by using type-only imports (`import type`).

Example:

```
src/
 ┣ slices/
 ┃ ┣ userSlice.ts
 ┃ ┣ postsSlice.ts
 ┣ types/
 ┃ ┣ user.ts
 ┃ ┣ post.ts
 ┣ store.ts
```

 

## 🧩 150. How do you type extraReducers in TypeScript?

### ✅ Example:

```ts
extraReducers: (builder) => {
  builder.addCase(fetchPosts.fulfilled, (state, action) => {
    state.posts = action.payload // ✅ payload is typed automatically
  })
}
```

Because you typed `createAsyncThunk`, the `action.payload` type is inferred.

 

## 🧩 151. How do you type an action payload in RTK?

Using `PayloadAction<Type>`:

### ✅ Example:

```ts
setUser(state, action: PayloadAction<{ name: string; age: number }>) {
  state.user = action.payload
}
```

 

## 🧩 152. How do you create a reusable AppDispatch hook with TypeScript?

This ensures dispatch is correctly typed everywhere.

### ✅ Example:

```ts
import { useDispatch } from 'react-redux'
import type { AppDispatch } from './store'

export const useAppDispatch = () => useDispatch<AppDispatch>()
```

 
## 🧩 153. What TypeScript utilities does Redux Toolkit provide?

* `PayloadAction<Type>`
* `AsyncThunk<Return, Arg, ThunkConfig>`
* `ThunkAction`, `ThunkDispatch`
* `createEntityAdapter` types
* Auto-inferred slice and state types.

 

## 🧩 154. How can you infer types directly from slice reducers?

You can extract the slice’s **action** and **state types**.

### ✅ Example:

```ts
const userSlice = createSlice({...})

type UserState = typeof userSlice.getInitialState
type UserActions = typeof userSlice.actions
```

 

## 🧩 155. How do you handle optional and nullable state values in TypeScript?

Use **union types**:

```ts
interface UserState {
  name?: string
  token: string | null
}
```

Use **optional chaining** (`state.user?.name`) when accessing possibly undefined values.

 

## 🧩 156. What are potential TypeScript pitfalls when using Redux Toolkit?

1. Forgetting to export `RootState` or `AppDispatch`.
2. Using plain `useDispatch` → loses types.
3. Not typing payload → leads to `any`.
4. Circular type imports between slices.
5. Incorrect thunk type definitions.

 

## 🧩 157. How do you use PayloadAction type effectively?

### ✅ Example:

```ts
const todosSlice = createSlice({
  name: 'todos',
  initialState,
  reducers: {
    addTodo(state, action: PayloadAction<string>) {
      state.list.push({ text: action.payload, done: false })
    },
  },
})
```

This ensures only a `string` payload is allowed.

 

## 🧩 158. How can you infer types from an API response in RTK Query?

### ✅ Example:

```ts
import { createApi, fetchBaseQuery } from '@reduxjs/toolkit/query/react'

interface Post { id: number; title: string }

const api = createApi({
  baseQuery: fetchBaseQuery({ baseUrl: '/api' }),
  endpoints: (builder) => ({
    getPosts: builder.query<Post[], void>({
      query: () => '/posts',
    }),
  }),
})
```

RTK Query automatically infers that `useGetPostsQuery()` returns `Post[]`.

 

## 🧩 159. How do you handle type errors when using RTK Query with generics?

Specify generic types manually:

```ts
getUser: builder.query<UserResponse, number>({
  query: (id) => `/user/${id}`,
})
```

If your API returns dynamic data, you can use:

```ts
builder.query<any, void>({...})
```

But this sacrifices type safety.

 
## 🧩 160. How do you integrate Redux Toolkit with a TypeScript-based Next.js project?

### ✅ Steps:

1. Create store in `store.ts`.
2. Wrap `_app.tsx` with `<Provider store={store}>`.
3. Use typed hooks (`useAppSelector`, `useAppDispatch`).
4. Enable SSR support with `next-redux-wrapper`.

Example setup:

```ts
// store.ts
import { configureStore } from '@reduxjs/toolkit'
import { createWrapper } from 'next-redux-wrapper'
import userReducer from './slices/userSlice'

export const makeStore = () => configureStore({ reducer: { user: userReducer } })
export type AppStore = ReturnType<typeof makeStore>
export type RootState = ReturnType<AppStore['getState']>
export type AppDispatch = AppStore['dispatch']

export const wrapper = createWrapper<AppStore>(makeStore)
```

Then in `_app.tsx`:

```tsx
export default wrapper.withRedux(MyApp)
```


### 161. How should you structure folders in a large Redux Toolkit app?

**Why it matters:** Good structure improves discoverability, reduces coupling, and makes onboarding easier.

**Recommended (feature-based) structure:**

```
src/
 ├── app/
 │   ├── store.ts
 │   └── rootReducer.ts
 ├── features/
 │   ├── auth/
 │   │   ├── authSlice.ts
 │   │   ├── authApi.ts
 │   │   ├── hooks.ts
 │   │   └── types.ts
 │   ├── products/
 │   │   ├── productsSlice.ts
 │   │   ├── productsApi.ts
 │   │   └── components/
 │   └── cart/
 ├── shared/
 │   ├── components/
 │   ├── utils/
 │   └── constants/
 └── ui/
     ├── toasts/
     └── modals/
```

**Notes:**

* Put slice + related API, hooks, and components in same feature folder.
* Keep `app/store.ts` as single store creator.
* Shared utilities and generic components live under `shared/`.

 

### 162. What is the difference between feature-based and domain-based folder structures?

**Feature-based (recommended):**

* Group by feature or page (auth, cart, products)
* Easy to locate everything related to a feature
* Scales well for teams working on different features

**Domain-based (vertical):**

* Group by technical role (components, services, slices, styles)
* Can be useful for small apps or libs where separation by concern is desired

**Comparison:**

* Feature-based → better for large apps, reduces cross-file jumps.
* Domain-based → can make cross-feature changes harder.



### 163. How do you handle cross-slice communication?

**Options:**

1. **Listener middleware** (`createListenerMiddleware`) — react to actions from other slices.
2. **Thunks** — dispatch actions from one thunk to trigger another slice.
3. **Selectors & derived state** — read other slice state inside thunks.
4. **Shared utilities** — move shared logic to `shared/` and import where needed.

**Example — listenerMiddleware:**

```js
// listener.js
listener.startListening({
  actionCreator: authSlice.actions.loginSuccess,
  effect: (action, listenerApi) => {
    // fetch user-specific posts after login
    const userId = action.payload.id;
    listenerApi.dispatch(fetchPosts(userId));
  }
});
```

 

### 164. Should you store derived data in Redux state? Why or why not?

**Short:** Prefer **selectors** (computed values), not storing derived data.

**Why:**

* Derived data can be computed on demand using `createSelector`.
* Avoids duplication and risk of inconsistent state.
* Keeps the store minimal and authoritative.

**When to store derived data:** Only if calculation is expensive and you need to memoize across many components — even then, prefer memoized selectors.

**Example:**

```js
const selectCartItems = state => state.cart.items;
const selectCartTotal = createSelector(
  [selectCartItems],
  items => items.reduce((s, i) => s + i.price * i.qty, 0)
);
```

 

### 165. What are good examples of what **not** to store in Redux?

* Transient UI-only state that belongs in local component state (e.g., input values, tooltip open/close).
* Non-serializable values (DOM nodes, class instances, functions) — unless handled carefully.
* Very large binary blobs (images) — store references/URLs instead.
* Derived data that can be computed by selectors (see above).

 

### 166. How do you manage authentication globally in Redux Toolkit?

**Pattern:**

* `authSlice` holds `user`, `token`, `status`.
* `fetchBaseQuery.prepareHeaders` injects token into every RTK Query or fetch.
* `createAsyncThunk` for login/logout/refresh flows.
* Central token-refresh logic in `baseQuery` or `createListenerMiddleware`.

**Example (fetchBaseQuery with refresh):**

```js
const baseQuery = fetchBaseQuery({
  baseUrl: '/api',
  prepareHeaders: (headers, { getState }) => {
    const token = getState().auth.token;
    if (token) headers.set('authorization', `Bearer ${token}`);
    return headers;
  }
});

const baseQueryWithReauth = async (args, api, extraOptions) => {
  let result = await baseQuery(args, api, extraOptions);
  if (result?.error?.status === 401) {
    const refreshResult = await baseQuery('/refresh', api, extraOptions);
    if (refreshResult.data) {
      api.dispatch(authSlice.actions.setToken(refreshResult.data.token));
      result = await baseQuery(args, api, extraOptions);
    } else {
      api.dispatch(authSlice.actions.logout());
    }
  }
  return result;
};
```

 

### 167. How do you structure reusable logic between slices?

**Patterns:**

* Utility functions in `shared/utils/`.
* Reusable thunks or listeners in `shared/` and import into slices.
* Higher-order reducers or factory functions for repeated slice patterns.
* Shared types in `shared/types/`.

**Example — adapter factory:**

```js
// shared/entityFactory.js
export const createEntitySlice = ({ name, adapter }) => createSlice({
  name,
  initialState: adapter.getInitialState(),
  reducers: {
    addOne: adapter.addOne,
    updateOne: adapter.updateOne,
  }
});
```

 

### 168. When is it better to use Context API instead of Redux Toolkit?

Use **Context** when:

* You need to pass a small amount of state (theme, locale) down the tree.
* App is small and state sharing is minimal.
* You prefer less boilerplate and no external dependency.

Use **RTK** when:

* You need predictable global state, time-travel debugging, middleware, and scalable architecture.

 

### 169. How do you manage form state in Redux Toolkit?

**Options:**

* For simple forms, use local component state (`useState` or form libraries).
* For complex multi-step forms where multiple components need access, use a slice: `formSlice`.
* Use libraries (Formik, React Hook Form) and optionally sync critical fields to Redux.

**Example — partial form in slice:**

```js
const formSlice = createSlice({
  name: 'checkoutForm',
  initialState: { shipping: {}, billing: {}, step: 1 },
  reducers: {
    updateShipping(state, action) { state.shipping = { ...state.shipping, ...action.payload } },
    nextStep(state) { state.step += 1 }
  }
});
```

 

### 170. How do you implement optimistic updates for better UX?

**Pattern:**

1. Update client state immediately (optimistic).
2. Perform API call.
3. If success, keep change (or update with server response).
4. If failure, revert the optimistic update.

**RTK Query + `onQueryStarted` example:**

```js
onQueryStarted: async (newTodo, { dispatch, queryFulfilled }) => {
  const patchResult = dispatch(api.util.updateQueryData('getTodos', undefined, draft => {
    draft.push(newTodo);
  }));
  try {
    await queryFulfilled;
  } catch {
    patchResult.undo();
  }
}
```

 
### 171. How can Redux Toolkit help manage offline states or retries?

**Approach:**

* Use `listenerMiddleware` for queueing offline actions and re-dispatching when online.
* RTK Query options: `refetchOnReconnect`, `retry` in `fetchBaseQuery` or third-party retry logic.
* Persist queued actions in `localStorage` or IndexedDB.

**Basic reconnect handling:**

```js
useGetTodosQuery(undefined, { refetchOnReconnect: true });
```

 

### 172. What are common anti-patterns when using Redux Toolkit?

* Storing UI-only transient state globally.
* Over-normalizing or over-structuring tiny apps.
* Mutating non-draft objects outside RTK reducers.
* Large monolithic slices that handle too many concerns.
* Not using selectors and causing unnecessary re-renders.

 

### 173. How would you modularize middleware for a large-scale app?

**Strategy:**

* Keep middleware files organized: `middleware/logger.ts`, `middleware/analytics.ts`.
* Compose middleware in `store.ts` via `getDefaultMiddleware().concat(...)`.
* Provide an index for production vs dev inclusion (e.g., enable logger only in dev).
* Use factory functions if middleware needs configuration.

**Example:**

```js
const createStore = () => configureStore({
  reducer,
  middleware: (getDefault) => getDefault().concat(
    analyticsMiddleware({ trackingId: process.env.ANALYTICS_ID }),
    conditionalLogger
  )
});
```

  
### 174. How can Redux Toolkit be integrated with React Query or Zustand?

**When to combine:**

* Use RTK Query for server-state tied to Redux world; use **React Query** when you prefer its API and caching model independent of Redux.
* **Zustand** for lightweight local/global state when you don’t want Redux boilerplate.

**Integration pattern:**

* Keep them separated: RTK for global app state, React Query for complex caching scenarios or when you prefer its dev tools. Avoid duplicating responsibilities.


### 175. How do you approach refactoring a legacy Redux codebase into RTK?

**Steps:**

1. Start by replacing `createStore` with `configureStore` (keep reducers).
2. Convert big reducers to `createSlice` incrementally (one slice at a time).
3. Replace repetitive action-type constants with slice actions.
4. Replace manual thunks with `createAsyncThunk` where helpful.
5. Optionally adopt RTK Query for API logic.
6. Add typed hooks and gradually add selectors.

**Do it incrementally** — you don’t need to rewrite everything at once.



### 176. What are the differences between Redux Saga, Thunk, and RTK Query?

* **Thunk:** simple middleware for async logic inside action creators. Good for straightforward flows.
* **Saga:** advanced side-effect manager using generator functions; ideal for complex orchestrations (cancellation, long-running processes).
* **RTK Query:** specialized for data fetching and caching; avoids writing thunks for typical REST CRUD flows.

**Choice:** Use Thunks or RTK Query for most apps; use Saga when business logic requires complex flows.

 

### 177. How can you improve Redux performance in large lists or tables?

**Strategies:**

* Normalize entities (`createEntityAdapter`) — O(1) lookups/updates.
* Use `createSelector` to memoize expensive computations.
* Use `selectFromResult` (RTK Query) or narrow selectors to reduce re-renders.
* Virtualize long lists (react-window/react-virtualized).
* Avoid providing whole large arrays to `useSelector`.

**Example:**

```js
// normalized state using createEntityAdapter
const adapter = createEntityAdapter();
const initialState = adapter.getInitialState();
```
 

### 178. How can you handle nested and deeply structured state updates efficiently?

**Approaches:**

* Normalize nested data (entities + ids).
* Use `createEntityAdapter` for collections.
* When nested structure is small and stable, Immer’s draft updates are okay (`state.a.b.c = x`).
* Avoid deeply nested updates in many places — move logic into reducers or helper functions.

 

### 179. What’s your strategy for error logging in Redux Toolkit apps?

**Pattern:**

* Centralize error reporting in middleware or `baseQuery`.
* Capture errors along with context (action type, payload, user id).
* Send logs to external service (Sentry, LogRocket) in a middleware.
* Keep user-facing error messages in state (sanitized), and telemetry in logs.

**Example middleware:**

```js
const errorLogger = store => next => action => {
  if (action.type.endsWith('/rejected')) {
    sendToSentry({ action, error: action.error });
  }
  return next(action);
};
```



### 180. How do you manage app-wide notifications or toasts using Redux Toolkit?

**Pattern:**

* Create `ui/notificationsSlice` with actions `addToast`, `removeToast`.
* Dispatch `addToast` from anywhere (thunks, listeners, components).
* Use a `ToastContainer` component to render toasts from `useSelector`.

**Example slice:**

```js
const notificationsSlice = createSlice({
  name: 'notifications',
  initialState: [],
  reducers: {
    addToast: (state, action) => { state.push(action.payload); },
    removeToast: (state, action) => state.filter(t => t.id !== action.payload)
  }
});
```

**Use case:**

```js
dispatch(notificationsSlice.actions.addToast({ id: '1', message: 'Saved!', type: 'success' }));
```



## 🧪 181. How do you test a reducer in Redux Toolkit?

### ✅ Explanation:

Reducers are **pure functions** that take the current state and an action, and return the next state.
So, testing a reducer is straightforward — you just call it with different inputs and assert the outputs.

### 🧩 Example:

```js
// counterSlice.js
import { createSlice } from "@reduxjs/toolkit";

const counterSlice = createSlice({
  name: "counter",
  initialState: { value: 0 },
  reducers: {
    increment: (state) => {
      state.value += 1;
    },
    decrement: (state) => {
      state.value -= 1;
    },
  },
});

export const { increment, decrement } = counterSlice.actions;
export default counterSlice.reducer;
```

### 🧪 Test:

```js
// counterSlice.test.js
import reducer, { increment, decrement } from "./counterSlice";

test("should return the initial state", () => {
  expect(reducer(undefined, { type: undefined })).toEqual({ value: 0 });
});

test("should handle increment", () => {
  const previousState = { value: 0 };
  expect(reducer(previousState, increment())).toEqual({ value: 1 });
});

test("should handle decrement", () => {
  const previousState = { value: 2 };
  expect(reducer(previousState, decrement())).toEqual({ value: 1 });
});
```

✅ **Key Takeaway:**
Reducer tests are simple and don’t require mocking because reducers are pure logic.



## 🧪 182. How do you test a slice action using Jest?

### ✅ Explanation:

Actions are **plain JavaScript objects**. You just verify their type and payload.

### 🧩 Example:

```js
// counterSlice.test.js
import { increment, decrement } from "./counterSlice";

test("increment action should return correct object", () => {
  expect(increment()).toEqual({ type: "counter/increment" });
});

test("decrement action should return correct object", () => {
  expect(decrement()).toEqual({ type: "counter/decrement" });
});
```

✅ **Key Takeaway:**
Since actions are just objects, we test that they produce the expected structure.



## 🧪 183. How do you test asynchronous thunks?

### ✅ Explanation:

Thunks are functions that return a function. You need to:

* Mock the API call
* Dispatch the thunk
* Assert that the correct actions were dispatched

### 🧩 Example:

```js
// userSlice.js
import { createAsyncThunk, createSlice } from "@reduxjs/toolkit";
import axios from "axios";

export const fetchUser = createAsyncThunk("user/fetchUser", async (id) => {
  const response = await axios.get(`/users/${id}`);
  return response.data;
});

const userSlice = createSlice({
  name: "user",
  initialState: { data: null, status: "idle" },
  extraReducers: (builder) => {
    builder
      .addCase(fetchUser.pending, (state) => {
        state.status = "loading";
      })
      .addCase(fetchUser.fulfilled, (state, action) => {
        state.data = action.payload;
        state.status = "succeeded";
      })
      .addCase(fetchUser.rejected, (state) => {
        state.status = "failed";
      });
  },
});

export default userSlice.reducer;
```

### 🧪 Test:

```js
import { fetchUser } from "./userSlice";
import axios from "axios";
import configureStore from "redux-mock-store";
import thunk from "redux-thunk";

jest.mock("axios");

const mockStore = configureStore([thunk]);

test("dispatches fulfilled action on successful API call", async () => {
  const store = mockStore({});
  const fakeUser = { id: 1, name: "Vikash" };
  axios.get.mockResolvedValueOnce({ data: fakeUser });

  await store.dispatch(fetchUser(1));

  const actions = store.getActions();
  expect(actions[0].type).toBe("user/fetchUser/pending");
  expect(actions[1].type).toBe("user/fetchUser/fulfilled");
  expect(actions[1].payload).toEqual(fakeUser);
});
```

✅ **Key Takeaway:**
Use `redux-mock-store` and `jest.mock` to simulate dispatch and API responses.



## 🧪 184. How do you test components connected to Redux using React Testing Library?

### ✅ Explanation:

Wrap your component with a **Provider** that supplies a **mock store**.

### 🧩 Example:

```js
// Counter.js
import React from "react";
import { useSelector, useDispatch } from "react-redux";
import { increment } from "./counterSlice";

export const Counter = () => {
  const count = useSelector((state) => state.counter.value);
  const dispatch = useDispatch();
  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => dispatch(increment())}>Add</button>
    </div>
  );
};
```

### 🧪 Test:

```js
import { render, screen, fireEvent } from "@testing-library/react";
import { Provider } from "react-redux";
import { configureStore } from "@reduxjs/toolkit";
import counterReducer from "./counterSlice";
import { Counter } from "./Counter";

test("renders counter and increments value", () => {
  const store = configureStore({ reducer: { counter: counterReducer } });

  render(
    <Provider store={store}>
      <Counter />
    </Provider>
  );

  fireEvent.click(screen.getByText("Add"));
  expect(screen.getByText(/Count: 1/i)).toBeInTheDocument();
});
```

✅ **Key Takeaway:**
Wrap with `<Provider>` and test UI behavior based on store state changes.



## 🧪 185. How do you test createAsyncThunk for success and failure cases?

### ✅ Example:

```js
import { fetchUser } from "./userSlice";
import axios from "axios";
jest.mock("axios");

test("fetchUser - success", async () => {
  const result = { id: 1, name: "Vikash" };
  axios.get.mockResolvedValueOnce({ data: result });

  const thunkResult = await fetchUser(1, { dispatch: jest.fn(), getState: jest.fn() });
  expect(thunkResult.type).toBe("user/fetchUser/fulfilled");
  expect(thunkResult.payload).toEqual(result);
});

test("fetchUser - failure", async () => {
  axios.get.mockRejectedValueOnce(new Error("Network error"));
  const thunkResult = await fetchUser(1, { dispatch: jest.fn(), getState: jest.fn() });
  expect(thunkResult.type).toBe("user/fetchUser/rejected");
});
```

✅ **Key Takeaway:**
Mock both resolved and rejected promises to test both paths.



## 🧪 186. How do you mock API calls in Redux Toolkit tests?

### ✅ Explanation:

Use `jest.mock("axios")` or use `msw` (Mock Service Worker) to intercept requests.

### 🧩 Example:

```js
import axios from "axios";
jest.mock("axios");

axios.get.mockResolvedValueOnce({ data: { id: 1, name: "Vikash" } });
```

✅ **Alternative:**
`msw` is better for integration tests as it mocks the real network layer.


## 🧪 187. How do you test RTK Query endpoints?

### ✅ Explanation:

RTK Query endpoints are tested using the `api.endpoints` utilities directly.

### 🧩 Example:

```js
// api.js
import { createApi, fetchBaseQuery } from "@reduxjs/toolkit/query/react";
export const userApi = createApi({
  reducerPath: "userApi",
  baseQuery: fetchBaseQuery({ baseUrl: "/api" }),
  endpoints: (builder) => ({
    getUser: builder.query({
      query: (id) => `user/${id}`,
    }),
  }),
});
```

### 🧪 Test:

```js
import { setupApiStore } from "@reduxjs/toolkit/dist/query/testing";
import { userApi } from "./api";

const storeRef = setupApiStore(userApi);

test("should fetch user successfully", async () => {
  const result = await storeRef.store.dispatch(
    userApi.endpoints.getUser.initiate(1)
  );
  expect(result.status).toBe("fulfilled");
});
```

✅ **Key Takeaway:**
Use RTK’s built-in testing utilities to simulate dispatch and cache behavior.


## 🧪 188. How do you test components using RTK Query hooks?

### ✅ Example:

```js
// User.js
import { useGetUserQuery } from "./api";
export const User = ({ id }) => {
  const { data, isLoading } = useGetUserQuery(id);
  if (isLoading) return <p>Loading...</p>;
  return <p>{data.name}</p>;
};
```

### 🧪 Test:

```js
import { render, screen } from "@testing-library/react";
import { Provider } from "react-redux";
import { setupApiStore } from "@reduxjs/toolkit/dist/query/testing";
import { userApi } from "./api";
import { User } from "./User";

const storeRef = setupApiStore(userApi);

test("renders loading state", () => {
  render(
    <Provider store={storeRef.store}>
      <User id={1} />
    </Provider>
  );
  expect(screen.getByText(/Loading/)).toBeInTheDocument();
});
```

✅ **Key Takeaway:**
Wrap your component with a test store containing the API slice.



## 🧪 189. How do you test middleware logic?

### ✅ Explanation:

Middleware intercepts actions — test by mocking `store.dispatch`, `store.getState`, and verifying side effects.

### 🧩 Example:

```js
const loggerMiddleware = (store) => (next) => (action) => {
  console.log("Action:", action.type);
  return next(action);
};

test("calls console.log when action dispatched", () => {
  const next = jest.fn();
  const action = { type: "TEST_ACTION" };
  const store = { getState: jest.fn(), dispatch: jest.fn() };
  console.log = jest.fn();

  loggerMiddleware(store)(next)(action);

  expect(console.log).toHaveBeenCalledWith("Action:", "TEST_ACTION");
  expect(next).toHaveBeenCalledWith(action);
});
```

✅ **Key Takeaway:**
Middleware can be tested in isolation by mocking `store` and `next`.



## 🧪 190. How can you achieve 100% coverage on Redux slices?

### ✅ Steps:

1. ✅ Test **reducers** — every action modifies state correctly.
2. ✅ Test **actions** — ensure correct structure.
3. ✅ Test **async thunks** — success & failure cases.
4. ✅ Test **selectors** — derived data correctness.
5. ✅ Test **connected components** — UI updates based on state.
6. ✅ Use **coverage tools**:

   ```bash
   npx jest --coverage
   ```

✅ **Key Takeaway:**
Combine **unit**, **integration**, and **UI** tests to ensure every slice function is executed in tests.





## **191. You have a chat app — how would you manage messages and online users using RTK?**

### 🧩 Approach:

* Use **RTK Query** for fetching chat history and online users.
* Use **WebSocket events** or **polling** for real-time updates.
* Store messages per room in a slice.

### ⚙️ Example:

```js
// chatSlice.js
import { createSlice } from "@reduxjs/toolkit";

const chatSlice = createSlice({
  name: "chat",
  initialState: { messages: [], onlineUsers: [] },
  reducers: {
    addMessage: (state, action) => {
      state.messages.push(action.payload);
    },
    setOnlineUsers: (state, action) => {
      state.onlineUsers = action.payload;
    },
  },
});

export const { addMessage, setOnlineUsers } = chatSlice.actions;
export default chatSlice.reducer;
```

### 🌐 WebSocket Integration:

```js
socket.on("newMessage", (msg) => dispatch(addMessage(msg)));
socket.on("userOnline", (users) => dispatch(setOnlineUsers(users)));
```

✅ **Result:**
Instant real-time message updates and online user sync across clients.



## **192. You want to sync data between multiple tabs — how would you achieve that?**

### 💡 Solution:

Use the **BroadcastChannel API** or **localStorage events**.

### ⚙️ Example:

```js
const channel = new BroadcastChannel("redux-sync");

store.subscribe(() => {
  const state = store.getState();
  channel.postMessage({ state });
});

channel.onmessage = (e) => {
  store.dispatch({ type: "SYNC_STATE", payload: e.data.state });
};
```

✅ **Use Case:**
If a user logs out in one tab, all tabs reflect it instantly.



## **193. How would you cache API responses locally using Redux Toolkit?**

### 💡 Solution:

Use **RTK Query**’s built-in caching + persist to localStorage.

### ⚙️ Example:

```js
import { setupListeners } from "@reduxjs/toolkit/query";
import { persistReducer } from "redux-persist";
import storage from "redux-persist/lib/storage";
import { userApi } from "./api";

const persistedApiReducer = persistReducer({ key: "userApi", storage }, userApi.reducer);
```

✅ RTK Query already **auto-caches** responses; adding persistence helps survive reloads.

---

## **194. You have a multi-step form — how would you manage progress and data in Redux?**

### ⚙️ Example:

```js
const formSlice = createSlice({
  name: "form",
  initialState: { step: 1, formData: {} },
  reducers: {
    nextStep: (state) => { state.step += 1 },
    prevStep: (state) => { state.step -= 1 },
    saveData: (state, action) => { state.formData = {...state.formData, ...action.payload} },
  },
});
```

✅ **UI Flow:**

* `useSelector((state) => state.form.step)` → controls which form section is visible.
* Data stored globally → survives navigation.



## **195. How do you implement search filtering using Redux state?**

### ⚙️ Example:

```js
const productSlice = createSlice({
  name: "products",
  initialState: { items: [], searchTerm: "" },
  reducers: {
    setSearchTerm: (state, action) => { state.searchTerm = action.payload },
  },
});

export const selectFilteredProducts = (state) => {
  const term = state.products.searchTerm.toLowerCase();
  return state.products.items.filter(p => p.name.toLowerCase().includes(term));
};
```

✅ **Performance Tip:**
Use `createSelector` from Reselect for memoization.



## **196. Your app needs to support offline mode — how would Redux handle queued actions?**

### 💡 Solution:

Use middleware to **queue actions** when offline and **replay them** when reconnected.

### ⚙️ Example:

```js
const offlineMiddleware = (store) => (next) => (action) => {
  if (!navigator.onLine) {
    localStorage.setItem("queuedActions", JSON.stringify([...getQueued(), action]));
  } else {
    return next(action);
  }
};
```

✅ Add a listener:

```js
window.addEventListener("online", () => {
  const queued = JSON.parse(localStorage.getItem("queuedActions"));
  queued.forEach((a) => store.dispatch(a));
});
```



## **197. You want to implement role-based UI (admin/user) — how would you store and access roles?**

### ⚙️ Example:

```js
const authSlice = createSlice({
  name: "auth",
  initialState: { user: null, role: "guest" },
  reducers: {
    loginSuccess: (state, action) => {
      state.user = action.payload.user;
      state.role = action.payload.role;
    },
  },
});

export const selectIsAdmin = (state) => state.auth.role === "admin";
```

✅ In UI:

```jsx
{isAdmin && <AdminDashboard />}
```



## **198. How would you migrate Redux state when updating app versions?**

### 💡 Solution:

Use `redux-persist`’s **stateReconciler** or custom migration logic.

### ⚙️ Example:

```js
const persistConfig = {
  key: "root",
  version: 2,
  storage,
  migrate: (state) => {
    if (state.version === 1) {
      // transform old state shape
      return { ...state, newField: "default" };
    }
    return state;
  },
};
```

✅ Keeps persisted state consistent across app updates.



## **199. How would you manage feature toggles or experimental flags in Redux?**

### ⚙️ Example:

```js
const featureSlice = createSlice({
  name: "features",
  initialState: { darkMode: false, betaChat: false },
  reducers: {
    toggleFeature: (state, action) => {
      state[action.payload] = !state[action.payload];
    },
  },
});
```

✅ Controlled rollout of experimental UI via Redux.



## **200. How do you integrate Redux Toolkit with Firebase or Supabase APIs?**

### ⚙️ Example (Firebase Auth):

```js
import { createAsyncThunk } from "@reduxjs/toolkit";
import { signInWithEmailAndPassword } from "firebase/auth";
import { auth } from "../firebase";

export const loginUser = createAsyncThunk("auth/login", async ({ email, password }) => {
  const userCredential = await signInWithEmailAndPassword(auth, email, password);
  return userCredential.user;
});
```

✅ Store user object in Redux for global access.



## **201. How would you implement real-time updates (e.g., stock prices) with Redux Toolkit?**

### 💡 Solution:

Use **WebSocket events** + RTK slice.

```js
socket.on("priceUpdate", (data) => {
  store.dispatch(updateStockPrice(data));
});
```

✅ Combine with `useEffect` in a component to subscribe/unsubscribe cleanly.



## **202. You have performance issues — how do you analyze Redux store updates?**

### ✅ Tools:

* **Redux DevTools** → check update frequency & large payloads.
* Add custom middleware to log slow actions:

```js
const performanceLogger = (store) => (next) => (action) => {
  const start = performance.now();
  const result = next(action);
  const duration = performance.now() - start;
  if (duration > 10) console.warn("Slow action:", action.type, duration);
  return result;
};
```

✅ Helps identify heavy reducers or unnecessary renders.


## **203. You want to reduce bundle size — how can Redux Toolkit help?**

✅ **Solutions:**

1. Use **code-splitting** to lazy-load reducers:

   ```js
   store.injectReducer("cart", cartReducer);
   ```
2. Use **RTK Query** instead of Axios + Thunk → less boilerplate.
3. Tree-shakeable imports (RTK exports are modular).


## **204. How would you lazy-load slices for micro-frontend architecture?**

### ⚙️ Example:

```js
export const injectReducer = (store, key, reducer) => {
  if (!store.asyncReducers[key]) {
    store.asyncReducers[key] = reducer;
    store.replaceReducer(combineReducers(store.asyncReducers));
  }
};
```

✅ Each micro-frontend loads only its slice when mounted → reduces initial bundle.



## **205. How do you handle large JSON API responses efficiently in Redux Toolkit?**

### 💡 Techniques:

* Use **normalization** with `normalizr`:

  ```js
  const normalizedData = normalize(hugeArray, [userSchema]);
  ```
* Store entities by ID (not nested).
* Paginate large responses with `limit` & `offset`.

✅ Keeps Redux memory and renders fast.



## **206. How would you secure sensitive data (like tokens) in Redux store?**

### ⚠️ Never store tokens directly in Redux if possible.

✅ Use:

* `HttpOnly cookies` for tokens.
* If necessary, store token **encrypted** and **non-persisted**:

  ```js
  const authSlice = createSlice({
    name: "auth",
    initialState: { token: null },
    reducers: {
      setToken: (state, action) => {
        state.token = encrypt(action.payload);
      },
    },
  });
  ```



## **207. How can you implement undo/redo functionality using Redux Toolkit?**

### ⚙️ Example:

```js
const undoable = (reducer) => {
  const initial = { past: [], present: reducer(undefined, {}), future: [] };
  return (state = initial, action) => {
    switch (action.type) {
      case "UNDO":
        const prev = state.past.pop();
        return { ...state, present: prev, future: [state.present, ...state.future] };
      case "REDO":
        const next = state.future.shift();
        return { ...state, present: next, past: [...state.past, state.present] };
      default:
        const newPresent = reducer(state.present, action);
        return { ...state, past: [...state.past, state.present], present: newPresent };
    }
  };
};
```

✅ Wrap reducers for undoable functionality (like Photoshop history).



## **208. How do you prevent multiple API calls for the same data simultaneously?**

### ✅ RTK Query Auto-Deduplication:

RTK Query automatically deduplicates requests with the same key.

Example:

```js
const { data } = useGetUserQuery(1);
```

If two components call the same query → RTK only fetches once.

✅ **Manual Deduplication (Thunk):**
Use a `loading` flag or debounce logic.



## **209. How do you use Redux Toolkit with SSR frameworks like Next.js?**

### ⚙️ Example:

* Use `next-redux-wrapper`.
* Initialize store on both server and client.

```js
export const getServerSideProps = wrapper.getServerSideProps((store) => async () => {
  await store.dispatch(fetchPosts());
  return { props: {} };
});
```

✅ The hydrated store is sent to the client preloaded.



## **210. How do you handle circular dependencies between slices?**

### 💡 Solution:

* Move shared logic to a **utility file**.
* Use **extraReducers** with action creators from other slices (no direct import of reducers).

### ⚙️ Example:

```js
// sliceA.js
import { sliceBActions } from "./sliceB";

builder.addCase(sliceBActions.someAction, (state, action) => {
  state.value = action.payload;
});
```

✅ Avoid mutual imports — use actions, not reducers, for communication.



### **211. What’s your reasoning for using Redux Toolkit over Context API?**

#### ✅ Detailed Explanation:

Redux Toolkit is designed for **predictable, scalable, and debuggable global state management** — whereas Context API is great for **small, localized, infrequent updates**.

The **main differences**:

| Feature      | Redux Toolkit                            | Context API                             |
| ------------ | ---------------------------------------- | --------------------------------------- |
| Designed for | Complex, scalable global state           | Simple state sharing                    |
| Performance  | Efficient via selective re-renders       | Causes re-renders on all consumers      |
| Debugging    | Redux DevTools support                   | No built-in debugging                   |
| Middleware   | Built-in (Thunk, custom middleware)      | None                                    |
| Async Logic  | Built-in support with `createAsyncThunk` | Manual with useEffect                   |
| Boilerplate  | Reduced with slices                      | Minimal but grows complex in large apps |

#### 💡 Example:

If you’re building a **shopping cart**:

* **Context API**: Fine for toggling dark mode or user theme.
* **Redux Toolkit**: Better for managing products, cart state, total cost, and async API calls to fetch products.

#### 🧠 Interview Tip:

Say — *“I prefer Redux Toolkit for medium to large apps where state logic needs to be scalable, testable, and debuggable. Context is perfect for simple, static global values.”*


### **212. What was the biggest challenge you faced while using Redux Toolkit in a project?**

#### ✅ Example Answer:

> “In my food delivery app, one challenge was managing multiple async states (loading, success, error) for product, cart, and user slices simultaneously. Initially, I faced redundant re-renders. I solved it by normalizing data, memoizing selectors using `createSelector`, and splitting large slices into smaller domain-specific ones for better scalability.”

#### 💡 Tip:

Interviewers look for your **problem-solving process**, not just the issue.


### **213. How do you explain Redux Toolkit to a non-technical person?**

#### ✅ Explanation:

> “Redux Toolkit is like a **central brain** for your app that remembers everything — who’s logged in, what’s in your cart, and what page you’re on. Instead of each part of your app managing its own memory, Redux Toolkit makes them share one organized notebook, so everything stays in sync.”

#### 💡 Example Analogy:

Imagine a **supermarket**:

* Every employee (component) notes sales in a shared system (Redux store).
* Redux Toolkit ensures all notes are structured and consistent.



### **214. What are the benefits and trade-offs of using RTK Query in production?**

#### ✅ Benefits:

* Built-in **data fetching and caching**
* Automatic **cache invalidation** and **refetching**
* Less boilerplate than `createAsyncThunk`
* Handles **loading/error states** automatically

#### ⚠️ Trade-offs:

* Slight learning curve
* Not ideal for **non-API** logic (pure UI states)
* **Heavy caching** may increase memory usage for large data
* Some **custom control** (like debouncing or batching) may require additional code

#### 💡 Example:

In a news app:

* RTK Query automatically caches and refetches headlines.
* But for local UI states (modal open/close), you’d still use `useState` or Redux slices.



### **215. How has Redux Toolkit changed your approach to state management?**

#### ✅ Explanation:

Before RTK, Redux required a lot of boilerplate — separate action types, creators, reducers.
RTK simplified everything:

* Single `createSlice` manages actions + reducers.
* Async logic is cleaner with `createAsyncThunk`.
* Debugging is easier with DevTools integration.

#### 💡 Example:

Before RTK:

```js
const ADD_TODO = "ADD_TODO";
const addTodo = (text) => ({ type: ADD_TODO, payload: text });
function todoReducer(state = [], action) {
  switch(action.type) {
    case ADD_TODO:
      return [...state, action.payload];
    default:
      return state;
  }
}
```

With RTK:

```js
const todoSlice = createSlice({
  name: 'todos',
  initialState: [],
  reducers: {
    addTodo: (state, action) => { state.push(action.payload) }
  }
});
```



### **216. If Redux Toolkit didn’t exist, how would you manage complex global state?**

#### ✅ Answer:

I’d combine:

* **Vanilla Redux** (manual setup of actions/reducers)
* **Thunk** or **Saga** for async logic
* **Reselect** for performance optimization
* Possibly **Immer** manually for immutability
* **Context API** for static global values

But RTK consolidates all these best practices into one modern package.



### **217. Can Redux Toolkit fully replace React Query? Why or why not?**

#### ✅ Explanation:

No — they serve **different purposes**.

| Use Case                   | Redux Toolkit       | React Query |
| -------------------------- | ------------------- | ----------- |
| API state                  | Yes (via RTK Query) | Yes         |
| UI state                   | Yes                 | No          |
| Caching & auto refetch     | Yes (RTK Query)     | Excellent   |
| Complex cache invalidation | Moderate            | Excellent   |
| Global store + logic       | Yes                 | No          |

#### 💡 Example:

For a **dashboard app**:

* RTK: Manage global state (auth, theme, preferences)
* React Query: Fetch frequently changing data (analytics, stats)

✅ Combined usage is common.



### **218. How do you ensure Redux store maintainability over time?**

#### ✅ Strategies:

* **Modularize slices** → one slice per feature (auth, user, products)
* Use **TypeScript** for type safety
* Keep **selectors** in separate files
* Use **naming conventions** for actions
* Write **tests** for reducers and thunks
* Avoid large monolithic slices

#### 💡 Example:

Organize structure like:

```
src/
 ├── store.js
 ├── features/
 │    ├── auth/
 │    │    ├── authSlice.js
 │    │    ├── authThunks.js
 │    │    ├── authSelectors.js
 │    ├── products/
 │    │    ├── productSlice.js
 │    │    ├── productThunks.js
```



### **219. How do you document Redux slices and actions for your team?**

#### ✅ Best Practices:

* Add **JSDoc comments** above reducers and thunks
* Maintain a **README.md** per feature folder
* Use **TypeScript interfaces** for clarity
* Create a shared **Confluence / Notion page** describing store architecture

#### 💡 Example:

```js
/**
 * Slice managing authentication flow
 * @state {object} - { user: {}, token: string, isAuthenticated: boolean }
 * @actions loginUser, logoutUser
 */
const authSlice = createSlice({
  name: 'auth',
  initialState: { user: null, token: '', isAuthenticated: false },
  reducers: {
    loginUser: (state, action) => { ... },
    logoutUser: (state) => { ... }
  }
});
```



### **220. What are the most common mistakes beginners make with Redux Toolkit?**

#### ✅ Common Mistakes:

1. ❌ Mutating state incorrectly outside reducers.
   ✅ Use Immer (RTK’s default) only *inside* reducers.
2. ❌ Storing derived data in the store.
   ✅ Compute it with selectors.
3. ❌ Fetching data repeatedly instead of caching.
   ✅ Use RTK Query or check if data exists.
4. ❌ Large slices handling unrelated logic.
   ✅ Split by feature/domain.
5. ❌ Not memoizing selectors → causes re-renders.
6. ❌ Forgetting to handle errors in thunks.
7. ❌ Using Redux for everything — even for small UI toggles.


 
