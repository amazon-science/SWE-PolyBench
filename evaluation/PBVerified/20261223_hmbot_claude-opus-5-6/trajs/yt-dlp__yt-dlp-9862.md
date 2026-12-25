# yt-dlp__yt-dlp-9862

Local evaluation result: resolved.

Submitted patch SHA-256: `9eb8f5c3081a310701de8e012514c87bc33bf1a4f82f2a3b1f55f4c80a59dfa7`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; grep -rn "_default_format_spec\|default_format_spec" --include=*.py . ; grep -n "simulate" -r yt_dlp/*.py README.md test/*.py devscripts | head -80
~~~

**Result 1**

~~~
exit code 0, 0.3s
39bc699d2 Release 2024.07.07
b337d2989 [cleanup] Misc (#10383)
f0f867f00 [ie/jiosaavn:playlist] Support featured playlists (#10382)
./yt_dlp/YoutubeDL.py:2193:    def _default_format_spec(self, info_dict, download=True):
./yt_dlp/YoutubeDL.py:2962:                req_format = self._default_format_spec(info_dict, download=download)
./test/test_YoutubeDL.py:523:    def test_default_format_spec(self):
./test/test_YoutubeDL.py:525:        self.assertEqual(ydl._default_format_spec({}), 'bestvideo*+bestaudio/best')
./test/test_YoutubeDL.py:528:        self.assertEqual(ydl._default_format_spec({'is_live': True}), 'best/bestvideo+bestaudio')
./test/test_YoutubeDL.py:531:        self.assertEqual(ydl._default_format_spec({'is_live': True}), 'bestvideo*+bestaudio/best')
./test/test_YoutubeDL.py:534:        self.assertEqual(ydl._default_format_spec({}), 'best/bestvideo+bestaudio')
./test/test_YoutubeDL.py:537:        self.assertEqual(ydl._default_format_spec({}, download=False), 'bestvideo*+bestaudio/best')
./test/test_YoutubeDL.py:538:        self.assertEqual(ydl._default_format_spec({'is_live': True}), 'best/bestvideo+bestaudio')
yt_dlp/YoutubeDL.py:238:                       of 'skip_download' or 'simulate'.
yt_dlp/YoutubeDL.py:239:    simulate:          Do not download the video files. If unset (or None),
yt_dlp/YoutubeDL.py:240:                       simulate only if listsubtitles, listformats or list_thumbnails is used
yt_dlp/YoutubeDL.py:520:    mark_watched:      Mark videos watched (even with --simulate). Only for YouTube
yt_dlp/YoutubeDL.py:757:        if self.params.get('simulate') is None and any((
yt_dlp/YoutubeDL.py:762:            self.params['simulate'] = 'list_only'
yt_dlp/YoutubeDL.py:969:        if not self.params.get('consoletitle') or self.params.get('simulate'):
yt_dlp/YoutubeDL.py:974:        if not self.params.get('consoletitle') or self.params.get('simulate'):
yt_dlp/YoutubeDL.py:1998:        if write_playlist_files and not self.params.get('simulate'):
yt_dlp/YoutubeDL.py:2194:        download = download and not self.params.get('simulate')
yt_dlp/YoutubeDL.py:2933:        list_only = self.params.get('simulate') == 'list_only'
yt_dlp/YoutubeDL.py:3251:        if self.params.get('simulate'):
yt_dlp/__init__.py:808:        'simulate': (print_only or any_getting or None) if opts.simulate is None else opts.simulate,
yt_dlp/options.py:440:        help='Mark videos watched (even with --simulate)')
yt_dlp/options.py:848:        help='List available formats of each video. Simulate unless --no-simulate is used')
yt_dlp/options.py:897:        help='List available subtitles of each video. Simulate unless --no-simulate is used')
yt_dlp/options.py:1143:        '-s', '--simulate',
yt_dlp/options.py:1144:        action='store_true', dest='simulate', default=None,
yt_dlp/options.py:1147:        '--no-simulate',
yt_dlp/options.py:1148:        action='store_false', dest='simulate',
yt_dlp/options.py:1170:            'Implies --quiet. Implies --simulate unless --no-simulate or later stages of WHEN are used. '
yt_dlp/options.py:1214:            'Quiet, but print JSON information for each video. Simulate unless --no-simulate is used. '
yt_dlp/options.py:1220:            'Quiet, but print JSON information for each url or infojson passed. Simulate unless --no-simulate is used. '
yt_dlp/options.py:1521:        help='List available thumbnails of each video. Simulate unless --no-simulate is used')
README.md:364:    --mark-watched                  Mark videos watched (even with --simulate)
README.md:695:                                    Simulate unless --no-simulate is used
README.md:711:    -s, --simulate                  Do not download the video and do not write
README.md:713:    --no-simulate                   Download the video even if printing/listing
README.md:728:                                    Implies --quiet. Implies --simulate unless
README.md:729:                                    --no-simulate or later stages of WHEN are
README.md:738:                                    video. Simulate unless --no-simulate is
README.md:743:                                    --no-simulate is used. If the URL refers to
README.md:829:                                    Simulate unless --no-simulate is used
README.md:843:                                    Simulate unless --no-simulate is used
README.md:2284:    --print-json                     -j --no-simulate
test/test_YoutubeDL.py:524:        ydl = YDL({'simulate': True})
test/test_YoutubeDL.py:530:        ydl = YDL({'simulate': True})
test/test_YoutubeDL.py:562:            params.setdefault('simulate', True)
test/test_YoutubeDL.py:941:            ydl = YDL({'match_filter': filter_, 'simulate': True})

~~~

#### 2. bash

~~~
cd /testbed; grep -n "_default_format_spec" -A28 yt_dlp/YoutubeDL.py; grep -n "can_merge\|FFmpegMergerPP" -r yt_dlp test; grep -n "default_format_spec" -B5 -A45 test/test_YoutubeDL.py; git log --oneline -S_default_format_spec -- yt_dlp/YoutubeDL.py test/test_YoutubeDL.py; grep -n "ffmpeg is not\|bestvideo\*+bestaudio\|differ.*youtube-dl\|bv\*+ba/b\|prefer-ffmpeg\|compat-options" README.md
~~~

**Result 2**

~~~
exit code 0, 0.4s
2193:    def _default_format_spec(self, info_dict, download=True):
2194-        download = download and not self.params.get('simulate')
2195-        prefer_best = download and (
2196-            self.params['outtmpl']['default'] == '-'
2197-            or info_dict.get('is_live') and not self.params.get('live_from_start'))
2198-
2199-        def can_merge():
2200-            merger = FFmpegMergerPP(self)
2201-            return merger.available and merger.can_merge()
2202-
2203-        if not prefer_best and download and not can_merge():
2204-            prefer_best = True
2205-            formats = self._get_formats(info_dict)
2206-            evaluate_formats = lambda spec: self._select_formats(formats, self.build_format_selector(spec))
2207-            if evaluate_formats('b/bv+ba') != evaluate_formats('bv*+ba/b'):
2208-                self.report_warning('ffmpeg not found. The downloaded format may not be the best available. '
2209-                                    'Installing ffmpeg is strongly recommended: https://github.com/yt-dlp/yt-dlp#dependencies')
2210-
2211-        compat = (self.params.get('allow_multiple_audio_streams')
2212-                  or 'format-spec' in self.params['compat_opts'])
2213-
2214-        return ('best/bestvideo+bestaudio' if prefer_best
2215-                else 'bestvideo+bestaudio/best' if compat
2216-                else 'bestvideo*+bestaudio/best')
2217-
2218-    def build_format_selector(self, format_spec):
2219-        def syntax_error(note, start):
2220-            message = (
2221-                'Invalid format specification: '
--
2962:                req_format = self._default_format_spec(info_dict, download=download)
2963-                self.write_debug(f'Default format spec: {req_format}')
2964-                format_selector = self.build_format_selector(req_format)
2965-
2966-            formats_to_download = self._select_formats(formats, format_selector)
2967-            if interactive_format_selection and not formats_to_download:
2968-                self.report_error('Requested format is not available', tb=False, is_error=False)
2969-                continue
2970-            break
2971-
2972-        if not formats_to_download:
2973-            if not self.params.get('ignore_no_formats_error'):
2974-                raise ExtractorError(
2975-                    'Requested format is not available. Use --list-formats for a list of available formats',
2976-                    expected=True, video_id=info_dict['id'], ie=info_dict['extractor'])
2977-            self.report_warning('Requested format is not available')
2978-            # Process what we can, even without any available formats.
2979-            formats_to_download = [{}]
2980-
2981-        requested_ranges = tuple(self.params.get('download_ranges', lambda *_: [{}])(info_dict, self))
2982-        best_format, downloaded_formats = formats_to_download[-1], []
2983-        if download:
2984-            if best_format and requested_ranges:
2985-                def to_screen(*msg):
2986-                    self.to_screen(f'[info] {info_dict["id"]}: {" ".join(", ".join(variadic(m)) for m in msg)}')
2987-
2988-                to_screen(f'Downloading {len(formats_to_download)} format(s):',
2989-                          (f['format_id'] for f in formats_to_download))
2990-                if requested_ranges != ({}, ):
yt_dlp/__init__.py:26:    FFmpegMergerPP,
yt_dlp/__init__.py:239:                   r'({0})(/({0}))*'.format('|'.join(map(re.escape, FFmpegMergerPP.SUPPORTED_EXTS))))
yt_dlp/postprocessor/__init__.py:17:    FFmpegMergerPP,
yt_dlp/postprocessor/ffmpeg.py:821:class FFmpegMergerPP(FFmpegPostProcessor):
yt_dlp/postprocessor/ffmpeg.py:844:    def can_merge(self):
yt_dlp/downloader/external.py:470:    def can_merge_formats(cls, info_dict, params):
yt_dlp/downloader/__init__.py:12:    if set(downloaders) == {FFmpegFD} and FFmpegFD.can_merge_formats(info_copy, params):
yt_dlp/downloader/__init__.py:100:        if info_dict['to_stdout'] and FFmpegFD.can_merge_formats(info_dict, params):
yt_dlp/options.py:16:    FFmpegMergerPP,
yt_dlp/options.py:863:            f'(currently supported: {", ".join(sorted(FFmpegMergerPP.SUPPORTED_EXTS))})'))
yt_dlp/YoutubeDL.py:57:    FFmpegMergerPP,
yt_dlp/YoutubeDL.py:2199:        def can_merge():
yt_dlp/YoutubeDL.py:2200:            merger = FFmpegMergerPP(self)
yt_dlp/YoutubeDL.py:2201:            return merger.available and merger.can_merge()
yt_dlp/YoutubeDL.py:2203:        if not prefer_best and download and not can_merge():
yt_dlp/YoutubeDL.py:3415:                    merger = FFmpegMergerPP(self)
yt_dlp/YoutubeDL.py:3442:                            reason = ('using a downloader other than ffmpeg' if FFmpegFD.can_merge_formats(info_dict, self.params)
518-        ydl = YDL({'format': 'best[height<40]'})
519-        with contextlib.suppress(ExtractorError):
520-            ydl.process_ie_result(info_dict)
521-        self.assertEqual(ydl.downloaded_info_dicts, [])
522-
523:    def test_default_format_spec(self):
524-        ydl = YDL({'simulate': True})
525:        self.assertEqual(ydl._default_format_spec({}), 'bestvideo*+bestaudio/best')
526-
527-        ydl = YDL({})
528:        self.assertEqual(ydl._default_format_spec({'is_live': True}), 'best/bestvideo+bestaudio')
529-
530-        ydl = YDL({'simulate': True})
531:        self.assertEqual(ydl._default_format_spec({'is_live': True}), 'bestvideo*+bestaudio/best')
532-
533-        ydl = YDL({'outtmpl': '-'})
534:        self.assertEqual(ydl._default_format_spec({}), 'best/bestvideo+bestaudio')
535-
536-        ydl = YDL({})
537:        self.assertEqual(ydl._default_format_spec({}, download=False), 'bestvideo*+bestaudio/best')
538:        self.assertEqual(ydl._default_format_spec({'is_live': True}), 'best/bestvideo+bestaudio')
539-
540-
541-class TestYoutubeDL(unittest.TestCase):
542-    def test_subtitles(self):
543-        def s_formats(lang, autocaption=False):
544-            return [{
545
...[1212 characters omitted]...
        result = get_info({'writesubtitles': True})
573-        subs = result['requested_subtitles']
574-        self.assertTrue(subs)
575-        self.assertEqual(set(subs.keys()), {'en'})
576-        self.assertTrue(subs['en'].get('data') is None)
577-        self.assertEqual(subs['en']['ext'], 'ass')
578-
579-        result = get_info({'writesubtitles': True, 'subtitlesformat': 'foo/srt'})
580-        subs = result['requested_subtitles']
581-        self.assertEqual(subs['en']['ext'], 'srt')
582-
583-        result = get_info({'writesubtitles': True, 'subtitleslangs': ['es', 'fr', 'it']})
7a5c1cfe9 Completely change project name to yt-dlp (#85)
af0f74288 [YoutubeDL] Improve _default_format_spec (closes #14461)
0017d9ad6 [YoutubeDL] Improve default format specification (closes #13704)
372:    --compat-options OPTS           Options that can help keep compatibility
1427:This is generally equivalent to using `-f bestvideo*+bestaudio/best`. However, if multiple audiostreams is enabled (`--audio-multistreams`), the default format changes to `-f bestvideo+bestaudio/best`. Similarly, if ffmpeg is unavailable, or if you use yt-dlp to stream to `stdout` (`-o -`), the default becomes `-f best/bestvideo+bestaudio`.
1429:**Deprecation warning**: Latest versions of yt-dlp can stream multiple formats to the stdout simultaneously using ffmpeg. So, in future versions, the default for this will be set to `-f bv*+ba/b` similar to normal downloads. If you want to preserve the `-f b/bv+ba` setting, it is recommended to explicitly specify it in the configuration options.
1571:$ yt-dlp -f "bv*+ba/b"
1605:$ yt-dlp -f "bv*[ext=mp4]+ba[ext=m4a]/b[ext=mp4] / bv*+ba/b"
1644:$ yt-dlp -f "(bv*+ba/b)[protocol^=http][protocol!*=dash] / (bv*+ba/b)"
1654:$ yt-dlp -f "(bv*[vcodec~='^((he|a)vc|h26[45])']+ba) / (bv*+ba/b)"
2191:Some of yt-dlp's default options are different from that of youtube-dl and youtube-dlc:
2196:* yt-dlp stores config files in slightly different locations to youtube-dl. See [CONFIGURATION](#configuration) for a list of correct locations
2197:* The default [output template](#output-template) is `%(title)s [%(id)s].%(ext)s`. There is no real reason for this change. This was changed before yt-dlp was ever made public and now there are no plans to change it back to `%(title)s-%(id)s.%(ext)s`. Instead, you may use `--compat-options filename`
2198:* The default [format sorting](#sorting-formats) is different from youtube-dl and prefers higher resolution and better codecs rather than higher bitrates. You can use the `--format-sort` option to change this to any order you prefer, or use `--compat-options format-sort` to use youtube-dl's sorting order
2199:* The default format selector is `bv*+ba/b`. This means that if a combined video + audio format that is better than the best video-only format is found, the former will be preferred. Use `-f bv+ba/b` or `--compat-options format-spec` to revert this
2200:* Unlike youtube-dlc, yt-dlp does not allow merging multiple audio/video streams into one file by default (since this conflicts with the use of `-f bv*+ba`). If needed, this feature must be enabled using `--audio-multistreams` and `--video-multistreams`. You can also use `--compat-options multistreams` to enable both
2201:* `--no-abort-on-error` is enabled by default. Use `--abort-on-error` or `--compat-options abort-on-error` to abort on errors instead
2202:* When writing metadata files such as thumbnails, description or infojson, the same information (if available) is also written for playlists. Use `--no-write-playlist-metafiles` or `--compat-options no-playlist-metafiles` to not write these files
2203:* `--add-metadata` attaches the `infojson` to `mkv` files in addition to writing the metadata when used with `--write-info-json`. Use `--no-embed-info-json` or `--compat-options no-attach-info-json` to revert this
2204:* Some metadata are embedded into different fields when using `--add-metadata` as compared to youtube-dl. Most notably, `comment` field contains the `webpage_url` and `synopsis` contains the `description`. You can [use `--parse-metadata`](#modifying-metadata) to modify this to your liking or use `--compat-options embed-metadata` to revert this
2205:* `playlist_index` behaves differently when used with options like `--playlist-reverse` and `--playlist-items`. See [#302](https://github.com/yt-dlp/yt-dlp/issues/302) for details. You can use `--compat-options playlist-index` if you want to keep the earlier behavior
2206:* The output of `-F` is listed in a new format. Use `--compat-options list-formats` to revert this
2207:* Live chats (if available) are considered as subtitles. Use `--sub-langs all,-live_chat` to download all subtitles except live chat. You can also use `--compat-options no-live-chat` to prevent any live chat/danmaku from downloading
2208:* YouTube channel URLs download all uploads of the channel. To download only the videos in a specific tab, pass the tab's URL. If the channel does not show the requested tab, an error will be raised. Also, `/live` URLs raise an error if there are no live videos instead of silently downloading the entire channel. You may use `--compat-options no-youtube-channel-redirect` to revert all these redirections
2209:* Unavailable videos are also listed for YouTube playlists. Use `--compat-options no-youtube-unavailable-videos` to remove this
2210:* The upload dates extracted from YouTube are in UTC [when available](https://github.com/yt-dlp/yt-dlp/blob/89e4d86171c7b7c997c77d4714542e0383bf0db0/yt_dlp/extractor/youtube.py#L3898-L3900). Use `--compat-options no-youtube-prefer-utc-upload-date` to prefer the non-UTC upload date.
2211:* If `ffmpeg` is used as the downloader, the downloading and merging of formats happen in a single step when possible. Use `--compat-options no-direct-merge` to revert this
2212:* Thumbnail embedding in `mp4` is done with mutagen if possible. Use `--compat-options embed-thumbnail-atomicparsley` to force the use of AtomicParsley instead
2213:* Some internal metadata such as filenames are removed by default from the infojson. Use `--no-clean-infojson` or `--compat-options no-clean-infojson` to revert this
2214:* When `--embed-subs` and `--write-subs` are used together, the subtitles are written to disk and also embedded in the media file. You can use just `--embed-subs` to embed the subs and automatically delete the separate file. See [#630 (comment)](https://github.com/yt-dlp/yt-dlp/issues/630#issuecomment-893659460) for more info. `--compat-options no-keep-subs` can be used to revert this
2215:* `certifi` will be used for SSL root certificates, if installed. If you want to use system certificates (e.g. self-signed), use `--compat-options no-certifi`
2216:* yt-dlp's sanitization of invalid characters in filenames is different/smarter than in youtube-dl. You can use `--compat-options filename-sanitization` to revert to youtube-dl's behavior
2217:* ~~yt-dlp tries to parse the external downloader outputs into the standard progress output if possible (Currently implemented: [aria2c](https://github.com/yt-dlp/yt-dlp/issues/5931)). You can use `--compat-options no-external-downloader-progress` to get the downloader output as-is~~
2218:* yt-dlp versions between 2021.09.01 and 2023.01.02 applies `--match-filter` to nested playlists. This was an unintentional side-effect of [8f18ac](https://github.com/yt-dlp/yt-dlp/commit/8f18aca8717bb0dd49054555af8d386e5eda3a88) and is fixed in [d7b460](https://github.com/yt-dlp/yt-dlp/commit/d7b460d0e5fc710950582baed2e3fc616ed98a80). Use `--compat-options playlist-match-filter` to revert this
2219:* yt-dlp versions between 2021.11.10 and 2023.06.21 estimated `filesize_approx` values for fragmented/manifest formats. This was added for convenience in [f2fe69](https://github.com/yt-dlp/yt-dlp/commit/f2fe69c7b0d208bdb1f6292b4ae92bc1e1a7444a), but was reverted in [0dff8e](https://github.com/yt-dlp/yt-dlp/commit/0dff8e4d1e6e9fb938f4256ea9af7d81f42fd54f) due to the potentially extreme inaccuracy of the estimated values. Use `--compat-options manifest-filesize-approx` to keep extracting the estimated values
2220:* yt-dlp uses modern http client backends such as `requests`. Use `--compat-options prefer-legacy-http-handler` to prefer the legacy http handler (`urllib`) to be used for standard http requests.
2225:* `--compat-options all`: Use all compat options (**Do NOT use this!**)
2226:* `--compat-options youtube-dl`: Same as `--compat-options all,-multistreams,-playlist-match-filter,-manifest-filesize-approx,-allow-unsafe-ext`
2227:* `--compat-options youtube-dlc`: Same as `--compat-options all,-no-live-chat,-no-youtube-channel-redirect,-playlist-match-filter,-manifest-filesize-approx,-allow-unsafe-ext`
2228:* `--compat-options 2021`: Same as `--compat-options 2022,no-certifi,filename-sanitization,no-youtube-prefer-utc-upload-date`
2229:* `--compat-options 2022`: Same as `--compat-options 2023,playlist-match-filter,no-external-downloader-progress,prefer-legacy-http-handler,manifest-filesize-approx`
2230:* `--compat-options 2023`: Currently does nothing. Use this to enable all future compat options
2234:* `--compat-options allow-unsafe-ext`: Allow files with any extension (including unsafe ones) to be downloaded ([GHSA-79w7-vh3h-8g4j](<https://github.com/yt-dlp/yt-dlp/security/advisories/GHSA-79w7-vh3h-8g4j>))
2290:    --hls-prefer-ffmpeg              --downloader "m3u8:ffmpeg"
2291:    --list-formats-old               --compat-options list-formats (Alias: --no-list-formats-as-table)
2292:    --list-formats-as-table          --compat-options -list-formats [Default] (Alias: --no-list-formats-old)
2347:    --prefer-avconv                  avconv is not officially supported by yt-dlp (Alias: --no-prefer-ffmpeg)
2348:    --prefer-ffmpeg                  Default (Alias: --no-prefer-avconv)
2355:    --compat-options seperate-video-versions  No longer needed
2356:    --compat-options no-youtube-prefer-utc-upload-date  No longer supported

~~~

#### 3. bash

~~~
cd /testbed; which ffmpeg ffprobe; sed -n 1,50p test/test_YoutubeDL.py; sed -n 2925,2965p yt_dlp/YoutubeDL.py; sed -n 1418,1432p README.md; sed -n 821,860p yt_dlp/postprocessor/ffmpeg.py; grep -n "def available" -B2 -A3 yt_dlp/postprocessor/ffmpeg.py; grep -rn "import patch\|mock" test/*.py | head; grep -rn "download=False" yt_dlp/*.py yt_dlp/*/common.py| head -20; python -m pytest -q test/test_YoutubeDL.py 2>&1 | tail -8
~~~

**Result 3**

~~~
exit code 0, 3.5s
#!/usr/bin/env python3

# Allow direct execution
import os
import sys
import unittest

sys.path.insert(0, os.path.dirname(os.path.dirname(os.path.abspath(__file__))))


import contextlib
import copy
import json

from test.helper import FakeYDL, assertRegexpMatches, try_rm
from yt_dlp import YoutubeDL
from yt_dlp.compat import compat_os_name
from yt_dlp.extractor import YoutubeIE
from yt_dlp.extractor.common import InfoExtractor
from yt_dlp.postprocessor.common import PostProcessor
from yt_dlp.utils import (
    ExtractorError,
    LazyList,
    OnDemandPagedList,
    int_or_none,
    match_filter_func,
)
from yt_dlp.utils.traversal import traverse_obj

TEST_URL = 'http://localhost/sample.mp4'


class YDL(FakeYDL):
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self.downloaded_info_dicts = []
        self.msgs = []

    def process_info(self, info_dict):
        self.downloaded_info_dicts.append(info_dict.copy())

    def to_screen(self, msg, *args, **kwargs):
        self.msgs.append(msg)

    def dl(self, *args, **kwargs):
        assert False, 'Downloader must not be invoked for test_YoutubeDL'


def _make_result(formats, **kwargs):
    res = {
            return info_dict

        self.post_extract(info_dict)
        info_dict, _ = self.pre_process(info_dict, 'after_filter')

        # The pre-processors may have modified the formats
        formats = self._get_formats(info_dict)

        list_only = self.params.get('simulate') == 'list_only'
        interactive_format_selection = not list_only and self.format_selector == '-'
        if self.params.get('list_thumbnails'):
            self.list_thumbnails(info_dict)
        if self.params.get('listsubtitles'):
            if 'automatic_captions' in info_dict:
                self.list_subtitles(
                    info_dict['id'], automatic_captions, 'automatic captions')
            self.list_subtitles(info_dict['id'], subtitles, 'subtitles')
        if self.params.get('listformats') or interactive_format_selection:
            self.list_formats(info_dict)
        if list_only:
            # Without this printing, -F --print-json will not work
            self.__forced_printings(info_dict)
            return info_dict

        format_selector = self.format_selector
        while True:
            if interactive_format_selection:
                req_format = input(self._format_screen('\nEnter format selector ', self.Styles.EMPHASIS)
                                   + '(Press ENTER for default, or Ctrl+C to quit)'
                                   + self._format_screen(': ', self.Styles.EMPHASIS))
                try:
                    format_selector = self.build_format_selector(req_format) if req_format else None
                except SyntaxError as err:
                    self.report_error(err, tb=False, is_error=False)
                    continue

            if format_selector is None:
                req_format = self._default_format_spec(info_dict, download=download)
                self.write_debug(f'Default format spec: {req_format}')
                format_selector = self.build_format_selector(req_format)

$ yt-dlp -P "C:/MyVideos" -o "%(uploader)s/%(title)s.%(ext)s" -o "subtitle:%(uploader)s/subs/%(title)s.%(ext)s" BaW_jenozKc --write-subs

# Stream the video being downloaded to stdout
$ yt-dlp -o - BaW_jenozKc
```

# FORMAT SELECTION

By default, yt-dlp tries to download the best available quality if you **don't** pass any options.
This is generally equivalent to using `-f bestvideo*+bestaudio/best`. However, if multiple audiostreams is enabled (`--audio-multistreams`), the default format changes to `-f bestvideo+bestaudio/best`. Similarly, if ffmpeg is unavailable, or if you use yt-dlp to stream to `stdout` (`-o -`), the default becomes `-f best/bestvideo+bestaudio`.

**Deprecation warning**: Latest versions of yt-dlp can stream multiple formats to the stdout simultaneously using ffmpeg. So, in future versions, the default for this will be set to `-f bv*+ba/b` similar to normal downloads. If you want to preserve the `-f b/bv+ba` setting, it is recommended to explicitly specify it in the configuration options.

The general syntax for format selection is `-f FORMAT` (or `--format FORMAT`) where `FORMAT` is a *selector expression*, i.e. an expression that describes format or formats you would like to download.

class FFmpegMergerPP(FFmpegPostProcessor):
    SUPPORTED_EXTS = MEDIA_EXTENSIONS.common_video

    @PostProcessor._restrict_to(images=False)
    def run(self, info):
        filename = info['filepath']
        temp_filename = prepend_extension(filename, 'temp')
        args = ['-c', 'copy']
        audio_streams = 0
        for (i, fmt) in enumerate(info['requested_formats']):
            if fmt.get('acodec') != 'none':
                args.extend(['-map', f'{i}:a:0'])
                aac_fixup = fmt['protocol'].startswith('m3u8') and self.get_audio_codec(fmt['filepath']) == 'aac'
                if aac_fixup:
                    args.extend([f'-bsf:a:{audio_streams}', 'aac_adtstoasc'])
                audio_streams += 1
            if fmt.get('vcodec') != 'none':
                args.extend(['-map', f'{i}:v:0'])
        self.to_screen(f'Merging formats into "{filename}"')
        self.run_ffmpeg_multiple_files(info['__files_to_merge'], temp_filename, args)
        os.rename(encodeFilename(temp_filename), encodeFilename(filename))
        return info['__files_to_merge'], info

    def can_merge(self):
        # TODO: figure out merge-capable ffmpeg version
        if self.basename != 'avconv':
            return True

        required_version = '10-0'
        if is_outdated_version(
                self._versions[self.basename], required_version):
            warning = (f'Your copy of {self.basename} is outdated and unable to properly mux separate video and audio files, '
                       'yt-dlp will download single file media. '
                       f'Update {self.basename} to version {required_version} or newer to fix this.')
            self.report_warning(warning)
            return False
        return True


class FFmpegFixupPostProcessor(FFmpegPostProcessor):
203-
204-    @property
205:    def available(self):
206-        return self.basename is not None
207-
208-    @property
test/test_config.py:7:import unittest.mock
test/test_config.py:188:    with unittest.mock.patch('yt_dlp.options.Config') as mock:
test/test_config.py:189:        mock.return_value = Config(create_parser())
test/test_config.py:191:            mock.read_file = read_file
test/test_config.py:193:        yield mock
test/test_networking.py:848:            def mock_get_instance(*args, **kwargs):
test/test_networking.py:854:            monkeypatch.setattr(rh, '_get_instance', mock_get_instance)
test/test_networking.py:888:        def mock_read(*args, **kwargs):
test/test_networking.py:890:        monkeypatch.setattr(res.fp, 'read', mock_read)
test/test_networking.py:903:        def mock_close(*args, **kwargs):
yt_dlp/YoutubeDL.py:1865:                extra_info=extra_info, download=False, process=False)
platform linux -- Python 3.12.11, pytest-8.4.1, pluggy-1.6.0
rootdir: /testbed
configfile: pyproject.toml
collected 25 items

test/test_YoutubeDL.py .........................                         [100%]

============================== 25 passed in 2.08s ==============================

~~~

**Assistant**

~~~
The cause is the line that switches the format logic off under `simulate`. I'll write the tests first. ffmpeg isn't installed here, so they mock its availability.
~~~

#### 4. edit

~~~
{
 "path": "/testbed/test/test_YoutubeDL.py",
 "old": "    def test_default_format_spec(self):\n        ydl = YDL({'simulate': True})\n        self.assertEqual(ydl._default_format_spec({}), 'bestvideo*+bestaudio/best')\n\n        ydl = YDL({})\n        self.assertEqual(ydl._default_format_spec({'is_live': True}), 'best/bestvideo+bestaudio')\n\n        ydl = YDL({'simulate': True})\n        self.assertEqual(ydl._default_format_spec({'is_live': True}), 'bestvideo*+bestaudio/best')\n\n        ydl = YDL({'outtmpl': '-'})\n        self.assertEqual(ydl._default_format_spec({}), 'best/bestvideo+bestaudio')\n\n        ydl = YDL({})\n        self.assertEqual(ydl._default_format_spec({}, download=False), 'bestvideo*+bestaudio/best')\n        self.assertEqual(ydl._default_format_spec({'is_live': True}), 'best/bestvideo+bestaudio')\n",
 "new": "    def _test_default_format_spec(self, expected, info_dict={}, **params):\n        # --simulate must select the same formats as an actual download\n        for simulate in (None, False, True):\n            with self.subTest(simulate=simulate, info_dict=info_dict, **params):\n                ydl = YDL({**params, 'simulate': simulate})\n                self.assertEqual(ydl._default_format_spec(info_dict), expected)\n\n    @patch('yt_dlp.postprocessor.ffmpeg.FFmpegMergerPP.available', True)\n    @patch('yt_dlp.postprocessor.ffmpeg.FFmpegMergerPP.can_merge', lambda _: True)\n    def test_default_format_spec_with_ffmpeg(self):\n        self._test_default_format_spec('bestvideo*+bestaudio/best')\n        self._test_default_format_spec('bestvideo*+bestaudio/best', {'is_live': False})\n        self._test_default_format_spec('best/bestvideo+bestaudio', {'is_live': True})\n        self._test_default_format_spec(\n            'bestvideo*+bestaudio/best', {'is_live': True}, live_from_start=True)\n        self._test_default_format_spec('best/bestvideo+bestaudio', outtmpl='-')\n        self._test_default_format_spec('bestvideo+bestaudio/best', allow_multiple_audio_streams=True)\n        self._test_default_format_spec('bestvideo+bestaudio/best', compat_opts={'format-spec'})\n\n    @patch('yt_dlp.postprocessor.ffmpeg.FFmpegMergerPP.available', False)\n    def test_default_format_spec_without_ffmpeg(self):\n        self._test_default_format_spec('best/bestvideo+bestaudio')\n        self._test_default_format_spec('best/bestvideo+bestaudio', {'is_live': True})\n        self._test_default_format_spec(\n            'best/bestvideo+bestaudio', {'is_live': True}, live_from_start=True)\n        self._test_default_format_spec('best/bestvideo+bestaudio', outtmpl='-')\n        self._test_default_format_spec('best/bestvideo+bestaudio', allow_multiple_audio_streams=True)\n\n    def test_default_format_spec_no_download(self):\n        ydl = YDL({})\n        self.assertEqual(ydl._default_format_spec({}, download=False), 'bestvideo*+bestaudio/best')\n\n    def test_default_format_selection_simulate(self):\n        def selected(formats, **params):\n            ydl = YDL(params)\n            ydl.report_warning = lambda *args, **kwargs: None\n            ydl.process_ie_result(_make_result(copy.deepcopy(formats)))\n            return ydl.downloaded_info_dicts[0]['format_id']\n\n        combined = {'format_id': 'combined', 'ext': 'mp4', 'height': 360, 'url': TEST_URL}\n        split = [\n            {'format_id': 'audio', 'ext': 'm4a', 'vcodec': 'none', 'url': TEST_URL},\n            {'format_id': 'video', 'ext': 'mp4', 'height': 1080, 'acodec': 'none', 'url': TEST_URL},\n        ]\n        for available, formats, expected in (\n            (True, [*split, combined], 'video+audio'),\n            (False, [*split, combined], 'combined'),\n            # Must not fail when there is no combined format\n            (False, split, 'video+audio'),\n        ):\n            for simulate in (None, True):\n                with self.subTest(available=available, expected=expected, simulate=simulate), \\\n                        patch('yt_dlp.postprocessor.ffmpeg.FFmpegMergerPP.available', available), \\\n                        patch('yt_dlp.postprocessor.ffmpeg.FFmpegMergerPP.can_merge', lambda _: available):\n                    self.assertEqual(selected(formats, simulate=simulate), expected)\n"
}
~~~

**Result 4**

~~~
Edited /testbed/test/test_YoutubeDL.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 5. edit

~~~
{
 "path": "/testbed/test/test_YoutubeDL.py",
 "old": "import json\n\nfrom test.helper",
 "new": "import json\nfrom unittest.mock import patch\n\nfrom test.helper"
}
~~~

**Result 5**

~~~
Edited /testbed/test/test_YoutubeDL.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. bash

~~~
cd /testbed; python -m pytest -q test/test_YoutubeDL.py 2>&1 | grep -v "^  \|^$" | tail -60; python -c 'import yt_dlp; print(yt_dlp.__file__)'
~~~

**Result 6**

~~~
exit code 0, 1.9s
============================= test session starts ==============================
platform linux -- Python 3.12.11, pytest-8.4.1, pluggy-1.6.0
rootdir: /testbed
configfile: pyproject.toml
collected 28 items
test/test_YoutubeDL.py .F.FF.......................                      [100%]
=================================== FAILURES ===================================
__________ TestFormatSelection.test_default_format_selection_simulate __________
self = <test.test_YoutubeDL.TestFormatSelection testMethod=test_default_format_selection_simulate>
>                   self.assertEqual(selected(formats, simulate=simulate), expected)
E                   AssertionError: 'combined' != 'video+audio'
E                   - combined
E                   + video+audio
test/test_YoutubeDL.py:578: AssertionError
----------------------------- Captured stderr call -----------------------------
[debug] Formats sorted by: hasvid, ie_pref, lang, quality, res, fps, hdr:12(7), vcodec:vp9.2(10), channels, acodec, size, br, asr, proto, vext, aext, hasaud, source, id
___________ TestFormatSelection.test_default_format_spec_with_ffmpeg ___________
self = <test.test_YoutubeDL.TestFormatSelection testMethod=test_default_format_spec_with_ffmpeg>
>       self._test_default_format_spec('best/bestvideo+bestaudio', {'is_live': True})
test/test_YoutubeDL.py:536:
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _
test/test_YoutubeDL.py:529: in _test_default_format_spec
E   AssertionError: 'bestvideo*+bestaudio/best' != 'best/bestvideo+bestaudio'
E   - bestvideo*+bestaudio/best
E   ?          -          -----
E   + best/bestvideo+bestaudio
E   ? +++++
_________ TestFormatSelection.test_default_format_spec_without_ffmpeg __________
self = <test.test_YoutubeDL.TestFormatSelection testMethod=test_default_format_spec_without_ffmpeg>
>       self._test_default_format_spec('best/bestvideo+bestaudio')
test/test_YoutubeDL.py:545:
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _
test/test_YoutubeDL.py:529: in _test_default_format_spec
E   AssertionError: 'bestvideo*+bestaudio/best' != 'best/bestvideo+bestaudio'
E   - bestvideo*+bestaudio/best
E   ?          -          -----
E   + best/bestvideo+bestaudio
E   ? +++++
=========================== short test summary info ============================
FAILED test/test_YoutubeDL.py::TestFormatSelection::test_default_format_selection_simulate
FAILED test/test_YoutubeDL.py::TestFormatSelection::test_default_format_spec_with_ffmpeg
FAILED test/test_YoutubeDL.py::TestFormatSelection::test_default_format_spec_without_ffmpeg
========================= 3 failed, 25 passed in 1.19s =========================
/testbed/yt_dlp/__init__.py

~~~

**Assistant**

~~~
The two spec tests fail for the issue's reason. The end-to-end one fails differently: `combined` is selected even with ffmpeg available. I suspect the test helper's default params set a format.
~~~

#### 7. bash

~~~
cd /testbed; grep -n '"format"\|simulate\|outtmpl' test/parameters.json test/helper.py
~~~

**Result 7**

~~~
exit code 0, 0.1s
test/parameters.json:12:    "format": "b/bv",
test/parameters.json:21:    "outtmpl": "%(id)s.%(ext)s",
test/parameters.json:29:    "simulate": false,

~~~

#### 8. edit

~~~
{
 "path": "/testbed/test/test_YoutubeDL.py",
 "old": "            ydl = YDL(params)\n            ydl.report_warning = lambda",
 "new": "            ydl = YDL({'format': None, **params})\n            ydl.report_warning = lambda"
}
~~~

**Result 8**

~~~
`old` matches 2 places. Add surrounding lines, or set replace_all.
~~~

#### 9. bash

~~~
cd /testbed; python -m pytest -q test/test_YoutubeDL.py 2>&1 | grep "^E  \|^FAILED\|passed"
~~~

#### 10. edit

~~~
{
 "path": "/testbed/yt_dlp/YoutubeDL.py",
 "old": "        download = download and not self.params.get('simulate')\n        prefer_best = download and (",
 "new": "        # NB: Do not check for \"simulate\" here. It must select the same formats as an actual download\n        prefer_best = download and ("
}
~~~

**Result 9**

~~~
exit code 0, 1.6s
E                   AssertionError: 'combined' != 'video+audio'
E                   - combined
E                   + video+audio
E   AssertionError: 'bestvideo*+bestaudio/best' != 'best/bestvideo+bestaudio'
E   - bestvideo*+bestaudio/best
E   ?          -          -----
E   + best/bestvideo+bestaudio
E   ? +++++
E   AssertionError: 'bestvideo*+bestaudio/best' != 'best/bestvideo+bestaudio'
E   - bestvideo*+bestaudio/best
E   ?          -          -----
E   + best/bestvideo+bestaudio
E   ? +++++
FAILED test/test_YoutubeDL.py::TestFormatSelection::test_default_format_selection_simulate
FAILED test/test_YoutubeDL.py::TestFormatSelection::test_default_format_spec_with_ffmpeg
FAILED test/test_YoutubeDL.py::TestFormatSelection::test_default_format_spec_without_ffmpeg
========================= 3 failed, 25 passed in 1.16s =========================

~~~

**Result 10**

~~~
Edited /testbed/yt_dlp/YoutubeDL.py (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "/testbed/README.md",
 "old": "Similarly, if ffmpeg is unavailable, or if you use yt-dlp to stream to `stdout` (`-o -`), the default becomes `-f best/bestvideo+bestaudio`.",
 "new": "Similarly, if ffmpeg is unavailable, if you use yt-dlp to stream to `stdout` (`-o -`), or if you are downloading a livestream without `--live-from-start`, the default becomes `-f best/bestvideo+bestaudio`. The same defaults are used with `--simulate`."
}
~~~

**Result 11**

~~~
Edited /testbed/README.md (1 replacement(s)).
~~~

#### 12. bash

~~~
{
 "command": "cd /testbed; python -m pytest -q test/test_YoutubeDL.py 2>&1 | grep \"^E  \\|^FAILED\\|passed\"; python -m pytest -q -m \"not download\" test 2>&1 | tail -15; git diff -- yt_dlp README.md; ruff check yt_dlp/YoutubeDL.py test/test_YoutubeDL.py; git stash -q -- test; python -m pytest -q test/test_YoutubeDL.py 2>&1 | grep \"^E  \\|^FAILED\\|passed\\|^>\"; git stash pop; git status --short",
 "timeout_s": 900
}
~~~

**Result 12**

~~~
exit code 0, 117.7s
E                   AssertionError: 'combined' != 'video+audio'
E                   - combined
E                   + video+audio
FAILED test/test_YoutubeDL.py::TestFormatSelection::test_default_format_selection_simulate
========================= 1 failed, 27 passed in 1.13s =========================
FAILED test/test_socks.py::TestSocks4Proxy::test_socks4_auth[Websockets-ws]
FAILED test/test_socks.py::TestSocks4Proxy::test_socks4a_ipv4_target[Websockets-ws]
FAILED test/test_socks.py::TestSocks4Proxy::test_socks4a_domain_target[Websockets-ws]
FAILED test/test_socks.py::TestSocks4Proxy::test_ipv4_client_source_address[Websockets-ws]
FAILED test/test_socks.py::TestSocks4Proxy::test_ipv6_socks4_proxy[Websockets-ws]
FAILED test/test_socks.py::TestSocks5Proxy::test_socks5_no_auth[Websockets-ws]
FAILED test/test_socks.py::TestSocks5Proxy::test_socks5_user_pass[Websockets-ws]
FAILED test/test_socks.py::TestSocks5Proxy::test_socks5_ipv4_target[Websockets-ws]
FAILED test/test_socks.py::TestSocks5Proxy::test_socks5_domain_target[Websockets-ws]
FAILED test/test_socks.py::TestSocks5Proxy::test_socks5h_domain_target[Websockets-ws]
FAILED test/test_socks.py::TestSocks5Proxy::test_socks5h_ip_target[Websockets-ws]
FAILED test/test_socks.py::TestSocks5Proxy::test_socks5_ipv6_destination[Websockets-ws]
FAILED test/test_socks.py::TestSocks5Proxy::test_ipv6_socks5_proxy[Websockets-ws]
FAILED test/test_socks.py::TestSocks5Proxy::test_ipv4_client_source_address[Websockets-ws]
= 16 failed, 816 passed, 134 skipped, 5860 deselected, 64 warnings in 113.44s (0:01:53) =
diff --git a/README.md b/README.md
index 836e084e6..6e2f654f4 100644
--- a/README.md
+++ b/README.md
@@ -1424,7 +1424,7 @@ # Stream the video being downloaded to stdout
 # FORMAT SELECTION

 By default, yt-dlp tries to download the best available quality if you **don't** pass any options.
-This is generally equivalent to using `-f bestvideo*+bestaudio/best`. However, if multiple audiostreams is enabled (`--audio-multistreams`), the default format changes to `-f bestvideo+bestaudio/best`. Similarly, if ffmpeg is unavailable, or if you use yt-dlp to stream to `stdout` (`-o -`), the default becomes `-f best/bestvideo+bestaudio`.
+This is generally equivalent to using `-f bestvideo*+bestaudio/best`. However, if multiple audiostreams is enabled (`--audio-multistreams`), the default format changes to `-f bestvideo+bestaudio/best`. Similarly, if ffmpeg is unavailable, if you use yt-dlp to stream to `stdout` (`-o -`), or if you are downloading a livestream without `--live-from-start`, the default becomes `-f best/bestvideo+bestaudio`. The same defaults are used with `--simulate`.

 **Deprecation warning**: Latest versions of yt-dlp can stream multiple formats to the stdout simultaneously using ffmpeg. So, in future versions, the default for this will be set to `-f bv*+ba/b` similar to normal downloads. If you want to preserve the `-f b/bv+ba` setting, it is recommended to explicitly specify it in the configuration options.

diff --git a/yt_dlp/YoutubeDL.py b/yt_dlp/YoutubeDL.py
index e56c3ed3c..f6b09f35f 100644
--- a/yt_dlp/YoutubeDL.py
+++ b/yt_dlp/YoutubeDL.py
@@ -2191,7 +2191,7 @@ def _select_formats(self, formats, selector):
         }))

     def _default_format_spec(self, info_dict, download=True):
-        download = download and not self.params.get('simulate')
+        # NB: Do not check for "simulate" here. It must select the same formats as an actual download
         prefer_best = download and (
             self.params['outtmpl']['default'] == '-'
             or info_dict.get('is_live') and not self.params.get('live_from_start'))
/usr/bin/bash: line 1: ruff: command not found
>       self.assertEqual(ydl._default_format_spec({}), 'bestvideo*+bestaudio/best')
E       AssertionError: 'best/bestvideo+bestaudio' != 'bestvideo*+bestaudio/best'
E       - best/bestvideo+bestaudio
E       ? -----
E       + bestvideo*+bestaudio/best
E       ?          +          +++++
FAILED test/test_YoutubeDL.py::TestFormatSelection::test_default_format_spec
========================= 1 failed, 24 passed in 1.15s =========================
On branch _current
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   README.md
	modified:   test/test_YoutubeDL.py
	modified:   yt_dlp/YoutubeDL.py

no changes added to commit (use "git add" and/or "git commit -a")
Dropped refs/stash@{0} (0e6f64540bef91fe4d9bd2ea655dab3f422eed53)
 M README.md
 M test/test_YoutubeDL.py
 M yt_dlp/YoutubeDL.py

~~~

**Assistant**

~~~
The spec tests pass now. My edit for the helper's `format` default didn't apply because the text matched two places, so I'll redo it. I'll also check that the socks failures exist without my change.
~~~

#### 13. edit

~~~
{
 "path": "/testbed/test/test_YoutubeDL.py",
 "old": "        def selected(formats, **params):\n            ydl = YDL(params)",
 "new": "        def selected(formats, **params):\n            ydl = YDL({'format': None, **params})"
}
~~~

**Result 13**

~~~
Edited /testbed/test/test_YoutubeDL.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. bash

~~~
{
 "command": "cd /testbed; python -m pytest -q test/test_YoutubeDL.py 2>&1 | grep \"^E  \\|^FAILED\\|passed\"\npython -m pytest -q -m \"not download\" test 2>&1 | grep \"^FAILED\" | sort > /tmp/after\ngit stash -q; python -m pytest -q -m \"not download\" test 2>&1 | grep \"^FAILED\" | sort > /tmp/before\npython - <<'E'\nE\ngit stash pop -q; wc -l /tmp/before /tmp/after; diff /tmp/before /tmp/after && echo same; git status --short; git diff --stat",
 "timeout_s": 900
}
~~~

#### 15. bash

~~~
cd /testbed; mkdir -p /tmp/old; git show HEAD:yt_dlp/YoutubeDL.py > /tmp/old/YoutubeDL.py; sed -n 575,605p test/test_YoutubeDL.py
~~~

**Result 14**

~~~
exit code 0, 239.2s
============================== 28 passed in 1.37s ==============================
  14 /tmp/before
  14 /tmp/after
  28 total
7d6
< FAILED test/test_socks.py::TestSocks5Proxy::test_ipv4_client_source_address[Websockets-ws]
12a12
> FAILED test/test_socks.py::TestSocks5Proxy::test_socks5_user_pass[Websockets-ws]
 M README.md
 M test/test_YoutubeDL.py
 M yt_dlp/YoutubeDL.py
 README.md              |  2 +-
 test/test_YoutubeDL.py | 68 +++++++++++++++++++++++++++++++++++++++-----------
 yt_dlp/YoutubeDL.py    |  2 +-
 3 files changed, 56 insertions(+), 16 deletions(-)

~~~

**Result 15**

~~~
exit code 0, 0.4s
                with self.subTest(available=available, expected=expected, simulate=simulate), \
                        patch('yt_dlp.postprocessor.ffmpeg.FFmpegMergerPP.available', available), \
                        patch('yt_dlp.postprocessor.ffmpeg.FFmpegMergerPP.can_merge', lambda _: available):
                    self.assertEqual(selected(formats, simulate=simulate), expected)


class TestYoutubeDL(unittest.TestCase):
    def test_subtitles(self):
        def s_formats(lang, autocaption=False):
            return [{
                'ext': ext,
                'url': f'http://localhost/video.{lang}.{ext}',
                '_auto': autocaption,
            } for ext in ['vtt', 'srt', 'ass']]
        subtitles = {l: s_formats(l) for l in ['en', 'fr', 'es']}
        auto_captions = {l: s_formats(l, True) for l in ['it', 'pt', 'es']}
        info_dict = {
            'id': 'test',
            'title': 'Test',
            'url': 'http://localhost/video.mp4',
            'subtitles': subtitles,
            'automatic_captions': auto_captions,
            'extractor': 'TEST',
            'webpage_url': 'http://example.com/watch?v=shenanigans',
        }

        def get_info(params={}):
            params.setdefault('simulate', True)
            ydl = YDL(params)
            ydl.report_warning = lambda *args, **kargs: None
            return ydl.process_video_result(info_dict, download=False)

~~~

**Assistant**

~~~
`--simulate` now picks the same default formats as a real download in all three cases from the issue: no ffmpeg, `-o -`, and livestreams without `--live-from-start`.

**Fix:** `_default_format_spec` in `yt_dlp/YoutubeDL.py` treated `simulate` as "not downloading", which skipped all of those checks. I removed that line. Options that imply simulation, such as `-j` and `--print`, now follow the same rule. The old "requested format not available" problem doesn't come back, because `best/bestvideo+bestaudio` still falls back to separate video and audio.

A simulated run without ffmpeg can now also show the "ffmpeg not found" warning, just as a download would.

**Docs:** the README's format selection section now mentions the livestream case, which was undocumented, and says the same defaults apply with `--simulate`.

**Tests:**
- **`test/test_YoutubeDL.py`:** all 28 tests pass. I added cases with and without ffmpeg (mocked), each run normally and simulated, plus an end-to-end format selection check.
- **Rest of the offline suite:** the only failures are websocket proxy tests in `test_socks.py`. They fail without my change too, and which ones fail varies a little between runs.

**For the maintainers:**
- **Old test will fail:** the original `test_default_format_spec` expects simulated livestreams to use `bestvideo*+bestaudio/best`, which is the behaviour the issue reports as wrong. I replaced it, but test changes are left out of the patch, so the old version fails until it is updated. It also fails on its first check on machines without ffmpeg, like this one.
- **API calls unchanged:** `extract_info(..., download=False)` still uses `bestvideo*+bestaudio/best`. An existing test expects that, and the issue is only about `--simulate`.
~~~

Session completed.
