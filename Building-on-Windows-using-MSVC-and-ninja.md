To build on Windows with MSVC and Ninja the following steps must be followed

1. Install MSVC build tools
1. Install Qt Creator and plugin 
    - Using Qt Maintenance tool install Qt Creator and the associated "Plugin Development" component
1. Install Python
    - Assuming `PYTHON_PATH` if python is not added to the system Path
1. Ensure you can execute PowerShell scripts
    - A Windows "Execution Policy" must allow PowerShell scripts
1. Get the project sources

The following steps are done in PowerShell in the repo sources

1. Create and Activate Virtual Environment
    ```
    cd spellchecker-plugin
    ${PYTHON_PATH}\python.exe -m venv .venv
    .\.venv\Scripts\Activate.ps1
    python.exe -m pip install conan ninja cmake 
    ```
1. Set up conan
    ```
    conan profile detect
    conan config install .conan
    conan install . -pr cpp20-ninja
    ```
1. Set Environment Variables for Qt
    ```
    ${QT_CREATOR_PATH} = "C:\Qt\Tools\QtCreator"
    ${env:CMAKE_PREFIX_PATH} = "C:\Qt;${QT_CREATOR_PATH};C:\Qt\6.9.3\msvc2022_64"
    ```
1. Set Environment for MSVC
    ```
    ${VS_INST_PATH} = "C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools"
    Import-Module "${VS_INST_PATH}\Common7\Tools\Microsoft.VisualStudio.DevShell.dll"
    Enter-VsDevShell -VsInstallPath ${VS_INST_PATH} -SkipAutomaticLocation -DevCmdArguments '-arch=x64'
    ```
1. Configure the project
    ```
    cmake --preset conan-release
    ```
    To add clang-tidy checks add `-DCLANG_TIDY_DIR="<path/to/clang-tidy>"` to the command if clang-tidy is not found in the path
1. Build the project
    ```
    cmake --build --preset conan-release
    ```
1. Copy the plugin into Qt Creator 
    ```
    cp .\build\Release\lib\qtcreator\plugins\SpellChecker.dll '${QT_CREATOR_PATH}\lib\qtcreator\plugins\'
    ```
1. Run Qt Creator and test the plugin