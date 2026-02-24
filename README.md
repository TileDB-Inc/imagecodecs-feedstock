About imagecodecs-feedstock
===========================

Feedstock license: [BSD-3-Clause](https://github.com/TileDB-Inc/imagecodecs-feedstock/blob/main/LICENSE.txt)

Home: https://www.lfd.uci.edu/~gohlke/, https://github.com/conda-forge/imagecodecs-feedstock

Package license: BSD-3-Clause

Summary: Image transformation, compression, and decompression codecs

Development: https://github.com/cgohlke/imagecodecs

Documentation: https://www.lfd.uci.edu/~gohlke/

Fork of conda-forge feedstock

The imagecodecs package provides various block-oriented, in-memory buffer
transformation, compression, and decompression functions for use in the
tifffile, czifile, and other Python imaging modules.

Decode and/or encode functions are currently implemented for Zlib DEFLATE,
ZStandard, Blosc, LZMA, BZ2, LZ4, LZW, LZF, PNG, WebP, JPEG 8-bit,
JPEG 12-bit, JPEG SOF=0xC3, JPEG 2000, JPEG XR, PackBits, Packed Integers,
Delta, XOR Delta, Floating Point Predictor, and Bitorder reversal.


Current build status
====================


<table>
    
  <tr>
    <td>Azure</td>
    <td>
      <details>
        <summary>
          <a href="https://dev.azure.com/TileDB-Inc/feedstock-builds/_build/latest?definitionId=None&branchName=main">
            <img src="https://dev.azure.com/TileDB-Inc/feedstock-builds/_apis/build/status/imagecodecs-feedstock?branchName=main">
          </a>
        </summary>
        <table>
          <thead><tr><th>Variant</th><th>Status</th></tr></thead>
          <tbody><tr>
              <td>linux_64</td>
              <td>
                <a href="https://dev.azure.com/TileDB-Inc/feedstock-builds/_build/latest?definitionId=None&branchName=main">
                  <img src="https://dev.azure.com/TileDB-Inc/feedstock-builds/_apis/build/status/imagecodecs-feedstock?branchName=main&jobName=linux&configuration=linux%20linux_64_" alt="variant">
                </a>
              </td>
            </tr>
          </tbody>
        </table>
      </details>
    </td>
  </tr>
</table>

Current release info
====================

| Name | Downloads | Version | Platforms |
| --- | --- | --- | --- |
| [![Conda Recipe](https://img.shields.io/badge/recipe-imagecodecs-green.svg)](https://anaconda.org/tiledb/imagecodecs) | [![Conda Downloads](https://img.shields.io/conda/dn/tiledb/imagecodecs.svg)](https://anaconda.org/tiledb/imagecodecs) | [![Conda Version](https://img.shields.io/conda/vn/tiledb/imagecodecs.svg)](https://anaconda.org/tiledb/imagecodecs) | [![Conda Platforms](https://img.shields.io/conda/pn/tiledb/imagecodecs.svg)](https://anaconda.org/tiledb/imagecodecs) |

Installing imagecodecs
======================

Installing `imagecodecs` from the `tiledb` channel can be achieved by adding `tiledb` to your channels with:

```
conda config --add channels tiledb
conda config --set channel_priority strict
```

Once the `tiledb` channel has been enabled, `imagecodecs` can be installed with `conda`:

```
conda install imagecodecs
```

or with `mamba`:

```
mamba install imagecodecs
```

It is possible to list all of the versions of `imagecodecs` available on your platform with `conda`:

```
conda search imagecodecs --channel tiledb
```

or with `mamba`:

```
mamba search imagecodecs --channel tiledb
```

Alternatively, `mamba repoquery` may provide more information:

```
# Search all versions available on your platform:
mamba repoquery search imagecodecs --channel tiledb

# List packages depending on `imagecodecs`:
mamba repoquery whoneeds imagecodecs --channel tiledb

# List dependencies of `imagecodecs`:
mamba repoquery depends imagecodecs --channel tiledb
```




Updating imagecodecs-feedstock
==============================

If you would like to improve the imagecodecs recipe or build a new
package version, please fork this repository and submit a PR. Upon submission,
your changes will be run on the appropriate platforms to give the reviewer an
opportunity to confirm that the changes result in a successful build. Once
merged, the recipe will be re-built and uploaded automatically to the
`tiledb` channel, whereupon the built conda packages will be available for
everybody to install and use from the `tiledb` channel.
Note that all branches in the TileDB-Inc/imagecodecs-feedstock are
immediately built and any created packages are uploaded, so PRs should be based
on branches in forks, and branches in the main repository should only be used to
build distinct package versions.

In order to produce a uniquely identifiable distribution:
 * If the version of a package **is not** being increased, please add or increase
   the [``build/number``](https://docs.conda.io/projects/conda-build/en/latest/resources/define-metadata.html#build-number-and-string).
 * If the version of a package **is** being increased, please remember to return
   the [``build/number``](https://docs.conda.io/projects/conda-build/en/latest/resources/define-metadata.html#build-number-and-string)
   back to 0.

Feedstock Maintainers
=====================

* [@ihnorton](https://github.com/ihnorton/)
* [@jdblischak](https://github.com/jdblischak/)
* [@jp-dark](https://github.com/jp-dark/)

