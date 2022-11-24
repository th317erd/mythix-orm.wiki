# class `TextType` extends `Type`

`TEXT` type.

 This represents a "text" of any size for the
 underlying database driver, usually a "TEXT" type.

 If no "length" is specified when you create the type,
 then a default length of `65565` is assumed.

 In most databases, a "TEXT" type is used for storing
 large text blobs. Most databases will store this type
 outside of the engine in a separate file space, and
 so this type can be a little slower than other types,
 however the tradeoff is that you can store a large
 amount of text. <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/text-type.js#L33" target="_blank">📜</a>


**Example**:
 * ```typescript
   class TextBlobs extends Model {
     static fields = {
       text1: Types.TEXT(65535),
       text2: Types.TEXT, // default length = 65535
       text3: new Types.TextType(65535),
     };
   }
   ```
**See also**: [Type](./Type)
#### **<a name="method-castToType"></a>method `TextType::castToType`(`context`: [CastToTypeContext](./Type#method-castToType)): `string` | `null` | `undefined`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/text-type.js#L83" target="_blank">📜</a>
Cast provided value to underlying type.

 This will cast the incoming value to the
 underlying type of this field, a `string`
 primitive. A `null` or `undefined`
 value will simply be returned.

 See [Type.castToType](./Type#method-castToType) for a more
 detailed description.
>
> **Arguments**:
>  * `context`: [CastToTypeContext](./Type#method-castToType)
>
> **Return value**: `string` | `null` | `undefined`
>  > Return the incoming `value`, cast to this
>  > type. `null` and `undefined` are simply
>  > returned without casting.


<br>

#### **<a name="method-constructor"></a>method `TextType::constructor`(`length`?: `number`): `StringType`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/text-type.js#L60" target="_blank">📜</a>
Construct a new `TEXT` type.

 The `length` argument specifies
 the number of characters to use for
 this string in the database.
>
> **Arguments**:
>  * `length`?: `number`
>      > How many characters to use in the underlying database to store the value.
>
> **Return value**: `StringType`


<br>

#### **<a name="method-isValidValue"></a>method `TextType::isValidValue`(`value`: `any`): `boolean`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/text-type.js#L102" target="_blank">📜</a>
Check if the provided value is valid.

 This will check if the provided value is
 a `string` (or `String`) instance.
 Both an empty string, and a string that is nothing
 except whitespace are considered "valid".
>
> **Arguments**:
>  * `value`: `any`
>      > The value to check.
>
> **Return value**: `boolean`


<br>

#### **<a name="method-static-getDisplayName"></a>static method `TextType::getDisplayName`(): `string`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/text-type.js#L45" target="_blank">📜</a>
Get the "display" name for this type.

 This method is called from [Model.toString](./Model#method-toString)
 when stringifying the model for representation.
>
> **Notes**:
>   * This is also an instance method that can be called from
   an instance of the type.
>
> **Return value**: `string`
>  > Return the string value `'TEXT'`


<br>

#### **<a name="method-toString"></a>method `TextType::toString`(`connection`?: [Connection](./ConnectionBase)): `string`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/text-type.js#L125" target="_blank">📜</a>
Stringify the type itself.

 If a `connection` argument is provided, then this
 will go through the connection to generate the type
 for the underlying database. If no connection is
 provided, then a "standard" SQL type will be returned
 for this type instead. The "standard" type returned
 when no `connection` is provided is `'TEXT'`.
>
> **Arguments**:
>  * `connection`?: [Connection](./ConnectionBase)
>      > An optional connection. If provided, send this
>      >      type through [Type.toConnectionType](./Type#method-toConnectionType)
>      >      to have the connection itself generate the underlying
>      >      type for the database. If `connection` is not provided,
>      >      then this will simply return a "standard" generic matching
>      >      SQL type.
>
> **Return value**: `string`


<br>



<br>



