# class `ForeignKeyType` extends `Type`

`FOREIGN_KEY` type.

 This represents a foreign key to another column. It takes
 on the type of the column it points to. For example, if it
 points to an INTEGER column, then it will also be the same
 type of integer.

 Foreign keys are one of the ways Mythix ORM knows that models
 are related, along with the [ModelType](./ModelType) and [ModelsType](./ModelsType) virtual types.
 The "target" field must be a fully qualified field name. A
 fully qualified field name is a name that is also prefixed by
 the model that owns it. For example, `'User:firstName'` would
 be a fully qualified field name, but `'firstName'` would not be.

 Client-side storage for this field will be backed by
 the same type as the field the foreign key targets. <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/foreign-key-type.js#L47" target="_blank">📜</a>


**Example**:
 * ```typescript
   class Role extends Model {
     static fields = {
       userID: {
         type: Types.FOREIGN_KEY('User:id', {
           onDelete: 'CASCADE',
           onUpdate: 'CASCADE',
         }),
         allowNull: false,
       },
       roleMetaID: {
         type: Types.FOREIGN_KEY({
           modelName: 'RoleMeta',
           fieldName: 'id',
           onDelete: 'CASCADE',
           onUpdate: 'CASCADE',
         }),
         allowNull: false,
       },
     };
   }
   ```
**See also**: [Type](./Type)
#### **<a name="method-castToType"></a>method `ForeignKeyType::castToType`(`context`: [CastToTypeContext](./Type#method-castToType)): `any`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/foreign-key-type.js#L176" target="_blank">📜</a>
Cast provided value to underlying type.

 This will cast the incoming value to the
 underlying type of this field, which is
 the type of the field that it targets.

 See [Type.castToType](./Type#method-castToType) for a more
 detailed description.
>
> **Arguments**:
>  * `context`: [CastToTypeContext](./Type#method-castToType)
>
> **Return value**: `any`
>  > Return the incoming `value`, cast to this
>  > type. `null` and `undefined` are simply
>  > returned without casting.


<br>

#### **<a name="method-constructor"></a>method `ForeignKeyType::constructor`(`fullyQualifiedName`: `string` | `object`, `options`?: `object`): `ForeignKeyType`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/foreign-key-type.js#L128" target="_blank">📜</a>
Construct a new `ForeignKeyType` type.

 This constructor has two call patterns.
 First, it can be called the shorthand way
 with a string (a fully qualified field name)
 as the first argument, and the field `options`
 as the second argument. Or, you can simply pass
 a single `options` argument, that must contain
 a `modelName` and `fieldName` property that are
 strings.
>
> **Interface**:
>  * ```typescript
>    interface ForeignKeyTypeOptions {
>      // A direct field from a model, used for the target field
>      // directly. i.e. `Field: User.fields.id`.
>      // If this is present and valid then it
>      // will supersede the `modelName` and `fieldName`
>      // properties.
>      Field?: Field;
> 
>      // The model name that owns the target field
>      modelName?: string;
> 
>      // The field name of the target field on the
>      // target `modelName`.
>      fieldName?: string;
> 
>      // onDelete specifies what action to take when
>      // a row in the target table is deleted.
>      onDelete?: 'CASCADE' | 'SET NULL' | 'NO ACTION' | 'SET DEFAULT' | 'RESTRICT'
> 
>      // onUpdate specifies what action to take when
>      // a row in the target table is updated
>      // (specifically the target column).
>      onUpdate?: 'CASCADE' | 'SET NULL' | 'NO ACTION' | 'SET DEFAULT' | 'RESTRICT'
>    }
>    ```
>
> **Arguments**:
>  * `fullyQualifiedName`: `string` | `object`
>      > 1) The fully qualified name of the target field as
>      >      a string (i.e. `'User:id'`), optionally followed
>      >      an `options` argument, or 2) the one and only
>      >      `options` argument requiring `modelName` and
>      >      `fieldName` properties.
>  * `options`?: `object`
>      > If `fullyQualifiedName` is defined as a string, then
>      >      this will be the options to the field.
>
> **Return value**: `ForeignKeyType`
>  > A new instance of the `ForeignKeyType` type.


<br>

#### **<a name="method-getOptions"></a>method `ForeignKeyType::getOptions`(): `object`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/foreign-key-type.js#L339" target="_blank">📜</a>
Get the options that were passed to the
 `ForeignKeyType` on creation.
>
> **Return value**: `object`
>  > The options object that was given to the field.


<br>

#### **<a name="method-getTargetField"></a>method `ForeignKeyType::getTargetField`(`connection`?: [Connection](./ConnectionBase)): [Field](./Field)** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/foreign-key-type.js#L401" target="_blank">📜</a>
Fetch the target field. You can always access
 the owning model via the `field.Model` property
 on the field.
>
> **Notes**:
>   * If this is called before any model has been initialized,
   or before a connection has been bound to your models, then
   you **must** provide a `connection` or this method will fail.
>
> **Arguments**:
>  * `connection`?: [Connection](./ConnectionBase)
>      > A database connection, which will be used to fiend the
>      >      target field.
>
> **Return value**: [Field](./Field)
>  > The target field from the target model.


<br>

#### **<a name="method-getTargetFieldName"></a>method `ForeignKeyType::getTargetFieldName`(`connection`?: [Connection](./ConnectionBase)): `string`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/foreign-key-type.js#L422" target="_blank">📜</a>
Fetch the target field's name.
>
> **Notes**:
>   * If this is called before any model has been initialized,
   or before a connection has been bound to your models, then
   you **must** provide a `connection` or this method will fail.
>
> **Arguments**:
>  * `connection`?: [Connection](./ConnectionBase)
>      > A database connection, which will be used to fiend the
>      >      target field.
>
> **Return value**: `string`
>  > The target field's name.


<br>

#### **<a name="method-getTargetModel"></a>method `ForeignKeyType::getTargetModel`(`connection`?: [Connection](./ConnectionBase)): `ModelClass`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/foreign-key-type.js#L358" target="_blank">📜</a>
Fetch the target model, which is the model
 owning the target field.
>
> **Notes**:
>   * If this is called before any model has been initialized,
   or before a connection has been bound to your models, then
   you **must** provide a `connection` or this method will fail.
>
> **Arguments**:
>  * `connection`?: [Connection](./ConnectionBase)
>      > A database connection, which will be used to fiend the
>      >      target field and owning model.
>
> **Return value**: `ModelClass`
>  > The target field's owning model.


<br>

#### **<a name="method-getTargetModelName"></a>method `ForeignKeyType::getTargetModelName`(`connection`?: [Connection](./ConnectionBase)): `string`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/foreign-key-type.js#L380" target="_blank">📜</a>
Fetch the name of target model, which is the model
 owning the target field.
>
> **Notes**:
>   * If this is called before any model has been initialized,
   or before a connection has been bound to your models, then
   you **must** provide a `connection` or this method will fail.
>
> **Arguments**:
>  * `connection`?: [Connection](./ConnectionBase)
>      > A database connection, which will be used to fiend the
>      >      target field and owning model.
>
> **Return value**: `string`
>  > The target field's owning model name.


<br>

#### **<a name="method-initialize"></a>method `ForeignKeyType::initialize`(`connection`: [Connection](./ConnectionBase), `self`: `Model`): `undefined`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/foreign-key-type.js#L304" target="_blank">📜</a>
Initialize a model instance against this type.

 Initialize is called whenever a model instance is
 created. Note that the type instance is shared
 across all model instances. `initialize` is still
 called for every model instance that is created however,
 because the type class can modify the model it
 exists on. For example, the [ModelType](./ModelType) and [ModelsType](./ModelsType) types
 inject custom relational methods onto each model instance.

 This specific `initialize` for the `ForeignKeyType`
 only runs once however. The first owning model instance
 that is created will call this method, and at that point
 the target field will be looked up and found. After this
 first lookup, the target field will be cached for all
 future model instances of the same type.
>
> **Arguments**:
>  * `connection`: [Connection](./ConnectionBase)
>      > The database connection of the calling model instance.
>  * `self`: `Model`
>      > The actual model instance that is calling this method.
>
> **Return value**: `undefined`


<br>

#### **<a name="method-isValidValue"></a>method `ForeignKeyType::isValidValue`(`value`: `any`): `boolean`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/foreign-key-type.js#L210" target="_blank">📜</a>
Check if the provided value is valid.

 This will check if the provided value valid.
 It does so by calling the `isValidValue` of
 the type that it inherits from its target
 field.
>
> **Arguments**:
>  * `value`: `any`
>      > The value to check.
>
> **Return value**: `boolean`


<br>

#### **<a name="method-parseOptionsAndCheckForErrors"></a>method `ForeignKeyType::parseOptionsAndCheckForErrors`(`SourceModel`: `ModelClass`, `sourceField`, `connection`: [Connection](./ConnectionBase)): `{ Model: ModelClass, Field: Field }`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/foreign-key-type.js#L235" target="_blank">📜</a>
This is called when the field is first initialized on
 any model instance. It will verify the options provided
 to the field, and ensure that it can find the target
 field requested. If it can't find the target field
 requested for any reason, then it will throw an exception.
>
> **Arguments**:
>  * `SourceModel`: `ModelClass`
>      > The source model (model owning this foreign key field).
>  * `sourceField`
>      > The source field (the field containing this foreign key type).
>  * `connection`: [Connection](./ConnectionBase)
>      > The database connection. This is needed to fetch the target
>      >      field and model.
>
> **Return value**: `{ Model: ModelClass, Field: Field }`
>  > Return the target model and field.


<br>

#### **<a name="method-static-getDisplayName"></a>static method `ForeignKeyType::getDisplayName`(): `string`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/foreign-key-type.js#L74" target="_blank">📜</a>
Get the "display" name for this type.

 This method is called from [Model.toString](./Model#method-toString)
 when stringifying the model for representation.
>
> **Notes**:
>   * This is also an instance method that can be called from
   an instance of the type.
>
> **Return value**: `string`
>  > Return the string value `'FOREIGN_KEY'`


<br>

#### **<a name="method-static-isForeignKey"></a>static method `ForeignKeyType::isForeignKey`(): `boolean`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/foreign-key-type.js#L59" target="_blank">📜</a>
Check if this is a foreign key type.

 There are multiple different "type checking"
 static methods that exist for all field types.
 This is one of them. It checks if the type
 class is a foreign key type. This returns
 `true` for `FOREIGN_KEY`.
>
> **Return value**: `boolean`
>  > Return `true`, as the `FOREIGN_KEY` type is a
>  > foreign key field.


<br>

#### **<a name="method-toString"></a>method `ForeignKeyType::toString`(`connection`?: [Connection](./ConnectionBase)): `string`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/foreign-key-type.js#L457" target="_blank">📜</a>
Stringify the type itself. **This will be
 the type of the target field**.

 If a `connection` argument is provided, then this
 will go through the connection to generate the type
 for the underlying database. If no connection is
 provided, then a "standard" SQL type will be returned
 for target field type instead.
>
> **Arguments**:
>  * `connection`?: [Connection](./ConnectionBase)
>      > An optional connection. If provided, send this
>      >      type through [Type.toConnectionType](./Type#method-toConnectionType)
>      >      to have the connection itself generate the underlying
>      >      type for the database. If `connection` is not provided,
>      >      then this will simply return a "standard" generic matching
>      >      SQL type of the target field type.
>
> **Return value**: `string`


<br>



<br>



