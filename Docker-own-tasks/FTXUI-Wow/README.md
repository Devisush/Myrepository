# Wow - консольное псевдографисеское приложение на C++ и FTXUI

Создал main.cpp:

```cpp
#include <chrono>
#include <thread>
#include <random>
#include <ftxui/component/captured_mouse.hpp>
#include <ftxui/component/component.hpp>
#include <ftxui/component/component_options.hpp>
#include <ftxui/component/screen_interactive.hpp>
#include <ftxui/dom/elements.hpp>

using namespace ftxui;
using namespace std::chrono_literals;
int main() {
  auto screen = ScreenInteractive::TerminalOutput();
  float value = 0.5f;
  bool increasing = true;
  std::thread update([&] {
    while (true) {
      std::this_thread::sleep_for(50ms);
      if (increasing) {
        value += 0.01f;
        if (value > 1.0f) increasing = false;
      } else {
        value -= 0.01f;
        if (value < 0.0f) increasing = true;
      }
      screen.Post([&] {});
    }
  });
  auto quit_button = Button("Exit", screen.ExitLoopClosure(), ButtonOption::Animated());
  auto component = Renderer(quit_button, [&] {
    return vbox({
             text("Hello from FTXUI!") | bold | color(Color::Cyan),
             separator(),
             hbox({
               text("Gauge:"),
               gauge(value) | size(WIDTH, EQUAL, 30) | color(Color::Green),
             }),
             separator(),
             quit_button->Render(),
           }) | border;
  });
  screen.Loop(component);
  update.detach();
  return 0;
}
```

Создал CMakeLists.txt:

```cmake
cmake_minimum_required(VERSION 3.10)
project(ftxui_wow)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
include(FetchContent)
FetchContent_Declare(ftxui
  GIT_REPOSITORY https://github.com/ArthurSonzogni/FTXUI.git
  GIT_TAG v5.0.0
)
FetchContent_MakeAvailable(ftxui)
add_executable(ftxui_wow main.cpp)
target_link_libraries(ftxui_wow PRIVATE ftxui::component ftxui::dom ftxui::screen)
```

Создал Dockerfile:

```dockerfile
FROM ubuntu:22.04 AS build
RUN apt-get update && apt-get install -y \
    build-essential \
    cmake \
    git \
    && rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY main.cpp CMakeLists.txt ./
RUN mkdir build && cd build && \
    cmake .. && \
    make
FROM ubuntu:22.04
RUN apt-get update && apt-get install -y \
    libstdc++6 \
    && rm -rf /var/lib/apt/lists/*
COPY --from=build /app/build/ftxui_wow /usr/local/bin/ftxui_wow
CMD ["ftxui_wow"]
```

Построил образ:

![](./build.png)

Запустил:

![](./run.png)