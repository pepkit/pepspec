# Rust package: peprs

`peprs` is a Rust implementation of the PEP specification. It loads a PEP, applies the sample modifiers and amendments, and gives you a table of samples. You can use it from Rust, from Python, from the command line, or from JavaScript. `peprs` is useful if you have a lot of samples, because it is much faster than `peppy`.

### Code and documentation

* [User documentation and how-to guides](/peprs/)
* [Rust API at docs.rs](https://docs.rs/peprs)
* [Source code at GitHub](https://github.com/pepkit/peprs)

### Quick start

Peprs is on pypi. Install the Python package, which also gives you the `peprs` command, like this:

```
pip install peprs
```

Then you can load a project into Python with this code:

```
import peprs

project = peprs.Project("path/to/project_config.yaml")
print(project.to_polars())
```

You can also load a public project from [PEPhub](https://pephub.databio.org) by its registry path, like `peprs.Project("databio/example:default")`.
