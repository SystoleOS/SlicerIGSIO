project(vtkSlicerIGSIOCommon)

# --------------------------------------------------------------------------
# Sources
# --------------------------------------------------------------------------

find_package(IGSIO REQUIRED)
if (DEFINED Slicer_EXTENSION_SOURCE_DIRS) # Custom build
  find_package(vtkAddon REQUIRED)
endif()

set(SlicerIGSIOCommon_SRCS
  vtkSlicerIGSIOCommon.cxx
  vtkSlicerIGSIOCommon.h
  vtkSlicerIGSIOLogger.cxx
  vtkSlicerIGSIOLogger.h
  )

set(SlicerIGSIOCommon_INCLUDE_DIRS
  ${CMAKE_CURRENT_SOURCE_DIR}
  ${CMAKE_CURRENT_BINARY_DIR}
  ${Slicer_Libs_INCLUDE_DIRS}
  ${Slicer_Base_INCLUDE_DIRS}
  ${VTKIGSIOCOMMON_INCLUDE_DIRS}
  ${VTKSEQUENCEIO_INCLUDE_DIRS}
  ${vtkSlicerSequencesModuleMRML_INCLUDE_DIRS}
  ${vtkSlicerVolumesModuleLogic_INCLUDE_DIRS}
  CACHE INTERNAL "" FORCE)

# --------------------------------------------------------------------------
# Build the library
# --------------------------------------------------------------------------

set(SlicerIGSIOCommon_LIBS ${SlicerIGSIOCommon_LIBS}
  ${VTK_LIBRARIES}
  MRMLCore
  vtkIGSIOCommon
  vtkSequenceIO
  vtkSlicerSequencesModuleMRML
  vtkSlicerVolumesModuleLogic
  )

SlicerMacroBuildModuleVTKLibrary(
  NAME ${PROJECT_NAME}
  EXPORT_DIRECTIVE "VTK_SLICERIGSIOCOMMON_EXPORT"
  SRCS ${SlicerIGSIOCommon_SRCS}
  INCLUDE_DIRECTORIES ${SlicerIGSIOCommon_INCLUDE_DIRS}
  TARGET_LIBRARIES ${SlicerIGSIOCommon_LIBS}
  )

# --------------------------------------------------------------------------
# Python Wrapping
# --------------------------------------------------------------------------
if(VTK_WRAP_PYTHON AND BUILD_SHARED_LIBS)

  set(Slicer_Wrapped_LIBRARIES
    )

  if(${VTK_VERSION} VERSION_LESS "8.90")
    foreach(library ${lib_name})
      if(TARGET ${library}PythonD)
        list(APPEND Slicer_Wrapped_LIBRARIES ${library}PythonD)
      endif()
    endforeach()
  endif()

  SlicerMacroPythonWrapModuleVTKLibrary(
    NAME ${PROJECT_NAME}
    SRCS ${SlicerIGSIOCommon_SRCS}
    WRAPPED_TARGET_LIBRARIES ${Slicer_Wrapped_LIBRARIES}
    RELATIVE_PYTHON_DIR "."
    )

  # Set python module logic output
  set_target_properties(${PROJECT_NAME}Python ${PROJECT_NAME}Python PROPERTIES
    RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/${Slicer_QTLOADABLEMODULES_BIN_DIR}"
    LIBRARY_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/${Slicer_QTLOADABLEMODULES_LIB_DIR}"
    ARCHIVE_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/${Slicer_QTLOADABLEMODULES_LIB_DIR}"
    )
  if(${VTK_VERSION} VERSION_LESS "8.90")
    set_target_properties(${PROJECT_NAME}PythonD PROPERTIES
      RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/${Slicer_QTLOADABLEMODULES_BIN_DIR}"
      LIBRARY_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/${Slicer_QTLOADABLEMODULES_LIB_DIR}"
      ARCHIVE_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/${Slicer_QTLOADABLEMODULES_LIB_DIR}"
      )
  endif()

  # Export target
  set_property(GLOBAL APPEND PROPERTY Slicer_TARGETS ${PROJECT_NAME}Python)
  if(${VTK_VERSION} VERSION_LESS "8.90")
    set_property(GLOBAL APPEND PROPERTY Slicer_TARGETS ${PROJECT_NAME}PythonD)
  endif()
endif()