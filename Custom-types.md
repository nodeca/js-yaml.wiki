### new Schema ({ include, implicit, explicit })

Constructs an object to use by the loader via the `schema` setting described
above. Schemas are collections of YAML type objects collected in `implicit`
and `explicit` arrays. The loader will try to resolve each plain scalar in a
document using the resolver function associeted with each type in the implicit
list. If a node has an explicit tag, the loader will look for it in the both
lists. `include` is an array of super schemas. When compiling a schema, the
loader will take types in bottom-top order; the specified schema comes first,
and all of super schemas come next in order of they are placed in the include
list. Recursively.

NOTE: Schemas must be immutable. So, it's better to use CONSTANT_LIKE_NAMES for
them.

There are predifined schemas in JS-YAML: `DEFAULT_FULL_SCHEMA`,
`DEFAULT_SAFE_SCHEMA`, `CORE_SCHEMA`, `JSON_SCHEMA`, and `FAILSAFE_SCHEMA`.


### new Type (tag, { loader, dumper })

Constructs a YAML type definition object. Such objects are used for validation,
resolving, interpreting, and representing of primitive YAML nodes: scalars
(strings), sequences (arrays), and mappings (objects). The second argument is an
object of two keys: `loader` and `dumper`. At least one of these must be
specified. Both of the keys are objects too.

loader:

- `kind` (required) - string identifier ("string", "array", or "object")
  restricts type of acceptable nodes.
- `resolver` (optional) - function of two arguments: `object` is a primitive
  YAML node to resolve and `explicit` is a boolean value. When a type is
  contained in the implicit list of a schema, and a node has no explicit tag on
  it, `explicit` will be false. Otherwise, it will be true.

dumper:

- `kind` (required) - string identifier restricts type of acceptable objects.
  Allowed values are: "undefined", "null", "boolean", "integer", "float",
  "string", "array", "object", and "function".
- `instanceOf` (optional) - allows to restrict acceptable objects with exactly
  one class. i.e. constructor function.
- `predicate` (optional) - function of one argument. It takes an object and
  returns true to accept and false to discard.
- `representer` (optional) - function intended to convert objects to simple,
  "dumpable" form. That is a string, an array, or a plain object.


### NIL

Special object used in type resolvers/representers to report failure of the
resolving/representing process. If your type handler cannot to process the given
object, it should return NIL.
