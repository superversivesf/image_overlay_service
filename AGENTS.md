Build/Run Commands
==================
Install dependencies: poetry install
Run service: poetry run python main.py
Run with auto-reload: poetry run uvicorn main:app --reload --host 0.0.0.0 --port 8000

Run tests: pytest
Run single test: pytest path/to/test_file.py::test_function_name -v


Code Style Guidelines
=====================

Imports
-------
Order: standard library → third-party → local
Example:
  from fastapi import FastAPI
  from PIL import Image, ImageDraw
  import io

Type Hints
----------
Use type hints consistently for function parameters and return values.
Example: def func(param: str) -> dict:

Function Naming
---------------
Use snake_case for functions and variables.

String Quotes
-------------
Flexible (both single and double quotes acceptable). Be consistent within a file.

Documentation
-------------
Use Google-style docstrings with Args, Returns sections.

Error Handling
--------------
Use try/catch with specific exception types. Log errors appropriately.

Testing
-------
Use pytest. Test files should be named test_*.py.

No linting/formatting tools configured.