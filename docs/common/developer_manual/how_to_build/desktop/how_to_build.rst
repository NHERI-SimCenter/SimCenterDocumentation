.. _lblHowToBuild:

============
How to Build
============

SimCenter tools consist of a frontend user interface (UI) and backend applications, maintained in separate GitHub repositories and built separately. Both are built with `CMake <https://cmake.org/>`_, with `Conan <https://conan.io/>`_ providing the C++ dependencies. Each repository contains a build script for each operating system, **makeMac.sh**, **makeLinux.sh** and **makeWin.bat**, which runs all the build steps; the instructions below use these scripts.

.. note::

   All the commands shown in boxes on this page are typed in a terminal: the **Command Prompt** on Windows, and the **Terminal** application on macOS and Linux.

.. note::

   As part of our continuous integration (CI) process, |app| is built on Linux, macOS and Windows every time code is pushed to its NHERI-SimCenter repository, using `GitHub Actions <https://docs.github.com/en/actions>`_. The steps are in the file **.github/workflows/build.yml** in the |app| repository; the same workflow then runs a set of the examples through the built application and checks their results. If the following instructions fail for you, look at that file, as it shows the commands currently being used and is likely more up to date than this page.

************
Get the Code
************

The build scripts expect the repositories to be cloned **side by side in the same folder**. In the folder in which you wish to build, issue the following commands:

.. only:: quoFEM_app

    .. code:: console

      git clone https://github.com/NHERI-SimCenter/SimCenterBackendApplications.git
      git clone https://github.com/NHERI-SimCenter/SimCenterCommon.git
      git clone https://github.com/NHERI-SimCenter/quoFEM.git

.. only:: R2D_app

    .. code:: console

      git clone https://github.com/NHERI-SimCenter/SimCenterBackendApplications.git
      git clone https://github.com/NHERI-SimCenter/SimCenterCommon.git
      git clone https://github.com/NHERI-SimCenter/R2DTool.git

.. only:: PBE_app

    .. code:: console

      git clone https://github.com/NHERI-SimCenter/SimCenterBackendApplications.git
      git clone https://github.com/NHERI-SimCenter/SimCenterCommon.git
      git clone https://github.com/NHERI-SimCenter/QS3hark.git
      git clone https://github.com/NHERI-SimCenter/EE-UQ.git
      git clone https://github.com/NHERI-SimCenter/PBE.git

.. only:: EEUQ_app

    .. code:: console

      git clone https://github.com/NHERI-SimCenter/SimCenterBackendApplications.git
      git clone https://github.com/NHERI-SimCenter/SimCenterCommon.git
      git clone https://github.com/NHERI-SimCenter/QS3hark.git
      git clone https://github.com/NHERI-SimCenter/EE-UQ.git

.. only:: WEUQ_app

    .. code:: console

      git clone https://github.com/NHERI-SimCenter/SimCenterBackendApplications.git
      git clone https://github.com/NHERI-SimCenter/SimCenterCommon.git
      git clone https://github.com/NHERI-SimCenter/WE-UQ.git

.. only:: HydroUQ_app

    .. code:: console

      git clone https://github.com/NHERI-SimCenter/SimCenterBackendApplications.git
      git clone https://github.com/NHERI-SimCenter/SimCenterCommon.git
      git clone https://github.com/NHERI-SimCenter/HydroUQ.git

.. note::

   Use the above links if you just want to download and build the applications. If you intend to make changes to any of the code in the repos, you should fork that repo and then clone your forked repo. Forking a repo at **GitHub** is done through your browser as shown on the following `GitHub guides page <https://docs.github.com/en/get-started/quickstart/fork-a-repo>`_.

*****
Build
*****

.. tab-set::

   .. tab-item:: Windows

      **1. Install the build tools**

      * `Visual Studio 2022 (Community Edition) <https://visualstudio.microsoft.com/vs/community/>`_ with the **Desktop development with C++** workload and the **C++ CMake tools for Windows** component (which provides CMake and Ninja).
      * `Python 3.12 <https://www.python.org/downloads/>`_ (the SimCenter Python packages do not yet support 3.13).
      * Conan 2, and a default Conan profile that detects your compiler:

        .. code:: console

           pip install "conan>=2,<3"
           conan profile detect

      * `Qt 6 <https://www.qt.io/download>`_ (CI uses 6.10.2) for **MSVC 2022 64-bit**, including the add-on modules **Qt Charts**, **Qt WebEngine**, **Qt WebChannel**, **Qt Positioning** and **Qt 3D**.
      * Intel MKL (used by the backend for LAPACK). Either install `Intel oneAPI MKL <https://www.intel.com/content/www/us/en/developer/tools/oneapi/onemkl.html>`_, which the backend build script finds itself, or install it from PyPI and point the build at it:

        .. code:: console

           pip install mkl-devel
           set MKLROOT=<python prefix>\Library
           set BLA_VENDOR=Intel10_64_dyn

      **2. Build the backend**

      .. code:: console

         cd SimCenterBackendApplications
         makeWIN.bat
         cd ..

      The applications are installed into the folder **SimCenterBackendApplications\\applications**. The name of this folder should not be changed.

      **3. Build the user interface**

      Open **makeWin.bat** in the |short tool id| folder and check the paths in the **CONFIG** section at the top, in particular **QT** (your Qt installation, e.g. ``C:\Qt\6.10.2\msvc2022_64``) and **VCVARS** (the Visual Studio **vcvars64.bat**). Each can instead be set as an environment variable before running the script. Then:

      .. parsed-literal::

         cd |short tool id|
         makeWin.bat

      The application is placed, with the Qt libraries it needs, in **build\\**\ |short tool id|\ **_Windows_Download**. This build does not include the backend, so the **Custom Local Application** preference must be set (see below).

   .. tab-item:: macOS

      **1. Install the build tools**

      * Xcode or the Xcode command line tools (``xcode-select --install``).
      * `Homebrew <https://brew.sh/>`_, and from it CMake and OpenMP (used by the backend):

        .. code:: console

           brew install cmake libomp

      * Python 3.12 (the SimCenter Python packages do not yet support 3.13).
      * Conan 2, and a default Conan profile that detects your compiler:

        .. code:: console

           pip install "conan>=2,<3"
           conan profile detect

      * `Qt 6 <https://www.qt.io/download>`_ (CI uses 6.10.2) for **macOS**, including the add-on modules **Qt Charts**, **Qt WebEngine**, **Qt WebChannel**, **Qt Positioning** and **Qt 3D**. Add the Qt folder to **CMAKE_PREFIX_PATH** so CMake can find it, e.g.:

        .. code:: console

           export CMAKE_PREFIX_PATH=~/Qt/6.10.2/macos

      **2. Build the backend**

      .. code:: console

         cd SimCenterBackendApplications
         ./makeMac.sh
         cd ..

      The applications are installed into the folder **SimCenterBackendApplications/applications**. The name of this folder should not be changed.

      **3. Build the user interface**

      .. parsed-literal::

         cd |short tool id|
         ./makeMac.sh

      The application is **build/**\ |short tool id|\ **.app**. The backend's **applications** folder is copied into it, so it is ready to run.

      .. note::

         By default both scripts build for the architecture of your Mac. To build for a specific one, run both with ``--arch arm64`` or ``--arch x86_64``. They then use Conan profiles named **macos-arm64** or **macos-x86_64** (create them first, e.g. copy the default profile and set ``arch=armv8`` or ``arch=x86_64``), the backend is installed in **applications_arm64** or **applications_x86_64**, and the application is built in **build_arm64** or **build_x86_64**.

   .. tab-item:: Linux

      **1. Install the build tools**

      The commands are for Ubuntu 24.04 (the version used in CI); other distributions need the equivalent packages.

      .. code:: console

         sudo apt-get update
         sudo apt-get install -y git build-essential cmake ninja-build python3-pip python3-venv \
           libgl1-mesa-dev libglu1-mesa-dev freeglut3-dev \
           libcurl4-openssl-dev libxkbcommon-dev libvulkan-dev \
           liblapack-dev libblas-dev

         # libraries the prebuilt Qt WebEngine links against
         sudo apt-get install -y libxcomposite1 libxdamage1 libxfixes3 libxrandr2 libxrender1 \
           libxtst6 libxkbfile1 libasound2t64

         # libraries Qt needs at runtime
         sudo apt-get install -y libnss3 libgbm1 libegl1 libfontconfig1 libdbus-1-3 \
           libxkbcommon-x11-0 libxcb-cursor0 libxcb-icccm4 libxcb-image0 \
           libxcb-keysyms1 libxcb-randr0 libxcb-render-util0 libxcb-shape0 \
           libxcb-xinerama0 libxcb-xkb1

      Then Python 3.12 (the SimCenter Python packages do not yet support 3.13), Conan 2 and Qt 6 (CI uses 6.10.2, with the add-on modules Qt Charts, Qt WebEngine, Qt WebChannel, Qt Positioning and Qt 3D). For example, using a Python virtual environment and `aqtinstall <https://github.com/miurahr/aqtinstall>`_ for Qt:

      .. code:: console

         python3.12 -m venv ~/venv && source ~/venv/bin/activate
         pip install "conan>=2,<3" aqtinstall
         conan profile detect
         aqt install-qt linux desktop 6.10.2 linux_gcc_64 -O ~/Qt \
           -m qtcharts qtwebengine qtwebchannel qtpositioning qt3d
         export CMAKE_PREFIX_PATH=~/Qt/6.10.2/gcc_64

      **2. Build the backend**

      .. code:: console

         cd SimCenterBackendApplications
         ./makeLinux.sh
         cd ..

      The applications are installed into the folder **SimCenterBackendApplications/applications**. The name of this folder should not be changed.

      **3. Build the user interface**

      .. parsed-literal::

         cd |short tool id|
         ./makeLinux.sh

      The application is **build/**\ |short tool id|. The backend's **applications** folder is copied next to it, so it is ready to run.

.. note::

   #. Add ``--wipe`` to any of the scripts to delete the build folder first and build from scratch.

   #. The ``--release`` option (Windows and macOS) creates the bundle we distribute: it also copies OpenSees, Dakota and (on Windows) Python into the application, and needs the paths to these set at the top of the script. Developers do not need it.

   #. The application can also be built and run from an IDE such as **Qt Creator** or **Visual Studio Code** by opening the **CMakeLists.txt** file in the |short tool id| folder. Run the build script once first, so that Conan has installed the dependencies, and configure the IDE to use the toolchain file Conan created, **build/conan_toolchain.cmake**.

.. only:: R2D_app

   .. note::

      On Windows machines, you need to copy essential QGIS DLLs. To do so, run *make.bat* in R2DTool root directory **or** manually copy and paste them in ./build directory. Otherwise, after running **R2D.exe** file in ./build directory, you will receive missing DLL errors.

*************
Set Up to Run
*************

To run analyses the application also needs:

* `OpenSees <https://opensees.berkeley.edu/>`_, to carry out structural analysis with the finite element method.
* `Dakota <https://dakota.sandia.gov/>`_, to handle and propagate the uncertainties defined in the input files.
* The Python packages used by the workflow, from the `nheri-simcenter <https://pypi.org/project/nheri-simcenter/>`_ package on PyPI. We suggest installing them into a Python virtual environment created just for |short tool id|, so that they do not clash with the packages in your existing Python environment. For example, to create one in the folder **python_env** in your home directory and activate it:

  .. parsed-literal::

     # macOS and Linux
     python3.12 -m venv ~/python_env/|short tool id|
     source ~/python_env/|short tool id|/bin/activate

     # Windows
     py -3.12 -m venv %USERPROFILE%\\python_env\\\ |short tool id|
     %USERPROFILE%\\python_env\\\ |short tool id|\ \\Scripts\\activate

  and then install the packages into it:

  .. only:: quoFEM_app

     .. code:: console

        pip install "nheri-simcenter[quofem]"

  .. only:: EEUQ_app

     .. code:: console

        pip install "nheri-simcenter[eeuq]"

  .. only:: PBE_app

     .. code:: console

        pip install "nheri-simcenter[pbe]"

  .. only:: not quoFEM_app and not EEUQ_app and not PBE_app

     .. code:: console

        pip install "nheri-simcenter[all]"

Then open the |short tool id| tool and click on File -> Preferences in the main menu if on Windows or Linux, or |short tool id| -> Preferences if on a Mac. This will bring up the dialog window shown below, in which you set:

  #. Python: the full path to the Python interpreter into which **nheri-simcenter** was installed. If you created the virtual environment above, this is **~/python_env/**\ |short tool id|\ **/bin/python** on macOS and Linux, or **%USERPROFILE%\\python_env\\**\ |short tool id|\ **\\Scripts\\python.exe** on Windows.

  #. OpenSees: the full path to the OpenSees executable.

  #. Dakota: the full path to the Dakota executable.

  #. Custom Local Application: select the checkbox to the left, and provide the path to the **SimCenterBackendApplications** folder (the one containing the **applications** folder created when building the backend). On macOS and Linux this is not needed, as the build copies the **applications** folder into the application.

.. note::

   Each of these can also be set with an environment variable, which overrides the value in the preferences: **SIMCENTER_PYTHON**, **SIMCENTER_OPENSEES**, **SIMCENTER_DAKOTA** and **SIMCENTER_BACKEND**. This is how the CI sets them.

.. _figPreferences:

.. only:: notQuoFEM

    .. figure:: figures/Preferences.png
       :align: center
       :figclass: align-center

       Preferences Dialog

.. only:: quoFEM_app

    .. figure:: figures/Preferences_qfem.png
       :align: center
       :figclass: align-center

       Preferences Dialog
