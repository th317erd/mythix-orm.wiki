# class `XIDType` extends `UUIDBaseType`

`XID` type.

 This represents a string based XID. The underlying
 database type is the same as [StringType](./StringType),
 which is usually a "VARCHAR" type.

 An optional "prefix" can be specified for this
 type, which will allow you to prefix your ids.

 This type will automatically decide its own "length"
 based on the length of an XID, plus the length of
 any prefix you provide.

 This type uses the [xid-js](https://www.npmjs.com/package/xid-js)
 module to generate XIDs. <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/xid-type.js#L46" target="_blank">📜</a>


**Example**:
 * ```typescript
   class XIDs extends Model {
     static fields = {
       xid1: Types.XID({
         prefix: 'USER_',
       }),
       xid2: new Types.XIDType({
         prefix: 'USER_',
       }),
       xidWithDefault: {
         type: Types.XID({ ... }),
         defaultValue: Types.XID.Default.XID,
       },
     };
   }
   ```
**See also**: [Type](./Type)
#### **<a name="property-Default"></a>property `XIDType::Default`: `object` = `{ XID }`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/xid-type.js#L47" target="_blank">📜</a>
`XID` is a method that can be used as the `defaultValue` of a [Field](./Field)
     to have this field auto-generate XIDs for new models.


<br>

#### **<a name="method-castToType"></a>method `XIDType::castToType`(`context`: [CastToTypeContext](./Type#method-castToType)): `string` | `null` | `undefined`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/xid-type.js#L102" target="_blank">📜</a>
Cast provided value to underlying type.

 This will cast the incoming value to the
 underlying type of this field, a `XID`
 string primitive. A `null` or `undefined`
 value will simply be returned.

 The provided value will be validated to ensure
 it is a valid base32 XID value.

 If your XID is prefixed with the `prefix`
 option, then that will be stripped off first
 before the provided value is validated.
 The prefix will be added back after validation.
>
> **Notes**:
>   * If a valid XID is given without a prefix, then the
   specified prefix (if any) will simply be added to
   the returned result.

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

#### **<a name="method-isValidValue"></a>method `XIDType::isValidValue`(`value`: `any`): `boolean`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/xid-type.js#L123" target="_blank">📜</a>
Check if the provided value is valid.

 This will check if the provided value is
 a valid XID, ignoring any prefix.
>
> **Arguments**:
>  * `value`: `any`
>      > The value to check.
>
> **Return value**: `boolean`


<br>

#### **<a name="method-static-getDisplayName"></a>static method `XIDType::getDisplayName`(): `string`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/xid-type.js#L68" target="_blank">📜</a>
Get the "display" name for this type.

 This method is called from [Model.toString](./Model#method-toString)
 when stringifying the model for representation.
>
> **Notes**:
>   * This is also an instance method that can be called from
   an instance of the type.
>
> **Return value**: `string`
>  > Return the string value `'XID'`


<br>



<br>



