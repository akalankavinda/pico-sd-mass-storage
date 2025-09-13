# Generated Cmake Pico project file

cmake_minimum_required(VERSION 3.13)

set(CMAKE_C_STANDARD 11)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# Initialise pico_sdk from installed location
# (note this can come from environment, CMake cache etc)

# == DO NOT EDIT THE FOLLOWING LINES for the Raspberry Pi Pico VS Code Extension to work ==
if(WIN32)
    set(USERHOME $ENV{USERPROFILE})
else()
    set(USERHOME $ENV{HOME})
endif()
set(sdkVersion 2.2.0)
set(toolchainVersion 14_2_Rel1)
set(picotoolVersion 2.2.0)
set(picoVscode ${USERHOME}/.pico-sdk/cmake/pico-vscode.cmake)
if (EXISTS ${picoVscode})
    include(${picoVscode})
endif()
# ====================================================================================
set(PICO_BOARD pico CACHE STRING "Board type")

# Pull in Raspberry Pi Pico SDK (must be before project)
include(pico_sdk_import.cmake)

project(mass_storage_device C CXX ASM)

# Initialise the Raspberry Pi Pico SDK
pico_sdk_init()

# Add executable. Default name is the project name, version 0.1

add_executable(mass_storage_device 
    main.c 
    flash.c
    ${PICO_SDK_PATH}/lib/tinyusb/lib/fatfs/source/ff.c
    ${PICO_SDK_PATH}/lib/tinyusb/lib/fatfs/source/ffsystem.c
    ${PICO_SDK_PATH}/lib/tinyusb/lib/fatfs/source/ffunicode.c
    fatfs_driver.c
    usb_msc_driver.c
    usb_descriptors.c)

pico_set_program_name(mass_storage_device "mass_storage_device")
pico_set_program_version(mass_storage_device "0.1")



# Modify the below lines to enable/disable output over UART/USB
pico_enable_stdio_uart(mass_storage_device 0)
pico_enable_stdio_usb(mass_storage_device 1)

# Add the standard library to the build
target_link_libraries(mass_storage_device
    pico_stdlib 
    pico_stdlib 
    tinyusb_additions
    tinyusb_board
    tinyusb_device
    hardware_flash
    hardware_sync
    )

# Add the standard include files to the build
target_include_directories(mass_storage_device PRIVATE
    ${CMAKE_CURRENT_LIST_DIR}
    ${PICO_SDK_PATH}/lib/tinyusb/lib/fatfs/source
)

# Add any user requested libraries
target_link_libraries(mass_storage_device 
        hardware_spi
        hardware_pio
        )

pico_add_extra_outputs(mass_storage_device)

