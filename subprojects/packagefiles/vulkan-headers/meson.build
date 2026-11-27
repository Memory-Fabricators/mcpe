project('vulkan-headers', version: 'd277a0a3cda9c682708c93279f0c72cd6b0ae3f3')

# Header-only: both vulkan/vulkan.h and vk_video/ are under include/.
vulkan_headers_inc = include_directories('include')
vulkan_headers_dep = declare_dependency(include_directories: vulkan_headers_inc)

meson.override_dependency('vulkan-headers', vulkan_headers_dep)
meson.override_dependency('vulkan_headers_dep', vulkan_headers_dep)
