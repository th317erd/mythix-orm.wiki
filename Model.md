# class `Model`

The base Model class for Mythix ORM.
 Every Mythix ORM model should inherit
 from this class. This class provides
 support for all model operations in
 Mythix ORM.




<br>

**Notes**:
  * Many model methods have both static and instance
   methods of the same name that do the same thing.
   This is because it is common to access Model
   methods directly on the model as well as an
   instance. For example, [Model](./Model) is both
   a static method, and an instance method.
  * An underscore prefix on a method in Mythix ORM
   implies that this method should not be overloaded
   unless you know exactly what you are doing.
   It also implies that there is another method
   that can and should be overloaded instead.
#### <a name="property-_isMythixModel"></a>static property `Model::_isMythixModel`: `boolean` = `true`
> This property assists with type checking.


<br>

#### <a name="method-_getConnection"></a>method `Model::_getConnection`(`connection`?: [Connection](./ConnectionBase))
> See [static _getConnection](./Model#method-static-_getConnection).
>
> **Arguments**:
>   * `connection`?: [Connection](./ConnectionBase)
>      > An optional connection that can be provided.
>      >      If provided, it will simply be returned.
>      >      Otherwise, if not provided, or a falsy value,
>      >      then attempt to fallback to `modelInstance._connection`,
>      >      if that also fails to find a connection, the finally
>      >      the method will call [static _getConnection](./Model#method-static-_getConnection)
>      >      to get the bound connection, if any is available.
>
> **Return value**: [Connection](./ConnectionBase)
>
> **Notes**:
>   * Pay attention that unlike [static _getConnection](./Model#method-static-_getConnection)
   this checks the model's instance for `._connection` property. If that is
   a valid connection, then it will be returned before the bound
   connection. This is helpful when you have chosen not to bind
   a connection to your models. This will allow you to provide a
   connection directly when you create the model, which can make
   interacting with the model less tiresome. i.e. `new Model(null, { connection })`.


<br>

#### <a name="method-static-_getConnection"></a>static method `Model::_getConnection`(`connection`?: [Connection](./ConnectionBase))
> Get the underlying connection bound to
>  the model's class. Connection binding is
>  optional, so this method can also be provided
>  a connection. If a connection is provided, then
>  it will simply be returned. Because Mythix ORM
>  has no globals, this is a design pattern to
>  supply a connection if you have one available,
>  or fallback to a "bound" connection (if one can
>  be found).
>
> **Arguments**:
>   * `connection`?: [Connection](./ConnectionBase)
>      > An optional connection that can be provided.
>      >      If provided, it will simply be returned.
>      >      Otherwise, if not provided, or a falsy value,
>      >      then attempt to fallback to the bound connection,
>      >      if any is available.
>
> **Return value**: [Connection](./ConnectionBase)


<br>

#### <a name="method-static-bindConnection"></a>static method `Model::bindConnection`(`connection`?: [Connection](./ConnectionBase))
> A [Connection](./ConnectionBase) instance will call
>  this method on a [Model](./Model) class to
>  bind the model to the connection. Overload
>  this to change the behavior of binding connections
>  to models. This method should return a model
>  class. The default behavior is to return
>  `this` class. However, you might return a
>   different class for example if you generated
>   a new class that inherited from `this` class.
>
> **Arguments**:
>   * `connection`?: [Connection](./ConnectionBase)
>      > The connection instance to bind to
>      >      this model class.
>
> **Return value**: class extends [Model](./Model)


<br>

#### <a name="method-static-defaultScope"></a>static method `Model::defaultScope`(`connection`?: [Connection](./ConnectionBase))
> One can apply a "default scope" to any model simply
>  by providing this static method on the model. By
>  default it will simply return the [QueryEngine](./QueryEngine)
>  instance (a query) that it was provided.
> 
>  The way this works is simple. The caller provides the
>  query as the first and only argument. The user, by
>  overloading this method can then easily modify this
>  provided query, changing the "default scope" whenever
>  the model is used for queries. For example, let's say
>  you have a User model, and by default, you only want
>  to query against Users that have their `active` column
>  set to `true`. In order to do this, you could easily
>  provide a `static defaultScope` method on your model
>  class that would modify the base query. See the following example:
>
> **Examples**:
>  * ```typescript
>    class User extends Model {
>      static defaultScope(baseQuery) {
>        // `baseQuery` is equal to `User.where`
>        // without a default scope.
>        return baseQuery.active.EQ(true);
>      }
>    }
>    ```
>
> **Arguments**:
>   * `connection`?: [Connection](./ConnectionBase)
>      > An optional connection to pass through.
>      >      This is needed if your models are not
>      >      bound to a connection.
>
> **Return value**: class [QueryEngine](./QueryEngine)


<br>

#### <a name="method-static-getConnection"></a>static method `Model::getConnection`(`connection`?: [Connection](./ConnectionBase))
> Get the underlying connection bound to
>  the model's class. Connection binding is
>  optional, so this method can also be provided
>  a connection. If a connection is provided, then
>  it will simply be returned. Because Mythix ORM
>  has no globals, this is a design pattern to
>  supply a connection if you have one available,
>  or fallback to a "bound" connection (if one can
>  be found). **This method should be overloaded if
>  you wish to provide your own connection for a
>  model**.
>
> **Arguments**:
>   * `connection`?: [Connection](./ConnectionBase)
>      > An optional connection that can be provided.
>      >      If provided, it will simply be returned.
>      >      Otherwise, if not provided, or a falsy value,
>      >      then attempt to fallback to the bound connection,
>      >      if any is available.
>
> **Return value**: [Connection](./ConnectionBase)


<br>

#### <a name="method-static-getForeignKeyFieldsMap"></a>static method `Model::getForeignKeyFieldsMap`(`connection`?: [Connection](./ConnectionBase))
> Return the foreign key relationships for the model.
>
> **Arguments**:
>   * `connection`?: [Connection](./ConnectionBase)
>      > An optional connection to pass through.
>      >      This is needed if your models are not
>      >      bound to a connection.
>
> **Return value**: `Map<string, array<object>>`
>  > The format is `Map[modelName] = [ { targetFieldName, sourceFieldName }, ... ]`


<br>

#### <a name="method-static-getForeignKeysTargetField"></a>static method `Model::getForeignKeysTargetField`(`connection`?: [Connection](./ConnectionBase), `modelName`: `string`, `fieldName`: `string`)
> Get a specific foreign key field's relationship
>  information. This will be what is stored in the
>  relationship field map for the specified target
>  field.
>  See [static getForeignKeyFieldsMap](./Model#method-static-getForeignKeyFieldsMap) for more information.
>
> **Arguments**:
>   * `connection`?: [Connection](./ConnectionBase)
>      > An optional connection to pass through.
>      >      This is needed if your models are not
>      >      bound to a connection.
>   * `modelName`: `string`
>      > The model name for which you wish to fetch
>      >      foreign key fields from.
>   * `fieldName`: `string`
>      > The field name for which you wish to fetch
>      >      foreign key relational information about.
>
> **Return value**: `object<{ targetFieldName, sourceFieldName }>`
>  > This will be the relationship info for this foreign key field
>  >    which will be an object of the shape `{ targetFieldName, sourceFieldName }`.


<br>

#### <a name="method-static-getForeignKeysTargetFieldNames"></a>static method `Model::getForeignKeysTargetFieldNames`(`connection`?: [Connection](./ConnectionBase), `modelName`: `string`)
> Return all the foreign key target field names.
>  This will return the target field names of all
>  foreign key fields specified on the model.
>
> **Arguments**:
>   * `connection`?: [Connection](./ConnectionBase)
>      > An optional connection to pass through.
>      >      This is needed if your models are not
>      >      bound to a connection.
>   * `modelName`: `string`
>      > The model name for which you wish to fetch
>      >      foreign key fields from.
>
> **Return value**: `Array<string>`
>  > The format is `Array[] = modelName`


<br>

#### <a name="method-static-getForeignKeysTargetModelNames"></a>static method `Model::getForeignKeysTargetModelNames`(`connection`?: [Connection](./ConnectionBase))
> Return all the foreign key target model names. This will be
>  all models targeted by all foreign keys defined by
>  foreign key fields on this model. This will only
>  return the models name's.
>
> **Arguments**:
>   * `connection`?: [Connection](./ConnectionBase)
>      > An optional connection to pass through.
>      >      This is needed if your models are not
>      >      bound to a connection.
>
> **Return value**: `Array<string>`
>  > The format is `Array[] = modelName`


<br>

#### <a name="method-static-getForeignKeysTargetModels"></a>static method `Model::getForeignKeysTargetModels`(`connection`?: [Connection](./ConnectionBase))
> Return all the foreign key target models. This will be
>  all models targeted by all foreign keys defined by
>  foreign key fields on this model.
>
> **Arguments**:
>   * `connection`?: [Connection](./ConnectionBase)
>      > An optional connection to pass through.
>      >      This is needed if your models are not
>      >      bound to a connection.
>
> **Return value**: `Map<string, Model>`
>  > The format is `Map[modelName] = Model`


<br>

#### <a name="method-static-getModelName"></a>static method `Model::getModelName`()
> Get the model name for this model. By default
>  this will be the name of the class itself, i.e.
>  `this.name`.
>
> **Return value**: `string`
>  > The name the model.


<br>

#### <a name="method-static-getPluralModelName"></a>static method `Model::getPluralModelName`()
> Get the plural model name for this model. By default
>  this will be the singular name of the model, converted
>  to plural using the [Inflection](https://github.com/dreamerslab/node.inflection)
>  library.
>
> **Return value**: `string`
>  > The name the model in plural form.
>
> **Notes**:
>   * This will return the "plural" name of the model.
>
> **See also**: [static getSingularName](./Model#method-static-getSingularName)


<br>

#### <a name="method-static-getQueryEngine"></a>static method `Model::getQueryEngine`(`connection`?: [Connection](./ConnectionBase), `options`?: `object`)
> This method is called any time a `Model.where` or
>  `Model.$` property is accessed. It returns a query,
>  based off this model class (as the root model).
>  It will first call [static getUnscopedQueryEngine](./Model#method-static-getUnscopedQueryEngine)
>  to get the root query for the model, and then it will
>  call [static defaultScope](./Model#method-static-defaultScope) to apply any
>  default scope to the root query. Finally, it will return
>  the query to the user to start interacting with.
>
> **Arguments**:
>   * `connection`?: [Connection](./ConnectionBase)
>      > An optional connection to pass through.
>      >      This is needed if your models are not
>      >      bound to a connection.
>   * `options`?: `object`
>      > Any extra options to pass to the [QueryEngine](./QueryEngine)
>      >      constructor.
>
> **Return value**: [QueryEngine](./QueryEngine)


<br>

#### <a name="method-static-getQueryEngineClass"></a>static method `Model::getQueryEngineClass`(`connection`?: [Connection](./ConnectionBase))
> This method is called every time a `Model.where`
>  or `Model.$` property is accessed. It should return
>  a class that inherits from (or is) `QueryEngine`. By default,
>  it will call `this.getConnection().getQueryEngineClass()`
>  to get the query class defined in the connection
>  options. Though this can be overloaded per-model
>  (creating a different type of `QueryEngine` per-model),
>  the `QueryEngine` class to instantiate to use for queries will
>  generally be supplied by the connection.
>
> **Arguments**:
>   * `connection`?: [Connection](./ConnectionBase)
>      > An optional connection to pass through.
>      >      This is needed if your models are not
>      >      bound to a connection.
>
> **Return value**: class [QueryEngine](./QueryEngine)


<br>

#### <a name="method-static-getSingularName"></a>static method `Model::getSingularName`()
> Get the model name for this model. By default
>  this will be the name of the class itself, i.e.
>  `this.name`.
>
> **Return value**: `string`
>  > The name the model in singular form.
>
> **Notes**:
>   * This will return the "singular" name of the model
   which is the same as [static getModelName](./Model#method-static-getModelName).
>
> **See also**: [static getPluralModelName](./Model#method-static-getPluralModelName)


<br>

#### <a name="method-static-getTableName"></a>static method `Model::getTableName`(`connection`?: [Connection](./ConnectionBase))
> Get the table name for this model. By default
>  Mythix ORM will take the model's name, and convert
>  it to snake_case.
>
> **Arguments**:
>   * `connection`?: [Connection](./ConnectionBase)
>      > An optional connection to pass through.
>      >      This is needed if your models are not
>      >      bound to a connection.
>
> **Return value**: `string`
>  > The name of the table for this model.


<br>

#### <a name="method-static-getUnscopedQueryEngine"></a>static method `Model::getUnscopedQueryEngine`(`connection`?: [Connection](./ConnectionBase), `options`?: `object`)
> This method is called any time a `query.unscoped()`
>  call is made. It will return the query's "root class"
>  `where` with no [static defaultScope](./Model#method-static-defaultScope)
>  scope applied. Calling "unscoped()" will reset the query,
>  so make sure you always call it first: `Model.where.unscoped()...`
>
> **Arguments**:
>   * `connection`?: [Connection](./ConnectionBase)
>      > An optional connection to pass through.
>      >      This is needed if your models are not
>      >      bound to a connection.
>   * `options`?: `object`
>      > Any extra options to pass to the [QueryEngine](./QueryEngine)
>      >      constructor.
>
> **Return value**: [QueryEngine](./QueryEngine)


<br>

#### <a name="method-static-isForeignKeyTargetModel"></a>static method `Model::isForeignKeyTargetModel`(`connection`?: [Connection](./ConnectionBase), `modelName`: `string`)
> Check if the specified model is a model
>  pointed to by a foreign key field.
>
> **Arguments**:
>   * `connection`?: [Connection](./ConnectionBase)
>      > An optional connection to pass through.
>      >      This is needed if your models are not
>      >      bound to a connection.
>   * `modelName`: `string`
>      > The model name for which you wish to fetch
>      >      foreign key fields from.
>
> **Return value**: `boolean`
>  > `true` if the specified `modelName` model is pointed
>  >    to by one of the foreign key fields, `false` otherwise.


<br>

#### <a name="method-static-isModel"></a>static method `Model::isModel`(`value`: `any`)
> Check to see if the provided value is
>  an *instance* of a Mythix ORM [Model](./Model).
>  Unlike [static isModelClass](./Model#method-static-isModelClass), which
>  checks if a *class* is a [Model](./Model), this will check
>  to see if an *instance* is an instance of a
>  Mythix ORM [Model](./Model). It will return
>  `true` if the provided value is an `instanceof`
>  [Model](./Model), or if the value's `constructor`
>  property has a truthy `_isMythixModel` property
>  (`value.constructor._isMythixModel`).
>
> **Arguments**:
>   * `value`: `any`
>      > Value to check.
>
> **Return value**: `boolean`


<br>

#### <a name="method-static-isModelClass"></a>static method `Model::isModelClass`(`value`: `Function`)
> Use this method to check if a class
>  is a Mythix ORM model. It will return
>  `true` if the provided value is a class
>  that inherits from [Model](./Model), or
>  if the provided value has an attribute
>  named `_isMythixModel` that is truthy.
>
> **Arguments**:
>   * `value`: `Function`
>      > Value to check.
>
> **Return value**: `boolean`


<br>

#### <a name="method-static-toString"></a>static method `Model::toString`(`showFields`?: `boolean`)
> Like everywhere in Javascript, we can
>  call `.toString()` to a get a string
>  representation of our [Model](./Model)
>  *class*. The optional `showFields` argument,
>  if true, will list the models fields as well.
>  Without the `showFields` argument, the model
>  name alone will be returned as a string.
>
> **Arguments**:
>   * `showFields`?: `boolean`
>      > If `true`, then list the models fields.
>
> **Return value**: `string`


<br>



<br>



