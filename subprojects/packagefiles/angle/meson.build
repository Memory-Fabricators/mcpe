project(
  'angle',
  ['c', 'cpp', 'objcpp'],
  version: '2.1.7df9c051',
  default_options: [
    'c_std=c11',
    'cpp_std=c++20',
    'default_library=static',
    'warning_level=0',
    'werror=false',
  ],
  meson_version: '>=1.12.0',
)

# Source lists are copied from ANGLE's BUILD.gn / *.gni at commit 7df9c051b45e1881a6415d13f18b402447c96ecb.
# This subproject deliberately builds only the Vulkan renderer and the
# libANGLE/libGLESv2/libEGL API surfaces; no GN, CMake or Bazel is involved.

spirv_headers_dep = dependency(
  'spirv-headers',
  fallback: ['spirv-headers', 'spirv_headers_dep'],
  required: true,
)
spirv_tools_dep = dependency(
  'spirv-tools',
  fallback: ['spirv-tools', 'spirv_tools_dep'],
  required: true,
)
vulkan_headers_dep = dependency(
  'vulkan-headers',
  fallback: ['vulkan-headers', 'vulkan_headers_dep'],
  required: true,
)
vma_dep = dependency('vma', fallback: ['vma', 'vma_dep'], required: true)
compression_dep = dependency(
  'compression_utils_portable',
  fallback: ['zlib-ng', 'compression_utils_portable_dep'],
  required: true,
)
threads_dep = dependency('threads')

c_compiler = meson.get_compiler('c')
dl_dep = c_compiler.find_library(
  'dl', required: host_machine.system() == 'linux')

angle_public_inc = include_directories('include')
angle_internal_inc = include_directories(
  'include',
  'src',
  '.',
  'src/common/base',
  'src/common/third_party/xxhash/src',
  'src/third_party/volk/src',
)
angle_static_libs = []

angle_args = [
  '-DANGLE_OUTSIDE_WEBKIT',
  '-DANGLE_PLATFORM_EXPORT=',
  '-DANGLE_ENABLE_SHARE_CONTEXT_LOCK=1',
  '-DANGLE_ENABLE_CONTEXT_MUTEX=1',
  '-DANGLE_ENABLE_VULKAN',
  '-DANGLE_CAPTURE_ENABLED=0',
  '-DANGLE_USE_CUSTOM_LIBVULKAN',
  '-DANGLE_SHARED_LIBVULKAN=1',
  '-DEGL_NO_X11',
  '-DLIBANGLE_IMPLEMENTATION',
  '-DANGLE_STATIC=1',
  '-DANGLE_EXPORT=',
  '-DANGLE_UTIL_EXPORT=',
  '-DEGLAPI=',
  '-DGL_APICALL=',
  '-DGL_API=',
]
if host_machine.system() == 'linux' or host_machine.system() == 'emscripten'
  angle_args += [
    '-DANGLE_IS_LINUX',
    '-DANGLE_USE_VULKAN_DISPLAY',
    '-DANGLE_VULKAN_DISPLAY_MODE_' + get_option('vulkan_display_mode').to_upper(),
  ]
endif
add_project_arguments(angle_args, language: ['c', 'cpp', 'objcpp'])

subdir('src/third_party/volk')
subdir('src/common/spirv')
subdir('src/common/vulkan')
subdir('src/libANGLE/renderer/vulkan')
subdir('src')
