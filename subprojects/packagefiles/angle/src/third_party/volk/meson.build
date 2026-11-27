volk_args = []
if host_machine.system() == 'darwin'
  volk_args += ['-DVK_USE_PLATFORM_METAL_EXT']
endif

volk_lib = static_library(
  'volk',
  files('src/volk.c', 'src/volk.h'),
  include_directories: include_directories('src'),
  c_args: volk_args,
  dependencies: vulkan_headers_dep,
)
volk_dep = declare_dependency(
  link_with: volk_lib,
  include_directories: include_directories('src'),
  dependencies: vulkan_headers_dep,
)
