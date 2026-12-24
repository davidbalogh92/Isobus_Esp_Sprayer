# PC-s (Linux/Windows/macOS) fordítás: unit tesztek, ISOBUS-szimulátor, object pool ellenőrzés.
# Az ESP32 firmware-t NEM ez fordítja, hanem a PlatformIO (platformio.ini).
#
#   cmake -S host -B build-host -DCMAKE_BUILD_TYPE=Release
#   cmake --build build-host -j
#   ctest --test-dir build-host --output-on-failure
cmake_minimum_required(VERSION 3.16)
project(sprayer_host CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
if(MSVC)
  add_compile_options(/utf-8 /MP3)
  # egyetlen .exe, amely frissen telepített Windowson is elindul
  set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>")
endif()
set(ROOT ${CMAKE_CURRENT_SOURCE_DIR}/..)

option(SPRAYER_WITH_ISOBUS "AgIsoStack++ alapú ISOBUS réteg és szimulátor fordítása" ON)
set(AGISOSTACK_DIR "" CACHE PATH "Helyi AgIsoStack-plus-plus forrás (üres = letöltés)")

file(GLOB CORE_SRC ${ROOT}/src/core/*.cpp)
add_library(sprayer_core STATIC ${CORE_SRC})
target_include_directories(sprayer_core PUBLIC ${ROOT}/include)
if(MSVC)
  target_compile_options(sprayer_core PRIVATE /W4)
else()
  target_compile_options(sprayer_core PRIVATE -Wall -Wextra -Wpedantic -Werror=return-type)
endif()

enable_testing()
add_executable(test_core ${ROOT}/tests/host/test_core.cpp)
target_link_libraries(test_core sprayer_core)
add_test(NAME core COMMAND test_core)

# Hidraulikamodul (Waveshare) vezérlőmagja és tesztjei
file(GLOB HYDRO_SRC ${ROOT}/hidraulika/src/core/*.cpp)
add_library(hydro_core STATIC ${HYDRO_SRC})
target_include_directories(hydro_core PUBLIC ${ROOT}/hidraulika/include)
if(MSVC)
  target_compile_options(hydro_core PRIVATE /W4)
else()
  target_compile_options(hydro_core PRIVATE -Wall -Wextra -Wpedantic -Werror=return-type)
endif()
add_executable(test_hydro ${ROOT}/hidraulika/tests/test_hydro.cpp)
target_link_libraries(test_hydro hydro_core)
add_test(NAME hydro COMMAND test_hydro)

if(SPRAYER_WITH_ISOBUS)
  include(FetchContent)
  if(AGISOSTACK_DIR)
    FetchContent_Declare(isobus SOURCE_DIR ${AGISOSTACK_DIR})
  else()
    # ugyanaz a rögzített verzió, mint a platformio.ini-ben
    FetchContent_Declare(isobus
      GIT_REPOSITORY https://github.com/Open-Agriculture/AgIsoStack-plus-plus.git
      GIT_TAG 3e37ba629b53b565fa80c63feaed027a9156d3b9)
  endif()
  set(CAN_DRIVER "VirtualCAN" CACHE STRING "" FORCE)
  set(BUILD_TESTING OFF CACHE BOOL "" FORCE)
  set(BUILD_EXAMPLES OFF CACHE BOOL "" FORCE)
  FetchContent_MakeAvailable(isobus)

  # AgIsoStack LockFreeQueue::push több író szálra (ugyanaz, mint a firmware-ben: tools/patch_agisostack.py).
  # A küldendő CAN keretek sorába több szál ír (CAN frissítő szál, VT kliens szál, send_can_message hívók);
  # az eredeti push zár nélküli, egyidejű íráskor keretet veszít. Idempotens; ha a minta nincs meg (más
  # AgIsoStack commit), a konfigurálás leáll. Teszt: tests/host/test_lockfree_queue.cpp.
  set(_lfq ${isobus_SOURCE_DIR}/utility/include/isobus/utility/thread_synchronization.hpp)
  file(READ ${_lfq} _lfq_text)
  set(_mark "Isobus_Esp_Sprayer javítás")
  set(_old1 "\tbool push(const T &item)\n\t{\n\t\tconst auto currentWriteIndex = writeIndex.load(std::memory_order_relaxed);")
  set(_new1 "\tbool push(const T &item)\n\t{\n\t\t// ${_mark} (tools/patch_agisostack.py): több író szál - a push zár alatt\n\t\tconst std::lock_guard<std::mutex> pushLock(pushMutex);\n\t\tconst auto currentWriteIndex = writeIndex.load(std::memory_order_relaxed);")
  set(_old2 "\tconst std::size_t capacity; ///< The capacity of the circular buffer.\n")
  set(_new2 "\tconst std::size_t capacity; ///< The capacity of the circular buffer.\n\tstd::mutex pushMutex; ///< ${_mark}: a push több író szálról is biztonságos\n")
  set(_lfq_changed OFF)
  foreach(_i 1 2)
    string(FIND "${_lfq_text}" "${_new${_i}}" _has_new)
    if(_has_new EQUAL -1)
      string(FIND "${_lfq_text}" "${_old${_i}}" _has_old)
      if(_has_old EQUAL -1)
        message(FATAL_ERROR "agisostack javítás ${_i}: a minta nincs meg (${_lfq}) - változott az AgIsoStack commit?")
      endif()
      string(REPLACE "${_old${_i}}" "${_new${_i}}" _lfq_text "${_lfq_text}")
      set(_lfq_changed ON)
    endif()
  endforeach()
  if(_lfq_changed)
    file(WRITE ${_lfq} "${_lfq_text}")
    message(STATUS "agisostack javítás: LockFreeQueue::push zár alatt -> ${_lfq}")
  endif()

  file(GLOB APP_SRC ${ROOT}/src/app/*.cpp)
  add_library(sprayer_app STATIC ${APP_SRC})
  target_include_directories(sprayer_app PUBLIC ${ROOT}/include ${ROOT}/src/app ${ROOT}/generated ${ROOT}/protocol)
  target_link_libraries(sprayer_app PUBLIC sprayer_core hydro_core isobus::Isobus isobus::HardwareIntegration isobus::Utility)

  # Hidraulikamodul ISOBUS-oldala + kapcsolat-szimuláció (permetezővezérlő ↔ modul virtuális CAN-en)
  file(GLOB HYDRO_APP_SRC ${ROOT}/hidraulika/src/app/*.cpp)
  add_library(hydro_app STATIC ${HYDRO_APP_SRC})
  target_include_directories(hydro_app PUBLIC ${ROOT}/hidraulika/src/app)
  target_link_libraries(hydro_app PUBLIC hydro_core isobus::Isobus isobus::HardwareIntegration isobus::Utility)
  add_executable(hydro_link_sim ${ROOT}/hidraulika/tests/hydro_link_sim.cpp)
  target_link_libraries(hydro_link_sim hydro_app sprayer_app)
  add_test(NAME hydro_link_sim COMMAND hydro_link_sim)

  # LockFreeQueue több író szálról (az AgIsoStack javítás ellenőrzése; javítás nélkül elbukik)
  add_executable(test_lockfree_queue ${ROOT}/tests/host/test_lockfree_queue.cpp)
  target_link_libraries(test_lockfree_queue isobus::Utility)
  add_test(NAME lockfree_queue COMMAND test_lockfree_queue)

  # AUX-N hozzárendelések + Touch Joystick címkék (protocol/aux_label_protocol.h)
  add_executable(test_aux ${ROOT}/tests/host/test_aux.cpp)
  target_link_libraries(test_aux sprayer_app isobus::Isobus isobus::HardwareIntegration)
  add_test(NAME aux_labels COMMAND test_aux)

  # A pool saját méretezésének unit tesztjei
  add_executable(test_scaler ${ROOT}/tests/host/test_scaler.cpp)
  target_link_libraries(test_scaler sprayer_app isobus::Isobus isobus::HardwareIntegration)
  target_compile_definitions(test_scaler PRIVATE SPRAYER_POOL_FILE="${ROOT}/generated/object_pool.iop")
  add_test(NAME pool_scaler COMMAND test_scaler)

  # Object pool ellenőrzése az AgIsoStack++ saját VT-szerver parserével
  add_executable(iop_check ${ROOT}/tests/host/iop_check.cpp)
  target_link_libraries(iop_check isobus::Isobus isobus::HardwareIntegration isobus::Utility)
  add_test(NAME object_pool COMMAND iop_check ${ROOT}/generated/object_pool.iop)

  # Teljes ISOBUS-szimuláció virtuális CAN-en: saját ECU + TC szerver + VT szerver-teszt
  add_executable(isobus_sim ${ROOT}/tests/host/isobus_sim.cpp)
  target_link_libraries(isobus_sim sprayer_app)
  add_test(NAME isobus_sim_480 COMMAND isobus_sim ${ROOT}/generated/object_pool.iop 480 80 80)
  # Müller BASIC (400×400, 120×80 softkey)
  add_test(NAME isobus_sim_basic_400 COMMAND isobus_sim ${ROOT}/generated/object_pool.iop 400 120 80)
  # négyzetes / kisebb softkey-k (pl. Dammann HD12 / Touch1200 jellegű terminál)
  add_test(NAME isobus_sim_hd12_square COMMAND isobus_sim ${ROOT}/generated/object_pool.iop 576 80 80)
  add_test(NAME isobus_sim_wide_keys COMMAND isobus_sim ${ROOT}/generated/object_pool.iop 600 100 64)
endif()

# Webes felület demószerver (opcionális, a cpp-httplib fejlécet letölti)
option(SPRAYER_WEB_DEMO "Webes demószerver fordítása" OFF)
set(HTTPLIB_DIR "" CACHE PATH "Helyi cpp-httplib könyvtár (üres = letöltés)")
if(SPRAYER_WITH_ISOBUS AND SPRAYER_WEB_DEMO)
  if(HTTPLIB_DIR)
    set(httplib_SOURCE_DIR ${HTTPLIB_DIR})
  else()
    FetchContent_Declare(httplib GIT_REPOSITORY https://github.com/yhirose/cpp-httplib.git GIT_TAG v0.18.3)
    FetchContent_Populate(httplib)
  endif()
  add_executable(web_demo ${ROOT}/tests/host/web_demo.cpp)
  target_include_directories(web_demo PRIVATE ${httplib_SOURCE_DIR})
  target_compile_definitions(web_demo PRIVATE WEB_DIR="${ROOT}/web" POOL_FILE="${ROOT}/generated/object_pool.iop")
  target_link_libraries(web_demo sprayer_app isobus::Isobus isobus::HardwareIntegration)
endif()

# Virtuális munkagép valódi terminálhoz, TCP-n (Proemion CANlink protokoll), hardver nélkül – tests/host/virtual_implement.cpp
option(SPRAYER_VIRTUAL_IMPLEMENT "Virtuális munkagép fordítása" OFF)
if(SPRAYER_WITH_ISOBUS AND SPRAYER_VIRTUAL_IMPLEMENT)
  # A rögzített AgIsoStack++ még nem tartalmazza a CANlink meghajtót: csak ezt a két fájlt vesszük egy későbbi
  # verzióból, így a stack ugyanaz marad, mint a firmware-ben. Verzióváltáskor ez a letöltés elhagyható.
  set(_canlink_url https://raw.githubusercontent.com/Open-Agriculture/AgIsoStack-plus-plus/7518c62923f8c50c0eab045ce35b8e454d04ac15/hardware_integration)
  set(_canlink_dir ${CMAKE_CURRENT_BINARY_DIR}/canlink)
  file(DOWNLOAD ${_canlink_url}/include/isobus/hardware_integration/proemion_canlink_interface.hpp
       ${_canlink_dir}/isobus/hardware_integration/proemion_canlink_interface.hpp
       EXPECTED_HASH SHA256=6680cbbbad4426f29835227ce1fcf8c657dc9bc339ced8421c7ae9ffe828b830)
  file(DOWNLOAD ${_canlink_url}/src/proemion_canlink_interface.cpp ${_canlink_dir}/proemion_canlink_interface.cpp
       EXPECTED_HASH SHA256=6aeb469d5cf24231eb73465a8aa98845c2a3b618262e214ce362c2cff81f6348)

  set(_pool_cpp ${CMAKE_CURRENT_BINARY_DIR}/virtual_pool.cpp)
  add_custom_command(OUTPUT ${_pool_cpp}
    COMMAND ${CMAKE_COMMAND} -DIN=${ROOT}/generated/object_pool.iop -DOUT=${_pool_cpp} -DNAME=POOL
            -P ${CMAKE_CURRENT_SOURCE_DIR}/pool_to_cpp.cmake
    DEPENDS ${ROOT}/generated/object_pool.iop pool_to_cpp.cmake)

  find_package(Threads REQUIRED)
  add_executable(virtual_sprayer ${ROOT}/tests/host/virtual_implement.cpp ${_canlink_dir}/proemion_canlink_interface.cpp
                                ${_pool_cpp})
  target_include_directories(virtual_sprayer PRIVATE ${_canlink_dir})
  target_link_libraries(virtual_sprayer sprayer_app Threads::Threads)
  if(WIN32)
    target_link_libraries(virtual_sprayer ws2_32)
  endif()

  find_package(Python3 COMPONENTS Interpreter REQUIRED)
  add_test(NAME virtual_implement COMMAND ${Python3_EXECUTABLE} ${ROOT}/tests/host/virtual_implement_test.py $<TARGET_FILE:virtual_sprayer>)
  set_tests_properties(virtual_implement PROPERTIES TIMEOUT 60)
endif()
