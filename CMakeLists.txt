cmake_minimum_required(VERSION 3.13)

include($ENV{PICO_SDK_PATH}/external/pico_sdk_import.cmake)

project(my_project C CXX ASM)
set(CMAKE_C_STANDARD 11)

pico_sdk_init()

set(PICO_BOARD pico_w)

add_executable(my_project main.c)

# Serial output
# pico_enable_stdio_usb(my_project 1)
# pico_enable_stdio_uart(my_project 0)

target_link_libraries(my_project
  pico_stdlib
  pico_cyw43_arch_none # Wi-Fi chip driver, even if not using wifi
  # pico_cyw43_arch_lwip_threadsafe_background # this instead of none it TCP/IP
)

# Generate .uf2, .hex, .bin, .map alongside the ELF
pico_add_extra_outputs(my_project)
