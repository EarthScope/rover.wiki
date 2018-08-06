# Release procedure & updating the rover package on PyPI

1. Bump last value in version at `setup.py`

1. Check `setup.py` for anything that needs to be updated.  Overview:
    https://packaging.python.org/distributing/#configuring-your-project

1. Tag `master` branch with release version (`git tag v#.#.#`) and push changes and tags to repo (`git push --tags`)

1. Remove the `dist` subdirectory if it exists

1. Rebuild the source distribution by issuing:

    ```
    python setup.py sdist
    ```

1. Upload the new distribution to PyPI (you will be asked for the necessary username and password:)

    ```
    twine upload dist/*
    ```
