A part says in its document when it is validated in a fresh plain Glamorous Toolkit image downloaded from the GT website, with nothing
else loaded (Part B: §W0.3; Part A was validated this way after its last phase). Copy the repository folder **including its `.git`
folder** (a copy, not a `git clone`: files saved but not committed must come along) to `pharo-local/iceberg/feenkcom/gt4pdf` next to the
image (where the fixtures are expected), make it known to Iceberg, and load it **from the files on disk**:

```pharo
| folder |
folder := FileLocator imageDirectory / 'pharo-local' / 'iceberg' / 'feenkcom' / 'gt4pdf'.
(IceRepositoryCreator new location: folder; createRepository) register.
Metacello new
	baseline: 'Gt4PDF';
	repository: 'tonel://' , (folder / 'src') fullName;
	load.
BaselineOfGt4PDF loadLepiter
```

(A `gitlocal://` load would read the committed versions, not the files on disk. Check these selectors in the plain image first and log
what you used; check before loading that `Smalltalk globals includesKey: #BaselineOfGt4PDF` is false.) Then run every example of the part and of the parts it uses,
once with mutool where GT ships it (`libraries-extra/mutool-<version>/`) and once without (rename the folder). Scripts for the headless command line (`GlamorousToolkit-cli`, `st script.st`) end with
`Smalltalk snapshot: false andQuit: true` and write their results to a file; never redirect the image's standard output (the image
hangs when stdout is not writable).

