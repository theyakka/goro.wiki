# The goro guide

## Route declaration

A route declaration is composed of an **HTTP method**, a **path string** and a **handler**.

The route string can contain any combination of **static**, **wildcard** or **variable** components. Wildcard components are represented as `{name}` and variable components are represented as `{$variable_name}`. Variables **cannot** be nested.
