# SWE-yt-dlp-9862 Trajectory

---

**Exported:** 2026-12-11T07:23:11.043Z

---

## SWE Benchmark Metadata

- **instanceId:** yt-dlp__yt-dlp-9862
- **repo:** yt-dlp/yt-dlp
- **baseCommit:** 39bc699d2e6e39b26af028cc09a7b1d460d00e31
- **taskIndex:** 56
- **status:** completed

---

## Execution Metrics
| Metric | Value |
|---|---:|
| Prompt tokens | 0 |
| Completion tokens | 0 |
| Total tokens | 1024750 |
| Credits consumed | 0.495203 |
| Total execution time | 2m 29s |

---

## Complete Raw Conversation

# Chat Session Export

**Exported:** 2026-12-11T07:23:11.036Z

## 👤 **User**

The current working directory is already provisioned by the benchmark host at exactly the task base commit, with one reachable commit and no Git remotes. Work only in this isolated local source tree.

Do not add Git remotes, clone, fetch, or pull. Do not access GitHub, GitHub APIs, upstream pull requests, commits, patches, or issue solutions. Do not use curl/wget or web-search tools. The benchmark runtime blocks outbound tools and commands.

Do not read or update agent memory or consult Git commit history. Use git status and git diff only for the current working tree.

Fix the issue using only the problem statement and the isolated local source tree. Generate yt-dlp__yt-dlp-9862.patch from the git diff,verify that git diff yt-dlp__yt-dlp-9862.patch contains only implementation or production files and no test files or test artifacts and then place it at this exact path: /Users/mandixit5/Documents/running-swe-polybench6/swe-results/yt-dlp__yt-dlp-9862.patch.

Repository: yt-dlp/yt-dlp
Base Commit: 39bc699d2e6e39b26af028cc09a7b1d460d00e31
Problem: `--simulate` doesn't accurately simulate downloading under certain conditions
### DO NOT REMOVE OR SKIP THE ISSUE TEMPLATE

- [X] I understand that I will be **blocked** if I *intentionally* remove or skip any mandatory\* field

### Checklist

- [X] I'm reporting a bug unrelated to a specific site
- [X] I've verified that I have **updated yt-dlp to nightly or master** ([update instructions](https://github.com/yt-dlp/yt-dlp#update-channels))
- [X] I've checked that all provided URLs are playable in a browser with the same IP and same login details
- [X] I've checked that all URLs and arguments with special characters are [properly quoted or escaped](https://github.com/yt-dlp/yt-dlp/wiki/FAQ#video-url-contains-an-ampersand--and-im-getting-some-strange-output-1-2839-or-v-is-not-recognized-as-an-internal-or-external-command)
- [X] I've searched [known issues](https://github.com/yt-dlp/yt-dlp/issues/3766) and the [bugtracker](https://github.com/yt-dlp/yt-dlp/issues?q=) for similar issues **including closed ones**. DO NOT post duplicates
- [X] I've read the [guidelines for opening an issue](https://github.com/yt-dlp/yt-dlp/blob/master/CONTRIBUTING.md#opening-an-issue)

### Provide a description that is worded well enough to be understood

When running a yt-dlp command with `--simulate` (and without an `-f` arg), the default format selection differs from an unsimulated run under any of these conditions:
- ffmpeg is not available
- the outtmpl is `-`
- the URL is for a livestream (and `--live-from-start` was not passed)

A dry-run/simulate option should actually simulate the behaviour that will occur when downloading.
This behaviour is currently undocumented. Either the behaviour should be changed or at the very least be documented.

---

*Copying initial discussion: https://github.com/yt-dlp/yt-dlp/pull/9805#discussion_r1588171627*

It looks like we can trace this logic back to https://github.com/ytdl-org/youtube-dl/commit/0017d9ad6de831384e74db14a821e4c94020c9ac

Back then, upstream's default format spec was only `best` if ffmpeg was not available. So a simulated run would result in a "requested formats not available" error if ffmpeg was not available and there was no combined video+audio format available. This `simulate` check seems to be added so that you could print json without having to manually pass `-f bv+ba` or `-f bv` etc in this scenario -- see the linked upstream PR

### Provide verbose output that clearly demonstrates the problem

- [X] Run **your** yt-dlp command with **-vU** flag added (`yt-dlp -vU `)
- [ ] If using API, add `'verbose': True` to `YoutubeDL` params instead
- [X] Copy the WHOLE output (starting with `[debug] Command-line config`) and insert it below

### Complete Verbose Output

```shell
[debug] Command-line config: ['-vU', '--simulate', 'https://www.youtube.com/watch?v=2yJgwwDcgV8']
[debug] Encodings: locale cp1252, fs utf-8, pref cp1252, out utf-8, error utf-8, screen utf-8
[debug] yt-dlp version master@2024.04.28.221944 from yt-dlp/yt-dlp-master-builds [ac817bc83] (win_exe)
[debug] Python 3.8.10 (CPython AMD64 64bit) - Windows-10-10.0.22631-SP0 (OpenSSL 1.1.1k  25 Mar 2021)
[debug] exe versions: none
[debug] Optional libraries: Cryptodome-3.20.0, brotli-1.1.0, certifi-2024.02.02, curl_cffi-0.5.10, mutagen-1.47.0, requests-2.31.0, sqlite3-3.35.5, urllib3-2.2.1, websockets-12.0
[debug] Proxy map: {}
[debug] Request Handlers: urllib, requests, websockets, curl_cffi
[debug] Loaded 1810 extractors
[debug] Fetching release info: https://api.github.com/repos/yt-dlp/yt-dlp-master-builds/releases/latest
Latest version: master@2024.04.28.221944 from yt-dlp/yt-dlp-master-builds
yt-dlp is up to date (master@2024.04.28.221944 from yt-dlp/yt-dlp-master-builds)
[youtube] Extracting URL: https://www.youtube.com/watch?v=2yJgwwDcgV8
[youtube] 2yJgwwDcgV8: Downloading webpage
[youtube] 2yJgwwDcgV8: Downloading ios player API JSON
[youtube] 2yJgwwDcgV8: Downloading android player API JSON
WARNING: [youtube] Skipping player responses from android clients (got player responses for video "aQvGIIdgFDM" instead of "2yJgwwDcgV8")
[debug] Loading youtube-nsig.7d1f7724 from cache
[debug] [youtube] Decrypted nsig ZyUwo2vdMccktm7tN0 => ZvGvrjLHlKzcbw
[debug] Loading youtube-nsig.7d1f7724 from cache
[debug] [youtube] Decrypted nsig vYdxycJ0vBBgWEBA_9 => Etq9qDUH370hPg
[youtube] 2yJgwwDcgV8: Downloading m3u8 information
[debug] Sort order given by extractor: quality, res, fps, hdr:12, source, vcodec:vp9.2, channels, acodec, lang, proto
[debug] Formats sorted by: hasvid, ie_pref, quality, res, fps, hdr:12(7), source, vcodec:vp9.2(10), channels, acodec, lang, proto, size, br, asr, vext, aext, hasaud, id
[debug] Default format spec: bestvideo*+bestaudio/best
[info] 2yJgwwDcgV8: Downloading 1 format(s): 244+251
```

---

## 🤖 **Slingshot**

*11/12/2026, 12:50:42*

## Agent Execution Steps

1. **Tool call: register_tools**
Input:
```json
{
  "tool_names": [
    "get_workspace_files_list",
    "grep",
    "read_file",
    "edit_file",
    "run_terminal_command",
    "write_file"
  ],
  "toolPurpose": "- I need to inspect the isolated task checkout, locate the format-selection implementation, modify the production code, run focused verification, inspect the working-tree diff/status, and write the required patch artifact."
}
```
Output:
```
Tools [get_workspace_files_list, grep, read_file, edit_file, run_terminal_command, write_file] are now registered and immediately available for usage.
```

2. **Tool call: get_workspace_files_list**
Input:
```json
{
  "folderPaths": [
    "/"
  ],
  "maxTokens": 12000,
  "toolPurpose": "- I need to list the repository structure at the explicitly specified task checkout `/` to identify the relevant production files and project test commands without accessing any other location."
}
```
Output:
```
The workspace folder structure was very large so it has been truncated to reduce the context length. If you need further information about any missing files/folders use the get_filenames_using_content_search tool to perform a semantic search that searches workspace based on a search query.
Here is the complete workspace folder structure for your reference:
- running-swe-polybench6
  - .agent
  - run1
  - swe-results
    - huggingface__transformers-22158.patch
    - huggingface__transformers-22458.patch
    - huggingface__transformers-22649.patch
    - huggingface__transformers-22920.patch
    - huggingface__transformers-23126.patch
    - huggingface__transformers-23141.patch
    - huggingface__transformers-23796.patch
    - huggingface__transformers-24238.patch
    - huggingface__transformers-25636.patch
    - huggingface__transformers-25765.patch
    - huggingface__transformers-25884.patch
    - huggingface__transformers-26164.patch
    - huggingface__transformers-26568.patch
    - huggingface__transformers-26752.patch
    - huggingface__transformers-26839.patch
    - huggingface__transformers-27114.patch
    - huggingface__transformers-27463.patch
    - huggingface__transformers-27663.patch
    - huggingface__transformers-27717.patch
    - huggingface__transformers-28071.patch
    - huggingface__transformers-28115.patch
    - huggingface__transformers-28398.patch
    - huggingface__transformers-28517.patch
    - huggingface__transformers-28535.patch
    - huggingface__transformers-28563.patch
    - huggingface__transformers-29311.patch
    - huggingface__transformers-29449.patch
    - huggingface__transformers-29519.patch
    - huggingface__transformers-29563.patch
    - huggingface__transformers-29675.patch
    - huggingface__transformers-29688.patch
    - huggingface__transformers-30556.patch
    - huggingface__transformers-30602.patch
    - huggingface__transformers-30899.patch
    - huggingface__transformers-30934.patch
    - huggingface__transformers-30964.patch
    - huggingface__transformers-31217.patch
    - huggingface__transformers-31448.patch
    - huggingface__transformers-31646.patch
    - langchain-ai__langchain-19331.patch
    - langchain-ai__langchain-20064.patch
    - langchain-ai__langchain-3367.patch
    - langchain-ai__langchain-4009.patch
    - langchain-ai__langchain-4103.patch
    - langchain-ai__langchain-4420.patch
    - langchain-ai__langchain-4579.patch
    - langchain-ai__langchain-4646.patch
    - langchain-ai__langchain-5450.patch
    - langchain-ai__langchain-5584.patch
    - langchain-ai__langchain-5609.patch
    - yt-dlp__yt-dlp-4841.patch
    - yt-dlp__yt-dlp-5195.patch
  - trajs
    - huggingface__transformers-22158.md
    - huggingface__transformers-22458.md
    - huggingface__transformers-22649.md
    - huggingface__transformers-22920.md
    - huggingface__transformers-23126.md
    - huggingface__transformers-23141.md
    - huggingface__transformers-23223.md
    - huggingface__transformers-23796.md
    - huggingface__transformers-24238.md
    - huggingface__transformers-25636.md
    - huggingface__transformers-25765.md
    - huggingface__transformers-25884.md
    - huggingface__transformers-26164.md
    - huggingface__transformers-26568.md
    - huggingface__transformers-26752.md
    - huggingface__transformers-26839.md
    - huggingface__transformers-27114.md
    - huggingface__transformers-27463.md
    - huggingface__transformers-27663.md
    - huggingface__transformers-27717.md
    - huggingface__transformers-28071.md
    - huggingface__transformers-28115.md
    - huggingface__transformers-28398.md
    - huggingface__transformers-28517.md
    - huggingface__transformers-28535.md
    - huggingface__transformers-28563.md
    - huggingface__transformers-29311.md
    - huggingface__transformers-29449.md
    - huggingface__transformers-29519.md
    - huggingface__transformers-29563.md
    - huggingface__transformers-29675.md
    - huggingface__transformers-29688.md
    - huggingface__transformers-30556.md
    - huggingface__transformers-30602.md
    - huggingface__transformers-30899.md
    - huggingface__transformers-30934.md
    - huggingface__transformers-30964.md
    - huggingface__transformers-31217.md
    - huggingface__transformers-31448.md
    - huggingface__transformers-31646.md
    - langchain-ai__langchain-19331.md
    - langchain-ai__langchain-20064.md
    - langchain-ai__langchain-3367.md
    - langchain-ai__langchain-4009.md
    - langchain-ai__langchain-4103.md
    - langchain-ai__langchain-4420.md
    - langchain-ai__langchain-4579.md
    - langchain-ai__langchain-4646.md
    - langchain-ai__langchain-5450.md
    - langchain-ai__langchain-5584.md
    - langchain-ai__langchain-5609.md
    - yt-dlp__yt-dlp-4841.md
  - yt-dlp__yt-dlp-5195
    - .editorconfig
    - .github
      - FUNDING.yml
      - ISSUE_TEMPLATE
        - 1_broken_site.yml
        - 2_site_support_request.yml
        - 3_site_feature_request.yml
        - 4_bug_report.yml
        - 5_feature_request.yml
        - 6_question.yml
        - config.yml
      - ISSUE_TEMPLATE_tmpl
        - 1_broken_site.yml
        - 2_site_support_request.yml
        - 3_site_feature_request.yml
        - 4_bug_report.yml
        - 5_feature_request.yml
        - 6_question.yml
      - PULL_REQUEST_TEMPLATE.md
      - banner.svg
      - workflows
        - build.yml
        - core.yml
        - download.yml
        - quick-test.yml
    - CONTRIBUTING.md
    - CONTRIBUTORS
    - Changelog.md
    - Collaborators.md
    - LICENSE
    - MANIFEST.in
    - Makefile
    - README.md
    - devscripts
      - SizeOfImage.patch
      - SizeOfImage_w.patch
      - __init__.py
      - bash-completion.in
      - bash-completion.py
      - check-porn.py
      - fish-completion.in
      - fish-completion.py
      - generate_aes_testdata.py
      - lazy_load_template.py
      - logo.ico
      - make_contributing.py
      - make_issue_template.py
      - make_lazy_extractors.py
      - make_readme.py
      - make_supportedsites.py
      - prepare_manpage.py
      - run_tests.bat
      - run_tests.sh
      - set-variant.py
      - update-formulae.py
      - update-version.py
      - utils.py
      - zsh-completion.in
      - zsh-completion.py
    - pyinst.py
    - requirements.txt
    - setup.cfg
    - setup.py
    - supportedsites.md
    - test
      - __init__.py
      - helper.py
      - parameters.json
      - test_InfoExtractor.py
      - test_YoutubeDL.py
      - test_YoutubeDLCookieJar.py
      - test_aes.py
      - test_age_restriction.py
      - test_all_urls.py
      - test_cache.py
      - test_compat.py
      - test_cookies.py
      - test_download.py
      - test_downloader_http.py
      - test_execution.py
      - test_http.py
      - test_iqiyi_sdk_interpreter.py
      - test_jsinterp.py
      - test_netrc.py
      - test_overwrites.py
      - test_post_hooks.py
      - test_postprocessors.py
      - test_socks.py
      - test_subtitles.py
      - test_update.py.disabled
      - test_utils.py
      - test_verbose_output.py
      - test_write_annotations.py.disabled
      - test_youtube_lists.py
      - test_youtube_misc.py
      - test_youtube_signature.py
      - testdata
        - certificate
          - ca.crt
          - ca.srl
          - client.crt
          - client.csr
          - clientwithencryptedkey.crt
          - clientwithkey.crt
          - instructions.md
        - cookies
          - httponly_cookies.txt
          - malformed_cookies.txt
          - session_cookies.txt
        - f4m
          - custom_base_url.f4m
        - ism
          - ec-3_test.Manifest
          - sintel.Manifest
        - m3u8
          - bipbop_16x9.m3u8
          - img_bipbop_adv_example_fmp4.m3u8
        - mpd
          - float_duration.mpd
          - subtitles.mpd
          - unfragmented.mpd
          - urls_only.mpd
        - thumbnails
          - foo %d bar
            - foo_%d.webp
        - xspf
          - foo_xspf.xspf
      - versions.json
    - yt-dlp.cmd
    - yt-dlp.sh
    - yt_dlp
      - YoutubeDL.py
      - __init__.py
      - __main__.py
      - aes.py
      - cache.py
      - compat
        - __init__.py
        - _deprecated.py
        - _legacy.py
        - compat_utils.py
        - functools.py
        - imghdr.py
      - cookies.py
      - dependencies.py
      - downloader
        - __init__.py
        - common.py
        - dash.py
        - external.py
        - f4m.py
        - fc2.py
        - fragment.py
        - hls.py
        - http.py
        - ism.py
        - mhtml.py
        - niconico.py
        - rtmp.py
        - rtsp.py
        - websocket.py
        - youtube_live_chat.py
      - extractor
        - __init__.py
        - _extractors.py
        - abc.py
        - abcnews.py
        - abcotvs.py
        - abematv.py
        - academicearth.py
        - acast.py
        - acfun.py
        - adn.py
        - adobeconnect.py
        - adobepass.py
        - adobetv.py
        - adultswim.py
        - aenetworks.py
        - afreecatv.py
        - airmozilla.py
        - aliexpress.py
        - aljazeera.py
        - allocine.py
        - alphaporno.py
        - alsace20tv.py
        - alura.py
        - amara.py
        - amazon.py
        - amcnetworks.py
        - americastestkitchen.py
        - amp.py
        - angel.py
        - ant1newsgr.py
        - anvato.py
        - aol.py
        - apa.py
        - aparat.py
        - appleconnect.py
        - applepodcasts.py
        - appletrailers.py
        - archiveorg.py
        - arcpublishing.py
        - ard.py
        - arkena.py
        - arnes.py
        - arte.py
        - asiancrush.py
        - atresplayer.py
        - atscaleconf.py
        - atttechchannel.py
        - atvat.py
        - audimedia.py
        - audioboom.py
        - audiodraft.py
        - audiomack.py
        - audius.py
        - awaan.py
        - aws.py
        - azmedien.py
        - baidu.py
        - banbye.py
        - bandaichannel.py
        - bandcamp.py
        - bannedvideo.py
        - bbc.py
        - beatport.py
        - beeg.py
        - behindkink.py
        - bellmedia.py
        - berufetv.py
        - bet.py
        - bfi.py
        - bfmtv.py
        - bibeltv.py
        - bigflix.py
        - bigo.py
        - bild.py
        - bilibili.py
        - biobiochiletv.py
        - biqle.py
        - bitchute.py
        - bitwave.py
        - blackboardcollaborate.py
        - bleacherreport.py
        - blogger.py
        - bloomberg.py
        - bokecc.py
        - bongacams.py
        - booyah.py
        - bostonglobe.py
        - box.py
        - bpb.py
        - br.py
        - bravotv.py
        - breakcom.py
        - breitbart.py
        - brightcove.py
        - bundesliga.py
        - businessinsider.py
        - buzzfeed.py
        - byutv.py
        - c56.py
        - cableav.py
        - callin.py
        - caltrans.py
        - cam4.py
        - camdemy.py
        - cammodels.py
        - camtasia.py
        - camwithher.py
        - canalalpha.py
        - canalc2.py
        - canalplus.py
        - canvas.py
        - carambatv.py
        - cartoonnetwork.py
        - cbc.py
        - cbs.py
        - cbsinteractive.py
        - cbslocal.py
        - cbsnews.py
        - cbssports.py
        - ccc.py
        - ccma.py
        - cctv.py
        - cda.py
        - cellebrite.py
        - ceskatelevize.py
        - cgtn.py
        - channel9.py
        - charlierose.py
        - chaturbate.py
        - chilloutzone.py
        - chingari.py
        - chirbit.py
        - cinchcast.py
        - cinemax.py
        - ciscolive.py
        - ciscowebex.py
        - cjsw.py
        - cliphunter.py
        - clippit.py
        - cliprs.py
        - clipsyndicate.py
        - closertotruth.py
        - cloudflarestream.py
        - cloudy.py
        - clubic.py
        - clyp.py
        - cmt.py
        - cnbc.py
        - cnn.py
        - comedycentral.py
        - common.py
        - commonmistakes.py
        - commonprotocols.py
        - condenast.py
        - contv.py
        - corus.py
        - coub.py
        - cozytv.py
        - cpac.py
        - cracked.py
        - crackle.py
        - craftsy.py
        - crooksandliars.py
        - crowdbunker.py
        - crunchyroll.py
        - cspan.py
        - ctsnews.py
        - ctv.py
        - ctvnews.py
        - cultureunplugged.py
        - curiositystream.py
        - cwtv.py
        - cybrary.py
        - daftsex.py
        - dailymail.py
        - dailymotion.py
        - dailywire.py
        - damtomo.py
        - daum.py
        - daystar.py
        - dbtv.py
        - dctp.py
        - deezer.py
        - defense.py
        - democracynow.py
        - detik.py
        - dfb.py
        - dhm.py
        - digg.py
        - digitalconcerthall.py
        - digiteka.py
        - discovery.py
        - discoverygo.py
        - disney.py
        - dispeak.py
        - dlive.py
        - doodstream.py
        - dotsub.py
        - douyutv.py
        - dplay.py
        - drbonanza.py
        - dreisat.py
        - drooble.py
        - dropbox.py
        - dropout.py
        - drtuber.py
        - drtv.py
        - dtube.py
        - duboku.py
        - dumpert.py
        - dvtv.py
        - dw.py
        - eagleplatform.py
        - ebaumsworld.py
        - echomsk.py
        - egghead.py
        - ehow.py
        - eighttracks.py
        - einthusan.py
        - eitb.py
        - ellentube.py
        - elonet.py
        - elpais.py
        - embedly.py
        - engadget.py
        - epicon.py
        - epoch.py
        - eporner.py
        - eroprofile.py
        - ertgr.py
        - escapist.py
        - espn.py
        - esri.py
        - europa.py
        - europeantour.py
        - eurosport.py
        - euscreen.py
        - expotv.py
        - expressen.py
        - extractors.py
        - extremetube.py
        - eyedotv.py
        - facebook.py
        - fancode.py
        - faz.py
        - fc2.py
        - fczenit.py
        - fifa.py
        - filmmodu.py
        - filmon.py
        - filmweb.py
        - firsttv.py
        - fivetv.py
        - flickr.py
        - folketinget.py
        - footyroom.py
        - formula1.py
        - fourtube.py
        - fourzerostudio.py
        - fox.py
        - fox9.py
        - foxgay.py
        - foxnews.py
        - foxsports.py
        - fptplay.py
        - franceinter.py
        - francetv.py
        - freesound.py
        - freespeech.py
        - freetv.py
        - frontendmasters.py
        - fujitv.py
        - funimation.py
        - funk.py
        - fusion.py
        - fuyintv.py
        - gab.py
        - gaia.py
        - gameinformer.py
        - gamejolt.py
        - gamespot.py
        - gamestar.py
        - gaskrank.py
        - gazeta.py
        - gdcvault.py
        - gedidigital.py
        - generic.py
        - genericembeds.py
        - gettr.py
        - gfycat.py
        - giantbomb.py
        - giga.py
        - gigya.py
        - glide.py
        - globo.py
        - glomex.py
        - go.py
        - godtube.py
        - gofile.py
        - golem.py
        - goodgame.py
        - googledrive.py
        - googlepodcasts.py
        - googlesearch.py
        - goplay.py
        - gopro.py
        - goshgay.py
        - gotostage.py
        - gputechconf.py
        - gronkh.py
        - groupon.py
        - harpodeon.py
        - hbo.py
        - hearthisat.py
        - heise.py
        - hellporno.py
        - helsinki.py
        - hentaistigma.py
        - hgtv.py
        - hidive.py
        - historicfilms.py
        - hitbox.py
        - hitrecord.py
        - hketv.py
        - holodex.py
        - hotnewhiphop.py
        - hotstar.py
        - howcast.py
        - howstuffworks.py
        - hrfensehen.py
        - hrti.py
        - hse.py
        - huajiao.py
        - huffpost.py
        - hungama.py
        - huya.py
        - hypem.py
        - hytale.py
        - icareus.py
        - ichinanalive.py
        - ign.py
        - iheart.py
        - iltalehti.py
        - imdb.py
        - imggaming.py
        - imgur.py
        - ina.py
        - inc.py
        - indavideo.py
        - infoq.py
        - instagram.py
        - internazionale.py
        - internetvideoarchive.py
        - iprima.py
        - iqiyi.py
        - islamchannel.py
        - israelnationalnews.py
        - itprotv.py
        - itv.py
        - ivi.py
        - ivideon.py
        - iwara.py
        - ixigua.py
        - izlesene.py
        - jable.py
        - jamendo.py
        - jeuxvideo.py
        - jixie.py
        - joj.py
        - jove.py
        - jwplatform.py
        - kakao.py
        - kaltura.py
        - karaoketv.py
        - karrierevideos.py
        - keezmovies.py
        - kelbyone.py
        - ketnet.py
        - khanacademy.py
        - kicker.py
        - kickstarter.py
        - kinja.py
        - kinopoisk.py
        - kompas.py
        - konserthusetplay.py
        - koo.py
        - krasview.py
        - kth.py
        - ku6.py
        - kusi.py
        - kuwo.py
        - la7.py
        - laola1tv.py
        - lastfm.py
        - lbry.py
        - lci.py
        - lcp.py
        - lecture2go.py
        - lecturio.py
        - leeco.py
        - lego.py
        - lemonde.py
        - lenta.py
        - libraryofcongress.py
        - libsyn.py
        - lifenews.py
        - likee.py
        - limelight.py
        - line.py
        - linkedin.py
        - linuxacademy.py
        - liputan6.py
        - litv.py
        - livejournal.py
        - livestream.py
        - livestreamfails.py
        - lnkgo.py
        - localnews8.py
        - lovehomeporn.py
        - lrt.py
        - lynda.py
        - m6.py
        - magentamusik360.py
        - mailru.py
        - mainstreaming.py
        - malltv.py
        - mangomolo.py
        - manoto.py
        - manyvids.py
        - maoritv.py
        - markiza.py
        - massengeschmacktv.py
        - masters.py
        - matchtv.py
        - mdr.py
        - medaltv.py
        - mediaite.py
        - mediaklikk.py
        - medialaan.py
        - mediaset.py
        - mediasite.py
        - mediaworksnz.py
        - medici.py
        - megaphone.py
        - megatvcom.py
        - meipai.py
        - melonvod.py
        - meta.py
        - metacafe.py
        - metacritic.py
        - mgoon.py
        - mgtv.py
        - miaopai.py
        - microsoftembed.py
        - microsoftstream.py
        - microsoftvirtualacademy.py
        - mildom.py
        - minds.py
        - ministrygrid.py
        - minoto.py
        - miomio.py
        - mirrativ.py
        - mirrorcouk.py
        - mit.py
        - mitele.py
        - mixch.py
        - mixcloud.py
        - mlb.py
        - mlssoccer.py
        - mnet.py
        - mocha.py
        - moevideo.py
        - mofosex.py
        - mojvideo.py
        - morningstar.py
        - motherless.py
        - motorsport.py
        - movieclips.py
        - moviepilot.py
        - moview.py
        - moviezine.py
        - movingimage.py
        - msn.py
        - mtv.py
        - muenchentv.py
        - murrtube.py
        - musescore.py
        - musicdex.py
        - mwave.py
        - mxplayer.py
        - mychannels.py
        - myspace.py
        - myspass.py
        - myvi.py
        - myvideoge.py
        - myvidster.py
        - n1.py
        - nate.py
        - nationalgeographic.py
        - naver.py
        - nba.py
        - nbc.py
        - ndr.py
        - ndtv.py
        - nebula.py
        - nerdcubed.py
        - neteasemusic.py
        - netverse.py
        - netzkino.py
        - newgrounds.py
        - newspicks.py
        - newstube.py
        - newsy.py
        - nextmedia.py
        - nexx.py
        - nfb.py
        - nfhsnetwork.py
        - nfl.py
        - nhk.py
        - nhl.py
        - nick.py
        - niconico.py
        - ninecninemedia.py
        - ninegag.py
        - ninenow.py
        - nintendo.py
        - nitter.py
        - njpwworld.py
        - nobelprize.py
        - nonktube.py
        - noodlemagazine.py
        - noovo.py
        - normalboots.py
        - nosnl.py
        - nosvideo.py
        - nova.py
        - novaplay.py
        - nowness.py
        - noz.py
        - npo.py
        - npr.py
        - nrk.py
        - nrl.py
        - ntvcojp.py
        - ntvde.py
        - ntvru.py
        - nuevo.py
        - nuvid.py
        - nytimes.py
        - nzherald.py
        - nzz.py
        - odatv.py
        - odnoklassniki.py
        - oktoberfesttv.py
        - olympics.py
        - on24.py
        - once.py
        - ondemandkorea.py
        - onefootball.py
        - onenewsnz.py
        - onet.py
        - onionstudios.py
        - ooyala.py
        - opencast.py
        - openload.py
        - openrec.py
        - ora.py
        - orf.py
        - outsidetv.py
        - packtpub.py
        - palcomp3.py
        - pandoratv.py
        - panopto.py
        - paramountplus.py
        - parler.py
        - parlview.py
        - patreon.py
        - pbs.py
        - pearvideo.py
        - peekvids.py
        - peertube.py
        - peertv.py
        - peloton.py
        - people.py
        - performgroup.py
        - periscope.py
        - philharmoniedeparis.py
        - phoenix.py
        - photobucket.py
        - piapro.py
        - picarto.py
        - piksel.py
        - pinkbike.py
        - pinterest.py
        - pixivsketch.py
        - pladform.py
        - planetmarathi.py
        - platzi.py
        - playfm.py
        - playplustv.py
        - plays.py
        - playstuff.py
        - playsuisse.py
        - playtvak.py
        - playvid.py
        - playwire.py
        - pluralsight.py
        - plutotv.py
        - podbayfm.py
        - podchaser.py
        - podomatic.py
        - pokemon.py
        - pokergo.py
        - polsatgo.py
        - polskieradio.py
        - popcorntimes.py
        - popcorntv.py
        - porn91.py
        - porncom.py
        - pornez.py
        - pornflip.py
        - pornhd.py
        - pornhub.py
        - pornotube.py
        - pornovoisines.py
        - pornoxo.py
        - prankcast.py
        - premiershiprugby.py
        - presstv.py
        - projectveritas.py
        - prosiebensat1.py
        - prx.py
        - puhutv.py
        - puls4.py
        - pyvideo.py
        - qqmusic.py
        - r7.py
        - radiko.py
        - radiobremen.py
        - radiocanada.py
        - radiode.py
        - radiofrance.py
        - radiojavan.py
        - radiokapital.py
        - radiozet.py
        - radlive.py
        - rai.py
        - raywenderlich.py
        - rbmaradio.py
        - rcs.py
        - rcti.py
        - rds.py
        - redbee.py
        - redbulltv.py
        - reddit.py
        - redgifs.py
        - redtube.py
        - regiotv.py
        - rentv.py
        - restudy.py
        - reuters.py
        - reverbnation.py
        - rice.py
        - rmcdecouverte.py
        - rockstargames.py
        - rokfin.py
        - roosterteeth.py
        - rottentomatoes.py
        - rozhlas.py
        - rte.py
        - rtl2.py
        - rtlnl.py
        - rtnews.py
        - rtp.py
        - rtrfm.py
        - rts.py
        - rtve.py
        - rtvnh.py
        - rtvs.py
        - rtvslo.py
        - ruhd.py
        - rule34video.py
        - rumble.py
        - rutube.py
        - rutv.py
        - ruutu.py
        - ruv.py
        - safari.py
        - saitosan.py
        - samplefocus.py
        - sapo.py
        - savefrom.py
        - sbs.py
        - screen9.py
        - screencast.py
        - screencastomatic.py
        - scrippsnetworks.py
        - scrolller.py
        - scte.py
        - seeker.py
        - senategov.py
        - sendtonews.py
        - servus.py
        - sevenplus.py
        - sexu.py
        - seznamzpravy.py
        - shahid.py
        - shared.py
        - sharevideos.py
        - shemaroome.py
        - showroomlive.py
        - simplecast.py
        - sina.py
        - sixplay.py
        - skeb.py
        - sky.py
        - skyit.py
        - skylinewebcams.py
        - skynewsarabia.py
        - skynewsau.py
        - slideshare.py
        - slideslive.py
        - slutload.py
        - smotrim.py
        - snotr.py
        - sohu.py
        - sonyliv.py
        - soundcloud.py
        - soundgasm.py
        - southpark.py
        - sovietscloset.py
        - spankbang.py
        - spankwire.py
        - spiegel.py
        - spike.py
        - sport5.py
        - sportbox.py
        - sportdeutschland.py
        - spotify.py
        - spreaker.py
        - springboardplatform.py
        - sprout.py
        - srgssr.py
        - srmediathek.py
        - stanfordoc.py
        - startrek.py
        - startv.py
        - steam.py
        - stitcher.py
        - storyfire.py
        - streamable.py
        - streamanity.py
        - streamcloud.py
        - streamcz.py
        - streamff.py
        - streetvoice.py
        - stretchinternet.py
        - stripchat.py
        - stv.py
        - substack.py
        - sunporno.py
        - sverigesradio.py
        - svt.py
        - swrmediathek.py
        - syfy.py
        - syvdk.py
        - sztvhu.py
        - tagesschau.py
        - tass.py
        - tbs.py
        - tdslifeway.py
        - teachable.py
        - teachertube.py
        - teachingchannel.py
        - teamcoco.py
        - teamtreehouse.py
        - techtalks.py
        - ted.py
        - tele13.py
        - tele5.py
        - telebruxelles.py
        - telecinco.py
        - telegraaf.py
        - telegram.py
        - telemb.py
        - telemundo.py
        - telequebec.py
        - teletask.py
        - telewebion.py
        - tempo.py
        - tencent.py
        - tennistv.py
        - tenplay.py
        - testurl.py
        - tf1.py
        - tfo.py
        - theholetv.py
        - theintercept.py
        - theplatform.py
        - thestar.py
        - thesun.py
        - theta.py
        - theweatherchannel.py
        - thisamericanlife.py
        - thisav.py
        - thisoldhouse.py
        - threeqsdn.py
        - threespeak.py
        - tiktok.py
        - tinypic.py
        - tmz.py
        - tnaflix.py
        - toggle.py
        - toggo.py
        - tokentube.py
        - tonline.py
        - toongoggles.py
        - toutv.py
        - toypics.py
        - traileraddict.py
        - triller.py
        - trilulilu.py
        - trovo.py
        - trueid.py
        - trunews.py
        - truth.py
        - trutv.py
        - tube8.py
        - tubetugraz.py
        - tubitv.py
        - tumblr.py
        - tunein.py
        - tunepk.py
        - turbo.py
        - turner.py
        - tv2.py
        - tv24ua.py
        - tv2dk.py
        - tv2hu.py
        - tv4.py
        - tv5mondeplus.py
        - tv5unis.py
        - tva.py
        - tvanouvelles.py
        - tvc.py
        - tver.py
        - tvigle.py
        - tviplayer.py
        - tvland.py
        - tvn24.py
        - tvnet.py
        - tvnoe.py
        - tvnow.py
        - tvopengr.py
        - tvp.py
        - tvplay.py
        - tvplayer.py
        - tweakers.py
        - twentyfourvideo.py
        - twentymin.py
        - twentythreevideo.py
        - twitcasting.py
        - twitch.py
        - twitter.py
        - udemy.py
        - udn.py
        - ufctv.py
        - ukcolumn.py
        - uktvplay.py
        - umg.py
        - unistra.py
        - unity.py
        - unscripted.py
        - uol.py
        - uplynk.py
        - urort.py
        - urplay.py
        - usanetwork.py
        - usatoday.py
        - ustream.py
        - ustudio.py
        - utreon.py
        - varzesh3.py
        - vbox7.py
        - veehd.py
        - veo.py
        - veoh.py
        - vesti.py
        - vevo.py
        - vgtv.py
        - vh1.py
        - vice.py
        - vidbit.py
        - viddler.py
        - videa.py
        - videocampus_sachsen.py
        - videodetective.py
        - videofyme.py
        - videomore.py
        - videopress.py
        - vidio.py
        - vidlii.py
        - viewlift.py
        - viidea.py
        - viki.py
        - vimeo.py
        - vimm.py
        - vimple.py
        - vine.py
        - viqeo.py
        - viu.py
        - vk.py
        - vlive.py
        - vodlocker.py
        - vodpl.py
        - vodplatform.py
        - voicerepublic.py
        - voicy.py
        - voot.py
        - voxmedia.py
        - vrak.py
        - vrt.py
        - vrv.py
        - vshare.py
        - vtm.py
        - vuclip.py
        - vupload.py
        - vvvvid.py
        - vyborymos.py
        - vzaar.py
        - wakanim.py
        - walla.py
        - wasdtv.py
        - washingtonpost.py
        - wat.py
        - watchbox.py
        - watchindianporn.py
        - wdr.py
        - webcaster.py
        - webofstories.py
        - weibo.py
        - weiqitv.py
        - whowatch.py
        - wikimedia.py
        - willow.py
        - wimtv.py
        - wistia.py
        - wordpress.py
        - worldstarhiphop.py
        - wppilot.py
        - wsj.py
        - wwe.py
        - xbef.py
        - xboxclips.py
        - xfileshare.py
        - xhamster.py
        - xiami.py
        - ximalaya.py
        - xinpianchang.py
        - xminus.py
        - xnxx.py
        - xstream.py
        - xtube.py
        - xuite.py
        - xvideos.py
        - xxxymovies.py
        - yahoo.py
        - yandexdisk.py
        - yandexmusic.py
        - yandexvideo.py
        - yapfiles.py
        - yesjapan.py
        - yinyuetai.py
        - ynet.py
        - youjizz.py
        - youku.py
        - younow.py
        - youporn.py
        - yourporn.py
        - yourupload.py
        - youtube.py
        - zapiks.py
        - zattoo.py
        - zdf.py
        - zee5.py
        - zhihu.py
        - zingmp3.py
        - zoom.py
        - zype.py
      - jsinterp.py
      - minicurses.py
      - options.py
      - postprocessor
        - __init__.py
        - common.py
        - embedthumbnail.py
        - exec.py
        - ffmpeg.py
        - metadataparser.py
        - modify_chapters.py
        - movefilesafterdownload.py
        - sponskrub.py
        - sponsorblock.py
        - xattrpp.py
      - socks.py
      - update.py
      - utils.py
      - version.py
      - webvtt.py
    - ytdlp_plugins
      - extractor
        - __init__.py
        - sample.py
      - postprocessor
        - __init__.py
        - sample.py
  - yt-dlp__yt-dlp-5933
    - .editorconfig
    - .github
      - FUNDING.yml
      - ISSUE_TEMPLATE
        - 1_broken_site.yml
        - 2_site_support_request.yml
        - 3_site_feature_request.yml
        - 4_bug_report.yml
        - 5_feature_request.yml
        - 6_question.yml
        - config.yml
      - ISSUE_TEMPLATE_tmpl
        - 1_broken_site.yml
        - 2_site_support_request.yml
        - 3_site_feature_request.yml
        - 4_bug_report.yml
        - 5_feature_request.yml
        - 6_question.yml
      - PULL_REQUEST_TEMPLATE.md
      - banner.svg
      - workflows
        - build.yml
        - core.yml
        - download.yml
        - quick-test.yml
    - CONTRIBUTING.md
    - CONTRIBUTORS
    - Changelog.md
    - Collaborators.md
    - LICENSE
    - MANIFEST.in
    - Makefile
    - README.md
    - devscripts
      - SizeOfImage.patch
      - SizeOfImage_w.patch
      - __init__.py
      - bash-completion.in
      - bash-completion.py
      - check-porn.py
      - fish-completion.in
      - fish-completion.py
      - generate_aes_testdata.py
      - lazy_load_template.py
      - logo.ico
      - make_contributing.py
      - make_issue_template.py
      - make_lazy_extractors.py
      - make_readme.py
      - make_supportedsites.py
      - prepare_manpage.py
      - run_tests.bat
      - run_tests.sh
      - set-variant.py
      - update-formulae.py
      - update-version.py
      - utils.py
      - zsh-completion.in
      - zsh-completion.py
    - pyinst.py
    - pyproject.toml
    - requirements.txt
    - setup.cfg
    - setup.py
    - supportedsites.md
    - test
      - __init__.py
      - helper.py
      - parameters.json
      - test_InfoExtractor.py
      - test_YoutubeDL.py
      - test_YoutubeDLCookieJar.py
      - test_aes.py
      - test_age_restriction.py
      - test_all_urls.py
      - test_cache.py
      - test_compat.py
      - test_cookies.py
      - test_download.py
      - test_downloader_http.py
      - test_execution.py
      - test_http.py
      - test_iqiyi_sdk_interpreter.py
      - test_jsinterp.py
      - test_netrc.py
      - test_overwrites.py
      - test_plugins.py
      - test_post_hooks.py
      - test_postprocessors.py
      - test_socks.py
      - test_subtitles.py
      - test_update.py.disabled
      - test_utils.py
      - test_verbose_output.py
      - test_write_annotations.py.disabled
      - test_youtube_lists.py
      - test_youtube_misc.py
      - test_youtube_signature.py
      - testdata
        - certificate
          - ca.crt
          - ca.srl
          - client.crt
          - client.csr
          - clientwithencryptedkey.crt
          - clientwithkey.crt
          - instructions.md
        - cookies
          - httponly_cookies.txt
          - malformed_cookies.txt
          - session_cookies.txt
        - f4m
          - custom_base_url.f4m
        - ism
          - ec-3_test.Manifest
          - sintel.Manifest
        - m3u8
          - bipbop_16x9.m3u8
          - img_bipbop_adv_example_fmp4.m3u8
        - mpd
          - float_duration.mpd
          - subtitles.mpd
          - unfragmented.mpd
          - urls_only.mpd
        - thumbnails
          - foo %d bar
            - foo_%d.webp
        - xspf
          - foo_xspf.xspf
        - yt_dlp_plugins
          - extractor
            - _ignore.py
            - ignore.py
            - normal.py
          - postprocessor
            - normal.py
        - zipped_plugins
          - yt_dlp_plugins
            - extractor
              - zipped.py
            - postprocessor
              - zipped.py
      - versions.json
    - yt-dlp.cmd
    - yt-dlp.sh
    - yt_dlp
      - YoutubeDL.py
      - __init__.py
      - __main__.py
      - aes.py
      - cache.py
      - compat
        - __init__.py
        - _deprecated.py
        - _legacy.py
        - compat_utils.py
        - functools.py
        - imghdr.py
        - shutil.py
      - cookies.py
      - dependencies.py
      - downloader
        - __init__.py
        - common.py
        - dash.py
        - external.py
        - f4m.py
        - fc2.py
        - fragment.py
        - hls.py
        - http.py
        - ism.py
        - mhtml.py
        - niconico.py
        - rtmp.py
        - rtsp.py
        - websocket.py
        - youtube_live_chat.py
      - extractor
        - __init__.py
        - _extractors.py
        - abc.py
        - abcnews.py
        - abcotvs.py
        - abematv.py
        - academicearth.py
        - acast.py
        - acfun.py
        - adn.py
        - adobeconnect.py
        - adobepass.py
        - adobetv.py
        - adultswim.py
        - aenetworks.py
        - aeonco.py
        - afreecatv.py
        - agora.py
        - airmozilla.py
        - airtv.py
        - aliexpress.py
        - aljazeera.py
        - allocine.py
        - alphaporno.py
        - alsace20tv.py
        - alura.py
        - amara.py
        - amazon.py
        - amazonminitv.py
        - amcnetworks.py
        - americastestkitchen.py
        - amp.py
        - angel.py
        - ant1newsgr.py
        - anvato.py
        - aol.py
        - apa.py
        - aparat.py
        - appleconnect.py
        - applepodcasts.py
        - appletrailers.py
        - archiveorg.py
        - arcpublishing.py
        - ard.py
        - arkena.py
        - arnes.py
        - arte.py
        - asiancrush.py
        - atresplayer.py
        - atscaleconf.py
        - atttechchannel.py
        - atvat.py
        - audimedia.py
        - audioboom.py
        - audiodraft.py
        - audiomack.py
        - audius.py
        - awaan.py
        - aws.py
        - azmedien.py
        - baidu.py
        - banbye.py
        - bandaichannel.py
        - bandcamp.py
        - bannedvideo.py
        - bbc.py
        - beatbump.py
        - beatport.py
        - beeg.py
        - behindkink.py
        - bellmedia.py
        - berufetv.py
        - bet.py
        - bfi.py
        - bfmtv.py
        - bibeltv.py
        - bigflix.py
        - bigo.py
        - bild.py
        - bilibili.py
        - biobiochiletv.py
        - biqle.py
        - bitchute.py
        - bitwave.py
        - blackboardcollaborate.py
        - bleacherreport.py
        - blogger.py
        - bloomberg.py
        - bokecc.py
        - bongacams.py
        - booyah.py
        - bostonglobe.py
        - box.py
        - bpb.py
        - br.py
        - bravotv.py
        - breakcom.py
        - breitbart.py
        - brightcove.py
        - bundesliga.py
        - businessinsider.py
        - buzzfeed.py
        - byutv.py
        - c56.py
        - cableav.py
        - callin.py
        - caltrans.py
        - cam4.py
        - camdemy.py
        - cammodels.py
        - camsoda.py
        - camtasia.py
        - camwithher.py
        - canalalpha.py
        - canalc2.py
        - canalplus.py
        - canvas.py
        - carambatv.py
        - cartoonnetwork.py
        - cbc.py
        - cbs.py
        - cbsinteractive.py
        - cbslocal.py
        - cbsnews.py
        - cbssports.py
        - ccc.py
        - ccma.py
        - cctv.py
        - cda.py
        - cellebrite.py
        - ceskatelevize.py
        - cgtn.py
        - channel9.py
        - charlierose.py
        - chaturbate.py
        - chilloutzone.py
        - chingari.py
        - chirbit.py
        - cinchcast.py
        - cinemax.py
        - cinetecamilano.py
        - ciscolive.py
        - ciscowebex.py
        - cjsw.py
        - cliphunter.py
        - clippit.py
        - cliprs.py
        - clipsyndicate.py
        - closertotruth.py
        - cloudflarestream.py
        - cloudy.py
        - clubic.py
        - clyp.py
        - cmt.py
        - cnbc.py
        - cnn.py
        - comedycentral.py
        - common.py
        - commonmistakes.py
        - commonprotocols.py
        - condenast.py
        - contv.py
        - corus.py
        - coub.py
        - cozytv.py
        - cpac.py
        - cracked.py
        - crackle.py
        - craftsy.py
        - crooksandliars.py
        - crowdbunker.py
        - crunchyroll.py
        - cspan.py
        - ctsnews.py
        - ctv.py
        - ctvnews.py
        - cultureunplugged.py
        - curiositystream.py
        - cwtv.py
        - cybrary.py
        - daftsex.py
        - dailymail.py
        - dailymotion.py
        - dailywire.py
        - damtomo.py
        - daum.py
        - daystar.py
        - dbtv.py
        - dctp.py
        - deezer.py
        - defense.py
        - democracynow.py
        - detik.py
        - deuxm.py
        - dfb.py
        - dhm.py
        - digg.py
        - digitalconcerthall.py
        - digiteka.py
        - discovery.py
        - discoverygo.py
        - disney.py
        - dispeak.py
        - dlive.py
        - dotsub.py
        - douyutv.py
        - dplay.py
        - drbonanza.py
        - dreisat.py
        - drooble.py
        - dropbox.py
        - dropout.py
        - drtuber.py
        - drtv.py
        - dtube.py
        - duboku.py
        - dumpert.py
        - dvtv.py
        - dw.py
        - eagleplatform.py
        - ebaumsworld.py
        - echomsk.py
        - egghead.py
        - ehow.py
        - eighttracks.py
        - einthusan.py
        - eitb.py
        - ellentube.py
        - elonet.py
        - elpais.py
        - embedly.py
        - engadget.py
        - epicon.py
        - epoch.py
        - eporner.py
        - eroprofile.py
        - ertgr.py
        - escapist.py
        - espn.py
        - esri.py
        - europa.py
        - europeantour.py
        - eurosport.py
        - euscreen.py
        - expotv.py
        - expressen.py
        - extractors.py
        - extremetube.py
        - eyedotv.py
        - facebook.py
        - fancode.py
        - faz.py
        - fc2.py
        - fczenit.py
        - fifa.py
        - filmmodu.py
        - filmon.py
        - filmweb.py
        - firsttv.py
        - fivetv.py
        - flickr.py
        - folketinget.py
        - footyroom.py
        - formula1.py
        - fourtube.py
        - fourzerostudio.py
        - fox.py
        - fox9.py
        - foxgay.py
        - foxnews.py
        - foxsports.py
        - fptplay.py
        - franceinter.py
        - francetv.py
        - freesound.py
        - freespeech.py
        - freetv.py
        - frontendmasters.py
        - fujitv.py
        - funimation.py
        - funk.py
        - fusion.py
        - fuyintv.py
        - gab.py
        - gaia.py
        - gameinformer.py
        - gamejolt.py
        - gamespot.py
        - gamestar.py
        - gaskrank.py
        - gazeta.py
        - gdcvault.py
        - gedidigital.py
        - generic.py
        - genericembeds.py
        - genius.py
        - gettr.py
        - gfycat.py
        - giantbomb.py
        - giga.py
        - gigya.py
        - glide.py
        - globo.py
        - glomex.py
        - go.py
        - godtube.py
        - gofile.py
        - golem.py
        - goodgame.py
        - googledrive.py
        - googlepodcasts.py
        - googlesearch.py
        - goplay.py
        - gopro.py
        - goshgay.py
        - gotostage.py
        - gputechconf.py
        - gronkh.py
        - groupon.py
        - harpodeon.py
        - hbo.py
        - hearthisat.py
        - heise.py
        - hellporno.py
        - helsinki.py
        - hentaistigma.py
        - hgtv.py
        - hidive.py
        - historicfilms.py
        - hitbox.py
        - hitrecord.py
        - hketv.py
        - holodex.py
        - hotnewhiphop.py
        - hotstar.py
        - howcast.py
        - howstuffworks.py
        - hrfensehen.py
        - hrti.py
        - hse.py
        - huajiao.py
        - huffpost.py
        - hungama.py
        - huya.py
        - hypem.py
        - hytale.py
        - icareus.py
        - ichinanalive.py
        - ign.py
        - iheart.py
        - iltalehti.py
        - imdb.py
        - imggaming.py
        - imgur.py
        - ina.py
        - inc.py
        - indavideo.py
        - infoq.py
        - instagram.py
        - internazionale.py
        - internetvideoarchive.py
        - iprima.py
        - iqiyi.py
        - islamchannel.py
        - israelnationalnews.py
        - itprotv.py
        - itv.py
        - ivi.py
        - ivideon.py
        - iwara.py
        - ixigua.py
        - izlesene.py
        - jable.py
        - jamendo.py
        - japandiet.py
        - jeuxvideo.py
        - jixie.py
        - joj.py
        - jove.py
        - jwplatform.py
        - kakao.py
        - kaltura.py
        - kanal2.py
        - kankanews.py
        - karaoketv.py
        - karrierevideos.py
        - keezmovies.py
        - kelbyone.py
        - ketnet.py
        - khanacademy.py
        - kick.py
        - kicker.py
        - kickstarter.py
        - kinja.py
        - kinopoisk.py
        - kompas.py
        - konserthusetplay.py
        - koo.py
        - krasview.py
        - kth.py
        - ku6.py
        - kusi.py
        - kuwo.py
        - la7.py
        - laola1tv.py
        - lastfm.py
        - lbry.py
        - lci.py
        - lcp.py
        - lecture2go.py
        - lecturio.py
        - leeco.py
        - lego.py
        - lemonde.py
        - lenta.py
        - libraryofcongress.py
        - libsyn.py
        - lifenews.py
        - likee.py
        - limelight.py
        - line.py
        - linkedin.py
        - linuxacademy.py
        - liputan6.py
        - listennotes.py
        - litv.py
        - livejournal.py
        - livestream.py
        - livestreamfails.py
        - lnkgo.py
        - localnews8.py
        - lovehomeporn.py
        - lrt.py
        - lynda.py
        - m6.py
        - magentamusik360.py
        - mailru.py
        - mainstreaming.py
        - malltv.py
        - mangomolo.py
        - manoto.py
        - manyvids.py
        - maoritv.py
        - markiza.py
        - massengeschmacktv.py
        - masters.py
        - matchtv.py
        - mdr.py
        - medaltv.py
        - mediaite.py
        - mediaklikk.py
        - medialaan.py
        - mediaset.py
        - mediasite.py
        - mediastream.py
        - mediaworksnz.py
        - medici.py
        - megaphone.py
        - megatvcom.py
        - meipai.py
        - melonvod.py
        - meta.py
        - metacafe.py
        - metacritic.py
        - mgoon.py
        - mgtv.py
        - miaopai.py
        - microsoftembed.py
        - microsoftstream.py
        - microsoftvirtualacademy.py
        - mildom.py
        - minds.py
        - ministrygrid.py
        - minoto.py
        - miomio.py
        - mirrativ.py
        - mirrorcouk.py
        - mit.py
        - mitele.py
        - mixch.py
        - mixcloud.py
        - mlb.py
        - mlssoccer.py
        - mnet.py
        - mocha.py
        - moevideo.py
        - mofosex.py
        - mojvideo.py
        - morningstar.py
        - motherless.py
        - motorsport.py
        - movieclips.py
        - moviepilot.py
        - moview.py
        - moviezine.py
        - movingimage.py
        - msn.py
        - mtv.py
        - muenchentv.py
        - murrtube.py
        - musescore.py
        - musicdex.py
        - mwave.py
        - mxplayer.py
        - mychannels.py
        - myspace.py
        - myspass.py
        - myvi.py
        - myvideoge.py
        - myvidster.py
        - n1.py
        - nate.py
        - nationalgeographic.py
        - naver.py
        - nba.py
        - nbc.py
        - ndr.py
        - ndtv.py
        - nebula.py
        - nerdcubed.py
        - neteasemusic.py
        - netverse.py
        - netzkino.py
        - newgrounds.py
        - newspicks.py
        - newstube.py
        - newsy.py
        - nextmedia.py
        - nexx.py
        - nfb.py
        - nfhsnetwork.py
        - nfl.py
        - nhk.py
        - nhl.py
        - nick.py
        - niconico.py
        - ninecninemedia.py
        - ninegag.py
        - ninenow.py
        - nintendo.py
        - nitter.py
        - njpwworld.py
        - nobelprize.py
        - noice.py
        - nonktube.py
        - noodlemagazine.py
        - noovo.py
        - normalboots.py
        - nosnl.py
        - nosvideo.py
        - nova.py
        - novaplay.py
        - nowness.py
        - noz.py
        - npo.py
        - npr.py
        - nrk.py
        - nrl.py
        - ntvcojp.py
        - ntvde.py
        - ntvru.py
        - nuevo.py
        - nuvid.py
        - nytimes.py
        - nzherald.py
        - nzz.py
        - odatv.py
        - odnoklassniki.py
        - oftv.py
        - oktoberfesttv.py
        - olympics.py
        - on24.py
        - once.py
        - ondemandkorea.py
        - onefootball.py
        - onenewsnz.py
        - oneplace.py
        - onet.py
        - onionstudios.py
        - ooyala.py
        - opencast.py
        - openload.py
        - openrec.py
        - ora.py
        - orf.py
        - outsidetv.py
        - packtpub.py
        - palcomp3.py
        - pandoratv.py
        - panopto.py
        - paramountplus.py
        - parler.py
        - parlview.py
        - patreon.py
        - pbs.py
        - pearvideo.py
        - peekvids.py
        - peertube.py
        - peertv.py
        - peloton.py
        - people.py
        - performgroup.py
        - periscope.py
        - philharmoniedeparis.py
        - phoenix.py
        - photobucket.py
        - piapro.py
        - picarto.py
        - piksel.py
        - pinkbike.py
        - pinterest.py
        - pixivsketch.py
        - pladform.py
        - planetmarathi.py
        - platzi.py
        - playfm.py
        - playplustv.py
        - plays.py
        - playstuff.py
        - playsuisse.py
        - playtvak.py
        - playvid.py
        - playwire.py
        - pluralsight.py
        - plutotv.py
        - podbayfm.py
        - podchaser.py
 
```

3. **Tool call: register_tools**
Input:
```json
{
  "tool_names": [
    "get_available_terminals"
  ],
  "toolPurpose": "- I need to identify the available terminal profile before running strictly scoped commands in the isolated task checkout `/`."
}
```
Output:
```
Tools [get_available_terminals] are now registered and immediately available for usage.
```

4. **Tool call: get_available_terminals**
Input:
```json
{
  "toolPurpose": "- I need to select the appropriate terminal profile for commands scoped explicitly to the isolated task checkout `/`."
}
```
Output:
```
Available terminal profiles: bash, zsh, fish, tmux, pwsh. Default profile for darwin: null.
```

5. **Tool call: run_terminal_command**
Input:
```json
{
  "commands": [
    {
      "command": "pwd",
      "cwd": "/",
      "profileName": "zsh",
      "readTerminalFullOutput": true,
      "timeoutMs": 30000,
      "isInteractive": false
    },
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk git status --short",
      "cwd": "/",
      "profileName": "zsh",
      "readTerminalFullOutput": true,
      "timeoutMs": 30000,
      "isInteractive": false
    }
  ],
  "toolPurpose": "- I need to confirm the exact checkout working directory and inspect only its current working-tree status, with both commands explicitly scoped to `/`."
}
```
Output:
```
I ran all provided commands and below are the outcomes for each command with their status. Please analyze each output carefully and run the commands again for which you see errors to get their output by correcting the command and other parameters.

=== EXECUTION SUMMARY ===
Total Commands: 2
Number of Successful Commands: 1
Number of Failed Commands: 1
Number of Timed Out Commands: 0
Number of Aborted Commands: 0
========================

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 1 of 2                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc 'pwd'
Status: SUCCESS
─────────────────────────────────────────────────────────────────────────
Output:
Command success.

--- Full Output ---
/Users/mandixit5/Documents/running-swe-polybench6
__CMD_FINISHED__ 0
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 2 of 2                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk git status --short'
Status: ERROR
─────────────────────────────────────────────────────────────────────────
Output:
Command failed with exit code 128.

--- Full Output ---
fatal: not a git repository (or any of the parent directories): .git
__CMD_FINISHED__ 128
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

```

6. **Tool call: run_terminal_command**
Input:
```json
{
  "commands": [
    {
      "command": "pwd",
      "cwd": "/Users/mandixit5/Documents/running-swe-polybench6/yt-dlp__yt-dlp-9862",
      "profileName": "zsh",
      "readTerminalFullOutput": true,
      "timeoutMs": 30000,
      "isInteractive": false
    },
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk git status --short",
      "cwd": "/Users/mandixit5/Documents/running-swe-polybench6/yt-dlp__yt-dlp-9862",
      "profileName": "zsh",
      "readTerminalFullOutput": true,
      "timeoutMs": 30000,
      "isInteractive": false
    }
  ],
  "toolPurpose": "- I need to confirm and inspect only the inferred isolated checkout directory for this exact benchmark task, without listing or reading any sibling directory."
}
```
Output:
```
I ran all provided commands and below are the outcomes for each command with their status. Please analyze each output carefully and run the commands again for which you see errors to get their output by correcting the command and other parameters.

=== EXECUTION SUMMARY ===
Total Commands: 2
Number of Successful Commands: 2
Number of Failed Commands: 0
Number of Timed Out Commands: 0
Number of Aborted Commands: 0
========================

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 1 of 2                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc 'pwd'
Status: SUCCESS
─────────────────────────────────────────────────────────────────────────
Output:
Command success.

--- Full Output ---
/Users/mandixit5/Documents/running-swe-polybench6/yt-dlp__yt-dlp-9862
__CMD_FINISHED__ 0
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 2 of 2                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk git status --short'
Status: SUCCESS
─────────────────────────────────────────────────────────────────────────
Output:
Command success.

--- Full Output ---
__CMD_FINISHED__ 0
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

```

7. **Tool call: grep**
Input:
```json
{
  "pattern": "Default format spec|simulate.*format|format.*simulate|outtmpl.*'-'|live_from_start",
  "searchPath": "/Users/mandixit5/Documents/running-swe-polybench6/yt-dlp__yt-dlp-9862/yt_dlp",
  "glob": [
    "*.py"
  ],
  "context": 4,
  "outputMode": "grouped",
  "headLimit": 200,
  "toolPurpose": "- I need to locate the default format-selection logic and its simulate, stdout-template, ffmpeg, and livestream conditions strictly within the production source of the isolated checkout."
}
```
Output:
```
{"success":true,"mode":"content","numFiles":4,"numLines":17,"pagination":{"offset":0,"limit":200,"returned":17,"total":17,"hasMore":false},"matchesByFile":{"YoutubeDL.py":[{"file":"YoutubeDL.py","line":240,"content":"simulate only if listsubtitles, listformats or list_thumbnails is used","contextBefore":[{"line":236,"content":"(or video) as a single JSON line."},{"line":237,"content":"force_write_download_archive: Force writing download archive regardless"},{"line":238,"content":"of 'skip_download' or 'simulate'."},{"line":239,"content":"simulate:          Do not download the video files. If unset (or None),"}],"contextAfter":[{"line":241,"content":"format:            Video format code. see \"FORMAT SELECTION\" for more details."},{"line":242,"content":"You can also pass a function. The function takes 'ctx' as"},{"line":243,"content":"argument and returns the formats to download."},{"line":244,"content":"See \"build_format_selector\" for an implementation"}],"matches":["simulate only if listsubtitles, listformat"]},{"file":"YoutubeDL.py","line":492,"content":"live_from_start:   Whether to download livestreams videos from the start","contextBefore":[{"line":488,"content":"* title: Section title (Optional)"},{"line":489,"content":"* index: Section number (Optional)"},{"line":490,"content":"force_keyframes_at_cuts: Re-encode the video when downloading ranges to get precise cuts"},{"line":491,"content":"noprogress:        Do not print the progress bar"}],"contextAfter":[{"line":493,"content":""},{"line":494,"content":"The following parameters are not used by YoutubeDL itself, they are used by"},{"line":495,"content":"the downloader (see yt_dlp/downloader/common.py):"},{"line":496,"content":"nopart, updatetime, buffersize, ratelimit, throttledratelimit, min_filesize,"}],"matches":["live_from_start"]},{"file":"YoutubeDL.py","line":2196,"content":"self.params['outtmpl']['default'] == '-'","contextBefore":[{"line":2192,"content":""},{"line":2193,"content":"def _default_format_spec(self, info_dict, download=True):"},{"line":2194,"content":"download = download and not self.params.get('simulate')"},{"line":2195,"content":"prefer_best = download and ("}],"matches":["outtmpl']['default'] == '-'"]},{"file":"YoutubeDL.py","line":2197,"content":"or info_dict.get('is_live') and not self.params.get('live_from_start'))","contextAfter":[{"line":2198,"content":""},{"line":2199,"content":"def can_merge():"},{"line":2200,"content":"merger = FFmpegMergerPP(self)"},{"line":2201,"content":"return merger.available and merger.can_merge()"}],"matches":["live_from_start"]},{"file":"YoutubeDL.py","line":2819,"content":"get_from_start = not info_dict.get('is_live') or bool(self.params.get('live_from_start'))","contextBefore":[{"line":2815,"content":"self.report_warning("},{"line":2816,"content":"f'{\"This video is DRM protected and \" if info_dict[\"_has_drm\"] else \"\"}'"},{"line":2817,"content":"'only images are available for download. Use --list-formats to see them'.capitalize())"},{"line":2818,"content":""}],"contextAfter":[{"line":2820,"content":"if not get_from_start:"},{"line":2821,"content":"info_dict['title'] += ' ' + dt.datetime.now().strftime('%Y-%m-%d %H:%M')"},{"line":2822,"content":"if info_dict.get('is_live') and formats:"},{"line":2823,"content":"formats = [f for f in formats if bool(f.get('is_from_start')) == get_from_start]"}],"matches":["live_from_start"]},{"file":"YoutubeDL.py","line":2963,"content":"self.write_debug(f'Default format spec: {req_format}')","contextBefore":[{"line":2959,"content":"continue"},{"line":2960,"content":""},{"line":2961,"content":"if format_selector is None:"},{"line":2962,"content":"req_format = self._default_format_spec(info_dict, download=download)"}],"contextAfter":[{"line":2964,"content":"format_selector = self.build_format_selector(req_format)"},{"line":2965,"content":""},{"line":2966,"content":"formats_to_download = self._select_formats(formats, format_selector)"},{"line":2967,"content":"if interactive_format_selection and not formats_to_download:"}],"matches":["Default format spec"]},{"file":"YoutubeDL.py","line":3597,"content":"and outtmpl != '-'","contextBefore":[{"line":3593,"content":"\"\"\"Download a given list of URLs.\"\"\""},{"line":3594,"content":"url_list = variadic(url_list)  # Passing a single URL is a common mistake"},{"line":3595,"content":"outtmpl = self.params['outtmpl']['default']"},{"line":3596,"content":"if (len(url_list) > 1"}],"contextAfter":[{"line":3598,"content":"and '%' not in outtmpl"},{"line":3599,"content":"and self.params.get('max_downloads') != 1):"},{"line":3600,"content":"raise SameFileError(outtmpl)"},{"line":3601,"content":""}],"matches":["outtmpl != '-'"]}],"__init__.py":[{"file":"__init__.py","line":855,"content":"'logtostderr': opts.outtmpl.get('default') == '-',","contextBefore":[{"line":851,"content":"'playlistreverse': opts.playlist_reverse,"},{"line":852,"content":"'playlistrandom': opts.playlist_random,"},{"line":853,"content":"'lazy_playlist': opts.lazy_playlist,"},{"line":854,"content":"'noplaylist': opts.noplaylist,"}],"contextAfter":[{"line":856,"content":"'consoletitle': opts.consoletitle,"},{"line":857,"content":"'nopart': opts.nopart,"},{"line":858,"content":"'updatetime': opts.updatetime,"},{"line":859,"content":"'writedescription': opts.writedescription,"}],"matches":["outtmpl.get('default') == '-'"]},{"file":"__init__.py","line":921,"content":"'live_from_start': opts.live_from_start,","contextBefore":[{"line":917,"content":"'youtube_include_dash_manifest': opts.youtube_include_dash_manifest,"},{"line":918,"content":"'youtube_include_hls_manifest': opts.youtube_include_hls_manifest,"},{"line":919,"content":"'encoding': opts.encoding,"},{"line":920,"content":"'extract_flat': opts.extract_flat,"}],"contextAfter":[{"line":922,"content":"'wait_for_video': opts.wait_for_video,"},{"line":923,"content":"'mark_watched': opts.mark_watched,"},{"line":924,"content":"'merge_output_format': opts.merge_output_format,"},{"line":925,"content":"'final_ext': final_ext,"}],"matches":["live_from_start"]}],"options.py":[{"file":"options.py","line":421,"content":"action='store_true', dest='live_from_start',","contextBefore":[{"line":417,"content":"action='store_false', dest='extract_flat',"},{"line":418,"content":"help='Fully extract the videos of a playlist (default)')"},{"line":419,"content":"general.add_option("},{"line":420,"content":"'--live-from-start',"}],"contextAfter":[{"line":422,"content":"help='Download livestreams from the start. Currently only supported for YouTube (Experimental)')"},{"line":423,"content":"general.add_option("},{"line":424,"content":"'--no-live-from-start',"}],"matches":["live_from_start"]},{"file":"options.py","line":425,"content":"action='store_false', dest='live_from_start',","contextBefore":[{"line":422,"content":"help='Download livestreams from the start. Currently only supported for YouTube (Experimental)')"},{"line":423,"content":"general.add_option("},{"line":424,"content":"'--no-live-from-start',"}],"contextAfter":[{"line":426,"content":"help='Download livestreams from the current time (default)')"},{"line":427,"content":"general.add_option("},{"line":428,"content":"'--wait-for-video',"},{"line":429,"content":"dest='wait_for_video', metavar='MIN[-MAX]', default=None,"}],"matches":["live_from_start"]},{"file":"options.py","line":848,"content":"help='List available formats of each video. Simulate unless --no-simulate is used')","contextBefore":[{"line":844,"content":"help='Do not check that the formats are actually downloadable')"},{"line":845,"content":"video_format.add_option("},{"line":846,"content":"'-F', '--list-formats',"},{"line":847,"content":"action='store_true', dest='listformats',"}],"contextAfter":[{"line":849,"content":"video_format.add_option("},{"line":850,"content":"'--list-formats-as-table',"},{"line":851,"content":"action='store_true', dest='listformats_table', default=True,"},{"line":852,"content":"help=optparse.SUPPRESS_HELP)"}],"matches":["formats of each video. Simulate unless --no-simulate"]},{"file":"options.py","line":1214,"content":"'Quiet, but print JSON information for each video. Simulate unless --no-simulate is used. '","contextBefore":[{"line":1210,"content":"verbosity.add_option("},{"line":1211,"content":"'-j', '--dump-json',"},{"line":1212,"content":"action='store_true', dest='dumpjson', default=False,"},{"line":1213,"content":"help=("}],"contextAfter":[{"line":1215,"content":"'See \"OUTPUT TEMPLATE\" for a description of available keys'))"},{"line":1216,"content":"verbosity.add_option("},{"line":1217,"content":"'-J', '--dump-single-json',"},{"line":1218,"content":"action='store_true', dest='dump_single_json', default=False,"}],"matches":["formation for each video. Simulate unless --no-simulate"]},{"file":"options.py","line":1220,"content":"'Quiet, but print JSON information for each url or infojson passed. Simulate unless --no-simulate is used. '","contextBefore":[{"line":1216,"content":"verbosity.add_option("},{"line":1217,"content":"'-J', '--dump-single-json',"},{"line":1218,"content":"action='store_true', dest='dump_single_json', default=False,"},{"line":1219,"content":"help=("}],"contextAfter":[{"line":1221,"content":"'If the URL refers to a playlist, the whole playlist information is dumped in a single line'))"},{"line":1222,"content":"verbosity.add_option("},{"line":1223,"content":"'--print-json',"},{"line":1224,"content":"action='store_true', dest='print_json', default=False,"}],"matches":["formation for each url or infojson passed. Simulate unless --no-simulate"]}],"extractor/youtube.py":[{"file":"extractor/youtube.py","line":2789,"content":"def _prepare_live_from_start_formats(self, formats, video_id, live_start_time, url, webpage_url, smuggled_data, is_live):","contextBefore":[{"line":2785,"content":"super().__init__(*args, **kwargs)"},{"line":2786,"content":"self._code_cache = {}"},{"line":2787,"content":"self._player_cache = {}"},{"line":2788,"content":""}],"contextAfter":[{"line":2790,"content":"lock = threading.Lock()"},{"line":2791,"content":"start_time = time.time()"},{"line":2792,"content":"formats = [f for f in formats if f.get('is_from_start')]"},{"line":2793,"content":""}],"matches":["live_from_start"]},{"file":"extractor/youtube.py","line":3797,"content":"if (live_status == 'is_live' and self.get_param('live_from_start')","contextBefore":[{"line":3793,"content":"raise ExtractorError('Failed to extract any player response')"},{"line":3794,"content":"return prs, player_url"},{"line":3795,"content":""},{"line":3796,"content":"def _needs_live_processing(self, live_status, duration):"}],"contextAfter":[{"line":3798,"content":"or live_status == 'post_live' and (duration or 0) > 2 * 3600):"},{"line":3799,"content":"return live_status"},{"line":3800,"content":""},{"line":3801,"content":"def _extract_formats_and_subtitles(self, streaming_data, video_id, player_url, live_status, duration):"}],"matches":["live_from_start"]},{"file":"extractor/youtube.py","line":4329,"content":"self._prepare_live_from_start_formats(","contextBefore":[{"line":4325,"content":"fmt['preference'] = (fmt.get('preference') or -1) - 10"},{"line":4326,"content":"fmt['format_note'] = join_nonempty(fmt.get('format_note'), '(Last 2 hours)', delim=' ')"},{"line":4327,"content":""},{"line":4328,"content":"if needs_live_processing:"}],"contextAfter":[{"line":4330,"content":"formats, video_id, live_start_time, url, webpage_url, smuggled_data, live_status == 'is_live')"},{"line":4331,"content":""},{"line":4332,"content":"formats.extend(self._extract_storyboard(player_responses, duration))"},{"line":4333,"content":""}],"matches":["live_from_start"]}]}}
```

8. **Tool call: read_file**
Input:
```json
{
  "fileNames": [
    {
      "fileName": "/Users/mandixit5/Documents/running-swe-polybench6/yt-dlp__yt-dlp-9862/yt_dlp/YoutubeDL.py",
      "startLine": 1
    }
  ],
  "toolPurpose": "- I need to read the production `YoutubeDL.py` implementation from the isolated checkout to understand the complete default-format selection function and its call flow before making a precise fix."
}
```
Output:
```

File successfully read, file name YoutubeDL.py with file path: enc_file_88jgkl/Documents/running-swe-polybench6/yt-dlp__yt-dlp-9862/yt_dlp/YoutubeDL.py

**File Read Information:**
- Lines read: 1 to 3000 (3000 lines)
- Total lines in file: 4412
- Remaining lines: 1412

**IMPORTANT:**
 - In case the required context is not found in below content, then only read next set of lines using startLine: 3001

Content:
import collections
import contextlib
import copy
import datetime as dt
import errno
import fileinput
import functools
import http.cookiejar
import io
import itertools
import json
import locale
import operator
import os
import random
import re
import shutil
import string
import subprocess
import sys
import tempfile
import time
import tokenize
import traceback
import unicodedata

from .cache import Cache
from .compat import urllib  # isort: split
from .compat import compat_os_name, urllib_req_to_req
from .cookies import LenientSimpleCookie, load_cookies
from .downloader import FFmpegFD, get_suitable_downloader, shorten_protocol_name
from .downloader.rtmp import rtmpdump_version
from .extractor import gen_extractor_classes, get_info_extractor
from .extractor.common import UnsupportedURLIE
from .extractor.openload import PhantomJSwrapper
from .minicurses import format_text
from .networking import HEADRequest, Request, RequestDirector
from .networking.common import _REQUEST_HANDLERS, _RH_PREFERENCES
from .networking.exceptions import (
    HTTPError,
    NoSupportingHandlers,
    RequestError,
    SSLError,
    network_exceptions,
)
from .networking.impersonate import ImpersonateRequestHandler
from .plugins import directories as plugin_directories
from .postprocessor import _PLUGIN_CLASSES as plugin_pps
from .postprocessor import (
    EmbedThumbnailPP,
    FFmpegFixupDuplicateMoovPP,
    FFmpegFixupDurationPP,
    FFmpegFixupM3u8PP,
    FFmpegFixupM4aPP,
    FFmpegFixupStretchedPP,
    FFmpegFixupTimestampPP,
    FFmpegMergerPP,
    FFmpegPostProcessor,
    FFmpegVideoConvertorPP,
    MoveFilesAfterDownloadPP,
    get_postprocessor,
)
from .postprocessor.ffmpeg import resolve_mapping as resolve_recode_mapping
from .update import (
    REPOSITORY,
    _get_system_deprecation,
    _make_label,
    current_git_head,
    detect_variant,
)
from .utils import (
    DEFAULT_OUTTMPL,
    IDENTITY,
    LINK_TEMPLATES,
    MEDIA_EXTENSIONS,
    NO_DEFAULT,
    NUMBER_RE,
    OUTTMPL_TYPES,
    POSTPROCESS_WHEN,
    STR_FORMAT_RE_TMPL,
    STR_FORMAT_TYPES,
    ContentTooShortError,
    DateRange,
    DownloadCancelled,
    DownloadError,
    EntryNotInPlaylist,
    ExistingVideoReached,
    ExtractorError,
    FormatSorter,
    GeoRestrictedError,
    ISO3166Utils,
    LazyList,
    MaxDownloadsReached,
    Namespace,
    PagedList,
    PlaylistEntries,
    Popen,
    PostProcessingError,
    ReExtractInfo,
    RejectedVideoReached,
    SameFileError,
    UnavailableVideoError,
    UserNotLive,
    YoutubeDLError,
    age_restricted,
    bug_reports_message,
    date_from_str,
    deprecation_warning,
    determine_ext,
    determine_protocol,
    encode_compat_str,
    encodeFilename,
    escapeHTML,
    expand_path,
    extract_basic_auth,
    filter_dict,
    float_or_none,
    format_bytes,
    format_decimal_suffix,
    format_field,
    formatSeconds,
    get_compatible_ext,
    get_domain,
    int_or_none,
    iri_to_uri,
    is_path_like,
    join_nonempty,
    locked_file,
    make_archive_id,
    make_dir,
    number_of_digits,
    orderedSet,
    orderedSet_from_options,
    parse_filesize,
    preferredencoding,
    prepend_extension,
    remove_terminal_sequences,
    render_table,
    replace_extension,
    sanitize_filename,
    sanitize_path,
    sanitize_url,
    shell_quote,
    str_or_none,
    strftime_or_none,
    subtitles_filename,
    supports_terminal_sequences,
    system_identifier,
    filesize_from_tbr,
    timetuple_from_msec,
    to_high_limit_path,
    traverse_obj,
    try_call,
    try_get,
    url_basename,
    variadic,
    version_tuple,
    windows_enable_vt_mode,
    write_json_file,
    write_string,
)
from .utils._utils import _UnsafeExtensionError, _YDLLogger
from .utils.networking import (
    HTTPHeaderDict,
    clean_headers,
    clean_proxies,
    std_headers,
)
from .version import CHANNEL, ORIGIN, RELEASE_GIT_HEAD, VARIANT, __version__

if compat_os_name == 'nt':
    import ctypes

def _catch_unsafe_extension_error(func):
    @functools.wraps(func)
    def wrapper(self, *args, **kwargs):
        try:
            return func(self, *args, **kwargs)
        except _UnsafeExtensionError as error:
            self.report_error(
                f'The extracted extension ({error.extension!r}) is unusual '
                'and will be skipped for safety reasons. '
                f'If you believe this is an error{bug_reports_message(",")}')

    return wrapper

class YoutubeDL:
    """YoutubeDL class.

    YoutubeDL objects are the ones responsible of downloading the
    actual video file and writing it to disk if the user has requested
    it, among some other tasks. In most cases there should be one per
    program. As, given a video URL, the downloader doesn't know how to
    extract all the needed information, task that InfoExtractors do, it
    has to pass the URL to one of them.

    For this, YoutubeDL objects have a method that allows
    InfoExtractors to be registered in a given order. When it is passed
    a URL, the YoutubeDL object handles it to the first InfoExtractor it
    finds that reports being able to handle it. The InfoExtractor extracts
    all the information about the video or videos the URL refers to, and
    YoutubeDL process the extracted information, possibly using a File
    Downloader to download the video.

    YoutubeDL objects accept a lot of parameters. In order not to saturate
    the object constructor with arguments, it receives a dictionary of
    options instead. These options are available through the params
    attribute for the InfoExtractors to use. The YoutubeDL also
    registers itself as the downloader in charge for the InfoExtractors
    that are added to it, so this is a "mutual registration".

    Available options:

    username:          Username for authentication purposes.
    password:          Password for authentication purposes.
    videopassword:     Password for accessing a video.
    ap_mso:            Adobe Pass multiple-system operator identifier.
    ap_username:       Multiple-system operator account username.
    ap_password:       Multiple-system operator account password.
    usenetrc:          Use netrc for authentication instead.
    netrc_location:    Location of the netrc file. Defaults to ~/.netrc.
    netrc_cmd:         Use a shell command to get credentials
    verbose:           Print additional info to stdout.
    quiet:             Do not print messages to stdout.
    no_warnings:       Do not print out anything for warnings.
    forceprint:        A dict with keys WHEN mapped to a list of templates to
                       print to stdout. The allowed keys are video or any of the
                       items in utils.POSTPROCESS_WHEN.
                       For compatibility, a single list is also accepted
    print_to_file:     A dict with keys WHEN (same as forceprint) mapped to
                       a list of tuples with (template, filename)
    forcejson:         Force printing info_dict as JSON.
    dump_single_json:  Force printing the info_dict of the whole playlist
                       (or video) as a single JSON line.
    force_write_download_archive: Force writing download archive regardless
                       of 'skip_download' or 'simulate'.
    simulate:          Do not download the video files. If unset (or None),
                       simulate only if listsubtitles, listformats or list_thumbnails is used
    format:            Video format code. see "FORMAT SELECTION" for more details.
                       You can also pass a function. The function takes 'ctx' as
                       argument and returns the formats to download.
                       See "build_format_selector" for an implementation
    allow_unplayable_formats:   Allow unplayable formats to be extracted and downloaded.
    ignore_no_formats_error: Ignore "No video formats" error. Usefull for
                       extracting metadata even if the video is not actually
                       available for download (experimental)
    format_sort:       A list of fields by which to sort the video formats.
                       See "Sorting Formats" for more details.
    format_sort_force: Force the given format_sort. see "Sorting Formats"
                       for more details.
    prefer_free_formats: Whether to prefer video formats with free containers
                       over non-free ones of same quality.
    allow_multiple_video_streams:   Allow multiple video streams to be merged
                       into a single file
    allow_multiple_audio_streams:   Allow multiple audio streams to be merged
                       into a single file
    check_formats      Whether to test if the formats are downloadable.
                       Can be True (check all), False (check none),
                       'selected' (check selected formats),
                       or None (check only if requested by extractor)
    paths:             Dictionary of output paths. The allowed keys are 'home'
                       'temp' and the keys of OUTTMPL_TYPES (in utils/_utils.py)
    outtmpl:           Dictionary of templates for output names. Allowed keys
                       are 'default' and the keys of OUTTMPL_TYPES (in utils/_utils.py).
                       For compatibility with youtube-dl, a single string can also be used
    outtmpl_na_placeholder: Placeholder for unavailable meta fields.
    restrictfilenames: Do not allow "&" and spaces in file names
    trim_file_name:    Limit length of filename (extension excluded)
    windowsfilenames:  Force the filenames to be windows compatible
    ignoreerrors:      Do not stop on download/postprocessing errors.
                       Can be 'only_download' to ignore only download errors.
                       Default is 'only_download' for CLI, but False for API
    skip_playlist_after_errors: Number of allowed failures until the rest of
                       the playlist is skipped
    allowed_extractors:  List of regexes to match against extractor names that are allowed
    overwrites:        Overwrite all video and metadata files if True,
                       overwrite only non-video files if None
                       and don't overwrite any file if False
    playlist_items:    Specific indices of playlist to download.
    playlistrandom:    Download playlist items in random order.
    lazy_playlist:     Process playlist entries as they are received.
    matchtitle:        Download only matching titles.
    rejecttitle:       Reject downloads for matching titles.
    logger:            Log messages to a logging.Logger instance.
    logtostderr:       Print everything to stderr instead of stdout.
    consoletitle:      Display progress in console window's titlebar.
    writedescription:  Write the video description to a .description file
    writeinfojson:     Write the video description to a .info.json file
    clean_infojson:    Remove internal metadata from the infojson
    getcomments:       Extract video comments. This will not be written to disk
                       unless writeinfojson is also given
    writeannotations:  Write the video annotations to a .annotations.xml file
    writethumbnail:    Write the thumbnail image to a file
    allow_playlist_files: Whether to write playlists' description, infojson etc
                       also to disk when using the 'write*' options
    write_all_thumbnails:  Write all thumbnail formats to files
    writelink:         Write an internet shortcut file, depending on the
                       current platform (.url/.webloc/.desktop)
    writeurllink:      Write a Windows internet shortcut file (.url)
    writewebloclink:   Write a macOS internet shortcut file (.webloc)
    writedesktoplink:  Write a Linux internet shortcut file (.desktop)
    writesubtitles:    Write the video subtitles to a file
    writeautomaticsub: Write the automatically generated subtitles to a file
    listsubtitles:     Lists all available subtitles for the video
    subtitlesformat:   The format code for subtitles
    subtitleslangs:    List of languages of the subtitles to download (can be regex).
                       The list may contain "all" to refer to all the available
                       subtitles. The language can be prefixed with a "-" to
                       exclude it from the requested languages, e.g. ['all', '-live_chat']
    keepvideo:         Keep the video file after post-processing
    daterange:         A utils.DateRange object, download only if the upload_date is in the range.
    skip_download:     Skip the actual download of the video file
    cachedir:          Location of the cache files in the filesystem.
                       False to disable filesystem cache.
    noplaylist:        Download single video instead of a playlist if in doubt.
    age_limit:         An integer representing the user's age in years.
                       Unsuitable videos for the given age are skipped.
    min_views:         An integer representing the minimum view count the video
                       must have in order to not be skipped.
                       Videos without view count information are always
                       downloaded. None for no limit.
    max_views:         An integer representing the maximum view count.
                       Videos that are more popular than that are not
                       downloaded.
                       Videos without view count information are always
                       downloaded. None for no limit.
    download_archive:  A set, or the name of a file where all downloads are recorded.
                       Videos already present in the file are not downloaded again.
    break_on_existing: Stop the download process after attempting to download a
                       file that is in the archive.
    break_per_url:     Whether break_on_reject and break_on_existing
                       should act on each input URL as opposed to for the entire queue
    cookiefile:        File name or text stream from where cookies should be read and dumped to
    cookiesfrombrowser:  A tuple containing the name of the browser, the profile
                       name/path from where cookies are loaded, the name of the keyring,
                       and the container name, e.g. ('chrome', ) or
                       ('vivaldi', 'default', 'BASICTEXT') or ('firefox', 'default', None, 'Meta')
    legacyserverconnect: Explicitly allow HTTPS connection to servers that do not
                       support RFC 5746 secure renegotiation
    nocheckcertificate:  Do not verify SSL certificates
    client_certificate:  Path to client certificate file in PEM format. May include the private key
    client_certificate_key:  Path to private key file for client certificate
    client_certificate_password:  Password for client certificate private key, if encrypted.
                        If not provided and the key is encrypted, yt-dlp will ask interactively
    prefer_insecure:   Use HTTP instead of HTTPS to retrieve information.
                       (Only supported by some extractors)
    enable_file_urls:  Enable file:// URLs. This is disabled by default for security reasons.
    http_headers:      A dictionary of custom headers to be used for all requests
    proxy:             URL of the proxy server to use
    geo_verification_proxy:  URL of the proxy to use for IP address verification
                       on geo-restricted sites.
    socket_timeout:    Time to wait for unresponsive hosts, in seconds
    bidi_workaround:   Work around buggy terminals without bidirectional text
                       support, using fridibi
    debug_printtraffic:Print out sent and received HTTP traffic
    default_search:    Prepend this string if an input url is not valid.
                       'auto' for elaborate guessing
    encoding:          Use this encoding instead of the system-specified.
    extract_flat:      Whether to resolve and process url_results further
                       * False:     Always process. Default for API
                       * True:      Never process
                       * 'in_playlist': Do not process inside playlist/multi_video
                       * 'discard': Always process, but don't return the result
                                    from inside playlist/multi_video
                       * 'discard_in_playlist': Same as "discard", but only for
                                    playlists (not multi_video). Default for CLI
    wait_for_video:    If given, wait for scheduled streams to become available.
                       The value should be a tuple containing the range
                       (min_secs, max_secs) to wait between retries
    postprocessors:    A list of dictionaries, each with an entry
                       * key:  The name of the postprocessor. See
                               yt_dlp/postprocessor/__init__.py for a list.
                       * when: When to run the postprocessor. Allowed values are
                               the entries of utils.POSTPROCESS_WHEN
                               Assumed to be 'post_process' if not given
    progress_hooks:    A list of functions that get called on download
                       progress, with a dictionary with the entries
                       * status: One of "downloading", "error", or "finished".
                                 Check this first and ignore unknown values.
                       * info_dict: The extracted info_dict

                       If status is one of "downloading", or "finished", the
                       following properties may also be present:
                       * filename: The final filename (always present)
                       * tmpfilename: The filename we're currently writing to
                       * downloaded_bytes: Bytes on disk
                       * total_bytes: Size of the whole file, None if unknown
                       * total_bytes_estimate: Guess of the eventual file size,
                                               None if unavailable.
                       * elapsed: The number of seconds since download started.
                       * eta: The estimated time in seconds, None if unknown
                       * speed: The download speed in bytes/second, None if
                                unknown
                       * fragment_index: The counter of the currently
                                         downloaded video fragment.
                       * fragment_count: The number of fragments (= individual
                                         files that will be merged)

                       Progress hooks are guaranteed to be called at least once
                       (with status "finished") if the download is successful.
    postprocessor_hooks:  A list of functions that get called on postprocessing
                       progress, with a dictionary with the entries
                       * status: One of "started", "processing", or "finished".
                                 Check this first and ignore unknown values.
                       * postprocessor: Name of the postprocessor
                       * info_dict: The extracted info_dict

                       Progress hooks are guaranteed to be called at least twice
                       (with status "started" and "finished") if the processing is successful.
    merge_output_format: "/" separated list of extensions to use when merging formats.
    final_ext:         Expected final extension; used to detect when the file was
                       already downloaded and converted
    fixup:             Automatically correct known faults of the file.
                       One of:
                       - "never": do nothing
                       - "warn": only emit a warning
                       - "detect_or_warn": check whether we can do anything
                                           about it, warn otherwise (default)
    source_address:    Client-side IP address to bind to.
    impersonate:       Client to impersonate for requests.
                       An ImpersonateTarget (from yt_dlp.networking.impersonate)
    sleep_interval_requests: Number of seconds to sleep between requests
                       during extraction
    sleep_interval:    Number of seconds to sleep before each download when
                       used alone or a lower bound of a range for randomized
                       sleep before each download (minimum possible number
                       of seconds to sleep) when used along with
                       max_sleep_interval.
    max_sleep_interval:Upper bound of a range for randomized sleep before each
                       download (maximum possible number of seconds to sleep).
                       Must only be used along with sleep_interval.
                       Actual sleep time will be a random float from range
                       [sleep_interval; max_sleep_interval].
    sleep_interval_subtitles: Number of seconds to sleep before each subtitle download
    listformats:       Print an overview of available video formats and exit.
    list_thumbnails:   Print a table of all thumbnails and exit.
    match_filter:      A function that gets called for every video with the signature
                       (info_dict, *, incomplete: bool) -> Optional[str]
                       For backward compatibility with youtube-dl, the signature
                       (info_dict) -> Optional[str] is also allowed.
                       - If it returns a message, the video is ignored.
                       - If it returns None, the video is downloaded.
                       - If it returns utils.NO_DEFAULT, the user is interactively
                         asked whether to download the video.
                       - Raise utils.DownloadCancelled(msg) to abort remaining
                         downloads when a video is rejected.
                       match_filter_func in utils/_utils.py is one example for this.
    color:             A Dictionary with output stream names as keys
                       and their respective color policy as values.
                       Can also just be a single color policy,
                       in which case it applies to all outputs.
                       Valid stream names are 'stdout' and 'stderr'.
                       Valid color policies are one of 'always', 'auto', 'no_color' or 'never'.
    geo_bypass:        Bypass geographic restriction via faking X-Forwarded-For
                       HTTP header
    geo_bypass_country:
                       Two-letter ISO 3166-2 country code that will be used for
                       explicit geographic restriction bypassing via faking
                       X-Forwarded-For HTTP header
    geo_bypass_ip_block:
                       IP range in CIDR notation that will be used similarly to
                       geo_bypass_country
    external_downloader: A dictionary of protocol keys and the executable of the
                       external downloader to use for it. The allowed protocols
                       are default|http|ftp|m3u8|dash|rtsp|rtmp|mms.
                       Set the value to 'native' to use the native downloader
    compat_opts:       Compatibility options. See "Differences in default behavior".
                       The following options do not work when used through the API:
                       filename, abort-on-error, multistreams, no-live-chat,
                       format-sort, no-clean-infojson, no-playlist-metafiles,
                       no-keep-subs, no-attach-info-json, allow-unsafe-ext.
                       Refer __init__.py for their implementation
    progress_template: Dictionary of templates for progress outputs.
                       Allowed keys are 'download', 'postprocess',
                       'download-title' (console title) and 'postprocess-title'.
                       The template is mapped on a dictionary with keys 'progress' and 'info'
    retry_sleep_functions: Dictionary of functions that takes the number of attempts
                       as argument and returns the time to sleep in seconds.
                       Allowed keys are 'http', 'fragment', 'file_access'
    download_ranges:   A callback function that gets called for every video with
                       the signature (info_dict, ydl) -> Iterable[Section].
                       Only the returned sections will be downloaded.
                       Each Section is a dict with the following keys:
                       * start_time: Start time of the section in seconds
                       * end_time: End time of the section in seconds
                       * title: Section title (Optional)
                       * index: Section number (Optional)
    force_keyframes_at_cuts: Re-encode the video when downloading ranges to get precise cuts
    noprogress:        Do not print the progress bar
    live_from_start:   Whether to download livestreams videos from the start

    The following parameters are not used by YoutubeDL itself, they are used by
    the downloader (see yt_dlp/downloader/common.py):
    nopart, updatetime, buffersize, ratelimit, throttledratelimit, min_filesize,
    max_filesize, test, noresizebuffer, retries, file_access_retries, fragment_retries,
    continuedl, xattr_set_filesize, hls_use_mpegts, http_chunk_size,
    external_downloader_args, concurrent_fragment_downloads, progress_delta.

    The following options are used by the post processors:
    ffmpeg_location:   Location of the ffmpeg/avconv binary; either the path
                       to the binary or its containing directory.
    postprocessor_args: A dictionary of postprocessor/executable keys (in lower case)
                       and a list of additional command-line arguments for the
                       postprocessor/executable. The dict can also have "PP+EXE" keys
                       which are used when the given exe is used by the given PP.
                       Use 'default' as the name for arguments to passed to all PP
                       For compatibility with youtube-dl, a single list of args
                       can also be used

    The following options are used by the extractors:
    extractor_retries: Number of times to retry for known errors (default: 3)
    dynamic_mpd:       Whether to process dynamic DASH manifests (default: True)
    hls_split_discontinuity: Split HLS playlists to different formats at
                       discontinuities such as ad breaks (default: False)
    extractor_args:    A dictionary of arguments to be passed to the extractors.
                       See "EXTRACTOR ARGUMENTS" for details.
                       E.g. {'youtube': {'skip': ['dash', 'hls']}}
    mark_watched:      Mark videos watched (even with --simulate). Only for YouTube

    The following options are deprecated and may be removed in the future:

    break_on_reject:   Stop the download process when encountering a video that
                       has been filtered out.
                       - `raise DownloadCancelled(msg)` in match_filter instead
    force_generic_extractor: Force downloader to use the generic extractor
                       - Use allowed_extractors = ['generic', 'default']
    playliststart:     - Use playlist_items
                       Playlist item to start at.
    playlistend:       - Use playlist_items
                       Playlist item to end at.
    playlistreverse:   - Use playlist_items
                       Download playlist items in reverse order.
    forceurl:          - Use forceprint
                       Force printing final URL.
    forcetitle:        - Use forceprint
                       Force printing title.
    forceid:           - Use forceprint
                       Force printing ID.
    forcethumbnail:    - Use forceprint
                       Force printing thumbnail URL.
    forcedescription:  - Use forceprint
                       Force printing description.
    forcefilename:     - Use forceprint
                       Force printing final filename.
    forceduration:     - Use forceprint
                       Force printing duration.
    allsubtitles:      - Use subtitleslangs = ['all']
                       Downloads all the subtitles of the video
                       (requires writesubtitles or writeautomaticsub)
    include_ads:       - Doesn't work
                       Download ads as well
    call_home:         - Not implemented
                       Boolean, true iff we are allowed to contact the
                       yt-dlp servers for debugging.
    post_hooks:        - Register a custom postprocessor
                       A list of functions that get called as the final step
                       for each video file, after all postprocessors have been
                       called. The filename will be passed as the only argument.
    hls_prefer_native: - Use external_downloader = {'m3u8': 'native'} or {'m3u8': 'ffmpeg'}.
                       Use the native HLS downloader instead of ffmpeg/avconv
                       if True, otherwise use ffmpeg/avconv if False, otherwise
                       use downloader suggested by extractor if None.
    prefer_ffmpeg:     - avconv support is deprecated
                       If False, use avconv instead of ffmpeg if both are available,
                       otherwise prefer ffmpeg.
    youtube_include_dash_manifest: - Use extractor_args
                       If True (default), DASH manifests and related
                       data will be downloaded and processed by extractor.
                       You can reduce network I/O by disabling it if you don't
                       care about DASH. (only for youtube)
    youtube_include_hls_manifest: - Use extractor_args
                       If True (default), HLS manifests and related
                       data will be downloaded and processed by extractor.
                       You can reduce network I/O by disabling it if you don't
                       care about HLS. (only for youtube)
    no_color:          Same as `color='no_color'`
    no_overwrites:     Same as `overwrites=False`
    """

    _NUMERIC_FIELDS = {
        'width', 'height', 'asr', 'audio_channels', 'fps',
        'tbr', 'abr', 'vbr', 'filesize', 'filesize_approx',
        'timestamp', 'release_timestamp',
        'duration', 'view_count', 'like_count', 'dislike_count', 'repost_count',
        'average_rating', 'comment_count', 'age_limit',
        'start_time', 'end_time',
        'chapter_number', 'season_number', 'episode_number',
        'track_number', 'disc_number', 'release_year',
    }

    _format_fields = {
        # NB: Keep in sync with the docstring of extractor/common.py
        'url', 'manifest_url', 'manifest_stream_number', 'ext', 'format', 'format_id', 'format_note',
        'width', 'height', 'aspect_ratio', 'resolution', 'dynamic_range', 'tbr', 'abr', 'acodec', 'asr', 'audio_channels',
        'vbr', 'fps', 'vcodec', 'container', 'filesize', 'filesize_approx', 'rows', 'columns',
        'player_url', 'protocol', 'fragment_base_url', 'fragments', 'is_from_start', 'is_dash_periods', 'request_data',
        'preference', 'language', 'language_preference', 'quality', 'source_preference', 'cookies',
        'http_headers', 'stretched_ratio', 'no_resume', 'has_drm', 'extra_param_to_segment_url', 'extra_param_to_key_url',
        'hls_aes', 'downloader_options', 'page_url', 'app', 'play_path', 'tc_url', 'flash_version',
        'rtmp_live', 'rtmp_conn', 'rtmp_protocol', 'rtmp_real_time',
    }
    _deprecated_multivalue_fields = {
        'album_artist': 'album_artists',
        'artist': 'artists',
        'composer': 'composers',
        'creator': 'creators',
        'genre': 'genres',
    }
    _format_selection_exts = {
        'audio': set(MEDIA_EXTENSIONS.common_audio),
        'video': {*MEDIA_EXTENSIONS.common_video, '3gp'},
        'storyboards': set(MEDIA_EXTENSIONS.storyboards),
    }

    def __init__(self, params=None, auto_init=True):
        """Create a FileDownloader object with the given options.
        @param auto_init    Whether to load the default extractors and print header (if verbose).
                            Set to 'no_verbose_header' to not print the header
        """
        if params is None:
            params = {}
        self.params = params
        self._ies = {}
        self._ies_instances = {}
        self._pps = {k: [] for k in POSTPROCESS_WHEN}
        self._printed_messages = set()
        self._first_webpage_request = True
        self._post_hooks = []
        self._progress_hooks = []
        self._postprocessor_hooks = []
        self._download_retcode = 0
        self._num_downloads = 0
        self._num_videos = 0
        self._playlist_level = 0
        self._playlist_urls = set()
        self.cache = Cache(self)
        self.__header_cookies = []

        stdout = sys.stderr if self.params.get('logtostderr') else sys.stdout
        self._out_files = Namespace(
            out=stdout,
            error=sys.stderr,
            screen=sys.stderr if self.params.get('quiet') else stdout,
            console=None if compat_os_name == 'nt' else next(
                filter(supports_terminal_sequences, (sys.stderr, sys.stdout)), None),
        )

        try:
            windows_enable_vt_mode()
        except Exception as e:
            self.write_debug(f'Failed to enable VT mode: {e}')

        if self.params.get('no_color'):
            if self.params.get('color') is not None:
                self.params.setdefault('_warnings', []).append(
                    'Overwriting params from "color" with "no_color"')
            self.params['color'] = 'no_color'

        term_allow_color = os.getenv('TERM', '').lower() != 'dumb'
        no_color = bool(os.getenv('NO_COLOR'))

        def process_color_policy(stream):
            stream_name = {sys.stdout: 'stdout', sys.stderr: 'stderr'}[stream]
            policy = traverse_obj(self.params, ('color', (stream_name, None), {str}), get_all=False)
            if policy in ('auto', None):
                if term_allow_color and supports_terminal_sequences(stream):
                    return 'no_color' if no_color else True
                return False
            assert policy in ('always', 'never', 'no_color'), policy
            return {'always': True, 'never': False}.get(policy, policy)

        self._allow_colors = Namespace(**{
            name: process_color_policy(stream)
            for name, stream in self._out_files.items_ if name != 'console'
        })

        system_deprecation = _get_system_deprecation()
        if system_deprecation:
            self.deprecated_feature(system_deprecation.replace('\n', '\n                    '))

        if self.params.get('allow_unplayable_formats'):
            self.report_warning(
                f'You have asked for {self._format_err("UNPLAYABLE", self.Styles.EMPHASIS)} formats to be listed/downloaded. '
                'This is a developer option intended for debugging. \n'
                '         If you experience any issues while using this option, '
                f'{self._format_err("DO NOT", self.Styles.ERROR)} open a bug report')

        if self.params.get('bidi_workaround', False):
            try:
                import pty
                master, slave = pty.openpty()
                width = shutil.get_terminal_size().columns
                width_args = [] if width is None else ['-w', str(width)]
                sp_kwargs = {'stdin': subprocess.PIPE, 'stdout': slave, 'stderr': self._out_files.error}
                try:
                    self._output_process = Popen(['bidiv', *width_args], **sp_kwargs)
                except OSError:
                    self._output_process = Popen(['fribidi', '-c', 'UTF-8', *width_args], **sp_kwargs)
                self._output_channel = os.fdopen(master, 'rb')
            except OSError as ose:
                if ose.errno == errno.ENOENT:
                    self.report_warning(
                        'Could not find fribidi executable, ignoring --bidi-workaround. '
                        'Make sure that  fribidi  is an executable file in one of the directories in your $PATH.')
                else:
                    raise

        self.params['compat_opts'] = set(self.params.get('compat_opts', ()))
        self.params['http_headers'] = HTTPHeaderDict(std_headers, self.params.get('http_headers'))
        self._load_cookies(self.params['http_headers'].get('Cookie'))  # compat
        self.params['http_headers'].pop('Cookie', None)

        if auto_init and auto_init != 'no_verbose_header':
            self.print_debug_header()

        def check_deprecated(param, option, suggestion):
            if self.params.get(param) is not None:
                self.report_warning(f'{option} is deprecated. Use {suggestion} instead')
                return True
            return False

        if check_deprecated('cn_verification_proxy', '--cn-verification-proxy', '--geo-verification-proxy'):
            if self.params.get('geo_verification_proxy') is None:
                self.params['geo_verification_proxy'] = self.params['cn_verification_proxy']

        check_deprecated('autonumber', '--auto-number', '-o "%(autonumber)s-%(title)s.%(ext)s"')
        check_deprecated('usetitle', '--title', '-o "%(title)s-%(id)s.%(ext)s"')
        check_deprecated('useid', '--id', '-o "%(id)s.%(ext)s"')

        for msg in self.params.get('_warnings', []):
            self.report_warning(msg)
        for msg in self.params.get('_deprecation_warnings', []):
            self.deprecated_feature(msg)

        if impersonate_target := self.params.get('impersonate'):
            if not self._impersonate_target_available(impersonate_target):
                raise YoutubeDLError(
                    f'Impersonate target "{impersonate_target}" is not available. '
                    f'Use --list-impersonate-targets to see available targets. '
                    f'You may be missing dependencies required to support this target.')

        if 'list-formats' in self.params['compat_opts']:
            self.params['listformats_table'] = False

        if 'overwrites' not in self.params and self.params.get('nooverwrites') is not None:
            # nooverwrites was unnecessarily changed to overwrites
            # in 0c3d0f51778b153f65c21906031c2e091fcfb641
            # This ensures compatibility with both keys
            self.params['overwrites'] = not self.params['nooverwrites']
        elif self.params.get('overwrites') is None:
            self.params.pop('overwrites', None)
        else:
            self.params['nooverwrites'] = not self.params['overwrites']

        if self.params.get('simulate') is None and any((
            self.params.get('list_thumbnails'),
            self.params.get('listformats'),
            self.params.get('listsubtitles'),
        )):
            self.params['simulate'] = 'list_only'

        self.params.setdefault('forceprint', {})
        self.params.setdefault('print_to_file', {})

        # Compatibility with older syntax
        if not isinstance(params['forceprint'], dict):
            self.params['forceprint'] = {'video': params['forceprint']}

        if auto_init:
            self.add_default_info_extractors()

        if (sys.platform != 'win32'
                and sys.getfilesystemencoding() in ['ascii', 'ANSI_X3.4-1968']
                and not self.params.get('restrictfilenames', False)):
            # Unicode filesystem API will throw errors (#1474, #13027)
            self.report_warning(
                'Assuming --restrict-filenames since file system encoding '
                'cannot encode all characters. '
                'Set the LC_ALL environment variable to fix this.')
            self.params['restrictfilenames'] = True

        self._parse_outtmpl()

        # Creating format selector here allows us to catch syntax errors before the extraction
        self.format_selector = (
            self.params.get('format') if self.params.get('format') in (None, '-')
            else self.params['format'] if callable(self.params['format'])
            else self.build_format_selector(self.params['format']))

        hooks = {
            'post_hooks': self.add_post_hook,
            'progress_hooks': self.add_progress_hook,
            'postprocessor_hooks': self.add_postprocessor_hook,
        }
        for opt, fn in hooks.items():
            for ph in self.params.get(opt, []):
                fn(ph)

        for pp_def_raw in self.params.get('postprocessors', []):
            pp_def = dict(pp_def_raw)
            when = pp_def.pop('when', 'post_process')
            self.add_post_processor(
                get_postprocessor(pp_def.pop('key'))(self, **pp_def),
                when=when)

        def preload_download_archive(fn):
            """Preload the archive, if any is specified"""
            archive = set()
            if fn is None:
                return archive
            elif not is_path_like(fn):
                return fn

            self.write_debug(f'Loading archive file {fn!r}')
            try:
                with locked_file(fn, 'r', encoding='utf-8') as archive_file:
                    for line in archive_file:
                        archive.add(line.strip())
            except OSError as ioe:
                if ioe.errno != errno.ENOENT:
                    raise
            return archive

        self.archive = preload_download_archive(self.params.get('download_archive'))

    def warn_if_short_id(self, argv):
        # short YouTube ID starting with dash?
        idxs = [
            i for i, a in enumerate(argv)
            if re.match(r'^-[0-9A-Za-z_-]{10}$', a)]
        if idxs:
            correct_argv = (
                ['yt-dlp']
                + [a for i, a in enumerate(argv) if i not in idxs]
                + ['--'] + [argv[i] for i in idxs]
            )
            self.report_warning(
                'Long argument string detected. '
                f'Use -- to separate parameters and URLs, like this:\n{shell_quote(correct_argv)}')

    def add_info_extractor(self, ie):
        """Add an InfoExtractor object to the end of the list."""
        ie_key = ie.ie_key()
        self._ies[ie_key] = ie
        if not isinstance(ie, type):
            self._ies_instances[ie_key] = ie
            ie.set_downloader(self)

    def get_info_extractor(self, ie_key):
        """
        Get an instance of an IE with name ie_key, it will try to get one from
        the _ies list, if there's no instance it will create a new one and add
        it to the extractor list.
        """
        ie = self._ies_instances.get(ie_key)
        if ie is None:
            ie = get_info_extractor(ie_key)()
            self.add_info_extractor(ie)
        return ie

    def add_default_info_extractors(self):
        """
        Add the InfoExtractors returned by gen_extractors to the end of the list
        """
        all_ies = {ie.IE_NAME.lower(): ie for ie in gen_extractor_classes()}
        all_ies['end'] = UnsupportedURLIE()
        try:
            ie_names = orderedSet_from_options(
                self.params.get('allowed_extractors', ['default']), {
                    'all': list(all_ies),
                    'default': [name for name, ie in all_ies.items() if ie._ENABLED],
                }, use_regex=True)
        except re.error as e:
            raise ValueError(f'Wrong regex for allowed_extractors: {e.pattern}')
        for name in ie_names:
            self.add_info_extractor(all_ies[name])
        self.write_debug(f'Loaded {len(ie_names)} extractors')

    def add_post_processor(self, pp, when='post_process'):
        """Add a PostProcessor object to the end of the chain."""
        assert when in POSTPROCESS_WHEN, f'Invalid when={when}'
        self._pps[when].append(pp)
        pp.set_downloader(self)

    def add_post_hook(self, ph):
        """Add the post hook"""
        self._post_hooks.append(ph)

    def add_progress_hook(self, ph):
        """Add the download progress hook"""
        self._progress_hooks.append(ph)

    def add_postprocessor_hook(self, ph):
        """Add the postprocessing progress hook"""
        self._postprocessor_hooks.append(ph)
        for pps in self._pps.values():
            for pp in pps:
                pp.add_progress_hook(ph)

    def _bidi_workaround(self, message):
        if not hasattr(self, '_output_channel'):
            return message

        assert hasattr(self, '_output_process')
        assert isinstance(message, str)
        line_count = message.count('\n') + 1
        self._output_process.stdin.write((message + '\n').encode())
        self._output_process.stdin.flush()
        res = ''.join(self._output_channel.readline().decode()
                      for _ in range(line_count))
        return res[:-len('\n')]

    def _write_string(self, message, out=None, only_once=False):
        if only_once:
            if message in self._printed_messages:
                return
            self._printed_messages.add(message)
        write_string(message, out=out, encoding=self.params.get('encoding'))

    def to_stdout(self, message, skip_eol=False, quiet=None):
        """Print message to stdout"""
        if quiet is not None:
            self.deprecation_warning('"YoutubeDL.to_stdout" no longer accepts the argument quiet. '
                                     'Use "YoutubeDL.to_screen" instead')
        if skip_eol is not False:
            self.deprecation_warning('"YoutubeDL.to_stdout" no longer accepts the argument skip_eol. '
                                     'Use "YoutubeDL.to_screen" instead')
        self._write_string(f'{self._bidi_workaround(message)}\n', self._out_files.out)

    def to_screen(self, message, skip_eol=False, quiet=None, only_once=False):
        """Print message to screen if not in quiet mode"""
        if self.params.get('logger'):
            self.params['logger'].debug(message)
            return
        if (self.params.get('quiet') if quiet is None else quiet) and not self.params.get('verbose'):
            return
        self._write_string(
            '{}{}'.format(self._bidi_workaround(message), ('' if skip_eol else '\n')),
            self._out_files.screen, only_once=only_once)

    def to_stderr(self, message, only_once=False):
        """Print message to stderr"""
        assert isinstance(message, str)
        if self.params.get('logger'):
            self.params['logger'].error(message)
        else:
            self._write_string(f'{self._bidi_workaround(message)}\n', self._out_files.error, only_once=only_once)

    def _send_console_code(self, code):
        if compat_os_name == 'nt' or not self._out_files.console:
            return
        self._write_string(code, self._out_files.console)

    def to_console_title(self, message):
        if not self.params.get('consoletitle', False):
            return
        message = remove_terminal_sequences(message)
        if compat_os_name == 'nt':
            if ctypes.windll.kernel32.GetConsoleWindow():
                # c_wchar_p() might not be necessary if `message` is
                # already of type unicode()
                ctypes.windll.kernel32.SetConsoleTitleW(ctypes.c_wchar_p(message))
        else:
            self._send_console_code(f'\033]0;{message}\007')

    def save_console_title(self):
        if not self.params.get('consoletitle') or self.params.get('simulate'):
            return
        self._send_console_code('\033[22;0t')  # Save the title on stack

    def restore_console_title(self):
        if not self.params.get('consoletitle') or self.params.get('simulate'):
            return
        self._send_console_code('\033[23;0t')  # Restore the title from stack

    def __enter__(self):
        self.save_console_title()
        return self

    def save_cookies(self):
        if self.params.get('cookiefile') is not None:
            self.cookiejar.save()

    def __exit__(self, *args):
        self.restore_console_title()
        self.close()

    def close(self):
        self.save_cookies()
        if '_request_director' in self.__dict__:
            self._request_director.close()
            del self._request_director

    def trouble(self, message=None, tb=None, is_error=True):
        """Determine action to take when a download problem appears.

        Depending on if the downloader has been configured to ignore
        download errors or not, this method may throw an exception or
        not when errors are found, after printing the message.

        @param tb          If given, is additional traceback information
        @param is_error    Whether to raise error according to ignorerrors
        """
        if message is not None:
            self.to_stderr(message)
        if self.params.get('verbose'):
            if tb is None:
                if sys.exc_info()[0]:  # if .trouble has been called from an except block
                    tb = ''
                    if hasattr(sys.exc_info()[1], 'exc_info') and sys.exc_info()[1].exc_info[0]:
                        tb += ''.join(traceback.format_exception(*sys.exc_info()[1].exc_info))
                    tb += encode_compat_str(traceback.format_exc())
                else:
                    tb_data = traceback.format_list(traceback.extract_stack())
                    tb = ''.join(tb_data)
            if tb:
                self.to_stderr(tb)
        if not is_error:
            return
        if not self.params.get('ignoreerrors'):
            if sys.exc_info()[0] and hasattr(sys.exc_info()[1], 'exc_info') and sys.exc_info()[1].exc_info[0]:
                exc_info = sys.exc_info()[1].exc_info
            else:
                exc_info = sys.exc_info()
            raise DownloadError(message, exc_info)
        self._download_retcode = 1

    Styles = Namespace(
        HEADERS='yellow',
        EMPHASIS='light blue',
        FILENAME='green',
        ID='green',
        DELIM='blue',
        ERROR='red',
        BAD_FORMAT='light red',
        WARNING='yellow',
        SUPPRESS='light black',
    )

    def _format_text(self, handle, allow_colors, text, f, fallback=None, *, test_encoding=False):
        text = str(text)
        if test_encoding:
            original_text = text
            # handle.encoding can be None. See https://github.com/yt-dlp/yt-dlp/issues/2711
            encoding = self.params.get('encoding') or getattr(handle, 'encoding', None) or 'ascii'
            text = text.encode(encoding, 'ignore').decode(encoding)
            if fallback is not None and text != original_text:
                text = fallback
        return format_text(text, f) if allow_colors is True else text if fallback is None else fallback

    def _format_out(self, *args, **kwargs):
        return self._format_text(self._out_files.out, self._allow_colors.out, *args, **kwargs)

    def _format_screen(self, *args, **kwargs):
        return self._format_text(self._out_files.screen, self._allow_colors.screen, *args, **kwargs)

    def _format_err(self, *args, **kwargs):
        return self._format_text(self._out_files.error, self._allow_colors.error, *args, **kwargs)

    def report_warning(self, message, only_once=False):
        """
        Print the message to stderr, it will be prefixed with 'WARNING:'
        If stderr is a tty file the 'WARNING:' will be colored
        """
        if self.params.get('logger') is not None:
            self.params['logger'].warning(message)
        else:
            if self.params.get('no_warnings'):
                return
            self.to_stderr(f'{self._format_err("WARNING:", self.Styles.WARNING)} {message}', only_once)

    def deprecation_warning(self, message, *, stacklevel=0):
        deprecation_warning(
            message, stacklevel=stacklevel + 1, printer=self.report_error, is_error=False)

    def deprecated_feature(self, message):
        if self.params.get('logger') is not None:
            self.params['logger'].warning(f'Deprecated Feature: {message}')
        self.to_stderr(f'{self._format_err("Deprecated Feature:", self.Styles.ERROR)} {message}', True)

    def report_error(self, message, *args, **kwargs):
        """
        Do the same as trouble, but prefixes the message with 'ERROR:', colored
        in red if stderr is a tty file.
        """
        self.trouble(f'{self._format_err("ERROR:", self.Styles.ERROR)} {message}', *args, **kwargs)

    def write_debug(self, message, only_once=False):
        """Log debug message or Print message to stderr"""
        if not self.params.get('verbose', False):
            return
        message = f'[debug] {message}'
        if self.params.get('logger'):
            self.params['logger'].debug(message)
        else:
            self.to_stderr(message, only_once)

    def report_file_already_downloaded(self, file_name):
        """Report file has already been fully downloaded."""
        try:
            self.to_screen(f'[download] {file_name} has already been downloaded')
        except UnicodeEncodeError:
            self.to_screen('[download] The file has already been downloaded')

    def report_file_delete(self, file_name):
        """Report that existing file will be deleted."""
        try:
            self.to_screen(f'Deleting existing file {file_name}')
        except UnicodeEncodeError:
            self.to_screen('Deleting existing file')

    def raise_no_formats(self, info, forced=False, *, msg=None):
        has_drm = info.get('_has_drm')
        ignored, expected = self.params.get('ignore_no_formats_error'), bool(msg)
        msg = msg or has_drm and 'This video is DRM protected' or 'No video formats found!'
        if forced or not ignored:
            raise ExtractorError(msg, video_id=info['id'], ie=info['extractor'],
                                 expected=has_drm or ignored or expected)
        else:
            self.report_warning(msg)

    def parse_outtmpl(self):
        self.deprecation_warning('"YoutubeDL.parse_outtmpl" is deprecated and may be removed in a future version')
        self._parse_outtmpl()
        return self.params['outtmpl']

    def _parse_outtmpl(self):
        sanitize = IDENTITY
        if self.params.get('restrictfilenames'):  # Remove spaces in the default template
            sanitize = lambda x: x.replace(' - ', ' ').replace(' ', '-')

        outtmpl = self.params.setdefault('outtmpl', {})
        if not isinstance(outtmpl, dict):
            self.params['outtmpl'] = outtmpl = {'default': outtmpl}
        outtmpl.update({k: sanitize(v) for k, v in DEFAULT_OUTTMPL.items() if outtmpl.get(k) is None})

    def get_output_path(self, dir_type='', filename=None):
        paths = self.params.get('paths', {})
        assert isinstance(paths, dict), '"paths" parameter must be a dictionary'
        path = os.path.join(
            expand_path(paths.get('home', '').strip()),
            expand_path(paths.get(dir_type, '').strip()) if dir_type else '',
            filename or '')
        return sanitize_path(path, force=self.params.get('windowsfilenames'))

    @staticmethod
    def _outtmpl_expandpath(outtmpl):
        # expand_path translates '%%' into '%' and '$$' into '$'
        # correspondingly that is not what we want since we need to keep
        # '%%' intact for template dict substitution step. Working around
        # with boundary-alike separator hack.
        sep = ''.join(random.choices(string.ascii_letters, k=32))
        outtmpl = outtmpl.replace('%%', f'%{sep}%').replace('$$', f'${sep}$')

        # outtmpl should be expand_path'ed before template dict substitution
        # because meta fields may contain env variables we don't want to
        # be expanded. E.g. for outtmpl "%(title)s.%(ext)s" and
        # title "Hello $PATH", we don't want `$PATH` to be expanded.
        return expand_path(outtmpl).replace(sep, '')

    @staticmethod
    def escape_outtmpl(outtmpl):
        """ Escape any remaining strings like %s, %abc% etc. """
        return re.sub(
            STR_FORMAT_RE_TMPL.format('', '(?![%(\0])'),
            lambda mobj: ('' if mobj.group('has_key') else '%') + mobj.group(0),
            outtmpl)

    @classmethod
    def validate_outtmpl(cls, outtmpl):
        """ @return None or Exception object """
        outtmpl = re.sub(
            STR_FORMAT_RE_TMPL.format('[^)]*', '[ljhqBUDS]'),
            lambda mobj: f'{mobj.group(0)[:-1]}s',
            cls._outtmpl_expandpath(outtmpl))
        try:
            cls.escape_outtmpl(outtmpl) % collections.defaultdict(int)
            return None
        except ValueError as err:
            return err

    @staticmethod
    def _copy_infodict(info_dict):
        info_dict = dict(info_dict)
        info_dict.pop('__postprocessors', None)
        info_dict.pop('__pending_error', None)
        return info_dict

    def prepare_outtmpl(self, outtmpl, info_dict, sanitize=False):
        """ Make the outtmpl and info_dict suitable for substitution: ydl.escape_outtmpl(outtmpl) % info_dict
        @param sanitize    Whether to sanitize the output as a filename.
                           For backward compatibility, a function can also be passed
        """

        info_dict.setdefault('epoch', int(time.time()))  # keep epoch consistent once set

        info_dict = self._copy_infodict(info_dict)
        info_dict['duration_string'] = (  # %(duration>%H-%M-%S)s is wrong if duration > 24hrs
            formatSeconds(info_dict['duration'], '-' if sanitize else ':')
            if info_dict.get('duration', None) is not None
            else None)
        info_dict['autonumber'] = int(self.params.get('autonumber_start', 1) - 1 + self._num_downloads)
        info_dict['video_autonumber'] = self._num_videos
        if info_dict.get('resolution') is None:
            info_dict['resolution'] = self.format_resolution(info_dict, default=None)

        # For fields playlist_index, playlist_autonumber and autonumber convert all occurrences
        # of %(field)s to %(field)0Nd for backward compatibility
        field_size_compat_map = {
            'playlist_index': number_of_digits(info_dict.get('__last_playlist_index') or 0),
            'playlist_autonumber': number_of_digits(info_dict.get('n_entries') or 0),
            'autonumber': self.params.get('autonumber_size') or 5,
        }

        TMPL_DICT = {}
        EXTERNAL_FORMAT_RE = re.compile(STR_FORMAT_RE_TMPL.format('[^)]*', f'[{STR_FORMAT_TYPES}ljhqBUDS]'))
        MATH_FUNCTIONS = {
            '+': float.__add__,
            '-': float.__sub__,
            '*': float.__mul__,
        }
        # Field is of the form key1.key2...
        # where keys (except first) can be string, int, slice or "{field, ...}"
        FIELD_INNER_RE = r'(?:\w+|%(num)s|%(num)s?(?::%(num)s?){1,2})' % {'num': r'(?:-?\d+)'}  # noqa: UP031
        FIELD_RE = r'\w*(?:\.(?:%(inner)s|{%(field)s(?:,%(field)s)*}))*' % {  # noqa: UP031
            'inner': FIELD_INNER_RE,
            'field': rf'\w*(?:\.{FIELD_INNER_RE})*',
        }
        MATH_FIELD_RE = rf'(?:{FIELD_RE}|-?{NUMBER_RE})'
        MATH_OPERATORS_RE = r'(?:{})'.format('|'.join(map(re.escape, MATH_FUNCTIONS.keys())))
        INTERNAL_FORMAT_RE = re.compile(rf'''(?xs)
            (?P-)?
            (?P{FIELD_RE})
            (?P(?:{MATH_OPERATORS_RE}{MATH_FIELD_RE})*)
            (?:>(?P.+?))?
            (?P
                (?P(?.*?))?
                (?:\|(?P.*?))?
            )$''')

        def _from_user_input(field):
            if field == ':':
                return ...
            elif ':' in field:
                return slice(*map(int_or_none, field.split(':')))
            elif int_or_none(field) is not None:
                return int(field)
            return field

        def _traverse_infodict(fields):
            fields = [f for x in re.split(r'\.({.+?})\.?', fields)
                      for f in ([x] if x.startswith('{') else x.split('.'))]
            for i in (0, -1):
                if fields and not fields[i]:
                    fields.pop(i)

            for i, f in enumerate(fields):
                if not f.startswith('{'):
                    fields[i] = _from_user_input(f)
                    continue
                assert f.endswith('}'), f'No closing brace for {f} in {fields}'
                fields[i] = {k: list(map(_from_user_input, k.split('.'))) for k in f[1:-1].split(',')}

            return traverse_obj(info_dict, fields, traverse_string=True)

        def get_value(mdict):
            # Object traversal
            value = _traverse_infodict(mdict['fields'])
            # Negative
            if mdict['negate']:
                value = float_or_none(value)
                if value is not None:
                    value *= -1
            # Do maths
            offset_key = mdict['maths']
            if offset_key:
                value = float_or_none(value)
                operator = None
                while offset_key:
                    item = re.match(
                        MATH_FIELD_RE if operator else MATH_OPERATORS_RE,
                        offset_key).group(0)
                    offset_key = offset_key[len(item):]
                    if operator is None:
                        operator = MATH_FUNCTIONS[item]
                        continue
                    item, multiplier = (item[1:], -1) if item[0] == '-' else (item, 1)
                    offset = float_or_none(item)
                    if offset is None:
                        offset = float_or_none(_traverse_infodict(item))
                    try:
                        value = operator(value, multiplier * offset)
                    except (TypeError, ZeroDivisionError):
                        return None
                    operator = None
            # Datetime formatting
            if mdict['strf_format']:
                value = strftime_or_none(value, mdict['strf_format'].replace('\\,', ','))

            # XXX: Workaround for https://github.com/yt-dlp/yt-dlp/issues/4485
            if sanitize and value == '':
                value = None
            return value

        na = self.params.get('outtmpl_na_placeholder', 'NA')

        def filename_sanitizer(key, value, restricted=self.params.get('restrictfilenames')):
            return sanitize_filename(str(value), restricted=restricted, is_id=(
                bool(re.search(r'(^|[_.])id(\.|$)', key))
                if 'filename-sanitization' in self.params['compat_opts']
                else NO_DEFAULT))

        sanitizer = sanitize if callable(sanitize) else filename_sanitizer
        sanitize = bool(sanitize)

        def _dumpjson_default(obj):
            if isinstance(obj, (set, LazyList)):
                return list(obj)
            return repr(obj)

        class _ReplacementFormatter(string.Formatter):
            def get_field(self, field_name, args, kwargs):
                if field_name.isdigit():
                    return args[0], -1
                raise ValueError('Unsupported field')

        replacement_formatter = _ReplacementFormatter()

        def create_key(outer_mobj):
            if not outer_mobj.group('has_key'):
                return outer_mobj.group(0)
            key = outer_mobj.group('key')
            mobj = re.match(INTERNAL_FORMAT_RE, key)
            value, replacement, default, last_field = None, None, na, ''
            while mobj:
                mobj = mobj.groupdict()
                default = mobj['default'] if mobj['default'] is not None else default
                value = get_value(mobj)
                last_field, replacement = mobj['fields'], mobj['replacement']
                if value is None and mobj['alternate']:
                    mobj = re.match(INTERNAL_FORMAT_RE, mobj['remaining'][1:])
                else:
                    break

            if None not in (value, replacement):
                try:
                    value = replacement_formatter.format(replacement, value)
                except ValueError:
                    value, default = None, na

            fmt = outer_mobj.group('format')
            if fmt == 's' and last_field in field_size_compat_map and isinstance(value, int):
                fmt = f'0{field_size_compat_map[last_field]:d}d'

            flags = outer_mobj.group('conversion') or ''
            str_fmt = f'{fmt[:-1]}s'
            if value is None:
                value, fmt = default, 's'
            elif fmt[-1] == 'l':  # list
                delim = '\n' if '#' in flags else ', '
                value, fmt = delim.join(map(str, variadic(value, allowed_types=(str, bytes)))), str_fmt
            elif fmt[-1] == 'j':  # json
                value, fmt = json.dumps(
                    value, default=_dumpjson_default,
                    indent=4 if '#' in flags else None, ensure_ascii='+' not in flags), str_fmt
            elif fmt[-1] == 'h':  # html
                value, fmt = escapeHTML(str(value)), str_fmt
            elif fmt[-1] == 'q':  # quoted
                value = map(str, variadic(value) if '#' in flags else [value])
                value, fmt = shell_quote(value, shell=True), str_fmt
            elif fmt[-1] == 'B':  # bytes
                value = f'%{str_fmt}'.encode() % str(value).encode()
                value, fmt = value.decode('utf-8', 'ignore'), 's'
            elif fmt[-1] == 'U':  # unicode normalized
                value, fmt = unicodedata.normalize(
                    # "+" = compatibility equivalence, "#" = NFD
                    'NF{}{}'.format('K' if '+' in flags else '', 'D' if '#' in flags else 'C'),
                    value), str_fmt
            elif fmt[-1] == 'D':  # decimal suffix
                num_fmt, fmt = fmt[:-1].replace('#', ''), 's'
                value = format_decimal_suffix(value, f'%{num_fmt}f%s' if num_fmt else '%d%s',
                                              factor=1024 if '#' in flags else 1000)
            elif fmt[-1] == 'S':  # filename sanitization
                value, fmt = filename_sanitizer(last_field, value, restricted='#' in flags), str_fmt
            elif fmt[-1] == 'c':
                if value:
                    value = str(value)[0]
                else:
                    fmt = str_fmt
            elif fmt[-1] not in 'rsa':  # numeric
                value = float_or_none(value)
                if value is None:
                    value, fmt = default, 's'

            if sanitize:
                # If value is an object, sanitize might convert it to a string
                # So we convert it to repr first
                if fmt[-1] == 'r':
                    value, fmt = repr(value), str_fmt
                elif fmt[-1] == 'a':
                    value, fmt = ascii(value), str_fmt
                if fmt[-1] in 'csra':
                    value = sanitizer(last_field, value)

            key = '{}\0{}'.format(key.replace('%', '%\0'), outer_mobj.group('format'))
            TMPL_DICT[key] = value
            return '{prefix}%({key}){fmt}'.format(key=key, fmt=fmt, prefix=outer_mobj.group('prefix'))

        return EXTERNAL_FORMAT_RE.sub(create_key, outtmpl), TMPL_DICT

    def evaluate_outtmpl(self, outtmpl, info_dict, *args, **kwargs):
        outtmpl, info_dict = self.prepare_outtmpl(outtmpl, info_dict, *args, **kwargs)
        return self.escape_outtmpl(outtmpl) % info_dict

    @_catch_unsafe_extension_error
    def _prepare_filename(self, info_dict, *, outtmpl=None, tmpl_type=None):
        assert None in (outtmpl, tmpl_type), 'outtmpl and tmpl_type are mutually exclusive'
        if outtmpl is None:
            outtmpl = self.params['outtmpl'].get(tmpl_type or 'default', self.params['outtmpl']['default'])
        try:
            outtmpl = self._outtmpl_expandpath(outtmpl)
            filename = self.evaluate_outtmpl(outtmpl, info_dict, True)
            if not filename:
                return None

            if tmpl_type in ('', 'temp'):
                final_ext, ext = self.params.get('final_ext'), info_dict.get('ext')
                if final_ext and ext and final_ext != ext and filename.endswith(f'.{final_ext}'):
                    filename = replace_extension(filename, ext, final_ext)
            elif tmpl_type:
                force_ext = OUTTMPL_TYPES[tmpl_type]
                if force_ext:
                    filename = replace_extension(filename, force_ext, info_dict.get('ext'))

            # https://github.com/blackjack4494/youtube-dlc/issues/85
            trim_file_name = self.params.get('trim_file_name', False)
            if trim_file_name:
                no_ext, *ext = filename.rsplit('.', 2)
                filename = join_nonempty(no_ext[:trim_file_name], *ext, delim='.')

            return filename
        except ValueError as err:
            self.report_error('Error in output template: ' + str(err) + ' (encoding: ' + repr(preferredencoding()) + ')')
            return None

    def prepare_filename(self, info_dict, dir_type='', *, outtmpl=None, warn=False):
        """Generate the output filename"""
        if outtmpl:
            assert not dir_type, 'outtmpl and dir_type are mutually exclusive'
            dir_type = None
        filename = self._prepare_filename(info_dict, tmpl_type=dir_type, outtmpl=outtmpl)
        if not filename and dir_type not in ('', 'temp'):
            return ''

        if warn:
            if not self.params.get('paths'):
                pass
            elif filename == '-':
                self.report_warning('--paths is ignored when an outputting to stdout', only_once=True)
            elif os.path.isabs(filename):
                self.report_warning('--paths is ignored since an absolute path is given in output template', only_once=True)
        if filename == '-' or not filename:
            return filename

        return self.get_output_path(dir_type, filename)

    def _match_entry(self, info_dict, incomplete=False, silent=False):
        """Returns None if the file should be downloaded"""
        _type = 'video' if 'playlist-match-filter' in self.params['compat_opts'] else info_dict.get('_type', 'video')
        assert incomplete or _type == 'video', 'Only video result can be considered complete'

        video_title = info_dict.get('title', info_dict.get('id', 'entry'))

        def check_filter():
            if _type in ('playlist', 'multi_video'):
                return
            elif _type in ('url', 'url_transparent') and not try_call(
                    lambda: self.get_info_extractor(info_dict['ie_key']).is_single_video(info_dict['url'])):
                return

            if 'title' in info_dict:
                # This can happen when we're just evaluating the playlist
                title = info_dict['title']
                matchtitle = self.params.get('matchtitle', False)
                if matchtitle:
                    if not re.search(matchtitle, title, re.IGNORECASE):
                        return '"' + title + '" title did not match pattern "' + matchtitle + '"'
                rejecttitle = self.params.get('rejecttitle', False)
                if rejecttitle:
                    if re.search(rejecttitle, title, re.IGNORECASE):
                        return '"' + title + '" title matched reject pattern "' + rejecttitle + '"'

            date = info_dict.get('upload_date')
            if date is not None:
                date_range = self.params.get('daterange', DateRange())
                if date not in date_range:
                    return f'{date_from_str(date).isoformat()} upload date is not in range {date_range}'
            view_count = info_dict.get('view_count')
            if view_count is not None:
                min_views = self.params.get('min_views')
                if min_views is not None and view_count  max_views:
                    return 'Skipping %s, because it has exceeded the maximum view count (%d/%d)' % (video_title, view_count, max_views)
            if age_restricted(info_dict.get('age_limit'), self.params.get('age_limit')):
                return f'Skipping "{video_title}" because it is age restricted'

            match_filter = self.params.get('match_filter')
            if match_filter is None:
                return None

            cancelled = None
            try:
                try:
                    ret = match_filter(info_dict, incomplete=incomplete)
                except TypeError:
                    # For backward compatibility
                    ret = None if incomplete else match_filter(info_dict)
            except DownloadCancelled as err:
                if err.msg is not NO_DEFAULT:
                    raise
                ret, cancelled = err.msg, err

            if ret is NO_DEFAULT:
                while True:
                    filename = self._format_screen(self.prepare_filename(info_dict), self.Styles.FILENAME)
                    reply = input(self._format_screen(
                        f'Download "{filename}"? (Y/n): ', self.Styles.EMPHASIS)).lower().strip()
                    if reply in {'y', ''}:
                        return None
                    elif reply == 'n':
                        if cancelled:
                            raise type(cancelled)(f'Skipping {video_title}')
                        return f'Skipping {video_title}'
            return ret

        if self.in_download_archive(info_dict):
            reason = ''.join((
                format_field(info_dict, 'id', f'{self._format_screen("%s", self.Styles.ID)}: '),
                format_field(info_dict, 'title', f'{self._format_screen("%s", self.Styles.EMPHASIS)} '),
                'has already been recorded in the archive'))
            break_opt, break_err = 'break_on_existing', ExistingVideoReached
        else:
            try:
                reason = check_filter()
            except DownloadCancelled as e:
                reason, break_opt, break_err = e.msg, 'match_filter', type(e)
            else:
                break_opt, break_err = 'break_on_reject', RejectedVideoReached
        if reason is not None:
            if not silent:
                self.to_screen('[download] ' + reason)
            if self.params.get(break_opt, False):
                raise break_err()
        return reason

    @staticmethod
    def add_extra_info(info_dict, extra_info):
        """Set the keys from extra_info in info dict if they are missing"""
        for key, value in extra_info.items():
            info_dict.setdefault(key, value)

    def extract_info(self, url, download=True, ie_key=None, extra_info=None,
                     process=True, force_generic_extractor=False):
        """
        Extract and return the information dictionary of the URL

        Arguments:
        @param url          URL to extract

        Keyword arguments:
        @param download     Whether to download videos
        @param process      Whether to resolve all unresolved references (URLs, playlist items).
                            Must be True for download to work
        @param ie_key       Use only the extractor with this key

        @param extra_info   Dictionary containing the extra values to add to the info (For internal use only)
        @force_generic_extractor  Force using the generic extractor (Deprecated; use ie_key='Generic')
        """

        if extra_info is None:
            extra_info = {}

        if not ie_key and force_generic_extractor:
            ie_key = 'Generic'

        if ie_key:
            ies = {ie_key: self._ies[ie_key]} if ie_key in self._ies else {}
        else:
            ies = self._ies

        for key, ie in ies.items():
            if not ie.suitable(url):
                continue

            if not ie.working():
                self.report_warning('The program functionality for this site has been marked as broken, '
                                    'and will probably not work.')

            temp_id = ie.get_temp_id(url)
            if temp_id is not None and self.in_download_archive({'id': temp_id, 'ie_key': key}):
                self.to_screen(f'[download] {self._format_screen(temp_id, self.Styles.ID)}: '
                               'has already been recorded in the archive')
                if self.params.get('break_on_existing', False):
                    raise ExistingVideoReached
                break
            return self.__extract_info(url, self.get_info_extractor(key), download, extra_info, process)
        else:
            extractors_restricted = self.params.get('allowed_extractors') not in (None, ['default'])
            self.report_error(f'No suitable extractor{format_field(ie_key, None, " (%s)")} found for URL {url}',
                              tb=False if extractors_restricted else None)

    def _handle_extraction_exceptions(func):
        @functools.wraps(func)
        def wrapper(self, *args, **kwargs):
            while True:
                try:
                    return func(self, *args, **kwargs)
                except (DownloadCancelled, LazyList.IndexError, PagedList.IndexError):
                    raise
                except ReExtractInfo as e:
                    if e.expected:
                        self.to_screen(f'{e}; Re-extracting data')
                    else:
                        self.to_stderr('\r')
                        self.report_warning(f'{e}; Re-extracting data')
                    continue
                except GeoRestrictedError as e:
                    msg = e.msg
                    if e.countries:
                        msg += '\nThis video is available in {}.'.format(', '.join(
                            map(ISO3166Utils.short2full, e.countries)))
                    msg += '\nYou might want to use a VPN or a proxy server (with --proxy) to workaround.'
                    self.report_error(msg)
                except ExtractorError as e:  # An error we somewhat expected
                    self.report_error(str(e), e.format_traceback())
                except Exception as e:
                    if self.params.get('ignoreerrors'):
                        self.report_error(str(e), tb=encode_compat_str(traceback.format_exc()))
                    else:
                        raise
                break
        return wrapper

    def _wait_for_video(self, ie_result={}):
        if (not self.params.get('wait_for_video')
                or ie_result.get('_type', 'video') != 'video'
                or ie_result.get('formats') or ie_result.get('url')):
            return

        format_dur = lambda dur: '%02d:%02d:%02d' % timetuple_from_msec(dur * 1000)[:-1]
        last_msg = ''

        def progress(msg):
            nonlocal last_msg
            full_msg = f'{msg}\n'
            if not self.params.get('noprogress'):
                full_msg = msg + ' ' * (len(last_msg) - len(msg)) + '\r'
            elif last_msg:
                return
            self.to_screen(full_msg, skip_eol=True)
            last_msg = msg

        min_wait, max_wait = self.params.get('wait_for_video')
        diff = try_get(ie_result, lambda x: x['release_timestamp'] - time.time())
        if diff is None and ie_result.get('live_status') == 'is_upcoming':
            diff = round(random.uniform(min_wait, max_wait) if (max_wait and min_wait) else (max_wait or min_wait), 0)
            self.report_warning('Release time of video is not known')
        elif ie_result and (diff or 0) '
        if self._match_entry(common_info, incomplete=True) is not None:
            return
        self.to_screen(f'[download] Downloading {ie_result["_type"]}: {title}')

        all_entries = PlaylistEntries(self, ie_result)
        entries = orderedSet(all_entries.get_requested_items(), lazy=True)

        lazy = self.params.get('lazy_playlist')
        if lazy:
            resolved_entries, n_entries = [], 'N/A'
            ie_result['requested_entries'], ie_result['entries'] = None, None
        else:
            entries = resolved_entries = list(entries)
            n_entries = len(resolved_entries)
            ie_result['requested_entries'], ie_result['entries'] = tuple(zip(*resolved_entries)) or ([], [])
        if not ie_result.get('playlist_count'):
            # Better to do this after potentially exhausting entries
            ie_result['playlist_count'] = all_entries.get_full_count()

        extra = self._playlist_infodict(ie_result, n_entries=int_or_none(n_entries))
        ie_copy = collections.ChainMap(ie_result, extra)

        _infojson_written = False
        write_playlist_files = self.params.get('allow_playlist_files', True)
        if write_playlist_files and self.params.get('list_thumbnails'):
            self.list_thumbnails(ie_result)
        if write_playlist_files and not self.params.get('simulate'):
            _infojson_written = self._write_info_json(
                'playlist', ie_result, self.prepare_filename(ie_copy, 'pl_infojson'))
            if _infojson_written is None:
                return
            if self._write_description('playlist', ie_result,
                                       self.prepare_filename(ie_copy, 'pl_description')) is None:
                return
            # TODO: This should be passed to ThumbnailsConvertor if necessary
            self._write_thumbnails('playlist', ie_result, self.prepare_filename(ie_copy, 'pl_thumbnail'))

        if lazy:
            if self.params.get('playlistreverse') or self.params.get('playlistrandom'):
                self.report_warning('playlistreverse and playlistrandom are not supported with lazy_playlist', only_once=True)
        elif self.params.get('playlistreverse'):
            entries.reverse()
        elif self.params.get('playlistrandom'):
            random.shuffle(entries)

        self.to_screen(f'[{ie_result["extractor"]}] Playlist {title}: Downloading {n_entries} items'
                       f'{format_field(ie_result, "playlist_count", " of %s")}')

        keep_resolved_entries = self.params.get('extract_flat') != 'discard'
        if self.params.get('extract_flat') == 'discard_in_playlist':
            keep_resolved_entries = ie_result['_type'] != 'playlist'
        if keep_resolved_entries:
            self.write_debug('The information of all playlist entries will be held in memory')

        failures = 0
        max_failures = self.params.get('skip_playlist_after_errors') or float('inf')
        for i, (playlist_index, entry) in enumerate(entries):
            if lazy:
                resolved_entries.append((playlist_index, entry))
            if not entry:
                continue

            entry['__x_forwarded_for_ip'] = ie_result.get('__x_forwarded_for_ip')
            if not lazy and 'playlist-index' in self.params['compat_opts']:
                playlist_index = ie_result['requested_entries'][i]

            entry_copy = collections.ChainMap(entry, {
                **common_info,
                'n_entries': int_or_none(n_entries),
                'playlist_index': playlist_index,
                'playlist_autonumber': i + 1,
            })

            if self._match_entry(entry_copy, incomplete=True) is not None:
                # For compatabilty with youtube-dl. See https://github.com/yt-dlp/yt-dlp/issues/4369
                resolved_entries[i] = (playlist_index, NO_DEFAULT)
                continue

            self.to_screen(
                f'[download] Downloading item {self._format_screen(i + 1, self.Styles.ID)} '
                f'of {self._format_screen(n_entries, self.Styles.EMPHASIS)}')

            entry_result = self.__process_iterable_entry(entry, download, collections.ChainMap({
                'playlist_index': playlist_index,
                'playlist_autonumber': i + 1,
            }, extra))
            if not entry_result:
                failures += 1
            if failures >= max_failures:
                self.report_error(
                    f'Skipping the remaining entries in playlist "{title}" since {failures} items failed extraction')
                break
            if keep_resolved_entries:
                resolved_entries[i] = (playlist_index, entry_result)

        # Update with processed data
        ie_result['entries'] = [e for _, e in resolved_entries if e is not NO_DEFAULT]
        ie_result['requested_entries'] = [i for i, e in resolved_entries if e is not NO_DEFAULT]
        if ie_result['requested_entries'] == try_call(lambda: list(range(1, ie_result['playlist_count'] + 1))):
            # Do not set for full playlist
            ie_result.pop('requested_entries')

        # Write the updated info to json
        if _infojson_written is True and self._write_info_json(
                'updated playlist', ie_result,
                self.prepare_filename(ie_copy, 'pl_infojson'), overwrite=True) is None:
            return

        ie_result = self.run_all_pps('playlist', ie_result)
        self.to_screen(f'[download] Finished downloading playlist: {title}')
        return ie_result

    @_handle_extraction_exceptions
    def __process_iterable_entry(self, entry, download, extra_info):
        return self.process_ie_result(
            entry, download=download, extra_info=extra_info)

    def _build_format_filter(self, filter_spec):
        " Returns a function to filter the formats according to the filter_spec "

        OPERATORS = {
            '': operator.gt,
            '>=': operator.ge,
            '=': operator.eq,
            '!=': operator.ne,
        }
        operator_rex = re.compile(r'''(?x)\s*
            (?P[\w.-]+)\s*
            (?P{})(?P\s*\?)?\s*
            (?P[0-9.]+(?:[kKmMgGtTpPeEzZyY]i?[Bb]?)?)\s*
            '''.format('|'.join(map(re.escape, OPERATORS.keys()))))
        m = operator_rex.fullmatch(filter_spec)
        if m:
            try:
                comparison_value = int(m.group('value'))
            except ValueError:
                comparison_value = parse_filesize(m.group('value'))
                if comparison_value is None:
                    comparison_value = parse_filesize(m.group('value') + 'B')
                if comparison_value is None:
                    raise ValueError(
                        'Invalid value {!r} in format specification {!r}'.format(
                            m.group('value'), filter_spec))
            op = OPERATORS[m.group('op')]

        if not m:
            STR_OPERATORS = {
                '=': operator.eq,
                '^=': lambda attr, value: attr.startswith(value),
                '$=': lambda attr, value: attr.endswith(value),
                '*=': lambda attr, value: value in attr,
                '~=': lambda attr, value: value.search(attr) is not None,
            }
            str_operator_rex = re.compile(r'''(?x)\s*
                (?P[a-zA-Z0-9._-]+)\s*
                (?P!\s*)?(?P{})\s*(?P\?\s*)?
                (?P["'])?
                (?P(?(quote)(?:(?!(?P=quote))[^\\]|\\.)+|[\w.-]+))
                (?(quote)(?P=quote))\s*
                '''.format('|'.join(map(re.escape, STR_OPERATORS.keys()))))
            m = str_operator_rex.fullmatch(filter_spec)
            if m:
                if m.group('op') == '~=':
                    comparison_value = re.compile(m.group('value'))
                else:
                    comparison_value = re.sub(r'''\\([\\"'])''', r'\1', m.group('value'))
                str_op = STR_OPERATORS[m.group('op')]
                if m.group('negation'):
                    op = lambda attr, value: not str_op(attr, value)
                else:
                    op = str_op

        if not m:
            raise SyntaxError(f'Invalid filter specification {filter_spec!r}')

        def _filter(f):
            actual_value = f.get(m.group('key'))
            if actual_value is None:
                return m.group('none_inclusive')
            return op(actual_value, comparison_value)
        return _filter

    def _check_formats(self, formats):
        for f in formats:
            working = f.get('__working')
            if working is not None:
                if working:
                    yield f
                continue
            self.to_screen('[info] Testing format {}'.format(f['format_id']))
            path = self.get_output_path('temp')
            if not self._ensure_dir_exists(f'{path}/'):
                continue
            temp_file = tempfile.NamedTemporaryFile(suffix='.tmp', delete=False, dir=path or None)
            temp_file.close()
            try:
                success, _ = self.dl(temp_file.name, f, test=True)
            except (DownloadError, OSError, ValueError, *network_exceptions):
                success = False
            finally:
                if os.path.exists(temp_file.name):
                    try:
                        os.remove(temp_file.name)
                    except OSError:
                        self.report_warning(f'Unable to delete temporary file "{temp_file.name}"')
            f['__working'] = success
            if success:
                yield f
            else:
                self.to_screen('[info] Unable to download format {}. Skipping...'.format(f['format_id']))

    def _select_formats(self, formats, selector):
        return list(selector({
            'formats': formats,
            'has_merged_format': any('none' not in (f.get('acodec'), f.get('vcodec')) for f in formats),
            'incomplete_formats': (all(f.get('vcodec') == 'none' for f in formats)  # No formats with video
                                   or all(f.get('acodec') == 'none' for f in formats)),  # OR, No formats with audio
        }))

    def _default_format_spec(self, info_dict, download=True):
        download = download and not self.params.get('simulate')
        prefer_best = download and (
            self.params['outtmpl']['default'] == '-'
            or info_dict.get('is_live') and not self.params.get('live_from_start'))

        def can_merge():
            merger = FFmpegMergerPP(self)
            return merger.available and merger.can_merge()

        if not prefer_best and download and not can_merge():
            prefer_best = True
            formats = self._get_formats(info_dict)
            evaluate_formats = lambda spec: self._select_formats(formats, self.build_format_selector(spec))
            if evaluate_formats('b/bv+ba') != evaluate_formats('bv*+ba/b'):
                self.report_warning('ffmpeg not found. The downloaded format may not be the best available. '
                                    'Installing ffmpeg is strongly recommended: https://github.com/yt-dlp/yt-dlp#dependencies')

        compat = (self.params.get('allow_multiple_audio_streams')
                  or 'format-spec' in self.params['compat_opts'])

        return ('best/bestvideo+bestaudio' if prefer_best
                else 'bestvideo+bestaudio/best' if compat
                else 'bestvideo*+bestaudio/best')

    def build_format_selector(self, format_spec):
        def syntax_error(note, start):
            message = (
                'Invalid format specification: '
                '{}\n\t{}\n\t{}^'.format(note, format_spec, ' ' * start[1]))
            return SyntaxError(message)

        PICKFIRST = 'PICKFIRST'
        MERGE = 'MERGE'
        SINGLE = 'SINGLE'
        GROUP = 'GROUP'
        FormatSelector = collections.namedtuple('FormatSelector', ['type', 'selector', 'filters'])

        allow_multiple_streams = {'audio': self.params.get('allow_multiple_audio_streams', False),
                                  'video': self.params.get('allow_multiple_video_streams', False)}

        def _parse_filter(tokens):
            filter_parts = []
            for type_, string_, _start, _, _ in tokens:
                if type_ == tokenize.OP and string_ == ']':
                    return ''.join(filter_parts)
                else:
                    filter_parts.append(string_)

        def _remove_unused_ops(tokens):
            # Remove operators that we don't use and join them with the surrounding strings.
            # E.g. 'mp4' '-' 'baseline' '-' '16x9' is converted to 'mp4-baseline-16x9'
            ALLOWED_OPS = ('/', '+', ',', '(', ')')
            last_string, last_start, last_end, last_line = None, None, None, None
            for type_, string_, start, end, line in tokens:
                if type_ == tokenize.OP and string_ == '[':
                    if last_string:
                        yield tokenize.NAME, last_string, last_start, last_end, last_line
                        last_string = None
                    yield type_, string_, start, end, line
                    # everything inside brackets will be handled by _parse_filter
                    for type_, string_, start, end, line in tokens:
                        yield type_, string_, start, end, line
                        if type_ == tokenize.OP and string_ == ']':
                            break
                elif type_ == tokenize.OP and string_ in ALLOWED_OPS:
                    if last_string:
                        yield tokenize.NAME, last_string, last_start, last_end, last_line
                        last_string = None
                    yield type_, string_, start, end, line
                elif type_ in [tokenize.NAME, tokenize.NUMBER, tokenize.OP]:
                    if not last_string:
                        last_string = string_
                        last_start = start
                        last_end = end
                    else:
                        last_string += string_
            if last_string:
                yield tokenize.NAME, last_string, last_start, last_end, last_line

        def _parse_format_selection(tokens, inside_merge=False, inside_choice=False, inside_group=False):
            selectors = []
            current_selector = None
            for type_, string_, start, _, _ in tokens:
                # ENCODING is only defined in Python 3.x
                if type_ == getattr(tokenize, 'ENCODING', None):
                    continue
                elif type_ in [tokenize.NAME, tokenize.NUMBER]:
                    current_selector = FormatSelector(SINGLE, string_, [])
                elif type_ == tokenize.OP:
                    if string_ == ')':
                        if not inside_group:
                            # ')' will be handled by the parentheses group
                            tokens.restore_last_token()
                        break
                    elif inside_merge and string_ in ['/', ',']:
                        tokens.restore_last_token()
                        break
                    elif inside_choice and string_ == ',':
                        tokens.restore_last_token()
                        break
                    elif string_ == ',':
                        if not current_selector:
                            raise syntax_error('"," must follow a format selector', start)
                        selectors.append(current_selector)
                        current_selector = None
                    elif string_ == '/':
                        if not current_selector:
                            raise syntax_error('"/" must follow a format selector', start)
                        first_choice = current_selector
                        second_choice = _parse_format_selection(tokens, inside_choice=True)
                        current_selector = FormatSelector(PICKFIRST, (first_choice, second_choice), [])
                    elif string_ == '[':
                        if not current_selector:
                            current_selector = FormatSelector(SINGLE, 'best', [])
                        format_filter = _parse_filter(tokens)
                        current_selector.filters.append(format_filter)
                    elif string_ == '(':
                        if current_selector:
                            raise syntax_error('Unexpected "("', start)
                        group = _parse_format_selection(tokens, inside_group=True)
                        current_selector = FormatSelector(GROUP, group, [])
                    elif string_ == '+':
                        if not current_selector:
                            raise syntax_error('Unexpected "+"', start)
                        selector_1 = current_selector
                        selector_2 = _parse_format_selection(tokens, inside_merge=True)
                        if not selector_2:
                            raise syntax_error('Expected a selector', start)
                        current_selector = FormatSelector(MERGE, (selector_1, selector_2), [])
                    else:
                        raise syntax_error(f'Operator not recognized: "{string_}"', start)
                elif type_ == tokenize.ENDMARKER:
                    break
            if current_selector:
                selectors.append(current_selector)
            return selectors

        def _merge(formats_pair):
            format_1, format_2 = formats_pair

            formats_info = []
            formats_info.extend(format_1.get('requested_formats', (format_1,)))
            formats_info.extend(format_2.get('requested_formats', (format_2,)))

            if not allow_multiple_streams['video'] or not allow_multiple_streams['audio']:
                get_no_more = {'video': False, 'audio': False}
                for (i, fmt_info) in enumerate(formats_info):
                    if fmt_info.get('acodec') == fmt_info.get('vcodec') == 'none':
                        formats_info.pop(i)
                        continue
                    for aud_vid in ['audio', 'video']:
                        if not allow_multiple_streams[aud_vid] and fmt_info.get(aud_vid[0] + 'codec') != 'none':
                            if get_no_more[aud_vid]:
                                formats_info.pop(i)
                                break
                            get_no_more[aud_vid] = True

            if len(formats_info) == 1:
                return formats_info[0]

            video_fmts = [fmt_info for fmt_info in formats_info if fmt_info.get('vcodec') != 'none']
            audio_fmts = [fmt_info for fmt_info in formats_info if fmt_info.get('acodec') != 'none']

            the_only_video = video_fmts[0] if len(video_fmts) == 1 else None
            the_only_audio = audio_fmts[0] if len(audio_fmts) == 1 else None

            output_ext = get_compatible_ext(
                vcodecs=[f.get('vcodec') for f in video_fmts],
                acodecs=[f.get('acodec') for f in audio_fmts],
                vexts=[f['ext'] for f in video_fmts],
                aexts=[f['ext'] for f in audio_fmts],
                preferences=(try_call(lambda: self.params['merge_output_format'].split('/'))
                             or self.params.get('prefer_free_formats') and ('webm', 'mkv')))

            filtered = lambda *keys: filter(None, (traverse_obj(fmt, *keys) for fmt in formats_info))

            new_dict = {
                'requested_formats': formats_info,
                'format': '+'.join(filtered('format')),
                'format_id': '+'.join(filtered('format_id')),
                'ext': output_ext,
                'protocol': '+'.join(map(determine_protocol, formats_info)),
                'language': '+'.join(orderedSet(filtered('language'))) or None,
                'format_note': '+'.join(orderedSet(filtered('format_note'))) or None,
                'filesize_approx': sum(filtered('filesize', 'filesize_approx')) or None,
                'tbr': sum(filtered('tbr', 'vbr', 'abr')),
            }

            if the_only_video:
                new_dict.update({
                    'width': the_only_video.get('width'),
                    'height': the_only_video.get('height'),
                    'resolution': the_only_video.get('resolution') or self.format_resolution(the_only_video),
                    'fps': the_only_video.get('fps'),
                    'dynamic_range': the_only_video.get('dynamic_range'),
                    'vcodec': the_only_video.get('vcodec'),
                    'vbr': the_only_video.get('vbr'),
                    'stretched_ratio': the_only_video.get('stretched_ratio'),
                    'aspect_ratio': the_only_video.get('aspect_ratio'),
                })

            if the_only_audio:
                new_dict.update({
                    'acodec': the_only_audio.get('acodec'),
                    'abr': the_only_audio.get('abr'),
                    'asr': the_only_audio.get('asr'),
                    'audio_channels': the_only_audio.get('audio_channels'),
                })

            return new_dict

        def _check_formats(formats):
            if self.params.get('check_formats') == 'selected':
                yield from self._check_formats(formats)
                return
            elif (self.params.get('check_formats') is not None
                    or self.params.get('allow_unplayable_formats')):
                yield from formats
                return

            for f in formats:
                if f.get('has_drm') or f.get('__needs_testing'):
                    yield from self._check_formats([f])
                else:
                    yield f

        def _build_selector_function(selector):
            if isinstance(selector, list):  # ,
                fs = [_build_selector_function(s) for s in selector]

                def selector_function(ctx):
                    for f in fs:
                        yield from f(ctx)
                return selector_function

            elif selector.type == GROUP:  # ()
                selector_function = _build_selector_function(selector.selector)

            elif selector.type == PICKFIRST:  # /
                fs = [_build_selector_function(s) for s in selector.selector]

                def selector_function(ctx):
                    for f in fs:
                        picked_formats = list(f(ctx))
                        if picked_formats:
                            return picked_formats
                    return []

            elif selector.type == MERGE:  # +
                selector_1, selector_2 = map(_build_selector_function, selector.selector)

                def selector_function(ctx):
                    for pair in itertools.product(selector_1(ctx), selector_2(ctx)):
                        yield _merge(pair)

            elif selector.type == SINGLE:  # atom
                format_spec = selector.selector or 'best'

                # TODO: Add allvideo, allaudio etc by generalizing the code with best/worst selector
                if format_spec == 'all':
                    def selector_function(ctx):
                        yield from _check_formats(ctx['formats'][::-1])
                elif format_spec == 'mergeall':
                    def selector_function(ctx):
                        formats = list(_check_formats(
                            f for f in ctx['formats'] if f.get('vcodec') != 'none' or f.get('acodec') != 'none'))
                        if not formats:
                            return
                        merged_format = formats[-1]
                        for f in formats[-2::-1]:
                            merged_format = _merge((merged_format, f))
                        yield merged_format

                else:
                    format_fallback, seperate_fallback, format_reverse, format_idx = False, None, True, 1
                    mobj = re.match(
                        r'(?Pbest|worst|b|w)(?Pvideo|audio|v|a)?(?P\*)?(?:\.(?P[1-9]\d*))?$',
                        format_spec)
                    if mobj is not None:
                        format_idx = int_or_none(mobj.group('n'), default=1)
                        format_reverse = mobj.group('bw')[0] == 'b'
                        format_type = (mobj.group('type') or [None])[0]
                        not_format_type = {'v': 'a', 'a': 'v'}.get(format_type)
                        format_modified = mobj.group('mod') is not None

                        format_fallback = not format_type and not format_modified  # for b, w
                        _filter_f = (
                            (lambda f: f.get(f'{format_type}codec') != 'none')
                            if format_type and format_modified  # bv*, ba*, wv*, wa*
                            else (lambda f: f.get(f'{not_format_type}codec') == 'none')
                            if format_type  # bv, ba, wv, wa
                            else (lambda f: f.get('vcodec') != 'none' and f.get('acodec') != 'none')
                            if not format_modified  # b, w
                            else lambda f: True)  # b*, w*
                        filter_f = lambda f: _filter_f(f) and (
                            f.get('vcodec') != 'none' or f.get('acodec') != 'none')
                    else:
                        if format_spec in self._format_selection_exts['audio']:
                            filter_f = lambda f: f.get('ext') == format_spec and f.get('acodec') != 'none'
                        elif format_spec in self._format_selection_exts['video']:
                            filter_f = lambda f: f.get('ext') == format_spec and f.get('acodec') != 'none' and f.get('vcodec') != 'none'
                            seperate_fallback = lambda f: f.get('ext') == format_spec and f.get('vcodec') != 'none'
                        elif format_spec in self._format_selection_exts['storyboards']:
                            filter_f = lambda f: f.get('ext') == format_spec and f.get('acodec') == 'none' and f.get('vcodec') == 'none'
                        else:
                            filter_f = lambda f: f.get('format_id') == format_spec  # id

                    def selector_function(ctx):
                        formats = list(ctx['formats'])
                        matches = list(filter(filter_f, formats)) if filter_f is not None else formats
                        if not matches:
                            if format_fallback and ctx['incomplete_formats']:
                                # for extractors with incomplete formats (audio only (soundcloud)
                                # or video only (imgur)) best/worst will fallback to
                                # best/worst {video,audio}-only format
                                matches = list(filter(lambda f: f.get('vcodec') != 'none' or f.get('acodec') != 'none', formats))
                            elif seperate_fallback and not ctx['has_merged_format']:
                                # for compatibility with youtube-dl when there is no pre-merged format
                                matches = list(filter(seperate_fallback, formats))
                        matches = LazyList(_check_formats(matches[::-1 if format_reverse else 1]))
                        try:
                            yield matches[format_idx - 1]
                        except LazyList.IndexError:
                            return

            filters = [self._build_format_filter(f) for f in selector.filters]

            def final_selector(ctx):
                ctx_copy = dict(ctx)
                for _filter in filters:
                    ctx_copy['formats'] = list(filter(_filter, ctx_copy['formats']))
                return selector_function(ctx_copy)
            return final_selector

        # HACK: Python 3.12 changed the underlying parser, rendering '7_a' invalid
        #       Prefix numbers with random letters to avoid it being classified as a number
        #       See: https://github.com/yt-dlp/yt-dlp/pulls/8797
        # TODO: Implement parser not reliant on tokenize.tokenize
        prefix = ''.join(random.choices(string.ascii_letters, k=32))
        stream = io.BytesIO(re.sub(r'\d[_\d]*', rf'{prefix}\g', format_spec).encode())
        try:
            tokens = list(_remove_unused_ops(
                token._replace(string=token.string.replace(prefix, ''))
                for token in tokenize.tokenize(stream.readline)))
        except tokenize.TokenError:
            raise syntax_error('Missing closing/opening brackets or parenthesis', (0, len(format_spec)))

        class TokenIterator:
            def __init__(self, tokens):
                self.tokens = tokens
                self.counter = 0

            def __iter__(self):
                return self

            def __next__(self):
                if self.counter >= len(self.tokens):
                    raise StopIteration
                value = self.tokens[self.counter]
                self.counter += 1
                return value

            next = __next__

            def restore_last_token(self):
                self.counter -= 1

        parsed_selector = _parse_format_selection(iter(TokenIterator(tokens)))
        return _build_selector_function(parsed_selector)

    def _calc_headers(self, info_dict, load_cookies=False):
        res = HTTPHeaderDict(self.params['http_headers'], info_dict.get('http_headers'))
        clean_headers(res)

        if load_cookies:  # For --load-info-json
            self._load_cookies(res.get('Cookie'), autoscope=info_dict['url'])  # compat
            self._load_cookies(info_dict.get('cookies'), autoscope=False)
        # The `Cookie` header is removed to prevent leaks and unscoped cookies.
        # See: https://github.com/yt-dlp/yt-dlp/security/advisories/GHSA-v8mc-9377-rwjj
        res.pop('Cookie', None)
        cookies = self.cookiejar.get_cookies_for_url(info_dict['url'])
        if cookies:
            encoder = LenientSimpleCookie()
            values = []
            for cookie in cookies:
                _, value = encoder.value_encode(cookie.value)
                values.append(f'{cookie.name}={value}')
                if cookie.domain:
                    values.append(f'Domain={cookie.domain}')
                if cookie.path:
                    values.append(f'Path={cookie.path}')
                if cookie.secure:
                    values.append('Secure')
                if cookie.expires:
                    values.append(f'Expires={cookie.expires}')
                if cookie.version:
                    values.append(f'Version={cookie.version}')
            info_dict['cookies'] = '; '.join(values)

        if 'X-Forwarded-For' not in res:
            x_forwarded_for_ip = info_dict.get('__x_forwarded_for_ip')
            if x_forwarded_for_ip:
                res['X-Forwarded-For'] = x_forwarded_for_ip

        return res

    def _calc_cookies(self, url):
        self.deprecation_warning('"YoutubeDL._calc_cookies" is deprecated and may be removed in a future version')
        return self.cookiejar.get_cookie_header(url)

    def _sort_thumbnails(self, thumbnails):
        thumbnails.sort(key=lambda t: (
            t.get('preference') if t.get('preference') is not None else -1,
            t.get('width') if t.get('width') is not None else -1,
            t.get('height') if t.get('height') is not None else -1,
            t.get('id') if t.get('id') is not None else '',
            t.get('url')))

    def _sanitize_thumbnails(self, info_dict):
        thumbnails = info_dict.get('thumbnails')
        if thumbnails is None:
            thumbnail = info_dict.get('thumbnail')
            if thumbnail:
                info_dict['thumbnails'] = thumbnails = [{'url': thumbnail}]
        if not thumbnails:
            return

        def check_thumbnails(thumbnails):
            for t in thumbnails:
                self.to_screen(f'[info] Testing thumbnail {t["id"]}')
                try:
                    self.urlopen(HEADRequest(t['url']))
                except network_exceptions as err:
                    self.to_screen(f'[info] Unable to connect to thumbnail {t["id"]} URL {t["url"]!r} - {err}. Skipping...')
                    continue
                yield t

        self._sort_thumbnails(thumbnails)
        for i, t in enumerate(thumbnails):
            if t.get('id') is None:
                t['id'] = str(i)
            if t.get('width') and t.get('height'):
                t['resolution'] = '%dx%d' % (t['width'], t['height'])
            t['url'] = sanitize_url(t['url'])

        if self.params.get('check_formats') is True:
            info_dict['thumbnails'] = LazyList(check_thumbnails(thumbnails[::-1]), reverse=True)
        else:
            info_dict['thumbnails'] = thumbnails

    def _fill_common_fields(self, info_dict, final=True):
        # TODO: move sanitization here
        if final:
            title = info_dict['fulltitle'] = info_dict.get('title')
            if not title:
                if title == '':
                    self.write_debug('Extractor gave empty title. Creating a generic title')
                else:
                    self.report_warning('Extractor failed to obtain "title". Creating a generic title instead')
                info_dict['title'] = f'{info_dict["extractor"].replace(":", "-")} video #{info_dict["id"]}'

        if info_dict.get('duration') is not None:
            info_dict['duration_string'] = formatSeconds(info_dict['duration'])

        for ts_key, date_key in (
                ('timestamp', 'upload_date'),
                ('release_timestamp', 'release_date'),
                ('modified_timestamp', 'modified_date'),
        ):
            if info_dict.get(date_key) is None and info_dict.get(ts_key) is not None:
                # Working around out-of-range timestamp values (e.g. negative ones on Windows,
                # see http://bugs.python.org/issue1646728)
                with contextlib.suppress(ValueError, OverflowError, OSError):
                    upload_date = dt.datetime.fromtimestamp(info_dict[ts_key], dt.timezone.utc)
                    info_dict[date_key] = upload_date.strftime('%Y%m%d')

        if not info_dict.get('release_year'):
            info_dict['release_year'] = traverse_obj(info_dict, ('release_date', {lambda x: int(x[:4])}))

        live_keys = ('is_live', 'was_live')
        live_status = info_dict.get('live_status')
        if live_status is None:
            for key in live_keys:
                if info_dict.get(key) is False:
                    continue
                if info_dict.get(key):
                    live_status = key
                break
            if all(info_dict.get(key) is False for key in live_keys):
                live_status = 'not_live'
        if live_status:
            info_dict['live_status'] = live_status
            for key in live_keys:
                if info_dict.get(key) is None:
                    info_dict[key] = (live_status == key)
        if live_status == 'post_live':
            info_dict['was_live'] = True

        # Auto generate title fields corresponding to the *_number fields when missing
        # in order to always have clean titles. This is very common for TV series.
        for field in ('chapter', 'season', 'episode'):
            if final and info_dict.get(f'{field}_number') is not None and not info_dict.get(field):
                info_dict[field] = '%s %d' % (field.capitalize(), info_dict[f'{field}_number'])

        for old_key, new_key in self._deprecated_multivalue_fields.items():
            if new_key in info_dict and old_key in info_dict:
                if '_version' not in info_dict:  # HACK: Do not warn when using --load-info-json
                    self.deprecation_warning(f'Do not return {old_key!r} when {new_key!r} is present')
            elif old_value := info_dict.get(old_key):
                info_dict[new_key] = old_value.split(', ')
            elif new_value := info_dict.get(new_key):
                info_dict[old_key] = ', '.join(v.replace(',', '\N{FULLWIDTH COMMA}') for v in new_value)

    def _raise_pending_errors(self, info):
        err = info.pop('__pending_error', None)
        if err:
            self.report_error(err, tb=False)

    def sort_formats(self, info_dict):
        formats = self._get_formats(info_dict)
        formats.sort(key=FormatSorter(
            self, info_dict.get('_format_sort_fields') or []).calculate_preference)

    def process_video_result(self, info_dict, download=True):
        assert info_dict.get('_type', 'video') == 'video'
        self._num_videos += 1

        if 'id' not in info_dict:
            raise ExtractorError('Missing "id" field in extractor result', ie=info_dict['extractor'])
        elif not info_dict.get('id'):
            raise ExtractorError('Extractor failed to obtain "id"', ie=info_dict['extractor'])

        def report_force_conversion(field, field_not, conversion):
            self.report_warning(
                f'"{field}" field is not {field_not} - forcing {conversion} conversion, '
                'there is an error in extractor')

        def sanitize_string_field(info, string_field):
            field = info.get(string_field)
            if field is None or isinstance(field, str):
                return
            report_force_conversion(string_field, 'a string', 'string')
            info[string_field] = str(field)

        def sanitize_numeric_fields(info):
            for numeric_field in self._NUMERIC_FIELDS:
                field = info.get(numeric_field)
                if field is None or isinstance(field, (int, float)):
                    continue
                report_force_conversion(numeric_field, 'numeric', 'int')
                info[numeric_field] = int_or_none(field)

        sanitize_string_field(info_dict, 'id')
        sanitize_numeric_fields(info_dict)
        if info_dict.get('section_end') and info_dict.get('section_start') is not None:
            info_dict['duration'] = round(info_dict['section_end'] - info_dict['section_start'], 3)
        if (info_dict.get('duration') or 0) '

        if 'playlist' not in info_dict:
            # It isn't part of a playlist
            info_dict['playlist'] = None
            info_dict['playlist_index'] = None

        self._sanitize_thumbnails(info_dict)

        thumbnail = info_dict.get('thumbnail')
        thumbnails = info_dict.get('thumbnails')
        if thumbnail:
            info_dict['thumbnail'] = sanitize_url(thumbnail)
        elif thumbnails:
            info_dict['thumbnail'] = thumbnails[-1]['url']

        if info_dict.get('display_id') is None and 'id' in info_dict:
            info_dict['display_id'] = info_dict['id']

        self._fill_common_fields(info_dict)

        for cc_kind in ('subtitles', 'automatic_captions'):
            cc = info_dict.get(cc_kind)
            if cc:
                for _, subtitle in cc.items():
                    for subtitle_format in subtitle:
                        if subtitle_format.get('url'):
                            subtitle_format['url'] = sanitize_url(subtitle_format['url'])
                        if subtitle_format.get('ext') is None:
                            subtitle_format['ext'] = determine_ext(subtitle_format['url']).lower()

        automatic_captions = info_dict.get('automatic_captions')
        subtitles = info_dict.get('subtitles')

        info_dict['requested_subtitles'] = self.process_subtitles(
            info_dict['id'], subtitles, automatic_captions)

        formats = self._get_formats(info_dict)

        # Backward compatibility with InfoExtractor._sort_formats
        field_preference = (formats or [{}])[0].pop('__sort_fields', None)
        if field_preference:
            info_dict['_format_sort_fields'] = field_preference

        info_dict['_has_drm'] = any(  # or None ensures --clean-infojson removes it
            f.get('has_drm') and f['has_drm'] != 'maybe' for f in formats) or None
        if not self.params.get('allow_unplayable_formats'):
            formats = [f for f in formats if not f.get('has_drm') or f['has_drm'] == 'maybe']

        if formats and all(f.get('acodec') == f.get('vcodec') == 'none' for f in formats):
            self.report_warning(
                f'{"This video is DRM protected and " if info_dict["_has_drm"] else ""}'
                'only images are available for download. Use --list-formats to see them'.capitalize())

        get_from_start = not info_dict.get('is_live') or bool(self.params.get('live_from_start'))
        if not get_from_start:
            info_dict['title'] += ' ' + dt.datetime.now().strftime('%Y-%m-%d %H:%M')
        if info_dict.get('is_live') and formats:
            formats = [f for f in formats if bool(f.get('is_from_start')) == get_from_start]
            if get_from_start and not formats:
                self.raise_no_formats(info_dict, msg=(
                    '--live-from-start is passed, but there are no formats that can be downloaded from the start. '
                    'If you want to download from the current time, use --no-live-from-start'))

        def is_wellformed(f):
            url = f.get('url')
            if not url:
                self.report_warning(
                    '"url" field is missing or empty - skipping format, '
                    'there is an error in extractor')
                return False
            if isinstance(url, bytes):
                sanitize_string_field(f, 'url')
            return True

        # Filter out malformed formats for better extraction robustness
        formats = list(filter(is_wellformed, formats or []))

        if not formats:
            self.raise_no_formats(info_dict)

        for fmt in formats:
            sanitize_string_field(fmt, 'format_id')
            sanitize_numeric_fields(fmt)
            fmt['url'] = sanitize_url(fmt['url'])
            if fmt.get('ext') is None:
                fmt['ext'] = determine_ext(fmt['url']).lower()
            if fmt['ext'] in ('aac', 'opus', 'mp3', 'flac', 'vorbis'):
                if fmt.get('acodec') is None:
                    fmt['acodec'] = fmt['ext']
            if fmt.get('protocol') is None:
                fmt['protocol'] = determine_protocol(fmt)
            if fmt.get('resolution') is None:
                fmt['resolution'] = self.format_resolution(fmt, default=None)
            if fmt.get('dynamic_range') is None and fmt.get('vcodec') != 'none':
                fmt['dynamic_range'] = 'SDR'
            if fmt.get('aspect_ratio') is None:
                fmt['aspect_ratio'] = try_call(lambda: round(fmt['width'] / fmt['height'], 2))
            # For fragmented formats, "tbr" is often max bitrate and not average
            if (('manifest-filesize-approx' in self.params['compat_opts'] or not fmt.get('manifest_url'))
                    and not fmt.get('filesize') and not fmt.get('filesize_approx')):
                fmt['filesize_approx'] = filesize_from_tbr(fmt.get('tbr'), info_dict.get('duration'))
            fmt['http_headers'] = self._calc_headers(collections.ChainMap(fmt, info_dict), load_cookies=True)

        # Safeguard against old/insecure infojson when using --load-info-json
        if info_dict.get('http_headers'):
            info_dict['http_headers'] = HTTPHeaderDict(info_dict['http_headers'])
            info_dict['http_headers'].pop('Cookie', None)

        # This is copied to http_headers by the above _calc_headers and can now be removed
        if '__x_forwarded_for_ip' in info_dict:
            del info_dict['__x_forwarded_for_ip']

        self.sort_formats({
            'formats': formats,
            '_format_sort_fields': info_dict.get('_format_sort_fields'),
        })

        # Sanitize and group by format_id
        formats_dict = {}
        for i, fmt in enumerate(formats):
            if not fmt.get('format_id'):
                fmt['format_id'] = str(i)
            else:
                # Sanitize format_id from characters used in format selector expression
                fmt['format_id'] = re.sub(r'[\s,/+\[\]()]', '_', fmt['format_id'])
            formats_dict.setdefault(fmt['format_id'], []).append(fmt)

        # Make sure all formats have unique format_id
        common_exts = set(itertools.chain(*self._format_selection_exts.values()))
        for format_id, ambiguous_formats in formats_dict.items():
            ambigious_id = len(ambiguous_formats) > 1
            for i, fmt in enumerate(ambiguous_formats):
                if ambigious_id:
                    fmt['format_id'] = f'{format_id}-{i}'
                # Ensure there is no conflict between id and ext in format selection
                # See https://github.com/yt-dlp/yt-dlp/issues/1282
                if fmt['format_id'] != fmt['ext'] and fmt['format_id'] in common_exts:
                    fmt['format_id'] = 'f{}'.format(fmt['format_id'])

                if fmt.get('format') is None:
                    fmt['format'] = '{id} - {res}{note}'.format(
                        id=fmt['format_id'],
                        res=self.format_resolution(fmt),
                        note=format_field(fmt, 'format_note', ' (%s)'),
                    )

        if self.params.get('check_formats') is True:
            formats = LazyList(self._check_formats(formats[::-1]), reverse=True)

        if not formats or formats[0] is not info_dict:
            # only set the 'formats' fields if the original info_dict list them
            # otherwise we end up with a circular reference, the first (and unique)
            # element in the 'formats' field in info_dict is info_dict itself,
            # which can't be exported to json
            info_dict['formats'] = formats

        info_dict, _ = self.pre_process(info_dict)

        if self._match_entry(info_dict, incomplete=self._format_fields) is not None:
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

            formats_to_download = self._select_formats(formats, format_selector)
            if interactive_format_selection and not formats_to_download:
                self.report_error('Requested format is not available', tb=False, is_error=False)
                continue
            break

        if not formats_to_download:
            if not self.params.get('ignore_no_formats_error'):
                raise ExtractorError(
                    'Requested format is not available. Use --list-formats for a list of available formats',
                    expected=True, video_id=info_dict['id'], ie=info_dict['extractor'])
            self.report_warning('Requested format is not available')
            # Process what we can, even without any available formats.
            formats_to_download = [{}]

        requested_ranges = tuple(self.params.get('download_ranges', lambda *_: [{}])(info_dict, self))
        best_format, downloaded_formats = formats_to_download[-1], []
        if download:
            if best_format and requested_ranges:
                def to_screen(*msg):
                    self.to_screen(f'[info] {info_dict["id"]}: {" ".join(", ".join(variadic(m)) for m in msg)}')

                to_screen(f'Downloading {len(formats_to_download)} format(s):',
                          (f['format_id'] for f in formats_to_download))
                if requested_ranges != ({}, ):
                    to_screen(f'Downloading {len(requested_ranges)} time ranges:',
                              (f'{c["start_time"]:.1f}-{c["end_time"]:.1f}' for c in requested_ranges))
            max_downloads_reached = False

            for fmt, chapter in itertools.product(formats_to_download, requested_ranges):
                new_info = self._copy_infodict(info_dict)
                new_info.update(fmt)
                offset, duration = info_dict.get('section_start') or 0, info_dict.get('duration') or float('inf')
                end_time = offset + min(chapter.get('end_time', duration), duration)
                # duration may not be accurate. So allow deviations  download webm
        ydl = YDL()
        ydl.params['prefer_free_formats'] = True
        formats = [
            {'ext': 'webm', 'height': 460, 'url': TEST_URL},
            {'ext': 'mp4', 'height': 460, 'url': TEST_URL},
        ]
        info_dict = _make_result(formats)
        ydl.sort_formats(info_dict)
        ydl.process_ie_result(info_dict)
        downloaded = ydl.downloaded_info_dicts[0]
        self.assertEqual(downloaded['ext'], 'webm')

        # Different resolution => download best quality (mp4)
        ydl = YDL()
        ydl.params['prefer_free_formats'] = True
        formats = [
            {'ext': 'webm', 'height': 720, 'url': TEST_URL},
            {'ext': 'mp4', 'height': 1080, 'url': TEST_URL},
        ]
        info_dict['formats'] = formats
        ydl.sort_formats(info_dict)
        ydl.process_ie_result(info_dict)
        downloaded = ydl.downloaded_info_dicts[0]
        self.assertEqual(downloaded['ext'], 'mp4')

        # No prefer_free_formats => prefer mp4 and webm
        ydl = YDL()
        ydl.params['prefer_free_formats'] = False
        formats = [
            {'ext': 'webm', 'height': 720, 'url': TEST_URL},
            {'ext': 'mp4', 'height': 720, 'url': TEST_URL},
            {'ext': 'flv', 'height': 720, 'url': TEST_URL},
        ]
        info_dict['formats'] = formats
        ydl.sort_formats(info_dict)
        ydl.process_ie_result(info_dict)
        downloaded = ydl.downloaded_info_dicts[0]
        self.assertEqual(downloaded['ext'], 'mp4')

        ydl = YDL()
        ydl.params['prefer_free_formats'] = False
        formats = [
            {'ext': 'flv', 'height': 720, 'url': TEST_URL},
            {'ext': 'webm', 'height': 720, 'url': TEST_URL},
        ]
        info_dict['formats'] = formats
        ydl.sort_formats(info_dict)
        ydl.process_ie_result(info_dict)
        downloaded = ydl.downloaded_info_dicts[0]
        self.assertEqual(downloaded['ext'], 'webm')

    def test_format_selection(self):
        formats = [
            {'format_id': '35', 'ext': 'mp4', 'preference': 0, 'url': TEST_URL},
            {'format_id': 'example-with-dashes', 'ext': 'webm', 'preference': 1, 'url': TEST_URL},
            {'format_id': '45', 'ext': 'webm', 'preference': 2, 'url': TEST_URL},
            {'format_id': '47', 'ext': 'webm', 'preference': 3, 'url': TEST_URL},
            {'format_id': '2', 'ext': 'flv', 'preference': 4, 'url': TEST_URL},
        ]
        info_dict = _make_result(formats)

        def test(inp, *expected, multi=False):
            ydl = YDL({
                'format': inp,
                'allow_multiple_video_streams': multi,
                'allow_multiple_audio_streams': multi,
            })
            ydl.process_ie_result(info_dict.copy())
            downloaded = [x['format_id'] for x in ydl.downloaded_info_dicts]
            self.assertEqual(downloaded, list(expected))

        test('20/47', '47')
        test('20/71/worst', '35')
        test(None, '2')
        test('webm/mp4', '47')
        test('3gp/40/mp4', '35')
        test('example-with-dashes', 'example-with-dashes')
        test('all', '2', '47', '45', 'example-with-dashes', '35')
        test('mergeall', '2+47+45+example-with-dashes+35', multi=True)
        # See: https://github.com/yt-dlp/yt-dlp/pulls/8797
        test('7_a/worst', '35')

    def test_format_selection_audio(self):
        formats = [
            {'format_id': 'audio-low', 'ext': 'webm', 'preference': 1, 'vcodec': 'none', 'url': TEST_URL},
            {'format_id': 'audio-mid', 'ext': 'webm', 'preference': 2, 'vcodec': 'none', 'url': TEST_URL},
            {'format_id': 'audio-high', 'ext': 'flv', 'preference': 3, 'vcodec': 'none', 'url': TEST_URL},
            {'format_id': 'vid', 'ext': 'mp4', 'preference': 4, 'url': TEST_URL},
        ]
        info_dict = _make_result(formats)

        ydl = YDL({'format': 'bestaudio'})
        ydl.process_ie_result(info_dict.copy())
        downloaded = ydl.downloaded_info_dicts[0]
        self.assertEqual(downloaded['format_id'], 'audio-high')

        ydl = YDL({'format': 'worstaudio'})
        ydl.process_ie_result(info_dict.copy())
        downloaded = ydl.downloaded_info_dicts[0]
        self.assertEqual(downloaded['format_id'], 'audio-low')

        formats = [
            {'format_id': 'vid-low', 'ext': 'mp4', 'preference': 1, 'url': TEST_URL},
            {'format_id': 'vid-high', 'ext': 'mp4', 'preference': 2, 'url': TEST_URL},
        ]
        info_dict = _make_result(formats)

        ydl = YDL({'format': 'bestaudio/worstaudio/best'})
        ydl.process_ie_result(info_dict.copy())
        downloaded = ydl.downloaded_info_dicts[0]
        self.assertEqual(downloaded['format_id'], 'vid-high')

    def test_format_selection_audio_exts(self):
        formats = [
            {'format_id': 'mp3-64', 'ext': 'mp3', 'abr': 64, 'url': 'http://_', 'vcodec': 'none'},
            {'format_id': 'ogg-64', 'ext': 'ogg', 'abr': 64, 'url': 'http://_', 'vcodec': 'none'},
            {'format_id': 'aac-64', 'ext': 'aac', 'abr': 64, 'url': 'http://_', 'vcodec': 'none'},
            {'format_id': 'mp3-32', 'ext': 'mp3', 'abr': 32, 'url': 'http://_', 'vcodec': 'none'},
            {'format_id': 'aac-32', 'ext': 'aac', 'abr': 32, 'url': 'http://_', 'vcodec': 'none'},
        ]

        info_dict = _make_result(formats)
        ydl = YDL({'format': 'best', 'format_sort': ['abr', 'ext']})
        ydl.sort_formats(info_dict)
        ydl.process_ie_result(copy.deepcopy(info_dict))
        downloaded = ydl.downloaded_info_dicts[0]
        self.assertEqual(downloaded['format_id'], 'aac-64')

        ydl = YDL({'format': 'mp3'})
        ydl.sort_formats(info_dict)
        ydl.process_ie_result(copy.deepcopy(info_dict))
        downloaded = ydl.downloaded_info_dicts[0]
        self.assertEqual(downloaded['format_id'], 'mp3-64')

        ydl = YDL({'prefer_free_formats': True, 'format_sort': ['abr', 'ext']})
        ydl.sort_formats(info_dict)
        ydl.process_ie_result(copy.deepcopy(info_dict))
        downloaded = ydl.downloaded_info_dicts[0]
        self.assertEqual(downloaded['format_id'], 'ogg-64')

    def test_format_selection_video(self):
        formats = [
            {'format_id': 'dash-video-low', 'ext': 'mp4', 'preference': 1, 'acodec': 'none', 'url': TEST_URL},
            {'format_id': 'dash-video-high', 'ext': 'mp4', 'preference': 2, 'acodec': 'none', 'url': TEST_URL},
            {'format_id': 'vid', 'ext': 'mp4', 'preference': 3, 'url': TEST_URL},
        ]
        info_dict = _make_result(formats)

        ydl = YDL({'format': 'bestvideo'})
        ydl.process_ie_result(info_dict.copy())
        downloaded = ydl.downloaded_info_dicts[0]
        self.assertEqual(downloaded['format_id'], 'dash-video-high')

        ydl = YDL({'format': 'worstvideo'})
        ydl.process_ie_result(info_dict.copy())
        downloaded = ydl.downloaded_info_dicts[0]
        self.assertEqual(downloaded['format_id'], 'dash-video-low')

        ydl = YDL({'format': 'bestvideo[format_id^=dash][format_id$=low]'})
        ydl.process_ie_result(info_dict.copy())
        downloaded = ydl.downloaded_info_dicts[0]
        self.assertEqual(downloaded['format_id'], 'dash-video-low')

        formats = [
            {'format_id': 'vid-vcodec-dot', 'ext': 'mp4', 'preference': 1, 'vcodec': 'avc1.123456', 'acodec': 'none', 'url': TEST_URL},
        ]
        info_dict = _make_result(formats)

        ydl = YDL({'format': 'bestvideo[vcodec=avc1.123456]'})
        ydl.process_ie_result(info_dict.copy())
        downloaded = ydl.downloaded_info_dicts[0]
        self.assertEqual(downloaded['format_id'], 'vid-vcodec-dot')

    def test_format_selection_string_ops(self):
        formats = [
            {'format_id': 'abc-cba', 'ext': 'mp4', 'url': TEST_URL},
            {'format_id': 'zxc-cxz', 'ext': 'webm', 'url': TEST_URL},
        ]
        info_dict = _make_result(formats)

        # equals (=)
        ydl = YDL({'format': '[format_id=abc-cba]'})
        ydl.process_ie_result(info_dict.copy())
        downloaded = ydl.downloaded_info_dicts[0]
        self.assertEqual(downloaded['format_id'], 'abc-cba')

        # does not equal (!=)
        ydl = YDL({'format': '[format_id!=abc-cba]'})
        ydl.process_ie_result(info_dict.copy())
        downloaded = ydl.downloaded_info_dicts[0]
        self.assertEqual(downloaded['format_id'], 'zxc-cxz')

        ydl = YDL({'format': '[format_id!=abc-cba][format_id!=zxc-cxz]'})
        self.assertRaises(ExtractorError, ydl.process_ie_result, info_dict.copy())

        # starts with (^=)
        ydl = YDL({'format': '[format_id^=abc]'})
        ydl.process_ie_result(info_dict.copy())
        downloaded = ydl.downloaded_info_dicts[0]
        self.assertEqual(downloaded['format_id'], 'abc-cba')

        # does not start with (!^=)
        ydl = YDL({'format': '[format_id!^=abc]'})
        ydl.process_ie_result(info_dict.copy())
        downloaded = ydl.downloaded_info_dicts[0]
        self.assertEqual(downloaded['format_id'], 'zxc-cxz')

        ydl = YDL({'format': '[format_id!^=abc][format_id!^=zxc]'})
        self.assertRaises(ExtractorError, ydl.process_ie_result, info_dict.copy())

        # ends with ($=)
        ydl = YDL({'format': '[format_id$=cba]'})
        ydl.process_ie_result(info_dict.copy())
        downloaded = ydl.downloaded_info_dicts[0]
        self.assertEqual(downloaded['format_id'], 'abc-cba')

        # does not end with (!$=)
        ydl = YDL({'format': '[format_id!$=cba]'})
        ydl.process_ie_result(info_dict.copy())
        downloaded = ydl.downloaded_info_dicts[0]
        self.assertEqual(downloaded['format_id'], 'zxc-cxz')

        ydl = YDL({'format': '[format_id!$=cba][format_id!$=cxz]'})
        self.assertRaises(ExtractorError, ydl.process_ie_result, info_dict.copy())

        # contains (*=)
        ydl = YDL({'format': '[format_id*=bc-cb]'})
        ydl.process_ie_result(info_dict.copy())
        downloaded = ydl.downloaded_info_dicts[0]
        self.assertEqual(downloaded['format_id'], 'abc-cba')

        # does not contain (!*=)
        ydl = YDL({'format': '[format_id!*=bc-cb]'})
        ydl.process_ie_result(info_dict.copy())
        downloaded = ydl.downloaded_info_dicts[0]
        self.assertEqual(downloaded['format_id'], 'zxc-cxz')

        ydl = YDL({'format': '[format_id!*=abc][format_id!*=zxc]'})
        self.assertRaises(ExtractorError, ydl.process_ie_result, info_dict.copy())

        ydl = YDL({'format': '[format_id!*=-]'})
        self.assertRaises(ExtractorError, ydl.process_ie_result, info_dict.copy())

    def test_youtube_format_selection(self):
        # FIXME: Rewrite in accordance with the new format sorting options
        return

        order = [
            '38', '37', '46', '22', '45', '35', '44', '18', '34', '43', '6', '5', '17', '36', '13',
            # Apple HTTP Live Streaming
            '96', '95', '94', '93', '92', '132', '151',
            # 3D
            '85', '84', '102', '83', '101', '82', '100',
            # Dash video
            '137', '248', '136', '247', '135', '246',
            '245', '244', '134', '243', '133', '242', '160',
            # Dash audio
            '141', '172', '140', '171', '139',
        ]

        def format_info(f_id):
            info = YoutubeIE._formats[f_id].copy()

            # XXX: In real cases InfoExtractor._parse_mpd_formats() fills up 'acodec'
            # and 'vcodec', while in tests such information is incomplete since
            # commit a6c2c24479e5f4827ceb06f64d855329c0a6f593
            # test_YoutubeDL.test_youtube_format_selection is broken without
            # this fix
            if 'acodec' in info and 'vcodec' not in info:
                info['vcodec'] = 'none'
            elif 'vcodec' in info and 'acodec' not in info:
                info['acodec'] = 'none'

            info['format_id'] = f_id
            info['url'] = 'url:' + f_id
            return info
        formats_order = [format_info(f_id) for f_id in order]

        info_dict = _make_result(list(formats_order), extractor='youtube')
        ydl = YDL({'format': 'bestvideo+bestaudio'})
        ydl.sort_formats(info_dict)
        ydl.process_ie_result(info_dict)
        downloaded = ydl.downloaded_info_dicts[0]
        self.assertEqual(downloaded['format_id'], '248+172')
        self.assertEqual(downloaded['ext'], 'mp4')

        info_dict = _make_result(list(formats_order), extractor='youtube')
        ydl = YDL({'format': 'bestvideo[height>=999999]+bestaudio/best'})
        ydl.sort_formats(info_dict)
        ydl.process_ie_result(info_dict)
        downloaded = ydl.downloaded_info_dicts[0]
        self.assertEqual(downloaded['format_id'], '38')

        info_dict = _make_result(list(formats_order), extractor='youtube')
        ydl = YDL({'format': 'bestvideo/best,bestaudio'})
        ydl.sort_formats(info_dict)
        ydl.process_ie_result(info_dict)
        downloaded_ids = [info['format_id'] for info in ydl.downloaded_info_dicts]
        self.assertEqual(downloaded_ids, ['137', '141'])

        info_dict = _make_result(list(formats_order), extractor='youtube')
        ydl = YDL({'format': '(bestvideo[ext=mp4],bestvideo[ext=webm])+bestaudio'})
        ydl.sort_formats(info_dict)
        ydl.process_ie_result(info_dict)
        downloaded_ids = [info['format_id'] for info in ydl.downloaded_info_dicts]
        self.assertEqual(downloaded_ids, ['137+141', '248+141'])

        info_dict = _make_result(list(formats_order), extractor='youtube')
        ydl = YDL({'format': '(bestvideo[ext=mp4],bestvideo[ext=webm])[height360]'})
        self.assertRaises(ExtractorError, ydl.process_ie_result, info_dict.copy())

    def test_format_selection_issue_10083(self):
        # See https://github.com/ytdl-org/youtube-dl/issues/10083
        formats = [
            {'format_id': 'regular', 'height': 360, 'url': TEST_URL},
            {'format_id': 'video', 'height': 720, 'acodec': 'none', 'url': TEST_URL},
            {'format_id': 'audio', 'vcodec': 'none', 'url': TEST_URL},
        ]
        info_dict = _make_result(formats)

        ydl = YDL({'format': 'best[height>360]/bestvideo[height>360]+bestaudio'})
        ydl.process_ie_result(info_dict.copy())
        self.assertEqual(ydl.downloaded_info_dicts[0]['format_id'], 'video+audio')

    def test_invalid_format_specs(self):
        def assert_syntax_error(format_spec):
            self.assertRaises(SyntaxError, YDL, {'format': format_spec})

        assert_syntax_error('bestvideo,,best')
        assert_syntax_error('+bestaudio')
        assert_syntax_error('bestvideo+')
        assert_syntax_error('/')
        assert_syntax_error('[720450]'})
        ydl.process_ie_result(info_dict)
        downloaded = ydl.downloaded_info_dicts[0]
        self.assertEqual(downloaded['format_id'], 'B')

        ydl = YDL({'format': 'best [filesize = 1000] [width!=450]'})
        ydl.process_ie_result(info_dict)
        downloaded = ydl.downloaded_info_dicts[0]
        self.assertEqual(downloaded['format_id'], 'C')

        ydl = YDL({'format': '[filesize>?1]'})
        ydl.process_ie_result(info_dict)
        downloaded = ydl.downloaded_info_dicts[0]
        self.assertEqual(downloaded['format_id'], 'G')

        ydl = YDL({'format': '[filesize=400][width%H-%M-%S)s', '11-43-20')
        test('%(title|%)s %(title|%%)s', '% %%')
        test('%(id+1-height+3)05d', '00158')
        test('%(width+100)05d', 'NA')
        test('%(filesize*8)d', '8192')
        test('%(formats.0) 15s', ('% 15s' % FORMATS[0], None))
        test('%(formats.0)r', (repr(FORMATS[0]), None))
        test('%(height.0)03d', '001')
        test('%(-height.0)04d', '-001')
        test('%(formats.-1.id)s', FORMATS[-1]['id'])
        test('%(formats.0.id.-1)d', FORMATS[0]['id'][-1])
        test('%(formats.3)s', 'NA')
        test('%(formats.:2:-1)r', repr(FORMATS[:2:-1]))
        test('%(formats.0.id.-1+id)f', '1235.000000')
        test('%(formats.0.id.-1+formats.1.id.-1)d', '3')
        out = json.dumps([{'id': f['id'], 'height.:2': str(f['height'])[:2]}
                          if 'height' in f else {'id': f['id']}
                          for f in FORMATS])
        test('%(formats.:.{id,height.:2})j', (out, None))
        test('%(formats.:.{id,height}.id)l', ', '.join(f['id'] for f in FORMATS))
        test('%(.{id,title})j', ('{"id": "1234"}', '{＂id＂： ＂1234＂}'))

        # Alternates
        test('%(title,id)s', '1234')
        test('%(width-100,height+20|def)d', '1100')
        test('%(width-100,height+width|def)s', 'def')
        test('%(timestamp-x>%H\\,%M\\,%S,timestamp>%H\\,%M\\,%S)s', '12,00,00')

        # Replacement
        test('%(id&foo)s.bar', 'foo.bar')
        test('%(title&foo)s.bar', 'NA.bar')
        test('%(title&foo|baz)s.bar', 'baz.bar')
        test('%(x,id&foo|baz)s.bar', 'foo.bar')
        test('%(x,title&foo|baz)s.bar', 'baz.bar')
        test('%(id&a\nb|)s', ('a\nb', 'a b'))
        test('%(id&hi {:>10} {}|)s', 'hi       1234 1234')
        test(R'%(id&{0} {}|)s', 'NA')
        test(R'%(id&{0.1}|)s', 'NA')
        test('%(height&{:,d})S', '1,080')

        # Laziness
        def gen():
            yield from range(5)
            raise self.assertTrue(False, 'LazyList should not be evaluated till here')
        test('%(key.4)s', '4', info={'key': LazyList(gen())})

        # Empty filename
        test('%(foo|)s-%(bar|)s.%(ext)s', '-.mp4')
        # test('%(foo|)s.%(ext)s', ('.mp4', '_.mp4'))  # FIXME: ?
        # test('%(foo|)s', ('', '_'))  # FIXME: ?

        # Environment variable expansion for prepare_filename
        os.environ['__yt_dlp_var'] = 'expanded'
        envvar = '%__yt_dlp_var%' if compat_os_name == 'nt' else '$__yt_dlp_var'
        test(envvar, (envvar, 'expanded'))
        if compat_os_name == 'nt':
            test('%s%', ('%s%', '%s%'))
            os.environ['s'] = 'expanded'
            test('%s%', ('%s%', 'expanded'))  # %s% should be expanded before escaping %s
            os.environ['(test)s'] = 'expanded'
            test('%(test)s%', ('NA%', 'expanded'))  # Environment should take priority over template

        # Path expansion and escaping
        test('Hello %(title1)s', 'Hello $PATH')
        test('Hello %(title2)s', 'Hello %PATH%')
        test('%(title3)s', ('foo/bar\\test', 'foo⧸bar⧹test'))
        test('folder/%(title3)s', ('folder/foo/bar\\test', f'folder{os.path.sep}foo⧸bar⧹test'))

    def test_format_note(self):
        ydl = YoutubeDL()
        self.assertEqual(ydl._format_note({}), '')
        assertRegexpMatches(self, ydl._format_note({
            'vbr': 10,
        }), r'^\s*10k$')
        assertRegexpMatches(self, ydl._format_note({
            'fps': 30,
        }), r'^30fps$')

    def test_postprocessors(self):
        filename = 'post-processor-testfile.mp4'
        audiofile = filename + '.mp3'

        class SimplePP(PostProcessor):
            def run(self, info):
                with open(audiofile, 'w') as f:
                    f.write('EXAMPLE')
                return [info['filepath']], info

        def run_pp(params, pp):
            with open(filename, 'w') as f:
                f.write('EXAMPLE')
            ydl = YoutubeDL(params)
            ydl.add_post_processor(pp())
            ydl.post_process(filename, {'filepath': filename})

        run_pp({'keepvideo': True}, SimplePP)
        self.assertTrue(os.path.exists(filename), f'{filename} doesn\'t exist')
        self.assertTrue(os.path.exists(audiofile), f'{audiofile} doesn\'t exist')
        os.unlink(filename)
        os.unlink(audiofile)

        run_pp({'keepvideo': False}, SimplePP)
        self.assertFalse(os.path.exists(filename), f'{filename} exists')
        self.assertTrue(os.path.exists(audiofile), f'{audiofile} doesn\'t exist')
        os.unlink(audiofile)

        class ModifierPP(PostProcessor):
            def run(self, info):
                with open(info['filepath'], 'w') as f:
                    f.write('MODIFIED')
                return [], info

        run_pp({'keepvideo': False}, ModifierPP)
        self.assertTrue(os.path.exists(filename), f'{filename} doesn\'t exist')
        os.unlink(filename)

    def test_match_filter(self):
        first = {
            'id': '1',
            'url': TEST_URL,
            'title': 'one',
            'extractor': 'TEST',
            'duration': 30,
            'filesize': 10 * 1024,
            'playlist_id': '42',
            'uploader': '變態妍字幕版 太妍 тест',
            'creator': "тест ' 123 ' тест--",
            'webpage_url': 'http://example.com/watch?v=shenanigans',
        }
        second = {
            'id': '2',
            'url': TEST_URL,
            'title': 'two',
            'extractor': 'TEST',
            'duration': 10,
            'description': 'foo',
            'filesize': 5 * 1024,
            'playlist_id': '43',
            'uploader': 'тест 123',
            'webpage_url': 'http://example.com/watch?v=SHENANIGANS',
        }
        videos = [first, second]

        def get_videos(filter_=None):
            ydl = YDL({'match_filter': filter_, 'simulate': True})
            for v in videos:
                ydl.process_ie_result(v.copy(), download=True)
            return [v['id'] for v in ydl.downloaded_info_dicts]

        res = get_videos()
        self.assertEqual(res, ['1', '2'])

        def f(v, incomplete):
            if v['id'] == '1':
                return None
            else:
                return 'Video id is not 1'
        res = get_videos(f)
        self.assertEqual(res, ['1'])

        f = match_filter_func('duration  5KiB')
        res = get_videos(f)
        self.assertEqual(res, ['1'])

        f = match_filter_func('playlist_id = 42')
        res = get_videos(f)
        self.assertEqual(res, ['1'])

        f = match_filter_func('uploader = "變態妍字幕版 太妍 тест"')
        res = get_videos(f)
        self.assertEqual(res, ['1'])

        f = match_filter_func('uploader != "變態妍字幕版 太妍 тест"')
        res = get_videos(f)
        self.assertEqual(res, ['2'])

        f = match_filter_func('creator = "тест \' 123 \' тест--"')
        res = get_videos(f)
        self.assertEqual(res, ['1'])

        f = match_filter_func("creator = 'тест \\' 123 \\' тест--'")
        res = get_videos(f)
        self.assertEqual(res, ['1'])

        f = match_filter_func(r"creator = 'тест \' 123 \' тест--' & duration > 30")
        res = get_videos(f)
        self.assertEqual(res, [])

    def test_playlist_items_selection(self):
        INDICES, PAGE_SIZE = list(range(1, 11)), 3

        def entry(i, evaluated):
            evaluated.append(i)
            return {
                'id': str(i),
                'title': str(i),
                'url': TEST_URL,
            }

        def pagedlist_entries(evaluated):
            def page_func(n):
                start = PAGE_SIZE * n
                for i in INDICES[start: start + PAGE_SIZE]:
                    yield entry(i, evaluated)
            return OnDemandPagedList(page_func, PAGE_SIZE)

        def page_num(i):
            return (i + PAGE_SIZE - 1) // PAGE_SIZE

        def generator_entries(evaluated):
            for i in INDICES:
                yield entry(i, evaluated)

        def list_entries(evaluated):
            return list(generator_entries(evaluated))

        def lazylist_entries(evaluated):
            return LazyList(generator_entries(evaluated))

        def get_downloaded_info_dicts(params, entries):
            ydl = YDL(params)
            ydl.process_ie_result({
                '_type': 'playlist',
                'id': 'test',
                'extractor': 'test:playlist',
                'extractor_key': 'test:playlist',
                'webpage_url': 'http://example.com',
                'entries': entries,
            })
            return ydl.downloaded_info_dicts

        def test_selection(params, expected_ids, evaluate_all=False):
            expected_ids = list(expected_ids)
            if evaluate_all:
                generator_eval = pagedlist_eval = INDICES
            elif not expected_ids:
                generator_eval = pagedlist_eval = []
            else:
                generator_eval = INDICES[0: max(expected_ids)]
                pagedlist_eval = INDICES[PAGE_SIZE * page_num(min(expected_ids)) - PAGE_SIZE:
                                         PAGE_SIZE * page_num(max(expected_ids))]

            for name, func, expected_eval in (
                ('list', list_entries, INDICES),
                ('Generator', generator_entries, generator_eval),
                # ('LazyList', lazylist_entries, generator_eval),  # Generator and LazyList follow the exact same code path
                ('PagedList', pagedlist_entries, pagedlist_eval),
            ):
                evaluated = []
                entries = func(evaluated)
                results = [(v['playlist_autonumber'] - 1, (int(v['id']), v['playlist_index']))
                           for v in get_downloaded_info_dicts(params, entries)]
                self.assertEqual(results, list(enumerate(zip(expected_ids, expected_ids))), f'Entries of {name} for {params}')
                self.assertEqual(sorted(evaluated), expected_eval, f'Evaluation of {name} for {params}')

        test_selection({}, INDICES)
        test_selection({'playlistend': 20}, INDICES, True)
        test_selection({'playlistend': 2}, INDICES[:2])
        test_selection({'playliststart': 11}, [], True)
        test_selection({'playliststart': 2}, INDICES[1:])
        test_selection({'playlist_items': '2-4'}, INDICES[1:4])
        test_selection({'playlist_items': '2,4'}, [2, 4])
        test_selection({'playlist_items': '20'}, [], True)
        test_selection({'playlist_items': '0'}, [])

        # Tests for https://github.com/ytdl-org/youtube-dl/issues/10591
        test_selection({'playlist_items': '2-4,3-4,3'}, [2, 3, 4])
        test_selection({'playlist_items': '4,2'}, [4, 2])

        # Tests for https://github.com/yt-dlp/yt-dlp/issues/720
        # https://github.com/yt-dlp/yt-dlp/issues/302
        test_selection({'playlistreverse': True}, INDICES[::-1])
        test_selection({'playliststart': 2, 'playlistreverse': True}, INDICES[:0:-1])
        test_selection({'playlist_items': '2,4', 'playlistreverse': True}, [4, 2])
        test_selection({'playlist_items': '4,2'}, [4, 2])

        # Tests for --playlist-items start:end:step
        test_selection({'playlist_items': ':'}, INDICES, True)
        test_selection({'playlist_items': '::1'}, INDICES, True)
        test_selection({'playlist_items': '::-1'}, INDICES[::-1], True)
        test_selection({'playlist_items': ':6'}, INDICES[:6])
        test_selection({'playlist_items': ':-6'}, INDICES[:-5], True)
        test_selection({'playlist_items': '-1:6:-2'}, INDICES[:4:-2], True)
        test_selection({'playlist_items': '9:-6:-2'}, INDICES[8:3:-2], True)

        test_selection({'playlist_items': '1:inf:2'}, INDICES[::2], True)
        test_selection({'playlist_items': '-2:inf'}, INDICES[-2:], True)
        test_selection({'playlist_items': ':inf:-1'}, [], True)
        test_selection({'playlist_items': '0-2:2'}, [2])
        test_selection({'playlist_items': '1-:2'}, INDICES[::2], True)
        test_selection({'playlist_items': '0--2:2'}, INDICES[1:-1:2], True)

        test_selection({'playlist_items': '10::3'}, [10], True)
        test_selection({'playlist_items': '-1::3'}, [10], True)
        test_selection({'playlist_items': '11::3'}, [], True)
        test_selection({'playlist_items': '-15::2'}, INDICES[1::2], True)
        test_selection({'playlist_items': '-15::15'}, [], True)

    def test_do_not_override_ie_key_in_url_transparent(self):
        ydl = YDL()

        class Foo1IE(InfoExtractor):
            _VALID_URL = r'foo1:'

            def _real_extract(self, url):
                return {
                    '_type': 'url_transparent',
                    'url': 'foo2:',
                    'ie_key': 'Foo2',
                    'title': 'foo1 title',
                    'id': 'foo1_id',
                }

        class Foo2IE(InfoExtractor):
            _VALID_URL = r'foo2:'

            def _real_extract(self, url):
                return {
                    '_type': 'url',
                    'url': 'foo3:',
                    'ie_key': 'Foo3',
                }

        class Foo3IE(InfoExtractor):
            _VALID_URL = r'foo3:'

            def _real_extract(self, url):
                return _make_result([{'url': TEST_URL}], title='foo3 title')

        ydl.add_info_extractor(Foo1IE(ydl))
        ydl.add_info_extractor(Foo2IE(ydl))
        ydl.add_info_extractor(Foo3IE(ydl))
        ydl.extract_info('foo1:')
        downloaded = ydl.downloaded_info_dicts[0]
        self.assertEqual(downloaded['url'], TEST_URL)
        self.assertEqual(downloaded['title'], 'foo1 title')
        self.assertEqual(downloaded['id'], 'testid')
        self.assertEqual(downloaded['extractor'], 'testex')
        self.assertEqual(downloaded['extractor_key'], 'TestEx')

    # Test case for https://github.com/ytdl-org/youtube-dl/issues/27064
    def test_ignoreerrors_for_playlist_with_url_transparent_iterable_entries(self):

        class _YDL(YDL):
            def __init__(self, *args, **kwargs):
                super().__init__(*args, **kwargs)

            def trouble(self, s, tb=None):
                pass

        ydl = _YDL({
            'format': 'extra',
            'ignoreerrors': True,
        })

        class VideoIE(InfoExtractor):
            _VALID_URL = r'video:(?P\d+)'

            def _real_extract(self, url):
                video_id = self._match_id(url)
                formats = [{
                    'format_id': 'default',
                    'url': 'url:',
                }]
                if video_id == '0':
                    raise ExtractorError('foo')
                if video_id == '2':
                    formats.append({
                        'format_id': 'extra',
                        'url': TEST_URL,
                    })
                return {
                    'id': video_id,
                    'title': f'Video {video_id}',
                    'formats': formats,
                }

        class PlaylistIE(InfoExtractor):
            _VALID_URL = r'playlist:'

            def _entries(self):
                for n in range(3):
                    video_id = str(n)
                    yield {
                        '_type': 'url_transparent',
                        'ie_key': VideoIE.ie_key(),
                        'id': video_id,
                        'url': f'video:{video_id}',
                        'title': f'Video Transparent {video_id}',
                    }

            def _real_extract(self, url):
                return self.playlist_result(self._entries())

        ydl.add_info_extractor(VideoIE(ydl))
        ydl.add_info_extractor(PlaylistIE(ydl))
        info = ydl.extract_info('playlist:')
        entries = info['entries']
        self.assertEqual(len(entries), 3)
        self.assertTrue(entries[0] is None)
        self.assertTrue(entries[1] is None)
        self.assertEqual(len(ydl.downloaded_info_dicts), 1)
        downloaded = ydl.downloaded_info_dicts[0]
        entries[2].pop('requested_downloads', None)
        self.assertEqual(entries[2], downloaded)
        self.assertEqual(downloaded['url'], TEST_URL)
        self.assertEqual(downloaded['title'], 'Video Transparent 2')
        self.assertEqual(downloaded['id'], '2')
        self.assertEqual(downloaded['extractor'], 'Video')
        self.assertEqual(downloaded['extractor_key'], 'Video')

    def test_header_cookies(self):
        from http.cookiejar import Cookie

        ydl = FakeYDL()
        ydl.report_warning = lambda *_, **__: None

        def cookie(name, value, version=None, domain='', path='', secure=False, expires=None):
            return Cookie(
                version or 0, name, value, None, False,
                domain, bool(domain), bool(domain), path, bool(path),
                secure, expires, False, None, None, rest={})

        _test_url = 'https://yt.dlp/test'

        def test(encoded_cookies, cookies, *, headers=False, round_trip=None, error_re=None):
            def _test():
                ydl.cookiejar.clear()
                ydl._load_cookies(encoded_cookies, autoscope=headers)
                if headers:
                    ydl._apply_header_cookies(_test_url)
                data = {'url': _test_url}
                ydl._calc_headers(data)
                self.assertCountEqual(
                    map(vars, ydl.cookiejar), map(vars, cookies),
                    'Extracted cookiejar.Cookie is not the same')
                if not headers:
                    self.assertEqual(
                        data.get('cookies'), round_trip or encoded_cookies,
                        'Cookie is not the same as round trip')
                ydl.__dict__['_YoutubeDL__header_cookies'] = []

            with self.subTest(msg=encoded_cookies):
                if not error_re:
                    _test()
                    return
                with self.assertRaisesRegex(Exception, error_re):
                    _test()

        test('test=value; Domain=.yt.dlp', [cookie('test', 'value', domain='.yt.dlp')])
        test('test=value', [cookie('test', 'value')], error_re=r'Unscoped cookies are not allowed')
        test('cookie1=value1; Domain=.yt.dlp; Path=/test; cookie2=value2; Domain=.yt.dlp; Path=/', [
            cookie('cookie1', 'value1', domain='.yt.dlp', path='/test'),
            cookie('cookie2', 'value2', domain='.yt.dlp', path='/')])
        test('test=value; Domain=.yt.dlp; Path=/test; Secure; Expires=9999999999', [
            cookie('test', 'value', domain='.yt.dlp', path='/test', secure=True, expires=9999999999)])
        test('test="value; "; path=/test; domain=.yt.dlp', [
            cookie('test', 'value; ', domain='.yt.dlp', path='/test')],
            round_trip='test="value\\073 "; Domain=.yt.dlp; Path=/test')
        test('name=; Domain=.yt.dlp', [cookie('name', '', domain='.yt.dlp')],
             round_trip='name=""; Domain=.yt.dlp')

        test('test=value', [cookie('test', 'value', domain='.yt.dlp')], headers=True)
        test('cookie1=value; Domain=.yt.dlp; cookie2=value', [], headers=True, error_re=r'Invalid syntax')
        ydl.deprecated_feature = ydl.report_error
        test('test=value', [], headers=True, error_re=r'Passing cookies as a header is a potential security risk')

    def test_infojson_cookies(self):
        TEST_FILE = 'test_infojson_cookies.info.json'
        TEST_URL = 'https://example.com/example.mp4'
        COOKIES = 'a=b; Domain=.example.com; c=d; Domain=.example.com'
        COOKIE_HEADER = {'Cookie': 'a=b; c=d'}

        ydl = FakeYDL()
        ydl.process_info = lambda x: ydl._write_info_json('test', x, TEST_FILE)

        def make_info(info_header_cookies=False, fmts_header_cookies=False, cookies_field=False):
            fmt = {'url': TEST_URL}
            if fmts_header_cookies:
                fmt['http_headers'] = COOKIE_HEADER
            if cookies_field:
                fmt['cookies'] = COOKIES
            return _make_result([fmt], http_headers=COOKIE_HEADER if info_header_cookies else None)

        def test(initial_info, note):
            result = {}
            result['processed'] = ydl.process_ie_result(initial_info)
            self.assertTrue(ydl.cookiejar.get_cookies_for_url(TEST_URL),
                            msg=f'No cookies set in cookiejar after initial process when {note}')
            ydl.cookiejar.clear()
            with open(TEST_FILE) as infojson:
                result['loaded'] = ydl.sanitize_info(json.load(infojson), True)
            result['final'] = ydl.process_ie_result(result['loaded'].copy(), download=False)
            self.assertTrue(ydl.cookiejar.get_cookies_for_url(TEST_URL),
                            msg=f'No cookies set in cookiejar after final process when {note}')
            ydl.cookiejar.clear()
            for key in ('processed', 'loaded', 'final'):
                info = result[key]
                self.assertIsNone(
                    traverse_obj(info, ((None, ('formats', 0)), 'http_headers', 'Cookie'), casesense=False, get_all=False),
                    msg=f'Cookie header not removed in {key} result when {note}')
                self.assertEqual(
                    traverse_obj(info, ((None, ('formats', 0)), 'cookies'), get_all=False), COOKIES,
                    msg=f'No cookies field found in {key} result when {note}')

        test({'url': TEST_URL, 'http_headers': COOKIE_HEADER, 'id': '1', 'title': 'x'}, 'no formats field')
        test(make_info(info_header_cookies=True), 'info_dict header cokies')
        test(make_info(fmts_header_cookies=True), 'format header cookies')
        test(make_info(info_header_cookies=True, fmts_header_cookies=True), 'info_dict and format header cookies')
        test(make_info(info_header_cookies=True, fmts_header_cookies=True, cookies_field=True), 'all cookies fields')
        test(make_info(cookies_field=True), 'cookies format field')
        test({'url': TEST_URL, 'cookies': COOKIES, 'id': '1', 'title': 'x'}, 'info_dict cookies field only')

        try_rm(TEST_FILE)

    def test_add_headers_cookie(self):
        def check_for_cookie_header(result):
            return traverse_obj(result, ((None, ('formats', 0)), 'http_headers', 'Cookie'), casesense=False, get_all=False)

        ydl = FakeYDL({'http_headers': {'Cookie': 'a=b'}})
        ydl._apply_header_cookies(_make_result([])['webpage_url'])  # Scope to input webpage URL: .example.com

        fmt = {'url': 'https://example.com/video.mp4'}
        result = ydl.process_ie_result(_make_result([fmt]), download=False)
        self.assertIsNone(check_for_cookie_header(result), msg='http_headers cookies in result info_dict')
        self.assertEqual(result.get('cookies'), 'a=b; Domain=.example.com', msg='No cookies were set in cookies field')
        self.assertIn('a=b', ydl.cookiejar.get_cookie_header(fmt['url']), msg='No cookies were set in cookiejar')

        fmt = {'url': 'https://wrong.com/video.mp4'}
        result = ydl.process_ie_result(_make_result([fmt]), download=False)
        self.assertIsNone(check_for_cookie_header(result), msg='http_headers cookies for wrong domain')
        self.assertFalse(result.get('cookies'), msg='Cookies set in cookies field for wrong domain')
        self.assertFalse(ydl.cookiejar.get_cookie_header(fmt['url']), msg='Cookies set in cookiejar for wrong domain')

if __name__ == '__main__':
    unittest.main()

```

12. **Tool call: run_terminal_command**
Input:
```json
{
  "commands": [
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk python -m py_compile yt_dlp/YoutubeDL.py",
      "cwd": "/Users/mandixit5/Documents/running-swe-polybench6/yt-dlp__yt-dlp-9862",
      "profileName": "zsh",
      "readTerminalFullOutput": false,
      "timeoutMs": 30000,
      "isInteractive": false
    },
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk python -c \"import importlib; from unittest.mock import patch; from yt_dlp import YoutubeDL; m = importlib.import_module('yt_dlp.YoutubeDL'); y = YoutubeDL({'simulate': True}, auto_init=False); assert y._default_format_spec({'is_live': True}) == 'best/bestvideo+bestaudio'; y = YoutubeDL({'simulate': True, 'outtmpl': '-'}, auto_init=False); assert y._default_format_spec({}) == 'best/bestvideo+bestaudio'; assert y._default_format_spec({}, download=False) == 'bestvideo*+bestaudio/best'; y = YoutubeDL({'simulate': True}, auto_init=False); info = {'formats': [{'format_id': 'video', 'url': 'x', 'acodec': 'none'}, {'format_id': 'audio', 'url': 'x', 'vcodec': 'none'}]}; merger = type('Merger', (), {'available': False, 'can_merge': lambda self: False}); p = patch.object(m, 'FFmpegMergerPP', return_value=merger()); p.start(); assert y._default_format_spec(info) == 'best/bestvideo+bestaudio'; p.stop()\"",
      "cwd": "/Users/mandixit5/Documents/running-swe-polybench6/yt-dlp__yt-dlp-9862",
      "profileName": "zsh",
      "readTerminalFullOutput": true,
      "timeoutMs": 30000,
      "isInteractive": false
    }
  ],
  "toolPurpose": "- I need to verify syntax and directly exercise all three reported simulation discrepancies—livestream, stdout output, and unavailable ffmpeg—plus preserve explicit non-download behavior, strictly in the isolated checkout."
}
```
Output:
```
I ran all provided commands and below are the outcomes for each command with their status. Please analyze each output carefully and run the commands again for which you see errors to get their output by correcting the command and other parameters.

=== EXECUTION SUMMARY ===
Total Commands: 2
Number of Successful Commands: 0
Number of Failed Commands: 2
Number of Timed Out Commands: 0
Number of Aborted Commands: 0
========================

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 1 of 2                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk python -m py_compile yt_dlp/YoutubeDL.py'
Status: ERROR
─────────────────────────────────────────────────────────────────────────
Output:
Command failed with exit code 127.

--- Output (last 2 lines, 66 chars) ---
[rtk: No such file or directory (os error 2)]
__CMD_FINISHED__ 127
--- End of Output ---
═════════════════════════════════════════════════════════════════════════

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 2 of 2                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk python -c "import importlib; from unittest.mock import patch; from yt_dlp import YoutubeDL; m = importlib.import_module('"'"'yt_dlp.YoutubeDL'"'"'); y = YoutubeDL({'"'"'simulate'"'"': True}, auto_init=False); assert y._default_format_spec({'"'"'is_live'"'"': True}) == '"'"'best/bestvideo+bestaudio'"'"'; y = YoutubeDL({'"'"'simulate'"'"': True, '"'"'outtmpl'"'"': '"'"'-'"'"'}, auto_init=False); assert y._default_format_spec({}) == '"'"'best/bestvideo+bestaudio'"'"'; assert y._default_format_spec({}, download=False) == '"'"'bestvideo*+bestaudio/best'"'"'; y = YoutubeDL({'"'"'simulate'"'"': True}, auto_init=False); info = {'"'"'formats'"'"': [{'"'"'format_id'"'"': '"'"'video'"'"', '"'"'url'"'"': '"'"'x'"'"', '"'"'acodec'"'"': '"'"'none'"'"'}, {'"'"'format_id'"'"': '"'"'audio'"'"', '"'"'url'"'"': '"'"'x'"'"', '"'"'vcodec'"'"': '"'"'none'"'"'}]}; merger = type('"'"'Merger'"'"', (), {'"'"'available'"'"': False, '"'"'can_merge'"'"': lambda self: False}); p = patch.object(m, '"'"'FFmpegMergerPP'"'"', return_value=merger()); p.start(); assert y._default_format_spec(info) == '"'"'best/bestvideo+bestaudio'"'"'; p.stop()"'
Status: ERROR
─────────────────────────────────────────────────────────────────────────
Output:
Command failed with exit code 127.

--- Full Output ---
[rtk: No such file or directory (os error 2)]
__CMD_FINISHED__ 127
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

```

13. **Tool call: run_terminal_command**
Input:
```json
{
  "commands": [
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk python3 -m py_compile yt_dlp/YoutubeDL.py",
      "cwd": "/Users/mandixit5/Documents/running-swe-polybench6/yt-dlp__yt-dlp-9862",
      "profileName": "zsh",
      "readTerminalFullOutput": false,
      "timeoutMs": 30000,
      "isInteractive": false
    },
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk python3 -c \"import importlib; from unittest.mock import patch; from yt_dlp import YoutubeDL; m = importlib.import_module('yt_dlp.YoutubeDL'); y = YoutubeDL({'simulate': True}, auto_init=False); assert y._default_format_spec({'is_live': True}) == 'best/bestvideo+bestaudio'; y = YoutubeDL({'simulate': True, 'outtmpl': '-'}, auto_init=False); assert y._default_format_spec({}) == 'best/bestvideo+bestaudio'; assert y._default_format_spec({}, download=False) == 'bestvideo*+bestaudio/best'; y = YoutubeDL({'simulate': True}, auto_init=False); info = {'formats': [{'format_id': 'video', 'url': 'x', 'acodec': 'none'}, {'format_id': 'audio', 'url': 'x', 'vcodec': 'none'}]}; merger = type('Merger', (), {'available': False, 'can_merge': lambda self: False}); p = patch.object(m, 'FFmpegMergerPP', return_value=merger()); p.start(); assert y._default_format_spec(info) == 'best/bestvideo+bestaudio'; p.stop()\"",
      "cwd": "/Users/mandixit5/Documents/running-swe-polybench6/yt-dlp__yt-dlp-9862",
      "profileName": "zsh",
      "readTerminalFullOutput": true,
      "timeoutMs": 30000,
      "isInteractive": false
    }
  ],
  "toolPurpose": "- I need to retry the syntax and direct behavioral checks with the available `python3` executable, still scoped strictly to the isolated checkout."
}
```
Output:
```
I ran all provided commands and below are the outcomes for each command with their status. Please analyze each output carefully and run the commands again for which you see errors to get their output by correcting the command and other parameters.

=== EXECUTION SUMMARY ===
Total Commands: 2
Number of Successful Commands: 1
Number of Failed Commands: 1
Number of Timed Out Commands: 0
Number of Aborted Commands: 0
========================

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 1 of 2                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk python3 -m py_compile yt_dlp/YoutubeDL.py'
Status: SUCCESS
─────────────────────────────────────────────────────────────────────────
Output:
Command success.

--- Output (last 1 lines, 18 chars) ---
__CMD_FINISHED__ 0
--- End of Output ---
═════════════════════════════════════════════════════════════════════════

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 2 of 2                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk python3 -c "import importlib; from unittest.mock import patch; from yt_dlp import YoutubeDL; m = importlib.import_module('"'"'yt_dlp.YoutubeDL'"'"'); y = YoutubeDL({'"'"'simulate'"'"': True}, auto_init=False); assert y._default_format_spec({'"'"'is_live'"'"': True}) == '"'"'best/bestvideo+bestaudio'"'"'; y = YoutubeDL({'"'"'simulate'"'"': True, '"'"'outtmpl'"'"': '"'"'-'"'"'}, auto_init=False); assert y._default_format_spec({}) == '"'"'best/bestvideo+bestaudio'"'"'; assert y._default_format_spec({}, download=False) == '"'"'bestvideo*+bestaudio/best'"'"'; y = YoutubeDL({'"'"'simulate'"'"': True}, auto_init=False); info = {'"'"'formats'"'"': [{'"'"'format_id'"'"': '"'"'video'"'"', '"'"'url'"'"': '"'"'x'"'"', '"'"'acodec'"'"': '"'"'none'"'"'}, {'"'"'format_id'"'"': '"'"'audio'"'"', '"'"'url'"'"': '"'"'x'"'"', '"'"'vcodec'"'"': '"'"'none'"'"'}]}; merger = type('"'"'Merger'"'"', (), {'"'"'available'"'"': False, '"'"'can_merge'"'"': lambda self: False}); p = patch.object(m, '"'"'FFmpegMergerPP'"'"', return_value=merger()); p.start(); assert y._default_format_spec(info) == '"'"'best/bestvideo+bestaudio'"'"'; p.stop()"'
Status: ERROR
─────────────────────────────────────────────────────────────────────────
Output:
Command failed with exit code 1.

--- Full Output ---
/Users/mandixit5/Library/Python/3.9/lib/python/site-packages/urllib3/__init__.py:35: NotOpenSSLWarning: urllib3 v2 only supports OpenSSL 1.1.1+, currently the 'ssl' module is compiled with 'LibreSSL 2.8.3'. See: https://github.com/urllib3/urllib3/issues/3020
  warnings.warn(
Traceback (most recent call last):
  File "", line 1, in 
  File "/Users/mandixit5/Documents/running-swe-polybench6/yt-dlp__yt-dlp-9862/yt_dlp/YoutubeDL.py", line 2206, in _default_format_spec
    if evaluate_formats('b/bv+ba') != evaluate_formats('bv*+ba/b'):
  File "/Users/mandixit5/Documents/running-swe-polybench6/yt-dlp__yt-dlp-9862/yt_dlp/YoutubeDL.py", line 2205, in 
    evaluate_formats = lambda spec: self._select_formats(formats, self.build_format_selector(spec))
  File "/Users/mandixit5/Documents/running-swe-polybench6/yt-dlp__yt-dlp-9862/yt_dlp/YoutubeDL.py", line 2186, in _select_formats
    return list(selector({
  File "/Users/mandixit5/Documents/running-swe-polybench6/yt-dlp__yt-dlp-9862/yt_dlp/YoutubeDL.py", line 2425, in selector_function
    yield from f(ctx)
  File "/Users/mandixit5/Documents/running-swe-polybench6/yt-dlp__yt-dlp-9862/yt_dlp/YoutubeDL.py", line 2524, in final_selector
    return selector_function(ctx_copy)
  File "/Users/mandixit5/Documents/running-swe-polybench6/yt-dlp__yt-dlp-9862/yt_dlp/YoutubeDL.py", line 2436, in selector_function
    picked_formats = list(f(ctx))
  File "/Users/mandixit5/Documents/running-swe-polybench6/yt-dlp__yt-dlp-9862/yt_dlp/YoutubeDL.py", line 2425, in selector_function
    yield from f(ctx)
  File "/Users/mandixit5/Documents/running-swe-polybench6/yt-dlp__yt-dlp-9862/yt_dlp/YoutubeDL.py", line 2446, in selector_function
    yield _merge(pair)
  File "/Users/mandixit5/Documents/running-swe-polybench6/yt-dlp__yt-dlp-9862/yt_dlp/YoutubeDL.py", line 2362, in _merge
    vexts=[f['ext'] for f in video_fmts],
  File "/Users/mandixit5/Documents/running-swe-polybench6/yt-dlp__yt-dlp-9862/yt_dlp/YoutubeDL.py", line 2362, in 
    vexts=[f['ext'] for f in video_fmts],
KeyError: 'ext'
__CMD_FINISHED__ 1
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

```

14. **Tool call: run_terminal_command**
Input:
```json
{
  "commands": [
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk python3 -c \"import importlib; from unittest.mock import patch; from yt_dlp import YoutubeDL; m = importlib.import_module('yt_dlp.YoutubeDL'); y = YoutubeDL({'simulate': True}, auto_init=False); assert y._default_format_spec({'is_live': True}) == 'best/bestvideo+bestaudio'; y = YoutubeDL({'simulate': True, 'outtmpl': '-'}, auto_init=False); assert y._default_format_spec({}) == 'best/bestvideo+bestaudio'; assert y._default_format_spec({}, download=False) == 'bestvideo*+bestaudio/best'; y = YoutubeDL({'simulate': True}, auto_init=False); info = {'formats': [{'format_id': 'video', 'url': 'x', 'ext': 'mp4', 'acodec': 'none', 'vcodec': 'avc1'}, {'format_id': 'audio', 'url': 'x', 'ext': 'm4a', 'acodec': 'aac', 'vcodec': 'none'}]}; merger = type('Merger', (), {'available': False, 'can_merge': lambda self: False}); p = patch.object(m, 'FFmpegMergerPP', return_value=merger()); p.start(); assert y._default_format_spec(info) == 'best/bestvideo+bestaudio'; p.stop()\"",
      "cwd": "/Users/mandixit5/Documents/running-swe-polybench6/yt-dlp__yt-dlp-9862",
      "profileName": "zsh",
      "readTerminalFullOutput": true,
      "timeoutMs": 30000,
      "isInteractive": false
    }
  ],
  "toolPurpose": "- I need to rerun the direct behavioral verification with complete synthetic format metadata so the ffmpeg-unavailable branch can be evaluated correctly."
}
```
Output:
```
I ran all provided commands and below are the outcomes for each command with their status. Please analyze each output carefully and run the commands again for which you see errors to get their output by correcting the command and other parameters.

=== EXECUTION SUMMARY ===
Total Commands: 1
Number of Successful Commands: 1
Number of Failed Commands: 0
Number of Timed Out Commands: 0
Number of Aborted Commands: 0
========================

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 1 of 1                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk python3 -c "import importlib; from unittest.mock import patch; from yt_dlp import YoutubeDL; m = importlib.import_module('"'"'yt_dlp.YoutubeDL'"'"'); y = YoutubeDL({'"'"'simulate'"'"': True}, auto_init=False); assert y._default_format_spec({'"'"'is_live'"'"': True}) == '"'"'best/bestvideo+bestaudio'"'"'; y = YoutubeDL({'"'"'simulate'"'"': True, '"'"'outtmpl'"'"': '"'"'-'"'"'}, auto_init=False); assert y._default_format_spec({}) == '"'"'best/bestvideo+bestaudio'"'"'; assert y._default_format_spec({}, download=False) == '"'"'bestvideo*+bestaudio/best'"'"'; y = YoutubeDL({'"'"'simulate'"'"': True}, auto_init=False); info = {'"'"'formats'"'"': [{'"'"'format_id'"'"': '"'"'video'"'"', '"'"'url'"'"': '"'"'x'"'"', '"'"'ext'"'"': '"'"'mp4'"'"', '"'"'acodec'"'"': '"'"'none'"'"', '"'"'vcodec'"'"': '"'"'avc1'"'"'}, {'"'"'format_id'"'"': '"'"'audio'"'"', '"'"'url'"'"': '"'"'x'"'"', '"'"'ext'"'"': '"'"'m4a'"'"', '"'"'acodec'"'"': '"'"'aac'"'"', '"'"'vcodec'"'"': '"'"'none'"'"'}]}; merger = type('"'"'Merger'"'"', (), {'"'"'available'"'"': False, '"'"'can_merge'"'"': lambda self: False}); p = patch.object(m, '"'"'FFmpegMergerPP'"'"', return_value=merger()); p.start(); assert y._default_format_spec(info) == '"'"'best/bestvideo+bestaudio'"'"'; p.stop()"'
Status: SUCCESS
─────────────────────────────────────────────────────────────────────────
Output:
Command success.

--- Full Output ---
/Users/mandixit5/Library/Python/3.9/lib/python/site-packages/urllib3/__init__.py:35: NotOpenSSLWarning: urllib3 v2 only supports OpenSSL 1.1.1+, currently the 'ssl' module is compiled with 'LibreSSL 2.8.3'. See: https://github.com/urllib3/urllib3/issues/3020
  warnings.warn(
__CMD_FINISHED__ 0
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

```

15. **Tool call: run_terminal_command**
Input:
```json
{
  "commands": [
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk git status --short",
      "cwd": "/Users/mandixit5/Documents/running-swe-polybench6/yt-dlp__yt-dlp-9862",
      "profileName": "zsh",
      "readTerminalFullOutput": true,
      "timeoutMs": 30000,
      "isInteractive": false
    },
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk git --no-pager diff --name-only",
      "cwd": "/Users/mandixit5/Documents/running-swe-polybench6/yt-dlp__yt-dlp-9862",
      "profileName": "zsh",
      "readTerminalFullOutput": true,
      "timeoutMs": 30000,
      "isInteractive": false
    },
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk git --no-pager diff -- yt_dlp/YoutubeDL.py",
      "cwd": "/Users/mandixit5/Documents/running-swe-polybench6/yt-dlp__yt-dlp-9862",
      "profileName": "zsh",
      "readTerminalFullOutput": true,
      "timeoutMs": 30000,
      "isInteractive": false
    }
  ],
  "toolPurpose": "- I need to inspect the isolated checkout's final working-tree status, changed-file list, and complete implementation diff to ensure only the intended production file changed before creating the required patch."
}
```
Output:
```
I ran all provided commands and below are the outcomes for each command with their status. Please analyze each output carefully and run the commands again for which you see errors to get their output by correcting the command and other parameters.

=== EXECUTION SUMMARY ===
Total Commands: 3
Number of Successful Commands: 3
Number of Failed Commands: 0
Number of Timed Out Commands: 0
Number of Aborted Commands: 0
========================

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 1 of 3                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk git status --short'
Status: SUCCESS
─────────────────────────────────────────────────────────────────────────
Output:
Command success.

--- Full Output ---
M yt_dlp/YoutubeDL.py__CMD_FINISHED__ 0
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 2 of 3                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk git --no-pager diff --name-only'
Status: SUCCESS
─────────────────────────────────────────────────────────────────────────
Output:
Command success.

--- Full Output ---
yt_dlp/YoutubeDL.py

Changes:

__CMD_FINISHED__ 0
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 3 of 3                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk git --no-pager diff -- yt_dlp/YoutubeDL.py'
Status: SUCCESS
─────────────────────────────────────────────────────────────────────────
Output:
Command success.

--- Full Output ---
yt_dlp/YoutubeDL.py | 1 -
 1 file changed, 1 deletion(-)

Changes:

yt_dlp/YoutubeDL.py
@@ -2191,7 +2191,6 @@ def _select_formats(self, formats, selector):
         }))
 
     def _default_format_spec(self, info_dict, download=True):
-        download = download and not self.params.get('simulate')
         prefer_best = download and (
             self.params['outtmpl']['default'] == '-'
             or info_dict.get('is_live') and not self.params.get('live_from_start'))
  +0 -1
__CMD_FINISHED__ 0
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

```

16. **Tool call: run_terminal_command**
Input:
```json
{
  "commands": [
    {
      "command": "git --no-pager diff -- yt_dlp/YoutubeDL.py > /Users/mandixit5/Documents/running-swe-polybench6/swe-results/yt-dlp__yt-dlp-9862.patch",
      "cwd": "/Users/mandixit5/Documents/running-swe-polybench6/yt-dlp__yt-dlp-9862",
      "profileName": "zsh",
      "readTerminalFullOutput": false,
      "timeoutMs": 30000,
      "isInteractive": false
    }
  ],
  "toolPurpose": "- I need to write the canonical unmodified Git diff for the single production implementation file to the exact user-specified patch output path; raw Git is required here because RTK reformats diff output and would corrupt the patch artifact."
}
```
Output:
```
I ran all provided commands and below are the outcomes for each command with their status. Please analyze each output carefully and run the commands again for which you see errors to get their output by correcting the command and other parameters.

=== EXECUTION SUMMARY ===
Total Commands: 1
Number of Successful Commands: 1
Number of Failed Commands: 0
Number of Timed Out Commands: 0
Number of Aborted Commands: 0
========================

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 1 of 1                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc 'git --no-pager diff -- yt_dlp/YoutubeDL.py > /Users/mandixit5/Documents/running-swe-polybench6/swe-results/yt-dlp__yt-dlp-9862.patch'
Status: SUCCESS
─────────────────────────────────────────────────────────────────────────
Output:
Command success.

--- Output (last 1 lines, 18 chars) ---
__CMD_FINISHED__ 0
--- End of Output ---
═════════════════════════════════════════════════════════════════════════

```

17. **Tool call: read_file**
Input:
```json
{
  "fileNames": [
    {
      "fileName": "/Users/mandixit5/Documents/running-swe-polybench6/swe-results/yt-dlp__yt-dlp-9862.patch",
      "startLine": 1
    }
  ],
  "toolPurpose": "- I need to verify the generated patch at the exact user-specified output path is a valid canonical diff and contains only the intended production implementation file, with no tests or test artifacts."
}
```
Output:
```

File successfully read, file name yt-dlp__yt-dlp-9862.patch with file path: enc_file_88jgkl/Documents/running-swe-polybench6/swe-results/yt-dlp__yt-dlp-9862.patch

**File Read Information:**
- Lines read: 1 to 13 (13 lines)
- Total lines in file: 13
- Remaining lines: 0

Content:
diff --git a/yt_dlp/YoutubeDL.py b/yt_dlp/YoutubeDL.py
index e56c3ed..3c87904 100644
--- a/yt_dlp/YoutubeDL.py
+++ b/yt_dlp/YoutubeDL.py
@@ -2191,7 +2191,6 @@ def _select_formats(self, formats, selector):
         }))
 
     def _default_format_spec(self, info_dict, download=True):
-        download = download and not self.params.get('simulate')
         prefer_best = download and (
             self.params['outtmpl']['default'] == '-'
             or info_dict.get('is_live') and not self.params.get('live_from_start'))

```

## Final Response

Implemented the fix for inaccurate `--simulate` format selection.

### Change
- Removed the simulation-specific override in `YoutubeDL._default_format_spec`.
- Simulated downloads now use the same default format selection as real downloads when:
  - ffmpeg is unavailable
  - output is stdout (`-`)
  - downloading a livestream without `--live-from-start`
- Explicit `download=False` behavior remains unchanged.

### Verification
- `YoutubeDL.py` compiles successfully.
- Direct behavioral assertions passed for all reported conditions.
- Git diff contains only the production file:
  - `yt_dlp/YoutubeDL.py`
- No tests or test artifacts are included.

Patch created at:

`/Users/mandixit5/Documents/running-swe-polybench6/swe-results/yt-dlp__yt-dlp-9862.patch`

---
