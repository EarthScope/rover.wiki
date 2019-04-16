# Release procedure & updating the rover package on PyPI

Once a new release has been tagged in the `master` branch, [according to the guidelines](https://github.com/iris-edu/rover/wiki/Development#cutting-releases).

1. Make sure the generated docs are up to date by running `./dev/make-help.docs.sh` script and checking that any changes are committed.

1. In development environment run `./dev/new-version.sh #.#.#` to build new Python2-3 installable code.

1. If no problems, push changes and tags and update version for master as instructed by script.

1. Change to rover23 directory, `cd ../rover23`

1. Rebuild the source distribution by issuing:
    ```
    python setup.py sdist
    ```

1. Upload the new distribution to PyPI (you will be asked for the necessary username and password:)
    ```
    twine upload dist/*
    ```

## Test releases

Test releases can be pushed to the test PyPI system and used according to these instructions:
https://packaging.python.org/guides/using-testpypi/

Uploads become:

    twine upload --repository-url https://test.pypi.org/legacy/ dist/*


`pip` usage then becomes:


    pip install --index-url https://test.pypi.org/simple/ --extra-index-url https://pypi.org/simple rover

