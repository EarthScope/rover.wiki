# Release procedure & updating the rover package on PyPI

1. In development environment run `./dev/new-version.sh #.#.#` to build new Python2-3 installable code.

1. If not done in previous script, tag `master` branch with release version (`git tag v#.#.#`) and push changes and tags to repo (`git push --tags`)

1. Change to rover23 directory, `cd ../rover23`

1. Rebuild the source distribution by issuing:

    ```
    python setup.py sdist
    ```

1. Upload the new distribution to PyPI (you will be asked for the necessary username and password:)

    ```
    twine upload dist/*
    ```
