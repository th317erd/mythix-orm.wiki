# class `IntegerType` extends `Type`

`INTEGER` type.

 This represents an "integer" of any size (less than 64bits)
 for the underlying database driver.

 The `INTEGER` type is used for specifying all integer types.
 Its `length` argument is used to specify the number of bytes
 used in the backing storage of the field value. Each database
 driver will interpret this `length` differently. For example,
 a MySQL driver may choose to use a `TINYINT`, `SMALLINT`, a
 `MEDIUMINT` based on the number of bytes specified. <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/integer-type.js#L38" target="_blank">📜</a>


**Example**:
 * ```typescript
   class Integers extends Model {
     static fields = {
       integer1: Types.INTEGER(4),
       integer2: Types.INTEGER,
       integer3: new Types.BigIntType(1),
       autoIncrementing: {
         type: Types.INTEGER,
         defaultValue: Types.INTEGER.Default.AUTO_INCREMENT,
       },
     };
   }
   ```
**See also**: [Type](./Type)
#### **<a name="property-Default"></a>property `IntegerType::Default`: `object` = `{ AUTO_INCREMENT }`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/integer-type.js#L39" target="_blank">📜</a>
`AUTO_INCREMENT` is a method that can be used as the `defaultValue` of a [Field](./Field)
     to have this field auto-increment in the underlying database.


<br>

#### **<a name="method-castToType"></a>method `IntegerType::castToType`(`context`: [CastToTypeContext](./Type#method-castToType)): `number` | `null` | `undefined`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/integer-type.js#L97" target="_blank">📜</a>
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

#### **<a name="method-constructor"></a>method `IntegerType::constructor`(`length`?: `number`): `IntegerType`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/integer-type.js#L74" target="_blank">📜</a>
Construct a new `BIGINT` type.

 The `length` argument--as on all
 integer types in Mythix ORM--specifies
 the number of bytes to use for this type
 in the database. Each underlying database
 driver will interpret this value in a way that
 makes sense to the database.
>
> **Arguments**:
>  * `length`?: `number`
>      > How many bytes to use in the underlying database to store the value.
>      >      Depending on the database driver, a length of `0` may be interpreted
>      >      as a single bit.
>
> **Return value**: `IntegerType`


<br>

#### **<a name="method-isValidValue"></a>method `IntegerType::isValidValue`(`value`: `any`): `boolean`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/integer-type.js#L120" target="_blank">📜</a>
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

#### **<a name="method-static-getDisplayName"></a>static method `IntegerType::getDisplayName`(): `string`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/integer-type.js#L54" target="_blank">📜</a>
Get the "display" name for this type.

 This method is called from [Model.toString](./Model#method-toString)
 when stringifying the model for representation.
>
> **Notes**:
>   * This is also an instance method that can be called from
   an instance of the type.
>
> **Return value**: `string`
>  > Return the string value `'INTEGER'`


<br>

#### **<a name="method-toString"></a>method `IntegerType::toString`(`connection`?: [Connection](./ConnectionBase)): `string`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/integer-type.js#L143" target="_blank">📜</a>
Stringify the type itself.

 If a `connection` argument is provided, then this
 will go through the connection to generate the type
 for the underlying database. If no connection is
 provided, then a "standard" SQL type will be returned
 for this type instead. The "standard" type returned
 when no `connection` is provided is `'INTEGER'`.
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



