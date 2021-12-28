### Publishing to test.pypi

1. Config the repository `$ poetry config repositories.testpypi https://test.pypi.org/legacy/`
2. build the package with `$ poetry build`
3. test run `$ poetry publish -r testpypi -u <username> -p <password> --dry-run`
4. publish with `$ poetry publish -r testpypi -u <username> -p <password>`
5. test install with `$ pip install --index-url https://test.pypi.org/simple/ --extra-index-url https://pypi.org/simple pybedlite`

### Publishing to PyPi
1. **make sure you're on the `main` branch**
2. remove the `-dev` suffix in the version in the `pyproject.toml` file, for example to bump from `0.0.2-dev` to `0.0.3`: 
```
$ poetry version 0.0.3
```
3. build the package with `$ poetry build`
4. test run `$ poetry publish --dry-run`
5. publish with `$ poetry publish`
6. tag the release, and update release notes on github
7. bump the minor version in the `pyproject.toml` file, for example to bump from `0.0.2` to `0.0.3-dev`:
```
$ poetry version 0.0.3-dev
```