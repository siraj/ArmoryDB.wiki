## Requirements. 

* Install Visual Studio 2019 Community Edition
* This build was done using windows10 1809 build - activated licence.
* Only Desktop Development with C++ needs to be installed.
* Git has to be setup or you can install it with visual studio additional components. 
* Windows 10 SDK at least one version (in our case 10.0.18363.xx)( these numbers can disappear so just for reference if it's a recent enough installation.)
* Also double check MSVC build tools are installed. 

Above should serve as a check list if you have already installed vs2019.and it's the minimal packages needed to get started with building ArmodyDB on Windows 10.

- Clone and Setup ArmodyDB and Build Environment.

```bash
%comspec% /k "C:\Program Files (x86)\Microsoft Visual Studio\2019\Community\VC\Auxiliary\Build\vcvars64.bat"
cd c:\projects\
#at the time of writing two pull requestest are waiting to be merged #https://github.com/BlockSettle/ArmoryDB/pull/18
#so assuming those patches are merged use the upstream BlockSettle ArmordyDB headless daemon.

git clone https://github.com/BlockSettle/ArmoryDB.git
cd c:\projects\ArmoryDB
mkdir build
```
- Build VCPKG inside the build root.

```bash
git clone https://github.com/Microsoft/vcpkg.git
cd vcpkg
bootstrap-vcpkg.bat
vcpkg integrate install
vcpkg install libwebsockets --head
```
- Build ArmodyDB on Windows 10
```bash
cmake .. -DVCPKG_TARGET_TRIPLET=x64-windows -DCMAKE_CXX_FLAGS="/MP" -DCMAKE_C_FLAGS="/MP" -verbosity:quiet
msbuild -m -p:BuildInParallel=true ALL_BUILD.vcxproj
```

## TroubleShooting
* Notes VS217 Community Editon.

- Make sure you are in the base source folder : c:\dev\vcpkg or c:\project\vcpkg
- Remove the failing build : vcpkg remove libwebsockets
- Rebuild with : vcpkg Libwebsockets --head