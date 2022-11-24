# class `BigIntType` extends `Type`

`BIGINT` type.

 This represents a "big integer", or a 64+ bit integer
 in any underlying database.

 By default, `BIGINT` will use the `number` primitive
 to store values in JavaScript client-side. This
 choice was made because the `number` primitive is
 more commonly dealt with, and its max storage
 capacity is the number `9,007,199,254,740,991`, which
 is generally far above and beyond what most databases
 will ever reach. However, you can pass the
 `{ strict: true }` argument to the constructor when
 defining the type, and in this case it will instead
 use JavaScript's [BigInt](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/BigInt)
 type to store this value client-side. <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/bigint-type.js#L49" target="_blank">📜</a>


**Example**:
 * ```typescript
   class Numbers extends Model {
     static fields = {
       number1: Types.BIGINT(8, { strict: true }),
       number2: new Types.BigIntType(8, { strict: true }),
       autoIncrementing: {
         type: Types.BIGINT,
         defaultValue: Types.BIGINT.Default.AUTO_INCREMENT,
       },
     };
   }
   ```
**Notes**:
  * SQLite currently doesn't support 64bit auto-incrementing
   IDs (except on the primary key itself). For this reason,
   Mythix ORM supports emulation of BIGINT auto-incrementing
   IDs in its [mythix-orm-sqlite](https://www.npmjs.com/package/mythix-orm-sqlite)
   driver. You can read more about it in the documentation.
**See also**: [Type](./Type)
#### **<a name="property-Default"></a>property `BigIntType::Default`: `object` = `{ AUTO_INCREMENT }`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/bigint-type.js#L50" target="_blank">📜</a>
`AUTO_INCREMENT` is a method that can be used as the `defaultValue` of a [Field](./Field)
     to have this field auto-increment in the underlying database.


<br>

#### **<a name="method-castToType"></a>method `BigIntType::castToType`(`context`: [CastToTypeContext](./Type#method-castToType)): `number` | `BigInt` | `null` | `undefined`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/bigint-type.js#L130" target="_blank">📜</a>
Cast provided value to underlying type.

 This will cast the incoming value to the
 underlying type of this field, either a
 `number` primitive, or a `BigInt` if in
 "strict" mode. A `null` or `undefined`
 value will simply be returned.

 See [Type.castToType](./Type#method-castToType) for a more
 detailed description.
>
> **Arguments**:
>  * `context`: [CastToTypeContext](./Type#method-castToType)
>
> **Return value**: `number` | `BigInt` | `null` | `undefined`
>  > Return the incoming `value`, cast to this
>  > type. `null` and `undefined` are simply
>  > returned without casting.


<br>

#### **<a name="method-constructor"></a>method `BigIntType::constructor`(`length`?: `number` = `8`, `options`?: `object`): `BigIntType`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/bigint-type.js#L95" target="_blank">📜</a>
Construct a new `BIGINT` type.

 The `length` argument--as on all
 integer types in Mythix ORM--specifies
 the number of bytes to use for this type
 in the database. Each underlying database
 driver will interpret this value in a way that
 makes sense to the database.

 The "options" argument can be used to specify
 if this BIGINT type should be in "strict" mode.
 "strict" mode simply means that the client-side
 storage for the field's value (in JavaScript)
 will actually be a [BigInt](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/BigInt) type.
 By default, the underlying field value is stored
 as a `number` primitive.
>
> **Arguments**:
>  * `length`?: `number` *(Default: `8`)*
>      > How many bytes to use in the underlying database to store the value.
>  * `options`?: `object`
>      > Only possible option is `{ strict: true }`, which will change the
>      >      underlying field to use [BigInt](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/BigInt)
>      >      for value storage.
>
> **Return value**: `BigIntType`


<br>

#### **<a name="method-isValidValue"></a>method `BigIntType::isValidValue`(`value`: `any`): `boolean`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/bigint-type.js#L153" target="_blank">📜</a>
Check if the provided value is valid.

 This will check if the provided value is
 a `number` or a BigInt instance, and if
 it is finite. If both conditions are true,
 then it will return `true`.
>
> **Arguments**:
>  * `value`: `any`
>      > The value to check.
>
> **Return value**: `boolean`


<br>

#### **<a name="method-static-getDisplayName"></a>static method `BigIntType::getDisplayName`(): `string`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/bigint-type.js#L65" target="_blank">📜</a>
Get the "display" name for this type.

 This method is called from [Model.toString](./Model#method-toString)
 when stringifying the model for representation.
>
> **Notes**:
>   * This is also an instance method that can be called from
   an instance of the type.
>
> **Return value**: `string`
>  > Return the string value `'BIGINT'`


<br>

#### **<a name="method-toString"></a>method `BigIntType::toString`(`connection`?: [Connection](./ConnectionBase)): `string`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/bigint-type.js#L178" target="_blank">📜</a>
Stringify the type itself.

 If a `connection` argument is provided, then this
 will go through the connection to generate the type
 for the underlying database. If no connection is
 provided, then a "standard" SQL type will be returned
 for this type instead. The "standard" type returned
 when no `connection` is provided is `'BIGINT'` or
 `'BIGINT(${this.length})'` if a `length` is provided to
 the type.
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



