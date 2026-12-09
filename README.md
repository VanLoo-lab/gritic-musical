# gritic-musical

This package installs the GRITIC fork of MuSiCal for use in `gritic-pipeline`.

## Install

`gritic-musical` requires Python 3.13 or newer and follows [SPEC 0](https://scientific-python.org/specs/spec-0000/) for minimum Python and core scientific package versions. Installing from source also requires Git. From a checkout of this repository, run one of the following in the intended environment.

```sh
python -m pip install .
# or
uv pip install .
```

To install directly from the GitHub repository, use either command below.

```sh
python -m pip install 'git+https://github.com/VanLoo-lab/gritic-musical.git'
# or
uv pip install 'git+https://github.com/VanLoo-lab/gritic-musical.git'
```

Run `python -c "import gritic_musical"` to check the installation. The Python import is `gritic_musical`.

The first source build downloads the required revision of Park Lab’s MuSiCal (`2b0c246972376911893b65868c1b756671ef3436`). For an offline build, set `GRITIC_MUSICAL_UPSTREAM` to the absolute path of a local MuSiCal clone containing that revision and make the Python build and runtime dependencies available locally. A cached wheel can be installed directly.

## Licence

The patch source distribution is available under the [MIT licence](LICENSE).

Harvard’s academic licence covers the original MuSiCal source. As an end user, you may use and modify that source only for internal non-commercial research, and redistribution of MuSiCal or a modified copy requires prior permission under Harvard’s licence terms. Publications using its results must include appropriate attribution. Portions of the installed `gritic_musical.cornet` solver adapted from Park Lab’s Sonata v0.1.0 carry Park Lab’s MIT copyright and permission notice. [MuSiCal licence and citation](https://github.com/parklab/MuSiCal/blob/2b0c246972376911893b65868c1b756671ef3436/LICENSE) · [Sonata repository](https://github.com/parklab/Sonata)
