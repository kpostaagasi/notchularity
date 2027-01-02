# Contributing

Bug reports, ideas and pull requests are welcome.

## Report a bug

Use the [bug form](https://github.com/kpostaagasi/bloodynotch/issues/new/choose). The app and window it happened with matter most, because each Mac app handles hiding and moving its windows a little differently.

If a window seems lost, open the notch, choose Settings and then Quit BloodyNotch. That puts every held window back.

## Change the code

You need an Apple silicon Mac on macOS 15 or later, [Blood](https://github.com/anomalyco/blood) 0.0.30 and the Xcode Command Line Tools.

```sh
blood pkg fetch
blood check
blood test
./tools/install.sh
```

The tests run against a Mac that lives in memory (`CalmMac` in `main_tests.blood`), so they never touch your windows. `install.sh` signs with your own certificate if you have one, which keeps the two permissions across rebuilds. Without one, macOS may ask again after each build.

For a pull request:

- Keep it to one change, and open a discussion first if it's a large one.
- Add a test when you change state or timing.
- Attach a screenshot when you change how something looks. `BLOODYNOTCH_SHOTS=dir build/bloodynotch`, run from the repository, draws every screen into `dir` without opening a window, so nothing private gets in.
- New macOS calls go in the matching file under `native/`. Most only need a new name in `nt_send`; one that returns text or numbers also needs an entry in the `Mac` service in `bridge.blood` and in `CalmMac`.
