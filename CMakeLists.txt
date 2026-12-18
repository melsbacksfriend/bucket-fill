cmake_minimum_required(VERSION 3.16)

project(bucket-fill LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executable(bucket-fill main.cpp)

include(GNUInstallDirs)
install(TARGETS bucket-fill
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
)
