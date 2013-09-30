Loader has couple of additional options, needed only for debug/development:

- `validate` _(default: true)_ - enables/disables input stream validation
  (unprintable symbols and other YAML requirements). If you are sure about
  input - set false to get small speed boost
- `legacy` _(default: false)_ - makes the loader to expect YAML 1.1 documents if
  such documents have no explicit %YAML directive.
- `resolve` _(default - true)_ enables/disables resolving plain scalars without
  any explicit tag. When false, all plain scalars will loaded as strings
  (that will improve loading speed).

