# class `BlobType` extends `Type` [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/blob-type.js#L26)

`BLOB` type.

 This represents a "blob", or random binary data.

 BlobType expects that the value you provide to the
 field will be a `Buffer` instance. If it isn't it
 will throw an error when `castToType` is called.
 `null` and `undefined` are also acceptable values
 for a BlobType field.


**Example**:
 * ```typescript
   class Blobs extends Model {
     static fields = {
       blob1: Types.BLOB(1024),
       blob2: new Types.BlobType(1024),
     };
   }
   ```

**See also**: [Type](./Type)

### **<a id="method-castToType"></a>method `BlobType::castToType`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`context`: [CastToTypeContext](./Type#user-content-method-castToType),<br>): `Buffer` | `null` | `undefined`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/blob-type.js#L78)
Cast provided value to underlying type.

 Unlike most type casters, this doesn't
 do any casting. You must provide either
 a `Buffer`, `null`, or `undefined` as
 the value to your blob field. If any
 other type of value is provided then
 an exception will be thrown.

 See [Type.castToType](./Type#user-content-method-castToType) for a more
 detailed description.

 **Arguments**:
  * `context`: [CastToTypeContext](./Type#user-content-method-castToType)

 **Return value**: `Buffer` | `null` | `undefined`

   Return the incoming `value`, cast to this
   type. `null` and `undefined` are simply
   returned without casting.


<br>

### **<a id="method-constructor"></a>method `BlobType::constructor`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`length`?: `number`,<br>): `BlobType`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/blob-type.js#L53)
Construct a new `BLOB` type.

 The `length` argument is the number
 of bytes to use in the database to
 store the data.

 **Arguments**:
  * `length`?: `number`

       How many bytes to use in the underlying database to store the value.

 **Return value**: `BlobType`


<br>

### **<a id="method-isValidValue"></a>method `BlobType::isValidValue`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`value`: `any`,<br>): `boolean`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/blob-type.js#L99)
Check if the provided value is valid.

 This will check if the provided value is
 a `Buffer`. If it is, it will return `true`,
 otherwise it will return `false`.

 **Arguments**:
  * `value`: `any`

       The value to check.

 **Return value**: `boolean`


<br>

### **<a id="method-static-getDisplayName"></a>static method `BlobType::getDisplayName`(): `string`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/blob-type.js#L38)
Get the "display" name for this type.

 This method is called from [Model.toString](./Model#user-content-method-toString)
 when stringifying the model for representation.

 **Notes**:
   * This is also an instance method that can be called from
   an instance of the type.

 **Return value**: `string`

   Return the string value `'BLOB'`


<br>

### **<a id="method-toString"></a>method `BlobType::toString`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`connection`?: [Connection](./ConnectionBase),<br>): `string`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/blob-type.js#L122)
Stringify the type itself.

 If a `connection` argument is provided, then this
 will go through the connection to generate the type
 for the underlying database. If no connection is
 provided, then a "standard" SQL type will be returned
 for this type instead. The "standard" type returned
 when no `connection` is provided is `'BLOB'`.

 **Arguments**:
  * `connection`?: [Connection](./ConnectionBase)

       An optional connection. If provided, send this
            type through [Type.toConnectionType](./Type#user-content-method-toConnectionType)
            to have the connection itself generate the underlying
            type for the database. If `connection` is not provided,
            then this will simply return a "standard" generic matching
            SQL type.

 **Return value**: `string`


<br>



<br>



