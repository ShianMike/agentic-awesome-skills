# Build and test the same configuration

Save as `verify_configuration.ps1` in a writable scratch directory. Ensure `cmake`, `ctest` and `ninja` are on PATH. The script creates a fresh source and build pair for each invocation.

```powershell
param([switch]$OmitBuildConfig)

$ErrorActionPreference = 'Stop'
$PSNativeCommandUseErrorActionPreference = $false
$scratchName = 'cmake-config-' + [Guid]::NewGuid().ToString('N').Substring(0, 12)
$scratch = Join-Path (Get-Location).Path $scratchName
$source = Join-Path $scratch 'src'
$build = Join-Path $scratch 'build'
New-Item -ItemType Directory -Path $source | Out-Null

@'
cmake_minimum_required(VERSION 3.24)
project(ConfigurationProbe LANGUAGES NONE)
message(STATUS "Requested CMAKE_BUILD_TYPE=${CMAKE_BUILD_TYPE}")

file(GENERATE OUTPUT "${CMAKE_CURRENT_BINARY_DIR}/value-$<CONFIG>.txt"
     CONTENT "$<CONFIG>\n")
set(marker "${CMAKE_CURRENT_BINARY_DIR}/built-configuration.txt")
add_custom_target(configuration-probe ALL
  COMMAND "${CMAKE_COMMAND}" -E copy
          "${CMAKE_CURRENT_BINARY_DIR}/value-$<CONFIG>.txt" "${marker}"
  VERBATIM)

enable_testing()
add_test(NAME built-configuration
  COMMAND "${CMAKE_COMMAND}" "-DOBSERVED_FILE=${marker}"
          "-DEXPECTED_CONFIG=$<CONFIG>"
          -P "${CMAKE_CURRENT_SOURCE_DIR}/check.cmake")
'@ | Set-Content -LiteralPath (Join-Path $source 'CMakeLists.txt') -Encoding utf8

@'
file(READ "${OBSERVED_FILE}" observed)
string(STRIP "${observed}" observed)
if(NOT "${observed}" STREQUAL "${EXPECTED_CONFIG}")
  message(FATAL_ERROR "Built ${observed}, test requested ${EXPECTED_CONFIG}")
endif()
'@ | Set-Content -LiteralPath (Join-Path $source 'check.cmake') -Encoding utf8

cmake -S $source -B $build -G 'Ninja Multi-Config' `
  '-DCMAKE_CONFIGURATION_TYPES=Debug;Release' '-DCMAKE_BUILD_TYPE=Release'
if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }

if ($OmitBuildConfig) {
    cmake --build $build
} else {
    cmake --build $build --config Release
}
if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }

$observed = (Get-Content -LiteralPath (Join-Path $build 'built-configuration.txt') -Raw).Trim()
ctest --test-dir $build -C Release --output-on-failure --no-tests=error
$testExit = $LASTEXITCODE
[ordered]@{
    requested = 'Release'
    observed = $observed
    testExit = $testExit
} | ConvertTo-Json -Compress
exit $testExit
```

```powershell
pwsh -File verify_configuration.ps1 -OmitBuildConfig
pwsh -File verify_configuration.ps1
```

- The first command builds successfully and records Debug. CTest runs the Release assertion and exits nonzero.
- The second command records Release and CTest exits 0 after running the assertion.
