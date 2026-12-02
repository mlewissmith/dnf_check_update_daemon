## -*- meson -*-
if _verbose
  message(meson.current_build_dir())
endif

configure_file(
  input         : 'daemon.sh.in',
  output        : 'daemon.sh',
  configuration : configx,
  install       : true,
  install_dir   : configx.get('pkglibexecdir'),
  install_mode  : 'rwxr--r--',
)

if get_option('with-profile_d')
  subdir('profile_d')
endif

if get_option('with-systemd')
  subdir('systemd')
endif

if get_option('with-user')
  subdir('user')
endif
