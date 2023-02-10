Generally, there are 5 pieces of information used to locate data:

1. **Data-processing level** (_sometimes optional_)
1. **Name of the node that created the data product** (_sometimes optional; when required, it may also be necessary to specify the module name_)
1. **Product name** (required)
1. **Process name** (_not yet required_)
1. **C++ type** (_not yet required_)

Up until now, Meld requires items 1, 2 and 3.  The process name is not yet required, and although the product's C++ type is necessary, it is not (yet) used to disambiguate between different types.  For example, it is not possible for the same node to create two products with the same name but different C++ types.

### Lookup policy

- 