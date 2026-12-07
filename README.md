MONARC website
==============

# Installation

```bash
$ git clone https://github.com/monarc-project/monarc-project.github.io
$ cd monarc-project.github.io/
$ poetry install
```

# Deployment

## Check and publish

You can directly push your changes, but it is preferable to first check locally:

```bash
# generation of the static website:
$ poetry run make html
# or test with the development server:
$ poetry run make devserver
```

Run the build inside Poetry's environment so Pelican can load the declared
Markdown and Typogrify dependencies. A globally installed `pelican` may use a
different Python environment. Run `poetry install` first if the environment has
not been created yet.

In case if `make devserver` command fails, it can be replaced with:
```
# only once:
$ poetry run python -m pip install invoke
$ poetry run invoke build

# to start dev server:
$ poetry run invoke serve
```


Once everything looks fine, publish the changes:


```bash
$ git commit -S -am "<your comment>"
$ git push origin source
```

The website will be automatically generated thanks to GitHub Actions and the
result deployed on the MONARC GitHub Organization Pages
(available [here](https://www.monarc.lu)).
