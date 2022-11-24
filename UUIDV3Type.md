# class `UUIDV3Type` extends `UUIDBaseType`

`UUID` (version 3) type.

 This represents a string based UUID,
 using UUID version 3. The underlying
 database type is the same as [StringType](./StringType),
 which is usually a "VARCHAR" type.

 An optional "prefix" can be specified for this
 type, which will allow you to prefix your ids.

 This type will automatically decide its own "length"
 based on the length of a UUIDV3, plus the length of
 any prefix you provide.

 See the [uuid](https://www.npmjs.com/package/uuid)
 module to properly understand the options for this
 field type. <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/uuid-v3-type.js#L55" target="_blank">📜</a>


**Example**:
 * ```typescript
   class UUIDs extends Model {
     static fields = {
       uuid1: Types.UUIDV3({
         prefix: 'USER_',
         name: ...,
         namespace: ...,
         buffer: ...,
         offset: ...,
       }),
       uuid2: new Types.UUIDV3Type({
         prefix: 'USER_',
         ...,
       }),
       uuidWithDefault: {
         type: Types.UUIDV3({ ... }),
         defaultValue: Types.UUIDV3.Default.UUIDV3,
       },
     };
   }
   ```
**See also**: [Type](./Type)
#### **<a name="property-Default"></a>property `UUIDV3Type::Default`: `object` = `{ UUIDV3 }`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/uuid-v3-type.js#L56" target="_blank">📜</a>
`UUIDV3` is a method that can be used as the `defaultValue` of a [Field](./Field)
     to have this field auto-generate UUIDs for new models.


<br>

#### **<a name="method-castToType"></a>method `UUIDV3Type::castToType`(`context`: [CastToTypeContext](./Type#method-castToType)): `string` | `null` | `undefined`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/uuid-v3-type.js#L197" target="_blank">📜</a>
Cast provided value to underlying type.

 This will cast the incoming value to the
 underlying type of this field, a `UUIDV3`
 string primitive. A `null` or `undefined`
 value will simply be returned.

 The provided value will be given to [uuid.validate](https://www.npmjs.com/package/uuid#uuidvalidatestr)
 to validate that it is a correct UUIDV3. If the provided value
 is not a valid UUIDV3, then this method will throw an exception.

 If your UUID is prefixed with the `prefix`
 option, then that will be stripped off first
 before the provided value is handed off to
 [uuid.validate](https://www.npmjs.com/package/uuid#uuidvalidatestr)
 for validation. The prefix will be added back after validation.
>
> **Notes**:
>   * If a valid UUID is given without a prefix, then the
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

#### **<a name="method-getArgsForUUID"></a>method `UUIDV3Type::getArgsForUUID`(`options`: `object`): `Array<any>`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/uuid-v3-type.js#L100" target="_blank">📜</a>
This is an internal method that is used by the
 type. It prepares the arguments needed for the
 [uuid](https://www.npmjs.com/package/uuid) module
 based on the options provided to the type when
 created. It will return arguments that can be
 properly passed to [uuid.v3](https://www.npmjs.com/package/uuid#uuidv3name-namespace-buffer-offset).
>
> **Arguments**:
>  * `options`: `object`
>      > The "options" object provided to the type when
>      >      it was initially created.
>
> **Return value**: `Array<any>`
>  > An array of arguments to pass to `uuid.v3`


<br>

#### **<a name="method-isValidValue"></a>method `UUIDV3Type::isValidValue`(`value`: `any`): `boolean`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/uuid-v3-type.js#L218" target="_blank">📜</a>
Check if the provided value is valid.

 This will check if the provided value is
 a valid UUIDV3, ignoring any prefix.
>
> **Arguments**:
>  * `value`: `any`
>      > The value to check.
>
> **Return value**: `boolean`


<br>

#### **<a name="method-static-getDisplayName"></a>static method `UUIDV3Type::getDisplayName`(): `string`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/uuid-v3-type.js#L82" target="_blank">📜</a>
Get the "display" name for this type.

 This method is called from [Model.toString](./Model#method-toString)
 when stringifying the model for representation.
>
> **Notes**:
>   * This is also an instance method that can be called from
   an instance of the type.
>
> **Return value**: `string`
>  > Return the string value `'UUIDV3'`


<br>

#### **<a name="method-validateOptions"></a>method `UUIDV3Type::validateOptions`(`uuidArgs`: `Array<any>`): `undefined`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/types/concrete/uuid-v3-type.js#L152" target="_blank">📜</a>
This is an internal method that is used by the
 type. It validates the arguments that will be passed
 to the [uuid.v3](https://www.npmjs.com/package/uuid#uuidv3name-namespace-buffer-offset) method.
 If incorrect options were provided to the type
 when the type was specified, then this will throw
 a validation exception.
>
> **Notes**:
>   * The provided "options" are not validated until
   the first UUID is generated for the first time.
>
> **Arguments**:
>  * `uuidArgs`: `Array<any>`
>      > The arguments that will be passed to [uuid.v3](https://www.npmjs.com/package/uuid#uuidv3name-namespace-buffer-offset).
>      >      If an issue is detected than an exception will be thrown.
>
> **Return value**: `undefined`


<br>



<br>



