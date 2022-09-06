## Class fields
All public fields must be named in PascalCase.
For other types of fields different rules are enforced:
* m_<PascalCase> for protected and private.
* s_<PascalCase> for static.

For an example check [Example Class](#example-class).

## Class methods

Public class methods must be named in PascalCase, while private ones in camelCase.
Getters must be named using only name of the field they are getting (e.g. Health() instead of GetHealth()).
Setters are named like Set<PascalCase> (e.g. SetHealth()).

For an example check [Example Class](#example-class).

## Class structure

Access modifiers should be placed inside a class in this order: 
1. Public
2. Protected
3. Private

Inside the groups by access modifiers members should be sorted in this order:
1. Methods
2. Static methods
3. Fields
4. Static fields

Every group in the list above must be separated with one blank line. Inside groups members should be separated according to the semantics.

## Example Class
``` c++
class Player {
public:
  float Health() const;
  void SetHealth(float health);

  static Player* Instance();

private:
  void thinkSomePrivateThoughts();

private:
  float m_Health;

  static Player* s_Instance;
}
```

## Functions 
Functions outside the classes should be named according to C conventions with snake_case (e.g. make_padded_hex())

## Global Variables
Global variables must be named with g_<PascalCase>.