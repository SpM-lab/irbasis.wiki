# How to build & upload a wheel to PyPi

A wheel can be built as in [our configuration file for Travis CI](https://github.com/SpM-lab/irbasis/blob/master/.travis.yml).

Then, you can upload your wheel to PyPi.
```
twine upload --repository pypi irbasis-*-py2.py3-none-any.whl
```