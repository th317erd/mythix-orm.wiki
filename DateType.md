# class `DateType` extends `Type` [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/date-type.js#L49)

`DATE` type.

 This represents a "date", a date without time
 in the underlying database.

 Client-side storage for this field will be backed by
 a Luxon [DateTime](https://moment.github.io/luxon/#/) instance.

 You can optionally provide a `format` argument when constructing
 this type. **This is a client-side format only**. It doesn't
 specify the format for storing the value in the database. Instead
 it is used to parse provided date strings, and when serializing the
 field (for example via [Model.toJSON](./Model#user-content-method-toJSON)).


**Example**:
 * ```typescript
   class Dates extends Model {
     static fields = {
       date1: Types.DATE('yyyy-MM-dd'),
       date2: new Types.DateType(),
     };
   }
   ```
**Notes**:
  * A `BigInt` timestamp is used to store the date
   in the underlying database.

**See also**: [Type](./Type)

### **<a name="property-Default"></a>property `DateType::Default`: `object` = `{ NOW }`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/date-type.js#L50)
`NOW` is a method that can be used as the `defaultValue` of a [Field](./Field)
     to have this field use "NOW" time. There are a number of different ways
     to use this `defaultValue` method. If you use just `Types.DATE.Default.NOW`,
     then it will use the underlying databases 'NOW' function, setting the field
     to remote database time. Available also are the following:<br>
     1. `Types.DATE.Default.NOW` = Remote database 'NOW' time, set on insert only.<br>
     2. `Types.DATE.Default.NOW.UPDATE` = Remote database 'NOW' time, set on insert and update.<br>
     3. `Types.DATE.Default.NOW.LOCAL` = Local (client-side) 'NOW' time, set on insert only.<br>
     4. `Types.DATE.Default.NOW.LOCAL.UPDATE` = Local (client-side) 'NOW' time, set on insert and update.<br>
     *Note: It is highly recommended that you **do not** use `LOCAL` time unless you know exactly what you are doing, as clock-drift between machines may become an issue.*


<br>

### **<a id="method-castToType"></a>method `DateType::castToType`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`context`: [CastToTypeContext](./Type#user-content-method-castToType),<br>): `DateTime` | `null` | `undefined`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/date-type.js#L117)
Cast provided value to underlying type.

 This will cast the incoming value to the
 underlying type of this field, a Luxon [DateTime](https://moment.github.io/luxon/#/)
 instance. If the provided value results in
 an invalid date, then an exception will be thrown.
 Once a valid Luxon [DateTime](https://moment.github.io/luxon/#/) instance
 is constructed from the value provided,
 `dateTime.startOf('day')` is returned, forcing
 this `DATE` type to zero its time (start at the
 beginning of the date specified).

 See [Type.castToType](./Type#user-content-method-castToType) for a more
 detailed description.

 **Arguments**:
  * `context`: [CastToTypeContext](./Type#user-content-method-castToType)

 **Return value**: `DateTime` | `null` | `undefined`

   Return the incoming `value`, cast to this
   type. `null` and `undefined` are simply
   returned without casting.


<br>

### **<a id="method-constructor"></a>method `DateType::constructor`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`format`?: `string`,<br>): `DateType`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/date-type.js#L89)
Construct a new `DATE` type.

 The `format` argument will specify the
 date format for this field. See the Luxon
 [DateTime](https://moment.github.io/luxon/#/formatting?id=table-of-tokens) docs
 for a reference on this format.

 This format **is not** the format that will be used
 to store the `DATE` field in the database. Instead, this
 is a client-side only format, to define how to parse
 provided date strings, and to format on serialize
 when calling [Model.toJSON](./Model#user-content-method-toJSON).

 **Arguments**:
  * `format`?: `string`

       Specify the client-side formatting for this date field.
            This will be used for parsing date strings, and for serializing
            the field.

 **Return value**: `DateType`


<br>

### **<a id="method-deserialize"></a>method `DateType::deserialize`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`value`: `DateTime` | `Date` | `string` | `number` | `BigInt` | `null` | `undefined`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`connection`?: [Connection](./ConnectionBase),<br>): `DateTime`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/date-type.js#L248)
Deserialize the field value.

 This method is used to deserialize a provided
 field value. If the value provided is a `DateTime`
 instance, then simply return it. Otherwise,
 if a string is provided, convert it to a `DateTime`
 instance, using the `format` provided (if any).

 The `connection` argument is not used by this
 method, but is provided if the user wishes to
 overload this method.

 If `null` or `undefined` are provided as a value
 then that value will simply be returned as-is.

 **Notes**:
   * This method is called by `castToType` to cast
   incoming values into `DateTime` instances.

 **Arguments**:
  * `value`: `DateTime` | `Date` | `string` | `number` | `BigInt` | `null` | `undefined`

       The value to deserialize.
  * `connection`?: [Connection](./ConnectionBase)

       An optional connection that might be provided
            depending on how and where this method is called from.
            This method does nothing with the `connection`. It is
            simply provided for if the user wishes to overload this
            method.

 **Return value**: `DateTime`


<br>

### **<a id="method-isValidValue"></a>method `DateType::isValidValue`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`value`: `any`,<br>): `boolean`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/date-type.js#L143)
Check if the provided value is valid.

 This will check if the provided value is
 a valid date. It does so by calling
 `DateTime.isValid`. If this check
 results in `true`, then this method will
 return `true`, otherwise it will return `false`.

 See the Luxon [DateTime](https://moment.github.io/luxon/#/) library documentation for more information.

 **Arguments**:
  * `value`: `any`

       The value to check.

 **Return value**: `boolean`


<br>

### **<a id="method-serialize"></a>method `DateType::serialize`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`value`: `DateTime`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`connection`?: [Connection](./ConnectionBase),<br>): `string` | `null` | `undefined`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/date-type.js#L200)
Serialize the field value.

 This will be called whenever the field's value
 needs to be serialized. If a `connection` argument
 is provided, then this method will assume that the
 connection is serializing it for storage in the database.
 In this case, [Connection.convertDateToDBTime](./ConnectionBase#user-content-method-convertDateToDBTime) is
 called and provided the `value` for the connection to turn
 the date into a proper value for the underlying database.

 If no `connection` is provided, then the date will be serialized
 according to the provided `format` specified by the user. If
 no format was specified by the user, then it will be serialized
 to [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format.

 **Arguments**:
  * `value`: `DateTime`

       The date value to serialize.
  * `connection`?: [Connection](./ConnectionBase)

       A connection instance, which if provided, will
            proxy serialization to the underlying database connection
            via the [Connection.convertDateToDBTime](./ConnectionBase#user-content-method-convertDateToDBTime) method.

 **Return value**: `string` | `null` | `undefined`


<br>

### **<a id="method-static-getDisplayName"></a>static method `DateType::getDisplayName`(): `string`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/date-type.js#L65)
Get the "display" name for this type.

 This method is called from [Model.toString](./Model#user-content-method-toString)
 when stringifying the model for representation.

 **Notes**:
   * This is also an instance method that can be called from
   an instance of the type.

 **Return value**: `string`

   Return the string value `'DATE'`


<br>

### **<a id="method-toString"></a>method `DateType::toString`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`connection`?: [Connection](./ConnectionBase),<br>): `string`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/date-type.js#L170)
Stringify the type itself.

 If a `connection` argument is provided, then this
 will go through the connection to generate the type
 for the underlying database. If no connection is
 provided, then a "standard" SQL type will be returned
 for this type instead. The "standard" type returned
 when no `connection` is provided is `'TIMESTAMP'`.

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



