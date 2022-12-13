# class `LiteralBase` [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/connection/literals/literal-base.js#L30)

`LiteralBase` is the class all other literals inherit from.

 Literals are special types in Mythix ORM that are used to
 define "literal values" for the underlying database.

 This literal--being the top most ancestor of all other literals--
 defines common behavior for literals.




<br>


**See also**: [AverageLiteral](./AverageLiteral), [CountLiteral](./CountLiteral), [DistinctLiteral](./DistinctLiteral), [FieldLiteral](./FieldLiteral), [Literal](./Literal), [MaxLiteral](./MaxLiteral), [MinLiteral](./MinLiteral), [SumLiteral](./SumLiteral)

### **<a name="property-_isMythixLiteral"></a>static property `LiteralBase::_isMythixLiteral`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/connection/literals/literal-base.js#L32)
Assist with type-checking.


<br>

### **<a id="method-constructor"></a>method `LiteralBase::constructor`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`literal`: `string`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `LiteralBase`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/connection/literals/literal-base.js#L156)
Construct a new literal.

 **Arguments**:
  * `literal`: `string`

       The literal value you wish to insert into the query.
  * `options`?: `object`

       Literal, connection, and operation specific options.

 **Return value**: `LiteralBase`


<br>

### **<a id="method-definitionToField"></a>method `LiteralBase::definitionToField`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`connection`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`definition`,<br>)** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/connection/literals/literal-base.js#L217)
Take a field definition and return the actual [Field](./Field)
 instance for it.

 If a literal is provided... or a value that isn't understood
 (such as a string), then it is simply returned unmodified.

 **Notes**:
   * This is the inverse operation of [LiteralBase.fullyQualifiedNameToDefinition](./LiteralBase#user-content-method-fullyQualifiedNameToDefinition)

 **Arguments**:
  * `connection`
  * `definition`

 **See also**: [ModelUtils.parseQualifiedName](./ModelUtils#user-content-function-parseQualifiedName)



<br>

### **<a id="method-fullyQualifiedNameToDefinition"></a>method `LiteralBase::fullyQualifiedNameToDefinition`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`fullyQualifiedName`,<br>)** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/connection/literals/literal-base.js#L184)
Take the value provided as either a [Field](./Field)
 instance, or a fully qualified field name, then return the field
 definition for it.

 If a literal is provided instead, then simply return the literal
 without modifying it.

 **Notes**:
   * This is the inverse operation of [LiteralBase.definitionToField](./LiteralBase#user-content-method-definitionToField)

 **Arguments**:
  * `fullyQualifiedName`

 **See also**: [ModelUtils.parseQualifiedName](./ModelUtils#user-content-function-parseQualifiedName)



<br>

### **<a id="method-static-isAggregate"></a>static method `LiteralBase::isAggregate`(): `boolean`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/connection/literals/literal-base.js#L141)
Used internally in the engine to know if
 a literal being operated upon is an aggregating
 literal or not.

 **Notes**:
   * This method is also a matching instance method.

 **Return value**: `boolean`

   Return `true`, informing the caller that this literal is used for aggregate operations.


<br>

### **<a id="method-static-isLiteral"></a>static method `LiteralBase::isLiteral`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`value`: `any`,<br>): `boolean`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/connection/literals/literal-base.js#L78)
Check to see if the provided value is
 an *instance* of a Mythix ORM [LiteralBase](./LiteralBase).
 Unlike [LiteralBase.static isLiteralClass](./LiteralBase#user-content-method-static-isLiteralClass), which
 checks if a *class* is a [LiteralBase](./LiteralBase), this will check
 to see if an *instance* is an instance of a
 Mythix ORM [LiteralBase](./LiteralBase). It will return
 `true` if the provided value is an `instanceof`
 [LiteralBase](./LiteralBase), or if the value's `constructor`
 property has a truthy `_isMythixLiteral` property
 (`value.constructor._isMythixLiteral`)

 **Notes**:
   * This method is also a matching instance method.

 **Arguments**:
  * `value`: `any`

       Value to check.

 **Return value**: `boolean`


<br>

### **<a id="method-static-isLiteralClass"></a>static method `LiteralBase::isLiteralClass`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`value`: `Function`,<br>): `boolean`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/connection/literals/literal-base.js#L46)
Use this method to check if a class
 is a Mythix ORM Literal. It will return
 `true` if the provided value is a class
 that inherits from [LiteralBase](./LiteralBase), or
 if the provided value has an attribute
 named `_isMythixLiteral` that is truthy.

 **Arguments**:
  * `value`: `Function`

       Value to check.

 **Return value**: `boolean`


<br>

### **<a id="method-static-isLiteralType"></a>static method `LiteralBase::isLiteralType`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`value`: `any`,<br>): `boolean`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/connection/literals/literal-base.js#L125)
Check to see if the provided value is
 an *instance* of *`this`* literal type.
 Unlike [LiteralBase.static isLiteral](./LiteralBase#user-content-method-static-isLiteral), which
 checks if an *instance* is any [LiteralBase](./LiteralBase)
 type, this will check if the provided literal is
 exactly *`this`* type of literal. It will return
 `true` if the provided value is an `instanceof`
 `this` literal class, or if the value's `constructor`
 property has a name that is equal to `this` literal's
 class name.
 (`value.constructor.name === this.name`)

 **Example**:
  * ```typescript
    console.log(CountLiteral.isLiteralType(new AverageLiteral('User:age')))
    // false
 
    console.log(CountLiteral.isLiteralType(new CountLiteral('*')))
    // true
    ```

 **Notes**:
   * This method is also a matching instance method.

 **Arguments**:
  * `value`: `any`

       Value to check.

 **Return value**: `boolean`


<br>

### **<a id="method-toString"></a>method `LiteralBase::toString`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`connection`?: [Connection](./ConnectionBase),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/connection/literals/literal-base.js#L260)
Convert the literal value provided to the `constructor`
 to a string.

 **Arguments**:
  * `connection`?: [Connection](./ConnectionBase)

       The connection to use to stringify the literal. If
            not provided, then a "representation" of the literal
            (for logging/debugging) will be returned instead.
  * `options`?: `object`

       Any options needed to stringify the literal. These are often
            literal and/or database specific.

 **Return value**: `string`

   The stringified literal, ready to be used in the underlying database
   (if a `connection` was provided), or a logging/debugging representation
   of the literal if no `connection` is provided.


<br>

### **<a id="method-valueOf"></a>method `LiteralBase::valueOf`(): `any`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/connection/literals/literal-base.js#L271)
Return the raw value provided to the `constructor`.

 **Return value**: `any`

   The raw value provided to the `constructor`.


<br>



<br>



