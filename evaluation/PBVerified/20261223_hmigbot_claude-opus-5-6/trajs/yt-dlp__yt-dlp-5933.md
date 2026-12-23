# yt-dlp__yt-dlp-5933

Local evaluation result: resolved.

Submitted patch SHA-256: `6bb75364059ca94aac9c105eab161bf40697779e912eae163c0c8d4ec912881b`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -3; git status --short; grep -rn "config_dirs\|get_config_dirs\|get_user_config\|get_system_config\|_load_from_config_dirs" --include=*.py . ; sed -n 1,140p yt_dlp/options.py; ls test | head -80
~~~

**Result 1**

~~~
exit code 0, 0.3s
f07951495 [utils] `windows_enable_vt_mode`: Better error handling
e9df3d42c [build] Add minimal `pyproject.toml`
d80ca5dea [utils] `mimetype2ext`: weba is not standard
./yt_dlp/utils.py:5389:def get_user_config_dirs(package_name):
./yt_dlp/utils.py:5413:def get_system_config_dirs(package_name):
./yt_dlp/options.py:32:    get_system_config_dirs,
./yt_dlp/options.py:33:    get_user_config_dirs,
./yt_dlp/options.py:47:    def _load_from_config_dirs(config_dirs):
./yt_dlp/options.py:48:        for config_dir in config_dirs:
./yt_dlp/options.py:76:        user_conf, user_conf_file = _load_from_config_dirs(get_user_config_dirs(package_name))
./yt_dlp/options.py:82:        system_conf, system_conf_file = _load_from_config_dirs(get_system_config_dirs(package_name))
./yt_dlp/plugins.py:20:    get_system_config_dirs,
./yt_dlp/plugins.py:21:    get_user_config_dirs,
./yt_dlp/plugins.py:68:            *get_user_config_dirs('yt-dlp'), *get_system_config_dirs('yt-dlp'),
import collections
import contextlib
import optparse
import os.path
import re
import shlex
import shutil
import string
import sys

from .compat import compat_expanduser
from .cookies import SUPPORTED_BROWSERS, SUPPORTED_KEYRINGS
from .downloader.external import list_external_downloaders
from .postprocessor import (
    FFmpegExtractAudioPP,
    FFmpegMergerPP,
    FFmpegSubtitlesConvertorPP,
    FFmpegThumbnailsConvertorPP,
    FFmpegVideoRemuxerPP,
    SponsorBlockPP,
)
from .postprocessor.modify_chapters import DEFAULT_SPONSORBLOCK_CHAPTER_TITLE
from .update import detect_variant, is_non_updateable
from .utils import (
    OUTTMPL_TYPES,
    POSTPROCESS_WHEN,
    Config,
    deprecation_warning,
    expand_path,
    format_field,
    get_executable_path,
    get_system_config_dirs,
    get_user_config_dirs,
    join_nonempty,
    orderedSet_from_options,
    remove_end,
    write_string,
)
from .version import __version__


def parseOpts(overrideArguments=None, ignore_config_files='if_override'):
    root = Config(create_parser())
    if ignore_config_files == 'if_override':
        ignore_config_files = overrideArguments is not None

    def _load_from_config_dirs(config_dirs):
        for config_dir in config_dirs:
            conf_file_path = os.path.join(config_dir, 'config')
            conf = Config.read_file(conf_file_path, default=None)
            if conf is None:
                conf_file_path += '.txt'
                conf = Config.read_file(conf_file_path, default=None)
            if conf is not None:
                return conf, conf_file_path
        return None, None

    def _read_user_conf(package_name, default=None):
        # .config/package_name.conf
        xdg_config_home = os.getenv('XDG_CONFIG_HOME') or compat_expanduser('~/.config')
        user_conf_file = os.path.join(xdg_config_home, '%s.conf' % package_name)
        user_conf = Config.read_file(user_conf_file, default=None)
        if user_conf is not None:
            return user_conf, user_conf_file

        # home (~/package_name.conf or ~/package_name.conf.txt)
        user_conf_file = os.path.join(compat_expanduser('~'), '%s.conf' % package_name)
        user_conf = Config.read_file(user_conf_file, default=None)
        if user_conf is None:
            user_conf_file += '.txt'
            user_conf = Config.read_file(user_conf_file, default=None)
        if user_conf is not None:
            return user_conf, user_conf_file

        # Package config directories (e.g. ~/.config/package_name/package_name.txt)
        user_conf, user_conf_file = _load_from_config_dirs(get_user_config_dirs(package_name))
        if user_conf is not None:
            return user_conf, user_conf_file
        return default if default is not None else [], None

    def _read_system_conf(package_name, default=None):
        system_conf, system_conf_file = _load_from_config_dirs(get_system_config_dirs(package_name))
        if system_conf is not None:
            return system_conf, system_conf_file
        return default if default is not None else [], None

    def add_config(label, path=None, func=None):
        """ Adds config and returns whether to continue """
        if root.parse_known_args()[0].ignoreconfig:
            return False
        elif func:
            assert path is None
            args, current_path = func('yt-dlp')
        else:
            current_path = os.path.join(path, 'yt-dlp.conf')
            args = Config.read_file(current_path, default=None)
        if args is not None:
            root.append_config(args, current_path, label=label)
            return True
        return True

    def load_configs():
        yield not ignore_config_files
        yield add_config('Portable', get_executable_path())
        yield add_config('Home', expand_path(root.parse_known_args()[0].paths.get('home', '')).strip())
        yield add_config('User', func=_read_user_conf)
        yield add_config('System', func=_read_system_conf)

    opts = optparse.Values({'verbose': True, 'print_help': False})
    try:
        try:
            if overrideArguments is not None:
                root.append_config(overrideArguments, label='Override')
            else:
                root.append_config(sys.argv[1:], label='Command-line')
            loaded_all_configs = all(load_configs())
        except ValueError as err:
            raise root.parser.error(err)

        if loaded_all_configs:
            # If ignoreconfig is found inside the system configuration file,
            # the user configuration is removed
            if root.parse_known_args()[0].ignoreconfig:
                user_conf = next((i for i, conf in enumerate(root.configs) if conf.label == 'User'), None)
                if user_conf is not None:
                    root.configs.pop(user_conf)

        try:
            root.configs[0].load_configs()  # Resolve any aliases using --config-location
        except ValueError as err:
            raise root.parser.error(err)

        opts, args = root.parse_args()
    except optparse.OptParseError:
        with contextlib.suppress(optparse.OptParseError):
            opts, _ = root.parse_known_args(strict=False)
        raise
    except (SystemExit, KeyboardInterrupt):
        opts.verbose = False
        raise
__init__.py
helper.py
parameters.json
test_InfoExtractor.py
test_YoutubeDL.py
test_YoutubeDLCookieJar.py
test_aes.py
test_age_restriction.py
test_all_urls.py
test_cache.py
test_compat.py
test_cookies.py
test_download.py
test_downloader_http.py
test_execution.py
test_http.py
test_iqiyi_sdk_interpreter.py
test_jsinterp.py
test_netrc.py
test_overwrites.py
test_plugins.py
test_post_hooks.py
test_postprocessors.py
test_socks.py
test_subtitles.py
test_update.py.disabled
test_utils.py
test_verbose_output.py
test_write_annotations.py.disabled
test_youtube_lists.py
test_youtube_misc.py
test_youtube_signature.py
testcert.pem
testdata
versions.json

~~~

#### 2. bash

~~~
grep -n "yt-dlp.conf\|/etc/\|XDG_CONFIG\|yt-dlp/config\|yt-dlp-plugins" -r README.md yt_dlp devscripts test Changelog.md; git log --oneline -8 -- yt_dlp/options.py; git log --oneline -5 -- yt_dlp/plugins.py; cat yt_dlp/plugins.py; grep -n "def get_user_config_dirs" -B30 -A40 yt_dlp/utils.py
~~~

**Result 2**

~~~
exit code 0, 0.4s
README.md:1116:    * If using a binary, `yt-dlp.conf` in the same directory as the binary
README.md:1117:    * If running from source-code, `yt-dlp.conf` in the parent directory of `yt_dlp`
README.md:1119:    * `yt-dlp.conf` in the home path given by `-P`
README.md:1122:    * `${XDG_CONFIG_HOME}/yt-dlp/config` (recommended on Linux/macOS)
README.md:1123:    * `${XDG_CONFIG_HOME}/yt-dlp/config.txt`
README.md:1124:    * `${XDG_CONFIG_HOME}/yt-dlp.conf`
README.md:1125:    * `${APPDATA}/yt-dlp/config` (recommended on Windows)
README.md:1126:    * `${APPDATA}/yt-dlp/config.txt`
README.md:1127:    * `~/yt-dlp.conf`
README.md:1128:    * `~/yt-dlp.conf.txt`
README.md:1129:    * `~/.yt-dlp/config`
README.md:1130:    * `~/.yt-dlp/config.txt`
README.md:1134:    * `/etc/yt-dlp.conf`
README.md:1135:    * `/etc/yt-dlp/config`
README.md:1136:    * `/etc/yt-dlp/config.txt`
README.md:1188:* If unset, `${XDG_CONFIG_HOME}` defaults to `~/.config` and `${XDG_CACHE_HOME}` to `~/.cache`
README.md:1836:      * `${XDG_CONFIG_HOME}/yt-dlp/plugins/<package name>/yt_dlp_plugins/` (recommended on Linux/macOS)
README.md:1837:      * `${XDG_CONFIG_HOME}/yt-dlp-plugins/<package name>/yt_dlp_plugins/`
README.md:1840:      * `~/yt-dlp-plugins/<package name>/yt_dlp_plugins/`
README.md:1842:      * `/etc/yt-dlp/plugins/<package name>/yt_dlp_plugins/`
README.md:1843:      * `/etc/yt-dlp-plugins/<package name>/yt_dlp_plugins/`
README.md:1844:2. **Executable location**: Plugin packages can similarly be installed in a `yt-dlp-plugins` directory under the executable location:
README.md:1845:    * Binary: where `<root-dir>/yt-dlp.exe`, `<root-dir>/yt-dlp-plugins/<package name>/yt_dlp_plugins/`
README.md:1846:    * Source: where `<root-dir>/yt_dlp/__main__.py`, `<root-dir>/yt-dlp-plugins/<package name>/yt_dlp_plugins/`
README.md:1856:* e.g. `${XDG_CONFIG_HOME}/yt-dlp/plugins/mypluginpkg.zip` where `mypluginpkg.zip` contains `yt_dlp_plugins/<type>/myplugin.py`
README.md:1868:If you are a plugin author, add [yt-dlp-plugins](https://github.com/topics/yt-dlp-plugins) as a topic to your repository for discoverability.
yt_dlp/utils.py:5393:    xdg_config_home = os.getenv('XDG_CONFIG_HOME') or compat_expanduser('~/.config')
yt_dlp/utils.py:5415:    # /etc/package_name
yt_dlp/utils.py:5790:                location = os.path.join(location, 'yt-dlp.conf')
yt_dlp/postprocessor/xattrpp.py:59:                       else 'You may have to enable them in your "/etc/fstab"')
yt_dlp/cookies.py:946:    return os.environ.get('XDG_CONFIG_HOME', os.path.expanduser('~/.config'))
yt_dlp/options.py:60:        xdg_config_home = os.getenv('XDG_CONFIG_HOME') or compat_expanduser('~/.config')
yt_dlp/options.py:95:            current_path = os.path.join(path, 'yt-dlp.conf')
yt_dlp/plugins.py:46:    It searches in sys.path and yt-dlp config folders for
yt_dlp/plugins.py:66:        # Load from yt-dlp config folders
yt_dlp/plugins.py:71:        # Load from yt-dlp-plugins folders
yt_dlp/plugins.py:76:            os.getenv('XDG_CONFIG_HOME') or compat_expanduser('~/.config'),
yt_dlp/plugins.py:77:            containing_folder='yt-dlp-plugins'))
devscripts/make_issue_template.py:37:        [debug] Portable config "yt-dlp.conf": ['-i']
test/test_YoutubeDL.py:1099:        self.assertRaises(urllib.error.URLError, ydl.urlopen, 'file:///etc/passwd')
Changelog.md:2840:    * Portable configuration file: `./yt-dlp.conf`
Changelog.md:2841:    * Allow the configuration files to be named `yt-dlp` instead of `youtube-dlc`. See [this](https://github.com/yt-dlp/yt-dlp#configuration) for details
08e29b9f1 [cleanup] Misc
8e174ba7d [docs] Improvements
8300774c4 Add `--enable-file-urls` (#5917)
8c53322cd [downloader/aria2c] Native progress for aria2c via RPC (#3724)
2a06bb4eb Add `--compat-options 2021,2022`
8e40b9d1e Improve plugin architecture (#5553)
fe74d5b59 Let `--parse/replace-in-metadata` run at any post-processing stage
119e40ef6 Add pre-processor stage `video`
8e40b9d1e Improve plugin architecture (#5553)
import contextlib
import importlib
import importlib.abc
import importlib.machinery
import importlib.util
import inspect
import itertools
import os
import pkgutil
import sys
import traceback
import zipimport
from pathlib import Path
from zipfile import ZipFile

from .compat import functools  # isort: split
from .compat import compat_expanduser
from .utils import (
    get_executable_path,
    get_system_config_dirs,
    get_user_config_dirs,
    write_string,
)

PACKAGE_NAME = 'yt_dlp_plugins'
COMPAT_PACKAGE_NAME = 'ytdlp_plugins'


class PluginLoader(importlib.abc.Loader):
    """Dummy loader for virtual namespace packages"""

    def exec_module(self, module):
        return None


@functools.cache
def dirs_in_zip(archive):
    with ZipFile(archive) as zip:
        return set(itertools.chain.from_iterable(
            Path(file).parents for file in zip.namelist()))


class PluginFinder(importlib.abc.MetaPathFinder):
    """
    This class provides one or multiple namespace packages.
    It searches in sys.path and yt-dlp config folders for
    the existing subdirectories from which the modules can be imported
    """

    def __init__(self, *packages):
        self._zip_content_cache = {}
        self.packages = set(itertools.chain.from_iterable(
            itertools.accumulate(name.split('.'), lambda a, b: '.'.join((a, b)))
            for name in packages))

    def search_locations(self, fullname):
        candidate_locations = []

        def _get_package_paths(*root_paths, containing_folder='plugins'):
            for config_dir in map(Path, root_paths):
                plugin_dir = config_dir / containing_folder
                if not plugin_dir.is_dir():
                    continue
                yield from plugin_dir.iterdir()

        # Load from yt-dlp config folders
        candidate_locations.extend(_get_package_paths(
            *get_user_config_dirs('yt-dlp'), *get_system_config_dirs('yt-dlp'),
            containing_folder='plugins'))

        # Load from yt-dlp-plugins folders
        candidate_locations.extend(_get_package_paths(
            get_executable_path(),
            compat_expanduser('~'),
            '/etc',
            os.getenv('XDG_CONFIG_HOME') or compat_expanduser('~/.config'),
            containing_folder='yt-dlp-plugins'))

        candidate_locations.extend(map(Path, sys.path))  # PYTHONPATH

        parts = Path(*fullname.split('.'))
        locations = set()
        for path in dict.fromkeys(candidate_locations):
            candidate = path / parts
            if candidate.is_dir():
                locations.add(str(candidate))
            elif path.name and any(path.with_suffix(suffix).is_file() for suffix in {'.zip', '.egg', '.whl'}):
                with contextlib.suppress(FileNotFoundError):
                    if parts in dirs_in_zip(path):
                        locations.add(str(candidate))
        return locations

    def find_spec(self, fullname, path=None, target=None):
        if fullname not in self.packages:
            return None

        search_locations = self.search_locations(fullname)
        if not search_locations:
            return None

        spec = importlib.machinery.ModuleSpec(fullname, PluginLoader(), is_package=True)
        spec.submodule_search_locations = search_locations
        return spec

    def invalidate_caches(self):
        dirs_in_zip.cache_clear()
        for package in self.packages:
            if package in sys.modules:
                del sys.modules[package]


def directories():
    spec = importlib.util.find_spec(PACKAGE_NAME)
    return spec.submodule_search_locations if spec else []


def iter_modules(subpackage):
    fullname = f'{PACKAGE_NAME}.{subpackage}'
    with contextlib.suppress(ModuleNotFoundError):
        pkg = importlib.import_module(fullname)
        yield from pkgutil.iter_modules(path=pkg.__path__, prefix=f'{fullname}.')


def load_module(module, module_name, suffix):
    return inspect.getmembers(module, lambda obj: (
        inspect.isclass(obj)
        and obj.__name__.endswith(suffix)
        and obj.__module__.startswith(module_name)
        and not obj.__name__.startswith('_')
        and obj.__name__ in getattr(module, '__all__', [obj.__name__])))


def load_plugins(name, suffix):
    classes = {}

    for finder, module_name, _ in iter_modules(name):
        if any(x.startswith('_') for x in module_name.split('.')):
            continue
        try:
            if sys.version_info < (3, 10) and isinstance(finder, zipimport.zipimporter):
                # zipimporter.load_module() is deprecated in 3.10 and removed in 3.12
                # The exec_module branch below is the replacement for >= 3.10
                # See: https://docs.python.org/3/library/zipimport.html#zipimport.zipimporter.exec_module
                module = finder.load_module(module_name)
            else:
                spec = finder.find_spec(module_name)
                module = importlib.util.module_from_spec(spec)
                sys.modules[module_name] = module
                spec.loader.exec_module(module)
        except Exception:
            write_string(f'Error while importing module {module_name!r}\n{traceback.format_exc(limit=-1)}')
            continue
        classes.update(load_module(module, module_name, suffix))

    # Compat: old plugin system using __init__.py
    # Note: plugins imported this way do not show up in directories()
    # nor are considered part of the yt_dlp_plugins namespace package
    with contextlib.suppress(FileNotFoundError):
        spec = importlib.util.spec_from_file_location(
            name, Path(get_executable_path(), COMPAT_PACKAGE_NAME, name, '__init__.py'))
        plugins = importlib.util.module_from_spec(spec)
        sys.modules[spec.name] = plugins
        spec.loader.exec_module(plugins)
        classes.update(load_module(plugins, spec.name, suffix))

    return classes


sys.meta_path.insert(0, PluginFinder(f'{PACKAGE_NAME}.extractor', f'{PACKAGE_NAME}.postprocessor'))

__all__ = ['directories', 'load_plugins', 'PACKAGE_NAME', 'COMPAT_PACKAGE_NAME']
5359-                st\.fm # https://podsights.com/docs/
5360-            )/e
5361-        )/''', '', url)
5362-
5363-
5364-_HEX_TABLE = '0123456789abcdef'
5365-
5366-
5367-def random_uuidv4():
5368-    return re.sub(r'[xy]', lambda x: _HEX_TABLE[random.randint(0, 15)], 'xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx')
5369-
5370-
5371-def make_dir(path, to_screen=None):
5372-    try:
5373-        dn = os.path.dirname(path)
5374-        if dn and not os.path.exists(dn):
5375-            os.makedirs(dn)
5376-        return True
5377-    except OSError as err:
5378-        if callable(to_screen) is not None:
5379-            to_screen('unable to create directory ' + error_to_compat_str(err))
5380-        return False
5381-
5382-
5383-def get_executable_path():
5384-    from .update import _get_variant_and_executable_path
5385-
5386-    return os.path.dirname(os.path.abspath(_get_variant_and_executable_path()[1]))
5387-
5388-
5389:def get_user_config_dirs(package_name):
5390-    locations = set()
5391-
5392-    # .config (e.g. ~/.config/package_name)
5393-    xdg_config_home = os.getenv('XDG_CONFIG_HOME') or compat_expanduser('~/.config')
5394-    config_dir = os.path.join(xdg_config_home, package_name)
5395-    if os.path.isdir(config_dir):
5396-        locations.add(config_dir)
5397-
5398-    # appdata (%APPDATA%/package_name)
5399-    appdata_dir = os.getenv('appdata')
5400-    if appdata_dir:
5401-        config_dir = os.path.join(appdata_dir, package_name)
5402-        if os.path.isdir(config_dir):
5403-            locations.add(config_dir)
5404-
5405-    # home (~/.package_name)
5406-    user_config_directory = os.path.join(compat_expanduser('~'), '.%s' % package_name)
5407-    if os.path.isdir(user_config_directory):
5408-        locations.add(user_config_directory)
5409-
5410-    return locations
5411-
5412-
5413-def get_system_config_dirs(package_name):
5414-    locations = set()
5415-    # /etc/package_name
5416-    system_config_directory = os.path.join('/etc', package_name)
5417-    if os.path.isdir(system_config_directory):
5418-        locations.add(system_config_directory)
5419-    return locations
5420-
5421-
5422-def traverse_obj(
5423-        obj, *paths, default=NO_DEFAULT, expected_type=None, get_all=True,
5424-        casesense=True, is_user_input=False, traverse_string=False):
5425-    """
5426-    Safely traverse nested `dict`s and `Sequence`s
5427-
5428-    >>> obj = [{}, {"key": "value"}]
5429-    >>> traverse_obj(obj, (1, "key"))

~~~

**Assistant**

~~~
The regression comes from the plugin refactor (`8e40b9d1e`). I'll check what it replaced and what the older releases did.
~~~

#### 3. bash

~~~
git show 8e40b9d1e -- yt_dlp/options.py yt_dlp/utils.py README.md; sed -n 1105,1140p README.md; sed -n 1180,1192p README.md; sed -n 1825,1860p README.md; sed -n 5715,5830p yt_dlp/utils.py
~~~

**Result 3**

~~~
exit code 0, 0.3s
commit 8e40b9d1ec132ae1bcac50b3ee520ece46ac9c55
Author: [author removed]
Date:   Sun Jan 1 04:29:22 2023 +0000

    Improve plugin architecture (#5553)

    to make plugins easier to develop and use:
    * Plugins are now loaded as namespace packages.
    * Plugins can be loaded in any distribution of yt-dlp (binary, pip, source, etc.).
    * Plugin packages can be installed and managed via pip, or dropped into any of the documented locations.
    * Users do not need to edit any code files to install plugins.
    * Backwards-compatible with previous plugin architecture.

    As a side-effect, yt-dlp will now search in a few more locations for config files.

    Closes https://github.com/yt-dlp/yt-dlp/issues/1389

    Authored by: flashdagger, coletdjnz, pukkandan, Grub4K
    Co-authored-by: Marcel <[email removed]>
    Co-authored-by: pukkandan <[email removed]>
    Co-authored-by: Simon Sawicki <[email removed]>

diff --git a/README.md b/README.md
index 500f92387..4294090dc 100644
--- a/README.md
+++ b/README.md
@@ -61,6 +61,8 @@
     * [Modifying metadata examples](#modifying-metadata-examples)
 * [EXTRACTOR ARGUMENTS](#extractor-arguments)
 * [PLUGINS](#plugins)
+    * [Installing Plugins](#installing-plugins)
+    * [Developing Plugins](#developing-plugins)
 * [EMBEDDING YT-DLP](#embedding-yt-dlp)
     * [Embedding examples](#embedding-examples)
 * [DEPRECATED OPTIONS](#deprecated-options)
@@ -1110,15 +1112,20 @@ # CONFIGURATION
     * If `-P` is not given, the current directory is searched
 1. **User Configuration**:
     * `${XDG_CONFIG_HOME}/yt-dlp/config` (recommended on Linux/macOS)
+    * `${XDG_CONFIG_HOME}/yt-dlp/config.txt`
     * `${XDG_CONFIG_HOME}/yt-dlp.conf`
     * `${APPDATA}/yt-dlp/config` (recommended on Windows)
     * `${APPDATA}/yt-dlp/config.txt`
     * `~/yt-dlp.conf`
     * `~/yt-dlp.conf.txt`
+    * `~/.yt-dlp/config`
+    * `~/.yt-dlp/config.txt`

     See also: [Notes about environment variables](#notes-about-environment-variables)
 1. **System Configuration**:
     * `/etc/yt-dlp.conf`
+    * `/etc/yt-dlp/config`
+    * `/etc/yt-dlp/config.txt`

 E.g. with the following configuration file yt-dlp will always extract the audio, not copy the mtime, use a proxy and save all videos under `YouTube` directory in your home directory:
 ```
@@ -1789,19 +1796,68 @@ #### twitter

 # PLUGINS

-Plugins are loaded from `<root-dir>/ytdlp_plugins/<type>/__init__.py`; where `<root-dir>` is the directory of the binary (`<root-dir>/yt-dlp`), or the root directory of the module if you are running directly from source-code (`<root dir>/yt_dlp/__main__.py`). Plugins are currently not supported for the `pip` version
+Note that **all** plugins are imported even if not invoked, and that **there are no checks** performed on plugin code. **Use plugins at your own risk and only if you trust the code!**

-Plugins can be of `<type>`s `extractor` or `postprocessor`. Extractor plugins do not need to be enabled from the CLI and are automatically invoked when the input URL is suitable for it. Postprocessor plugins can be invoked using `--use-postprocessor NAME`.
+Plugins can be of `<type>`s `extractor` or `postprocessor`.
+- Extractor plugins do not need to be enabled from the CLI and are automatically invoked when the input URL is suitable for it.
+- Extractor plugins take priority over builtin extractors.
+- Postprocessor plugins can be invoked using `--use-postprocessor NAME`.

-See [ytdlp_plugins](ytdlp_plugins) for example plugins.

-Note that **all** plugins are imported even if not invoked, and that **there are no checks** performed on plugin code. Use plugins at your own risk and only if you trust the code
+Plugins are loaded from the namespace packages `yt_dlp_plugins.extractor` and `yt_dlp_plugins.postprocessor`.

-If you are a plugin author, add [ytdlp-plugins](https://github.com/topics/ytdlp-plugins) as a topic to your repository for discoverability
+In other words, the file structure on the disk looks something like:
+
+        yt_dlp_plugins/
+            extractor/
+                myplugin.py
+            postprocessor/
+                myplugin.py
+
+yt-dlp looks for these `yt_dlp_plugins` namespace folders in many locations (see below) and loads in plugins from **all** of them.

 See the [wiki for some known plugins](https://github.com/yt-dlp/yt-dlp/wiki/Plugins)

+## Installing Plugins
+
+Plugins can be installed using various methods and locations.
+
+1. **Configuration directories**:
+   Plugin packages (containing a `yt_dlp_plugins` namespace folder) can be dropped into the following standard [configuration locations](#configuration):
+    * **User Plugins**
+      * `${XDG_CONFIG_HOME}/yt-dlp/plugins/<package name>/yt_dlp_plugins/` (recommended on Linux/macOS)
+      * `${XDG_CONFIG_HOME}/yt-dlp-plugins/<package name>/yt_dlp_plugins/`
+      * `${APPDATA}/yt-dlp/plugins/<package name>/yt_dlp_plugins/` (recommended on Windows)
+      * `~/.yt-dlp/plugins/<package name>/yt_dlp_plugins/`
+      * `~/yt-dlp-plugins/<package name>/yt_dlp_plugins/`
+    * **System Plugins**
+      * `/etc/yt-dlp/plugins/<package name>/yt_dlp_plugins/`
+      * `/etc/yt-dlp-plugins/<package name>/yt_dlp_plugins/`
+2. **Executable location**: Plugin packages can similarly be installed in a `yt-dlp-plugins` directory under the executable location:
+    * Binary: where `<root-dir>/yt-dlp.exe`, `<root-dir>/yt-dlp-plugins/<package name>/yt_dlp_plugins/`
+    * Source: where `<root-dir>/yt_dlp/__main__.py`, `<root-dir>/yt-dlp-plugins/<package name>/yt_dlp_plugins/`
+
+3. **pip and other locations in `PYTHONPATH`**
+    * Plugin packages can be installed and managed using `pip`. See [ytdlp-sample-plugins](https://github.com/yt-dlp/yt-dlp-sample-plugins) for an example.
+      * Note: plugin files between plugin packages installed with pip must have unique filenames
+    * Any path in `PYTHONPATH` is searched in for the `yt_dl
...[8425 characters omitted]...
onfig_dir = os.path.join(appdata_dir, package_name)
+        if os.path.isdir(config_dir):
+            locations.add(config_dir)
+
+    # home (~/.package_name)
+    user_config_directory = os.path.join(compat_expanduser('~'), '.%s' % package_name)
+    if os.path.isdir(user_config_directory):
+        locations.add(user_config_directory)
+
+    return locations
+
+
+def get_system_config_dirs(package_name):
+    locations = set()
+    # /etc/package_name
+    system_config_directory = os.path.join('/etc', package_name)
+    if os.path.isdir(system_config_directory):
+        locations.add(system_config_directory)
+    return locations


 def traverse_obj(
@@ -6367,3 +6381,10 @@ def calculate_preference(self, format):
 # Deprecated
 has_certifi = bool(certifi)
 has_websockets = bool(websockets)
+
+
+def load_plugins(name, suffix, namespace):
+    from .plugins import load_plugins
+    ret = load_plugins(name, suffix)
+    namespace.update(ret)
+    return ret
                                    See "EXTRACTOR ARGUMENTS" for details. You
                                    can use this option multiple times to give
                                    arguments for different extractors

# CONFIGURATION

You can configure yt-dlp by placing any supported command line option to a configuration file. The configuration is loaded from the following locations:

1. **Main Configuration**:
    * The file given by `--config-location`
1. **Portable Configuration**: (Recommended for portable installations)
    * If using a binary, `yt-dlp.conf` in the same directory as the binary
    * If running from source-code, `yt-dlp.conf` in the parent directory of `yt_dlp`
1. **Home Configuration**:
    * `yt-dlp.conf` in the home path given by `-P`
    * If `-P` is not given, the current directory is searched
1. **User Configuration**:
    * `${XDG_CONFIG_HOME}/yt-dlp/config` (recommended on Linux/macOS)
    * `${XDG_CONFIG_HOME}/yt-dlp/config.txt`
    * `${XDG_CONFIG_HOME}/yt-dlp.conf`
    * `${APPDATA}/yt-dlp/config` (recommended on Windows)
    * `${APPDATA}/yt-dlp/config.txt`
    * `~/yt-dlp.conf`
    * `~/yt-dlp.conf.txt`
    * `~/.yt-dlp/config`
    * `~/.yt-dlp/config.txt`

    See also: [Notes about environment variables](#notes-about-environment-variables)
1. **System Configuration**:
    * `/etc/yt-dlp.conf`
    * `/etc/yt-dlp/config`
    * `/etc/yt-dlp/config.txt`

E.g. with the following configuration file yt-dlp will always extract the audio, not copy the mtime, use a proxy and save all videos under `YouTube` directory in your home directory:
```
# Lines starting with # are comments
```
To activate authentication with the `.netrc` file you should pass `--netrc` to yt-dlp or place it in the [configuration file](#configuration).

The default location of the .netrc file is `~` (see below).

### Notes about environment variables
* Environment variables are normally specified as `${VARIABLE}`/`$VARIABLE` on UNIX and `%VARIABLE%` on Windows; but is always shown as `${VARIABLE}` in this documentation
* yt-dlp also allow using UNIX-style variables on Windows for path-like options; e.g. `--output`, `--config-location`
* If unset, `${XDG_CONFIG_HOME}` defaults to `~/.config` and `${XDG_CACHE_HOME}` to `~/.cache`
* On Windows, `~` points to `${HOME}` if present; or, `${USERPROFILE}` or `${HOMEDRIVE}${HOMEPATH}` otherwise
* On Windows, `${USERPROFILE}` generally points to `C:\Users\<user name>` and `${APPDATA}` to `${USERPROFILE}\AppData\Roaming`

# OUTPUT TEMPLATE
yt-dlp looks for these `yt_dlp_plugins` namespace folders in many locations (see below) and loads in plugins from **all** of them.

See the [wiki for some known plugins](https://github.com/yt-dlp/yt-dlp/wiki/Plugins)

## Installing Plugins

Plugins can be installed using various methods and locations.

1. **Configuration directories**:
   Plugin packages (containing a `yt_dlp_plugins` namespace folder) can be dropped into the following standard [configuration locations](#configuration):
    * **User Plugins**
      * `${XDG_CONFIG_HOME}/yt-dlp/plugins/<package name>/yt_dlp_plugins/` (recommended on Linux/macOS)
      * `${XDG_CONFIG_HOME}/yt-dlp-plugins/<package name>/yt_dlp_plugins/`
      * `${APPDATA}/yt-dlp/plugins/<package name>/yt_dlp_plugins/` (recommended on Windows)
      * `~/.yt-dlp/plugins/<package name>/yt_dlp_plugins/`
      * `~/yt-dlp-plugins/<package name>/yt_dlp_plugins/`
    * **System Plugins**
      * `/etc/yt-dlp/plugins/<package name>/yt_dlp_plugins/`
      * `/etc/yt-dlp-plugins/<package name>/yt_dlp_plugins/`
2. **Executable location**: Plugin packages can similarly be installed in a `yt-dlp-plugins` directory under the executable location:
    * Binary: where `<root-dir>/yt-dlp.exe`, `<root-dir>/yt-dlp-plugins/<package name>/yt_dlp_plugins/`
    * Source: where `<root-dir>/yt_dlp/__main__.py`, `<root-dir>/yt-dlp-plugins/<package name>/yt_dlp_plugins/`

3. **pip and other locations in `PYTHONPATH`**
    * Plugin packages can be installed and managed using `pip`. See [yt-dlp-sample-plugins](https://github.com/yt-dlp/yt-dlp-sample-plugins) for an example.
      * Note: plugin files between plugin packages installed with pip must have unique filenames.
    * Any path in `PYTHONPATH` is searched in for the `yt_dlp_plugins` namespace folder.
      * Note: This does not apply for Pyinstaller/py2exe builds.


`.zip`, `.egg` and `.whl` archives containing a `yt_dlp_plugins` namespace folder in their root are also supported as plugin packages.
* e.g. `${XDG_CONFIG_HOME}/yt-dlp/plugins/mypluginpkg.zip` where `mypluginpkg.zip` contains `yt_dlp_plugins/<type>/myplugin.py`

Run yt-dlp with `--verbose` to check if the plugin has been loaded.

## Developing Plugins
            dict(zip(_keys, max_dimensions)), thumbnail)
        for thumbnail in thumbnails
    ]


def parse_http_range(range):
    """ Parse value of "Range" or "Content-Range" HTTP header into tuple. """
    if not range:
        return None, None, None
    crg = re.search(r'bytes[ =](\d+)-(\d+)?(?:/(\d+))?', range)
    if not crg:
        return None, None, None
    return int(crg.group(1)), int_or_none(crg.group(2)), int_or_none(crg.group(3))


def read_stdin(what):
    eof = 'Ctrl+Z' if compat_os_name == 'nt' else 'Ctrl+D'
    write_string(f'Reading {what} from STDIN - EOF ({eof}) to end:\n')
    return sys.stdin


def determine_file_encoding(data):
    """
    Detect the text encoding used
    @returns (encoding, bytes to skip)
    """

    # BOM marks are given priority over declarations
    for bom, enc in BOMS:
        if data.startswith(bom):
            return enc, len(bom)

    # Strip off all null bytes to match even when UTF-16 or UTF-32 is used.
    # We ignore the endianness to get a good enough match
    data = data.replace(b'\0', b'')
    mobj = re.match(rb'(?m)^#\s*coding\s*:\s*(\S+)\s*$', data)
    return mobj.group(1).decode() if mobj else None, 0


class Config:
    own_args = None
    parsed_args = None
    filename = None
    __initialized = False

    def __init__(self, parser, label=None):
        self.parser, self.label = parser, label
        self._loaded_paths, self.configs = set(), []

    def init(self, args=None, filename=None):
        assert not self.__initialized
        self.own_args, self.filename = args, filename
        return self.load_configs()

    def load_configs(self):
        directory = ''
        if self.filename:
            location = os.path.realpath(self.filename)
            directory = os.path.dirname(location)
            if location in self._loaded_paths:
                return False
            self._loaded_paths.add(location)

        self.__initialized = True
        opts, _ = self.parser.parse_known_args(self.own_args)
        self.parsed_args = self.own_args
        for location in opts.config_locations or []:
            if location == '-':
                if location in self._loaded_paths:
                    continue
                self._loaded_paths.add(location)
                self.append_config(shlex.split(read_stdin('options'), comments=True), label='stdin')
                continue
            location = os.path.join(directory, expand_path(location))
            if os.path.isdir(location):
                location = os.path.join(location, 'yt-dlp.conf')
            if not os.path.exists(location):
                self.parser.error(f'config location {location} does not exist')
            self.append_config(self.read_file(location), location)
        return True

    def __str__(self):
        label = join_nonempty(
            self.label, 'config', f'"{self.filename}"' if self.filename else '',
            delim=' ')
        return join_nonempty(
            self.own_args is not None and f'{label[0].upper()}{label[1:]}: {self.hide_login_info(self.own_args)}',
            *(f'\n{c}'.replace('\n', '\n| ')[1:] for c in self.configs),
            delim='\n')

    @staticmethod
    def read_file(filename, default=[]):
        try:
            optionf = open(filename, 'rb')
        except OSError:
            return default  # silently skip if file is not present
        try:
            enc, skip = determine_file_encoding(optionf.read(512))
            optionf.seek(skip, io.SEEK_SET)
        except OSError:
            enc = None  # silently skip read errors
        try:
            # FIXME: https://github.com/ytdl-org/youtube-dl/commit/dfe5fa49aed02cf36ba9f743b11b0903554b5e56
            contents = optionf.read().decode(enc or preferredencoding())
            res = shlex.split(contents, comments=True)
        except Exception as err:
            raise ValueError(f'Unable to parse "{filename}": {err}')
        finally:
            optionf.close()
        return res

    @staticmethod
    def hide_login_info(opts):
        PRIVATE_OPTS = {'-p', '--password', '-u', '--username', '--video-password', '--ap-password', '--ap-username'}
        eqre = re.compile('^(?P<key>' + ('|'.join(re.escape(po) for po in PRIVATE_OPTS)) + ')=.+$')


~~~

#### 4. bash

~~~
cat test/test_plugins.py; grep -rn "parseOpts\|read_file" test yt_dlp devscripts | head -20; ls -la /etc/yt-dlp* ~/.config ~/.yt-dlp 2>&1; python -V; git log --oneline -5 -- test; git log -L1105,1140:README.md --oneline | head -150; grep -n "test" Makefile | head
~~~

**Result 4**

~~~
exit code 0, 0.4s
import importlib
import os
import shutil
import sys
import unittest
from pathlib import Path

sys.path.insert(0, os.path.dirname(os.path.dirname(os.path.abspath(__file__))))
TEST_DATA_DIR = Path(os.path.dirname(os.path.abspath(__file__)), 'testdata')
sys.path.append(str(TEST_DATA_DIR))
importlib.invalidate_caches()

from yt_dlp.plugins import PACKAGE_NAME, directories, load_plugins


class TestPlugins(unittest.TestCase):

    TEST_PLUGIN_DIR = TEST_DATA_DIR / PACKAGE_NAME

    def test_directories_containing_plugins(self):
        self.assertIn(self.TEST_PLUGIN_DIR, map(Path, directories()))

    def test_extractor_classes(self):
        for module_name in tuple(sys.modules):
            if module_name.startswith(f'{PACKAGE_NAME}.extractor'):
                del sys.modules[module_name]
        plugins_ie = load_plugins('extractor', 'IE')

        self.assertIn(f'{PACKAGE_NAME}.extractor.normal', sys.modules.keys())
        self.assertIn('NormalPluginIE', plugins_ie.keys())

        # don't load modules with underscore prefix
        self.assertFalse(
            f'{PACKAGE_NAME}.extractor._ignore' in sys.modules.keys(),
            'loaded module beginning with underscore')
        self.assertNotIn('IgnorePluginIE', plugins_ie.keys())

        # Don't load extractors with underscore prefix
        self.assertNotIn('_IgnoreUnderscorePluginIE', plugins_ie.keys())

        # Don't load extractors not specified in __all__ (if supplied)
        self.assertNotIn('IgnoreNotInAllPluginIE', plugins_ie.keys())
        self.assertIn('InAllPluginIE', plugins_ie.keys())

    def test_postprocessor_classes(self):
        plugins_pp = load_plugins('postprocessor', 'PP')
        self.assertIn('NormalPluginPP', plugins_pp.keys())

    def test_importing_zipped_module(self):
        zip_path = TEST_DATA_DIR / 'zipped_plugins.zip'
        shutil.make_archive(str(zip_path)[:-4], 'zip', str(zip_path)[:-4])
        sys.path.append(str(zip_path))  # add zip to search paths
        importlib.invalidate_caches()  # reset the import caches

        try:
            for plugin_type in ('extractor', 'postprocessor'):
                package = importlib.import_module(f'{PACKAGE_NAME}.{plugin_type}')
                self.assertIn(zip_path / PACKAGE_NAME / plugin_type, map(Path, package.__path__))

            plugins_ie = load_plugins('extractor', 'IE')
            self.assertIn('ZippedPluginIE', plugins_ie.keys())

            plugins_pp = load_plugins('postprocessor', 'PP')
            self.assertIn('ZippedPluginPP', plugins_pp.keys())

        finally:
            sys.path.remove(str(zip_path))
            os.remove(zip_path)
            importlib.invalidate_caches()  # reset the import caches


if __name__ == '__main__':
    unittest.main()
/usr/bin/grep: devscripts/__pycache__/utils.cpython-312.pyc: binary file matches
yt_dlp/utils.py:5793:            self.append_config(self.read_file(location), location)
yt_dlp/utils.py:5806:    def read_file(filename, default=[]):
yt_dlp/__init__.py:22:from .options import parseOpts
yt_dlp/__init__.py:695:    parser, opts, urls = parseOpts(argv)
yt_dlp/options.py:42:def parseOpts(overrideArguments=None, ignore_config_files='if_override'):
yt_dlp/options.py:50:            conf = Config.read_file(conf_file_path, default=None)
yt_dlp/options.py:53:                conf = Config.read_file(conf_file_path, default=None)
yt_dlp/options.py:62:        user_conf = Config.read_file(user_conf_file, default=None)
yt_dlp/options.py:68:        user_conf = Config.read_file(user_conf_file, default=None)
yt_dlp/options.py:71:            user_conf = Config.read_file(user_conf_file, default=None)
yt_dlp/options.py:96:            args = Config.read_file(current_path, default=None)
devscripts/utils.py:5:def read_file(fname):
devscripts/utils.py:17:    exec(compile(read_file(fname), fname, 'exec'))
devscripts/make_readme.py:18:from devscripts.utils import read_file, write_file
devscripts/make_readme.py:77:readme = read_file(README_FILE)
devscripts/make_issue_template.py:14:    read_file,
devscripts/make_issue_template.py:72:    write_file(outfile, read_file(infile) % fields)
devscripts/update-formulae.py:19:from devscripts.utils import read_file, write_file
devscripts/update-formulae.py:34:formulae_text = read_file(filename)
devscripts/set-variant.py:14:from devscripts.utils import compose_functions, read_file, write_file
ls: cannot access '/etc/yt-dlp*': No such file or directory
ls: cannot access '/root/.config': No such file or directory
ls: cannot access '/root/.yt-dlp': No such file or directory
Python 3.12.11
8e40b9d1e Improve plugin architecture (#5553)
fbb738330 Add `weba` to known extensions
d5f043d12 [utils] js_to_json: Fix bug in f55523c (#5771)
9f14daf22 [extractor] Deprecate `_sort_formats`
6368e2e63 [cleanup] Misc
8e40b9d1e Improve plugin architecture (#5553)

diff --git a/README.md b/README.md
--- a/README.md
+++ b/README.md
@@ -1095,31 +1097,36 @@
                                     See "EXTRACTOR ARGUMENTS" for details. You
                                     can use this option multiple times to give
                                     arguments for different extractors

 # CONFIGURATION

 You can configure yt-dlp by placing any supported command line option to a configuration file. The configuration is loaded from the following locations:

 1. **Main Configuration**:
     * The file given by `--config-location`
 1. **Portable Configuration**: (Recommended for portable installations)
     * If using a binary, `yt-dlp.conf` in the same directory as the binary
     * If running from source-code, `yt-dlp.conf` in the parent directory of `yt_dlp`
 1. **Home Configuration**:
     * `yt-dlp.conf` in the home path given by `-P`
     * If `-P` is not given, the current directory is searched
 1. **User Configuration**:
     * `${XDG_CONFIG_HOME}/yt-dlp/config` (recommended on Linux/macOS)
+    * `${XDG_CONFIG_HOME}/yt-dlp/config.txt`
     * `${XDG_CONFIG_HOME}/yt-dlp.conf`
     * `${APPDATA}/yt-dlp/config` (recommended on Windows)
     * `${APPDATA}/yt-dlp/config.txt`
     * `~/yt-dlp.conf`
     * `~/yt-dlp.conf.txt`
+    * `~/.yt-dlp/config`
+    * `~/.yt-dlp/config.txt`

     See also: [Notes about environment variables](#notes-about-environment-variables)
 1. **System Configuration**:
     * `/etc/yt-dlp.conf`
+    * `/etc/yt-dlp/config`
+    * `/etc/yt-dlp/config.txt`

 E.g. with the following configuration file yt-dlp will always extract the audio, not copy the mtime, use a proxy and save all videos under `YouTube` directory in your home directory:
 ```
 # Lines starting with # are comments
878eac3e2 [docs] Separate notes about environment variables

diff --git a/README.md b/README.md
--- a/README.md
+++ b/README.md
@@ -1083,26 +1083,31 @@
                                     See "EXTRACTOR ARGUMENTS" for details. You
                                     can use this option multiple times to give
                                     arguments for different extractors

 # CONFIGURATION

 You can configure yt-dlp by placing any supported command line option to a configuration file. The configuration is loaded from the following locations:

-1. **Main Configuration**: The file given by `--config-location`
-1. **Portable Configuration**: `yt-dlp.conf` in the same directory as the bundled binary. If you are running from source-code (`<root dir>/yt_dlp/__main__.py`), the root directory is used instead.
-1. **Home Configuration**: `yt-dlp.conf` in the home path given by `-P`, or in the current directory if no such path is given
+1. **Main Configuration**:
+    * The file given by `--config-location`
+1. **Portable Configuration**: (Recommended for portable installations)
+    * If using a binary, `yt-dlp.conf` in the same directory as the binary
+    * If running from source-code, `yt-dlp.conf` in the parent directory of `yt_dlp`
+1. **Home Configuration**:
+    * `yt-dlp.conf` in the home path given by `-P`
+    * If `-P` is not given, the current directory is searched
 1. **User Configuration**:
-    * `$XDG_CONFIG_HOME/yt-dlp/config` (recommended on Linux/macOS)
-    * `$XDG_CONFIG_HOME/yt-dlp.conf`
-    * `$APPDATA/yt-dlp/config` (recommended on Windows)
-    * `$APPDATA/yt-dlp/config.txt`
+    * `${XDG_CONFIG_HOME}/yt-dlp/config` (recommended on Linux/macOS)
+    * `${XDG_CONFIG_HOME}/yt-dlp.conf`
+    * `${APPDATA}/yt-dlp/config` (recommended on Windows)
+    * `${APPDATA}/yt-dlp/config.txt`
     * `~/yt-dlp.conf`
     * `~/yt-dlp.conf.txt`
-
-    `$XDG_CONFIG_HOME` defaults to `~/.config` if undefined. On windows, `$APPDATA` generally points to `C:\Users\<user name>\AppData\Roaming` and `~` points to `$HOME` if present, `$USERPROFILE` (generally `C:\Users\<user name>`), or `${HOMEDRIVE}${HOMEPATH}`

-1. **System Configuration**: `/etc/yt-dlp.conf`
+    See also: [Notes about environment variables](#notes-about-environment-variables)
+1. **System Configuration**:
+    * `/etc/yt-dlp.conf`

 E.g. with the following configuration file yt-dlp will always extract the audio, not copy the mtime, use a proxy and save all videos under `YouTube` directory in your home directory:
 ```
 # Lines starting with # are comments
2fa669f75 [docs] Misc improvements

diff --git a/README.md b/README.md
--- a/README.md
+++ b/README.md
@@ -1082,27 +1083,26 @@
-    --extractor-args KEY:ARGS       Pass these arguments to the extractor. See
-                                    "EXTRACTOR ARGUMENTS" for details. You can
-                                    use this option multiple times to give
+                                    See "EXTRACTOR ARGUMENTS" for details. You
+                                    can use this option multiple times to give
                                     arguments for different extractors

 # CONFIGURATION

 You can configure yt-dlp by placing any supported command line option to a configuration file. The configuration is loaded from the following locations:

 1. **Main Configuration**: The file given by `--config-location`
 1. **Portable Configuration**: `yt-dlp.conf` in the same directory as the bundled binary. If you are running from source-code (`<root dir>/yt_dlp/__main__.py`), the root directory is used instead.
 1. **Home Configuration**: `yt-dlp.conf` in the home path given by `-P`, or in the current directory if no such path is given
 1. **User Configuration**:
-    * `%XDG_CONFIG_HOME%/yt-dlp/config` (recommended on Linux/macOS)
-    * `%XDG_CONFIG_HOME%/yt-dlp.conf`
-    * `%APPDATA%/yt-dlp/config` (recommended on Windows)
-    * `%APPDATA%/yt-dlp/config.txt`
+    * `$XDG_CONFIG_HOME/yt-dlp/config` (recommended on Linux/macOS)
+    * `$XDG_CONFIG_HOME/yt-dlp.conf`
+    * `$APPDATA/yt-dlp/config` (recommended on Windows)
+    * `$APPDATA/yt-dlp/config.txt`
     * `~/yt-dlp.conf`
     * `~/yt-dlp.conf.txt`

-    `%XDG_CONFIG_HOME%` defaults to `~/.config` if undefined. On windows, `%APPDATA%` generally points to `C:\Users\<user name>\AppData\Roaming` and `~` points to `%HOME%` if present, `%USERPROFILE%` (generally `C:\Users\<user name>`), or `%HOMEDRIVE%%HOMEPATH%`
+    `$XDG_CONFIG_HOME` defaults to `~/.config` if undefined. On windows, `$APPDATA` generally points to `C:\Users\<user name>\AppData\Roaming` and `~` points to `$HOME` if present, `$USERPROFILE` (generally `C:\Users\<user name>`), or `${HOMEDRIVE}${HOMEPATH}`

 1. **System Configuration**: `/etc/yt-dlp.conf`

 E.g. with the following configuration file yt-dlp will always extract the audio, not copy the mtime, use a proxy and save all videos under `YouTube` directory in your home directory:
 ```
 # Lines starting with # are comments
62b58c093 [docs] Consistent use of `e.g.` (#4643)

diff --git a/README.md b/README.md
--- a/README.md
+++ b/README.md
@@ -1119,27 +1119,27 @@
     --extractor-args KEY:ARGS       Pass these arguments to the extractor. See
                                     "EXTRACTOR ARGUMENTS" for details. You can
                                     use this option multiple times to give
                                     arguments for different extractors

 # CONFIGURATION

 You can configure yt-dlp by placing any supported command line option to a configuration file. The configuration is loaded from the following locations:

 1. **Main Configuration**: The file given by `--config-location`
 1. **Portable Configuration**: `yt-dlp.conf` in the same directory as the bundled binary. If you are running from source-code (`<root dir>/yt_dlp/__main__.py`), the root directory is used instead.
 1. **Home Configuration**: `yt-dlp.conf` in the home path given by `-P`, or in the current directory if no such path is given
 1. **User Configuration**:
     * `%XDG_CONFIG_HOME%/yt-dlp/config` (recommended on Linux/macOS)
     * `%XDG_CONFIG_HOME%/yt-dlp.conf`
2:clean: clean-test clean-dist
6:ot: offlinetest
13:	        completions yt-dlp.1 requirements.txt setup.cfg devscripts/* test/*
15:.PHONY: all clean install test tar pypi-files completions ot offlinetest codetest supportedsites
17:clean-test:
18:	rm -rf test/testdata/sigs/player-*.js tmp/ *.annotations.xml *.aria2 *.description *.dump *.frag \
27:		-type d -name .pytest_cache -o -type d -name __pycache__ -o -name "*.pyc" -o -name "*.class" \
66:codetest:
69:test:
70:	$(PYTHON) -m pytest

~~~

#### 5. bash

~~~
git show 8e40b9d1e -- yt_dlp/options.py; git show 8e40b9d1e -- yt_dlp/utils.py | head -110; git show 8e40b9d1e^:yt_dlp/options.py | sed -n 38,135p
~~~

**Result 5**

~~~
exit code 0, 0.2s
commit 8e40b9d1ec132ae1bcac50b3ee520ece46ac9c55
Author: [author removed]
Date:   Sun Jan 1 04:29:22 2023 +0000

    Improve plugin architecture (#5553)

    to make plugins easier to develop and use:
    * Plugins are now loaded as namespace packages.
    * Plugins can be loaded in any distribution of yt-dlp (binary, pip, source, etc.).
    * Plugin packages can be installed and managed via pip, or dropped into any of the documented locations.
    * Users do not need to edit any code files to install plugins.
    * Backwards-compatible with previous plugin architecture.

    As a side-effect, yt-dlp will now search in a few more locations for config files.

    Closes https://github.com/yt-dlp/yt-dlp/issues/1389

    Authored by: flashdagger, coletdjnz, pukkandan, Grub4K
    Co-authored-by: Marcel <[email removed]>
    Co-authored-by: pukkandan <[email removed]>
    Co-authored-by: Simon Sawicki <[email removed]>

diff --git a/yt_dlp/options.py b/yt_dlp/options.py
index ed83cb763..be4695cbb 100644
--- a/yt_dlp/options.py
+++ b/yt_dlp/options.py
@@ -29,6 +29,8 @@
     expand_path,
     format_field,
     get_executable_path,
+    get_system_config_dirs,
+    get_user_config_dirs,
     join_nonempty,
     orderedSet_from_options,
     remove_end,
@@ -42,62 +44,67 @@ def parseOpts(overrideArguments=None, ignore_config_files='if_override'):
     if ignore_config_files == 'if_override':
         ignore_config_files = overrideArguments is not None

-    def _readUserConf(package_name, default=[]):
-        # .config
+    def _load_from_config_dirs(config_dirs):
+        for config_dir in config_dirs:
+            conf_file_path = os.path.join(config_dir, 'config')
+            conf = Config.read_file(conf_file_path, default=None)
+            if conf is None:
+                conf_file_path += '.txt'
+                conf = Config.read_file(conf_file_path, default=None)
+            if conf is not None:
+                return conf, conf_file_path
+        return None, None
+
+    def _read_user_conf(package_name, default=None):
+        # .config/package_name.conf
         xdg_config_home = os.getenv('XDG_CONFIG_HOME') or compat_expanduser('~/.config')
-        userConfFile = os.path.join(xdg_config_home, package_name, 'config')
-        if not os.path.isfile(userConfFile):
-            userConfFile = os.path.join(xdg_config_home, '%s.conf' % package_name)
-        userConf = Config.read_file(userConfFile, default=None)
-        if userConf is not None:
-            return userConf, userConfFile
+        user_conf_file = os.path.join(xdg_config_home, '%s.conf' % package_name)
+        user_conf = Config.read_file(user_conf_file, default=None)
+        if user_conf is not None:
+            return user_conf, user_conf_file

-        # appdata
-        appdata_dir = os.getenv('appdata')
-        if appdata_dir:
-            userConfFile = os.path.join(appdata_dir, package_name, 'config')
-            userConf = Config.read_file(userConfFile, default=None)
-            if userConf is None:
-                userConfFile += '.txt'
-                userConf = Config.read_file(userConfFile, default=None)
-        if userConf is not None:
-            return userConf, userConfFile
+        # home (~/package_name.conf or ~/package_name.conf.txt)
+        user_conf_file = os.path.join(compat_expanduser('~'), '%s.conf' % package_name)
+        user_conf = Config.read_file(user_conf_file, default=None)
+        if user_conf is None:
+            user_conf_file += '.txt'
+            user_conf = Config.read_file(user_conf_file, default=None)
+        if user_conf is not None:
+            return user_conf, user_conf_file

-        # home
-        userConfFile = os.path.join(compat_expanduser('~'), '%s.conf' % package_name)
-        userConf = Config.read_file(userConfFile, default=None)
-        if userConf is None:
-            userConfFile += '.txt'
-            userConf = Config.read_file(userConfFile, default=None)
-        if userConf is not None:
-            return userConf, userConfFile
+        # Package config directories (e.g. ~/.config/package_name/package_name.txt)
+        user_conf, user_conf_file = _load_from_config_dirs(get_user_config_dirs(package_name))
+        if user_conf is not None:
+            return user_conf, user_conf_file
+        return default if default is not None else [], None

-        return default, None
+    def _read_system_conf(package_name, default=None):
+        system_conf, system_conf_file = _load_from_config_dirs(get_system_config_dirs(package_name))
+        if system_conf is not None:
+            return system_conf, system_conf_file
+        return default if default is not None else [], None

-    def add_config(label, path, user=False):
+    def add_config(label, path=None, func=None):
         """ Adds config and returns whether to continue """
         if root.parse_known_args()[0].ignoreconfig:
             return False
-        # Multiple package names can be given here
-        # E.g. ('yt-dlp', 'youtube-dlc', 'youtube-dl') will look for
-        # the configuration file of any of these three packages
-        for package in ('yt-dlp',):
-            if user:
-                args, current_path = _readUserConf(package, default=None)
-            else:
-                current_path = os.path.join(path, '%s.conf' % package)
-                args = Config.read_file(current_path, default=None)
-            if args is not None:
-                root.append_config(args, current_path, label=label)
-                return True
+        elif func:
+            assert path is None
+            args, current_path = func('yt-dlp')
+        else:
+            current_path = os.path.join(path, 'yt-dlp.conf')
+            args = Config.read_file(current_path, default=None)
+        if args is not None:
+            root.append_config(args, current_path, label=label)
+            return True
         return True

     def load_configs():
         yield not ignore_config_files
         yield add_config('Portable', get_executable_path())
         yield add_config('Home', expand_path(root.parse_known_args()[0].paths.get('home', '')).strip())
-        yield add_config('User', None, user=True)
-        yield add_config('System', '/etc')
+        yield add_config('User', func=_read_user_conf)
+        yield add_config('System', func=_read_system_conf)

     opts = optparse.Values({'verbose': True, 'print_help': False})
     try:
commit 8e40b9d1ec132ae1bcac50b3ee520ece46ac9c55
Author: [author removed]
Date:   Sun Jan 1 04:29:22 2023 +0000

    Improve plugin architecture (#5553)

    to make plugins easier to develop and use:
    * Plugins are now loaded as namespace packages.
    * Plugins can be loaded in any distribution of yt-dlp (binary, pip, source, etc.).
    * Plugin packages can be installed and managed via pip, or dropped into any of the documented locations.
    * Users do not need to edit any code files to install plugins.
    * Backwards-compatible with previous plugin architecture.

    As a side-effect, yt-dlp will now search in a few more locations for config files.

    Closes https://github.com/yt-dlp/yt-dlp/issues/1389

    Authored by: flashdagger, coletdjnz, pukkandan, Grub4K
    Co-authored-by: Marcel <[email removed]>
    Co-authored-by: pukkandan <[email removed]>
    Co-authored-by: Simon Sawicki <[email removed]>

diff --git a/yt_dlp/utils.py b/yt_dlp/utils.py
index ee5340cd2..32da598d0 100644
--- a/yt_dlp/utils.py
+++ b/yt_dlp/utils.py
@@ -18,7 +18,6 @@
 import html.parser
 import http.client
 import http.cookiejar
-import importlib.util
 import inspect
 import io
 import itertools
@@ -5372,22 +5371,37 @@ def get_executable_path():
     return os.path.dirname(os.path.abspath(_get_variant_and_executable_path()[1]))


-def load_plugins(name, suffix, namespace):
-    classes = {}
-    with contextlib.suppress(FileNotFoundError):
-        plugins_spec = importlib.util.spec_from_file_location(
-            name, os.path.join(get_executable_path(), 'ytdlp_plugins', name, '__init__.py'))
-        plugins = importlib.util.module_from_spec(plugins_spec)
-        sys.modules[plugins_spec.name] = plugins
-        plugins_spec.loader.exec_module(plugins)
-        for name in dir(plugins):
-            if name in namespace:
-                continue
-            if not name.endswith(suffix):
-                continue
-            klass = getattr(plugins, name)
-            classes[name] = namespace[name] = klass
-    return classes
+def get_user_config_dirs(package_name):
+    locations = set()
+
+    # .config (e.g. ~/.config/package_name)
+    xdg_config_home = os.getenv('XDG_CONFIG_HOME') or compat_expanduser('~/.config')
+    config_dir = os.path.join(xdg_config_home, package_name)
+    if os.path.isdir(config_dir):
+        locations.add(config_dir)
+
+    # appdata (%APPDATA%/package_name)
+    appdata_dir = os.getenv('appdata')
+    if appdata_dir:
+        config_dir = os.path.join(appdata_dir, package_name)
+        if os.path.isdir(config_dir):
+            locations.add(config_dir)
+
+    # home (~/.package_name)
+    user_config_directory = os.path.join(compat_expanduser('~'), '.%s' % package_name)
+    if os.path.isdir(user_config_directory):
+        locations.add(user_config_directory)
+
+    return locations
+
+
+def get_system_config_dirs(package_name):
+    locations = set()
+    # /etc/package_name
+    system_config_directory = os.path.join('/etc', package_name)
+    if os.path.isdir(system_config_directory):
+        locations.add(system_config_directory)
+    return locations


 def traverse_obj(
@@ -6367,3 +6381,10 @@ def calculate_preference(self, format):
 # Deprecated
 has_certifi = bool(certifi)
 has_websockets = bool(websockets)
+
+
+def load_plugins(name, suffix, namespace):
+    from .plugins import load_plugins
+    ret = load_plugins(name, suffix)
+    namespace.update(ret)
+    return ret


def parseOpts(overrideArguments=None, ignore_config_files='if_override'):
    root = Config(create_parser())
    if ignore_config_files == 'if_override':
        ignore_config_files = overrideArguments is not None

    def _readUserConf(package_name, default=[]):
        # .config
        xdg_config_home = os.getenv('XDG_CONFIG_HOME') or compat_expanduser('~/.config')
        userConfFile = os.path.join(xdg_config_home, package_name, 'config')
        if not os.path.isfile(userConfFile):
            userConfFile = os.path.join(xdg_config_home, '%s.conf' % package_name)
        userConf = Config.read_file(userConfFile, default=None)
        if userConf is not None:
            return userConf, userConfFile

        # appdata
        appdata_dir = os.getenv('appdata')
        if appdata_dir:
            userConfFile = os.path.join(appdata_dir, package_name, 'config')
            userConf = Config.read_file(userConfFile, default=None)
            if userConf is None:
                userConfFile += '.txt'
                userConf = Config.read_file(userConfFile, default=None)
        if userConf is not None:
            return userConf, userConfFile

        # home
        userConfFile = os.path.join(compat_expanduser('~'), '%s.conf' % package_name)
        userConf = Config.read_file(userConfFile, default=None)
        if userConf is None:
            userConfFile += '.txt'
            userConf = Config.read_file(userConfFile, default=None)
        if userConf is not None:
            return userConf, userConfFile

        return default, None

    def add_config(label, path, user=False):
        """ Adds config and returns whether to continue """
        if root.parse_known_args()[0].ignoreconfig:
            return False
        # Multiple package names can be given here
        # E.g. ('yt-dlp', 'youtube-dlc', 'youtube-dl') will look for
        # the configuration file of any of these three packages
        for package in ('yt-dlp',):
            if user:
                args, current_path = _readUserConf(package, default=None)
            else:
                current_path = os.path.join(path, '%s.conf' % package)
                args = Config.read_file(current_path, default=None)
            if args is not None:
                root.append_config(args, current_path, label=label)
                return True
        return True

    def load_configs():
        yield not ignore_config_files
        yield add_config('Portable', get_executable_path())
        yield add_config('Home', expand_path(root.parse_known_args()[0].paths.get('home', '')).strip())
        yield add_config('User', None, user=True)
        yield add_config('System', '/etc')

    opts = optparse.Values({'verbose': True, 'print_help': False})
    try:
        try:
            if overrideArguments:
                root.append_config(overrideArguments, label='Override')
            else:
                root.append_config(sys.argv[1:], label='Command-line')
            loaded_all_configs = all(load_configs())
        except ValueError as err:
            raise root.parser.error(err)

        if loaded_all_configs:
            # If ignoreconfig is found inside the system configuration file,
            # the user configuration is removed
            if root.parse_known_args()[0].ignoreconfig:
                user_conf = next((i for i, conf in enumerate(root.configs) if conf.label == 'User'), None)
                if user_conf is not None:
                    root.configs.pop(user_conf)

        try:
            root.configs[0].load_configs()  # Resolve any aliases using --config-location
        except ValueError as err:
            raise root.parser.error(err)

        opts, args = root.parse_args()
    except optparse.OptParseError:
        with contextlib.suppress(optparse.OptParseError):
            opts, _ = root.parse_known_args(strict=False)
        raise
    except (SystemExit, KeyboardInterrupt):
        opts.verbose = False
        raise
    finally:
        verbose = opts.verbose and f'\n{root}'.replace('\n| ', '\n[debug] ')[1:]

~~~

**Solver note**

~~~
The system config moved from /etc/yt-dlp.conf to /etc/yt-dlp/config[.txt], though the README still shows the old path, and the user config returns directories as a set so precedence shifts between runs. I'm writing tests for these first.


~~~

#### 6. create

~~~
{
 "path": "test/test_config.py",
 "content": "#!/usr/bin/env python3\n\n# Allow direct execution\nimport os\nimport sys\nimport unittest\nimport unittest.mock\n\nsys.path.insert(0, os.path.dirname(os.path.dirname(os.path.abspath(__file__))))\n\nimport contextlib\nimport itertools\nimport tempfile\nfrom pathlib import Path\n\nfrom yt_dlp.compat import compat_expanduser\nfrom yt_dlp.options import create_parser, parseOpts\nfrom yt_dlp.utils import Config, get_executable_path\n\nENVIRON_NAMES = ('XDG_CONFIG_HOME', 'APPDATA', 'appdata', 'HOME', 'USERPROFILE')\n\n\n@contextlib.contextmanager\ndef set_environ(**values):\n    \"\"\"Clear every variable that affects the config locations, then set the given ones\"\"\"\n    with unittest.mock.patch.dict(os.environ):\n        for name in ENVIRON_NAMES:\n            os.environ.pop(name, None)\n        for name, value in {'HOME': '/home/user', 'USERPROFILE': '/home/user', **values}.items():\n            os.environ[name] = value\n        yield\n\n\ndef expected_groups():\n    xdg_config_home = os.getenv('XDG_CONFIG_HOME') or compat_expanduser('~/.config')\n    appdata = os.getenv('appdata')\n    home = compat_expanduser('~')\n    return {\n        'Portable': [Path(get_executable_path(), 'yt-dlp.conf')],\n        'Home': [Path('yt-dlp.conf')],\n        'User': [\n            Path(xdg_config_home, 'yt-dlp.conf'),\n            Path(xdg_config_home, 'yt-dlp', 'config'),\n            Path(xdg_config_home, 'yt-dlp', 'config.txt'),\n            *((\n                Path(appdata, 'yt-dlp.conf'),\n                Path(appdata, 'yt-dlp', 'config'),\n                Path(appdata, 'yt-dlp', 'config.txt'),\n            ) if appdata else ()),\n            Path(home, 'yt-dlp.conf'),\n            Path(home, 'yt-dlp.conf.txt'),\n            Path(home, '.yt-dlp', 'config'),\n            Path(home, '.yt-dlp', 'config.txt'),\n        ],\n        'System': [\n            Path('/etc/yt-dlp.conf'),\n            Path('/etc/yt-dlp/config'),\n            Path('/etc/yt-dlp/config.txt'),\n        ],\n    }\n\n\ndef parse_with_files(files, args=()):\n    \"\"\"@returns (paths looked up, parser, opts), with `files` being the only existing configs\"\"\"\n    files = {Path(path): content for path, content in files.items()}\n    paths = []\n\n    def read_file(filename, default=[]):\n        paths.append(Path(filename))\n        return files.get(Path(filename), default)\n\n    with unittest.mock.patch.object(Config, 'read_file', read_file):\n        _, opts, _ = parseOpts(list(args), ignore_config_files=False)\n    return paths, opts\n\n\nclass TestConfig(unittest.TestCase):\n    maxDiff = None\n\n    ENVIRONS = (\n        {},\n        {'XDG_CONFIG_HOME': ''},\n        {'XDG_CONFIG_HOME': '.'},\n        {'XDG_CONFIG_HOME': '/some/xdg'},\n        {'appdata': ''},\n        {'appdata': '/some/appdata'},\n        {'XDG_CONFIG_HOME': '/some/xdg', 'appdata': '/some/appdata'},\n    )\n\n    def _for_each_environ(self):\n        for environ in self.ENVIRONS:\n            with self.subTest(environ=environ), set_environ(**environ):\n                yield expected_groups()\n\n    def test_etc_yt_dlp_conf(self):\n        outtmpl = '%(title)s_[%(upload_date>%Y-%m-%d)s]_[%(id)s].%(ext)s'\n        with set_environ():\n            _, opts = parse_with_files({'/etc/yt-dlp.conf': ['-o', outtmpl]})\n        self.assertEqual(opts.outtmpl['default'], outtmpl)\n\n    def test_no_config(self):\n        for groups in self._for_each_environ():\n            paths, _ = parse_with_files({})\n            self.assertEqual(paths, list(itertools.chain.from_iterable(groups.values())))\n\n    def test_each_location(self):\n        for groups in self._for_each_environ():\n            for name, group in groups.items():\n                for index, path in enumerate(group):\n                    paths, opts = parse_with_files({path: ['-o', 'found']})\n                    # The rest of the group is skipped, but the other groups are not\n                    self.assertEqual(paths, list(itertools.chain.from_iterable(\n                        group[:index + 1] if other == name else locations\n                        for other, locations in groups.items())))\n                    self.assertEqual(opts.outtmpl['default'], 'found', f'{path} was not loaded')\n\n    def test_precedence_in_group(self):\n        for groups in self._for_each_environ():\n            for group in groups.values():\n                for index, path in enumerate(group):\n                    _, opts = parse_with_files({p: ['-o', str(p)] for p in group[index:]})\n                    self.assertEqual(opts.outtmpl['default'], str(path))\n\n    def test_precedence_of_groups(self):\n        with set_environ():\n            files = {group[0]: ['-o', name] for name, group in expected_groups().items()}\n            _, opts = parse_with_files(files, ['-o', 'cli'])\n            self.assertEqual(opts.outtmpl['default'], 'cli')\n            for name, path in zip(expected_groups(), tuple(files)):\n                _, opts = parse_with_files(files)\n                self.assertEqual(opts.outtmpl['default'], name)\n                del files[path]\n\n    def test_empty_config_stops_group(self):\n        with set_environ():\n            _, opts = parse_with_files({\n                '/etc/yt-dlp.conf': [],\n                '/etc/yt-dlp/config': ['-o', 'unused'],\n            })\n        self.assertNotEqual(opts.outtmpl.get('default'), 'unused')\n\n    def test_ignore_config(self):\n        with set_environ():\n            groups = expected_groups()\n            paths, _ = parse_with_files({}, ['--ignore-config'])\n            self.assertEqual(paths, [])\n\n            paths, _ = parse_with_files({groups['User'][0]: ['--ignore-config']})\n            self.assertEqual(paths, [*groups['Portable'], *groups['Home'], groups['User'][0]])\n\n            # --ignore-config in system config discards the user config\n            _, opts = parse_with_files({\n                groups['User'][0]: ['-o', 'user'],\n                '/etc/yt-dlp.conf': ['--ignore-config', '-o', 'system'],\n            })\n            self.assertEqual(opts.outtmpl['default'], 'system')\n\n    def test_verbose_output(self):\n        def debug_output(files):\n            with unittest.mock.patch('yt_dlp.options.write_string') as write_string:\n                parse_with_files(files, ['-v'])\n            return ''.join(call.args[0] for call in write_string.call_args_list)\n\n        with set_environ():\n            output = debug_output({})\n            self.assertNotIn('User config', output)\n            self.assertNotIn('System config', output)\n\n            output = debug_output({'/etc/yt-dlp.conf': ['-i']})\n            self.assertIn('System config \"/etc/yt-dlp.conf\": [\\'-i\\']', output)\n\n    def test_real_files(self):\n        with tempfile.TemporaryDirectory() as tmp:\n            for location in ('yt-dlp.conf', 'yt-dlp/config', 'yt-dlp/config.txt'):\n                path = Path(tmp, location)\n                path.parent.mkdir(exist_ok=True)\n                path.write_text('# comment\\n-o \"from file\"\\n')\n                with set_environ(XDG_CONFIG_HOME=tmp, HOME=tmp):\n                    _, opts, _ = parseOpts([], ignore_config_files=False)\n                self.assertEqual(opts.outtmpl['default'], 'from file', location)\n                path.unlink()\n\n    def test_override_ignores_config_files(self):\n        with unittest.mock.patch.object(Config, 'read_file') as read_file:\n            parseOpts([])\n        read_file.assert_not_called()\n\n\nif __name__ == '__main__':\n    unittest.main()\n"
}
~~~

**Result 6**

~~~
Created test/test_config.py. (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. bash

~~~
python -m pytest -q test/test_config.py 2>&1 | grep -v "^  " | tail -40; grep -n "write_string" yt_dlp/options.py; sed -n 140,150p yt_dlp/options.py
~~~

**Result 7**

~~~
exit code 0, 0.9s
E           +  PosixPath('/etc/yt-dlp/config.txt')]

test/test_config.py:104: AssertionError
_____________________ TestConfig.test_precedence_in_group ______________________

self = <test.test_config.TestConfig testMethod=test_precedence_in_group>

>                   self.assertEqual(opts.outtmpl['default'], str(path))
E                   AssertionError: '/home/user/yt-dlp.conf' != '/home/user/.config/yt-dlp/config'
E                   - /home/user/yt-dlp.conf
E                   ?                  ^
E                   + /home/user/.config/yt-dlp/config
E                   ?            ++++++++      ^    ++

test/test_config.py:122: AssertionError
_____________________ TestConfig.test_precedence_of_groups _____________________

self = <test.test_config.TestConfig testMethod=test_precedence_of_groups>

>               self.assertEqual(opts.outtmpl['default'], name)
E               KeyError: 'default'

test/test_config.py:131: KeyError
________________________ TestConfig.test_verbose_output ________________________

self = <test.test_config.TestConfig testMethod=test_verbose_output>

>           self.assertNotIn('User config', output)
E           AssertionError: 'User config' unexpectedly found in "[debug] Override config: ['-v']\n[debug] User config: []\n[debug] System config: []\n"

test/test_config.py:166: AssertionError
=========================== short test summary info ============================
FAILED test/test_config.py::TestConfig::test_each_location - AssertionError: ...
FAILED test/test_config.py::TestConfig::test_etc_yt_dlp_conf - KeyError: 'def...
FAILED test/test_config.py::TestConfig::test_ignore_config - AssertionError: ...
FAILED test/test_config.py::TestConfig::test_no_config - AssertionError: List...
FAILED test/test_config.py::TestConfig::test_precedence_in_group - AssertionE...
FAILED test/test_config.py::TestConfig::test_precedence_of_groups - KeyError:...
FAILED test/test_config.py::TestConfig::test_verbose_output - AssertionError:...
========================= 7 failed, 3 passed in 0.39s ==========================
37:    write_string,
144:            write_string(f'{verbose}\n')
147:                write_string('\n')
        raise
    finally:
        verbose = opts.verbose and f'\n{root}'.replace('\n| ', '\n[debug] ')[1:]
        if verbose:
            write_string(f'{verbose}\n')
        if opts.print_help:
            if verbose:
                write_string('\n')
            root.parser.print_help()
    if opts.print_help:
        sys.exit()

~~~

**Assistant**

~~~
The tests fail for the expected reasons. Now the fix: one rule for every location, where `<dir>.conf` is tried before `<dir>/config[.txt]`, in a fixed order.
~~~

#### 8. edit

~~~
{
 "path": "yt_dlp/options.py",
 "old": "    def _load_from_config_dirs(config_dirs):\n        for config_dir in config_dirs:\n            conf_file_path = os.path.join(config_dir, 'config')\n            conf = Config.read_file(conf_file_path, default=None)\n            if conf is None:\n                conf_file_path += '.txt'\n                conf = Config.read_file(conf_file_path, default=None)\n            if conf is not None:\n                return conf, conf_file_path\n        return None, None\n\n    def _read_user_conf(package_name, default=None):\n        # .config/package_name.conf\n        xdg_config_home = os.getenv('XDG_CONFIG_HOME') or compat_expanduser('~/.config')\n        user_conf_file = os.path.join(xdg_config_home, '%s.conf' % package_name)\n        user_conf = Config.read_file(user_conf_file, default=None)\n        if user_conf is not None:\n            return user_conf, user_conf_file\n\n        # home (~/package_name.conf or ~/package_name.conf.txt)\n        user_conf_file = os.path.join(compat_expanduser('~'), '%s.conf' % package_name)\n        user_conf = Config.read_file(user_conf_file, default=None)\n        if user_conf is None:\n            user_conf_file += '.txt'\n            user_conf = Config.read_file(user_conf_file, default=None)\n        if user_conf is not None:\n            return user_conf, user_conf_file\n\n        # Package config directories (e.g. ~/.config/package_name/package_name.txt)\n        user_conf, user_conf_file = _load_from_config_dirs(get_user_config_dirs(package_name))\n        if user_conf is not None:\n            return user_conf, user_conf_file\n        return default if default is not None else [], None\n\n    def _read_system_conf(package_name, default=None):\n        system_conf, system_conf_file = _load_from_config_dirs(get_system_config_dirs(package_name))\n        if system_conf is not None:\n            return system_conf, system_conf_file\n        return default if default is not None else [], None\n\n    def add_config(label, path=None, func=None):\n        \"\"\" Adds config and returns whether to continue \"\"\"\n        if root.parse_known_args()[0].ignoreconfig:\n            return False\n        elif func:\n            assert path is None\n            args, current_path = func('yt-dlp')\n        else:\n            current_path = os.path.join(path, 'yt-dlp.conf')\n            args = Config.read_file(current_path, default=None)\n        if args is not None:\n            root.append_config(args, current_path, label=label)\n            return True\n        return True\n",
 "new": "    def _config_dir_files(config_dir):\n        \"\"\" Yields the possible config files for a package's config directory, in order of priority \"\"\"\n        parent, name = os.path.split(config_dir)\n        # The directory may be hidden (~/.yt-dlp), but the file beside it is not (~/yt-dlp.conf)\n        conf_file = os.path.join(parent, f'{name.lstrip(\".\")}.conf')\n        yield conf_file\n        if name.startswith('.'):\n            yield f'{conf_file}.txt'\n        yield os.path.join(config_dir, 'config')\n        yield os.path.join(config_dir, 'config.txt')\n\n    def add_config(label, *paths):\n        \"\"\" Adds the first config that exists in paths and returns whether to continue \"\"\"\n        if root.parse_known_args()[0].ignoreconfig:\n            return False\n        for path in paths:\n            args = Config.read_file(path, default=None)\n            if args is not None:\n                root.append_config(args, path, label=label)\n                break\n        return True\n\n    def add_config_from_dirs(label, config_dirs):\n        return add_config(label, *(path for config_dir in config_dirs for path in _config_dir_files(config_dir)))\n"
}
~~~

**Result 8**

~~~
Edited yt_dlp/options.py (1 replacement(s)).
~~~

#### 9. edit

~~~
{
 "path": "yt_dlp/options.py",
 "old": "        yield add_config('Portable', get_executable_path())\n        yield add_config('Home', expand_path(root.parse_known_args()[0].paths.get('home', '')).strip())\n        yield add_config('User', func=_read_user_conf)\n        yield add_config('System', func=_read_system_conf)",
 "new": "        yield add_config('Portable', os.path.join(get_executable_path(), 'yt-dlp.conf'))\n        yield add_config('Home', os.path.join(\n            expand_path(root.parse_known_args()[0].paths.get('home', '')).strip(), 'yt-dlp.conf'))\n        yield add_config_from_dirs('User', get_user_config_dirs('yt-dlp'))\n        yield add_config_from_dirs('System', get_system_config_dirs('yt-dlp'))"
}
~~~

**Result 9**

~~~
Edited yt_dlp/options.py (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "yt_dlp/utils.py",
 "old": "    locations = set()\n\n    # .config (e.g. ~/.config/package_name)\n    xdg_config_home = os.getenv('XDG_CONFIG_HOME') or compat_expanduser('~/.config')\n    config_dir = os.path.join(xdg_config_home, package_name)\n    if os.path.isdir(config_dir):\n        locations.add(config_dir)\n\n    # appdata (%APPDATA%/package_name)\n    appdata_dir = os.getenv('appdata')\n    if appdata_dir:\n        config_dir = os.path.join(appdata_dir, package_name)\n        if os.path.isdir(config_dir):\n            locations.add(config_dir)\n\n    # home (~/.package_name)\n    user_config_directory = os.path.join(compat_expanduser('~'), '.%s' % package_name)\n    if os.path.isdir(user_config_directory):\n        locations.add(user_config_directory)\n\n    return locations\n\n\ndef get_system_config_dirs(package_name):\n    locations = set()\n    # /etc/package_name\n    system_config_directory = os.path.join('/etc', package_name)\n    if os.path.isdir(system_config_directory):\n        locations.add(system_config_directory)\n    return locations",
 "new": "    \"\"\" Yields the user config directories in order of priority. They may not exist \"\"\"\n    # .config (e.g. ~/.config/package_name)\n    xdg_config_home = os.getenv('XDG_CONFIG_HOME') or compat_expanduser('~/.config')\n    yield os.path.join(xdg_config_home, package_name)\n\n    # appdata (%APPDATA%/package_name)\n    appdata_dir = os.getenv('appdata')\n    if appdata_dir:\n        yield os.path.join(appdata_dir, package_name)\n\n    # home (~/.package_name)\n    yield os.path.join(compat_expanduser('~'), f'.{package_name}')\n\n\ndef get_system_config_dirs(package_name):\n    \"\"\" Yields the system config directories in order of priority. They may not exist \"\"\"\n    # /etc/package_name\n    yield os.path.join('/etc', package_name)"
}
~~~

**Result 10**

~~~
Edited yt_dlp/utils.py (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "README.md",
 "old": "    * `${XDG_CONFIG_HOME}/yt-dlp/config` (recommended on Linux/macOS)\n    * `${XDG_CONFIG_HOME}/yt-dlp/config.txt`\n    * `${XDG_CONFIG_HOME}/yt-dlp.conf`\n    * `${APPDATA}/yt-dlp/config` (recommended on Windows)",
 "new": "    * `${XDG_CONFIG_HOME}/yt-dlp.conf`\n    * `${XDG_CONFIG_HOME}/yt-dlp/config` (recommended on Linux/macOS)\n    * `${XDG_CONFIG_HOME}/yt-dlp/config.txt`\n    * `${APPDATA}/yt-dlp.conf`\n    * `${APPDATA}/yt-dlp/config` (recommended on Windows)"
}
~~~

**Result 11**

~~~
Edited README.md (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "test/test_config.py",
 "old": "from yt_dlp.options import create_parser, parseOpts",
 "new": "from yt_dlp.options import parseOpts"
}
~~~

**Result 12**

~~~
Edited test/test_config.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. bash

~~~
grep -n compat_expanduser yt_dlp/options.py; python -m flake8 yt_dlp/options.py yt_dlp/utils.py test/test_config.py 2>&1 | head; git stash list
~~~

**Result 13**

~~~
exit code 0, 0.2s
11:from .compat import compat_expanduser
/usr/local/bin/python: No module named flake8

~~~

**Assistant**

~~~
The `compat_expanduser` import in `options.py` is now unused, so I'll remove it. Then I'll run the tests, plus an end-to-end check with a temporary `/etc/yt-dlp.conf`.
~~~

#### 14. edit

~~~
{
 "path": "yt_dlp/options.py",
 "old": "from .compat import compat_expanduser\n",
 "new": ""
}
~~~

**Result 14**

~~~
Edited yt_dlp/options.py (1 replacement(s)).
~~~

#### 15. bash

~~~
python -m pytest -q test/test_config.py test/test_plugins.py test/test_utils.py test/test_execution.py test/test_verbose_output.py test/test_YoutubeDL.py test/test_netrc.py test/test_cookies.py test/test_postprocessors.py 2>&1 | tail -12
printf '%s\n' '-o "%(title)s_[%(upload_date>%Y-%m-%d)s]_[%(id)s].%(ext)s"' > /etc/yt-dlp.conf
python -m yt_dlp -v 2>&1 | head -4; rm /etc/yt-dlp.conf
git diff; git status --short
~~~

**Result 15**

~~~
exit code 0, 24.0s
test/test_utils.py: 57 warnings
  /testbed/yt_dlp/utils.py:1890: DeprecationWarning: datetime.datetime.utcnow() is deprecated and scheduled for removal in a future version. Use timezone-aware objects to represent datetimes in UTC: datetime.datetime.now(datetime.UTC).
    today = datetime_round(datetime.datetime.utcnow(), precision)

test/test_utils.py: 26 warnings
  /testbed/yt_dlp/utils.py:1954: DeprecationWarning: datetime.datetime.utcfromtimestamp() is deprecated and scheduled for removal in a future version. Use timezone-aware objects to represent datetimes in UTC: datetime.datetime.fromtimestamp(timestamp, datetime.UTC).
    return datetime.datetime.utcfromtimestamp(roundto(timestamp, unit_seconds[precision]))

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED test/test_config.py::TestConfig::test_each_location - AssertionError: ...
================= 1 failed, 220 passed, 83 warnings in 23.00s ==================
[debug] Command-line config: ['-v']
[debug] System config "/etc/yt-dlp.conf": ['-o', '%(title)s_[%(upload_date>%Y-%m-%d)s]_[%(id)s].%(ext)s']
[debug] Encodings: locale UTF-8, fs utf-8, pref UTF-8, out utf-8 (No ANSI), error utf-8 (No ANSI), screen utf-8 (No ANSI)
[debug] yt-dlp version 2023.01.02 [d83b0ad80] (source)
diff --git a/README.md b/README.md
index 927a52636..76b3f2662 100644
--- a/README.md
+++ b/README.md
@@ -1119,9 +1119,10 @@ # CONFIGURATION
     * `yt-dlp.conf` in the home path given by `-P`
     * If `-P` is not given, the current directory is searched
 1. **User Configuration**:
+    * `${XDG_CONFIG_HOME}/yt-dlp.conf`
     * `${XDG_CONFIG_HOME}/yt-dlp/config` (recommended on Linux/macOS)
     * `${XDG_CONFIG_HOME}/yt-dlp/config.txt`
-    * `${XDG_CONFIG_HOME}/yt-dlp.conf`
+    * `${APPDATA}/yt-dlp.conf`
     * `${APPDATA}/yt-dlp/config` (recommended on Windows)
     * `${APPDATA}/yt-dlp/config.txt`
     * `~/yt-dlp.conf`
diff --git a/yt_dlp/options.py b/yt_dlp/options.py
index 83e851b19..8d63f973c 100644
--- a/yt_dlp/options.py
+++ b/yt_dlp/options.py
@@ -8,7 +8,6 @@
 import string
 import sys

-from .compat import compat_expanduser
 from .cookies import SUPPORTED_BROWSERS, SUPPORTED_KEYRINGS
 from .downloader.external import list_external_downloaders
 from .postprocessor import (
@@ -44,67 +43,38 @@ def parseOpts(overrideArguments=None, ignore_config_files='if_override'):
     if ignore_config_files == 'if_override':
         ignore_config_files = overrideArguments is not None

-    def _load_from_config_dirs(config_dirs):
-        for config_dir in config_dirs:
-            conf_file_path = os.path.join(config_dir, 'config')
-            conf = Config.read_file(conf_file_path, default=None)
-            if conf is None:
-                conf_file_path += '.txt'
-                conf = Config.read_file(conf_file_path, default=None)
-            if conf is not None:
-                return conf, conf_file_path
-        return None, None
+    def _config_dir_files(config_dir):
+        """ Yields the possible config files for a package's config directory, in order of priority """
+        parent, name = os.path.split(config_dir)
+        # The directory may be hidden (~/.yt-dlp), but the file beside it is not (~/yt-dlp.conf)
+        conf_file = os.path.join(parent, f'{name.lstrip(".")}.conf')
+        yield conf_file
+        if name.startswith('.'):
+            yield f'{conf_file}.txt'
+        yield os.path.join(config_dir, 'config')
+        yield os.path.join(config_dir, 'config.txt')

-    def _read_user_conf(package_name, default=None):
-        # .config/package_name.conf
-        xdg_config_home = os.getenv('XDG_CONFIG_HOME') or compat_expanduser('~/.config')
-        user_conf_file = os.path.join(xdg_config_home, '%s.conf' % package_name)
-        user_conf = Config.read_file(user_conf_file, default=None)
-        if user_conf is not None:
-            return user_conf, user_conf_file
-
-        # home (~/package_name.conf or ~/package_name.conf.txt)
-        user_conf_file = os.path.join(compat_expanduser('~'), '%s.conf' % package_name)
-        user_conf = Config.read_file(user_conf_file, default=None)
-        if user_conf is None:
-            user_conf_file += '.txt'
-            user_conf = Config.read_file(user_conf_file, default=None)
-        if user_conf is not None:
-            return user_conf, user_conf_file
-
-        # Package config directories (e.g. ~/.config/package_name/package_name.txt)
-        user_conf, user_conf_file = _load_from_config_dirs(get_user_config_dirs(package_name))
-        if user_conf is not None:
-            return user_conf, user_conf_file
-        return default if default is not None else [], None
-
-    def _read_system_conf(package_name, default=None):
-        system_conf, system_conf_file = _load_from_config_dirs(get_system_config_dirs(package_name))
-        if system_conf is not None:
-            return system_conf, system_conf_file
-        return default if default is not None else [], None
-
-    def add_config(label, path=None, func=None):
-        """ Adds config and returns whether to continue """
+    def add_config(label, *paths):
+        """ Adds the first config that exists in paths and returns whether to continue """
         if root.parse_known_args()[0].ignoreconfig:
             return False
-        elif func:
-            assert path is None
-            args, current_path = func('yt-dlp')
-        else:
-            current_path = os.path.join(path, 'yt-dlp.conf')
-            args = Config.read_file(current_path, default=None)
-        if args is not None:
-            root.append_config(args, current_path, label=label)
-            return True
+        for path in paths:
+            args = Config.read_file(path, default=None)
+            if args is not None:
+                root.append_config(args, path, label=label)
+                break
         return True

+    def add_config_from_dirs(label, config_dirs):
+        return add_config(label, *(path for config_dir in config_dirs for path in _config_dir_files(config_dir)))
+
     def load_configs():
         yield not ignore_config_files
-        yield add_config('Portable', get_executable_path())
-        yield add_config('Home', expand_path(root.parse_known_args()[0].paths.get('home', '')).strip())
-        yield add_config('User', func=_read_user_conf)
-        yield add_config('System', func=_read_system_conf)
+        yield add_config('Portable', os.path.join(get_executable_path(), 'yt-dlp.conf'))
+        yield add_config('Home', os.path.join(
+            expand_path(root.parse_known_args()[0].paths.get('home', '')).strip(), 'yt-dlp.conf'))
+        yield add_config_from_dirs('User', get_user_config_dirs('yt-dlp'))
+        yield add_config_from_dirs('System', get_system_config_dirs('yt-dlp'))

     opts = optparse.Values({'verbose': True, 'print_help': False})
     try:
diff --git a/yt_dlp/utils.py b/yt_dlp/utils.py
index 0180954ef..c141513aa 100644
--- a/yt_dlp/utils.py
+++ b/yt_dlp/utils.py
@@ -5387,36 +5387,24 @@ def get_executable_path():


 def get_user_config_dirs(package_name):
-    locations = set()
-
+    """ Yields the user config directories in order of priority. They may not exist """
     # .config (e.g. ~/.config/package_name)
     xdg_config_home = os.getenv('XDG_CONFIG_HOME') or compat_expanduser('~/.config')
-    config_dir = os.path.join(xdg_config_home, package_name)
-    if os.path.isdir(config_dir):
-        locations.add(config_dir)
+    yield os.path.join(xdg_config_home, package_name)

     # appdata (%APPDATA%/package_name)
     appdata_dir = os.getenv('appdata')
     if appdata_dir:
-        config_dir = os.path.join(appdata_dir, package_name)
-        if os.path.isdir(config_dir):
-            locations.add(config_dir)
+        yield os.path.join(appdata_dir, package_name)

     # home (~/.package_name)
-    user_config_directory = os.path.join(compat_expanduser('~'), '.%s' % package_name)
-    if os.path.isdir(user_config_directory):
-        locations.add(user_config_directory)
-
-    return locations
+    yield os.path.join(compat_expanduser('~'), f'.{package_name}')


 def get_system_config_dirs(package_name):
-    locations = set()
+    """ Yields the system config directories in order of priority. They may not exist """
     # /etc/package_name
-    system_config_directory = os.path.join('/etc', package_name)
-    if os.path.isdir(system_config_directory):
-        locations.add(system_config_directory)
-    return locations
+    yield os.path.join('/etc', package_name)


 def traverse_obj(
 M README.md
 M yt_dlp/options.py
 M yt_dlp/utils.py
?? test/test_config.py

~~~

**Solver note**

~~~
The real `/etc/yt-dlp.conf` now loads. My test was wrong to expect the failure it did, since `./yt-dlp.conf` counts as both a Home and a User location, so both groups should stop there.


~~~

#### 16. edit

~~~
{
 "path": "test/test_config.py",
 "old": "            for name, group in groups.items():\n                for index, path in enumerate(group):\n                    paths, opts = parse_with_files({path: ['-o', 'found']})\n                    # The rest of the group is skipped, but the other groups are not\n                    self.assertEqual(paths, list(itertools.chain.from_iterable(\n                        group[:index + 1] if other == name else locations\n                        for other, locations in groups.items())))\n                    self.assertEqual(opts.outtmpl['default'], 'found', f'{path} was not loaded')",
 "new": "            for path in itertools.chain.from_iterable(groups.values()):\n                paths, opts = parse_with_files({path: ['-o', 'found']})\n                # The rest of the group is skipped, but the other groups are not\n                self.assertEqual(paths, list(itertools.chain.from_iterable(\n                    group[:group.index(path) + 1] if path in group else group\n                    for group in groups.values())))\n                self.assertEqual(opts.outtmpl['default'], 'found', f'{path} was not loaded')"
}
~~~

**Result 16**

~~~
Edited test/test_config.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. bash

~~~
python -m pytest -q test/test_config.py test/test_plugins.py 2>&1 | tail -4; python test/test_config.py 2>&1 | tail -3; ls /etc/yt-dlp* 2>&1; git status --short
~~~

**Result 17**

~~~
exit code 0, 1.6s
test/test_config.py ..........                                           [ 71%]
test/test_plugins.py ....                                                [100%]

============================== 14 passed in 0.52s ==============================
Ran 10 tests in 0.378s

OK
ls: cannot access '/etc/yt-dlp*': No such file or directory
 M README.md
 M yt_dlp/options.py
 M yt_dlp/utils.py
?? test/test_config.py

~~~

**Assistant**

~~~
`/etc/yt-dlp.conf` is loaded again, so the reporter's output template works from there. With that template in a real `/etc/yt-dlp.conf`, `yt-dlp -v` now shows it as the system config. The new tests pass, as do the related existing test files I ran; I didn't run the whole suite.

**Cause:** the date template itself was fine. The plugin rewrite in 2023.01.02 (`8e40b9d1e`) stopped reading `/etc/yt-dlp.conf` and only looked for `/etc/yt-dlp/config` and `config.txt`.

**Fix (`yt_dlp/options.py`, `yt_dlp/utils.py`):**
- **One rule everywhere:** each config location now tries `yt-dlp.conf` first, then `yt-dlp/config`, then `yt-dlp/config.txt`. In the home folder that means `~/yt-dlp.conf`, `~/yt-dlp.conf.txt`, then the files in `~/.yt-dlp/`.
- **Fixed order:** user config folders are now checked in the order `XDG_CONFIG_HOME`, `APPDATA`, home. Before, the order could change between runs, so which file won could too.
- **Cleaner debug output:** the misleading `User config: []` and `System config: []` lines no longer appear when no such file exists.

**Behaviour to know about:**
- **Both files under `${XDG_CONFIG_HOME}`:** if `yt-dlp.conf` and `yt-dlp/config` both exist, `yt-dlp.conf` wins. 2023.01.02 already does this and it matches the other locations, but older releases and the README had it the other way round. I updated the README.
- **Files in the home folder:** `~/yt-dlp.conf` no longer overrides `${XDG_CONFIG_HOME}/yt-dlp/config` or the `APPDATA` files. That restores the order from before 2023.01.02.
- **New location:** `${APPDATA}/yt-dlp.conf` is now also read, and I added it to the README.

The tests are in a new file, `test/test_config.py`. They cover the issue's case, every location and its priority, `--ignore-config` and the debug output.
~~~

Session completed.
