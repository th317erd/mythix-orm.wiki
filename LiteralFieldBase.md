# class `LiteralFieldBase` extends `LiteralBase` [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/connection/literals/literal-field-base.js#L16)

LiteralFieldBase is the ancestor that all
 literals dealing with fields inherit from
 (which is nearly all literals). Its primary
 function is to enforce being provided fields
 when the child literal requires them, and to
 fetch those fields when the engine needs them.



**See also**: [LiteralBase](./LiteralBase), [Literal](./Literal)

### **<a id="method-constructor"></a>method `LiteralFieldBase::constructor`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`field`: `string` | [Field](./Field) | [LiteralBase](./LiteralBase),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `LiteralFieldBase`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/connection/literals/literal-field-base.js#L42)
Construct a new field-based literal. The
 first argument should be a fully qualified field name,
 a [Field](./Field) instance, or another literal.

 **Arguments**:
  * `field`: `string` | [Field](./Field) | [LiteralBase](./LiteralBase)

       The "field" that this literal is representing. If this is a
            string, then it is expected to be a fully qualified field name.
            If instead this is a [Field](./Field), then that defines the
            field. Finally, this can also be another literal.
  * `options`?: `object`

       Connection, Literal, and operation specific options for this literal.

 **Return value**: `LiteralFieldBase`


<br>

### **<a id="method-getField"></a>method `LiteralFieldBase::getField`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`connection`,<br>): [Field](./Field)** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/connection/literals/literal-field-base.js#L92)
Get the field represented by this literal.

 **Arguments**:
  * `connection`

 **Return value**: [Field](./Field)

   The field that this literal is representing. This will
   be the field given to the `constructor` when the literal
   was first created.


<br>

### **<a id="method-getFullyQualifiedFieldName"></a>method `LiteralFieldBase::getFullyQualifiedFieldName`(): `string`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/connection/literals/literal-field-base.js#L78)
Get the fully qualified field name of the field
 that this literal is representing.

 **Return value**: `string`

   The fully qualified field name of the field this literal
   is representing. This would be the same field provided to the
   `constructor` when the literal was first created.

 **See also**: [ModelUtils.parseQualifiedName](./ModelUtils#user-content-function-parseQualifiedName)



<br>

### **<a id="method-static-isFieldRequired"></a>static method `LiteralFieldBase::isFieldRequired`(): `boolean`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/connection/literals/literal-field-base.js#L26)
This is provided so each child class
 can overload it. By default it returns
 `true`. However, any literal that inherits
 from this literal may override it to instead
 return `false`. The [CountLiteral](./CountLiteral)
 does exactly this for example.

 **Return value**: `boolean`

   Returns `true` by default, children can change the return value.


<br>

### **<a id="method-valueOf"></a>method `LiteralFieldBase::valueOf`()** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/connection/literals/literal-field-base.js#L103)
Return the raw field definition for
 the provided field.

 **See also**: [ModelUtils.parseQualifiedName](./ModelUtils#user-content-function-parseQualifiedName)



<br>



<br>



