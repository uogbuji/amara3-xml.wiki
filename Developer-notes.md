# Amara3-xml developer notes

## Release

You need Github & PyPI update access.

    #Update README.md
    vi README.md
    #Upload to PyPI Test then check the package page at https://testpypi.python.org/pypi/amara3-xml
    python setup.py  sdist upload -r pypitest
    #Upload to PyPI
    python setup.py sdist upload -r pypi
    #Select tag name
    export RELEASETAG=v3.0.0a3 #This works for bash. Tweak to taste.
    #Tag release
    git tag -am "Release of version $RELEASETAG" $RELEASETAG #Must be double, not single quotes
    #Push the tag to Github
    git push origin $RELEASETAG
    #Hmm how about git push --tags origin master ?
    #Bump version for next release
    vi lib/version.py

Assumes you've set up `index-servers` in [`~/.pypirc`](https://docs.python.org/2/distutils/packageindex.html#pypirc) akin to:

    # Tells distutils what package indexes you can push to
    [distutils] 
    index-servers =
        pypi
        pypitest

    # authentication details for live PyPI
    [pypi]
    repository: https://pypi.python.org/pypi
    username: {{your_username}}
    password: {{your_password}}

    # authentication details for test PyPI
    [pypitest]
    repository: https://testpypi.python.org/pypi
    username: {{your_username}}
    password: {{your_password}}