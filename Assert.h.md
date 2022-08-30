## Reference

Contains assert macros for AGE projects.
Those asserts are striped out on the NDEBUG environment, so under no circumstances **you should not pass as check function with side effects**

If assert is failed it will set debug break. The syntax for calling the assert is 
``` c++
AGE_ASSERT(check, [message, ...])
```
If called without a message, on fail it will produce an error message "Assertion '{check}' failed at {file_name}:{line}".

If called with message it will produce an error message "Assertion failed: {message}"
After the message there can be provided arguments for formatting, as we use [spdlog library](https://github.com/gabime/spdlog) for logging.

### Macros
|  | Name                 | Description                                                        |
|--|----------------------|--------------------------------------------------------------------|
|  | AGE_ASSERT(...)      | Assertion for application. Calls AGE_ERROR() macro under the hood. |
|  | AGE_CORE_ASSERT(...) | Assertion for engine. Calls AGE_CORE_ERROR() macro under the hood. |