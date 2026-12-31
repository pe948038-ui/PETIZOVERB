cmake_minimum_required(VERSION 4.2)
project(PetizoVerb VERSION 1.0.0 LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
# Runtime estático: el plugin no necesita el redistribuible de Visual C++
set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>")

set(JUCE_PATH "C:/JUCE" CACHE PATH "Carpeta de JUCE 9.0.6 (descarga local)")
if(NOT EXISTS "${JUCE_PATH}/CMakeLists.txt")
    message(FATAL_ERROR "No se encontró JUCE en '${JUCE_PATH}'. Usa -DJUCE_PATH=...")
endif()
add_subdirectory("${JUCE_PATH}" "${CMAKE_BINARY_DIR}/JUCE")

juce_add_plugin(PetizoVerb
    COMPANY_NAME "PetizoOrejudo"
    PRODUCT_NAME "PETIZOVERB"
    PLUGIN_MANUFACTURER_CODE Ptzo
    PLUGIN_CODE Pzvb
    FORMATS VST3 Standalone
    VST3_CATEGORIES Fx Reverb
    IS_SYNTH FALSE
    NEEDS_MIDI_INPUT FALSE
    NEEDS_MIDI_OUTPUT FALSE
    EDITOR_WANTS_KEYBOARD_FOCUS TRUE
    COPY_PLUGIN_AFTER_BUILD FALSE)

target_sources(PetizoVerb PRIVATE
    Source/PluginProcessor.cpp
    Source/PluginEditor.cpp
    Source/DSP/ReverbEngine.cpp
    Source/Presets/PresetManager.cpp
    Source/UI/LookAndFeel.cpp
    Source/UI/Components.cpp)

target_compile_definitions(PetizoVerb PUBLIC
    JUCE_WEB_BROWSER=0
    JUCE_USE_CURL=0
    JUCE_VST3_CAN_REPLACE_VST2=0)

if(MSVC)
    target_compile_options(PetizoVerb PUBLIC /utf-8)
endif()

target_link_libraries(PetizoVerb
    PRIVATE
        juce::juce_audio_utils
        juce::juce_dsp
    PUBLIC
        juce::juce_recommended_config_flags
        juce::juce_recommended_warning_flags
        juce::juce_recommended_lto_flags)

# Prueba del motor DSP (no depende de JUCE)
add_executable(PetizoDspTest Tests/dsp_test.cpp Source/DSP/ReverbEngine.cpp)
