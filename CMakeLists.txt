cmake_minimum_required(VERSION 3.5)

project(dumpobj LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

file(GLOB dumpobj_SRC
     "dumpobj/dumpobj.cpp"
)

add_executable(dumpobj ${dumpobj_SRC})

project(link11 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

execute_process(COMMAND git rev-list HEAD --count
                OUTPUT_VARIABLE GIT_REV
                ERROR_QUIET
                OUTPUT_STRIP_TRAILING_WHITESPACE
                WORKING_DIRECTORY ${CMAKE_SOURCE_DIR}
)

execute_process(COMMAND git log --pretty=format:%h -n 1
                OUTPUT_VARIABLE GIT_COMMIT
                ERROR_QUIET
                OUTPUT_STRIP_TRAILING_WHITESPACE
                WORKING_DIRECTORY ${CMAKE_SOURCE_DIR}
)
# a source archive has no git history: LINK11_REV and LINK11_COMMIT (environment) name the revision, so that a build from an archive, in a container
# or from a clone shows the same version in its maps (make-world.sh passes them)
if(DEFINED ENV{LINK11_REV} AND NOT "$ENV{LINK11_REV}" STREQUAL "")
    set(GIT_REV "$ENV{LINK11_REV}")
endif()
if(DEFINED ENV{LINK11_COMMIT} AND NOT "$ENV{LINK11_COMMIT}" STREQUAL "")
    set(GIT_COMMIT "$ENV{LINK11_COMMIT}")
endif()

set(VERSION "#define APP_REVISION_STRING \"${GIT_COMMIT}\"\n"
            "#define APP_VERSION ${GIT_REV}\n"
            "#define APP_VERSION_STRING \"V0.${GIT_REV}\"\n"
)


# generate version.h
include_directories(${CMAKE_BINARY_DIR})
file(WRITE ${CMAKE_BINARY_DIR}/version.h ${VERSION})

file(GLOB link11_SRC
     "src/main.cpp"
     "src/olb.cpp"
     "src/objformat.cpp"
     "src/passstate.cpp"
     "src/pass1.cpp"
     "src/pass15.cpp"
     "src/olbsearch.cpp"
     "src/stbimport.cpp"
     "src/passmap.cpp"
     "src/alloc.cpp"
     "src/rld.cpp"
     "src/pass2.cpp"
     "src/pass2done.cpp"
     "src/tables.cpp"
     "src/tkbmap.cpp"
     "src/tsk.cpp"
     "src/stb.cpp"
     "src/filespec.cpp"
     "src/tkbcmd.cpp"
     "src/util.cpp"
     "src/tkberror.cpp"
     "src/odl.cpp"
    "src/ovl.cpp"
    "src/ovltab.cpp"
     "src/main.h"
)

add_executable(link11 ${link11_SRC} ${CMAKE_BINARY_DIR}/version.h)

# Legacy regression helper tools (see README, "Testing Strategy")
add_executable(testrunner testrunner/testrunner.cpp testrunner/testlist.cpp)
add_executable(testanalyzer testanalyzer/testanalyzer.cpp)

# GTest unit tests, run with ctest. Disable with -DPCLINK11_TESTS=OFF
option(PCLINK11_TESTS "Build GTest unit tests" ON)
if(PCLINK11_TESTS)
    enable_testing()
    add_subdirectory(unittests)
endif()
