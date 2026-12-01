## -*- meson -*-
message(meson.current_build_dir())

fs = import('fs')

bash_profile = configx.get('sysconfdir')/'profile.d'/PACKAGE+'.sh'

configure_file(
  input         : 'profile_d.bash.in',
  output        : fs.name(bash_profile),
  configuration : configx,
  install       : true,
  install_dir   : fs.parent(bash_profile),
)

summary(
  { 'bash_profile' : bash_profile },
  section: 'with-profile_d',
)
