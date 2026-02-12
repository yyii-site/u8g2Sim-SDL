cmake_minimum_required(VERSION 3.15)

project(u8g2sim LANGUAGES C)

# Find SDL2
find_package(SDL2 REQUIRED)

# Add u8g2 subdirectory
add_subdirectory(u8g2)

file(GLOB u8g2SDL CONFIGURE_DEPENDS "u8g2/sys/sdl/common/*.c")
# Create executable
add_executable(u8g2sim main.c ${u8g2SDL})

# Link libraries
target_link_libraries(u8g2sim PRIVATE SDL2::SDL2 u8g2)

# Include directories
target_include_directories(u8g2sim PRIVATE ${CMAKE_SOURCE_DIR}/u8g2/csrc)
