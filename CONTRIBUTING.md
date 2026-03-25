# Contributing

This file contains information useful for contributing to the Krenalis Python SDK.

## How to test the SDK

1. Create the venv:

  ```
  python3 -m venv .venv
  ```

2. Activate the venv:

  ```
  source .venv/bin/activate
  ```

3. Install the dependencies from `requirements.txt`:

  ```
  python3 -m pip install -r ./requirements.txt
  ```

4. Start the testing server with:

  ```
  python3 krenalis/analytics/test/test_server/server.py
  ```

5. **In another shell**, activate the venv:

  ```
  source .venv/bin/activate
  ```

6. Run the tests:

  ```
  python3 -m pytest -v .
  ```
