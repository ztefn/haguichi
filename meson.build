project('Haguichi', ['c', 'vala'],
          version: '1.5.6',
    meson_version: '>= 1.3.0',
  default_options: ['prefix=/usr', 'warning_level=2', 'werror=false'],
)

app_name     = meson.project_name()
app_id       = 'com.github.ztefn.' + app_name.to_lower()
app_version  = get_option('for-elementary') ? '1.155.0' : meson.project_version()
binary_name  = app_name.to_lower()
gettext_pkg  = app_name.to_lower()
schema_base  = '/' + app_id.replace('.', '/')
vala_version = meson.get_compiler('vala').version()

if get_option('profile') == 'development'
  git = find_program('git', required: false)
  rev = git.found() ? run_command(git, 'rev-parse', '--short', 'HEAD', check: false).stdout().strip() : ''
  app_version += '-' + (rev != '' ? rev : 'devel')
endif

add_project_arguments(
  '-DG_LOG_DOMAIN="' + app_name + '"',
  '-DGETTEXT_PACKAGE="' + gettext_pkg + '"',
  '-w',
  language: 'c'
)

if vala_version.version_compare('>= 0.56.19')
  add_project_arguments(
    ['-D', 'VALA_0_56_19'],
    language: 'vala'
  )
endif

fs = import('fs')

conf = configuration_data()
conf.set('APP_ID',          app_id)
conf.set('APP_NAME',        app_name)
conf.set('VERSION',         app_version)
conf.set('BINARY_NAME',     binary_name)
conf.set('GETTEXT_PACKAGE', gettext_pkg)
conf.set('LOCALEDIR',       get_option('prefix') / get_option('localedir'))
conf.set('THEME',           get_option('for-elementary') ? 'elementary' : 'adwaita')
conf.set('SCHEMA_BASE',     schema_base)
conf.set('DEFAULT_WIDTH',   get_option('for-elementary') ? 540 : 582)
conf.set('DEFAULT_HEIGHT',  get_option('for-elementary') ? 396 : 466)
conf.set('VALA_VERSION',    vala_version)
conf.set('RELEASES',        fs.read('data/releases/@0@.xml'.format(get_option('for-elementary') ? 'elementary' : 'regular')))

i18n  = import('i18n')
gnome = import('gnome')

subdir('data')
subdir('po')
subdir('src')

gnome.post_install(
     glib_compile_schemas: true,
    gtk_update_icon_cache: true,
  update_desktop_database: true,
)
