# Bundle dependencies (not in source control)

The Design Automation bundle carries the Python runtime files and the default Dynamo packages inside it, so a work item does not have to supply `pythonDependencies` or `packages`. The build unpacks two zip files into the bundle under `deps\`.

**These two zip files are not in the repository. Put them in this folder before you build, or the bundle is built without them.**

| File | Unpacked to | Contents |
|---|---|---|
| `pythonDependencies.zip` | `DynamoRevitDA.bundle\deps\pythonDependencies\` | `Python.Included.dll` and `Python.Included.SciPy.dll` (the CPython runtime files) |
| `packages.zip` | `DynamoRevitDA.bundle\deps\packages\` | One folder per Dynamo package (`<package>\pkg.json`, `bin`, `dyf`, `extra`) |

Rules
- The zips must have no extra top-level folder. `pythonDependencies.zip` has the two DLLs at its root, and `packages.zip` has the package folders at its root.
- Get the current files from the owner of the Dynamo on Automation API work (Jira AUTOAPI-517, AUTOAPI-519). Do not rebuild them from unreviewed sources: they ship in the bundle.
- To use another folder, pass `-p:BundleDependenciesFolder=<full path>` to the build.
- To fail the build when a zip is missing, pass `-p:RequireBundleDependencies=true`. By default a missing zip gives a warning.

At run time `DAEntrypoint.ResolveDependenciesRoot()` uses `<bundle root>\deps` when the work item does not include its own `pythonDependencies` folder.
