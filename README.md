# belle-hswidget-gcce

Publish a homescreen widget on **Symbian Belle** (Nokia 808 PureView) from native C++
built with the old **S60 3rd Edition FP2 SDK and GCCE 3.4.3** (GnuPoc on Linux),
without moving to the Belle toolchain.

Belle's homescreen publishing API (`HsWidgetPublisher`) takes `std::string` and
throws C++ exceptions, so it needs Open C++. Mixing Belle's Open C++ headers with
the FP2 SDK and GCC 3.4 breaks in several ways. This repo is the set of
workarounds that made it work, taken from
[RetroBattery](https://github.com/RetroSym/RetroBattery).

## Status

- Verified on a real Nokia 808 PureView inside RetroBattery 0.1.2: the
  `wideimage` widget appears on the homescreen and updates.
- Not tested on other Belle phones or with other templates.

## What is here

| Path | What |
|---|---|
| `src/hsbridge.h`, `src/hsbridge.cpp` | Plain C functions around `HsWidgetPublisher`: `hs_init`, `hs_publish_image`, `hs_close`. Your Symbian code never includes Open C++ headers. You provide `extern "C" void hs_log(const char*)`. |
| `compat/config/stl_epoc.h` | Belle's STLport config with fixed native-header macros for GCC 3.4. |
| `setup-belle.sh` | Copies the publisher headers, `hswidgetpublisher.dso`, `libstdcpp.dso` and Belle's `stdapis` into `epoc32/include/belle/` of your FP2 SDK, from `Nokia_Symbian_Belle_SDK_v1.0.zip` (needs `unzip`, `unshield`). Only adds files. |
| `example/mywidget.mmp` | An mmp with the include order and libraries that work. |

Nokia's headers and libraries are not included (not redistributable).

## Findings

1. **Link `libstdcpp`, not `libstdcppv5`.** The ROM's `hswidgetpublisher.dll` is
   built against the older STLport (`stdapis/stlport`). Built against STLport v5
   it compiles and links, then panics with USER-EXEC 3 inside `createHsWidget`.
2. **Keep Open C++ out of Symbian files.** Belle's `<new>`/`<exception>` clash
   with the FP2 `e32cmn.h` and the GCCE prefix `symcpp.h`. One bridge file with
   only standard and `hs*.h` includes avoids it.
3. **GCC 3.4 header-path macro bug.** `_STLP_MAKE_HEADER(stdapis/, stddef.h)`
   expands to `<stdapis/ /stddef.h>`. The patched `stl_epoc.h` defines the
   `_STLP_NATIVE_*_HEADER` macros directly.
4. **Include order.** Belle C headers (`belle\stdapis`) must come before
   STLport's wrappers (`belle\stdapis\stlport`), or `<stddef.h>` includes itself
   and `size_t` is missing.
5. **Exceptions work** across the Belle libraries with GCCE 3.4.3 (catching
   `Hs::HsException` and STL exceptions was checked on the phone).
6. **Create the widget once per process and keep the reference.** `getHsWidget`
   throws when it does not exist, `createHsWidget` throws when it does.
7. **Ship a hidden app registration** for the exe's UID.
8. **`publishHsWidget` throws `HsException(-1)`** until the user has added the
   widget to the homescreen. Republish on the observer's `EActivate` (1) and
   `EResume` (4) events.
9. Template names on Belle (from the homescreen's install folder): `onerow`,
   `tworows`, `threerows`, `threetextrows`, `wideimage`, `posterwideimage`. All
   are full width. Items are named like `image1`, `text1`.

## Build

```sh
SDK=/path/to/symbian-sdk sh setup-belle.sh Nokia_Symbian_Belle_SDK_v1.0.zip
# then bldmake bldfiles && abld build gcce urel with an mmp like example/mywidget.mmp
```

Toolchain: https://github.com/RetroSym/symbian-dev-kit

## Credit

If you build on this, a link back to this repository is appreciated.

## License

MIT, see [LICENSE](LICENSE). `compat/config/stl_epoc.h` is from STLport as shipped
in the Belle SDK and keeps its own notice.
