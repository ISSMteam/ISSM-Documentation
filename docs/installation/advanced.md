---
title: Advanced
layout: default
parent: Installation
nav_order: 6
has_toc: false
---

# Advanced Features

## Development Build
If you plan on making changes to your installation of ISSM and/or contributions to the code base, you can enable development by adding the following to your configuration,
```sh
--enable-development
```
This prevents MATLAB/Python scripts from being copied from their respective locations in `${ISSM_DIR}/src` to `${ISSM_DIR}/bin` when ISSM is recompiled.

## Debugging Build

Debugging features can be enabled by adding the following to your ISSM configuration,
```sh
--enable-debugging
```
This will make several additional fields available for inspecting program state in certain modules of the ISSM core.

We can debug crashes during the solve phase by installing Valgrind using the appropriate installation script available at `${ISSM_DIR}/externalpackages/valgrind`.

See [the 'Debugging' section](../wiki/debugging) for more info.

## Dakota

The <a href="https://dakota.sandia.gov/" target="_blank">Dakota project</a> delivers both state-of-the-art research and robust, usable software for optimization and UQ. Broadly, the Dakota software’ advanced parametric analyses enable design exploration, model calibration, risk analysis, and quantification of margins and uncertainty with computational models.

Note that some of the following steps assume, as in the basic ISSM installation instructions, that you are using UV for Python and package management. Adapt them as needed for your Python installation and package management solution.

The Dakota DI/library-mode Python interface requires Pydantic, which can be installed with,
```sh
. ~/.venv/ISSM/bin/activate
uv pip install pydantic
```
Otherwise, you can disable this module by passing `-DDAKOTA_PYTHON_STUDY=OFF` to `cmake`.

If you want to build the documentation for Dakota, you will need to install Sphinx with,
```sh
. ~/.venv/ISSM/bin/activate
uv pip install sphinx
```
and Doxygen via a package manager such as Homebrew. Otherwise, you can disable building of the documentation by passing `-DENABLE_DAKOTA_DOCS=FALSE` to `cmake`.


The Java Runtime is also required, which is included in Java SDK distributions. Adoptium provides [the Eclipse Temurin JDK](https://adoptium.net/temurin/releases){:target="_blank"} for all major platforms.

Dakota can be enabled by compiling and installing the following additional external packages,

### Linux

```sh
gsl       install.sh
boost     install-1.7-linux.sh
dakota    install-6.2-linux.sh
chaco     install-linux.sh
```

### macOS

```sh
gsl       install.sh
boost     install-1.7-mac.sh
dakota    install-6.2-mac.sh
chaco     install-mac.sh
```
and making the following additions to the ISSM configuration, reconfiguring, and recompiling,
```sh
--with-gsl-dir=${ISSM_DIR}/externalpackages/gsl/install \
--with-boost-dir=${ISSM_DIR}/externalpackages/boost/install \
--with-dakota-dir=${ISSM_DIR}/externalpackages/dakota/install \
--with-chaco-dir=${ISSM_DIR}/externalpackages/chaco/install
```

## Solid Earth

Capabilities for modelling solid Earth processes can be enabled by compiling and installing the following additional external packages,

### Linux
```sh
curl      install-7-mac.sh
hdf5      install-1.sh
netcdf    install-4.sh
proj      install-6.sh
gdal      install-3.sh
gshhg     install.sh
gmt       install-6-mac.sh
gmsh      install-4-mac.sh
```

### macOS
```sh
curl      install-7-linux.sh
hdf5      install-1.sh
netcdf    install-4.sh
proj      install-6.sh
gdal      install-3.sh
gshhg     install.sh
gmt       install-6-linux.sh
gmsh      install-4-linux.sh
```
and making the following additions to the ISSM configuration, reconfiguring, and recompiling,
```sh
--with-hdf5-dir="${ISSM_DIR}/externalpackages/hdf5/install" \
--with-proj-dir="${ISSM_DIR}/externalpackages/proj/install"
```

{: .highlight-title }
> Important
>
> If you will be using the Python interface to ISSM, use the `install-3-python.sh` script to compile GDAL.

## Automatic Differentiation

Automatic differentiation is only supported under Linux and macOS.

### CoDiPack installation (recommended)

CoDiPack can be enabled by compiling and installing the following additional external packages,
```sh
gsl         install.sh
codipack    install.sh
medipack    install-linux.sh
```

Note that the PETSc libraries are incompatible with automatic differentiation, but we still use PETSc to install other external packages to solve linear systems. As such, we remove the `--with-petsc-dir` option from the ISSM configuration. You will also need to deactivate
ISSM's kriging capability. The following is an example configuration script:
```sh
export CXXFLAGS="-g -O3 -fPIC -std=c++11 -DCODI_ForcedInlines"
./configure \
    --prefix=${ISSM_DIR} \
    --enable-tape-alloc \
    --without-kriging \
    --enable-debugging \
    --without-kml \
    --without-Love \
    --without-Sealevelchange \
    --with-numthreads=<NUM_CPUS> \
    --with-matlab-dir="<MATLAB_PATH>" \
    --with-fortran-lib="-L/usr/lib/x86_64-linux-gnu -lgfortran" \
    --with-mpi-libflags="-L${ISSM_DIR}/externalpackages/petsc/install/lib -lmpi -lmpicxx -lmpifort" \
    --with-mpi-include=${ISSM_DIR}/externalpackages/petsc/install/include \
    --with-blas-lapack-dir=${ISSM_DIR}/externalpackages/petsc/install \
    --with-metis-dir=${ISSM_DIR}/externalpackages/petsc/install \
    --with-parmetis-dir=${ISSM_DIR}/externalpackages/petsc/install \
    --with-scalapack-dir=${ISSM_DIR}/externalpackages/petsc/install \
    --with-mumps-dir=${ISSM_DIR}/externalpackages/petsc/install \
    --with-gsl-dir=${ISSM_DIR}/externalpackages/gsl/install \
    --with-triangle-dir=$ISSM_DIR/externalpackages/triangle/install \
    --with-codipack-dir="$ISSM_DIR/externalpackages/codipack/install" \
    --with-medipack-dir="$ISSM_DIR/externalpackages/medipack/install"
```
where `<NUM_CPUS>` is the number of available CPUs.

Reconfigure and recompile ISSM and it will now be fully adjoinable.

### ADOL-C installation

ADOL-C can be enabled by compiling and installing the following additional external packages,

#### Linux
```sh
adjoinablempi    install-linux.sh
ADOL-C           install.sh
```

#### macOS

```sh
adjoinablempi    install-mac.sh
adolc            install.sh
```

Note that the PETSc libraries are incompatible with automatic differentiation, but we still use PETSc to install other external packages to solve linear systems. As such, we remove the `--with-petsc-dir` option from the ISSM configuration. You will also need to deactivate
ISSM's kriging capability. The following is an example configuration script,
```sh
./configure \
    --prefix=${ISSM_DIR} \
    --enable-debugging \
    --without-kriging \
    --without-kml \
    --without-Sealevelchange \
    --without-Love \
    --with-numthreads=<NUM_CPUS> \
    --with-matlab-dir="<MATLAB_PATH>" \
    --with-fortran-lib="-L/usr/lib/x86_64-linux-gnu -lgfortran" \
    --with-mpi-libflags="-L${ISSM_DIR}/externalpackages/petsc/install/lib -lmpi -lmpicxx -lmpifort" \
    --with-mpi-include=${ISSM_DIR}/externalpackages/petsc/install/include \
    --with-blas-lapack-dir=${ISSM_DIR}/externalpackages/petsc/install \
    --with-metis-dir=${ISSM_DIR}/externalpackages/petsc/install \
    --with-parmetis-dir=${ISSM_DIR}/externalpackages/petsc/install \
    --with-scalapack-dir=${ISSM_DIR}/externalpackages/petsc/install \
    --with-mumps-dir=${ISSM_DIR}/externalpackages/petsc/install \
    --with-gsl-dir=${ISSM_DIR}/externalpackages/gsl/install \
    --with-triangle-dir=$ISSM_DIR/externalpackages/triangle/install \
    --with-adolc-dir=$ISSM_DIR/externalpackages/adolc/install \
    --with-ampi-dir=$ISSM_DIR/externalpackages/adjoinablempi/install
```
where `<NUM_CPUS>` is the number of available CPUs.

Reconfigure and recompile ISSM and it will now be fully adjoinable.

## Machine Learning

ISSM supports trained machine learning models through its Python integration. To use existing models or integrate your own, configure ISSM with Python and pybind11.

When installing Python from source, include `--enable-shared` in Python's `./configure` command to build the shared Python library (`libpython`) that ISSM can link against. Create a virtual environment using this Python installation. In your Python virtual environment, install pybind11, NumPy, and a machine learning framework such as PyTorch or JAX.

The following example shows how to configure ISSM on Linux:
```sh
PYTHON_BUILD="$ISSM_DIR/../python-3.14.4/bin/python3.14"
PYTHON_VENV="$ISSM_DIR/../venvs/ml_env/bin/python3"
PYTHON_INC_DIR="$ISSM_DIR/../python-3.14.4/include/python3.14"

export LIBS="${LIBS:-}"
export LIBS+=" $($PYTHON_BUILD-config --embed --ldflags)"

./configure \
    --prefix=$ISSM_DIR \
    --with-matlab-dir="/usr/local/MATLAB/R2026a" \
    --with-triangle-dir="$ISSM_DIR/externalpackages/triangle/install" \
    --with-metis-dir="$ISSM_DIR/externalpackages/petsc/install" \
    --with-petsc-dir="$ISSM_DIR/externalpackages/petsc/install" \
    --with-mpi-include="$ISSM_DIR/externalpackages/petsc/install/include"  \
    --with-mpi-libflags="-L$ISSM_DIR/externalpackages/petsc/install/lib -lmpi -lmpicxx -lmpifort"\
    --with-blas-lapack-dir="$ISSM_DIR/externalpackages/petsc/install" \
    --with-scalapack-dir="$ISSM_DIR/externalpackages/petsc/install/" \
    --with-mumps-dir="$ISSM_DIR/externalpackages/petsc/install/" \
    --with-fortran-lib="-L/lib/x86_64-linux-gnu -lgfortran" \
    --with-parmetis-dir="$ISSM_DIR/externalpackages/petsc/install" \
    --with-numthreads=10 \
    --enable-development \
    --enable-debugging \
    --with-python-version=3.14 \
    --with-python=${PYTHON_VENV} \
    --with-pybind11-include="-I${PYTHON_INC_DIR} -I$("$PYTHON_VENV" -c 'import pybind11; print(pybind11.get_include())')" \
    --with-pybind11-libflags=" -Wl,-rpath,$($PYTHON_BUILD -c 'import sysconfig; print(sysconfig.get_config_var("LIBDIR"))')"
```

After compiling ISSM with this configuration, run `test5001` (which requires PyTorch) to verify your installation. For details on coupling ISSM with machine learning models, see [Liu et al. (2026)](https://doi.org/10.5194/egusphere-2026-6193).
