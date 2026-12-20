cmake_minimum_required(VERSION 4.0)

project(theRestOfYourLife
    VERSION 1.0
    LANGUAGES CXX
)

# C++ Standard
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# Executable
add_executable(theRestOfYourLife
    main.cpp
    hittable.h
    sphere.h
    hittable_list.h
    rtweekend.h
    interval.h
    camera.h
    material.h
    aabb.h
    bvh.h
    texture.h
    rtw_stb_image.h
    external/stb_image.h
    perlin.h
    quad.h
    constant_medium.h
	onb.h
	pdf.h
)