# class `Type`

Base type class for all other field types. <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/type.js#L6" target="_blank">📜</a>


#### **<a name="property-_isMythixFieldType"></a>static property `Type::_isMythixFieldType`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/type.js#L15" target="_blank">📜</a>



<br>

#### **<a name="property-clone"></a>static property `Type::clone`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/type.js#L17" target="_blank">📜</a>



<br>

#### **<a name="method-castToType"></a>method `Type::castToType`(`context`: `CastToTypeContext`): `any`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/type.js#L236" target="_blank">📜</a>
Cast a value to the underlying field type.

 This method is implemented differently for
 every field type. Its job is to cast any
 value provided to the type. For many types,
 if a `null` or `undefined` value is provided,
 then that value will simply be returned.
>
> **Interface**:
>  * ```typescript
>    interface CastToTypeContext {
>      connection: Connection;  // The connection of the model.
>      field: Field;            // The field descriptor that has this type.
>      Model: class Model;      // The parent Model class of the field.
>      self: Model;             // The model instance.
>      value: any;              // The value that should be cast.
>    };
>    ```
>
> **Arguments**:
>  * `context`: `CastToTypeContext`
>      > The "context" passed to `castToType`. This contains
>      >      all that any type should need to cast a value.
>
> **Return value**: `any`


<br>

#### **<a name="method-initialize"></a>method `Type::initialize`(`connection`: [Connection](./ConnectionBase), `self`: `Model`): `undefined`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/type.js#L258" target="_blank">📜</a>
Initialize a model instance against this type.

 Initialize is called whenever a model instance is
 created. Note that the type instance is shared
 across all model instances. `initialize` is still
 called for every model instance that is created however,
 because the type class can modify the model it
 exists on. For example, the [ModelType](./ModelType) and [ModelsType](./ModelsType) types
 inject custom relational methods onto each model instance.
>
> **Arguments**:
>  * `connection`: [Connection](./ConnectionBase)
>      > The database connection of the calling model instance.
>  * `self`: `Model`
>      > The actual model instance that is calling this method.
>
> **Return value**: `undefined`


<br>

#### **<a name="method-toConnectionType"></a>method `Type::toConnectionType`(`connection`: [Connection](./ConnectionBase), `options`?: `object`): `string`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/type.js#L301" target="_blank">📜</a>
Convert this type to the underlying type
 of the database driver.

 This is generally called by a `QueryGenerator`
 instance to convert the field's type to the
 underlying type of the database. If a `connection`
 argument is provided, then it will proxy the
 call to [Connection.typeToString](./ConnectionBase#method-typeToString).
 If no `connection` argument is provided, then
 it will simply return the "common" SQL string
 representation for this type.
>
> **Arguments**:
>  * `connection`: [Connection](./ConnectionBase)
>      > The database driver connection this type
>      >      is being converted to.
>  * `options`?: `object`
>      > Any options to pass through with the type
>      >      conversion. This options object will be
>      >      passed to the [Connection.typeToString](./ConnectionBase#method-typeToString)
>      >      call.
>
> **Return value**: `string`
>  > A string type representing the underlying
>  > database driver type, or the "common" SQL
>  > type if not `connection` is provided.


<br>



<br>



