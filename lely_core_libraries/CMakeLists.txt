cmake_minimum_required(VERSION 3.8)
project(lely_core_libraries)
find_package(ament_cmake REQUIRED)
find_package(ament_cmake_python REQUIRED)
set(python_version "python${Python3_VERSION_MAJOR}.${Python3_VERSION_MINOR}")

include(ExternalProject)
ExternalProject_Add(upstr_lely_core_libraries    # Name for custom target
  #--Download step--------------
  SOURCE_DIR ${CMAKE_CURRENT_BINARY_DIR}/upstream
  INSTALL_DIR "${CMAKE_INSTALL_PREFIX}"  # Installation prefix
  BINARY_DIR ${CMAKE_CURRENT_BINARY_DIR}/build
  # idesign0/id_lely_core @v2.3.5-macos is this exact release, 9e3267d2, plus the changes it needs to
  # build on macOS: configure.ac never matched *darwin*, so lely treated the platform as lacking
  # POSIX time, threads and sys/types and redefined struct timespec and CLOCK_* over the SDK's own;
  # -Wl,--as-needed is GNU ld only; <uchar.h> does not exist on macOS; and three pieces of its own
  # code assumed libstdc++ or a pre-C23 compiler. On Linux the content is identical to the tag.
  GIT_REPOSITORY https://github.com/idesign0/id_lely_core.git
  GIT_TAG v2.3.5-macos
  TIMEOUT 60
  # Pinned commit, so never re-run the update step
  # (it has no stamp and would otherwise trigger patch/configure/build on every invocation)
  UPDATE_DISCONNECTED TRUE
  #PATCH step apply patch to fix dcf-tools install and C23/GCC14 compat
  PATCH_COMMAND git reset --hard
  COMMAND git apply --whitespace=fix --reject ${CMAKE_CURRENT_SOURCE_DIR}/patches/0001-Fix-dcf-tools.patch
  # Awaiting upstream fix https://gitlab.com/lely_industries/lely-core/-/merge_requests/149
  COMMAND git apply --whitespace=fix --reject ${CMAKE_CURRENT_SOURCE_DIR}/patches/0002-Allow-base16-values-for-SupportedObjects.patch
  COMMAND git apply --whitespace=fix --reject ${CMAKE_CURRENT_SOURCE_DIR}/patches/0002-Fix-C23-compat.patch
  #CONFIGURE step execute autoreconf and configure
  CONFIGURE_COMMAND autoreconf -i <SOURCE_DIR>
  COMMAND <SOURCE_DIR>/configure --prefix=<INSTALL_DIR> --disable-cython --disable-doc --disable-tests --disable-static --disable-diag
  #BUILD STEP execute make
  BUILD_COMMAND $(MAKE) -C ${CMAKE_CURRENT_BINARY_DIR}/build
  #INSTALL STEP only re-runs when the build step did, avoiding needless relinks
  INSTALL_COMMAND $(MAKE) -C ${CMAKE_CURRENT_BINARY_DIR}/build install
)

set(lely_core_cmake_DIR "${CMAKE_CURRENT_SOURCE_DIR}/cmake")
include("cmake/lely_core_libraries-extras.cmake" NO_POLICY_SCOPE)


install(
  DIRECTORY cmake
  DESTINATION share/${PROJECT_NAME}
)

ament_python_install_package(cogen SCRIPTS_DESTINATION lib/cogen)

# install entry-point script(s) in bin as well
install(
    DIRECTORY ${CMAKE_CURRENT_BINARY_DIR}/ament_cmake_python/cogen/scripts/
    DESTINATION ${CMAKE_INSTALL_PREFIX}/bin/
    USE_SOURCE_PERMISSIONS)

ament_export_include_directories(include)
ament_export_libraries(lely-can lely-co lely-coapp lely-ev lely-io2 lely-libc lely-tap lely-util)
ament_package(
  CONFIG_EXTRAS
  "cmake/lely_core_libraries-extras.cmake"
)
