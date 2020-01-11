This is to organize service naming in the entire framework. Considering the versioning, the name has to specify version of service as well.

For Example: accounting-v1, customer-v2, ....

For each service, we specify the `spring.application.name` and it has to follow the pattern.

In order to use it, add `@EnableApplicationName` in a configuration class. 