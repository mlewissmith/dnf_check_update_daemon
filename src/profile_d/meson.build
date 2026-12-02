## -*- meson -*-
if _verbose
  message(meson.current_build_dir())
endif

fs = import('fs')

bash_profile = configx.get('sysconfdir')/'profile.d'/PACKAGE+'.sh'

if _verbose
  summary(
    { 'bash_profile' : bash_profile },
    section: 'with-profile_d',
  )
endif

configure_file(
  input         : 'profile_d.bash.in',
  output        : fs.name(bash_profile),
  configuration : configx,
  install       : true,
  install_dir   : fs.parent(bash_profile),
)

