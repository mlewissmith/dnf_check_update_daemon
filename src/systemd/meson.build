## -*- meson -*-
if _verbose
  message(meson.current_build_dir())
endif

systemd_unitdir = dependency('systemd',
                             required:true,
                             disabler:true).get_variable('systemd_system_unit_dir')
systemd_presetdir = dependency('systemd',
                               required:true,
                               disabler:true).get_variable('systemd_system_preset_dir')

if _verbose
  summary(
    {
      'systemd_unitdir' : systemd_unitdir,
      'systemd_presetdir' : systemd_presetdir,
    },
    section: 'with-systemd',
  )
endif

configure_file(
  input         : 'systemd.service.in',
  output        : PACKAGE + '.service',
  configuration : configx,
  install       : true,
  install_dir   : systemd_unitdir,
)

configure_file(
  input         : 'systemd.preset.in',
  output        : '95-' + PACKAGE + '.preset',
  configuration : configx,
  install       : true,
  install_dir   : systemd_presetdir,
)
