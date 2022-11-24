# class `RealType` extends `Type`

`REAL` type.
 Also known as `FLOAT`, or `DOUBLE` in some databases.

 This represents a "real" number of low precision and
 accuracy in the underlying database driver. Unlike the
 [NumericType](./NumericType), which is high precision, this
 type can suffer from rounding errors, and won't be as
 precise [NumericType](./NumericType).

 The `length` argument is the total number of bytes needed
 to store the underlying value. If `4`, then this will generally
 be a `FLOAT` or equivalent type in the underlying database driver.
 If `8`, then it will generally be a `DOUBLE` or equivalent type.
 The `scale` argument specifies the number of digits that
 are desired *after* the decimal place. A scale of `0` would
 essentially mean that you want an integer (no decimal places),
 whereas a `scale` of `2` would mean you want two decimal places.
 It is important to call out that different database drivers
 may interpret and use these values differently. <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/real-type.js#L36" target="_blank">📜</a>


**Example**:
 * ```typescript
   class Real extends Model {
     static fields = {
       real1: Types.REAL(4, 6),  // FLOAT
       real2: Types.REAL(8, 6),  // DOUBLE
       real3: Types.REAL,        // FLOAT (default)
     };
   }
   ```
**See also**: [Type](./Type)
#### **<a name="method-castToType"></a>method `RealType::castToType`(`context`: [CastToTypeContext](./Type#method-castToType)): `number` | `null` | `undefined`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/real-type.js#L98" target="_blank">📜</a>
Cast provided value to underlying type.

 This will cast the incoming value to the
 underlying type of this field, a `number`
 primitive. A `null` or `undefined`
 value will simply be returned.

 See [Type.castToType](./Type#method-castToType) for a more
 detailed description.
>
> **Arguments**:
>  * `context`: [CastToTypeContext](./Type#method-castToType)
>
> **Return value**: `number` | `null` | `undefined`
>  > Return the incoming `value`, cast to this
>  > type. `null` and `undefined` are simply
>  > returned without casting.


<br>

#### **<a name="method-constructor"></a>method `RealType::constructor`(`length`?: `number` = `4`, `scale`?: `number` = `6`): `RealType`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/real-type.js#L74" target="_blank">📜</a>
Construct a new `REAL` type.

 The `length` argument specifies the total number of
 bytes needed to store this value (default = `4`).
 The `scale` argument specifies the number of digits
 desired after the decimal place. A `scale` of `0` is valid,
 meaning you want no digits after the decimal point.
 Note that this is dependant on database driver support.
>
> **Arguments**:
>  * `length`?: `number` *(Default: `4`)*
>      > The number of bytes needed to store the value. Use `4`
>      >      to end up with a `FLOAT` on most database drivers, or
>      >      `8` for a `DOUBLE`.
>  * `scale`?: `number` *(Default: `6`)*
>      > How many digits are desired after the decimal point.
>      >      A value of `2` would allow two digits after the decimal
>      >      point. A value of `0` would allow no digits after the decimal
>      >      point, essentially turning this into an integer. This
>      >      depends on the underlying database to support it.
>
> **Return value**: `RealType`


<br>

#### **<a name="method-isValidValue"></a>method `RealType::isValidValue`(`value`: `any`): `boolean`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/real-type.js#L121" target="_blank">📜</a>
Check if the provided value is valid.

 This will check if the provided value is
 a `number` instance, and if it is finite.
 If both conditions are true, then it will
 return `true`.
>
> **Arguments**:
>  * `value`: `any`
>      > The value to check.
>
> **Return value**: `boolean`


<br>

#### **<a name="method-static-getDisplayName"></a>static method `RealType::getDisplayName`(): `string`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/real-type.js#L48" target="_blank">📜</a>
Get the "display" name for this type.

 This method is called from [Model.toString](./Model#method-toString)
 when stringifying the model for representation.
>
> **Notes**:
>   * This is also an instance method that can be called from
   an instance of the type.
>
> **Return value**: `string`
>  > Return the string value `'REAL'`


<br>

#### **<a name="method-toString"></a>method `RealType::toString`(`connection`?: [Connection](./ConnectionBase)): `string`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/real-type.js#L144" target="_blank">📜</a>
Stringify the type itself.

 If a `connection` argument is provided, then this
 will go through the connection to generate the type
 for the underlying database. If no connection is
 provided, then a "standard" SQL type will be returned
 for this type instead. The "standard" type returned
 when no `connection` is provided is `'FLOAT'`.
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



