# Include GTest
include(FetchContent)
FetchContent_Declare(
    googletest
    URL https://github.com/google/googletest/archive/refs/tags/v1.14.0.zip
    DOWNLOAD_EXTRACT_TIMESTAMP ON
)

# For Windows: Prevent overriding the parent project's compiler/linker settings
set(gtest_force_shared_crt ON CACHE BOOL "" FORCE)
FetchContent_MakeAvailable(googletest)

# Disable IWYU for GoogleTest targets to avoid warnings from system headers
set_target_properties(gtest PROPERTIES CXX_INCLUDE_WHAT_YOU_USE "")
set_target_properties(gtest_main PROPERTIES CXX_INCLUDE_WHAT_YOU_USE "")
set_target_properties(gmock PROPERTIES CXX_INCLUDE_WHAT_YOU_USE "")
set_target_properties(gmock_main PROPERTIES CXX_INCLUDE_WHAT_YOU_USE "")

# ============================================
# OOpenCAL include directory (optional)
# ============================================
set(OOPENCAL_DIR "${OOPENCAL_DIR}" CACHE PATH "Path to the base directory of OOpenCAL sources")

if(OOPENCAL_DIR)
    message(STATUS "[Tests] Using OOpenCAL directory: ${OOPENCAL_DIR}")
else()
    message(WARNING "[Tests] OOPENCAL_DIR not set! Includes like <OOpenCAL/...> may not work.")
endif()

# Include directories shared by the ModelReader test executables
set(MODEL_READER_TEST_INCLUDES
    ${CMAKE_SOURCE_DIR}
    ${CMAKE_SOURCE_DIR}/data
    ${CMAKE_SOURCE_DIR}/core
    ${CMAKE_SOURCE_DIR}/visualiser
    ${OOPENCAL_DIR}
    ${OOPENCAL_DIR}/OOpenCAL
)

# Add test executable for ModelReader
add_executable(ModelReaderTests
    ModelReaderTests.cpp
    ${CMAKE_SOURCE_DIR}/data/ModelReader.cpp
    # ModelReader.hpp calls readCompressedStep (mode=compressed), so the definition has to be linked in
    ${CMAKE_SOURCE_DIR}/data/CompressedStepReader.cpp
    ${CMAKE_SOURCE_DIR}/data/PerformanceMetrics.cpp
)

# Link against GTest
target_link_libraries(ModelReaderTests
    GTest::gtest_main
    viewer_blosc2
)

# Include directories for the project
target_include_directories(ModelReaderTests PRIVATE ${MODEL_READER_TEST_INCLUDES})

# Define OOPENCAL_DIR for use in C++ code
if(OOPENCAL_DIR)
    target_compile_definitions(ModelReaderTests PRIVATE OOPENCAL_DIR="${OOPENCAL_DIR}")
endif()

# Register ModelReaderTests
add_test(NAME ModelReaderTests COMMAND ModelReaderTests)

# ============================================
# Add test executable for reading mode=compressed (needs C-Blosc2 to create the test data)
# ============================================
if(VIEWER_WITH_BLOSC2)
    add_executable(CompressedStepReaderTests
        CompressedStepReaderTests.cpp
        ${CMAKE_SOURCE_DIR}/data/CompressedStepReader.cpp
        ${CMAKE_SOURCE_DIR}/data/ModelReader.cpp
        ${CMAKE_SOURCE_DIR}/data/PerformanceMetrics.cpp
    )

    target_link_libraries(CompressedStepReaderTests
        GTest::gtest_main
        viewer_blosc2
    )

    target_include_directories(CompressedStepReaderTests PRIVATE ${MODEL_READER_TEST_INCLUDES})

    add_test(NAME CompressedStepReaderTests COMMAND CompressedStepReaderTests)
endif()

# ============================================
# Add test executable for SettingParameter
# ============================================
add_executable(SettingParameterTests
    SettingParameterTests.cpp
    ${CMAKE_SOURCE_DIR}/visualiser/SettingParameter.cpp
)

# Link against GTest
target_link_libraries(SettingParameterTests
    GTest::gtest_main
)

# Include directories for the project
target_include_directories(SettingParameterTests PRIVATE
    ${CMAKE_SOURCE_DIR}
    ${CMAKE_SOURCE_DIR}/visualiser
    ${CMAKE_SOURCE_DIR}/core
)

# Register SettingParameterTests
add_test(NAME SettingParameterTests COMMAND SettingParameterTests)

# ============================================
# Add test executable for PrecompiledHeader helpers
# ============================================
add_executable(PrecompiledHeaderTests
    PrecompiledHeaderTests.cpp
    ${CMAKE_SOURCE_DIR}/plugins/PrecompiledHeader.cpp
)

# Link against GTest
target_link_libraries(PrecompiledHeaderTests
    GTest::gtest_main
)

# Include directories for the project
target_include_directories(PrecompiledHeaderTests PRIVATE
    ${CMAKE_SOURCE_DIR}
    ${CMAKE_SOURCE_DIR}/plugins
)

# Register PrecompiledHeaderTests
add_test(NAME PrecompiledHeaderTests COMMAND PrecompiledHeaderTests)

# ============================================
# Add test executable for GridWorldMapping (header-only, no Qt/VTK)
# ============================================
add_executable(GridWorldMappingTests
    GridWorldMappingTests.cpp
)

target_link_libraries(GridWorldMappingTests
    GTest::gtest_main
)

target_include_directories(GridWorldMappingTests PRIVATE
    ${CMAKE_SOURCE_DIR}
)

add_test(NAME GridWorldMappingTests COMMAND GridWorldMappingTests)

# ============================================
# Add test executable for BenchmarkStatistics (header-only, no Qt/VTK)
# ============================================
add_executable(BenchmarkStatisticsTests
    BenchmarkStatisticsTests.cpp
)

target_link_libraries(BenchmarkStatisticsTests
    GTest::gtest_main
)

target_include_directories(BenchmarkStatisticsTests PRIVATE
    ${CMAKE_SOURCE_DIR}
)

add_test(NAME BenchmarkStatisticsTests COMMAND BenchmarkStatisticsTests)

# ============================================
# Add test executable for ProcessMemory (header-only, no Qt/VTK)
# ============================================
add_executable(ProcessMemoryTests
    ProcessMemoryTests.cpp
)

target_link_libraries(ProcessMemoryTests
    GTest::gtest_main
)

target_include_directories(ProcessMemoryTests PRIVATE
    ${CMAKE_SOURCE_DIR}
)

add_test(NAME ProcessMemoryTests COMMAND ProcessMemoryTests)

# ============================================
# Add test executable for VolumeZSpacing (header-only, no Qt/VTK)
# ============================================
add_executable(VolumeZSpacingTests
    VolumeZSpacingTests.cpp
)

target_link_libraries(VolumeZSpacingTests
    GTest::gtest_main
)

target_include_directories(VolumeZSpacingTests PRIVATE
    ${CMAKE_SOURCE_DIR}
)

add_test(NAME VolumeZSpacingTests COMMAND VolumeZSpacingTests)

# ============================================
# Add test executable for VolumePicking (header-only, no Qt/VTK)
# ============================================
add_executable(VolumePickingTests
    VolumePickingTests.cpp
)

target_link_libraries(VolumePickingTests
    GTest::gtest_main
)

target_include_directories(VolumePickingTests PRIVATE
    ${CMAKE_SOURCE_DIR}
)

add_test(NAME VolumePickingTests COMMAND VolumePickingTests)

# ============================================
# Add test executable for VolumeLayers (header-only, no Qt/VTK)
# ============================================
add_executable(VolumeLayersTests
    VolumeLayersTests.cpp
)

target_link_libraries(VolumeLayersTests
    GTest::gtest_main
)

target_include_directories(VolumeLayersTests PRIVATE
    ${CMAKE_SOURCE_DIR}
)

add_test(NAME VolumeLayersTests COMMAND VolumeLayersTests)

# ============================================
# Add test executable for the history of a cell (reading one cell across steps)
# ============================================
add_executable(CellHistoryTests
    CellHistoryTests.cpp
    ${CMAKE_SOURCE_DIR}/data/ModelReader.cpp
    # ModelReader.hpp calls readCompressedStep (mode=compressed), so the definition has to be linked in
    ${CMAKE_SOURCE_DIR}/data/CompressedStepReader.cpp
    ${CMAKE_SOURCE_DIR}/data/PerformanceMetrics.cpp
)

target_link_libraries(CellHistoryTests
    GTest::gtest_main
    viewer_blosc2
)

target_include_directories(CellHistoryTests PRIVATE
    ${CMAKE_SOURCE_DIR}
    ${CMAKE_SOURCE_DIR}/data
    ${CMAKE_SOURCE_DIR}/core
    ${CMAKE_SOURCE_DIR}/visualiser
    ${OOPENCAL_DIR}
    ${OOPENCAL_DIR}/OOpenCAL
)

if(OOPENCAL_DIR)
    target_compile_definitions(CellHistoryTests PRIVATE OOPENCAL_DIR="${OOPENCAL_DIR}")
endif()

add_test(NAME CellHistoryTests COMMAND CellHistoryTests)

# ============================================
# Add test executable for NumberFormatting (header-only, no Qt/VTK)
# ============================================
add_executable(NumberFormattingTests
    NumberFormattingTests.cpp
)

target_link_libraries(NumberFormattingTests
    GTest::gtest_main
)

target_include_directories(NumberFormattingTests PRIVATE
    ${CMAKE_SOURCE_DIR}
)

add_test(NAME NumberFormattingTests COMMAND NumberFormattingTests)

# ============================================
# Add test executable for ApplicationLocale (number locale of the process, no Qt/VTK)
# ============================================
add_executable(ApplicationLocaleTests
    ApplicationLocaleTests.cpp
    ${CMAKE_SOURCE_DIR}/core/ApplicationLocale.cpp
)

target_link_libraries(ApplicationLocaleTests
    GTest::gtest_main
)

target_include_directories(ApplicationLocaleTests PRIVATE
    ${CMAKE_SOURCE_DIR}
)

add_test(NAME ApplicationLocaleTests COMMAND ApplicationLocaleTests)

# ============================================
# Add test executable for RulerLabelFit (header-only, no Qt/VTK)
# ============================================
add_executable(RulerLabelFitTests
    RulerLabelFitTests.cpp
)

target_link_libraries(RulerLabelFitTests
    GTest::gtest_main
)

target_include_directories(RulerLabelFitTests PRIVATE
    ${CMAKE_SOURCE_DIR}
)

add_test(NAME RulerLabelFitTests COMMAND RulerLabelFitTests)

# ============================================
# Add test executable for CameraPivotMath (header-only, no Qt/VTK)
# ============================================
add_executable(CameraPivotMathTests
    CameraPivotMathTests.cpp
)

target_link_libraries(CameraPivotMathTests
    GTest::gtest_main
)

target_include_directories(CameraPivotMathTests PRIVATE
    ${CMAKE_SOURCE_DIR}
)

add_test(NAME CameraPivotMathTests COMMAND CameraPivotMathTests)

# ============================================
# Add test executable for AppImagePaths (header-only, Qt Core only)
# ============================================
add_executable(AppImagePathsTests
    AppImagePathsTests.cpp
)

target_link_libraries(AppImagePathsTests
    GTest::gtest_main
    ${QT_TARGET_PREFIX}::Core
)

target_include_directories(AppImagePathsTests PRIVATE
    ${CMAKE_SOURCE_DIR}
)

add_test(NAME AppImagePathsTests COMMAND AppImagePathsTests)

# ============================================
# Add test executable for the simulated time (step -> seconds file and its formatting, no Qt/VTK)
# ============================================
add_executable(StepTimeMapTests
    StepTimeMapTests.cpp
    ${CMAKE_SOURCE_DIR}/data/StepTimeMap.cpp
)

target_link_libraries(StepTimeMapTests
    GTest::gtest_main
)

target_include_directories(StepTimeMapTests PRIVATE
    ${CMAKE_SOURCE_DIR}
)

add_test(NAME StepTimeMapTests COMMAND StepTimeMapTests)

add_executable(TimeFormattingTests
    TimeFormattingTests.cpp
)

target_link_libraries(TimeFormattingTests
    GTest::gtest_main
)

target_include_directories(TimeFormattingTests PRIVATE
    ${CMAKE_SOURCE_DIR}
)

add_test(NAME TimeFormattingTests COMMAND TimeFormattingTests)
# Add test executable for ReductionManager (Qt Core only)
# ============================================
add_executable(ReductionManagerTests
    ReductionManagerTests.cpp
    ${CMAKE_SOURCE_DIR}/data/ReductionManager.cpp
)

target_link_libraries(ReductionManagerTests
    GTest::gtest_main
    ${QT_TARGET_PREFIX}::Core
)

target_include_directories(ReductionManagerTests PRIVATE
    ${CMAKE_SOURCE_DIR}
    ${CMAKE_SOURCE_DIR}/data
)

add_test(NAME ReductionManagerTests COMMAND ReductionManagerTests)

# ============================================
# Add test executable for SubstateString (substates line and values of a substate)
# ============================================
add_executable(SubstateStringTests
    SubstateStringTests.cpp
    ${CMAKE_SOURCE_DIR}/visualiser/SubstateString.cpp
    ${CMAKE_SOURCE_DIR}/visualiser/SettingParameter.cpp
)

target_link_libraries(SubstateStringTests
    GTest::gtest_main
)

target_include_directories(SubstateStringTests PRIVATE
    ${CMAKE_SOURCE_DIR}
    ${CMAKE_SOURCE_DIR}/visualiser
    ${CMAKE_SOURCE_DIR}/core
)

add_test(NAME SubstateStringTests COMMAND SubstateStringTests)

# ============================================
# Add test executable for SubstateRange (minimum / maximum of a substate over a range of steps, header-only, no Qt/VTK)
# ============================================
add_executable(SubstateRangeTests
    SubstateRangeTests.cpp
)

target_link_libraries(SubstateRangeTests
    GTest::gtest_main
)

target_include_directories(SubstateRangeTests PRIVATE
    ${CMAKE_SOURCE_DIR}
)

add_test(NAME SubstateRangeTests COMMAND SubstateRangeTests)

# ============================================
# Add test executable for StepRangeDialog (Qt widgets, run with the offscreen platform)
# ============================================
add_executable(StepRangeDialogTests
    StepRangeDialogTests.cpp
    ${CMAKE_SOURCE_DIR}/widgets/StepRangeDialog.cpp
)

target_link_libraries(StepRangeDialogTests
    GTest::gtest_main
    ${QT_TARGET_PREFIX}::Core
    ${QT_TARGET_PREFIX}::Gui
    ${QT_TARGET_PREFIX}::Widgets
)

set_target_properties(StepRangeDialogTests PROPERTIES AUTOMOC ON)

target_include_directories(StepRangeDialogTests PRIVATE
    ${CMAKE_SOURCE_DIR}
)

add_test(NAME StepRangeDialogTests COMMAND StepRangeDialogTests)
set_tests_properties(StepRangeDialogTests PROPERTIES ENVIRONMENT "QT_QPA_PLATFORM=offscreen")

# ============================================
# Add test executable for the minimum / maximum over steps computed by a real visualizer (needs VTK, no window)
# ============================================
add_executable(SubstateRangeVisualizerTests
    SubstateRangeVisualizerTests.cpp
    ${CMAKE_SOURCE_DIR}/data/ModelReader.cpp
    ${CMAKE_SOURCE_DIR}/data/CompressedStepReader.cpp
    ${CMAKE_SOURCE_DIR}/data/PerformanceMetrics.cpp
    ${CMAKE_SOURCE_DIR}/visualiser/SettingParameter.cpp
    ${CMAKE_SOURCE_DIR}/visualiser/SubstateString.cpp
    ${CMAKE_SOURCE_DIR}/visualiser/Visualiser.cpp
    ${CMAKE_SOURCE_DIR}/widgets/ColorSettings.cpp
)

set_target_properties(SubstateRangeVisualizerTests PROPERTIES AUTOMOC ON)

target_link_libraries(SubstateRangeVisualizerTests
    GTest::gtest_main
    viewer_blosc2
    ${VTK_LIBRARIES}
    ${QT_TARGET_PREFIX}::Core
    ${QT_TARGET_PREFIX}::Gui
)

target_include_directories(SubstateRangeVisualizerTests PRIVATE
    ${CMAKE_SOURCE_DIR}
    ${CMAKE_SOURCE_DIR}/data
    ${CMAKE_SOURCE_DIR}/core
    ${CMAKE_SOURCE_DIR}/visualiser
    ${CMAKE_SOURCE_DIR}/visualiserProxy
    ${OOPENCAL_DIR}
    ${OOPENCAL_DIR}/OOpenCAL
)

vtk_module_autoinit(
    TARGETS SubstateRangeVisualizerTests
    MODULES ${VTK_LIBRARIES}
)

add_test(NAME SubstateRangeVisualizerTests COMMAND SubstateRangeVisualizerTests)
# Add test executable for the action plugin mechanism (std only: no Qt, no VTK)
# ============================================
add_executable(ActionApiTests
    ActionApiTests.cpp
    ${CMAKE_SOURCE_DIR}/plugins/ActionRegistry.cpp
)

target_link_libraries(ActionApiTests
    GTest::gtest_main
)

target_include_directories(ActionApiTests PRIVATE
    ${CMAKE_SOURCE_DIR}
    ${CMAKE_SOURCE_DIR}/examples/trajectory_export_plugin
)

add_test(NAME ActionApiTests COMMAND ActionApiTests)

# ============================================
# Add test executable for reading Header.txt (shared by the main window and the actions of plugins)
# ============================================
add_executable(SimulationHeaderTests
    SimulationHeaderTests.cpp
    ${CMAKE_SOURCE_DIR}/data/SimulationHeader.cpp
    ${CMAKE_SOURCE_DIR}/config/Config.cpp
    ${CMAKE_SOURCE_DIR}/config/ConfigCategory.cpp
    ${CMAKE_SOURCE_DIR}/visualiser/SettingParameter.cpp
    ${inih_SOURCE_DIR}/ini.c
    ${inih_SOURCE_DIR}/cpp/INIReader.cpp
)

# Config.cpp includes <QtGlobal>
if(USE_QT6)
    set(SIMULATION_HEADER_TESTS_QT Qt6::Core)
else()
    set(SIMULATION_HEADER_TESTS_QT Qt5::Core)
endif()

target_link_libraries(SimulationHeaderTests
    GTest::gtest_main
    ${SIMULATION_HEADER_TESTS_QT}
)

target_include_directories(SimulationHeaderTests PRIVATE
    ${CMAKE_SOURCE_DIR}
    ${CMAKE_SOURCE_DIR}/config
    ${inih_SOURCE_DIR}
    ${inih_SOURCE_DIR}/cpp
)

add_test(NAME SimulationHeaderTests COMMAND SimulationHeaderTests)
