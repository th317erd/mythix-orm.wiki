# class `QueryGeneratorBase` [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/connection/query-generator-base.js#L40)

The base query generator class.

 A "query generator" is an interface that will take
 parameters (usually a [QueryEngine](./QueryEngine) or a
 [Model](./Model)) and generate database query statements
 from the input. For SQL type databases this would mean
 generating `SELECT`, `INSERT`, `UPDATE`, and `DELETE`
 statements, as well as generators for creating and altering
 tables, among other things.

 The methods of this class are generally many, with the
 design pattern for most generators being that nearly
 all methods are split apart and added to the class, allowing
 by deliberate design much finer control when using overloaded
 methods, to modify or replace any parts of the generator.

 Any connection can be provided a custom query generator
 interface via the `queryGenerator` option that can be
 used when instantiating a connection. Most connections
 will supply their own by default.

 A connection should always be bound to a query generator
 instance. If not when first created, then at least when
 provided to a connection. The connection is a required
 part of the generator interface, and will do things, such
 as for example, escaping values and ids using the connection
 itself. The connection may be used for other operations as
 well.


**Notes**:
  * Some database drivers may not have a generator at all. Though
   database drivers commonly do have a database statement generator,
   a connection isn't required to have one.
### **<a id="method-_averageLiteralToString"></a>method `QueryGeneratorBase::_averageLiteralToString`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`literal`: [AverageLiteral](./AverageLiteral),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/connection/query-generator-base.js#L132)
Convert an [AverageLiteral](./AverageLiteral) into a
 string representation for the underlying database.

 It is expected that each database driver will implement
 this method. By default it will simply throw an
 "unsupported" error.

 Refer to the specific documentation for your database
 driver for more information.

 **Arguments**:
  * `literal`: [AverageLiteral](./AverageLiteral)

       The literal to stringify for the underlying database.
  * `options`?: `object`

       Options for the stringify process. These are often database
            driver specific. However, one common option is the `as`
            option, which will allow you to give your literal an alias.

 **Return value**: `string`

   The literal, converted into the proper string for the underlying
   database.


<br>

### **<a id="method-_countLiteralToString"></a>method `QueryGeneratorBase::_countLiteralToString`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`literal`: [CountLiteral](./CountLiteral),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/connection/query-generator-base.js#L158)
Convert an [CountLiteral](./CountLiteral) into a
 string representation for the underlying database.

 It is expected that each database driver will implement
 this method. By default it will simply throw an
 "unsupported" error.

 Refer to the specific documentation for your database
 driver for more information.

 **Arguments**:
  * `literal`: [CountLiteral](./CountLiteral)

       The literal to stringify for the underlying database.
  * `options`?: `object`

       Options for the stringify process. These are often database
            driver specific. However, one common option is the `as`
            option, which will allow you to give your literal an alias.

 **Return value**: `string`

   The literal, converted into the proper string for the underlying
   database.


<br>

### **<a id="method-_distinctLiteralToString"></a>method `QueryGeneratorBase::_distinctLiteralToString`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`literal`: [DistinctLiteral](./DistinctLiteral),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/connection/query-generator-base.js#L184)
Convert an [DistinctLiteral](./DistinctLiteral) into a
 string representation for the underlying database.

 It is expected that each database driver will implement
 this method. By default it will simply throw an
 "unsupported" error.

 Refer to the specific documentation for your database
 driver for more information.

 **Arguments**:
  * `literal`: [DistinctLiteral](./DistinctLiteral)

       The literal to stringify for the underlying database.
  * `options`?: `object`

       Options for the stringify process. These are often database
            driver specific. However, one common option is the `as`
            option, which will allow you to give your literal an alias.

 **Return value**: `string`

   The literal, converted into the proper string for the underlying
   database.


<br>

### **<a id="method-_fieldLiteralToString"></a>method `QueryGeneratorBase::_fieldLiteralToString`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`literal`: [FieldLiteral](./FieldLiteral),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/connection/query-generator-base.js#L210)
Convert an [FieldLiteral](./FieldLiteral) into a
 string representation for the underlying database.

 It is expected that each database driver will implement
 this method. By default it will simply throw an
 "unsupported" error.

 Refer to the specific documentation for your database
 driver for more information.

 **Arguments**:
  * `literal`: [FieldLiteral](./FieldLiteral)

       The literal to stringify for the underlying database.
  * `options`?: `object`

       Options for the stringify process. These are often database
            driver specific. However, one common option is the `as`
            option, which will allow you to give your literal an alias.

 **Return value**: `string`

   The literal, converted into the proper string for the underlying
   database.


<br>

### **<a id="method-_maxLiteralToString"></a>method `QueryGeneratorBase::_maxLiteralToString`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`literal`: [MaxLiteral](./MaxLiteral),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/connection/query-generator-base.js#L236)
Convert an [MaxLiteral](./MaxLiteral) into a
 string representation for the underlying database.

 It is expected that each database driver will implement
 this method. By default it will simply throw an
 "unsupported" error.

 Refer to the specific documentation for your database
 driver for more information.

 **Arguments**:
  * `literal`: [MaxLiteral](./MaxLiteral)

       The literal to stringify for the underlying database.
  * `options`?: `object`

       Options for the stringify process. These are often database
            driver specific. However, one common option is the `as`
            option, which will allow you to give your literal an alias.

 **Return value**: `string`

   The literal, converted into the proper string for the underlying
   database.


<br>

### **<a id="method-_minLiteralToString"></a>method `QueryGeneratorBase::_minLiteralToString`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`literal`: [MinLiteral](./MinLiteral),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/connection/query-generator-base.js#L262)
Convert an [MinLiteral](./MinLiteral) into a
 string representation for the underlying database.

 It is expected that each database driver will implement
 this method. By default it will simply throw an
 "unsupported" error.

 Refer to the specific documentation for your database
 driver for more information.

 **Arguments**:
  * `literal`: [MinLiteral](./MinLiteral)

       The literal to stringify for the underlying database.
  * `options`?: `object`

       Options for the stringify process. These are often database
            driver specific. However, one common option is the `as`
            option, which will allow you to give your literal an alias.

 **Return value**: `string`

   The literal, converted into the proper string for the underlying
   database.


<br>

### **<a id="method-_sumLiteralToString"></a>method `QueryGeneratorBase::_sumLiteralToString`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`literal`: [SumLiteral](./SumLiteral),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/connection/query-generator-base.js#L288)
Convert an [SumLiteral](./SumLiteral) into a
 string representation for the underlying database.

 It is expected that each database driver will implement
 this method. By default it will simply throw an
 "unsupported" error.

 Refer to the specific documentation for your database
 driver for more information.

 **Arguments**:
  * `literal`: [SumLiteral](./SumLiteral)

       The literal to stringify for the underlying database.
  * `options`?: `object`

       Options for the stringify process. These are often database
            driver specific. However, one common option is the `as`
            option, which will allow you to give your literal an alias.

 **Return value**: `string`

   The literal, converted into the proper string for the underlying
   database.


<br>

### **<a id="method-constructor"></a>method `QueryGeneratorBase::constructor`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`connection`?: [Connection](./ConnectionBase),<br>): `QueryGeneratorBase`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/connection/query-generator-base.js#L50)
Construct a new query generator.

 **Arguments**:
  * `connection`?: [Connection](./ConnectionBase)

       The connection that this interface is for. Sometimes the connection
            isn't yet available when creating the query generator, so this argument
            is optional. When provided to a [Connection](./ConnectionBase), the connection
            will call [QueryGenerator.setConnection](./QueryGeneratorBase#user-content-method-setConnection) with itself to set
            the connection for the query generator.

 **Return value**: `QueryGeneratorBase`


<br>

### **<a id="method-escape"></a>method `QueryGeneratorBase::escape`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`args`,<br>)** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/connection/query-generator-base.js#L98)
This call proxies to [Connection.escape](./ConnectionBase#user-content-method-escape).
 Refer to the documentation of that method for more information.

 **Arguments**:
  * `args`

 **See also**: [Connection.escape](./ConnectionBase#user-content-method-escape)



<br>

### **<a id="method-escapeID"></a>method `QueryGeneratorBase::escapeID`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`args`,<br>)** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/connection/query-generator-base.js#L106)
This call proxies to [Connection.escapeID](./ConnectionBase#user-content-method-escapeID).
 Refer to the documentation of that method for more information.

 **Arguments**:
  * `args`

 **See also**: [Connection.escapeID](./ConnectionBase#user-content-method-escapeID)



<br>

### **<a id="method-getConnection"></a>method `QueryGeneratorBase::getConnection`(): [Connection](./ConnectionBase)** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/connection/query-generator-base.js#L68)
Get the [Connection](./ConnectionBase) bound to this
 query generator.

 **Return value**: [Connection](./ConnectionBase)

   The connection bound to this query generator. A connection
   should always be bound before any generating methods of
   the class are called.


<br>

### **<a id="method-getFieldDefaultValue"></a>method `QueryGeneratorBase::getFieldDefaultValue`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`field`: [Field](./Field),<br>&nbsp;&nbsp;&nbsp;&nbsp;`fieldName`: `string`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `any`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/connection/query-generator-base.js#L342)
Get the "default value" for the given field
 for the underlying database. This is used
 primarily for "CREATE TABLE" statements.

 By default, the implementation of this method
 is empty. It is expected that each database driver
 will implement their own version of this method.

 **Arguments**:
  * `field`: [Field](./Field)

       The field instance we are getting a "default value"
            from.
  * `fieldName`: `string`

       The name of the field that we are getting the "default value"
            from. This should always be the same as `field.fieldName`.
  * `options`?: `object`

       Options for the operation. These will likely be connection
            specific. Please refer to the documentation of your specific
            connection for more details.

 **Return value**: `any`

   Though in most cases this method will return a string for
   most database drivers in most situations, it may return other
   types as well, such as literals, or other raw values.
   Please refer to the documentation of your specific
   connection for more details.


<br>

### **<a id="method-getIndexFieldsFromFieldIndex"></a>method `QueryGeneratorBase::getIndexFieldsFromFieldIndex`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`field`: [Field](./Field),<br>): `Array<Array<string>>`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/connection/query-generator-base.js#L388)
Take a [Field](./Field) instance, and generate
 all index fields for this `field`.

 The `index` property on a [Field](./Field) is used
 to generate indexes for the field. If a `true` value
 is encountered in the `index`, it means "this field".
 If another field name is encountered in the `index` property,
 then that means "combine this field with the specified field"
 (to create a combined index). Take the following example:
 ```javascript
 ...
 firstName: {
   ...
   index: [
     true,
     'lastName',
     [ 'email', 'lastName' ],
   ]
 }
 ...
 ```
 This will create three indexes for this "firstName" column in the database:
 1) `true` = Index the `firstName` column by itself (`idx_users_firstName`)
 2) `lastName` = Combine `firstName` and `lastName` to create a combined index (`idx_users_firstName_lastName`)
 3) `[ 'email', 'lastName' ]` = Combine `firstName` with `email` and `lastName` to create a combined index involving three columns (`idx_users_firstName_email_lastName`)
 Using the above example, this method would return the following:
 ```javascript
 [
   [ 'firstName' ],
   [ 'firstName', 'lastName' ],
   [ 'firstName', 'email', 'lastName' ],
 ]
 ```
 Which is the list of indexes, and the fields to index for each index.

 **Arguments**:
  * `field`: [Field](./Field)

       The field used to pull the `index` property from.

 **Return value**: `Array<Array<string>>`

   Return an array of arrays, where the top-level array lists the
   indexes, and each sub-array lists the fields to combine into an
   index.


<br>

### **<a id="method-setConnection"></a>method `QueryGeneratorBase::setConnection`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`connection`: [Connection](./ConnectionBase),<br>): [QueryGenerator](./QueryGeneratorBase)** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/connection/query-generator-base.js#L81)
Set the [Connection](./ConnectionBase) bound to this
 query generator.

 **Arguments**:
  * `connection`: [Connection](./ConnectionBase)

       The connection to bind to this query generator.

 **Return value**: [QueryGenerator](./QueryGeneratorBase)

   Return `this` to allow for chaining.


<br>

### **<a id="method-stackAssign"></a>method `QueryGeneratorBase::stackAssign`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`obj`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`args`,<br>)** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/connection/query-generator-base.js#L90)
This call proxies to [Connection.stackAssign](./ConnectionBase#user-content-method-stackAssign).
 Refer to the documentation of that method for more information.

 **Arguments**:
  * `obj`
  * `args`

 **See also**: [Connection.stackAssign](./ConnectionBase#user-content-method-stackAssign)



<br>

### **<a id="method-toConnectionString"></a>method `QueryGeneratorBase::toConnectionString`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`queryEngine`: [QueryEngine](./QueryEngine),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `string`** [📜](https://github.com/th317erd/mythix-orm/blob/main/lib/connection/query-generator-base.js#L311)
Take a [QueryEngine](./QueryEngine) instance and
 convert it into a query. For SQL type databases
 this would turn a [QueryEngine](./QueryEngine) into a
 `SELECT` statement. For other types of databases,
 this should return a "fetch" query--or string representation
 of such a query--in the database's native query language.

 **Arguments**:
  * `queryEngine`: [QueryEngine](./QueryEngine)

       The query engine instance to stringify.
  * `options`?: `object`

       Connection and operation specific options. These
            generally aren't needed, but are provided in case
            the underlying connection needs them.

 **Return value**: `string`

   A "fetch" query in the databases native query language,
   generated from the provided `queryEngine`.


<br>



<br>



