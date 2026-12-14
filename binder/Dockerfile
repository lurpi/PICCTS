# Binder image (binder/Dockerfile: repo2docker then ignores any environment.yml, requirements.txt or apt.txt) for the PYCTE CalciteDolomite case with PFLOTRAN transport (mybinder.org builds it from this file).
# Ubuntu 24.04: PETSc 3.19, OpenMPI and parallel HDF5 from the distribution, PFLOTRAN v4.0.1 compiled against them
# (PFLOTRAN v5 needs PETSc 3.20 or later), PYCTE from PyPI (xGEMS bundled).
FROM ubuntu:24.04

ARG NB_USER=jovyan
ARG NB_UID=1000
ENV USER=${NB_USER} \
    NB_UID=${NB_UID} \
    HOME=/home/${NB_USER} \
    DEBIAN_FRONTEND=noninteractive \
    PATH=/opt/venv/bin:${PATH} \
    PFLOTRAN_DIR=/opt/pflotran \
    OMPI_MCA_btl_vader_single_copy_mechanism=none \
    OMPI_MCA_rmaps_base_oversubscribe=1

RUN apt-get update && apt-get install -y --no-install-recommends \
        ca-certificates git make gfortran g++ openmpi-bin libopenmpi-dev petsc-dev libhdf5-openmpi-dev \
        python3 python3-venv python3-dev \
    && rm -rf /var/lib/apt/lists/*

# PFLOTRAN v4.0.1: $PFLOTRAN_DIR/src/pflotran/pflotran, as PYCTE expects
RUN git clone --depth 1 --branch v4.0.1 https://bitbucket.org/pflotran/pflotran.git ${PFLOTRAN_DIR} \
    && cd ${PFLOTRAN_DIR}/src/pflotran \
    && make -j4 pflotran PETSC_DIR=/usr/lib/petscdir/petsc3.19/x86_64-linux-gnu-real \
        LIBS="-L/usr/lib/x86_64-linux-gnu/hdf5/openmpi -lhdf5_fortran -lhdf5hl_fortran -lhdf5" \
    && find . -name "*.o" -delete && find . -name "*.mod" -delete \
    && test -x pflotran

# Python: PYCTE 0.1.4 (pinned: the inputs were checked with it) and Jupyter
COPY binder/requirements.txt /tmp/requirements.txt
RUN python3 -m venv /opt/venv && pip install --no-cache-dir -r /tmp/requirements.txt

# the Ubuntu image has a user 'ubuntu' with UID 1000, which Binder needs for its own user
RUN userdel -r ubuntu 2>/dev/null; useradd -m -s /bin/bash -u ${NB_UID} ${NB_USER}
COPY --chown=${NB_UID}:${NB_UID} . ${HOME}
RUN chown ${NB_UID}:${NB_UID} ${HOME}
USER ${NB_USER}
WORKDIR ${HOME}
