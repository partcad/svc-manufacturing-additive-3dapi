# 3DAPI for PartCAD

[3DAPI](https://dapi.digital) as a [PartCAD](https://partcad.org) manufacturer: parts printed in PLA or PETG on Bambu
Lab P1S printers, close to where they go. It needs PartCAD 0.10.165 or later, the first where a provider says what it
prints on.

**Not tried against 3DAPI itself yet**: see [what has been checked, and what has
not](#what-has-been-checked-and-what-has-not) before you order.

```shell
pc qual test -f manufacturability bracket   # would 3DAPI print it?
pc login 3dapi                              # takes an API key of your integrator account
pc supply quote -p 3dapi bracket#2 --wait   # 3DAPI slices it and prices it, in a few minutes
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

The package declares every colour 3DAPI has, and a part names one, as `color: {type: string, default: "3dapi:red"}`.

`3dapi` is this package, imported as `3dapi` by the package of the part. PartCAD 0.10.168 and before compares the name as
it is written, and needs the full one: `//3dapi:red`, where `3dapi` is imported by the package PartCAD runs in.

A plain `red` is taken as well, though PartCAD counts it as a picture and not a colour that can be had. Where 3DAPI has no
such colour, `pc supply quote -p 3dapi` says so and names those it has.

## Ordering

* **3DAPI has to approve your account first**, after reviewing 10 files of yours. `order` says how far that is. An
  account that is not approved has 25 quotes; the same part quoted again within a day is the same quote.
* **An order is paid from your 3DAPI wallet**, in US dollars. What the wallet is short of is charged to the card saved
  there, with the VAT your billing country has on a top-up, which is not in the total PartCAD shows.
* **There is no test mode.** An order is an order.
* `order` asks for each price again first and orders nothing above the total you agreed to. An order taken for more is
  cancelled. Ordering the same quote twice is one order, and a quote is good for 20 hours. An order that was cancelled
  needs a new quote.

## A quote that is not there yet

3DAPI slices in "one to a few minutes", and `quote` does not wait for it. It sends what there is to slice, answers with one
of four statuses, and PartCAD keeps that in your shop, with which quotes 3DAPI is making:

| Status       | When                                                                             | What next                       |
| ------------ | -------------------------------------------------------------------------------- | ------------------------------- |
| `completed`  | every part is sliced and priced; it can be ordered for 20 hours                  | order it                        |
| `pending`    | 3DAPI is slicing one, or takes no more for now                                   | ask again when it says          |
| `connecting` | 3DAPI did not answer                                                             | ask again in half a minute      |
| `failed`     | there is no key, or 3DAPI cannot slice a part or would print it otherwise        | put it right, and ask again     |

So the first answer is nearly always `pending`. Asking again is the same command, or `pc supply quote --request-id <id>`,
or "Resume" in the editor's Quotes view, and goes on with the same quotes at 3DAPI. `--wait` does that until the quote is
there.

PartCAD 0.10.168 and before waits instead, for up to three minutes, and quoting again goes on with the same quotes.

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
pip install pytest PyYAML cadquery-ocp-novtk==7.9.3.1.1    # the last for the tests of a model, skipped without it
pytest
PC_TEST_NETWORK=1 pytest    # and read OrcaSlicer's settings from its repository
```

None of them reaches 3DAPI: they answer for it on this machine.

`printing.py`, `conftest.py` and `test_printing.py` are shared, byte for byte, with
[X3D Studios for PartCAD](https://github.com/partcad/svc-manufacturing-additive-x3d). They are edited in `incubator/_shared_print` of the
[PartCAD repository](https://github.com/partcad/partcad) and copied here by its `copy.sh`, and `printing.sha256` is the
digest the tests hold this copy to.
