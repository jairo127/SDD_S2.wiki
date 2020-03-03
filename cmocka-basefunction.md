# Fonctions de test basique de CMocka

Compilation avec cmocka
```
gcc *.c -o tests -Wall -Wextra -l cmocka
```

```
void 	assert_true (scalar expression)
 	Assert that the given expression is true.
 
void 	assert_false (scalar expression)
 	Assert that the given expression is false.
 
void 	assert_return_code (int rc, int error)
 	Assert that the return_code is greater than or equal to 0.
 
void 	assert_non_null (void *pointer)
 	Assert that the given pointer is non-NULL.
 
void 	assert_null (void *pointer)
 	Assert that the given pointer is NULL.
 
void 	assert_ptr_equal (void *a, void *b)
 	Assert that the two given pointers are equal.
 
void 	assert_ptr_not_equal (void *a, void *b)
 	Assert that the two given pointers are not equal.
 
void 	assert_int_equal (int a, int b)
 	Assert that the two given integers are equal.
 
void 	assert_int_not_equal (int a, int b)
 	Assert that the two given integers are not equal.
 
void 	assert_float_equal (float a, float b, float epsilon)
 	Assert that the two given float are equal given an epsilon.
 
void 	assert_float_not_equal (float a, float b, float epsilon)
 	Assert that the two given float are not equal given an epsilon.
 
void 	assert_string_equal (const char *a, const char *b)
 	Assert that the two given strings are equal.
 
void 	assert_string_not_equal (const char *a, const char *b)
 	Assert that the two given strings are not equal.
 
void 	assert_memory_equal (const void *a, const void *b, size_t size)
 	Assert that the two given areas of memory are equal, otherwise fail.
 
void 	assert_memory_not_equal (const void *a, const void *b, size_t size)
 	Assert that the two given areas of memory are not equal.
 
void 	assert_in_range (LargestIntegralType value, LargestIntegralType minimum, LargestIntegralType maximum)
 	Assert that the specified value is not smaller than the minimum and and not greater than the maximum.
 
void 	assert_not_in_range (LargestIntegralType value, LargestIntegralType minimum, LargestIntegralType maximum)
 	Assert that the specified value is smaller than the minimum or greater than the maximum.
 
void 	assert_in_set (LargestIntegralType value, LargestIntegralType values[], size_t count)
 	Assert that the specified value is within a set.
 
void 	assert_not_in_set (LargestIntegralType value, LargestIntegralType values[], size_t count)
 	Assert that the specified value is not within a set.
```

[Accueil](Home)