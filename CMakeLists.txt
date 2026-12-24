cmake_minimum_required(VERSION 3.16)

project(untitled1 VERSION 0.1 LANGUAGES CXX)

set(CMAKE_AUTOMOC ON)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(Qt6 6.2 COMPONENTS Quick REQUIRED)

qt_add_executable(appuntitled1
    main.cpp
)

qt_add_qml_module(appuntitled1
    URI untitled1
    VERSION 1.0
    QML_FILES main.qml
    concepts/RectangleExample.qml
    concepts/TextExample.qml
    concepts/ScriptingExample.qml
    concepts/RectangleExample2.qml
    concepts/MouseAreaExample.qml
    components/ButtonMinimalApiExample.qml
    components/InlinedComponentExample.qml
    components/Button.qml
    components/ReusableComponentExample.qml
    transformation/TransformationExample.qml
    transformation/ClickableImage.qml
    positioners/BlueSquare.qml
    positioners/RedSquare.qml
    positioners/GreenSquare.qml
    positioners/DarkSquare.qml
    positioners/ColumnExample.qml
    positioners/RowExample.qml
    positioners/BrightSquare.qml
    positioners/GridExample.qml
    positioners/FlowExample.qml
    positioners/RepeaterExample.qml
    layout/Square.qml
    layout/BlueSquare.qml
    layout/GreenSquare.qml
    layout/DarkSquare.qml
    layout/AnchorsExample.qml
    layout/RedSquare.qml
    layout/AnchorsExample2.qml
    RESOURCES
    concepts/assets/triangle_red.png
    concepts/assets/triangle_blue.png
    transformation/assets/triangle_red@2x.png
    transformation/assets/triangle_red.png
    transformation/assets/circle_blue@2x.png
    transformation/assets/circle_blue.png
    transformation/assets/box_green@3x.png
    transformation/assets/box_green@2x.png
    transformation/assets/box_green.png
    transformation/assets/background@2x.png
    transformation/assets/background.png
    positioners/assets/beach_s01.jpg
    positioners/assets/beach_s02.jpg
    positioners/assets/beach_s03.jpg
    positioners/assets/beach_s04.jpg
)

# Qt for iOS sets MACOSX_BUNDLE_GUI_IDENTIFIER automatically since Qt 6.1.
# If you are developing for iOS or macOS you should consider setting an
# explicit, fixed bundle identifier manually though.
set_target_properties(appuntitled1 PROPERTIES
    #    MACOSX_BUNDLE_GUI_IDENTIFIER com.example.appuntitled1
    MACOSX_BUNDLE_BUNDLE_VERSION ${PROJECT_VERSION}
    MACOSX_BUNDLE_SHORT_VERSION_STRING ${PROJECT_VERSION_MAJOR}.${PROJECT_VERSION_MINOR}
    MACOSX_BUNDLE TRUE
    WIN32_EXECUTABLE TRUE
)

target_link_libraries(appuntitled1
    PRIVATE Qt6::Quick)

include(GNUInstallDirs)
install(TARGETS appuntitled1
    BUNDLE DESTINATION .
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR})
