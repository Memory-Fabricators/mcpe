project('zlib-ng', 'c', 'cpp', version: '2.2.4',
        default_options: ['c_std=c11'])

# zlib-ng's CMake option is ZLIB_COMPAT (zlib-compatible API and headers).
# Keep Chromium's google/compression_utils_portable.* wrapper on top of it.
conf = configuration_data()
conf.set('ZLIB_SYMBOL_PREFIX', '')
zlib_h = configure_file(input: 'zlib.h.in', output: 'zlib.h', configuration: conf)
mangling_h = configure_file(
  input: 'zlib_name_mangling.h.empty',
  output: 'zlib_name_mangling.h',
  copy: true)
gzread_c = configure_file(
  input: 'gzread.c.in', output: 'gzread.c', configuration: conf)

zlib_ng_args = [
  '-DZLIB_COMPAT=1',
  '-DWITH_GZFILEOP=1',
]

zlib_ng_inc = include_directories('.')
zlib_ng_sources = files(
  'arch/generic/adler32_c.c',
  'arch/generic/adler32_fold_c.c',
  'arch/generic/chunkset_c.c',
  'arch/generic/compare256_c.c',
  'arch/generic/crc32_braid_c.c',
  'arch/generic/crc32_fold_c.c',
  'arch/generic/slide_hash_c.c',
  'adler32.c',
  'compress.c',
  'crc32.c',
  'crc32_braid_comb.c',
  'deflate.c',
  'deflate_fast.c',
  'deflate_huff.c',
  'deflate_medium.c',
  'deflate_quick.c',
  'deflate_rle.c',
  'deflate_slow.c',
  'deflate_stored.c',
  'functable.c',
  'infback.c',
  'inflate.c',
  'inftrees.c',
  'insert_string.c',
  'insert_string_roll.c',
  'trees.c',
  'uncompr.c',
  'zutil.c',
  'cpu_features.c',
  'gzlib.c',
  'gzwrite.c',
)

zlib_lib = static_library(
  'zlib-ng',
  zlib_ng_sources + [gzread_c],
  include_directories: zlib_ng_inc,
  c_args: zlib_ng_args,
)

zlib_dep = declare_dependency(
  link_with: zlib_lib,
  include_directories: zlib_ng_inc,
  compile_args: zlib_ng_args,
)

compression_utils_portable_lib = static_library(
  'compression_utils_portable',
  files('google/compression_utils_portable.cc'),
  include_directories: [zlib_ng_inc, include_directories('google')],
  dependencies: zlib_dep,
)

compression_utils_portable_dep = declare_dependency(
  link_with: compression_utils_portable_lib,
  include_directories: [zlib_ng_inc, include_directories('google')],
  dependencies: zlib_dep,
)

meson.override_dependency('zlib', zlib_dep)
meson.override_dependency('zlib_dep', zlib_dep)
meson.override_dependency('zlib-ng', zlib_dep)
meson.override_dependency('zlib_ng_dep', zlib_dep)
meson.override_dependency('compression_utils_portable', compression_utils_portable_dep)
meson.override_dependency('compression_utils_portable_dep', compression_utils_portable_dep)
