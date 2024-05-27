# Pyndeks

**Pyndeks** is yet another HTML directory indexer. Written in [Python 3](https://www.python.org/). Powered by [Jinja](https://jinja.palletsprojects.com/) and [Bootstrap 5](https://getbootstrap.com/). Depends on [natsort](https://github.com/SethMMorton/natsort).

![Screenshot](screenshot.png)

## Usage

Pyndeks will generate an `index.html` file for each subdirectory in a given top directory.

> [!WARNING]  
> Pyndeks will overwrite any existing `index.html` files!

For example:

```sh
$ tree
.
└── project
    ├── README.md
    ├── requirements.txt
    ├── screenshot.png
    ├── src
    │   └── script.py
    └── tests
        ├── test1.py
        └── test2.py

4 directories, 6 files
```

```sh
$ pyndeks .
Indexing ././
Indexing ./project/
Indexing ./project/src/
Indexing ./project/tests/
```

```sh
$ tree
.
├── index.html
└── project
    ├── README.md
    ├── index.html
    ├── requirements.txt
    ├── screenshot.png
    ├── src
    │   ├── index.html
    │   └── script.py
    └── tests
        ├── index.html
        ├── test1.py
        └── test2.py

4 directories, 10 files
```

### Options

```text
pyndeks [-h] [--ignore IGNORE] [--baseurl BASEURL] topdir

Index generator.

positional arguments:
  topdir             Top directory to index.

options:
  -h, --help         show this help message and exit
  --ignore IGNORE    File containing ignored files.
  --baseurl BASEURL  Base URL for links.
```

## Install from source

```sh
git clone https://github.com/rwnobrega/pyndeks.git
cd pyndeks
pipx install .
```

## License

Pyndeks is licensed under the [MIT license](LICENSE).

## Similar projects

- [Indexer](https://github.com/joshbrunty/Indexer)
- [Generate Index Files](https://github.com/byjokese/Generate-Index-Files)

## Changelog

See [CHANGELOG.md](CHANGELOG.md).
