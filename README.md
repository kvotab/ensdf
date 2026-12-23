# Chart of Nuclides

An interactive chart of nuclides drawn from the Evaluated Nuclear Structure
Data File (ENSDF): half-lives, decay modes, Q-values, level schemes and decay
radiation for every nuclide, and the whole decay chain from any radionuclide.
The By energy view turns the decay data round: type the energy of a γ ray or an
α particle, and it lists the nuclides that give one off. Open another ENSDF
release to switch database.

**On the web:** <https://kvotab.se/ensdf.html>

This repository holds Chart of Nuclides on its own: the page `ensdf.html` and
its folder `ensdf/`, with the files of the site that they use, at the same
paths as in
[kvotab/kvotab.github.io](https://github.com/kvotab/kvotab.github.io), the
site's own repository. It is made from there by a script, so changes and issues
go there; each commit here names the commit it was made from.

## Running it

```sh
python3 resources/tests/serve.py 8000
```

and open <http://127.0.0.1:8000/ensdf.html>. [ensdf/README.md](ensdf/README.md)
says more: what is in the folder, and how to run the tests.

## Licence

Kvot AB's code is under the MIT licence ([LICENSE](LICENSE)); the libraries,
fonts and data it uses keep their own, listed in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
