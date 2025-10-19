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

 
