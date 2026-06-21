cmake_minimum_required(VERSION 3.16)
project(FortranBuilds LANGUAGES C Fortran)

set(CMAKE_BUILD_TYPE RelWithDebInfo)

add_library(modules STATIC
    modules/hash_map_helpers.f90
    modules/StackOps.f90
    modules/BSTModule.f90
    modules/list_types.f90
    modules/list_tools.f90
    modules/nodes.f90
    modules/sorting.f90
    modules/hashfunc.f90
    c_interop/inthash.c
)

file(GLOB PROGRAMS "src/[0-9][0-9]_*.f90")

foreach(src ${PROGRAMS})
    get_filename_component(exe ${src} NAME_WE)

    add_executable(${exe} ${src})
    target_link_libraries(${exe} PRIVATE modules)
endforeach()
