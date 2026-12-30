# 3DAPI for PartCAD

[3DAPI](https://dapi.digital) as a [PartCAD](https://partcad.org) manufacturer: parts printed in PLA or PETG on Bambu
Lab P1S printers, close to where they go. It needs PartCAD 0.10.165 or later, the first where a provider says what it
prints on.

**Not tried against 3DAPI itself yet**: see [what has been checked, and what has
not](#what-has-been-checked-and-what-has-not) before you order.

```shell
pc qual test -f manufacturability bracket   # would 3DAPI print it?
pc login 3dapi                              # takes an API key of your integrator account
pc supply quote -p 3dapi bracket#2          # 3DAPI slices it and prices it, in a few minutes
pc supply order -p 3dapi <the quote's id>   # shows the total, and asks
```

Import it under any name, and name it as a supplier of what you have printed:

```yaml
dependencies:
  3dapi:
    type: git
    url: https://github.com/partcad/svc-manufacturing-additive-3dapi
suppliers:
  3dapi:3dapi:
```

## What is printed is the part's own settings

3DAPI takes a slicer's project: a `.3mf` with the model and every setting it is to be sliced with. PartCAD plans and
analyses the part on `p1s`, the printer declared here, and `quote` writes a project of the same walls, layers, infill,
widths, speeds, acceleration and temperatures, the way up it was analysed.

3DAPI may write settings of its own into a copy of that project, which is what it prints. It does not publish which. So
`quote` reads that copy back and compares the layer height, the walls, the solid layers, the infill, its pattern and the
line widths. **A part that would be printed otherwise is refused**, naming each difference. With `acceptChanges: true`
it is quoted, and the message says what 3DAPI changed. Speeds and temperatures are sent and not compared: 3DAPI sets
those for its own printers and filaments.

It is 3DAPI that makes the G-code: it accepts none. The project is what PartCAD can hold it to, rather than each move.

### Where the rest of the settings come from

A project has some 250 settings, and PartCAD has a part's own for about a dozen. The others (how a P1S starts, how far
it retracts) are what OrcaSlicer publishes for that printer. They are OrcaSlicer's, under the AGPL, so they are not in
this package: `project.py` reads them from its repository the first time a part is quoted, at one commit, each file held
to its SHA-256, and keeps them in the system's temporary directory. So the first quote needs `raw.githubusercontent.com`.

## Colours

The package declares every colour 3DAPI has, and a part names one, as `color: {type: string, default: "//3dapi:red"}`.

The colour is given by its full name: `//3dapi` is this package, imported as `3dapi` by the package PartCAD runs in. A part
that is not the print of another (`source:`) and says `3dapi:red` instead is compared as it is written, matches nothing,
and is quoted by nobody, without a word.

A plain `red` is taken as well, though PartCAD counts it as a picture and not a colour that can be had.

## Ordering

* **3DAPI has to approve your account first**, after reviewing 10 files of yours. `order` says how far that is. An
  account that is not approved has 25 quotes; the same part quoted again within a day is the same quote.
* **An order is paid from your 3DAPI wallet**, in US dollars. What the wallet is short of is charged to the card saved
  there, with the VAT your billing country has on a top-up, which is not in the total PartCAD shows.
* **There is no test mode.** An order is an order.
* `order` asks for each price again first and orders nothing above the total you agreed to. An order taken for more is
  cancelled. Ordering the same quote twice is one order, and a quote is good for 20 hours. An order that was cancelled
  needs a new quote.
* PartCAD gives a plugin three minutes to answer, and 3DAPI slices in "one to a few minutes". When it has not finished,
  `pc supply quote` waits and asks again, and goes on with the same quote. With `--no-wait`, or a PartCAD that cannot
  wait yet, `quote` says so instead, and quoting again does the same.

## Parameters

| Parameter       | Default | Meaning                                                                               |
| --------------- | ------- | ------------------------------------------------------------------------------------- |
| `apiKey`        |         | What `pc login` keeps                                                                 |
| `defaultColor`  | `Black` | For a part that says no `color:`                                                      |
| `acceptChanges` | `false` | Whether to quote a part 3DAPI would print otherwise than it was analysed              |
| `apiUrl`        |         | 3DAPI's address, for a test against another                                           |

The address, the name and the email come from the `user:` section of PartCAD's configuration. Without a country there, a
quote has no postage in it and says so.

## What has been checked, and what has not

* A project written by this package was read, sliced and exported again by OrcaSlicer 2.3.1, for the printer and at the
  settings it was given: none of what `quote` compares differed.
* The rest is tested against a made-up 3DAPI that answers what its documentation of 29 December 2026 shows. **Nothing
  was sent to 3DAPI itself**: no account was made, nothing was quoted and nothing was ordered. Whether it leaves a
  part's own walls and infill as they are is not known: the first quote says.
* 3DAPI does not say how it cools what it prints, and neither does `p1s`, so an analysis of warpage (`pc cae warpage`)
  needs the part's own figures.

## Tests

```shell
pip install pytest PyYAML cadquery-ocp-novtk    # the last for the tests of a model, skipped without it
pytest
PC_TEST_NETWORK=1 pytest    # and read OrcaSlicer's settings from its repository
```

None of them reaches 3DAPI: they answer for it on this machine.

`printing.py`, `conftest.py` and `test_printing.py` are shared, byte for byte, with
[X3D Studios for PartCAD](https://github.com/partcad/svc-manufacturing-additive-x3d). They are edited in `incubator/_shared_print` of the
[PartCAD repository](https://github.com/partcad/partcad) and copied here by its `copy.sh`, and `printing.sha256` is the
digest the tests hold this copy to.
