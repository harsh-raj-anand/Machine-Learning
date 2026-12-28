# Day-10: Python Decorators

## Notebook

[Python_Decorators_and_Function_Wrappers.ipynb](Python_Decorators_and_Function_Wrappers.ipynb)

## Description

This notebook explains how Python treats functions as objects and how decorators wrap function calls. It builds from basic decorators to wrappers that handle arguments, preserve metadata, measure execution time, repeat calls, count invocations, and safely log exceptions. The mini challenge combines validation and timing decorators for score normalization.

## Topics Covered

- Functions as values and aliases
- Basic decorator structure and `@` syntax
- Forwarding `*args` and `**kwargs` and returning results
- Preserving function metadata with `functools.wraps`
- Measuring execution time with `time.perf_counter()`
- Parameterized and stacked decorators
- Closures and `nonlocal` call counters
- Exception-safe cleanup with `try` and `finally`
- Validating and normalizing scores with stacked decorators
- Time and space complexity of wrapped functions

## Practice

The notebook contains nine exercises and a mini challenge. It checks decorator order, independent counters, invalid parameters, exceptions, empty score lists, and preservation of input data.

## Learning Journey

ChatGPT provides the practice questions and reviews the solutions in this learning journey.
