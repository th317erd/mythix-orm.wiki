# class `ConnectionBase` extends `EventEmitter`

ConnectionBase is the base class that
 all connection classes should inherit from.


#### **<a name="method-getContextValue"></a>method `ConnectionBase::getContextValue`(`key`: `any`, `defaultValue`?: `any`): `any`**
Get a value from the `AsyncLocalStorage` context.

 [AsyncLocalStorage](https://nodejs.org/docs/latest-v16.x/api/async_context.html)
 is used primarily for two purposes: 1) to provide a connection to models, and 2) to
 pass a transaction connection down through the call stack. However, it can
 also be used for any "context" level values the user wishes to store.
>
> **Notes**:
>   * An `AsyncLocalStorage` context might not exist when this call is made,
   in which case this method will return `undefined`, or the `defaultValue`
   if any was provided.
>
> **Arguments**:
>  * `key`: `any`
>      > The key for the value you wish to fetch.
>      >      The underlying "context" provided by `AsyncLocalStorage`
>      >      is a `Map`, so the "key" can be any value.
>  * `defaultValue`?: `any`
>      > The default value to return if there is no current `AsyncLocalStorage`
>      >      context, or if the requested key is not found.
>
> **Return value**: `any`


<br>

#### **<a name="method-setContextValue"></a>method `ConnectionBase::setContextValue`(`key`: `any`, `value`: `any`): `any`**
Set a value onto the `AsyncLocalStorage` context.

 [AsyncLocalStorage](https://nodejs.org/docs/latest-v16.x/api/async_context.html)
 is used primarily for two purposes: 1) to provide a connection to models, and 2) to
 pass a transaction connection down through the call stack. However, it can
 also be used for any "context" level values the user wishes to store.
>
> **Notes**:
>   * An `AsyncLocalStorage` context might not exist when this call is made,
   in which case this method will do nothing, and silently return.
>
> **Arguments**:
>  * `key`: `any`
>      > The key for the value you wish to set.
>      >      The underlying "context" provided by `AsyncLocalStorage`
>      >      is a `Map`, so the "key" can be any value.
>  * `value`: `any`
>      > The value to set to the specified key.
>
> **Return value**: `any`


<br>



<br>



