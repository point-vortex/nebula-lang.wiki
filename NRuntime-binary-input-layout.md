## Instructions binary layout
#### FETCH
1. __2 bytes__ instruction.
2. __4 bytes__ identifier size.
3. __n bytes__ identifier payload.

#### STORE
1. __2 bytes__ instruction.
2. __4 bytes__ identifier size.
3. __n bytes__ identifier payload.

#### PUSH
String:
1. __2 bytes__ instruction.
2. __2 bytes__ data type.
3. __n bytes__ payload.

Numeric
1. __2 bytes__ instruction.
2. __2 bytes__ data type.
2. __4 bytes__ payload size.
3. __n bytes__ payload.
