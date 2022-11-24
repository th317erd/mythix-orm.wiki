# class `Field`

Field class, that holds the properties
 of all field descriptors that define
 the model's fields. <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/field.js#L165" target="_blank">📜</a>




<br>

**Example**:
 * ```typescript
   class User extends Model {
     // Each field below is termed a "field descriptor"
     // and will eventually be turned into a Field.
     static fields = {
       id: {
         type:         Types.BIGINT,
         defaultValue: Types.BIGINT.Default.AUTO_INCREMENT,
         allowNull:    false,
         primaryKey:   true,
       },
       email: {
         type:         Types.STRING(64),
         allowNull:    false,
         index:        true,
         unique:       true,
         valiate:      (value) => {
           if (('' + value).indexOf('@') < 0)
             throw new Error(`Invalid email address: "${value}"`);
         },
       },
       gender: {
         type:         Types.STRING(32),
         allowNull:    false,
         index:        true,
         defaultValue: 'other',
         valiate:      (value) => {
           if (!(/^(male|female|other)$/).test(value))
             throw new Error(`Invalid gender: "${value}"`);
         },
       },
       prefix: {
         type:         Types.STRING(10),
         allowNull:    true,
         index:        true,
         get:          ({ self, value }) => {
           if (self.gender === 'male')
             return 'Mr.';
           else if (self.gender === 'female')
             return 'Ms.';
           else
             return value;
         },
         set:          ({ set, value }) => {
           set(value);
         },
       },
       firstName: {
         type:         Types.STRING(32),
         allowNull:    false,
         index:        true,
       },
       lastName: {
         type:         Types.STRING(32),
         allowNull:    false,
         index:        true,
       },
     };
   }
   ```
**Interfaces**:
 * ```typescript
   interface DefaultValueContext {
     _initial: boolean;        // If `true`, then this is the initial set of the field's value.
     _static: boolean;         // If `true`, then this will be used in a "static" context, such as the `DEFAULT` of the DB.
     connection: Connection;   // The connection from the model.
     data: object | undefined; // All attributes provided to the model upon instantiation.
     field: Field;             // The field descriptor where this `defaultValue` is defined.
     fieldName: string;        // The name of this field where this `defaultValue` is defined.
     fieldValue: any;          // The field value as provided to the model instance upon instantiation.
     self: Model;              // The model instance.
   }
   ```
 * ```typescript
   interface GetSetContext {
     field: Field;       // The field descriptor of this field.
     fieldName: string;  // The field name of this field.
     get: Function;      // A method to fetch the current value of this field.
     self: Model;        // The model instance of this field value.
     set: Function;      // A method to set the current value of this field.
     value: any;         // The current value of this field.
   }
   ```
#### **<a name="property-_isMythixField"></a>static property `Field::_isMythixField`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/field.js#L167" target="_blank">📜</a>
This helps with type checking.


<br>

#### **<a name="property-allowNull"></a>property `Field::allowNull`: `boolean` = `true`** 
If `true`, then this field is allowed to have a `NULL`
    value in the underlying database. If `false`, then this
    field must not have a `NULL` value in the underlying database.
    This has no effect client-side in JavaScript. Even if `allowNull`
    is `false`, the field property on your model may still have a
    `null` value in JavaScript.


<br>

#### **<a name="property-defaultValue"></a>property `Field::defaultValue`: `any | Function(context: DefaultValueContext)`** 
Provide a default value for this field. `defaultValue` in
    Mythix ORM can be either a literal value, such as a `string`
    or a `number`, it can be `null`, or it can be a function. If
    it is a function, it will be called when the model is initialized
    if no value for the field was provided to the model during instantiation.
    As a method, it can have numerous different "flags" set on it, via
    the DefaultHelpers.defaultValueFlags factory. Reference this
    methods documentation for a better understanding of what default value
    flags are, and what they do.


<br>

#### **<a name="property-fieldName"></a>property `Field::fieldName`: `string`** 
The name of this field. If not provided, this will
     be the key that defined the field. If your model
     fields are defined as an `Array` or `Set`, then this
     attribute is required, and must be supplied. If
     your fields are defined as an `Object`, or a `Map`,
     then if this attribute is not supplied, the key
     will be used as the `fieldName` instead. The
     `fieldName` always takes priority, so if you
     have a key and a `fieldName`, then the field name
     will take precedence over the key name.


<br>

#### **<a name="property-get"></a>property `Field::get`: `Function(context: GetSetContext)`** 
A "getter" for this field. If defined, this will be called any time
    the field is accessed. The return value will be the value of the field.
    Use the `get` method provided by the `context` argument to get the underlying
    field value, or use [Model.getDataValue](./Model#method-getDataValue) to get the underlying value.<br>
    *Note: The provided `get` method, and [Model.getDataValue](./Model#method-getDataValue) will bypass this method.*<br>
    *Note: Do NOT get the field property directly on the model inside this method, or you will enter an infinite recursive loop.*


<br>

#### **<a name="property-index"></a>property `Field::index`: `Array<boolean | string> | boolean` = `false`** 
If `true`, then this field will be indexed in the database.
    If an array is provided, then it must be an array containing
    other field names to combine with this field to create a combined
    index. For example: `index: [ true, 'firstName', 'lastName', [ 'firstName', 'lastName' ] ]` would create four indexes:
    `true` means index this field, `firstName` would create
    the combination index `this_field_first_name`, `lastName` would create the
    combination index `this_field_last_name`, and `[ 'firstName', 'lastName ]` would
    create the combination index `this_field_first_name_last_name`.


<br>

#### **<a name="property-primaryKey"></a>property `Field::primaryKey`: `boolean` = `false`** 
If `true`, then this field will be the primary key of the model.
     It will also be marked as the primary key in the underlying database.


<br>

#### **<a name="property-set"></a>property `Field::set`: `Function(context: GetSetContext)`** 
A "setter" for this field. If defined, this will be called any time
    the field is set. This field must call the `set` method provided by
    the `context` argument, or it must call [Model.setDataValue](./Model#method-setDataValue)
    on the `self` model instance provided by the `context`.<br>
    *Note: The provided `set` method, and [Model.setDataValue](./Model#method-setDataValue) will bypass this method.*<br>
    *Note: Do NOT set the field name directly on the model inside this method, or you will enter an infinite recursive loop.*


<br>

#### **<a name="property-type"></a>property `Field::type`: `Type`** 
The type of the field. Can be either a virtual or concrete type.
     You can supply either a `Type` instance (`type: new Types.BigIntType()`),
     a `Type` class (`type: Types.BigIntType`), a type wrapper
     (`type: Types.BIGINT`), or a `Type` instance created through a type
     wrapper (`type: Types.BIGINT(8)`).


<br>

#### **<a name="property-unique"></a>property `Field::unique`: `boolean` = `false`** 
If `true`, then add a unique constraint to this field in
    the underlying database.


<br>

#### **<a name="property-validate"></a>property `Field::validate`: `async Function(value: any, context: { connection, Model, options })`** 
If this method is provided, then it will be called from [Model.onValidate](./Model#method-onValidate)
    immediately before an insert or update operation. The return value of this method
    is ignored by Mythix ORM (though if you want, you can do something with it if you
    overload the `onValidate` method of the model). If validation fails, it is expected
    that this method will throw an error. Notice that RegExp or pattern values are not
    supported. `validate` MUST be a method. How you implement it is up to you.
    The `value` argument is the current value of the field. The `context` argument
    is provided by the underlying connection. The `Model` inside the context is the
    model class of the current model that is being validated. The `options` inside
    the context is simply an object containing the current options for the underlying
    connection operation.


<br>

#### **<a name="method-clone"></a>method `Field::clone`(): [Field](./Field)** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/field.js#L270" target="_blank">📜</a>
Clone this field instance.
>
> **Return value**: [Field](./Field)
>  > This field, cloned into a new instance.


<br>

#### **<a name="method-constructor"></a>method `Field::constructor`(`fieldDescription`: `object` | [Field](./Field)): [Field](./Field)** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/field.js#L256" target="_blank">📜</a>
Construct a Field.

 This method will create a new instance of [Field](./Field).
 The provided `fieldDefinition` argument is expected to
 be another [Field](./Field), or an iterable object containing
 the field attributes.
>
> **Arguments**:
>  * `fieldDescription`: `object` | [Field](./Field)
>      > The attributes to provide to this field.
>
> **Return value**: [Field](./Field)


<br>

#### **<a name="method-setModel"></a>method `Field::setModel`(`Model`: class [Model](./Model)): `undefined`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/field.js#L283" target="_blank">📜</a>
Set the parent [Model](./Model) class
 for this field.
>
> **Arguments**:
>  * `Model`: class [Model](./Model)
>      > The parent model class of this field.
>
> **Return value**: `undefined`


<br>

#### **<a name="method-static-isField"></a>static method `Field::isField`(`value`: `any`): `boolean`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/field.js#L224" target="_blank">📜</a>
Check if the provided `value` is
 a [Field](./Field) instance.

 This will check if the provided value
 is an `instanceof` [Field](./Field),
 if it is this method will return `true`.
 If that check fails, then it will see if
 the provided value has a `value.constructor_isMythixField`
 property that is `true`. If this is the
 case, then this method will return `true`.
 Finally, if all checks have failed, this
 method will return false.
>
> **Arguments**:
>  * `value`: `any`
>      > The value to check.
>
> **Return value**: `boolean`
>  > `true` if the provided value is a [Field](./Field)
>  > instance, or inherits from [Field](./Field). `false`
>  > otherwise.


<br>

#### **<a name="method-static-isFieldClass"></a>static method `Field::isFieldClass`(`value`: `any`): `boolean`** <a href="https://github.com/th317erd/mythix-orm/blob/main/lib/field.js#L190" target="_blank">📜</a>
Check if the provided `value` is
 a [Field](./Field) class.

 This will check if the provided value's
 `prototype` is an instance of [Field](./Field)
 if it is, this method will return `true`.
 If that check fails, then it will see if
 the provided value has a `_isMythixField`
 property that is `true`. If this is the
 case, then this method will return `true`.
 Finally, if all checks have failed, this
 method will return false.
>
> **Arguments**:
>  * `value`: `any`
>      > The value to check.
>
> **Return value**: `boolean`
>  > `true` if the provided value is a [Field](./Field)
>  > class, or inherits from [Field](./Field). `false`
>  > otherwise.


<br>



<br>



