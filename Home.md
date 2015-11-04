# How to push to PyPI

## Setup .pypirc
  * http://peterdowns.com/posts/first-time-with-pypi.html

## Update the package
Update setup.py w/ updated version then:
```
git tag 0.1.1 -m "Description"
git push --tags origin master
```

## Push to PyPi
```python setup.py sdist upload -r pypi```


Reference:
* http://peterdowns.com/posts/first-time-with-pypi.html