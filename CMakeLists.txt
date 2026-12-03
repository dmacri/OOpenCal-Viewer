cmake_minimum_required(VERSION 3.10)

project(OOpenCal-Viewer)

# Export compile_commands.json for tooling (clang-tidy, cppcheck, IWYU, etc.).
# Must be set before the first add_executable(): the flag is read per target at
# generation time, so setting it later leaves the main application out of the database.
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

set(CMAKE_CONFIGURATION_TYPES "Debug;Release")
set(CMAKE_INCLUDE_CURRENT_DIR ON)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Detect whether we are running on an Ubuntu release that may not
# provide a recent-enough GNU toolchain out of the box.  Older
# distributions (e.g. 22.04 LTS) need the ubuntu-toolchain-r/test PPA.
set(UBUNTU_GCC13_HINT "")
if (EXISTS "/etc/os-release")
    file(READ "/etc/os-release" _OS_RELEASE_CONTENTS)
    if (_OS_RELEASE_CONTENTS MATCHES "ID=ubuntu")
        string(REGEX MATCH "VERSION_ID=\"?([0-9]+\\.[0-9]+)" _VER_MATCH "${_OS_RELEASE_CONTENTS}")
        if (CMAKE_MATCH_1)
            set(_UBUNTU_VERSION "${CMAKE_MATCH_1}")
            if (_UBUNTU_VERSION VERSION_LESS "24.04")
                set(UBUNTU_GCC13_HINT
"Your Ubuntu ${_UBUNTU_VERSION} repositories might not ship g++-13 by default.\n"
"If g++-13 is unavailable, install it via:\n"
"  sudo add-apt-repository -y ppa:ubuntu-toolchain-r/test\n"
"  sudo apt update\n"
"  sudo apt install -y gcc-13 g++-13\n"
"  sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-13 100 --slave /usr/bin/g++ g++ /usr/bin/g++-13\n")
            endif()
        endif()
    endif()
endif()

# Provide an explicit and user-friendly diagnostic when the compiler
# is too old to understand C++23.  Ubuntu 22.04, for example, ships
# g++-11 by default which will fail later with confusing errors.
if (CMAKE_CXX_COMPILER_ID STREQUAL "GNU")
    if (CMAKE_CXX_COMPILER_VERSION VERSION_LESS 13)
        set(_gcc_error
            "Detected GNU g++ ${CMAKE_CXX_COMPILER_VERSION}.\n"
            "This project requires a compiler with full C++23 support.\n"
            "Please install a newer toolchain (e.g. sudo apt install g++-13) and rerun CMake.\n")
        if (UBUNTU_GCC13_HINT)
            string(APPEND _gcc_error "\n${UBUNTU_GCC13_HINT}")
        endif()
        message(FATAL_ERROR "${_gcc_error}")
    else()
        message(STATUS "GNU g++ ${CMAKE_CXX_COMPILER_VERSION} provides C++23 support – OK")
    endif()
elseif (CMAKE_CXX_COMPILER_ID MATCHES "Clang")
    if (CMAKE_CXX_COMPILER_VERSION VERSION_LESS 16)
        message(FATAL_ERROR
            "Detected Clang ${CMAKE_CXX_COMPILER_VERSION}.\n"
            "This project requires C++23. Please install clang-16 (or newer) and rerun CMake.")
    else()
        message(STATUS "Clang ${CMAKE_CXX_COMPILER_VERSION} provides C++23 support – OK")
    endif()
else()
    message(WARNING
        "Compiler ${CMAKE_CXX_COMPILER_ID} ${CMAKE_CXX_COMPILER_VERSION} has not been validated.\n"
        "Ensure it supports -std=c++23 before proceeding.")
endif()

set(BUILD_SHARED_LIBS OFF CACHE BOOL "Build libraries statically" FORCE)

# ============================================
# Compiler optimization level
# ============================================
# Choose it with:  -DOOPENCAL_OPTIMIZATION=<none|0|1|2|3|s|g|fast>
#
# Default = none: nothing is added, so the optimization is decided by CMAKE_BUILD_TYPE exactly as before
# (no optimization at all when it is empty). Any other value is added after the flags of CMAKE_BUILD_TYPE, so it wins.
#
# The same value is the default for the model plugins (scripts/build_plugin.sh, examples/custom_model_plugin) and for the
# models compiled on the fly by the Viewer, so all of them (and their precompiled headers) are optimized the same way.
# See cmake/OOpenCalOptimization.cmake and doc/PRECOMPILED_HEADER.md
list(APPEND CMAKE_MODULE_PATH "${CMAKE_SOURCE_DIR}/cmake")
include(OOpenCalOptimization)
oopencal_declare_optimization_option()
oopencal_optimization_options(OOPENCAL_OPTIMIZATION_OPTIONS)
if(OOPENCAL_OPTIMIZATION_OPTIONS)
    message(STATUS "Optimization level: ${OOPENCAL_OPTIMIZATION_NORMALIZED} (${OOPENCAL_OPTIMIZATION_OPTIONS})")
else()
    message(STATUS "Optimization level: none (decided by CMAKE_BUILD_TYPE='${CMAKE_BUILD_TYPE}')")
endif()

# ============================================
# Compiler warnings (optional, full strict set)
# ============================================
# Enable full warning level by running CMake with:
#   -DENABLE_WARNINGS=ON
#
# Default = OFF for fast builds
option(ENABLE_WARNINGS "Enable full compiler warnings" OFF)

function(enable_project_warnings target)
    if (MSVC)
        # /W4: high warning level
        # /permissive-: enforce standard C++ conformance
        # /EHsc: standard C++ exception handling
        target_compile_options(${target} PRIVATE /W4 /permissive- /EHsc)

    elseif (CMAKE_CXX_COMPILER_ID MATCHES "Clang")
        target_compile_options(${target} PRIVATE
            -Wall
            -Wextra
            -Wpedantic
            -Wconversion
            -Wsign-conversion
            -Wdouble-promotion
            -Wnull-dereference
            -Wformat=2
            -Wduplicated-cond
            -Wduplicated-branches
            -Wlogical-op
            -Wold-style-cast
            -Wunused
            -Wuninitialized
            -Woverloaded-virtual
        )

    elseif (CMAKE_CXX_COMPILER_ID MATCHES "GNU")
        target_compile_options(${target} PRIVATE
            -Wall
            -Wextra
            -Wpedantic
            -Wconversion
            -Wsign-conversion
            -Wdouble-promotion
            -Wnull-dereference
            -Wformat=2
            -Wduplicated-cond
            -Wduplicated-branches
            -Wlogical-op
            -Wold-style-cast
            -Wunused
            -Wuninitialized
            -Woverloaded-virtual
        )
    endif()
endfunction()


# ============================================
# Sanitizers (Address + Undefined) - optional
# Enable with:  -DENABLE_SANITIZERS=ON
# Default = ON (good for development & testing)
# Automatically disabled on Windows
# ============================================
option(ENABLE_SANITIZERS "Enable runtime sanitizers (ASan + UBSan)" ON)

function(enable_project_sanitizers target)
    # Enable sanitizers on non-Windows with GCC/Clang
    if (NOT CMAKE_SYSTEM_NAME MATCHES "Windows" AND CMAKE_CXX_COMPILER_ID MATCHES "GNU|Clang")
        include(CheckLibraryExists)

        check_library_exists(asan __asan_init "" HAVE_LIBASAN)
        check_library_exists(ubsan __ubsan_handle_add_overflow "" HAVE_LIBUBSAN)

        if (HAVE_LIBASAN AND HAVE_LIBUBSAN)
            message(STATUS "Sanitizers available: enabling AddressSanitizer and UndefinedBehaviorSanitizer")
            set(SANITIZER_FLAGS "-fsanitize=address,undefined -fno-omit-frame-pointer")
            set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} ${SANITIZER_FLAGS}")
            set(CMAKE_LINKER_FLAGS "${CMAKE_LINKER_FLAGS} ${SANITIZER_FLAGS}")
        else()
            message(WARNING "Sanitizers requested but libasan/libubsan not available on this system")
        endif()
    endif()
endfunction()


# ============================================
# Sources and resources
# ============================================
file(GLOB_RECURSE Headers
    LIST_DIRECTORIES false
    CONFIGURE_DEPENDS
    "${CMAKE_SOURCE_DIR}/*.h"
    "${CMAKE_SOURCE_DIR}/*.hpp"
)
file(GLOB Sources
    LIST_DIRECTORIES false
    CONFIGURE_DEPENDS
    "${CMAKE_SOURCE_DIR}/*.cpp"
)
list(APPEND Sources
    config/Config.cpp
    config/ConfigCategory.cpp
    visualiser/SettingParameter.cpp
    visualiser/SubstateString.cpp
    visualiser/VideoExporter.cpp
    visualiser/Visualiser.cpp
    visualiserProxy/SceneWidgetVisualizerFactory.cpp
    widgets/ClickableLabel.cpp
    widgets/ConfigDetailsDialog.cpp
    widgets/SceneWidget.cpp
    widgets/ColorSettingsDialog.cpp
    widgets/ColorSettings.cpp
    widgets/CompilationSettingsWidget.cpp
    widgets/AboutDialog.cpp
    widgets/ActionParametersDialog.cpp
    widgets/ActionsMenu.cpp
    widgets/CompilationLogWidget.cpp
    widgets/ReductionDialog.cpp
    widgets/ReductionDisplayWidget.cpp
    widgets/SubstateDisplayWidget.cpp
    widgets/SubstatesDockWidget.cpp
    widgets/AddSubstateDialog.cpp
    widgets/CustomInteractorStyle.cpp
    widgets/RulerAxisActor2D.cpp
    widgets/CustomDirectoryDialog.cpp
    widgets/PerformanceSettingsDialog.cpp
    widgets/LocaleSettingsDialog.cpp
    widgets/CellHistoryDialog.cpp
    widgets/StepRangeDialog.cpp
    widgets/TimeSeriesPlot.cpp
    plugins/PluginLoader.cpp
    plugins/ActionRegistry.cpp
    data/SimulationHeader.cpp
    plugins/ActionRunner.cpp
    plugins/ModelLoader.cpp
    plugins/CppModuleBuilder.cpp
    plugins/CompilationConfig.cpp
    plugins/PrecompiledHeader.cpp
    core/ApplicationLocale.cpp
    core/CommandLineParser.cpp
    core/PrecompiledHeaderCommand.cpp
    core/ActionCommand.cpp
    data/ReductionManager.cpp
    data/StepTimeMap.cpp
    data/PerformanceMetrics.cpp
    data/ModelReader.cpp
    data/CompressedStepReader.cpp
    widgets/WaitCursorGuard.cpp
)
file(GLOB Resources
    LIST_DIRECTORIES false
    CONFIGURE_DEPENDS
    "${CMAKE_SOURCE_DIR}/*.qrc"
)
file(GLOB Styles
    LIST_DIRECTORIES false
    CONFIGURE_DEPENDS
    "${CMAKE_SOURCE_DIR}/*.qss"
)
file(GLOB_RECURSE UIs
    LIST_DIRECTORIES false
    CONFIGURE_DEPENDS
    "${CMAKE_SOURCE_DIR}/*.ui"
)
file(GLOB_RECURSE Docs
    LIST_DIRECTORIES false
    CONFIGURE_DEPENDS
    "${CMAKE_SOURCE_DIR}/*.md"
)
set(OTHER_FILES
    LICENSE
    .github/workflows/release--app-image--all-in-one--ubuntu24.04.yml
    .github/workflows/windows-build.yml
    .github/workflows/windows-mingw-all-in-one.yml
    .github/workflows/doxygen-pages.yml
    .github/workflows/test--build-and-run-tests--ubuntu24.04.yml
    .github/workflows/static-analysis-cppcheck.yml
    .github/workflows/static-analysis-flawfinder.yml
    .github/workflows/static-analysis-clang-tidy.yml
    .github/workflows/static-analysis-valgrind.yml
    .githooks/pre-commit
    .clang-format
)

# ============================================
# CMake policies
# ============================================
# CMP0072: FindOpenGL prefers GLVND by default
# Set to NEW to use GLVND (modern OpenGL) instead of legacy GL
if(POLICY CMP0072)
    cmake_policy(SET CMP0072 NEW)
endif()
set(OpenGL_GL_PREFERENCE GLVND)

# ============================================
# Optional VTK dependencies (suppress warnings)
# ============================================
# These packages are optional for VTK and not required for this project.
# We search for them with QUIET to avoid CMake warnings if not found.
find_package(utf8cpp QUIET)
find_package(freetype QUIET)

# ============================================
# VTK dependencies
# ============================================
# NOTE:
# VTK must be found *before* Qt to avoid a known issue in Qt6 (6.8–6.9)
# where re-importing Qt targets (e.g., Qt6::Platform*) causes
# "Some (but not all) targets in this export set were already defined" errors.
# The 'GUISupportQt' module internally calls find_package(Qt6),
# so finding VTK first prevents duplicate Qt target definitions.
find_package(VTK QUIET COMPONENTS
    ChartsCore
    CommonColor
    CommonCore
    CommonDataModel
    FiltersSources
    InteractionStyle
    InteractionWidgets
    RenderingAnnotation
    RenderingContextOpenGL2
    RenderingCore
    RenderingFreeType
    RenderingGL2PSOpenGL2
    RenderingOpenGL2
    RenderingVolume
    RenderingVolumeOpenGL2
    ViewsContext2D
    IOXML
    IOOggTheora
    GUISupportQt
    IOLegacy
)

if(NOT VTK_FOUND)
    message(FATAL_ERROR
        "VTK not found! VTK is too large for automatic download and compilation.\n"
        "Please install VTK using one of these methods:\n"
        "  - vcpkg: `vcpkg install vtk[qt,opengl]`, but you can also use scripts/bootstrap-vcpkg.{sh,bat}\n"
        "  - Ubuntu/Debian: sudo apt install libvtk9-dev libvtk9-qt-dev\n"
        "  - Arch: sudo pacman -S vtk\n"
        "  - Fedora: sudo dnf install vtk-devel\n"
        "  - macOS: brew install vtk\n"
        "  - Or download from: https://vtk.org/download/\n"
        "After installation, specify VTK_DIR if needed:\n"
        "  cmake -DVTK_DIR=/path/to/vtk/lib/cmake/vtk-9.x .."
    )
endif()

# ============================================
# Qt setup + dependencies
# ============================================
set(CMAKE_AUTORCC ON)
set(CMAKE_AUTOMOC "YES")
set(CMAKE_AUTOUIC "YES")

# Qt version selection
# Default: Qt5 (can be overridden with -DUSE_QT6=ON for Qt6)
option(USE_QT6 "Use Qt6 instead of Qt5" OFF)

if(USE_QT6)
    find_package(Qt6 REQUIRED COMPONENTS Core Gui Widgets OpenGL)
    message(STATUS "Using Qt6 (${Qt6_VERSION})")
else()
    find_package(Qt5 REQUIRED COMPONENTS Core Gui Widgets OpenGL)
    message(STATUS "Using Qt5 (${Qt5_VERSION})")
endif()

# ============================================
# Executable target
# ============================================
add_executable(${PROJECT_NAME} MACOSX_BUNDLE
    ${Sources} ${Headers} ${Resources} ${UIs} ${Styles} ${Docs} ${OTHER_FILES}
)

if (ENABLE_WARNINGS)
    enable_project_warnings(${PROJECT_NAME})
endif()

oopencal_apply_optimization(${PROJECT_NAME})

# The models compiled on the fly by the Viewer get the same optimization by default (see CompilationConfig.cpp).
# It is also the value used for their precompiled header, so both stay identical.
if(OOPENCAL_OPTIMIZATION_OPTIONS)
    string(REPLACE ";" " " OOPENCAL_OPTIMIZATION_FLAGS_TEXT "${OOPENCAL_OPTIMIZATION_OPTIONS}")
    target_compile_definitions(${PROJECT_NAME} PRIVATE
        OOPENCAL_OPTIMIZATION_FLAGS="${OOPENCAL_OPTIMIZATION_FLAGS_TEXT}"
    )
endif()

if (ENABLE_SANITIZERS)
    enable_project_sanitizers(${PROJECT_NAME})
endif()

# ============================================
# Project root definition for the viewer
# Adds compile definition OOPENCAL_VIEWER_ROOT
# Default = current project source directory
# Can be overridden by: -DOOPENCAL_VIEWER_ROOT=/custom/path
# ============================================
set(OOPENCAL_VIEWER_ROOT "${CMAKE_SOURCE_DIR}" CACHE PATH
    "Path to the OOpenCAL-Viewer project root directory")

# Resolve to absolute path
get_filename_component(OOPENCAL_VIEWER_ROOT_ABS "${OOPENCAL_VIEWER_ROOT}" ABSOLUTE)

message(STATUS "Using OOPENCAL_VIEWER_ROOT: ${OOPENCAL_VIEWER_ROOT_ABS}")

# Export define to C++ code
target_compile_definitions(${PROJECT_NAME} PRIVATE
    OOPENCAL_VIEWER_ROOT="${OOPENCAL_VIEWER_ROOT_ABS}"
)

# ============================================
# OOpenCAL include directory (optional)
# ============================================
# Default path assumes OOpenCAL is located in a sibling directory
# Directory structure:
#   parent/
#   ├── OOpenCAL/
#   └── OOpenCAL-Visualiser/
# OOPENCAL_DIR should point to the parent directory containing OOpenCAL/
set(OOPENCAL_DIR "${CMAKE_SOURCE_DIR}/.." CACHE PATH "Path to the parent directory containing OOpenCAL sources")

if(OOPENCAL_DIR)
    # Resolve relative path to absolute
    get_filename_component(OOPENCAL_DIR_ABS "${OOPENCAL_DIR}" ABSOLUTE)

    # Check if OOpenCAL subdirectory exists
    if(EXISTS "${OOPENCAL_DIR_ABS}/OOpenCAL")
        message(STATUS "Using OOpenCAL base directory: ${OOPENCAL_DIR_ABS}")
        message(STATUS "OOpenCAL found at: ${OOPENCAL_DIR_ABS}/OOpenCAL")

        target_include_directories(${PROJECT_NAME} PRIVATE
            ${OOPENCAL_DIR_ABS}
            ${OOPENCAL_DIR_ABS}/OOpenCAL
            ${OOPENCAL_DIR_ABS}/OOpenCAL/base
        )

        # Define OOPENCAL_DIR for use in C++ code (use absolute path)
        target_compile_definitions(${PROJECT_NAME} PRIVATE OOPENCAL_DIR="${OOPENCAL_DIR_ABS}")
    else()
        message(WARNING "OOpenCAL not found in: ${OOPENCAL_DIR_ABS}/OOpenCAL")
        message(WARNING "OOPENCAL_DIR should point to the parent directory containing OOpenCAL/")
        message(WARNING "Current structure should be:")
        message(WARNING "  ${OOPENCAL_DIR_ABS}/")
        message(WARNING "  ├── OOpenCAL/")
        message(WARNING "  └── OOpenCAL-Visualiser/")
        message(WARNING "Set correct path with: cmake -DOOPENCAL_DIR=/path/to/parent ..")
    endif()
else()
    message(WARNING "OOPENCAL_DIR not set! Includes like <OOpenCAL/...> may not work.")
endif()


# ============================================
# Precompiled header for on-the-fly compilation of models (optional)
# ============================================
# The directory where the precompiled header is looked for at runtime. It can be overridden by the environment
# variable OOPENCAL_PRECOMPILED_HEADER_DIR or in the compilation settings of the application.
# The header is built by:  cmake --build . --target precompiled-header
# (or by:  OOpenCal-Viewer --buildPrecompiledHeader=<dir>). Nothing changes until it has been built.
# See doc/PRECOMPILED_HEADER.md
set(OOPENCAL_PRECOMPILED_HEADER_DIR "${CMAKE_BINARY_DIR}/precompiled-header" CACHE PATH
    "Directory with the precompiled header used to speed up compilation of models")

if(OOPENCAL_PRECOMPILED_HEADER_DIR)
    get_filename_component(OOPENCAL_PRECOMPILED_HEADER_DIR_ABS "${OOPENCAL_PRECOMPILED_HEADER_DIR}" ABSOLUTE)
    message(STATUS "Precompiled header directory: ${OOPENCAL_PRECOMPILED_HEADER_DIR_ABS}")

    target_compile_definitions(${PROJECT_NAME} PRIVATE
        OOPENCAL_PRECOMPILED_HEADER_DIR="${OOPENCAL_PRECOMPILED_HEADER_DIR_ABS}"
    )

    add_custom_target(precompiled-header
        COMMAND $<TARGET_FILE:${PROJECT_NAME}> --buildPrecompiledHeader=${OOPENCAL_PRECOMPILED_HEADER_DIR_ABS}
        DEPENDS ${PROJECT_NAME}
        COMMENT "Building the precompiled header for on-the-fly compilation of models"
        USES_TERMINAL
        VERBATIM
    )
endif()

# ============================================
# FetchContent setup (offline-friendly)
# ============================================
# The dependencies are fetched once and then reused without attempting updates
# (useful when working without network access).
include(FetchContent)

set(SKIP_UPDATES ON CACHE BOOL "Skip updating FetchContent dependencies after initial download")

if(SKIP_UPDATES)
    set(_UPDATE_ARGS UPDATE_DISCONNECTED ON)
else()
    set(_UPDATE_ARGS)
endif()

# ============================================
# inih library (FetchContent)
# ============================================
FetchContent_Declare(
    inih
    GIT_REPOSITORY https://github.com/benhoyt/inih.git
    GIT_TAG        master
    ${_UPDATE_ARGS}
)

FetchContent_MakeAvailable(inih)

FetchContent_GetProperties(inih)
if(inih_SOURCE_DIR)
    target_sources(${PROJECT_NAME} PRIVATE
        ${inih_SOURCE_DIR}/ini.c
        ${inih_SOURCE_DIR}/cpp/INIReader.cpp
    )
    target_include_directories(${PROJECT_NAME} PRIVATE
        ${inih_SOURCE_DIR}
        ${inih_SOURCE_DIR}/cpp
    )
else()
    message(FATAL_ERROR "inih source directory not found. Ensure initial FetchContent download succeeded.")
endif()

# ============================================
# argparse library (FetchContent)
# ============================================
FetchContent_Declare(
    argparse
    GIT_REPOSITORY https://github.com/p-ranav/argparse.git
    GIT_TAG        v3.0
    ${_UPDATE_ARGS}
)

FetchContent_MakeAvailable(argparse)

FetchContent_GetProperties(argparse)
if(argparse_SOURCE_DIR)
    target_include_directories(${PROJECT_NAME} PRIVATE
        ${argparse_SOURCE_DIR}/include
    )
else()
    message(FATAL_ERROR "argparse source directory not found. Ensure initial FetchContent download succeeded.")
endif()




# ============================================
# C-Blosc2 (FetchContent): reading `mode=compressed` output of OOpenCAL
# ============================================
# Only the Viewer executable needs it: the decompression lives in data/CompressedStepReader.cpp and plugins built
# on the fly resolve it from the executable (see -rdynamic below), so they need neither headers nor library.
# Use -DVIEWER_WITH_BLOSC2=OFF to build without it; mode=compressed then fails with a clear message.
option(VIEWER_WITH_BLOSC2 "Support OOpenCAL mode=compressed (C-Blosc2)" ON)

add_library(viewer_blosc2 INTERFACE)

if(VIEWER_WITH_BLOSC2)
    # Function scope: c-blosc2 has options named BUILD_TESTS / BUILD_EXAMPLES like this project, so its
    # settings are plain variables visible only to that sub-project, not cache entries.
    function(viewer_fetch_blosc2)
        set(BUILD_STATIC ON)
        set(BUILD_SHARED OFF)
        set(BUILD_TESTS OFF)
        set(BUILD_BENCHMARKS OFF)
        set(BUILD_EXAMPLES OFF)
        set(BUILD_FUZZERS OFF)
        set(BUILD_PLUGINS OFF)
        set(CMAKE_POSITION_INDEPENDENT_CODE ON)
        FetchContent_Declare(
            blosc2
            GIT_REPOSITORY https://github.com/Blosc/c-blosc2.git
            GIT_TAG        v3.3.5
            ${_UPDATE_ARGS}
        )
        FetchContent_MakeAvailable(blosc2)
    endfunction()

    viewer_fetch_blosc2()

    if(NOT TARGET blosc2_static)
        message(FATAL_ERROR "C-Blosc2 target 'blosc2_static' not found. Ensure initial FetchContent download succeeded "
                            "or configure with -DVIEWER_WITH_BLOSC2=OFF.")
    endif()

    target_link_libraries(viewer_blosc2 INTERFACE blosc2_static)
    target_compile_definitions(viewer_blosc2 INTERFACE OOPENCAL_VIEWER_WITH_BLOSC2)
endif()

# ============================================
# Linking
# ============================================
if(USE_QT6)
    set(QT_TARGET_PREFIX Qt6)
else()
    set(QT_TARGET_PREFIX Qt5)
endif()

target_link_libraries(${PROJECT_NAME} PRIVATE
    # Qt:
    ${QT_TARGET_PREFIX}::Core
    ${QT_TARGET_PREFIX}::Gui
    ${QT_TARGET_PREFIX}::Widgets
    ${QT_TARGET_PREFIX}::OpenGL
    # VTK:
    ${VTK_LIBRARIES}
    # other:
    viewer_blosc2
)

# Export symbols for plugins to use (Unix-like systems only)
# This allows plugins to call functions from the main executable
if(NOT WIN32)
    target_link_options(${PROJECT_NAME} PRIVATE -rdynamic)
endif()

# MinGW-w64: the same need, but a PE DLL (a model plugin compiled at run time) can only be linked against an import library, so
# the executable has to export its symbols and to produce libOOpenCal-Viewer.dll.a (CMake does it for ENABLE_EXPORTS).
# See scripts/windows-mingw/ and .github/workflows/windows-mingw-all-in-one.yml
if(MINGW)
    set_target_properties(${PROJECT_NAME} PROPERTIES ENABLE_EXPORTS ON)
    target_link_options(${PROJECT_NAME} PRIVATE -Wl,--export-all-symbols)
endif()

vtk_module_autoinit(
    TARGETS ${PROJECT_NAME}
    MODULES VTK::GUISupportQt VTK::IOLegacy VTK::RenderingVolumeOpenGL2 VTK::RenderingContextOpenGL2
)

# ============================================
# Export VTK compile flags as compile definition (this is temporary as long as plugin needs VTK)
# ============================================

# Select the main VTK target (always present)
set(VTK_MAIN_TARGET VTK::CommonCore)

# Safely read target properties (may contain generator expressions)
get_target_property(_vtk_includes ${VTK_MAIN_TARGET} INTERFACE_INCLUDE_DIRECTORIES)
get_target_property(_vtk_defs     ${VTK_MAIN_TARGET} INTERFACE_COMPILE_DEFINITIONS)
get_target_property(_vtk_opts     ${VTK_MAIN_TARGET} INTERFACE_COMPILE_OPTIONS)

# Prepare resolved lists
set(VTK_INCLUDES_EXPANDED "")
set(VTK_DEFS_EXPANDED "")
set(VTK_OPTS_EXPANDED "")

# Function to strip generator expressions like $<BUILD_INTERFACE:...> or $<INSTALL_INTERFACE:...>
function(clean_genex output input_list)
    set(temp_list "")
    foreach(item IN LISTS input_list)
        # Remove $<BUILD_INTERFACE:...> and $<INSTALL_INTERFACE:...>
        string(REGEX REPLACE "\\$<BUILD_INTERFACE:([^>]+)>" "\\1" item "${item}")
        string(REGEX REPLACE "\\$<INSTALL_INTERFACE:([^>]+)>" "\\1" item "${item}")
        string(REGEX REPLACE "\\$<[^>]+>" "" item "${item}") # remove any remaining generator expressions
        string(STRIP "${item}" item)
        if (NOT "${item}" STREQUAL "")
            list(APPEND temp_list "${item}")
        endif()
    endforeach()
    set(${output} "${temp_list}" PARENT_SCOPE)
endfunction()

# Clean all lists
clean_genex(VTK_INCLUDES_EXPANDED "${_vtk_includes}")
clean_genex(VTK_DEFS_EXPANDED "${_vtk_defs}")
clean_genex(VTK_OPTS_EXPANDED "${_vtk_opts}")

# Prepare clean VTK include paths (space-separated) with deduplication
set(VTK_INCLUDES_CLEAN "")
set(VTK_CLEAN_ADDED_PATHS)  # Separate list for clean paths deduplication
foreach(inc IN LISTS VTK_INCLUDES_EXPANDED)
    if (EXISTS "${inc}" AND NOT inc IN_LIST VTK_CLEAN_ADDED_PATHS)
        if(VTK_INCLUDES_CLEAN)
            string(APPEND VTK_INCLUDES_CLEAN " ${inc}")
        else()
            set(VTK_INCLUDES_CLEAN "${inc}")
        endif()
        list(APPEND VTK_CLEAN_ADDED_PATHS "${inc}")
    endif()
endforeach()

# Escape VTK includes for C++ macro - handle quotes properly
set(VTK_INCLUDES_ESCAPED "${VTK_INCLUDES_CLEAN}")
# Replace backslashes with double backslashes for C++ string literal
string(REPLACE "\\" "\\\\" VTK_INCLUDES_ESCAPED "${VTK_INCLUDES_ESCAPED}")
# Replace existing quotes with escaped quotes for C++ string literal
string(REPLACE "\"" "\\\"" VTK_INCLUDES_ESCAPED "${VTK_INCLUDES_ESCAPED}")

# Add as compile definitions (accessible as macros in C++)
target_compile_definitions(${PROJECT_NAME} PRIVATE
    "VTK_INCLUDES=\"${VTK_INCLUDES_ESCAPED}\""
)

# (Optional) Debug print to verify values
message(STATUS "VTK compile includes: ${VTK_INCLUDES_EXPANDED}")
message(STATUS "VTK compile defs: ${VTK_DEFS_EXPANDED}")
message(STATUS "VTK compile opts: ${VTK_OPTS_EXPANDED}")


# ============================================
# Doxygen Documentation (optional)
# ============================================
find_package(Doxygen)

if(DOXYGEN_FOUND)
    find_program(DOT_PROGRAM dot)           # graphviz (dot) - optional

    set(DOXYGEN_INPUT_DIR "${CMAKE_SOURCE_DIR}")
    set(DOXYGEN_OUTPUT_DIR "${CMAKE_BINARY_DIR}/docs")
    set(PROJECT_BRIEF "${PROJECT_NAME} documentation generated by Doxygen")

    set(DOXYFILE_DIR "${CMAKE_SOURCE_DIR}/doc")
    set(DOXYFILE_IN "${DOXYFILE_DIR}/Doxyfile.in")
    set(DOXYFILE_OUT "${CMAKE_BINARY_DIR}/Doxyfile")

if(EXISTS "${DOXYFILE_IN}")
    if(DOT_PROGRAM)
        set(HAVE_DOT "YES")
    else()
        set(HAVE_DOT "NO")
    endif()

    configure_file(${DOXYFILE_IN} ${DOXYFILE_OUT} @ONLY)

    add_custom_target(docs
        COMMAND ${DOXYGEN_EXECUTABLE} ${DOXYFILE_OUT}
        WORKING_DIRECTORY ${CMAKE_BINARY_DIR}
        COMMENT "Generating Doxygen documentation (HTML only)..."
        VERBATIM
    )

    message(STATUS "Doxygen found: ${DOXYGEN_EXECUTABLE}")
    message(STATUS "Docs will be generated at: ${DOXYGEN_OUTPUT_DIR} (HTML)")
    if(DOT_PROGRAM)
        message(STATUS "Graphviz (dot) found: ${DOT_PROGRAM} (class diagrams enabled)")
    else()
        message(STATUS "Graphviz (dot) not found: class diagrams disabled")
    endif()
    else()
        message(WARNING "Doxyfile.in not found in ${DOXYFILE_DIR}. Skipping docs target.")
    endif()
else()
    message(STATUS "Doxygen not found. Skipping docs target.")
endif()

# ============================================
# Development tools:
# ============================================

# include-what-you-use (IWYU)
find_program(IWYU_PATH NAMES include-what-you-use iwyu)

if (IWYU_PATH)
    message(STATUS "Found include-what-you-use: ${IWYU_PATH}")
    set(IWYU_MAPPING_FILE "${CMAKE_SOURCE_DIR}/config/iwyu.imp")
    if (EXISTS "${IWYU_MAPPING_FILE}")
        list(APPEND CMAKE_CXX_INCLUDE_WHAT_YOU_USE
            ${IWYU_PATH}
            -Xiwyu
            --mapping_file=${IWYU_MAPPING_FILE}
        )
        message(STATUS "IWYU mapping file: ${IWYU_MAPPING_FILE}")
    else()
        message(WARNING "IWYU mapping file not found at ${IWYU_MAPPING_FILE}; running without mapping")
        set(CMAKE_CXX_INCLUDE_WHAT_YOU_USE ${IWYU_PATH})
    endif()
else()
    message(WARNING "include-what-you-use not found. Consider installing it for header optimization.")
endif()

# ============================================
# Formatting source code: clang-format
# ============================================

# Collect all relevant source and header files into a single list.
# This makes it easy to maintain and avoids hardcoded directory paths.
set(FORMAT_SOURCES
    ${Sources}
    ${Headers}
)

# Find clang-format executable
find_program(CLANG_FORMAT_EXE NAMES clang-format clang-format-14 clang-format-13 clang-format-12)

if(CLANG_FORMAT_EXE)
    message(STATUS "clang-format found: ${CLANG_FORMAT_EXE}, adding format targets")

    # Create a command-safe list by quoting paths (handles spaces in filenames).
    foreach(file ${FORMAT_SOURCES})
        if(EXISTS "${file}")
            list(APPEND FORMAT_SOURCES_SAFE "${file}")
        endif()
    endforeach()

    # Only add the target if there are files to format
    if(FORMAT_SOURCES_SAFE)
        add_custom_target(clang-format
            COMMAND ${CLANG_FORMAT_EXE} -i -style=file ${FORMAT_SOURCES_SAFE}
            WORKING_DIRECTORY ${CMAKE_SOURCE_DIR}
            COMMENT "Running clang-format on project sources"
            COMMAND_EXPAND_LISTS
        )

        add_custom_target(clang-format-check
            COMMAND ${CLANG_FORMAT_EXE} -style=file -output-replacements-xml ${FORMAT_SOURCES_SAFE}
                | grep -q "replacement offset"
                && (echo \"Files need reformatting\" && exit 1) || echo \"Everything is properly formatted\"
            COMMENT "Checking formatting with clang-format (no changes applied)"
            COMMAND_EXPAND_LISTS
        )
    else()
        message(WARNING "No source files found to format.")
    endif()
else()
    message(STATUS "clang-format not found, skipping format targets")
endif()

# ============================================
# Development tools: Static analysis & linting
# ============================================

# ============================================
# Development tools: Static analysis & linting (final)
# - Project-full clang-tidy (system headers off)
# - Flawfinder on project files
# - Cppcheck using compile_commands.json with excludes
# Excludes: _deps, external, third-party, vendor, tests, Qt-generated, build artifacts
# ============================================

# Build a filtered list of project source/header files to analyze
set(FILTERED_FILES "")
foreach(f ${Sources} ${Headers})
    # skip non-existing
    if (NOT EXISTS "${f}")
        continue()
    endif()

    # Normalize path for pattern matching
    file(TO_CMAKE_PATH "${f}" _fpath)

    # Exclude FetchContent deps and vendor directories (strong ignore)
    if (_fpath MATCHES ".*/_deps/.*" OR
        _fpath MATCHES ".*/external/.*" OR
        _fpath MATCHES ".*/third[-_]party/.*" OR
        _fpath MATCHES ".*/vendor/.*" OR
        _fpath MATCHES ".*/3rd[-_]party/.*" OR
        _fpath MATCHES ".*/contrib/.*")
        continue()
    endif()

    # Exclude vendored OOpenCAL checkout (deps/) and deprecated visualizer sources
    if (_fpath MATCHES ".*/deps/.*" OR
        _fpath MATCHES ".*/visualizer_deprecated/.*")
        continue()
    endif()

    # Exclude explicit libraries that sometimes appear outside _deps
    if (_fpath MATCHES ".*/argparse(/|$).*" OR _fpath MATCHES ".*/inih(/|$).*" OR _fpath MATCHES ".*/tiny_process(/|$).*")
        continue()
    endif()

    # Exclude test folders (unit tests / testdata)
    if (_fpath MATCHES ".*/tests?/.*" OR _fpath MATCHES ".*/testdata?/.*")
        continue()
    endif()

    # Exclude build artifacts and intermediate autogen dirs
    if (_fpath MATCHES ".*/CMakeFiles/.*" OR
        _fpath MATCHES ".*/\\.autogen/.*" OR
        _fpath MATCHES ".*/\\.moc/.*" OR
        _fpath MATCHES ".*/build/.*")
        continue()
    endif()

    # Exclude Qt-generated files (moc, ui, qrc, qmlcache, etc.)
    if (_fpath MATCHES ".*/moc_.*(\\.cpp|\\.cc)?$" OR
        _fpath MATCHES ".*/ui_.*(\\.h|\\.hpp)?$" OR
        _fpath MATCHES ".*/qrc_.*(\\.cpp)?$" OR
        _fpath MATCHES ".*/qmlcache/.*")
        continue()
    endif()

    # Exclude IDE/editor temp files (safety)
    if (_fpath MATCHES ".*~$" OR _fpath MATCHES ".*\\.swp$")
        continue()
    endif()

    # If we reached this point, include the file for analysis
    list(APPEND FILTERED_FILES "${f}")
endforeach()

# Print summary
list(LENGTH FILTERED_FILES _num_filtered)
message(STATUS "Static analysis: ${_num_filtered} source/header files selected for analysis")

# --------------------------------------------
# clang-tidy (Project-full)
# - system headers disabled
# - header-filter set to project source dir so headers in the project are checked
# --------------------------------------------
find_program(CLANG_TIDY NAMES clang-tidy)
if (CLANG_TIDY)
    message(STATUS "Adding command: clang_tidy (Project-full, system headers disabled)")

    # clang-tidy accepts translation units only. Headers are not in compile_commands.json,
    # so when passed directly they are parsed with bare flags (no Qt/VTK include paths)
    # and fail with "file not found". Headers are still checked through --header-filter
    # whenever a .cpp includes them.
    set(TIDY_SOURCES ${FILTERED_FILES})
    list(FILTER TIDY_SOURCES INCLUDE REGEX "\\.cpp$")

    if (TIDY_SOURCES)
        string(REPLACE ";" " " TIDY_SOURCES_STR "${TIDY_SOURCES}")
        set(TIDY_HEADER_FILTER
            "^${CMAKE_SOURCE_DIR}/((config|core|data|examples|plugins|visualiser|visualiserProxy|widgets)/|mainwindow\\.h$)")
        set(TIDY_REPORT "${CMAKE_BINARY_DIR}/clang-tidy-report.txt")

        add_custom_target(clang_tidy
            DEPENDS ${PROJECT_NAME}
            COMMAND bash -c "set -o pipefail; '${CLANG_TIDY}' -p='${CMAKE_BINARY_DIR}' --system-headers=false --header-filter='${TIDY_HEADER_FILTER}' ${TIDY_SOURCES_STR} 2>&1 | tee '${TIDY_REPORT}'"
            WORKING_DIRECTORY ${CMAKE_SOURCE_DIR}
            COMMENT "Running clang-tidy on project sources (system headers disabled)"
            VERBATIM
        )
    else()
        message(WARNING "clang_tidy: no project files to analyze (FILTERED_FILES is empty)")
    endif()
else()
    message(STATUS "clang-tidy not found: skipping clang_tidy target")
endif()

# --------------------------------------------
# flawfinder
# - run only on project files selected above
# --------------------------------------------
find_program(FLAWFINDER_TOOL NAMES flawfinder)
if (FLAWFINDER_TOOL)
    message(STATUS "Adding command: flawfinder (project-only)")

    if (FILTERED_FILES)
        string(REPLACE ";" " " FLAWFINDER_FILES_STR "${FILTERED_FILES}")
        set(FLAWFINDER_REPORT "${CMAKE_BINARY_DIR}/flawfinder-report.txt")
        add_custom_target(flawfinder
            COMMAND bash -c "set -o pipefail; '${FLAWFINDER_TOOL}' --quiet --dataonly --nolink --columns --context --singleline --minlevel=0 ${FLAWFINDER_FILES_STR} 2>&1 | tee '${FLAWFINDER_REPORT}'"
            WORKING_DIRECTORY ${CMAKE_SOURCE_DIR}
            COMMENT "Running flawfinder on project sources (excluding vendor/_deps/Qt-generated)"
            VERBATIM
        )
    else()
        message(WARNING "flawfinder: no project files to analyze (FILTERED_FILES is empty)")
    endif()
else()
    message(STATUS "flawfinder not found: skipping flawfinder target")
endif()

# --------------------------------------------
# cppcheck
# - use compile_commands.json
# - exclude common vendor and build dirs
# --------------------------------------------
find_program(CPPCHECK NAMES cppcheck)
if (CPPCHECK)
    message(STATUS "Adding command: cppcheck")

    # Exclude patterns for cppcheck (directories to ignore)
    set(CPPCHECK_EXCLUDES
        "-i${CMAKE_BINARY_DIR}"
        "-i${CMAKE_SOURCE_DIR}/_deps"
        "-i${CMAKE_SOURCE_DIR}/external"
        "-i${CMAKE_SOURCE_DIR}/third-party"
        "-i${CMAKE_SOURCE_DIR}/third_party"
        "-i${CMAKE_SOURCE_DIR}/vendor"
        "-i${CMAKE_SOURCE_DIR}/3rd-party"
        "-i${CMAKE_SOURCE_DIR}/contrib"
        "-i${CMAKE_SOURCE_DIR}/deps"
        "-i${CMAKE_SOURCE_DIR}/visualizer_deprecated"
        "-i${CMAKE_SOURCE_DIR}/tests"
        "-i${CMAKE_SOURCE_DIR}/test"
        # skip Qt generated (some may live in source tree)
        "-i${CMAKE_SOURCE_DIR}/moc_*"
        "-i${CMAKE_SOURCE_DIR}/ui_*"
        "-i${CMAKE_SOURCE_DIR}/qrc_*"
    )

    string(REPLACE ";" " " CPPCHECK_EXCLUDES_STR "${CPPCHECK_EXCLUDES}")
    # cppcheck writes XML to stderr; keep it in the report file for the artifact upload
    add_custom_target(cppcheck
        COMMAND bash -c "'${CPPCHECK}' --project='${CMAKE_BINARY_DIR}/compile_commands.json' --force --enable=warning,performance,unusedFunction,style,information --xml --xml-version=2 --inline-suppr --suppress=missingIncludeSystem --library=qt --library=posix '--suppress=*:${CMAKE_BINARY_DIR}/*' '--suppress=*:${CMAKE_SOURCE_DIR}/deps/*' ${CPPCHECK_EXCLUDES_STR} 2> '${CMAKE_BINARY_DIR}/cppcheck-report.xml'"
        WORKING_DIRECTORY ${CMAKE_BINARY_DIR}
        COMMENT "Running cppcheck (project) with excludes for vendor/_deps/Qt-generated"
        VERBATIM
    )
else()
    message(STATUS "cppcheck not found: skipping cppcheck target")
endif()


# --------------------------------------------
# valgrind: Memory leak & runtime error analysis
# --------------------------------------------
find_program(VALGRIND_TOOL NAMES valgrind)
if (VALGRIND_TOOL)
    message(STATUS "Adding command: valgrind (runtime memory analysis)")

    # Define path to the built binary automatically
    if (WIN32)
        message(WARNING "Valgrind is not supported on Windows: skipping valgrind target")
    else()
        # Runs every unit-test binary under valgrind (scripts/run-valgrind-tests.sh).
        # The GUI application is not used: it needs a display and takes no test arguments.
        set(VALGRIND_REPORT "${CMAKE_BINARY_DIR}/valgrind-report.txt")

        add_custom_target(valgrind
            DEPENDS ${PROJECT_NAME}
            COMMAND bash "${CMAKE_SOURCE_DIR}/scripts/run-valgrind-tests.sh"
                "${CMAKE_BINARY_DIR}" "${VALGRIND_TOOL}" "${VALGRIND_REPORT}"
            WORKING_DIRECTORY ${CMAKE_SOURCE_DIR}
            COMMENT "Running unit tests under valgrind (memory leaks and invalid accesses)"
            VERBATIM
        )
    endif()
else()
    message(STATUS "valgrind not found: skipping valgrind target")
endif()

# ============================================
# Optional example plugins / demos
# ============================================
option(BUILD_EXAMPLES "Build example plugin demo" ON)

if (BUILD_EXAMPLES)
    message(STATUS "Building example plugins (BUILD_EXAMPLES=ON)")
    add_subdirectory(examples/custom_model_plugin)
    add_subdirectory(examples/trajectory_export_plugin)
else()
    message(STATUS "Skipping example plugins (BUILD_EXAMPLES=OFF)")
endif()

# ============================================
# Tests
# ============================================
option(BUILD_TESTS "Build unit tests" ON)

if (BUILD_TESTS)
    message(STATUS "Building tests (BUILD_TESTS=ON)")
    add_subdirectory(tests)
else()
    message(STATUS "Skipping tests (BUILD_TESTS=OFF)")
endif()
