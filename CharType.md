# class `CharType` extends `Type`

`CHAR` type.

 This represents a "char" type for the underlying database,
 which is a single character. <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/char-type.js#L20" target="_blank">📜</a>


**Example**:
 * ```typescript
   class Booleans extends Model {
     static fields = {
       char1: Types.CHAR,
       char2: new Types.CharType(),
     };
   }
   ```
**See also**: [Type](./Type)
#### **<a name="method-castToType"></a>method `CharType::castToType`(`context`: [CastToTypeContext](./Type#method-castToType)): `string` | `null` | `undefined`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/char-type.js#L56" target="_blank">📜</a>
Cast provided value to underlying type.

 This will cast the incoming value to the
 underlying type of this field, a `string`
 primitive with a length of one character.
 If the provided value is not a `string` or
 a `String`, or if the string provided has
 a character length greater than one, then
 an exception will be thrown.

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

#### **<a name="method-isValidValue"></a>method `CharType::isValidValue`(`value`: `any`): `boolean`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/char-type.js#L78" target="_blank">📜</a>
Check if the provided value is valid.

 This will check if the provided value is
 a `string` or a `String` with a length
 of one character. If it is, then this will
 return `true`, otherwise it will return `false`.
>
> **Arguments**:
>  * `value`: `any`
>      > The value to check.
>
> **Return value**: `boolean`


<br>

#### **<a name="method-static-getDisplayName"></a>static method `CharType::getDisplayName`(): `string`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/char-type.js#L32" target="_blank">📜</a>
Get the "display" name for this type.

 This method is called from [Model.toString](./Model#method-toString)
 when stringifying the model for representation.
>
> **Notes**:
>   * This is also an instance method that can be called from
   an instance of the type.
>
> **Return value**: `string`
>  > Return the string value `'CHAR'`


<br>

#### **<a name="method-toString"></a>method `CharType::toString`(`connection`?: [Connection](./ConnectionBase)): `string`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/char-type.js#L101" target="_blank">📜</a>
Stringify the type itself.

 If a `connection` argument is provided, then this
 will go through the connection to generate the type
 for the underlying database. If no connection is
 provided, then a "standard" SQL type will be returned
 for this type instead. The "standard" type returned
 when no `connection` is provided is `'CHAR'`.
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



