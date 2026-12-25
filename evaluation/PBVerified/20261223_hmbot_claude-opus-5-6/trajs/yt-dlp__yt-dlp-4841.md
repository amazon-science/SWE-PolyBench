# yt-dlp__yt-dlp-4841

Local evaluation result: resolved.

Submitted patch SHA-256: `7af573badb01d9c4fd69793d9de9d95562c8a89f4b4df46316c90d9c305026b5`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; cat yt_dlp/extractor/dplay.py; grep -rn "dplay\|discoveryplus" --include=*.py yt_dlp test | grep -v "^yt_dlp/extractor/dplay.py"
~~~

**Result 1**

~~~
exit code 0, 0.5s
07a1250e0 [outtmpl] Curly braces to filter keys
69082b38d [phantomjs] Fix bug in 587021cd9f717181b44e881941aca3f8d753758b (#4833)
aa824dd10 [extractor/mediaworksnzvod] Add extractor (#4817)
import json
import uuid

from .common import InfoExtractor
from ..compat import compat_HTTPError
from ..utils import (
    determine_ext,
    ExtractorError,
    float_or_none,
    int_or_none,
    remove_start,
    strip_or_none,
    try_get,
    unified_timestamp,
)


class DPlayBaseIE(InfoExtractor):
    _PATH_REGEX = r'/(?P<id>[^/]+/[^/?#]+)'
    _auth_token_cache = {}

    def _get_auth(self, disco_base, display_id, realm, needs_device_id=True):
        key = (disco_base, realm)
        st = self._get_cookies(disco_base).get('st')
        token = (st and st.value) or self._auth_token_cache.get(key)

        if not token:
            query = {'realm': realm}
            if needs_device_id:
                query['deviceId'] = uuid.uuid4().hex
            token = self._download_json(
                disco_base + 'token', display_id, 'Downloading token',
                query=query)['data']['attributes']['token']

            # Save cache only if cookies are not being set
            if not self._get_cookies(disco_base).get('st'):
                self._auth_token_cache[key] = token

        return f'Bearer {token}'

    def _process_errors(self, e, geo_countries):
        info = self._parse_json(e.cause.read().decode('utf-8'), None)
        error = info['errors'][0]
        error_code = error.get('code')
        if error_code == 'access.denied.geoblocked':
            self.raise_geo_restricted(countries=geo_countries)
        elif error_code in ('access.denied.missingpackage', 'invalid.token'):
            raise ExtractorError(
                'This video is only available for registered users. You may want to use --cookies.', expected=True)
        raise ExtractorError(info['errors'][0]['detail'], expected=True)

    def _update_disco_api_headers(self, headers, disco_base, display_id, realm):
        headers['Authorization'] = self._get_auth(disco_base, display_id, realm, False)

    def _download_video_playback_info(self, disco_base, video_id, headers):
        streaming = self._download_json(
            disco_base + 'playback/videoPlaybackInfo/' + video_id,
            video_id, headers=headers)['data']['attributes']['streaming']
        streaming_list = []
        for format_id, format_dict in streaming.items():
            streaming_list.append({
                'type': format_id,
                'url': format_dict.get('url'),
            })
        return streaming_list

    def _get_disco_api_info(self, url, display_id, disco_host, realm, country, domain=''):
        geo_countries = [country.upper()]
        self._initialize_geo_bypass({
            'countries': geo_countries,
        })
        disco_base = 'https://%s/' % disco_host
        headers = {
            'Referer': url,
        }
        self._update_disco_api_headers(headers, disco_base, display_id, realm)
        try:
            video = self._download_json(
                disco_base + 'content/videos/' + display_id, display_id,
                headers=headers, query={
                    'fields[channel]': 'name',
                    'fields[image]': 'height,src,width',
                    'fields[show]': 'name',
                    'fields[tag]': 'name',
                    'fields[video]': 'description,episodeNumber,name,publishStart,seasonNumber,videoDuration',
                    'include': 'images,primaryChannel,show,tags'
                })
        except ExtractorError as e:
            if isinstance(e.cause, compat_HTTPError) and e.cause.code == 400:
                self._process_errors(e, geo_countries)
            raise
        video_id = video['data']['id']
        info = video['data']['attributes']
        title = info['name'].strip()
        formats = []
        subtitles = {}
        try:
            streaming = self._download_video_playback_info(
                disco_base, video_id, headers)
        except ExtractorError as e:
            if isinstance(e.cause, compat_HTTPError) and e.cause.code == 403:
                self._process_errors(e, geo_countries)
            raise
        for format_dict in streaming:
            if not isinstance(format_dict, dict):
                continue
            format_url = format_dict.get('url')
            if not format_url:
                continue
            format_id = format_dict.get('type')
            ext = determine_ext(format_url)
            if format_id == 'dash' or ext == 'mpd':
                dash_fmts, dash_subs = self._extract_mpd_formats_and_subtitles(
                    format_url, display_id, mpd_id='dash', fatal=False)
                formats.extend(dash_fmts)
                subtitles = self._merge_subtitles(subtitles, dash_subs)
            elif format_id == 'hls' or ext == 'm3u8':
                m3u8_fmts, m3u8_subs = self._extract_m3u8_formats_and_subtitles(
                    format_url, display_id, 'mp4',
                    entry_protocol='m3u8_native', m3u8_id='hls',
                    fatal=False)
                formats.extend(m3u8_fmts)
                subtitles = self._merge_subtitles(subtitles, m3u8_subs)
            else:
                formats.append({
                    'url': format_url,
                    'format_id': format_id,
                })
        self._sort_formats(formats)

        creator = series = None
        tags = []
        thumbnails = []
        included = video.get('included') or []
        if isinstance(included, list):
            for e in included:
                attributes = e.get('attributes')
                if not attributes:
                    continue
                e_type = e.get('type')
                if e_type == 'channel':
                    creator = attributes.get('name')
                elif e_type == 'image':
                    src = attributes.get('src')
                    if src:

...[23230 characters omitted]...
-forever-home/food-and-family',
            'ext': 'mp4',
            'title': 'Food and Family',
            'description': 'The brothers help a Richmond family expand their single-level home.',
            'duration': 2583.113,
            'timestamp': 1609304400,
            'upload_date': '20201230',
            'creator': 'HGTV',
            'series': 'Property Brothers: Forever Home',
            'season_number': 1,
            'episode_number': 1,
        },
        'skip': 'Available for Premium users',
    }, {
        'url': 'https://discoveryplus.com/ca/video/bering-sea-gold-discovery-ca/goldslingers',
        'only_matching': True,
    }]

    _PRODUCT = 'dplus_us'
    _DISCO_API_PARAMS = {
        'disco_host': 'us1-prod-direct.discoveryplus.com',
        'realm': 'go',
        'country': 'us',
    }


class DiscoveryPlusIndiaIE(DiscoveryPlusBaseIE):
    _VALID_URL = r'https?://(?:www\.)?discoveryplus\.in/videos?' + DPlayBaseIE._PATH_REGEX
    _TESTS = [{
        'url': 'https://www.discoveryplus.in/videos/how-do-they-do-it/fugu-and-more?seasonId=8&type=EPISODE',
        'info_dict': {
            'id': '27104',
            'ext': 'mp4',
            'display_id': 'how-do-they-do-it/fugu-and-more',
            'title': 'Fugu and More',
            'description': 'The Japanese catch, prepare and eat the deadliest fish on the planet.',
            'duration': 1319.32,
            'timestamp': 1582309800,
            'upload_date': '20200221',
            'series': 'How Do They Do It?',
            'season_number': 8,
            'episode_number': 2,
            'creator': 'Discovery Channel',
            'thumbnail': r're:https://.+\.jpeg',
            'episode': 'Episode 2',
            'season': 'Season 8',
            'tags': [],
        },
        'params': {
            'skip_download': True,
        }
    }]

    _PRODUCT = 'dplus-india'
    _DISCO_API_PARAMS = {
        'disco_host': 'ap2-prod-direct.discoveryplus.in',
        'realm': 'dplusindia',
        'country': 'in',
        'domain': 'https://www.discoveryplus.in/',
    }

    def _update_disco_api_headers(self, headers, disco_base, display_id, realm):
        headers.update({
            'x-disco-params': 'realm=%s' % realm,
            'x-disco-client': f'WEB:UNKNOWN:{self._PRODUCT}:17.0.0',
            'Authorization': self._get_auth(disco_base, display_id, realm),
        })


class DiscoveryNetworksDeIE(DPlayBaseIE):
    _VALID_URL = r'https?://(?:www\.)?(?P<domain>(?:tlc|dmax)\.de|dplay\.co\.uk)/(?:programme|show|sendungen)/(?P<programme>[^/]+)/(?:video/)?(?P<alternate_id>[^/]+)'

    _TESTS = [{
        'url': 'https://www.tlc.de/programme/breaking-amish/video/die-welt-da-drauen/DCB331270001100',
        'info_dict': {
            'id': '78867',
            'ext': 'mp4',
            'title': 'Die Welt da draußen',
            'description': 'md5:61033c12b73286e409d99a41742ef608',
            'timestamp': 1554069600,
            'upload_date': '20190331',
            'creator': 'TLC',
            'season': 'Season 1',
            'series': 'Breaking Amish',
            'episode_number': 1,
            'tags': ['new york', 'großstadt', 'amische', 'landleben', 'modern', 'infos', 'tradition', 'herausforderung'],
            'display_id': 'breaking-amish/die-welt-da-drauen',
            'episode': 'Episode 1',
            'duration': 2625.024,
            'season_number': 1,
            'thumbnail': r're:https://.+\.jpg',
        },
        'params': {
            'skip_download': True,
        },
    }, {
        'url': 'https://www.dmax.de/programme/dmax-highlights/video/tuning-star-sidney-hoffmann-exklusiv-bei-dmax/191023082312316',
        'only_matching': True,
    }, {
        'url': 'https://www.dplay.co.uk/show/ghost-adventures/video/hotel-leger-103620/EHD_280313B',
        'only_matching': True,
    }, {
        'url': 'https://tlc.de/sendungen/breaking-amish/die-welt-da-drauen/',
        'only_matching': True,
    }]

    def _real_extract(self, url):
        domain, programme, alternate_id = self._match_valid_url(url).groups()
        country = 'GB' if domain == 'dplay.co.uk' else 'DE'
        realm = 'questuk' if country == 'GB' else domain.replace('.', '')
        return self._get_disco_api_info(
            url, '%s/%s' % (programme, alternate_id),
            'sonic-eu1-prod.disco-api.com', realm, country)


class DiscoveryPlusShowBaseIE(DPlayBaseIE):

    def _entries(self, show_name):
        headers = {
            'x-disco-client': self._X_CLIENT,
            'x-disco-params': f'realm={self._REALM}',
            'referer': self._DOMAIN,
            'Authentication': self._get_auth(self._BASE_API, None, self._REALM),
        }
        show_json = self._download_json(
            f'{self._BASE_API}cms/routes/{self._SHOW_STR}/{show_name}?include=default',
            video_id=show_name, headers=headers)['included'][self._INDEX]['attributes']['component']
        show_id = show_json['mandatoryParams'].split('=')[-1]
        season_url = self._BASE_API + 'content/videos?sort=episodeNumber&filter[seasonNumber]={}&filter[show.id]={}&page[size]=100&page[number]={}'
        for season in show_json['filters'][0]['options']:
            season_id = season['id']
            total_pages, page_num = 1, 0
            while page_num < total_pages:
                season_json = self._download_json(
                    season_url.format(season_id, show_id, str(page_num + 1)), show_name, headers=headers,
                    note='Downloading season %s JSON metadata%s' % (season_id, ' page %d' % page_num if page_num else ''))
                if page_num == 0:
                    total_pages = try_get(season_json, lambda x: x['meta']['totalPages'], int) or 1
                episodes_json = season_json['data']
                for episode in episodes_json:
                    video_path = episode['attributes']['path']
                    yield self.url_result(
                        '%svideos/%s' % (self._DOMAIN, video_path),
                        ie=self._VIDEO_IE.ie_key(), video_id=episode.get('id') or video_path)
                page_num += 1

    def _real_extract(self, url):
        show_name = self._match_valid_url(url).group('show_name')
        return self.playlist_result(self._entries(show_name), playlist_id=show_name)


class DiscoveryPlusItalyIE(DiscoveryPlusBaseIE):
    _VALID_URL = r'https?://(?:www\.)?discoveryplus\.com/it/video' + DPlayBaseIE._PATH_REGEX
    _TESTS = [{
        'url': 'https://www.discoveryplus.com/it/video/i-signori-della-neve/stagione-2-episodio-1-i-preparativi',
        'only_matching': True,
    }]

    _PRODUCT = 'dplus_us'
    _DISCO_API_PARAMS = {
        'disco_host': 'eu1-prod-direct.discoveryplus.com',
        'realm': 'dplay',
        'country': 'it',
    }


class DiscoveryPlusItalyShowIE(DiscoveryPlusShowBaseIE):
    _VALID_URL = r'https?://(?:www\.)?discoveryplus\.it/programmi/(?P<show_name>[^/]+)/?(?:[?#]|$)'
    _TESTS = [{
        'url': 'https://www.discoveryplus.it/programmi/deal-with-it-stai-al-gioco',
        'playlist_mincount': 168,
        'info_dict': {
            'id': 'deal-with-it-stai-al-gioco',
        },
    }]

    _BASE_API = 'https://disco-api.discoveryplus.it/'
    _DOMAIN = 'https://www.discoveryplus.it/'
    _X_CLIENT = 'WEB:UNKNOWN:dplay-client:2.6.0'
    _REALM = 'dplayit'
    _SHOW_STR = 'programmi'
    _INDEX = 1
    _VIDEO_IE = DPlayIE


class DiscoveryPlusIndiaShowIE(DiscoveryPlusShowBaseIE):
    _VALID_URL = r'https?://(?:www\.)?discoveryplus\.in/show/(?P<show_name>[^/]+)/?(?:[?#]|$)'
    _TESTS = [{
        'url': 'https://www.discoveryplus.in/show/how-do-they-do-it',
        'playlist_mincount': 140,
        'info_dict': {
            'id': 'how-do-they-do-it',
        },
    }]

    _BASE_API = 'https://ap2-prod-direct.discoveryplus.in/'
    _DOMAIN = 'https://www.discoveryplus.in/'
    _X_CLIENT = 'WEB:UNKNOWN:dplus-india:prod'
    _REALM = 'dplusindia'
    _SHOW_STR = 'show'
    _INDEX = 4
    _VIDEO_IE = DiscoveryPlusIndiaIE
yt_dlp/extractor/duboku.py:56:    _VALID_URL = r'(?:https?://[^/]+\.duboku\.io/vodplay/)(?P<id>[0-9]+-[0-9-]+)\.html.*'
yt_dlp/extractor/duboku.py:58:        'url': 'https://w.duboku.io/vodplay/1575-1-1.html',
yt_dlp/extractor/duboku.py:75:        'url': 'https://w.duboku.io/vodplay/1588-1-1.html',
yt_dlp/extractor/duboku.py:102:        webpage_url = 'https://w.duboku.io/vodplay/%s.html' % video_id
yt_dlp/extractor/sendtonews.py:15:    _VALID_URL = r'https?://embed\.sendtonews\.com/player2/embedplayer\.php\?.*\bSC=(?P<id>[0-9A-Za-z-]+)'
yt_dlp/extractor/sendtonews.py:19:        'url': 'http://embed.sendtonews.com/player2/embedplayer.php?SC=GxfCe0Zo7D-175909-5588&type=single&autoplay=on&sound=YES',
yt_dlp/extractor/sendtonews.py:43:    _URL_TEMPLATE = '//embed.sendtonews.com/player2/embedplayer.php?SC=%s'
yt_dlp/extractor/sendtonews.py:59:            url.replace('embedplayer.php', 'data_read.php'),
yt_dlp/extractor/izlesene.py:19:        (?:video|embedplayer)/(?:[^/]+/)?(?P<id>[0-9]+)
yt_dlp/extractor/_extractors.py:418:from .dplay import (
yt_dlp/extractor/tele5.py:1:from .dplay import DPlayIE
yt_dlp/extractor/rtve.py:304:        vidplayer_id = self._search_regex(
yt_dlp/extractor/rtve.py:313:            'formats': self._extract_png_formats(vidplayer_id),
yt_dlp/extractor/fc2.py:96:        vidplaylist = self._download_json(
yt_dlp/extractor/fc2.py:99:        vid_url = traverse_obj(vidplaylist, ('playlist', 'nq'))
yt_dlp/extractor/magentamusik360.py:33:        json = self._download_json("https://wcps.t-online.de/cvss/magentamusic/vodplayer/v3/player/58935/%s/Main%%20Movie" % video_id, video_id)
yt_dlp/extractor/srmediathek.py:48:            r'data-mediacollection-ardplayer="([^"]+)"', webpage, 'media collection url')
yt_dlp/extractor/srmediathek.py:52:            'title': get_element_by_attribute('class', 'ardplayer-title', webpage),
yt_dlp/extractor/condenast.py:171:                    'target': params.get('target', 'embedplayer')

~~~

#### 2. bash

~~~
cd /testbed; git log --oneline -15 -- yt_dlp/extractor/dplay.py; ls test; cat yt_dlp/downloader/dash.py; grep -n "http_headers\|extra_param_to_segment_url" -r yt_dlp/downloader yt_dlp/YoutubeDL.py yt_dlp/extractor/common.py
~~~

**Result 2**

~~~
exit code 0, 0.2s
26bafe702 [extractor/dplay] Add MotorTrend extractor (#4446)
0f06bcd75 [cleanup] Minor fixes (See desc)
86e5f3ed2 [cleanup] Upgrade syntax
7df07a3b5 [dplay] Add extractors for site changes (#2401)
0bb5ac1ac [dplay] Re-structure DiscoveryPlus extractors
77b28f000  [dplay] Migrate DiscoveryPlusItaly to DiscoveryPlus (#2315)
0f86a1cd5 [dplay] Temporary fix for `discoveryplus.com/it` Closes #2073
86f3d52f8 [DiscoveryPlusShowBaseIE] yield actual video id
5118d2ec5 [DiscoveryPlus] Rewrite extractors (see desc) (#1766)
a331949df [test/download] Fallback test to `bv`
7e59ca440 [DiscoveryPlus] Allow language codes in URL Closes #1425
c12977bdc [AnimalPlanet] Fix extractor (#1050)
b5a39ed43 [DIYNetwork] Support new format (#934)
5ad28e7ff [extractor] Common function `_match_valid_url`
45d1f1572 [dplay] Add `ScienceChannelIE` (#567)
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
import time

from . import get_suitable_downloader
from .fragment import FragmentFD
from ..utils import urljoin


class DashSegmentsFD(FragmentFD):
    """
    Download segments in a DASH manifest. External downloaders can take over
    the fragment downloads by supporting the 'dash_frag_urls' protocol
    """

    FD_NAME = 'dashsegments'

    def real_download(self, filename, info_dict):
        if info_dict.get('is_live') and set(info_dict['protocol'].split('+')) != {'http_dash_segments_generator'}:
            self.report_error('Live DASH videos are not supported')

        real_start = time.time()
        real_downloader = get_suitable_downloader(
            info_dict, self.params, None, protocol='dash_frag_urls', to_stdout=(filename == '-'))

        requested_formats = [{**info_dict, **fmt} for fmt in info_dict.get('requested_formats', [])]
        args = []
        for fmt in requested_formats or [info_dict]:
            try:
                fragment_count = 1 if self.params.get('test') else len(fmt['fragments'])
            except TypeError:
                fragment_count = None
            ctx = {
                'filename': fmt.get('filepath') or filename,
                'live': 'is_from_start' if fmt.get('is_from_start') else fmt.get('is_live'),
                'total_frags': fragment_count,
            }

            if real_downloader:
                self._prepare_external_frag_download(ctx)
            else:
                self._prepare_and_start_frag_download(ctx, fmt)
            ctx['start'] = real_start

            fragments_to_download = self._get_fragments(fmt, ctx)

            if real_downloader:
                self.to_screen(
                    f'[{self.FD_NAME}] Fragment downloads will be delegated to {real_downloader.get_basename()}')
                info_dict['fragments'] = list(fragments_to_download)
                fd = real_downloader(self.ydl, self.params)
                return fd.real_download(filename, info_dict)

            args.append([ctx, fragments_to_download, fmt])

        return self.download_and_append_fragments_multiple(*args)

    def _resolve_fragments(self, fragments, ctx):
        fragments = fragments(ctx) if callable(fragments) else fragments
        return [next(iter(fragments))] if self.params.get('test') else fragments

    def _get_fragments(self, fmt, ctx):
        fragment_base_url = fmt.get('fragment_base_url')
        fragments = self._resolve_fragments(fmt['fragments'], ctx)

        frag_index = 0
        for i, fragment in enumerate(fragments):
            frag_index += 1
            if frag_index <= ctx['fragment_index']:
                continue
            fragment_url = fragment.get('url')
            if not fragment_url:
                assert fragment_base_url
                fragment_url = urljoin(fragment_base_url, fragment['path'])

            yield {
                'frag_index': frag_index,
                'fragment_count': fragment.get('fragment_count'),
                'index': i,
                'url': fragment_url,
            }
yt_dlp/downloader/external.py:182:        if info_dict.get('http_headers') is not None:
yt_dlp/downloader/external.py:183:            for key, val in info_dict['http_headers'].items():
yt_dlp/downloader/external.py:209:        if info_dict.get('http_headers') is not None:
yt_dlp/downloader/external.py:210:            for key, val in info_dict['http_headers'].items():
yt_dlp/downloader/external.py:222:        if info_dict.get('http_headers') is not None:
yt_dlp/downloader/external.py:223:            for key, val in info_dict['http_headers'].items():
yt_dlp/downloader/external.py:264:        if info_dict.get('http_headers') is not None:
yt_dlp/downloader/external.py:265:            for key, val in info_dict['http_headers'].items():
yt_dlp/downloader/external.py:313:        if info_dict.get('http_headers') is not None:
yt_dlp/downloader/external.py:314:            for key, val in info_dict['http_headers'].items():
yt_dlp/downloader/external.py:373:        http_headers = None
yt_dlp/downloader/external.py:374:        if info_dict.get('http_headers'):
yt_dlp/downloader/external.py:375:            youtubedl_headers = handle_youtubedl_headers(info_dict['http_headers'])
yt_dlp/downloader/external.py:376:            http_headers = [
yt_dlp/downloader/external.py:436:            if http_headers is not None and re.match(r'^https?://', url):
yt_dlp/downloader/external.py:437:                args += http_headers
yt_dlp/downloader/hls.py:147:        extra_param_to_segment_url = info_dict.get('extra_param_to_segment_url')
yt_dlp/downloader/hls.py:148:        if extra_param_to_segment_url:
yt_dlp/downloader/hls.py:149:            extra_query = urllib.parse.parse_qs(extra_param_to_segment_url)
yt_dlp/downloader/f4m.py:386:            if info_dict.get('extra_param_to_segment_url'):
yt_dlp/downloader/f4m.py:387:                query.append(info_dict['extra_param_to_segment_url'])
yt_dlp/downloader/youtube_live_chat.py:40:            http_headers = info_dict.get('http_headers', {})
yt_dlp/downloader/youtube_live_chat.py:42:                http_headers = http_headers.copy()
yt_dlp/downloader/youtube_live_chat.py:43:                http_headers.update(headers)
yt_dlp/downloader/youtube_live_chat.py:44:            return self._download_fragment(ctx, url, info_dict, http_headers, data)
yt_dlp/downloader/websocket.py:48:        async with websockets.connect(info_dict['url'], extra_headers=info_dict.get('http_headers', {})) as ws:
yt_dlp/downloader/http.py:50:        add_headers = info_dict.get('http_headers')
yt_dlp/downloader/fragment.py:77:        headers = info_dict.get('http_headers')
yt_dlp/downloader/fragment.py:120:            'http_headers': headers or info_dict.get('http_headers'),
yt_dlp/downloader/fragment.py:449:            headers = info_dict.get('http_headers', {}).copy()
yt_dlp/YoutubeDL.py:319:    http_headers:      A dictionary of custom headers to be used for all requests
yt_dlp/YoutubeDL.py:554:        'http_headers', 'stretched_ratio', 'no_resume', 'has_drm', 'downloader_options',
yt_dlp/YoutubeDL.py:702:        # Set http_headers defaults according to std_headers
yt_dlp/YoutubeDL.py:703:        self.params['http_headers'] = merge_headers(std_headers, self.params.get('http_headers', {}))
yt_dlp/YoutubeDL.py:2316:        res = merge_headers(self.params['http_headers'], info_dict.get('http_headers') or {})
yt_dlp/YoutubeDL.py:2613:            format['http_headers'] = self._calc_headers(full_format_info)
yt_dlp/YoutubeDL.py:2907:        if new_info.get('http_headers') is None:
yt_dlp/YoutubeDL.py:2908:            new_info['http_headers'] = self._calc_headers(new_info)
yt_dlp/YoutubeDL.py:3920:                sub_copy.setdefault('http_headers', info_dict.get('http_headers'))
yt_dlp/YoutubeDL.py:3962:                    uf = self.urlopen(sanitized_Request(t['url'], headers=t.get('http_headers', {})))
yt_dlp/extractor/common.py:206:                    * http_headers  A dictionary of additional HTTP headers
yt_dlp/extractor/common.py:244:                        * "http_headers" (dict) - HTTP headers for the request
yt_dlp/extractor/common.py:278:                        * "http_headers": A dictionary of additional HTTP headers
yt_dlp/extractor/common.py:3325:                f.setdefault('http_headers', {})['Referer'] = base_url
yt_dlp/extractor/common.py:3357:            entry.update({'extra_param_to_segment_url': hdcore_sign})

~~~

**Assistant**

~~~
The failing URLs have `&` inside the path (`...Expires=..&KeyName=..&Signature=../master.mpd`), while the working Akamai one doesn't. So I suspect the base URL computation rather than the headers.
~~~

#### 3. bash

~~~
cd /testbed; grep -n "def base_url" -A3 yt_dlp/utils.py; grep -n "def urljoin" -A16 yt_dlp/utils.py; grep -n "def determine_ext\|def url_basename\|def update_url_query\|def urlhandle_detect_ext" -A14 yt_dlp/utils.py; grep -n "base_url\|url_basename\|def test_urljoin" -A2 test/test_utils.py; git log --oneline -S'def base_url' -- yt_dlp/utils.py youtube_dl/utils.py; git log --oneline -S"base_url('http" -- test/test_utils.py; grep -rnE "\[\^[^]]*&[^]]*\]" yt_dlp/utils.py yt_dlp/downloader yt_dlp/extractor/common.py
~~~

**Result 3**

~~~
exit code 0, 0.8s
2481:def base_url(url):
2482-    return re.match(r'https?://[^?#&]+/', url).group()
2483-
2484-
2485:def urljoin(base, path):
2486-    if isinstance(path, bytes):
2487-        path = path.decode()
2488-    if not isinstance(path, str) or not path:
2489-        return None
2490-    if re.match(r'^(?:[a-zA-Z][a-zA-Z0-9+-.]*:)?//', path):
2491-        return path
2492-    if isinstance(base, bytes):
2493-        base = base.decode()
2494-    if not isinstance(base, str) or not re.match(
2495-            r'^(?:https?:)?//', base):
2496-        return None
2497-    return urllib.parse.urljoin(base, path)
2498-
2499-
2500-class HEADRequest(urllib.request.Request):
2501-    def get_method(self):
1815:def determine_ext(url, default_ext='unknown_video'):
1816-    if url is None or '.' not in url:
1817-        return default_ext
1818-    guess = url.partition('?')[0].rpartition('.')[2]
1819-    if re.match(r'^[A-Za-z0-9]+$', guess):
1820-        return guess
1821-    # Try extract ext from URLs like http://example.com/foo/bar.mp4/?download
1822-    elif guess.rstrip('/') in KNOWN_EXTENSIONS:
1823-        return guess.rstrip('/')
1824-    else:
1825-        return default_ext
1826-
1827-
1828-def subtitles_filename(filename, sub_lang, sub_format, expected_real_ext=None):
1829-    return replace_extension(filename, sub_lang + '.' + sub_format, expected_real_ext)
--
2476:def url_basename(url):
2477-    path = urllib.parse.urlparse(url).path
2478-    return path.strip('/').split('/')[-1]
2479-
2480-
2481-def base_url(url):
2482-    return re.match(r'https?://[^?#&]+/', url).group()
2483-
2484-
2485-def urljoin(base, path):
2486-    if isinstance(path, bytes):
2487-        path = path.decode()
2488-    if not isinstance(path, str) or not path:
2489-        return None
2490-    if re.match(r'^(?:[a-zA-Z][a-zA-Z0-9+-.]*:)?//', path):
--
3089:def update_url_query(url, query):
3090-    if not query:
3091-        return url
3092-    parsed_url = urllib.parse.urlparse(url)
3093-    qs = urllib.parse.parse_qs(parsed_url.query)
3094-    qs.update(query)
3095-    return urllib.parse.urlunparse(parsed_url._replace(
3096-        query=urllib.parse.urlencode(qs, True)))
3097-
3098-
3099-def update_Request(req, url=None, data=None, headers=None, query=None):
3100-    req_headers = req.headers.copy()
3101-    req_headers.update(headers or {})
3102-    req_data = data or req.data
3103-    req_url = update_url_query(url or req.get_full_url(), query)
--
3564:def urlhandle_detect_ext(url_handle):
3565-    getheader = url_handle.headers.get
3566-
3567-    cd = getheader('Content-Disposition')
3568-    if cd:
3569-        m = re.match(r'attachment;\s*filename="(?P<filename>[^"]+)"', cd)
3570-        if m:
3571-            e = determine_ext(m.group('filename'), default_ext=None)
3572-            if e:
3573-                return e
3574-
3575-    return mimetype2ext(getheader('Content-Type'))
3576-
3577-
3578-def encode_data_uri(data, mime_type):
31:    base_url,
32-    caesar,
33-    clean_html,
--
118:    url_basename,
119-    url_or_none,
120-    urlencode_postdata,
--
553:    def test_url_basename(self):
554:        self.assertEqual(url_basename('http://foo.de/'), '')
555:        self.assertEqual(url_basename('http://foo.de/bar/baz'), 'baz')
556:        self.assertEqual(url_basename('http://foo.de/bar/baz?x=y'), 'baz')
557:        self.assertEqual(url_basename('http://foo.de/bar/baz#x=y'), 'baz')
558:        self.assertEqual(url_basename('http://foo.de/bar/baz/'), 'baz')
559-        self.assertEqual(
560:            url_basename('http://media.w3.org/2010/05/sintel/trailer.mp4'),
561-            'trailer.mp4')
562-
563:    def test_base_url(self):
564:        self.assertEqual(base_url('http://foo.de/'), 'http://foo.de/')
565:        self.assertEqual(base_url('http://foo.de/bar'), 'http://foo.de/')
566:        self.assertEqual(base_url('http://foo.de/bar/'), 'http://foo.de/bar/')
567:        self.assertEqual(base_url('http://foo.de/bar/baz'), 'http://foo.de/bar/')
568:        self.assertEqual(base_url('http://foo.de/bar/baz?x=z/x/c'), 'http://foo.de/bar/')
569-
570:    def test_urljoin(self):
571-        self.assertEqual(urljoin('http://foo.de/', '/a/b/c.txt'), 'http://foo.de/a/b/c.txt')
572-        self.assertEqual(urljoin(b'http://foo.de/', '/a/b/c.txt'), 'http://foo.de/a/b/c.txt')
7a5c1cfe9 Completely change project name to yt-dlp (#85)
53d26f240 [skip travis] revert automerge for now
3ca3f77f9 [skip travis] adding automerge support
cefecac12 [skip travis] renaming
02dc0a36b [utils] Introduce base_url
02dc0a36b [utils] Introduce base_url
yt_dlp/utils.py:816:        r'&([^&;]+;)', lambda m: _htmlentity_transform(m.group(1)), s)
yt_dlp/utils.py:2482:    return re.match(r'https?://[^?#&]+/', url).group()

~~~

#### 4. bash

~~~
cd /testbed; grep -rnw "base_url(\|utils.*base_url\|    base_url," --include=*.py yt_dlp; grep -rn "[^_a-z.]base_url(" --include=*.py yt_dlp; grep -n "mpd_base_url\|base_url\|fragment_base_url" yt_dlp/extractor/common.py; grep -n "def test_parse_mpd_formats" -A25 test/test_InfoExtractor.py; ls test/testdata/mpd
~~~

**Result 4**

~~~
exit code 0, 0.2s
yt_dlp/downloader/f4m.py:301:                base_url, bootstrap_url)
yt_dlp/extractor/tvnow.py:600:        base_url, show_id = self._match_valid_url(url).groups()
yt_dlp/extractor/iwara.py:231:                base_url, page)
yt_dlp/extractor/zoom.py:28:        base_url, play_id = self._match_valid_url(url).groups()
yt_dlp/extractor/itv.py:8:    base_url,
yt_dlp/extractor/funimation.py:329:        base_url, locale, display_id = self._match_valid_url(url).groups()
yt_dlp/extractor/twitch.py:17:    base_url,
yt_dlp/extractor/br.py:85:        base_url, display_id = self._match_valid_url(url).groups()
yt_dlp/extractor/common.py:38:    base_url,
yt_dlp/extractor/common.py:3544:                base_url, self._proto_relative_url(source.get('file')))
yt_dlp/extractor/pornhub.py:601:                base_url, item_id, note, query={'page': num})
yt_dlp/extractor/vvvvid.py:261:        base_url, show_id, show_title = self._match_valid_url(url).groups()
yt_dlp/extractor/icareus.py:84:        base_url, temp_id = self._match_valid_url(url).groups()
yt_dlp/extractor/rcs.py:8:    base_url,
yt_dlp/extractor/panopto.py:331:                base_url, '/Pages/Viewer/DeliveryInfo.aspx', video_id, fatal=False,
yt_dlp/extractor/panopto.py:378:        base_url, video_id = self._match_valid_url(url).group('base_url', 'id')
yt_dlp/extractor/panopto.py:380:            base_url, '/Pages/Viewer/DeliveryInfo.aspx', video_id,
yt_dlp/extractor/panopto.py:459:            base_url, f'/Api/SessionLists/{session_list_id}?collections[0].maxCount=500&collections[0].name=items', playlist_id)
yt_dlp/extractor/panopto.py:478:        base_url, playlist_id = self._match_valid_url(url).group('base_url', 'id')
yt_dlp/extractor/panopto.py:540:            base_url, '/Services/Data.svc/GetSessions', f'{display_id} page {page+1}',
yt_dlp/extractor/panopto.py:564:            base_url, '/Services/Data.svc/GetFolderInfo', folder_id,
yt_dlp/extractor/gedidigital.py:5:    base_url,
yt_dlp/utils.py:2481:def base_url(url):
yt_dlp/extractor/itv.py:197:                'url': urljoin(base_url(thumbnail_url), url_basename(thumbnail_url)),
yt_dlp/extractor/twitch.py:488:        base = base_url(storyboard_json_url)
yt_dlp/extractor/common.py:2660:            xspf_base_url=base_url(xspf_url))
yt_dlp/extractor/common.py:2725:        mpd_base_url = base_url(mpd_url)
yt_dlp/extractor/rcs.py:335:            urls[i] = urljoin(base_url(e), url_basename(e))
yt_dlp/extractor/gedidigital.py:115:            urls[i] = urljoin(base_url(e), url_basename(e))
25:from ..downloader.f4m import get_base_url, remove_encrypted_media
38:    base_url,
168:                    * fragment_base_url
176:                                 fragment_base_url must be present. Here is
180:                                            fragment_base_url
2058:        manifest_base_url = get_base_url(manifest)
2090:                    else ((manifest_base_url or '/'.join(manifest_url.split('/')[:-1])) + '/' + media_url))
2660:            xspf_base_url=base_url(xspf_url))
2662:    def _parse_xspf(self, xspf_doc, playlist_id, xspf_url=None, xspf_base_url=None):
2681:                format_url = urljoin(xspf_base_url, location.text)
2725:        mpd_base_url = base_url(mpd_url)
2728:            mpd_doc, mpd_id, mpd_base_url, mpd_url)
2737:            self, mpd_doc, mpd_id=None, mpd_base_url='', mpd_url=None):
2854:                    base_url = ''
2856:                        base_url_e = element.find(_add_ns('BaseURL'))
2857:                        if try_call(lambda: base_url_e.text) is not None:
2858:                            base_url = base_url_e.text + base_url
2859:                            if re.match(r'^https?://', base_url):
2861:                    if mpd_base_url and base_url.startswith('/'):
2862:                        base_url = urllib.parse.urljoin(mpd_base_url, base_url)
2863:                    elif mpd_base_url and not re.match(r'^https?://', base_url):
2864:                        if not mpd_base_url.endswith('/'):
2865:                            mpd_base_url += '/'
2866:                        base_url = mpd_base_url + base_url
3047:                            'url': mpd_url or base_url,
3048:                            'fragment_base_url': base_url,
3064:                        f['url'] = base_url
3204:    def _parse_html5_media_entries(self, base_url, webpage, video_id, m3u8_id=None, m3u8_entry_protocol='m3u8_native', mpd_id=None, preference=None, quality=None):
3206:            return urljoin(base_url, item_url)
3325:                f.setdefault('http_headers', {})['Referer'] = base_url
3400:        http_base_url = '%s%s:%s' % ('http', mobj.group('s') or '', url_base)
3404:            m_url = f'{http_base_url}/{manifest}'
3469:                             m3u8_id=None, mpd_id=None, rtmp_params=None, base_url=None):
3492:                mpd_id=mpd_id, rtmp_params=rtmp_params, base_url=base_url)
3505:                    track_url = urljoin(base_url, track.get('file'))
3516:                'thumbnail': urljoin(base_url, self._proto_relative_url(video_data.get('image'))),
3537:                                m3u8_id=None, mpd_id=None, rtmp_params=None, base_url=None):
3544:                base_url, self._proto_relative_url(source.get('file')))
1044:    def test_parse_mpd_formats(self):
1045-        _TEST_CASES = [
1046-            (
1047-                # https://github.com/ytdl-org/youtube-dl/issues/13919
1048-                # Also tests duplicate representation ids, see
1049-                # https://github.com/ytdl-org/youtube-dl/issues/15111
1050-                'float_duration',
1051-                'http://unknown/manifest.mpd',  # mpd_url
1052-                None,  # mpd_base_url
1053-                [{
1054-                    'manifest_url': 'http://unknown/manifest.mpd',
1055-                    'ext': 'm4a',
1056-                    'format_id': '318597',
1057-                    'format_note': 'DASH audio',
1058-                    'protocol': 'http_dash_segments',
1059-                    'acodec': 'mp4a.40.2',
1060-                    'vcodec': 'none',
1061-                    'tbr': 61.587,
1062-                }, {
1063-                    'manifest_url': 'http://unknown/manifest.mpd',
1064-                    'ext': 'mp4',
1065-                    'format_id': '318597',
1066-                    'format_note': 'DASH video',
1067-                    'protocol': 'http_dash_segments',
1068-                    'acodec': 'none',
1069-                    'vcodec': 'avc1.42001f',
float_duration.mpd
subtitles.mpd
unfragmented.mpd
urls_only.mpd

~~~

**Assistant**

~~~
Confirmed: `base_url()` stops at the first `&`. The MPD's relative segment URLs are therefore resolved against the directory above the token, which drops the token and gives the 403. Tests first.
~~~

#### 5. edit

~~~
{
 "path": "/testbed/test/test_utils.py",
 "old": "        self.assertEqual(base_url('http://foo.de/bar/baz?x=z/x/c'), 'http://foo.de/bar/')\n",
 "new": "        self.assertEqual(base_url('http://foo.de/bar/baz?x=z/x/c'), 'http://foo.de/bar/')\n        self.assertEqual(base_url('http://foo.de/bar/baz#x=z/x/c'), 'http://foo.de/bar/')\n        self.assertEqual(base_url('http://foo.de/bar/baz?x=z&y=/x/c'), 'http://foo.de/bar/')\n        self.assertEqual(base_url('http://foo.de/bar/baz&x=z'), 'http://foo.de/bar/')\n        self.assertEqual(base_url('http://foo.de/bar/baz&x=z&w=y/x/c'), 'http://foo.de/bar/baz&x=z&w=y/x/')\n        self.assertEqual(base_url('http://foo.de/bar/baz&x=z/c?w=y&v=/u'), 'http://foo.de/bar/baz&x=z/')\n        # https://github.com/yt-dlp/yt-dlp/issues/4187\n        for base in (\n            'https://dplus-it-cloudfront.prod-vod.h264.io/90902a8f-ca80-4385-9c88-e8d81407253e/dbcb9fcb-ba71-4f73-b959-976b88227cb6/dash_clear_fmp4/x-discovery-token=Expires=1656240923&KeyName=primary&Signature=iida0AdPfjG2eZmWfIjPZ0SqU3U/',\n            'https://dplus-it-google-v2.prod-vod.h264.io/90902a8f-ca80-4385-9c88-e8d81407253e/dbcb9fcb-ba71-4f73-b959-976b88227cb6/dash_clear_fmp4/x-goog-token=Expires=1656241208&KeyName=prod-sign-url-key-eu&Signature=h6ET8IWbm5cz_jq0YZLRbtegYLo/',\n            'https://dplus-it-prod-vod.akamaized.net/90902a8f-ca80-4385-9c88-e8d81407253e/dbcb9fcb-ba71-4f73-b959-976b88227cb6/dash_clear_fmp4/hdntl=exp=1656241315~acl=/90902a8f-ca80-4385-9c88-e8d81407253e/dbcb9fcb-ba71-4f73-b959-976b88227cb6/dash_clear_fmp4/*~data=hdntl~hmac=ab864b1d7baf327ba03d13c89c296efd0c7c20c963a4c6a7e4c9ef09d5043739/',\n        ):\n            self.assertEqual(base_url(base + 'master.mpd'), base)\n"
}
~~~

**Result 5**

~~~
Edited /testbed/test/test_utils.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. bash

~~~
cd /testbed; python -m pytest -q test/test_utils.py -k base_url 2>&1 | tail -15; grep -rn "4187" test/ yt_dlp | head
~~~

**Result 6**

~~~
exit code 0, 1.0s
        self.assertEqual(base_url('http://foo.de/bar/'), 'http://foo.de/bar/')
        self.assertEqual(base_url('http://foo.de/bar/baz'), 'http://foo.de/bar/')
        self.assertEqual(base_url('http://foo.de/bar/baz?x=z/x/c'), 'http://foo.de/bar/')
        self.assertEqual(base_url('http://foo.de/bar/baz#x=z/x/c'), 'http://foo.de/bar/')
        self.assertEqual(base_url('http://foo.de/bar/baz?x=z&y=/x/c'), 'http://foo.de/bar/')
        self.assertEqual(base_url('http://foo.de/bar/baz&x=z'), 'http://foo.de/bar/')
>       self.assertEqual(base_url('http://foo.de/bar/baz&x=z&w=y/x/c'), 'http://foo.de/bar/baz&x=z&w=y/x/')
E       AssertionError: 'http://foo.de/bar/' != 'http://foo.de/bar/baz&x=z&w=y/x/'
E       - http://foo.de/bar/
E       + http://foo.de/bar/baz&x=z&w=y/x/

test/test_utils.py:572: AssertionError
=========================== short test summary info ============================
FAILED test/test_utils.py::TestUtil::test_base_url - AssertionError: 'http://...
====================== 1 failed, 104 deselected in 0.39s =======================
test/test_utils.py:574:        # https://github.com/yt-dlp/yt-dlp/issues/4187
yt_dlp/extractor/nytimes.py:165:            'description': 'md5:bce877fd9e3444990cb141875fab0028',
yt_dlp/extractor/radiobremen.py:12:        'url': 'http://www.radiobremen.de/mediathek/?id=141876',
yt_dlp/extractor/radiobremen.py:14:            'id': '141876',
yt_dlp/extractor/ooyala.py:138:            # From http://community.plm.automation.siemens.com/t5/News-NX-Manufacturing/Tool-Path-Divide/ba-p/4187
yt_dlp/extractor/people.py:18:            'uploader_id': '416418724',
yt_dlp/extractor/people.py:28:            'http://players.brightcove.net/416418724/default_default/index.html?videoId=ref:%s'
yt_dlp/extractor/dvtv.py:30:            'timestamp': 1418792400,
yt_dlp/extractor/dvtv.py:45:                'timestamp': 1418760010,
yt_dlp/extractor/dvtv.py:55:                'timestamp': 1418760010,

~~~

**Assistant**

~~~
It fails for the issue's reason. The issue number in my test comment isn't something the issue text gives, so I'll remove it, then make the fix.
~~~

#### 7. edit

~~~
{
 "path": "/testbed/test/test_utils.py",
 "old": "        # https://github.com/yt-dlp/yt-dlp/issues/4187\n",
 "new": "        # DiscoveryPlusItaly: CDN token in the path\n"
}
~~~

**Result 7**

~~~
Edited /testbed/test/test_utils.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "/testbed/yt_dlp/utils.py",
 "old": "    return re.match(r'https?://[^?#&]+/', url).group()",
 "new": "    return re.match(r'https?://[^?#]+/', url).group()"
}
~~~

**Result 8**

~~~
Edited /testbed/yt_dlp/utils.py (1 replacement(s)).
~~~

#### 9. bash

~~~
cd /testbed; python -m pytest -q test/test_utils.py test/test_InfoExtractor.py test/test_YoutubeDL.py test/test_all_urls.py 2>&1 | tail -8
python - <<'E'
from unittest import mock
from yt_dlp import YoutubeDL
from yt_dlp.extractor.dplay import DiscoveryPlusItalyIE
from yt_dlp.downloader.dash import DashSegmentsFD
import xml.etree.ElementTree as ET
y=YoutubeDL({'quiet':True}); ie=DiscoveryPlusItalyIE(y)
doc=ET.parse('test/testdata/mpd/float_duration.mpd').getroot()
u='https://dplus-it-cloudfront.prod-vod.h264.io/a/dash_clear_fmp4/x-discovery-token=Expires=1656240923&KeyName=primary&Signature=iida0/master.mpd'
h=mock.Mock(); h.geturl.return_value=u
with mock.patch.object(ie,'_download_xml_handle',return_value=(doc,h)):
    f=ie._extract_mpd_formats(u,'x')[0]
print(next(DashSegmentsFD(y,y.params)._get_fragments(f,{'fragment_index':0}))['url'])
E
git diff --stat
~~~

**Result 9**

~~~
exit code 0, 13.9s
test/test_YoutubeDL.py::TestYoutubeDL::test_prepare_outtmpl_and_filename
test/test_YoutubeDL.py::TestYoutubeDL::test_prepare_outtmpl_and_filename
test/test_YoutubeDL.py::TestYoutubeDL::test_prepare_outtmpl_and_filename
  /testbed/yt_dlp/utils.py:2567: DeprecationWarning: datetime.datetime.utcfromtimestamp() is deprecated and scheduled for removal in a future version. Use timezone-aware objects to represent datetimes in UTC: datetime.datetime.fromtimestamp(timestamp, datetime.UTC).
    datetime_object = datetime.datetime.utcfromtimestamp(timestamp)

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
====================== 156 passed, 87 warnings in 12.99s =======================
https://dplus-it-cloudfront.prod-vod.h264.io/a/dash_clear_fmp4/x-discovery-token=Expires=1656240923&KeyName=primary&Signature=iida0/ai_318597.mp4d
 test/test_utils.py | 12 ++++++++++++
 yt_dlp/utils.py    |  2 +-
 2 files changed, 13 insertions(+), 1 deletion(-)

~~~

**Assistant**

~~~
I found and fixed the likely cause of the 403 on DiscoveryPlusItaly. It was a bug in how yt-dlp builds segment URLs, not something in the DiscoveryPlus extractor itself. There's no network here, so I couldn't try a real download.

**Cause:** the CloudFront and Google CDN links carry their access token inside the URL path, for example `…/x-discovery-token=Expires=…&KeyName=…&Signature=…/master.mpd`. The helper `base_url()` in `yt_dlp/utils.py` stopped at the first `&`, as if the query string began there. Every video segment was then requested without the token, and the server refused it. The Akamai links worked because their token contains no `&`.

**Fix:** `base_url()` now stops only at `?` or `#`, since `&` is a valid character in a path. This is a one-character change to its pattern. It applies to every DASH manifest and to the few other extractors that use the helper.

**Tests:**
- I extended `test_base_url` with the three manifest URLs from the issue, plus cases for `&` in the path, in the last part of the path and in the query. It failed before the fix and passes now.
- The utils, InfoExtractor, YoutubeDL and URL-matching test files all pass (156 tests).
- I also ran the Italian extractor's manifest parsing on a sample manifest with a CloudFront-style URL, and the segment URL now keeps the full token.
~~~

Session completed.
