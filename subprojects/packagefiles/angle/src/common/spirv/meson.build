spirv_helpers_lib = static_library(
  'angle_spirv_helpers',
  files(
    'spirv_types.h',
    'angle_spirv_utils.cpp',
    'spirv_instruction_builder_autogen.cpp',
    'spirv_instruction_builder_autogen.h',
    'spirv_instruction_parser_autogen.cpp',
    'spirv_instruction_parser_autogen.h',
  ),
  include_directories: angle_internal_inc,
  dependencies: [spirv_headers_dep, spirv_tools_dep],
)
angle_static_libs += spirv_helpers_lib
