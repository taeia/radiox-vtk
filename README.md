# radiox-vtk

The binaries of VTK for Java that [radiox](https://github.com/taeia/radiox) builds and runs with,
kept here so that its build can download them with no token.

This repository holds no source code and builds nothing. The jars are the assets of its
[releases](https://github.com/taeia/radiox-vtk/releases).

## Release 9.7.0

The two jars are Kitware's package `org.vtk:vtk-java11:9.7.0`, unchanged: the files are byte for
byte what Kitware published.

| File | Bytes | SHA-256 |
|---|---|---|
| `vtk-java11-9.7.0.jar` | 4,156,316 | `fe16bf35f9db1d73d179de148b700713097224ab27b30e0af3d8d96232777655` |
| `vtk-java11-9.7.0-natives-windows-amd-release.jar` | 48,974,926 | `102ef033883e7416990518d2a8302fe2f466262254c3ed1f5a55955fa2b11a5a` |

- `vtk-java11-9.7.0.jar` holds the Java classes of VTK's Java bindings.
- `vtk-java11-9.7.0-natives-windows-amd-release.jar` holds the native libraries for Windows x64,
  a Release build: VTK's own DLLs, the JNI libraries in `java/vtk-Windows-AMD64`, and the
  Visual C++ runtime.

### Where they came from

Kitware publishes the package on GitHub Packages, for the VTK repository:
[github.com/Kitware/VTK/packages/2269950](https://github.com/Kitware/VTK/packages/2269950)
(`https://maven.pkg.github.com/kitware/vtk`, `org/vtk/vtk-java11/9.7.0/`). GitHub Packages asks
for a personal access token even to download a public package, which is why the jars are kept
here. They were downloaded from there on 2026-12-20.

The package page dates version 9.7.0 to 2026-07-27, and so does the manifest in the jar of the
classes. The tag
`v9.7.0` of VTK's repository is dated 2026-08-14. So the package is older than the tag, and
which commit of VTK it was built from is not known here: it is Kitware's 9.7.0 package, and may
differ from the sources at the tag.

Kitware's own pom of the package is not here. It depends on JOGL and names the repository of
jogamp; radiox uses nothing of JOGL and installs the jars with a plain pom that has no
dependencies.

### Checking a download

```
certutil -hashfile vtk-java11-9.7.0.jar SHA256
certutil -hashfile vtk-java11-9.7.0-natives-windows-amd-release.jar SHA256
```

`install-vtk.ps1` of radiox downloads the two jars from this release, checks them against these
checksums, and installs them into the local Maven repository.

## Licence

VTK is distributed under the BSD 3-Clause licence. [`Copyright.txt`](Copyright.txt) is that file
of VTK at the tag `v9.7.0`, unchanged; neither jar holds a licence file of its own.

The binaries bundle third-party libraries that VTK builds with, each under its own licence. Their
sources and licences are in the directory `ThirdParty` of VTK at that tag:
[gitlab.kitware.com/vtk/vtk/-/tree/v9.7.0/ThirdParty](https://gitlab.kitware.com/vtk/vtk/-/tree/v9.7.0/ThirdParty).
The natives jar also holds the Visual C++ runtime of Microsoft (`vcruntime140*.dll`,
`msvcp140*.dll`, `concrt140.dll`), as Kitware's build installed it.

VTK is a product of Kitware, Inc. and its contributors: [vtk.org](https://vtk.org). This
repository is not affiliated with Kitware.
