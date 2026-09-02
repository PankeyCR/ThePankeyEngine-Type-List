cmake_minimum_required(VERSION 3.15)

project(PankeyEngine_Type_List)

if(NOT TARGET ThePankeyEngine_Type_List)

    add_library(ThePankeyEngine_Type_List INTERFACE)

    target_include_directories(
        ThePankeyEngine_Type_List
          INTERFACE
            ${CMAKE_CURRENT_SOURCE_DIR}
    )

endif()