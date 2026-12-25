project('singularity-help', 'c',
  version: '0.1.0',
  meson_version: '>= 0.59.0'
)

i18n = import('i18n')
add_project_arguments('-DGETTEXT_PACKAGE="singularity-help"', language: 'c')
subdir('po')

foundation_binary = get_option('foundation_binary')

if get_option('legacy_vala')
  add_languages('vala', native: false)

  gtk_dep  = dependency('sit-1')
  gee_dep  = dependency('gee-0.8')
  xml_dep  = dependency('libxml-2.0')
  pango_dep = dependency('pango')
  gio_unix_dep = dependency('gio-unix-2.0')

  libsingularity_dep = dependency('singularity-1.0',
    fallback: ['libsingularity', 'libsingularity_dep']
  )

  if not meson.is_subproject() and libsingularity_dep.type_name() == 'internal'
    libsingularity_vapi_dir = join_paths(meson.project_build_root(), 'subprojects', 'libsingularity')
    add_project_arguments(['--vapidir=' + libsingularity_vapi_dir], language: 'vala')
  endif

  core = files('legacy/src/document.vala', 'legacy/src/mallard.vala', 'legacy/src/library.vala')

  executable('singularity-help',
    core + files('legacy/src/window.vala', 'legacy/src/search.vala', 'legacy/src/agent_intents.vala', 'legacy/src/app.vala'),
    dependencies: [gtk_dep, gee_dep, xml_dep, gio_unix_dep, libsingularity_dep],
    install: true
  )

  help_test = executable('help-test',
    core + files('legacy/tests/help_test.vala'),
    dependencies: [gee_dep, xml_dep, pango_dep, gio_unix_dep],
  )
  test('help', help_test, env: ['HELP_FIXTURES=' + meson.current_source_dir() / 'help' / 'tests' / 'fixtures', 'HELP_GUIDE=' + meson.current_source_dir() / 'guide'])
elif foundation_binary == ''
  foundationc = find_program('foundationc')
  run_command('foundation', 'package', 'prepare', meson.current_source_dir() / 'singularity-help', check: true)
  custom_target('singularity-help',
    output: 'singularity-help',
    command: [foundationc, 'build', meson.current_source_dir() / 'singularity-help', '-o', '@OUTPUT@'],
    build_always_stale: true,
    build_by_default: true,
    install: true,
    install_dir: get_option('bindir')
  )
else
  install_data(foundation_binary,
    rename: 'singularity-help',
    install_mode: 'rwxr-xr-x',
    install_dir: get_option('bindir')
  )
endif

install_subdir('guide/C',
  install_dir: get_option('datadir') / 'singularity' / 'help'
)

install_data('data/dev.sinty.help.search-provider.ini',
  install_dir: get_option('datadir') / 'singularity' / 'search-providers',
  rename: 'dev.sinty.help.ini'
)

service_conf = configuration_data()
service_conf.set('bindir', get_option('prefix') / get_option('bindir'))
configure_file(
  input: 'data/dev.sinty.help.service.in',
  output: 'dev.sinty.help.service',
  configuration: service_conf,
  install_dir: get_option('datadir') / 'dbus-1' / 'services'
)

install_data('data/dev.sinty.help.desktop',
  install_dir: get_option('datadir') / 'applications'
)

install_data('data/icons/dev.sinty.help.svg',
  install_dir: get_option('datadir') / 'icons' / 'hicolor' / 'scalable' / 'apps'
)

iride = find_program('iride', required: get_option('iride'))
if iride.found()
  custom_target('iride-icon',
    input: 'data/icons/iride/iride.json',
    output: 'dev.sinty.help.iride',
    depend_files: files(
      'data/icons/iride/layers/000.svg',
      'data/icons/iride/layers/001.svg',
      'data/icons/iride/layers/002.svg',
      'data/icons/iride/layers/003.svg',
      'data/icons/iride/layers/004.svg',
      'data/icons/iride/layers/005.svg',
      'data/icons/iride/layers/006.svg',
      'data/icons/iride/layers/007.svg',
      'data/icons/iride/layers/acqua-davanti.svg',
      'data/icons/iride/layers/acqua-dietro.svg',
    ),
    command: [iride, 'build', meson.current_source_dir() / 'data' / 'icons' / 'iride', '@OUTPUT@'],
    install: true,
    install_dir: get_option('datadir') / 'icons' / 'hicolor' / 'scalable' / 'apps'
  )
endif
