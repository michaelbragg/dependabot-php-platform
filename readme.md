# Dependabot PHP Platform Value

Reduced test case for Dependabot failing to resolve dependencies due to php version not satisfying requirement.

```sh
Problem 1
    - captainhook/captainhook is locked to version 5.29.2 and an update of this package was not requested.
    - captainhook/captainhook 5.29.2 requires symfony/filesystem ^2.7 || ^3.0 || ^4.0 || ^5.0 || ^6.0 || ^7.0 || ^8.0 -> satisfiable by symfony/filesystem[v8.1.2].
    - symfony/filesystem v8.1.2 requires php >=8.4.1 -> your php version (8.4.0; overridden via config.platform, actual: 8.4.24) does not satisfy that requirement.
```
