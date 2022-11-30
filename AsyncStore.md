# namespace `AsyncStore`

import `var { Utils: { AsyncStore } } = require('mythix-orm');`

 AsyncStore utilities provide the only global
 used in mythix-orm. The global used here is an
 [AsyncLocalStorage](https://nodejs.org/docs/latest-v18.x/api/async_context.html#class-asynclocalstorage) instance used to track
 connections (and transactions) through asynchronous
 calls in the engine.

 The `node:async_hooks` module is imported inside a
 `try/catch` block, so if your Javascript engine doesn't
 support `AsyncLocalStorage`, this will fail, and silently
 fallback to running the engine with no `AsyncLocalStorage`
 support... which simply means that connection instances need
 to be manually passed around everywhere.

 **!WARNING!: Never set the `'connection'` key, or a string key
 that matches one of your model names to this `AsyncLocalStorage` context
 unless you know exactly what you are doing. These keys are reserved
 by Mythix ORM to pass connections and transactions through calls.** Any
 and all other custom keys are available for use, though it would be
 wise for you to prefix your key names, so as to avoid future name collisions
 that might occur due to newer versions of Mythix ORM.

#### **<a name="function-getContextStore"></a>function `getContextStore`(): `any`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/utils/async-store.js#L48)
Fetch the AsyncLocalStorage store.
 This calls `.getStore()` on the global
 `AsyncLocalStorage` instance.
>
> **Return value**: `any`
>  > The value from a `.getStore()` call on the global `AsyncLocalStorage` instance.
>  > This will be `undefined` if no `AsyncLocalStorage` context is in scope.


<br>

#### **<a name="function-getContextValue"></a>function `getContextValue`(`key`: `any`, `defaultValue`: `any`)** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/utils/async-store.js#L68)
Get a specific value from the global `AsyncLocalStorage` context
 by name.
>
> **Arguments**:
>  * `key`: `any`
>      > The name of the property to return. The `AsyncLocalStorage`
>      >      context internally uses a `Map` instance, so the `key` provided
>      >      can be of any type.
>  * `defaultValue`: `any`
>      > The default value to return if the key specified is not found.
>
> **Return value**: `undefined`
>  > Return the property named by `key` if one is found, otherwise
>  > return the `defaultValue` that was provided. If the global `AsyncLocalStorage` context is not
>  > in scope when this is called, then the `defaultValue` will always be
>  > returned.


<br>

#### **<a name="function-runInContext"></a>function `runInContext`(`context`: `Map` | `null`, `callback`: `Function`): `any`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/utils/async-store.js#L119)
Run an asynchronous method in the global `AsyncLocalStorage` context.

 Running a method this way will provide the method, and all calls within
 its scope the global `AsyncLocalStorage` context.
>
> **Arguments**:
>  * `context`: `Map` | `null`
>      > The context `Map` to use for the operation.
>  * `callback`: `Function`
>      > The asynchronous method to call and provide the context to.
>
> **Return value**: `any`
>  > The return value from the callback.


<br>

#### **<a name="function-setContextValue"></a>function `setContextValue`(`key`: `any`, `value`: `any`): `undefined`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/utils/async-store.js#L98)
Set a specific value on the global `AsyncLocalStorage` context
 by name. A `Map` instance is used internally, so the `key` can
 be of any type.
>
> **Notes**:
>   * The global `AsyncLocalStorage` context must be in scope for this method to work.
>
> **Arguments**:
>  * `key`: `any`
>      > The key you wish to set on the global `AsyncLocalStorage` context.
>  * `value`: `any`
>      > The value you wish to set on the global `AsyncLocalStorage` context.
>
> **Return value**: `undefined`
>  > This method returns nothing.


<br>



