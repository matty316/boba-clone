cmake_minimum_required(VERSION 3.13)

add_subdirectory("../opeGL" "../opeGL")

project(boba)
set(CMAKE_CXX_STANDARD 23)

file(GLOB_RECURSE MY_SOURCES CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/src/*.cpp")
file(GLOB_RECURSE MY_HEADERS CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/include/*.h")

add_executable(boba "${MY_SOURCES}" "${MY_HEADERS}")
target_include_directories(boba PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}/include/")
target_link_libraries(boba PRIVATE opeGL)

add_custom_target(copy_resources ALL
        COMMAND ${CMAKE_COMMAND} -E copy_directory
        ${PROJECT_SOURCE_DIR}/opeGL/resources
        ${PROJECT_BINARY_DIR}/resources
        COMMENT "Copying resources into binary directory")

add_dependencies(boba copy_resources)

target_compile_options(boba PRIVATE -Wall -Wextra -g)
