![Build Status: Linux](https://github.com/dmacri/OOpenCal-Viewer/actions/workflows/release--deb-package--ubuntu24.04.yml/badge.svg)
![Static Analysis: cppcheck](https://github.com/dmacri/OOpenCal-Viewer/actions/workflows/static-analysis-cppcheck.yml/badge.svg)
![Static Analysis: flawfinder](https://github.com/dmacri/OOpenCal-Viewer/actions/workflows/static-analysis-flawfinder.yml/badge.svg)
![Static Analysis: clang-tidy](https://github.com/dmacri/OOpenCal-Viewer/actions/workflows/static-analysis-clang-tidy.yml/badge.svg)
![Dynamic Analysis of tests: valgrind](https://github.com/dmacri/OOpenCal-Viewer/actions/workflows/static-analysis-valgrind.yml/badge.svg)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/dmacri/OOpenCal-Viewer/badge)](https://scorecard.dev/viewer/?uri=github.com/dmacri/OOpenCal-Viewer)

# OOpenCal-Viewer

A CMake/C++ project for embedding a VTK 3D view in a Qt window. This application provides a powerful interface for visualizing and interacting with 2D and 3D models and scientific data using the Visualization Toolkit (VTK) within a Qt-based graphical user interface.


![screenshot](icons/screenshot_sciddicatModel.png)

## Project Overview

The OOpenCal-Viewer is designed to:
- Load and visualize 3D models and scientific data
- Provide interactive 3D navigation and manipulation
- Support various visualization techniques through VTK
- Offer a user-friendly interface built with Qt

## Prerequisites

- **Qt 6.x** - The application framework
- **VTK 9.x** - Visualization Toolkit (must be compiled from source)
  - See [Build-VTK.md](doc/Build-VTK.md) for compilation instructions
- **OOpenCAL** - Required for certain model types
  - The project uses headers from the OOpenCAL library
  - Set the `OOPENCAL_DIR` CMake variable to point to your OOpenCAL base directory
- **C-Blosc2** - Needed to read simulations saved with `mode=compressed`
  - Downloaded and built automatically by CMake (needs network access during the first configuration)
  - Use `-DVIEWER_WITH_BLOSC2=OFF` to build without it; see [Output formats](doc/LOAD_MODEL_FROM_DIRECTORY.md#output-formats)

### OOpenCAL Setup

In CMake, set the `OOPENCAL_DIR` variable to the base directory of your OOpenCAL installation. For example, if your OOpenCAL files are located at:
```
~/BestSoftwareEver/OOpenCAL/models/MyModel/MyModelCell.h
```
Then set:
```
OOPENCAL_DIR=~/BestSoftwareEver
```

## Documentation

### API Documentation

Comprehensive API documentation is available and can be generated using Doxygen:

```bash
doxygen Doxyfile
```

The generated documentation will be available in the `doc/html` directory.

### Additional Documentation

- **[doc/LOAD_MODEL_FROM_DIRECTORY.md](doc/LOAD_MODEL_FROM_DIRECTORY.md)** - User guide for loading models from directory
- **[doc/DEVELOPER_GUIDE_MODEL_LOADING.md](doc/DEVELOPER_GUIDE_MODEL_LOADING.md)** - Developer documentation for model loading feature
- **[doc/PRECOMPILED_HEADER.md](doc/PRECOMPILED_HEADER.md)** - Speeding up on-the-fly compilation of models with a precompiled header
- **[doc/PLUGIN_USER_GUIDE.md](doc/PLUGIN_USER_GUIDE.md)** - Complete guide to creating and using plugins
- **[doc/PLUGIN_ARCHITECTURE.md](doc/PLUGIN_ARCHITECTURE.md)** - Technical implementation details
- **[doc/ACTION_PLUGINS.md](doc/ACTION_PLUGINS.md)** - Action plugins: model-specific exports and analyses (e.g. pedestrian trajectories) as shared libraries
- **[doc/VIEW_MODES.md](doc/VIEW_MODES.md)** - 2D/3D view modes documentation
- **[doc/CELL_HISTORY_PLOT.md](doc/CELL_HISTORY_PLOT.md)** - Plot of the substates of a clicked cell over the whole simulation
- **[doc/SIMULATED_TIME.md](doc/SIMULATED_TIME.md)** - Showing the simulated time (optional `*-time.txt` file) next to the step number
- **[doc/NUMBER_LOCALE.md](doc/NUMBER_LOCALE.md)** - Choosing the locale (decimal separator) in which numbers of the models are read and written
- **[doc/Build-VTK.md](doc/Build-VTK.md)** - VTK compilation instructions
- **[examples/custom_model_plugin/](examples/custom_model_plugin/)** - Working example of a plugin
- **[examples/model_header_example/](examples/model_header_example/)** - Example Header.txt configuration file

## Project Structure

Key components of the project include:

- **ModelReader**: Handles reading and parsing model data from files
- **MainWindow**: The main application window and UI implementation
- **Config**: Manages application configuration and settings
- **Visualization**: Contains VTK-based visualization components

## How the Visualizer Works

- **Simulation directories**: Each run starts from a directory opened via `File → Open Model Directory`. The directory contains `Header.txt`, generated data files, and optionally the model C++ header and compiled module. `Header.txt` defines grid dimensions, number of simulation steps, output file prefix, and node tiling. The `GENERAL` section provides values such as `number_of_columns`, `number_of_rows`, and `output_file_name`, while the `DISTRIBUTED` section describes how many nodes (`number_node_x`, `number_node_y`) partition the domain.
- **Generated output files**: The `output_file_name` parameter is the basename for data generated by OOpenCAL simulations. For a name like `output_file_name=sciddicaTout`, the viewer expects per-node data inside `models/<ModelName>/Output/` as pairs of files: `sciddicaTout{NODE}_index.txt` with `<step> <offset>` mappings and `sciddicaTout{NODE}.txt` storing the serialized cell values for every step.
- **Step playback and navigation**: When a configuration is loaded, the application rebuilds the global grid by reading each node file for the chosen step, stitching them into a complete scene, and rendering both the combined view and per-node boundaries. You can scrub steps with the playback controls, keyboard arrows, or the step spin box; the viewer keeps UI elements in sync and reports mismatches between declared and available steps.
- **Model-specific loaders**: Each model defines its own `Element` type and parsing rules. Plugins register readers through `SceneWidgetVisualizerFactory`, so the same viewer can inspect multiple simulation formats. Load models dynamically through `Model → Load Plugin…`, place plugins in `./plugins/`, or supply them via the `--loadModel` command-line argument. 
- **Rendering pipeline**: `SceneWidget` hosts the VTK scene, managing 2D/3D camera modes, dynamic color maps, and auxiliary overlays (grid lines, orientation axes, rulers). Data changes trigger incremental renders to keep interaction responsive while navigating large datasets.

## Building the Project

1. Create a build directory and configure the project:
   ```bash
   mkdir build && cd build
   cmake .. -DOOPENCAL_DIR=/path/to/your/OOpenCAL
   ```

2. Build the project:
   ```bash
   make
   ```

3. Run the application:
   ```bash
   ./QtVtkViewer
   ```
   
## Command-Line Arguments

The application supports various command-line arguments for automated testing, batch processing, and customized startup behavior.

### Quick Examples

```bash
# Load simulation directory with specific model
./QtVtkViewer /path/to/model/directory --startingModel=MyModel

# Generate video automatically
./QtVtkViewer /path/to/model/directory --generateMoviePath=/tmp/movie.ogv --exitAfterLastStep

# Generate image at specific step
./QtVtkViewer /path/to/model/directory --step=100 --generateImagePath=/tmp/step100.png

# Measure how fast the steps from step 100 to the last one are shown with the texture rendering
./QtVtkViewer /path/to/model/directory --step=100 --renderingMode=texture --benchmark
```

For complete documentation of all available arguments, see **[doc/COMMAND_LINE_ARGUMENTS.md](doc/COMMAND_LINE_ARGUMENTS.md)**.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
```cpp
#include <OOpenCAL/models/MyModel/MyModelCell.h>
````
work correctly.

## Usage

1. Clone or download this repository.
2. Open CMakeLists.txt in Qt Creator.
3. Configure project.

   1. Set build directory.
   2. Specify VTK\_DIR.
   3. Specify OOPENCAL\_DIR (see above).
4. Build project.

Done. Happy coding :)

## Features

### 🔌 Plugin System for Custom Models (NEW!)

The application now supports **loading custom models as plugins** without recompiling the application!

**Key Benefits:**
- ✅ Add custom models as shared libraries (.so files)
- ✅ No recompilation of the main application needed
- ✅ **Load plugins via GUI** - Model → Load Plugin... (Ctrl+P)
- ✅ Auto-load from `./plugins/` directory at startup
- ✅ Full example plugin included in `examples/custom_model_plugin/`

**Quick Start (GUI Method):**
1. Launch QtVtkViewer
2. Go to **Model → Load Plugin...** (or press Ctrl+P)
3. Select your `.so` file
4. Your model appears in the Model menu immediately!

**Quick Start (Auto-load Method):**
```bash
# Create your custom cell model inheriting from Element
# Compile it as a plugin (.so)
# Place in ./plugins/ directory
# Launch QtVtkViewer - your model appears automatically!
```

See **[doc/PLUGIN_USER_GUIDE.md](doc/PLUGIN_USER_GUIDE.md)** for complete guide and examples.

### 📁 Load Models from Directory (NEW!)

The application now supports **loading OOpenCAL models directly from a directory** with automatic compilation!

**Key Features:**
- ✅ Load models from directory containing `Header.txt` and C++ source
- ✅ Automatic compilation of C++ models to shared libraries
- ✅ Smart detection: uses pre-compiled .so if available
- ✅ Comprehensive error reporting with compilation logs
- ✅ Full integration with existing plugin system
- ✅ **Load via GUI** - File → Open Model Directory... (Ctrl+O)

**How It Works:**
1. User selects a directory containing a model
2. Application reads `Header.txt` configuration
3. Finds C++ model source file (*.h)
4. Checks if compiled module (.so) exists
5. If not, automatically compiles using Clang
6. Loads compiled module and adds to Model menu

**Quick Start:**
```bash
# Directory structure
MyModel/
├── Header.txt          # Configuration file
├── MyModelCell.h       # C++ model source
└── Output/             # (Optional) Simulation output data
    ├── MyModel_0.txt
    └── MyModel_1.txt

# In GUI:
# 1. File → Open Model Directory...
# 2. Select MyModel directory
# 3. Model automatically compiles and loads!
```

**Header.txt Format:**
```ini
GENERAL:
    number_of_columns=500
    number_of_rows=500
    number_of_steps=500
    output_file_name=mymodel

DISTRIBUTED:
    number_node_x=1
    number_node_y=1

VISUALIZATION:
    substates=h,z
    mode=binary
    reduction=sum,min,max
```

See **[doc/LOAD_MODEL_FROM_DIRECTORY.md](doc/LOAD_MODEL_FROM_DIRECTORY.md)** for complete guide and **[examples/model_header_example/](examples/model_header_example/)** for example files.

### ✨ Runtime Model Switching & Configuration Loading

The application supports **dynamic model switching and configuration loading at runtime**:

**Model Switching:**
- Switch between different cell models via the **Model menu**
- Add your own via plugins (no recompilation!)
- Easy to extend with new models

**Simulation Directory Loading:**
- Load new simulation directories via **File → Open Model Directory** (Ctrl+O)
- Automatically clears scene and reloads with new parameters from `Header.txt`
- Updates GUI (steps, dimensions, directory contents) automatically

### 🎥 2D and 3D View Modes

The application supports switching between **2D** and **3D** visualization modes!

**2D Mode (Default):**
- Top-down orthographic view optimized for 2D cellular automata
- Rotation disabled to prevent accidental camera movement
- Zoom and pan enabled
- **2D Ruler axes** with scale, tick marks, and grid lines around the scene

**3D Mode:**
- Full 3D perspective view with interactive camera controls
- Mouse-based rotation, pan, and zoom
- Precise camera control via sliders:
  - **Azimuth** slider: Horizontal rotation (-180° to +180°)
  - **Elevation** slider: Vertical tilt (-90° to +90°)
- **Interactive orientation axes** in bottom-left corner: drag them to rotate the scene (the angle sliders follow), click an axis end to look along that axis
- Perfect for examining data from different angles

**How to Use:**
- Switch modes via **View → 2D Mode** or **View → 3D Mode**
- In 3D mode, camera control sliders appear above playback controls
- See [VIEW_MODES.md](doc/VIEW_MODES.md) for detailed documentation

**Quick Start:**
1. Run the application
2. **Model** → Load Plugin... (optional, if the directory should use an existing plugin)
3. **File → Open Model Directory** → Select the directory containing `Header.txt`
4. **View** → Choose 2D or 3D mode
5. Done! Visualization loaded
## License

This project is licensed under the Apache License 2.0 - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

* Icons from [icons8.com](https://icons8.com/)
