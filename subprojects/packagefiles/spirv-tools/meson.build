project('spirv-tools', 'cpp', version: 'b1d2dc272aee6e6c9454d202fe88cbcbbeaab72c',
        default_options: ['cpp_std=c++17'])

python3 = import('python').find_installation('python3')

# ANGLE's build asks for this subproject rather than a system SPIRV-Tools.
spirv_headers_dep = dependency('spirv-headers',
  fallback: ['spirv-headers', 'spirv_headers_dep'], required: true)
grammar_dir = spirv_headers_dep.get_variable('grammar_dir')
xml_registry = spirv_headers_dep.get_variable('xml_registry')
spirv_headers_sp = subproject('spirv-headers')
grammar_files = spirv_headers_sp.get_variable('spirv_headers_grammar_files')
xml_file = spirv_headers_sp.get_variable('spirv_headers_xml_file')

# include_directories('.') covers the source root and, automatically, the
# corresponding build directory where the generated headers land.
spvtools_inc = include_directories('include', '.')

# Mirrors BUILD.gn: spvtools_core_tables. The prefix before each comma is the
# operand enum prefix for that extended instruction set.
core_grammar = join_paths(grammar_dir, 'spirv.core.grammar.json')
extinst_specs = [
  ['', 'extinst.debuginfo.grammar.json'],
  ['', 'extinst.glsl.std.450.grammar.json'],
  ['', 'extinst.nonsemantic.clspvreflection.grammar.json'],
  ['SHDEBUG100_', 'extinst.nonsemantic.shader.debuginfo.100.grammar.json'],
  ['', 'extinst.nonsemantic.vkspreflection.grammar.json'],
  ['CLDEBUG100_', 'extinst.opencl.debuginfo.100.grammar.json'],
  ['', 'extinst.opencl.std.100.grammar.json'],
  ['', 'extinst.spv-amd-gcn-shader.grammar.json'],
  ['', 'extinst.spv-amd-shader-ballot.grammar.json'],
  ['', 'extinst.spv-amd-shader-explicit-vertex-parameter.grammar.json'],
  ['', 'extinst.spv-amd-shader-trinary-minmax.grammar.json'],
  ['', 'extinst.nonsemantic.graph.debuginfo.grammar.json'],
  ['', 'extinst.arm.experimental-ml-operations.grammar.json'],
  ['', 'extinst.nonsemantic.debugprintf.grammar.json'],
]

extinst_args = []
foreach spec : extinst_specs
  grammar = join_paths(grammar_dir, spec[1])
  extinst_args += '--extinst=' + spec[0] + ',' + grammar
endforeach

ggt_script = files('utils/ggt.py')
core_tables = custom_target('spvtools_core_tables',
  input: [
    ggt_script,
    files('utils/Table/__init__.py'),
    files('utils/Table/Context.py'),
    files('utils/Table/IndexRange.py'),
    files('utils/Table/Operand.py'),
    files('utils/Table/StringList.py'),
  ] + grammar_files,
  output: ['core_tables_header.inc', 'core_tables_body.inc'],
  command: [
    python3, ggt_script,
    '--spirv-core-grammar', core_grammar,
  ] + extinst_args + [
    '--core-tables-header-output', '@OUTPUT0@',
    '--core-tables-body-output', '@OUTPUT1@',
  ],
  build_by_default: true)

# Mirrors BUILD.gn: spvtools_generators_inc. The upstream script's flag is
# --generator-output (the GN action passes the stale name --generator).
generators_inc = custom_target('spvtools_generators_inc',
  input: [files('utils/generate_registry_tables.py'), xml_file],
  output: 'generators.inc',
  command: [
    python3, files('utils/generate_registry_tables.py'),
    '--xml', xml_registry,
    '--generator-output', '@OUTPUT@',
  ],
  build_by_default: true)

# Mirrors BUILD.gn: spvtools_language_header for each extended instruction set.
language_headers = []
foreach header : [
  ['DebugInfo', 'extinst.debuginfo.grammar.json'],
  ['OpenCLDebugInfo100', 'extinst.opencl.debuginfo.100.grammar.json'],
  ['NonSemanticShaderDebugInfo', 'extinst.nonsemantic.shader.debuginfo.100.grammar.json'],
  ['NonSemanticGraphDebugInfo', 'extinst.nonsemantic.graph.debuginfo.grammar.json'],
  ['ArmExperimentalMLOperations', 'extinst.arm.experimental-ml-operations.grammar.json'],
  ['NonSemanticDebugPrintf', 'extinst.nonsemantic.debugprintf.grammar.json'],
]
  grammar = join_paths(grammar_dir, header[1])
  language_headers += custom_target('spvtools_language_header_' + header[0],
    input: [files('utils/generate_language_headers.py'), grammar_files],
    output: header[0] + '.h',
    command: [
      python3, files('utils/generate_language_headers.py'),
      '--extinst-grammar', grammar,
      '--extinst-output-path', '@OUTPUT@',
    ],
    build_by_default: true)
endforeach

generated_sources = [core_tables, generators_inc] + language_headers

# BUILD.gn: static_library("spvtools").
spvtools_sources = files(
  'source/assembly_grammar.cpp',
  'source/assembly_grammar.h',
  'source/binary.cpp',
  'source/binary.h',
  'source/cfa.h',
  'source/common_debug_info.h',
  'source/diagnostic.cpp',
  'source/diagnostic.h',
  'source/disassemble.cpp',
  'source/disassemble.h',
  'source/enum_set.h',
  'source/ext_inst.cpp',
  'source/ext_inst.h',
  'source/extensions.cpp',
  'source/extensions.h',
  'source/instruction.h',
  'source/latest_version_glsl_std_450_header.h',
  'source/latest_version_opencl_std_header.h',
  'source/latest_version_spirv_header.h',
  'source/libspirv.cpp',
  'source/macro.h',
  'source/name_mapper.cpp',
  'source/name_mapper.h',
  'source/opcode.cpp',
  'source/opcode.h',
  'source/operand.cpp',
  'source/operand.h',
  'source/parsed_operand.cpp',
  'source/parsed_operand.h',
  'source/print.cpp',
  'source/print.h',
  'source/spirv_constant.h',
  'source/spirv_definition.h',
  'source/spirv_endian.cpp',
  'source/spirv_endian.h',
  'source/spirv_fuzzer_options.cpp',
  'source/spirv_fuzzer_options.h',
  'source/spirv_optimizer_options.cpp',
  'source/spirv_optimizer_options.h',
  'source/spirv_reducer_options.cpp',
  'source/spirv_reducer_options.h',
  'source/spirv_target_env.cpp',
  'source/spirv_target_env.h',
  'source/spirv_validator_options.cpp',
  'source/spirv_validator_options.h',
  'source/table.cpp',
  'source/table.h',
  'source/table2.cpp',
  'source/table2.h',
  'source/text.cpp',
  'source/text.h',
  'source/text_handler.cpp',
  'source/text_handler.h',
  'source/to_string.cpp',
  'source/to_string.h',
  'source/util/bit_vector.cpp',
  'source/util/bit_vector.h',
  'source/util/bitutils.h',
  'source/util/hash_combine.h',
  'source/util/hex_float.h',
  'source/util/ilist.h',
  'source/util/ilist_node.h',
  'source/util/index_range.h',
  'source/util/make_unique.h',
  'source/util/parse_number.cpp',
  'source/util/parse_number.h',
  'source/util/small_vector.h',
  'source/util/span.h',
  'source/util/status.h',
  'source/util/string_utils.cpp',
  'source/util/string_utils.h',
  'source/util/timer.cpp',
  'source/util/timer.h',
)

spvtools_lib = static_library('spvtools', spvtools_sources + generated_sources,
  include_directories: spvtools_inc,
  dependencies: spirv_headers_dep)

# BUILD.gn: static_library("spvtools_val"). No optimizer, linker, fuzz,
# reducer, tools or tests are needed by ANGLE.
spvtools_val_sources = files(
  'source/val/basic_block.cpp',
  'source/val/basic_block.h',
  'source/val/construct.cpp',
  'source/val/construct.h',
  'source/val/decoration.h',
  'source/val/function.cpp',
  'source/val/function.h',
  'source/val/instruction.cpp',
  'source/val/validate.cpp',
  'source/val/validate.h',
  'source/val/validate_adjacency.cpp',
  'source/val/validate_annotation.cpp',
  'source/val/validate_arithmetics.cpp',
  'source/val/validate_atomics.cpp',
  'source/val/validate_barriers.cpp',
  'source/val/validate_bitwise.cpp',
  'source/val/validate_builtins.cpp',
  'source/val/validate_capability.cpp',
  'source/val/validate_cfg.cpp',
  'source/val/validate_composites.cpp',
  'source/val/validate_constants.cpp',
  'source/val/validate_conversion.cpp',
  'source/val/validate_debug.cpp',
  'source/val/validate_decorations.cpp',
  'source/val/validate_derivatives.cpp',
  'source/val/validate_dot_product.cpp',
  'source/val/validate_execution_limitations.cpp',
  'source/val/validate_explicit_layout.cpp',
  'source/val/validate_extensions.cpp',
  'source/val/validate_function.cpp',
  'source/val/validate_graph.cpp',
  'source/val/validate_group.cpp',
  'source/val/validate_id.cpp',
  'source/val/validate_image.cpp',
  'source/val/validate_instruction.cpp',
  'source/val/validate_interfaces.cpp',
  'source/val/validate_layout.cpp',
  'source/val/validate_literals.cpp',
  'source/val/validate_logical_pointers.cpp',
  'source/val/validate_logicals.cpp',
  'source/val/validate_memory.cpp',
  'source/val/validate_memory_semantics.cpp',
  'source/val/validate_memory_semantics.h',
  'source/val/validate_mesh_shading.cpp',
  'source/val/validate_misc.cpp',
  'source/val/validate_mode_setting.cpp',
  'source/val/validate_non_uniform.cpp',
  'source/val/validate_pipe.cpp',
  'source/val/validate_primitives.cpp',
  'source/val/validate_ray_query.cpp',
  'source/val/validate_ray_tracing.cpp',
  'source/val/validate_ray_tracing_reorder.cpp',
  'source/val/validate_scopes.cpp',
  'source/val/validate_scopes.h',
  'source/val/validate_small_type_uses.cpp',
  'source/val/validate_tensor.cpp',
  'source/val/validate_tensor_layout.cpp',
  'source/val/validate_type.cpp',
  'source/val/validate_invalid_type.cpp',
  'source/val/validation_state.cpp',
  'source/val/validation_state.h',
)

spvtools_val_lib = static_library('spvtools_val',
  spvtools_val_sources + language_headers,
  include_directories: spvtools_inc,
  dependencies: spirv_headers_dep,
  link_with: spvtools_lib)

spvtools_dep = declare_dependency(
  link_with: spvtools_lib,
  include_directories: spvtools_inc,
  dependencies: spirv_headers_dep)

spvtools_val_dep = declare_dependency(
  link_with: spvtools_val_lib,
  include_directories: spvtools_inc,
  dependencies: [spirv_headers_dep, spvtools_dep])

# The public dependency carries both libraries (validator needs the core lib).
spirv_tools_dep = spvtools_val_dep

meson.override_dependency('spirv-tools', spirv_tools_dep)
meson.override_dependency('spirv_tools_dep', spirv_tools_dep)
