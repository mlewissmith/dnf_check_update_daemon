## -*- meson -*-
message(meson.current_build_dir())

systemd_unitdir = dependency('systemd',
                             required:true,
                             disabler:true).get_variable('systemd_system_unit_dir')
systemd_presetdir = dependency('systemd',
                               required:true,
                               disabler:true).get_variable('systemd_system_preset_dir')

summary(
  {
    'systemd_unitdir' : systemd_unitdir,
    'systemd_presetdir' : systemd_presetdir,
  },
  section: 'with-systemd',
)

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
