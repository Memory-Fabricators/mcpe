vulkan_common_lib = static_library(
  'angle_vulkan_common',
  files(
    'libvulkan_loader.cpp',
    'libvulkan_loader.h',
    'vk_headers.h',
    'vulkan_icd.cpp',
    'vulkan_icd.h',
  ),
  include_directories: angle_internal_inc,
  cpp_args: [
    '-DANGLE_VK_MOCK_ICD_JSON="/share/vulkan/icd.d/VkICD_mock_icd.json"',
    '-DANGLE_VK_LAYERS_DIR="/share/vulkan/explicit_layer.d"',
  ],
  dependencies: [vulkan_headers_dep, volk_dep, threads_dep, dl_dep],
)
angle_static_libs += vulkan_common_lib
