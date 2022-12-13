# class `Type` [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/types/type.js#L6)

Base type class for all other field types.


### **<a name="property-_isMythixFieldType"></a>static property `Type::_isMythixFieldType`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/types/type.js#L29)



<br>

### **<a name="property-clone"></a>static property `Type::clone`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/types/type.js#L31)



<br>

### **<a id="method-castToType"></a>method `Type::castToType`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`context`: `CastToTypeContext`,<br>): `any`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/types/type.js#L436)
Cast a value to the underlying field type.

 This method is implemented differently for
 every field type. Its job is to cast any
 value provided to the type. For many types,
 if a `null` or `undefined` value is provided,
 then that value will simply be returned.

 **Interface**:
  * ```typescript
    interface CastToTypeContext {
      connection: Connection;  // The connection of the model.
      field: Field;            // The field descriptor that has this type.
      Model: class Model;      // The parent Model class of the field.
      self: Model;             // The model instance.
      value: any;              // The value that should be cast.
    };
    ```

 **Arguments**:
  * `context`: `CastToTypeContext`

       The "context" passed to `castToType`. This contains
            all that any type should need to cast a value.

 **Return value**: `any`


<br>

### **<a id="method-clone"></a>method `Type::clone`(): `Type`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/types/type.js#L251)
Clone this field type.

 **Return value**: `Type`

   This field type, cloned to a new instance.


<br>

### **<a id="method-constructor"></a>method `Type::constructor`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`...args`: `Array<any>`,<br>): `Type`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/types/type.js#L224)
Instantiate a new field Type.

 **Arguments**:
  * `...args`: `Array<any>`

       All field types "record" their constructor arguments, always.
            Mythix ORM requires that all field types, when calling `super` in
            their constructor, provide the base `Type` class all arguments
            provided to their constructor.
            This is so that the field type can later be cloned or serialized.

 **Return value**: `Type`


<br>

### **<a id="method-deserialize"></a>method `Type::deserialize`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`value`: `any`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`connection`?: [Connection](./ConnectionBase),<br>): `any`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/types/type.js#L565)
Deserialize the field's value. This is the opposite of
 [Type.serialize](./Type#user-content-method-serialize).

 The job of this method to serialize the field's value for any serialize operation,
 generally to JSON. If a `connection` is provided as the second argument,
 then it is assumed by the field type that it is being serialized for the
 database. In this case the connection generally assists with the serializing
 of the value. This is used for example with [DateType](./DateType)
 and [DateTimeType](./DateTimeType) types, when they need to be serialized to or from
 a database operation.

 **Arguments**:
  * `value`: `any`

       The field's value to deserialize.
  * `connection`?: [Connection](./ConnectionBase)

       An optional connection, which if provided will likely change
            how the value is deserialized.

 **Return value**: `any`

   The deserialized value for the field.

 **See also**: [Type.serialize](./Type#user-content-method-serialize)



<br>

### **<a id="method-exposeToModel"></a>method `Type::exposeToModel`(): `boolean`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/types/type.js#L326)
Used to decide if a field should be exposed on the model
 or not.

 Some fields, such as types like [ModelType](./ModelType) and
 [ModelsType](./ModelsType) do not expose themselves on the model
 as model fields. Instead they only expose themselves via the
 relationship methods they inject onto the model instance.
 Most fields **do** expose themselves on the model, but any
 field that overrides this method and returns `false` will
 not be exposed on the model instance.

 **Notes**:
   * This method is also a static method on the type class.

 **Return value**: `boolean`

   If `true` is returned, then the field owning this type
   will be added to the model instance, and accessible by
   the user. If `false` is returned, then the field will
   be "hidden", and not exposed to the user on model instances.


<br>

### **<a id="method-getDisplayName"></a>method `Type::getDisplayName`(): `string`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/types/type.js#L25)
Get the "display name" for this type instance.

 This will return a "human friendly" name for the type,
 generally used for logging or debugging. It will change
 based on the type it is called upon. For example, a
 [BooleanType](./BooleanType) will return the string value `'BOOLEAN'`.

 **Notes**:
   * This method is also a static method on the type class.

 **Return value**: `string`

   A string representing the type. This is not the same as
   the database equivalent type. Rather, it is simply used
   to represent the type for logging or debugging.


<br>

### **<a id="method-getField"></a>method `Type::getField`()** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/types/type.js#L373)
Get the field that owns this type.


<br>

### **<a id="method-getModel"></a>method `Type::getModel`()** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/types/type.js#L387)
Get the model class that owns this field type.


<br>

### **<a id="method-initialize"></a>method `Type::initialize`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`connection`: [Connection](./ConnectionBase),<br>&nbsp;&nbsp;&nbsp;&nbsp;`self`: `Model`,<br>): `undefined`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/types/type.js#L458)
Initialize a model instance against this type.

 Initialize is called whenever a model instance is
 created. Note that the type instance is shared
 across all model instances. `initialize` is still
 called for every model instance that is created however,
 because the type class can modify the model it
 exists on. For example, the [ModelType](./ModelType) and [ModelsType](./ModelsType) types
 inject custom relational methods onto each model instance.

 **Arguments**:
  * `connection`: [Connection](./ConnectionBase)

       The database connection of the calling model instance.
  * `self`: `Model`

       The actual model instance that is calling this method.

 **Return value**: `undefined`


<br>

### **<a id="method-isDirty"></a>method `Type::isDirty`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`context`: `CheckDirtyContext`,<br>): `boolean`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/types/type.js#L482)
Check if the field value is dirty.

 This is only used by some field types, such as [SerializedType](./SerializedType).
 It will respond with `true` if the field is dirty, or `false` if it isn't.

 **Interface**:
  * ```typescript
    interface CheckDirtyContext {
      value: any; // The field's current value
      field: Field; // The field that is being checked
      fieldName: string; // The fieldName of the field that is being checked
      self: Model; // The model instance the field is from
      connection: ConnectionBase; // The current connection
    }
    ```

 **Arguments**:
  * `context`: `CheckDirtyContext`

       The context provided to the call.

 **Return value**: `boolean`

   Returns `true` if the field is dirty, or `false` otherwise.


<br>

### **<a id="method-isForeignKey"></a>method `Type::isForeignKey`(): `boolean`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/types/type.js#L303)
Check if this field type is a foreign key type.

 **Notes**:
   * This method is also a static method on the type class.

 **Return value**: `boolean`

   Return `true` if this field type defines a foreign key,
   or `false` otherwise.


<br>

### **<a id="method-isRelational"></a>method `Type::isRelational`(): `boolean`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/types/type.js#L291)
Check if this field type is a relational field type.

 **Notes**:
   * This method is also a static method on the type class.

 **Return value**: `boolean`

   Return `true` if this field type defines a relation,
   instead of a direct value. Field types such as
   [ModelType](./ModelType) and [ModelsType](./ModelsType) are
   examples of relational field types. [ForeignKeyType](./ForeignKeyType)
   **is not** a relational type, but is instead considered
   a "concrete" type. Even though it does technically define
   a relationship, it is also a direct field, that actually
   has a concrete value, backed by database storage.


<br>

### **<a id="method-isRemote"></a>method `Type::isRemote`(): `boolean`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/types/type.js#L341)
Check if this field's value is driven by the database.

 For example, given an AUTOINCREMENTING id field, this
 would return `true`, because the value of the field is
 provided by the database itself. This can be true for
 nearly any field type, but is generally only true for
 auto-incrementing ids, and date/time types.

 **Return value**: `boolean`

   Return `true` for any field type that has a value provided
   directly by the underlying database, or `false` otherwise.


<br>

### **<a id="method-isValidValue"></a>method `Type::isValidValue`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`value`: `any`,<br>): `boolean`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/types/type.js#L368)
Check if the value provided is a valid value for this field type.

 This is used to check if any value *would* be a valid value for
 this type. For example, if this type happens to be a [BooleanType](./BooleanType),
 then `isValidValue` would only return `true` if the provided `value`
 was either `true` or `false`. All field types have their own custom
 `isValidValue` implementation, to verify values against their type.

 **Arguments**:
  * `value`: `any`

       Any value to check.

 **Return value**: `boolean`

   Return `true` if the provided `value` is a valid value for the field
   type this was called upon, or `false` otherwise.


<br>

### **<a id="method-isVirtual"></a>method `Type::isVirtual`(): `boolean`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/types/type.js#L273)
Check if this field type is a virtual field type.

 **Notes**:
   * This method is also a static method on the type class.

 **Return value**: `boolean`

   Return `true` if this field type is a virtual field
   type. Virtual fields are fields that don't *directly*
   store a concrete value themselves. They often pull
   and combine values from other fields, or other models.
   Currently the only virtual fields in Mythix ORM are
   [ModelType](./ModelType) and [ModelsType](./ModelsType).


<br>

### **<a id="method-onSetFieldValue"></a>method `Type::onSetFieldValue`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`context`: `SetFieldValueContext`,<br>): `undefined`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/types/type.js#L505)
This method is called any time a field's value is set on a model.

 It is only used by the [SerializedType](./SerializedType) to update its internal
 "dirty" cache. It can be used by any field type however to detect when
 a model's field's value changes.

 **Interface**:
  * ```typescript
    interface SetFieldValueContext {
      value: any;
      field: Field;
      fieldName: string;
      self: Model;
    }
    ```

 **Arguments**:
  * `context`: `SetFieldValueContext`

       The context provided to the call.

 **Return value**: `undefined`

   This method returns nothing.


<br>

### **<a id="method-serialize"></a>method `Type::serialize`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`value`: `any`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`connection`?: [Connection](./ConnectionBase),<br>): `any` | `string`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/types/type.js#L538)
Serialize the field's value. This is the opposite of
 [Type.deserialize](./Type#user-content-method-deserialize).

 This is used mostly by the [Model.toJSON](./Model#user-content-method-toJSON) method
 to serialize values for JSON format. However, it is also used
 in some other cases, such as formatting for [DateType](./DateType)
 and [DateTimeType](./DateTimeType), and for checking dirtiness in the
 [SerializedType](./SerializedType).

 The job of this method is to serialize the field's value for any serialize operation,
 generally to JSON. If a `connection` is provided as the second argument,
 then it is assumed by the field type that it is being serialized for the
 database. In this case the connection generally assists with the serializing
 of the value. This is used for example with [DateType](./DateType)
 and [DateTimeType](./DateTimeType) types, when they need to be serialized to or from
 a database operation.

 **Arguments**:
  * `value`: `any`

       The field's value to serialize.
  * `connection`?: [Connection](./ConnectionBase)

       An optional connection, which if provided will likely change
            how the value is serialized.

 **Return value**: `any` | `string`

   Though the return value will generally be a string, it isn't required
   to be.

 **See also**: [Type.deserialize](./Type#user-content-method-deserialize)



<br>

### **<a id="method-setField"></a>method `Type::setField`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`field`: [Field](./Field),<br>)** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/types/type.js#L382)
Set the field that owns this type.

 **Arguments**:
  * `field`: [Field](./Field)

       The field that owns this type.


<br>

### **<a id="method-setModel"></a>method `Type::setModel`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`Model`: class [Model](./Model),<br>)** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/types/type.js#L409)
Set the model class that this type belongs to.

 **Arguments**:
  * `Model`: class [Model](./Model)

       The model class that owns this field type.


<br>

### **<a id="method-static-instantiateType"></a>static method `Type::instantiateType`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`_type`,<br>): [Type](./Type)** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/types/type.js#L125)
Instantiate this field type.

 This method will instantiate the type class it
 is called from. It won't instantiate the type if
 it is already instantiated, and it will call the
 type wrapper if one was provided (see [Type.static wrapConstructor](./Type#user-content-method-static-wrapConstructor)).
 It may not need to instantiate the type if the user already
 did so (for example `type: new Types.StringType()`,
 or `type: Types.STRING()`). It may need to instantiate
 however if the user didn't do so, for example `type: Types.StringType`,
 or `type: Types.STRING`.

 **Notes**:
   * If the type is already instantiated, then it will be
   cloned instead using [Type.clone](./Type#user-content-method-clone).

 **Arguments**:
  * `_type`

 **Return value**: [Type](./Type)

   The instantiated type instance.


<br>

### **<a id="method-static-isSameType"></a>static method `Type::isSameType`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`value`: [Type](./Type),<br>): `boolean`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/types/type.js#L103)
Check to see if the provided type is the same as this type.

 This checks if the two types are the same type by comparing
 the type names. For example, a `Types.BooleanType.isSameType(new BooleanType())`
 would return `true`.

 **Arguments**:
  * `value`: [Type](./Type)

       A type instance to check. This must be a type instance, not a type class.

 **Return value**: `boolean`

   Return `true` if the provided `value` is the same type instance as this type class.
   Return `false` otherwise. Similarity is based on the name of the types. If the class
   names between the two match, then the types are considered the same type.


<br>

### **<a id="method-static-isType"></a>static method `Type::isType`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`value`: `any`,<br>): `boolean`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/types/type.js#L76)
Check to see if the provided value is
 an *instance* of a Mythix ORM [Type](./Type).
 Unlike [Type.static isTypeClass](./Type#user-content-method-static-isTypeClass), which
 checks if a *class* is a [Type](./Type), this will check
 to see if an *instance* is an instance of a
 Mythix ORM [Type](./Type). It will return
 `true` if the provided value is an `instanceof`
 [Type](./Type), or if the value's `constructor`
 property has a truthy `_isMythixFieldType` property
 (`value.constructor._isMythixFieldType`)

 **Arguments**:
  * `value`: `any`

       Value to check.

 **Return value**: `boolean`


<br>

### **<a id="method-static-isTypeClass"></a>static method `Type::isTypeClass`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`value`: `Function`,<br>): `boolean`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/types/type.js#L47)
Use this method to check if a class
 is a Mythix ORM field type. It will return
 `true` if the provided value is a class
 that inherits from [Type](./Type), or
 if the provided value has an attribute
 named `_isMythixFieldType` that is truthy.

 **Arguments**:
  * `value`: `Function`

       Value to check.

 **Return value**: `boolean`


<br>

### **<a id="method-static-wrapConstructor"></a>static method `Type::wrapConstructor`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`TypeKlass`: class [Type](./Type),<br>): `Function`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/types/type.js#L176)
This method is used to create the "shortcut" types
 for Mythix ORM. For example, a "string" type can be
 created either via `new Types.StringType()`, or via `Types.STRING()`.
 Both are equivalent. `Types.STRING` was created by calling
 `Types.STRING = Type.wrapConstructor(Types.StringType)`.

 This method "wraps" a type constructor, providing a more
 convenient way to create and use field types. It works
 by wrapping the provided class's constructor in a callable
 method. If the method **is not** called (i.e. `type: Types.STRING`)
 then the type system still knows what to do, because the wrapping
 method will be called by Mythix ORM to instantiate the type
 when the model's fields are first fetched.

 **Arguments**:
  * `TypeKlass`: class [Type](./Type)

       A `Type` class to wrap.

 **Return value**: `Function`

   A callable function to instantiate the type class. If not called
   by the user, then Mythix ORM will call the method when the type
   is being created to fetch the type instance.


<br>

### **<a id="method-toConnectionType"></a>method `Type::toConnectionType`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`connection`: [Connection](./ConnectionBase),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/types/type.js#L595)
Convert this type to the underlying type
 of the database driver.

 This is generally called by a `QueryGenerator`
 instance to convert the field's type to the
 underlying type of the database. If a `connection`
 argument is provided, then it will proxy the
 call to [Connection.typeToString](./ConnectionBase#user-content-method-typeToString).
 If no `connection` argument is provided, then
 it will simply return the "common" SQL string
 representation for this type.

 **Arguments**:
  * `connection`: [Connection](./ConnectionBase)

       The database driver connection this type
            is being converted to.
  * `options`?: `object`

       Any options to pass through with the type
            conversion. This options object will be
            passed to the [Connection.typeToString](./ConnectionBase#user-content-method-typeToString)
            call.

 **Return value**: `string`

   A string type representing the underlying
   database driver type, or the "common" SQL
   type if not `connection` is provided.


<br>



<br>



