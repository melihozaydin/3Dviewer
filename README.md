# 3D Scan Viewer

![3D Scan Viewer](Assets/Screenshot.png)

A small C++ demo for viewing height-map-like data as an interactive 3D point cloud. It uses OpenGL and Dear ImGui, and can load a folder of single-channel TIFF images.

This is a visualization demo, not a calibrated measurement or surface-analysis tool. Z scaling is for display. The Fourier filter is experimental and its physical units have not been validated.

## Requirements

- Linux with an OpenGL-capable display
- C++17 compiler
- GLFW, GLEW, GLM, libtiff, and FFTW development packages
- Dear ImGui source (included as a Git submodule)

On Ubuntu, install system dependencies with:

```sh
sudo apt install build-essential libglfw3-dev libglew-dev libglm-dev libtiff-dev libfftw3-dev libgl1-mesa-dev
```

Clone the repository and initialize ImGui:

```sh
git clone https://github.com/melihozaydin/3Dviewer.git
cd 3Dviewer
git submodule update --init --recursive
```

Build from the repository root:

```sh
g++ -std=c++17 -O2 -Iimgui -Iimgui/backends \
  scan_viewer.cpp \
  imgui/imgui.cpp imgui/imgui_draw.cpp imgui/imgui_widgets.cpp imgui/imgui_tables.cpp \
  imgui/backends/imgui_impl_glfw.cpp imgui/backends/imgui_impl_opengl3.cpp \
  -lGL -lGLEW -lglfw -ldl -pthread -ltiff -lfftw3 \
  -o scan_viewer
```

Run `./scan_viewer`. Use the **Data** panel to load generated sample data or enter a folder path containing TIFF images. The loader currently supports single-channel 8-bit unsigned, 16-bit unsigned, and 32-bit floating-point TIFFs; integer values are normalized for display and are not interpreted as calibrated heights.

## Controls

- Left-drag: rotate
- Scroll: zoom
- Shift + left-drag: pan
- **Controls** panel: adjust display Z scale, color range, and color map

## Dependencies and attribution

The GUI uses [Dear ImGui](https://github.com/ocornut/imgui) as a pinned submodule. Other dependencies are GLFW, GLEW, GLM, libtiff, and FFTW. Check each dependency's license when redistributing a built application.
