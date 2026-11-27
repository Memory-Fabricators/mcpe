project('vma', 'cpp', version: '7e55b011e16182fc349149abbd3aaf3b1db46421',
        default_options: ['cpp_std=c++17'])

vulkan_headers_dep = dependency('vulkan-headers',
  fallback: ['vulkan-headers', 'vulkan_headers_dep'], required: true)

# vma.cpp is ANGLE's thin TU that defines VMA_IMPLEMENTATION before including
# the header; the header itself stays header-only for consumers.
vma_inc = include_directories('include')
vma_lib = static_library('vma', 'vma.cpp',
  include_directories: [vma_inc, include_directories('.')],
  dependencies: vulkan_headers_dep,
  cpp_args: [
    '-DVMA_DYNAMIC_VULKAN_FUNCTIONS=0',
    '-DVMA_STATIC_VULKAN_FUNCTIONS=0',
    '-DVMA_USE_STL_CONTAINERS=1',
  ],
)

vma_dep = declare_dependency(
  link_with: vma_lib,
  include_directories: vma_inc,
  dependencies: vulkan_headers_dep,
)

meson.override_dependency('vma', vma_dep)
meson.override_dependency('vma_dep', vma_dep)
