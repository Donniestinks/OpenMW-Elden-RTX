cmake_minimum_required(VERSION 4.4)

# Every configuration's flags, set as CMake sets each language's defaults.
set(CMAKE_USER_MAKE_RULES_OVERRIDE "${CMAKE_CURRENT_SOURCE_DIR}/cmake/Flags.cmake")

project(
    OpenMW
    VERSION 0.53.0
    LANGUAGES
        C
        CXX
)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
# The tree has no C++20 modules, and CMP0155's scan would preprocess every file twice.
set(CMAKE_CXX_SCAN_FOR_MODULES OFF)

# The engine-independent combat tests can run without graphics/audio dependencies.
option(BUILD_ELDENCOMBAT_ONLY "Configure only the standalone Elden combat tests" OFF)
option(BUILD_ELDENCOMBAT_TESTS "Build standalone Elden combat tests" OFF)
option(OPENMW_ELDENCOMBAT_COMPILED_TIMINGS "Embed a local game-derived timing header (disable for redistribution)" ON)
if(BUILD_ELDENCOMBAT_ONLY OR BUILD_ELDENCOMBAT_TESTS)
    enable_testing()
    add_executable(eldencombat-tests components/eldencombat/combat.cpp components/eldencombat/tests.cpp)
    add_test(NAME eldencombat COMMAND eldencombat-tests)
    add_executable(eldenbossarts-tests components/eldencombat/combat.cpp components/eldencombat/bossarttests.cpp)
    add_test(NAME eldenbossarts COMMAND eldenbossarts-tests)
    add_executable(eldenrollweight-tests components/eldencombat/combat.cpp components/eldencombat/rollweighttests.cpp)
    add_test(NAME eldenrollweight COMMAND eldenrollweight-tests)
    add_executable(eldendamage-tests components/eldencombat/combat.cpp components/eldencombat/damagetests.cpp)
    add_test(NAME eldendamage COMMAND eldendamage-tests)
    add_executable(eldenjump-tests components/eldencombat/combat.cpp CI/eldenring-test-jump.cpp)
    target_include_directories(eldenjump-tests PRIVATE "${CMAKE_CURRENT_SOURCE_DIR}")
    add_test(NAME eldenjump COMMAND eldenjump-tests)
    add_executable(eldenanimation-tests components/eldencombat/animations.cpp components/eldencombat/animationtests.cpp)
    add_test(NAME eldenanimation COMMAND eldenanimation-tests)
    add_executable(eldenlocomotion-tests components/eldencombat/animations.cpp CI/eldenring-test-locomotion.cpp)
    target_include_directories(eldenlocomotion-tests PRIVATE "${CMAKE_CURRENT_SOURCE_DIR}")
    add_test(NAME eldenlocomotion COMMAND eldenlocomotion-tests)
    add_executable(eldenspellcasting-tests components/eldencombat/animations.cpp CI/eldenring-test-spellcasting.cpp)
    target_include_directories(eldenspellcasting-tests PRIVATE "${CMAKE_CURRENT_SOURCE_DIR}")
    add_test(NAME eldenspellcasting COMMAND eldenspellcasting-tests)
    add_executable(eldenthrowing-tests components/eldencombat/animations.cpp CI/eldenring-test-throwing.cpp)
    target_include_directories(eldenthrowing-tests PRIVATE "${CMAKE_CURRENT_SOURCE_DIR}")
    add_test(NAME eldenthrowing COMMAND eldenthrowing-tests)
    add_executable(eldenbow-tests components/eldencombat/animations.cpp CI/eldenring-test-bow.cpp)
    target_include_directories(eldenbow-tests PRIVATE "${CMAKE_CURRENT_SOURCE_DIR}")
    add_test(NAME eldenbow COMMAND eldenbow-tests)
    add_executable(eldeninput-tests components/eldencombat/inputtests.cpp)
    target_include_directories(eldeninput-tests PRIVATE "${CMAKE_CURRENT_SOURCE_DIR}")
    add_test(NAME eldeninput COMMAND eldeninput-tests)
    add_executable(eldenai-tests components/eldencombat/combat.cpp
        components/eldencombat/aitactics.cpp components/eldencombat/aitests.cpp)
    add_test(NAME eldenai COMMAND eldenai-tests)
    add_executable(eldennavigation-tests CI/eldenring-test-navigation.cpp)
    target_include_directories(eldennavigation-tests PRIVATE "${CMAKE_CURRENT_SOURCE_DIR}")
    add_test(NAME eldennavigation COMMAND eldennavigation-tests)
    add_executable(eldenactorpassthrough-tests CI/eldenring-test-actor-passthrough.cpp)
    target_include_directories(eldenactorpassthrough-tests PRIVATE "${CMAKE_CURRENT_SOURCE_DIR}")
    add_test(NAME eldenactorpassthrough COMMAND eldenactorpassthrough-tests)
    add_executable(eldentimingdata-tests components/eldencombat/combat.cpp components/eldencombat/timingdatatests.cpp)
    add_test(NAME eldentimingdata COMMAND eldentimingdata-tests)
    if(OPENMW_ELDENCOMBAT_COMPILED_TIMINGS AND EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/components/eldencombat/imported_timings.hpp")
        target_compile_definitions(eldenjump-tests PRIVATE OPENMW_ELDENCOMBAT_IMPORTED_TIMINGS)
        # Keep the fallback behavior suite independent of local game data.
        # Compile another controller with the real table to verify imported routing.
        add_executable(eldencombat-imported-tests
            components/eldencombat/combat.cpp components/eldencombat/animations.cpp components/eldencombat/importedtests.cpp)
        target_compile_definitions(eldencombat-imported-tests PRIVATE OPENMW_ELDENCOMBAT_IMPORTED_TIMINGS)
        add_test(NAME eldencombat-imported COMMAND eldencombat-imported-tests)
        add_executable(eldenbossarts-imported-tests
            components/eldencombat/combat.cpp components/eldencombat/bossarttests.cpp)
        target_compile_definitions(eldenbossarts-imported-tests PRIVATE OPENMW_ELDENCOMBAT_IMPORTED_TIMINGS)
        add_test(NAME eldenbossarts-imported COMMAND eldenbossarts-imported-tests)
        add_executable(eldenrollweight-imported-tests
            components/eldencombat/combat.cpp components/eldencombat/rollweighttests.cpp)
        target_compile_definitions(eldenrollweight-imported-tests PRIVATE OPENMW_ELDENCOMBAT_IMPORTED_TIMINGS)
        add_test(NAME eldenrollweight-imported COMMAND eldenrollweight-imported-tests)
        add_executable(eldendamage-imported-tests
            components/eldencombat/combat.cpp components/eldencombat/damagetests.cpp)
        target_compile_definitions(eldendamage-imported-tests PRIVATE OPENMW_ELDENCOMBAT_IMPORTED_TIMINGS)
        add_test(NAME eldendamage-imported COMMAND eldendamage-imported-tests)
        add_executable(eldenai-imported-tests components/eldencombat/combat.cpp
            components/eldencombat/aitactics.cpp components/eldencombat/aitests.cpp)
        target_compile_definitions(eldenai-imported-tests PRIVATE OPENMW_ELDENCOMBAT_IMPORTED_TIMINGS)
        add_test(NAME eldenai-imported COMMAND eldenai-imported-tests)
        add_executable(eldentimingdata-imported-tests
            components/eldencombat/combat.cpp components/eldencombat/timingdatatests.cpp)
        target_compile_definitions(eldentimingdata-imported-tests PRIVATE OPENMW_ELDENCOMBAT_IMPORTED_TIMINGS)
        add_test(NAME eldentimingdata-imported COMMAND eldentimingdata-imported-tests)
    endif()
endif()
if(BUILD_ELDENCOMBAT_ONLY)
    return()
endif()

# Every preset names ccache, and a box without it compiles without it rather than failing every
# compile: a release's runner keeps no cache and has none installed.
foreach(language C CXX)
    if(CMAKE_${language}_COMPILER_LAUNCHER STREQUAL "ccache")
        find_program(OPENMW_CCACHE ccache)
        if(NOT OPENMW_CCACHE)
            message(STATUS "No ccache: ${language} compiles without a launcher")
            set(CMAKE_${language}_COMPILER_LAUNCHER "" CACHE STRING "" FORCE)
        endif()
    endif()
endforeach()

include(cmake/Options.cmake)
include(cmake/Checks.cmake)
include(cmake/Links.cmake)

# The version the programs report: the release (`project`), the API revisions scripts and shaders check, and
# the commit, which `components/version` reads at every build. A build is of a Git clone, as every build's
# set is named from Git (`omw`), and the version names its commit. The copyright year is the earliest the
# programs state: a commit of a later year states its own (`cmake/GitVersion.cmake`).
set(OPENMW_COPYRIGHT_YEAR "2026")
set(OPENMW_LUA_API_REVISION 166)
set(OPENMW_POSTPROCESSING_API_REVISION 5)
set(OPENMW_DOC_BASEURL "https://openmw.readthedocs.io/en/")
if(NOT EXISTS "${PROJECT_SOURCE_DIR}/.git")
    message(FATAL_ERROR "Build from a Git clone: the version names its commit")
endif()
find_package(Git REQUIRED)

# moc and uic one at a time inside each target: Ninja already runs the targets in parallel, and CI
# measured the nested parallelism slower.
set(CMAKE_AUTOGEN_PARALLEL 1)

# What `cmake/Flags.cmake` asks of the compiler, refused here by name where it has none: position-independent
# programs, which MSVC's always are (`/DYNAMICBASE`) and CMake has no flag of its for, and link-time optimisation
# where a configure asks for it with CMake's own `CMAKE_INTERPROCEDURAL_OPTIMIZATION`, as the release preset does.
if(NOT MSVC)
    include(CheckPIESupported)
    check_pie_supported(OUTPUT_VARIABLE pie_output)
    foreach(language C CXX)
        if(NOT CMAKE_${language}_LINK_PIE_SUPPORTED)
            message(FATAL_ERROR "The ${language} linker makes no position-independent program: ${pie_output}")
        endif()
    endforeach()
endif()
if(CMAKE_INTERPROCEDURAL_OPTIMIZATION)
    include(CheckIPOSupported)
    check_ipo_supported()
endif()

include(cmake/Dependencies.cmake)

if(BUILD_ELDENCOMBAT_TESTS)
    add_executable(eldenretarget-tests CI/eldenring-test-retarget.cpp components/eldencombat/animations.cpp)
    target_include_directories(eldenretarget-tests PRIVATE "${CMAKE_CURRENT_SOURCE_DIR}")
    # osg::Quat's inline methods are DLL imports in the Windows headers.
    target_link_libraries(eldenretarget-tests PRIVATE OpenSceneGraph::osg OpenSceneGraph::OpenThreads)
    add_test(NAME eldenretarget COMMAND eldenretarget-tests)
    add_executable(eldengrip-tests CI/eldenring-test-grip.cpp)
    target_include_directories(eldengrip-tests PRIVATE "${CMAKE_CURRENT_SOURCE_DIR}")
    target_link_libraries(eldengrip-tests PRIVATE OpenSceneGraph::osg OpenSceneGraph::OpenThreads)
    add_test(NAME eldengrip COMMAND eldengrip-tests)
    # Uses the production NIF retarget callbacks, without a window or game assets.
    add_executable(eldenspear-tests CI/eldenring-test-spear.cpp
        apps/openmw/mwrender/eldenanimation.cpp components/eldencombat/animations.cpp
        components/nifosg/matrixtransform.cpp)
    target_include_directories(eldenspear-tests PRIVATE "${CMAKE_CURRENT_SOURCE_DIR}")
    target_link_libraries(eldenspear-tests PRIVATE OpenSceneGraph::osg OpenSceneGraph::OpenThreads)
    add_test(NAME eldenspear COMMAND eldenspear-tests)
    add_executable(eldengroundrecovery-tests CI/eldenring-test-ground-recovery.cpp
        apps/openmw/mwphysics/contacttestwrapper.cpp)
    target_include_directories(eldengroundrecovery-tests PRIVATE "${CMAKE_CURRENT_SOURCE_DIR}")
    target_link_libraries(eldengroundrecovery-tests PRIVATE Bullet::Bullet Threads::Threads)
    add_test(NAME eldengroundrecovery COMMAND eldengroundrecovery-tests)
endif()

# Every program and its resources in one folder of the build, which the install copies from.
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY "${PROJECT_BINARY_DIR}")
set(CMAKE_LIBRARY_OUTPUT_DIRECTORY "${PROJECT_BINARY_DIR}")

add_subdirectory(extern)
add_subdirectory(files)

add_subdirectory(components)

# The harness's folder: its places, suites and scripts, the shader sets and the driver's caches. In the
# build tree, because no install carries the harness. The harness and the tests are built with each
# folder (`OPENMW_RTX_HARNESS_DIR` and its siblings), since the harness only ever runs from the tree
# that built it, and the driver reads them from `omw-folders.json` (`Build.folder`): this is the one
# place that names them.
set(RTX_HARNESS_DIR "${PROJECT_BINARY_DIR}/rtxtool")

# Two shader sets, because the driver keys its cache on the bytes: the renderers read modules without
# source, which an edited comment leaves unchanged (`RtxTool::DriverCache`), and a profiler reads the
# same modules with it (`--shader-source`). The first is the one the game compiles in
# (`Rtx::shippedVulkanShaders`), the probes the tests run beside it.
set(RTX_SPIRV_DIR "${RTX_HARNESS_DIR}/shaders")
set(RTX_SPIRV_SOURCE_DIR "${RTX_HARNESS_DIR}/shaders-source")

# The same two sets compiled with the census (`lib/census.glsl`), which every harness run but a
# measured one reads: the game's modules carry no census code at all, so they are not here.
set(RTX_SPIRV_CENSUS_DIR "${RTX_HARNESS_DIR}/shaders-census")
set(RTX_SPIRV_CENSUS_SOURCE_DIR "${RTX_HARNESS_DIR}/shaders-census-source")

# What the suites write, their times and the crash matrix's runs (`cmake/Tests.cmake`).
set(RTX_TEST_OUTPUT_DIR "${PROJECT_BINARY_DIR}/test-output")
add_subdirectory(components/rtxvulkan)
add_subdirectory(apps/rtxbuild)

add_subdirectory(apps/openmw)
add_subdirectory(apps/rtxtool)
add_subdirectory(apps/bsatool)
add_subdirectory(apps/esmtool)
add_subdirectory(apps/launcher)
add_subdirectory(apps/mwiniimporter)
add_subdirectory(apps/essimporter)
add_subdirectory(apps/opencs)
add_subdirectory(apps/wizard)
add_subdirectory(apps/niftest)
add_subdirectory(apps/navmeshtool)
add_subdirectory(apps/bulletobjecttool)
if(BUILD_TESTING)
    add_subdirectory(apps/components_tests)
    add_subdirectory(apps/openmw_tests)
    add_subdirectory(apps/opencs_tests)
    add_subdirectory(apps/benchmarks)
    # After every folder that defines a test binary, as each test names one.
    include(cmake/Tests.cmake)
endif()

include(cmake/Install.cmake)

# The folders the driver reads (`Build.folder`), written out of the variables that name them: values a
# build states for a tool outside it, where a cache entry would also be one more route between the
# tree's own folders.
file(
    CONFIGURE
    OUTPUT "${PROJECT_BINARY_DIR}/omw-folders.json"
    CONTENT
        [[{
    "RTX_SPIRV_DIR": "@RTX_SPIRV_DIR@",
    "RTX_SPIRV_SOURCE_DIR": "@RTX_SPIRV_SOURCE_DIR@",
    "RTX_TEST_OUTPUT_DIR": "@RTX_TEST_OUTPUT_DIR@"
}
]]
    @ONLY
)

openmw_link_tree("${PROJECT_SOURCE_DIR}")
