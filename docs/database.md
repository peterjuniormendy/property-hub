## Agreed data rules

A property must have a valid ID.
For price calculations, include only properties with a valid, non-negative numeric price.
For bedroom calculations, include only properties with a valid bedroom count.
Negative bedrooms are invalid.
A provided bedroom count must be a valid number.
Compare and count property types in lowercase.
Missing bathroom count is allowed; treat it as unknown and exclude it from bathroom calculations.
Price of zero is valid and included in the price calculations.
If a property name is missing, it's displayed as 'No name'.
If a property price is missing, it's displayed as 'Missing price'.
If a property bedrooms is missing, it's displayed as 'Missing bedrooms'.
If a property bathrooms is missing, it's displayed as 'Missing bathrooms'.
All property types are displayed by capitalizing the first letter.
If a property has no type, it is displayed as 'No type'.

## Delete Rule

Soft Delete: User is deleted depending on the role of the user example buyer and seller, everything owned by the user is kept.
