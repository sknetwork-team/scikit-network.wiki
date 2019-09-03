# Procedure

There are many ways to make a release. They all consist in:
 * Updating all files mentioning the version number (ie. `HISTORY.rst`,`setup.cfg`,`sknetwork\__init__.py`)
 * Pushing those changes with a commit tag containing the new version number (for proper numbering see [François Durand's package](https://my-toy-package.readthedocs.io/en/latest/readme.html#during-the-life-of-your-package) )
 * Check that Travis builds and deploys to PyPI

The most straightforward way is to follow [François Durand's instructions](https://my-toy-package.readthedocs.io/en/latest/readme.html#during-the-life-of-your-package).

Additionally, after updating all RST files and before pushing a commit tag, you may check whether PyPI will be able to render the package description. To do so:
 * Create a source distribution by entering `python setup.py sdist` in a terminal
 * Check the distribution with Twine (to be installed) with `twine check dist/*`

This should mark the checks as passed and will display an error otherwise. See [this link](https://packaging.python.org/guides/making-a-pypi-friendly-readme/#validating-restructuredtext-markup) for more information.

# Troubleshooting

If Travis builds but does not deploy to PyPI, check the console output of the last build:
 * if Travis does not detect the commit tag, manually create a release on GitHub. This should prompt Travis to launch a new build and deploy
 * if Travis does not accept the repo as valid, check the `.travis.yml` configuration file (look for the `repo` field)
 * do not hesitate to have a thorough look at the Travis log. For instance, in [build 953](https://travis-ci.org/sknetwork-team/scikit-network/jobs/560427507), see how the actual error is hidden at line 737 which does not show by default.

If Travis starts to deploy but fails, make sure you have valid credentials for PyPI deployment. If not, ask Bertrand (nicely).