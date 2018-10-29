# Release procedure & updating the rover package on PyPI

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
