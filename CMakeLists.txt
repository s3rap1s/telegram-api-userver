cmake_minimum_required(VERSION 3.20)

if(CMAKE_SOURCE_DIR STREQUAL CMAKE_BINARY_DIR)
    message(
        FATAL_ERROR
            "In-source builds are disabled. Configure the project with "
            "'cmake -S . -B build' or 'cmake --preset dev'."
    )
endif()

project(telegram_api VERSION 0.1.0 LANGUAGES CXX)

include(GNUInstallDirs)
include(CMakePackageConfigHelpers)

list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/cmake")

find_package(userver CONFIG QUIET COMPONENTS core)
if(NOT userver_FOUND)
    include(DownloadUserver)
    download_userver(
        GIT_TAG v2.14
    )
endif()

userver_setup_environment()

set(CMAKE_ARCHIVE_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/${CMAKE_INSTALL_LIBDIR}")
set(CMAKE_LIBRARY_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/${CMAKE_INSTALL_LIBDIR}")
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/${CMAKE_INSTALL_BINDIR}")

file(
    GLOB_RECURSE TELEGRAM_API_SOURCES CONFIGURE_DEPENDS
    "${CMAKE_CURRENT_SOURCE_DIR}/src/*.cpp"
)

add_library(telegram_api)
add_library(telegram::api ALIAS telegram_api)

set_target_properties(
    telegram_api
    PROPERTIES
        EXPORT_NAME api
        OUTPUT_NAME telegram-api
)

target_sources(telegram_api PRIVATE ${TELEGRAM_API_SOURCES})

target_compile_features(telegram_api PUBLIC cxx_std_23)

target_include_directories(
    telegram_api
    PUBLIC
        ${CMAKE_CURRENT_SOURCE_DIR}/include
    PRIVATE
        ${CMAKE_CURRENT_SOURCE_DIR}/src
)

target_link_libraries(
    telegram_api
    PUBLIC
        userver::core
)

set(TELEGRAM_API_CMAKE_DIR "${CMAKE_INSTALL_LIBDIR}/cmake/telegram_api")
set(TELEGRAM_API_INCLUDE_DIR "${CMAKE_INSTALL_INCLUDEDIR}")
set(TELEGRAM_API_LIBRARY_DIR "${CMAKE_INSTALL_LIBDIR}")

if(BUILD_SHARED_LIBS)
    set(TELEGRAM_API_LIBRARY_FILENAME
        "${CMAKE_SHARED_LIBRARY_PREFIX}telegram-api${CMAKE_SHARED_LIBRARY_SUFFIX}"
    )
else()
    set(TELEGRAM_API_LIBRARY_FILENAME
        "${CMAKE_STATIC_LIBRARY_PREFIX}telegram-api${CMAKE_STATIC_LIBRARY_SUFFIX}"
    )
endif()

write_basic_package_version_file(
    "${CMAKE_CURRENT_BINARY_DIR}/telegram_apiConfigVersion.cmake"
    VERSION ${PROJECT_VERSION}
    COMPATIBILITY SameMajorVersion
)

configure_package_config_file(
    "${CMAKE_CURRENT_SOURCE_DIR}/cmake/telegram_apiConfig.cmake.in"
    "${CMAKE_CURRENT_BINARY_DIR}/telegram_apiConfig.cmake"
    INSTALL_DESTINATION "${TELEGRAM_API_CMAKE_DIR}"
    PATH_VARS
        TELEGRAM_API_INCLUDE_DIR
        TELEGRAM_API_LIBRARY_DIR
)

install(
    TARGETS telegram_api
    ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
    INCLUDES DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}
)

install(
    DIRECTORY "${CMAKE_CURRENT_SOURCE_DIR}/include/"
    DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}
)

install(
    FILES
        "${CMAKE_CURRENT_BINARY_DIR}/telegram_apiConfig.cmake"
        "${CMAKE_CURRENT_BINARY_DIR}/telegram_apiConfigVersion.cmake"
    DESTINATION "${TELEGRAM_API_CMAKE_DIR}"
)
