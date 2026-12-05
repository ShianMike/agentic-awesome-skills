# Link a relocated static package

Create fresh `producer` and `consumer` directories inside a scratch directory. Save these blocks as `producer/CMakeLists.txt` and `consumer/CMakeLists.txt`. The fixture creates two tiny static C libraries and installs their independent CMake packages into the same prefix.

```cmake
cmake_minimum_required(VERSION 3.31)
project(StaticPackageFixture LANGUAGES C)
include(CMakePackageConfigHelpers)
option(REGISTER_SEED "Resolve the installed static dependency" OFF)

file(WRITE "${CMAKE_CURRENT_BINARY_DIR}/seed.c"
    "int seed_value(void) { return 40; }\n")
file(WRITE "${CMAKE_CURRENT_BINARY_DIR}/widget.c" [=[
int seed_value(void);
int widget_score(void) { return seed_value() + 2; }
]=])
add_library(seed STATIC "${CMAKE_CURRENT_BINARY_DIR}/seed.c")
set_target_properties(seed PROPERTIES EXPORT_NAME Core)
add_library(Seed::Core ALIAS seed)

add_library(widget STATIC "${CMAKE_CURRENT_BINARY_DIR}/widget.c")
set_target_properties(widget PROPERTIES EXPORT_NAME Widget)
target_link_libraries(widget PRIVATE Seed::Core)

install(TARGETS seed EXPORT SeedTargets ARCHIVE DESTINATION lib)
install(TARGETS widget EXPORT WidgetTargets ARCHIVE DESTINATION lib)
install(EXPORT SeedTargets NAMESPACE Seed:: DESTINATION lib/cmake/Seed)
install(EXPORT WidgetTargets NAMESPACE Widget:: DESTINATION lib/cmake/Widget)

file(WRITE "${CMAKE_CURRENT_BINARY_DIR}/SeedConfig.cmake" [=[
include("${CMAKE_CURRENT_LIST_DIR}/SeedTargets.cmake")
]=])
file(WRITE "${CMAKE_CURRENT_BINARY_DIR}/WidgetConfig.cmake.in" [=[
@PACKAGE_INIT@
if(@REGISTER_SEED@)
    include(CMakeFindDependencyMacro)
    find_dependency(Seed CONFIG PATHS "${PACKAGE_PREFIX_DIR}" NO_DEFAULT_PATH)
endif()
include("${CMAKE_CURRENT_LIST_DIR}/WidgetTargets.cmake")
]=])
configure_package_config_file(
    "${CMAKE_CURRENT_BINARY_DIR}/WidgetConfig.cmake.in"
    "${CMAKE_CURRENT_BINARY_DIR}/WidgetConfig.cmake"
    INSTALL_DESTINATION lib/cmake/Widget
)
install(FILES "${CMAKE_CURRENT_BINARY_DIR}/SeedConfig.cmake" DESTINATION lib/cmake/Seed)
install(FILES "${CMAKE_CURRENT_BINARY_DIR}/WidgetConfig.cmake" DESTINATION lib/cmake/Widget)
```

```cmake
cmake_minimum_required(VERSION 3.31)
project(PackageConsumer LANGUAGES C)
enable_testing()
find_package(Widget CONFIG REQUIRED PATHS "${FIXTURE_PREFIX}" NO_DEFAULT_PATH)

get_target_property(link_dependencies Widget::Widget INTERFACE_LINK_LIBRARIES)
if(NOT "$<LINK_ONLY:Seed::Core>" IN_LIST link_dependencies)
    message(FATAL_ERROR "Expected the private Seed dependency in the link interface")
endif()
get_target_property(widget_file Widget::Widget IMPORTED_LOCATION_RELEASE)
cmake_path(IS_PREFIX FIXTURE_PREFIX "${widget_file}" NORMALIZE widget_is_local)
if(NOT widget_is_local)
    message(FATAL_ERROR "Widget artifact lies outside the staged prefix")
endif()

file(WRITE "${CMAKE_CURRENT_BINARY_DIR}/main.c" [=[
#include <stdio.h>
int widget_score(void);
int main(void) {
    int result = widget_score();
    printf("score=%d\n", result);
    return result == 42 ? 0 : 1;
}
]=])
add_executable(verify_widget "${CMAKE_CURRENT_BINARY_DIR}/main.c")
target_link_libraries(verify_widget PRIVATE Widget::Widget)
add_test(NAME widget_links_seed COMMAND verify_widget)
```

Run the following PowerShell commands from the scratch root. They require CMake 3.31 or later and Visual Studio 2022 Build Tools with C support. The first consumer should locate `WidgetConfig.cmake` and report the missing imported target `Seed::Core`. The corrected package contains a dependency lookup in its config before it loads `WidgetTargets.cmake`. The scratch install is renamed before building the successful consumer.

```powershell
$ErrorActionPreference = 'Stop'
$PSNativeCommandUseErrorActionPreference = $false

function Invoke-CMake {
    cmake @args
    if ($LASTEXITCODE -ne 0) { throw "CMake exited $LASTEXITCODE" }
}

$generator = 'Visual Studio 17 2022'
$scratch = (Get-Location).Path
$broken = Join-Path $scratch 'installed-broken'
$fixed = Join-Path $scratch 'installed-fixed'
$relocated = Join-Path $scratch 'relocated-fixed'
foreach ($prefix in $broken, $fixed, $relocated) {
    if (Test-Path -LiteralPath $prefix) { throw "Use a fresh scratch directory: $prefix exists" }
}

Invoke-CMake -S producer -B b-producer -G $generator -A x64 -DREGISTER_SEED=OFF
Invoke-CMake --build b-producer --config Release
Invoke-CMake --install b-producer --config Release --prefix $broken
$previousErrorAction = $ErrorActionPreference
try {
    $ErrorActionPreference = 'Continue'
    cmake -S consumer -B b-consumer -G $generator -A x64 "-DFIXTURE_PREFIX=$broken" 2>&1 |
        Tee-Object -FilePath 'broken-consumer.log'
    $brokenExit = $LASTEXITCODE
} finally {
    $ErrorActionPreference = $previousErrorAction
}
$diagnostic = Get-Content -LiteralPath 'broken-consumer.log' -Raw
if ($brokenExit -ne 1 -or $diagnostic -notmatch 'imported targets are referenced, but are missing:\s+Seed::Core') {
    throw 'The baseline did not reproduce the missing imported dependency'
}

Invoke-CMake -S producer -B f-producer -G $generator -A x64 -DREGISTER_SEED=ON
Invoke-CMake --build f-producer --config Release
Invoke-CMake --install f-producer --config Release --prefix $fixed
$directory = Get-Item -LiteralPath $fixed
if ($directory.Parent.FullName -ne $scratch -or $directory.Attributes.HasFlag([IO.FileAttributes]::ReparsePoint)) {
    throw 'Unexpected generated install directory'
}
Move-Item -LiteralPath $fixed -Destination $relocated
if (Test-Path -LiteralPath $fixed) { throw 'The original prefix still exists' }
Invoke-CMake -S consumer -B f-consumer -G $generator -A x64 "-DFIXTURE_PREFIX=$relocated"
Invoke-CMake --build f-consumer --config Release
ctest --test-dir f-consumer -C Release --verbose
if ($LASTEXITCODE -ne 0) { throw "CTest exited $LASTEXITCODE" }
```

The successful configure verifies that `Widget::Widget` imports from the relocated prefix. The real consumer link resolves `seed_value` and the test prints `score=42`. The same-prefix dependency lookup in this fixture is specific to its installation layout.
