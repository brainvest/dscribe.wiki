### No deliberate constraints on **data model**
Dscribe should be designed and implemented in a way to minimize imposed constraints on business data model. Some examples of such synthetic constraints are:
* only working with special name or data-type for primary keys
* only working if all primary keys are different
Of course, it would be very difficult to support all data models, but when comparing different approaches to any feature in dscribe, a strong emphasis should be put on avoiding such restrictions. In future, existing restrictions should be gradually removed.

### No assumption that the dscribe engine is the only application reading/writing to the database
For example, this means avoiding application-enforced integrity constraints, unnecessary caches, etc

### Ability to be extended by code, or be used as a module of a larger application