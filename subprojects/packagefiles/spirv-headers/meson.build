project('spirv-headers', version: 'f6f78c717057ac7f5f3ea021f3f962aaf9d4da7e')

# Header-only. SPIRV-Tools also consumes the pinned grammars and XML registry
# from this source tree, so expose their locations through the dependency.
spirv_headers_inc = include_directories('include')
spirv_headers_grammar_dir = join_paths(meson.current_source_dir(), 'include', 'spirv', 'unified1')
spirv_headers_xml = join_paths(meson.current_source_dir(), 'include', 'spirv', 'spir-v.xml')
spirv_headers_grammar_files = files(
  'include/spirv/unified1/extinst.arm.experimental-ml-operations.grammar.json',
  'include/spirv/unified1/extinst.arm.motion-engine.100.grammar.json',
  'include/spirv/unified1/extinst.debuginfo.grammar.json',
  'include/spirv/unified1/extinst.glsl.std.450.grammar.json',
  'include/spirv/unified1/extinst.nonsemantic.clspvreflection.grammar.json',
  'include/spirv/unified1/extinst.nonsemantic.debugbreak.grammar.json',
  'include/spirv/unified1/extinst.nonsemantic.debugprintf.grammar.json',
  'include/spirv/unified1/extinst.nonsemantic.graph.debuginfo.grammar.json',
  'include/spirv/unified1/extinst.nonsemantic.shader.debuginfo.100.grammar.json',
  'include/spirv/unified1/extinst.nonsemantic.shader.debuginfo.grammar.json',
  'include/spirv/unified1/extinst.nonsemantic.vkspreflection.grammar.json',
  'include/spirv/unified1/extinst.opencl.debuginfo.100.grammar.json',
  'include/spirv/unified1/extinst.opencl.std.100.grammar.json',
  'include/spirv/unified1/extinst.spv-amd-gcn-shader.grammar.json',
  'include/spirv/unified1/extinst.spv-amd-shader-ballot.grammar.json',
  'include/spirv/unified1/extinst.spv-amd-shader-explicit-vertex-parameter.grammar.json',
  'include/spirv/unified1/extinst.spv-amd-shader-trinary-minmax.grammar.json',
  'include/spirv/unified1/extinst.tosa.001000.1.grammar.json',
  'include/spirv/unified1/spirv.core.grammar.json',
)
spirv_headers_xml_file = files('include/spirv/spir-v.xml')

spirv_headers_dep = declare_dependency(
  include_directories: spirv_headers_inc,
  variables: {
    'grammar_dir': spirv_headers_grammar_dir,
    'xml_registry': spirv_headers_xml,
  },
)

meson.override_dependency('spirv-headers', spirv_headers_dep)
meson.override_dependency('spirv_headers_dep', spirv_headers_dep)
