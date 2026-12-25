# yt-dlp__yt-dlp-5195

Local evaluation result: resolved.

Submitted patch SHA-256: `45ba096a80913b97364adbdafa43659897899ce7c5affb8554e66ae2406d5f9d`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; grep -n "class LenientSimpleCookie" -A110 yt_dlp/cookies.py; git log --oneline -- test/test_cookies.py | head; grep -rn "LenientSimpleCookie\|SimpleCookie" --include=*.py . | grep -v "^./yt_dlp/cookies.py"; python -V
~~~

**Result 1**

~~~
exit code 0, 0.6s
2c98d9981 [extractors/podbayfm] Add extractor (#4971)
226c0f3a5 [extractor/sbs] Improve `_VALID_URL` (#5193)
ade1fa70c [extractor/generic] Separate embed extraction into own function (#5176)
999:class LenientSimpleCookie(http.cookies.SimpleCookie):
1000-    """More lenient version of http.cookies.SimpleCookie"""
1001-    # From https://github.com/python/cpython/blob/v3.10.7/Lib/http/cookies.py
1002-    _LEGAL_KEY_CHARS = r"\w\d!#%&'~_`><@,:/\$\*\+\-\.\^\|\)\(\?\}\{\="
1003-    _LEGAL_VALUE_CHARS = _LEGAL_KEY_CHARS + r"\[\]"
1004-
1005-    _RESERVED = {
1006-        "expires",
1007-        "path",
1008-        "comment",
1009-        "domain",
1010-        "max-age",
1011-        "secure",
1012-        "httponly",
1013-        "version",
1014-        "samesite",
1015-    }
1016-
1017-    _FLAGS = {"secure", "httponly"}
1018-
1019-    # Added 'bad' group to catch the remaining value
1020-    _COOKIE_PATTERN = re.compile(r"""
1021-        \s*                            # Optional whitespace at start of cookie
1022-        (?P<key>                       # Start of group 'key'
1023-        [""" + _LEGAL_KEY_CHARS + r"""]+?# Any word of at least one letter
1024-        )                              # End of group 'key'
1025-        (                              # Optional group: there may not be a value.
1026-        \s*=\s*                          # Equal Sign
1027-        (                                # Start of potential value
1028-        (?P<val>                           # Start of group 'val'
1029-        "(?:[^\\"]|\\.)*"                    # Any doublequoted string
1030-        |                                    # or
1031-        \w{3},\s[\w\d\s-]{9,11}\s[\d:]{8}\sGMT # Special case for "expires" attr
1032-        |                                    # or
1033-        [""" + _LEGAL_VALUE_CHARS + r"""]*     # Any word or empty string
1034-        )                                  # End of group 'val'
1035-        |                                  # or
1036-        (?P<bad>(?:\\;|[^;])*?)            # 'bad' group fallback for invalid values
1037-        )                                # End of potential value
1038-        )?                             # End of optional value group
1039-        \s*                            # Any number of spaces.
1040-        (\s+|;|$)                      # Ending either at space, semicolon, or EOS.
1041-        """, re.ASCII | re.VERBOSE)
1042-
1043-    def load(self, data):
1044-        # Workaround for https://github.com/yt-dlp/yt-dlp/issues/4776
1045-        if not isinstance(data, str):
1046-            return super().load(data)
1047-
1048-        morsel = None
1049-        index = 0
1050-        length = len(data)
1051-
1052-        while 0 <= index < length:
1053-            match = self._COOKIE_PATTERN.search(data, index)
1054-            if not match:
1055-                break
1056-
1057-            index = match.end(0)
1058-            if match.group("bad"):
1059-                morsel = None
1060-                continue
1061-
1062-            key, value = match.group("key", "val")
1063-
1064-            if key[0] == "$":
1065-                if morsel is not None:
1066-                    morsel[key[1:]] = True
1067-                continue
1068-
1069-            lower_key = key.lower()
1070-            if lower_key in self._RESERVED:
1071-                if morsel is None:
1072-                    continue
1073-
1074-                if value is None:
1075-                    if lower_key not in self._FLAGS:
1076-                        morsel = None
1077-                        continue
1078-                    value = True
1079-                else:
1080-                    value, _ = self.value_decode(value)
1081-
1082-                morsel[key] = value
1083-
1084-            elif value is not None:
1085-                morsel = self.get(key, http.cookies.Morsel())
1086-                real_value, coded_value = self.value_decode(value)
1087-                morsel.set(key, real_value, coded_value)
1088-                self[key] = morsel
1089-
1090-            else:
1091-                morsel = None
8817a80d3 [cookies] Parse cookies leniently (#4780)
f0500bd1e [test] Fix `FakeYDL` signatures
f82711587 [cleanup] Sort imports
f59f5ef8b [cookies] Support other keyrings (#2032)
1b629e1b4 [test/cookies] Improve logging
09906f554 [aes] Add `aes_gcm_decrypt_and_verify` (#1020)
edf65256a [hls,aes] Fallback to native implementation for AES-CBC and detect `Cryptodome` in addition to `Crypto`
982ee69a7 Add option `--cookies-from-browser` to load cookies from a browser (#488)
./yt_dlp/extractor/common.py:25:from ..cookies import LenientSimpleCookie
./yt_dlp/extractor/common.py:3644:        """ Return a http.cookies.SimpleCookie with the cookies for the url """
./yt_dlp/extractor/common.py:3645:        return LenientSimpleCookie(self._downloader._calc_cookies(url))
./yt_dlp/compat/_legacy.py:56:compat_cookies_SimpleCookie = http.cookies.SimpleCookie
./test/test_cookies.py:6:    LenientSimpleCookie,
./test/test_cookies.py:143:class TestLenientSimpleCookie(unittest.TestCase):
./test/test_cookies.py:146:            cookie = LenientSimpleCookie(raw_cookie)
Python 3.10.18

~~~

#### 2. bash

~~~
cd /testbed; sed -n 1,30p test/test_cookies.py; grep -n "class TestLenient" -A200 test/test_cookies.py; python - <<'E'
import inspect,http.cookies as c
print(inspect.getsource(c)[5000:])
E
~~~

**Result 2**

~~~
exit code 0, 0.2s
import unittest
from datetime import datetime, timezone

from yt_dlp import cookies
from yt_dlp.cookies import (
    LenientSimpleCookie,
    LinuxChromeCookieDecryptor,
    MacChromeCookieDecryptor,
    WindowsChromeCookieDecryptor,
    _get_linux_desktop_environment,
    _LinuxDesktopEnvironment,
    parse_safari_cookies,
    pbkdf2_sha1,
)


class Logger:
    def debug(self, message, *args, **kwargs):
        print(f'[verbose] {message}')

    def info(self, message, *args, **kwargs):
        print(message)

    def warning(self, message, *args, **kwargs):
        self.error(message)

    def error(self, message, *args, **kwargs):
        raise Exception(message)


143:class TestLenientSimpleCookie(unittest.TestCase):
144-    def _run_tests(self, *cases):
145-        for message, raw_cookie, expected in cases:
146-            cookie = LenientSimpleCookie(raw_cookie)
147-
148-            with self.subTest(message, expected=expected):
149-                self.assertEqual(cookie.keys(), expected.keys(), message)
150-
151-                for key, expected_value in expected.items():
152-                    morsel = cookie[key]
153-                    if isinstance(expected_value, tuple):
154-                        expected_value, expected_attributes = expected_value
155-                    else:
156-                        expected_attributes = {}
157-
158-                    attributes = {
159-                        key: value
160-                        for key, value in dict(morsel).items()
161-                        if value != ""
162-                    }
163-                    self.assertEqual(attributes, expected_attributes, message)
164-
165-                    self.assertEqual(morsel.value, expected_value, message)
166-
167-    def test_parsing(self):
168-        self._run_tests(
169-            # Copied from https://github.com/python/cpython/blob/v3.10.7/Lib/test/test_http_cookies.py
170-            (
171-                "Test basic cookie",
172-                "chips=ahoy; vienna=finger",
173-                {"chips": "ahoy", "vienna": "finger"},
174-            ),
175-            (
176-                "Test quoted cookie",
177-                'keebler="E=mc2; L=\\"Loves\\"; fudge=\\012;"',
178-                {"keebler": 'E=mc2; L="Loves"; fudge=\012;'},
179-            ),
180-            (
181-                "Allow '=' in an unquoted value",
182-                "keebler=E=mc2",
183-                {"keebler": "E=mc2"},
184-            ),
185-            (
186-                "Allow cookies with ':' in their name",
187-                "key:term=value:term",
188-                {"key:term": "value:term"},
189-            ),
190-            (
191-                "Allow '[' and ']' in cookie values",
192-                "a=b; c=[; d=r; f=h",
193-                {"a": "b", "c": "[", "d": "r", "f": "h"},
194-            ),
195-            (
196-                "Test basic cookie attributes",
197-                'Customer="WILE_E_COYOTE"; Version=1; Path=/acme',
198-                {"Customer": ("WILE_E_COYOTE", {"version": "1", "path": "/acme"})},
199-            ),
200-            (
201-                "Test flag only cookie attributes",
202-                'Customer="WILE_E_COYOTE"; HttpOnly; Secure',
203-                {"Customer": ("WILE_E_COYOTE", {"httponly": True, "secure": True})},
204-            ),
205-            (
206-                "Test flag only attribute with values",
207-                "eggs=scrambled; httponly=foo; secure=bar; Path=/bacon",
208-                {"eggs": ("scrambled", {"httponly": "foo", "secure": "bar", "path": "/bacon"})},
209-            ),
210-            (
211-                "Test special case for 'expires' attribute, 4 digit year",
212-                'Customer="W"; expires=Wed, 01 Jan 2010 00:00:00 GMT',
213-                {"Customer": ("W", {"expires": "Wed, 01 Jan 2010 00:00:00 GMT"})},
214-            ),
215-            (
216-                "Test special case for 'expires' attribute, 2 digit year",
217-                'Customer="W"; expires=Wed, 01 Jan 98 00:00:00 GMT',
218-                {"Customer": ("W", {"expires": "Wed, 01 Jan 98 00:00:00 GMT"})},
219-            ),
220-            (
221-                "Test extra spaces in keys and values",
222-                "eggs  =  scrambled  ;  secure  ;  path  =  bar   ; foo=foo   ",
223-                {"eggs": ("scrambled", {"secure": True, "path": "bar"}), "foo": "foo"},
224-            ),
225-            (
226-                "Test quoted attributes",
227-                'Customer="WILE_E_COYOTE"; Version="1"; Path="/acme"',
228-                {"Customer": ("WILE_E_COYOTE", {"version": "1", "path": "/acme"})}
229-            ),
230-            # Our own tests that CPython passes
231-            (
232-                "Allow ';' in quoted value",
233-                'chips="a;hoy"; vienna=finger',
234-                {"chips": "a;hoy", "vienna": "finger"},
235-            ),
236-            (
237-                "Keep only the last set value",
238-                "a=c; a=b",
239-                {"a": "b"},
240-            ),
241-        )
242-
243-    def test_lenient_parsing(self):
244-        self._run_tests(
245-            (
246-                "Ignore and try to skip invalid cookies",
247-                'chips={"ahoy;": 1}; vienna="finger;"',
248-                {"vienna": "finger;"},
249-            ),
250-            (
251-                "Ignore cookies without a name",
252-                "a=b; unnamed; c=d",
253-                {"a": "b", "c": "d"},
254-            ),
255-            (
256-                "Ignore '\"' cookie without name",
257-                'a=b; "; c=d',
258-                {"a": "b", "c": "d"},
259-            ),
260-            (
261-                "Skip all space separated values",
262-                "x a=b c=d x; e=f",
263-                {"a": "b", "c": "d", "e": "f"},
264-            ),
265-            (
266-                "Skip all space
...[5592 characters omitted]...
= {}
        for key, val in dict(values).items():
            key = key.lower()
            if key not in self._reserved:
                raise CookieError("Invalid attribute %r" % (key,))
            data[key] = val
        dict.update(self, data)

    def isReservedKey(self, K):
        return K.lower() in self._reserved

    def set(self, key, val, coded_val):
        if key.lower() in self._reserved:
            raise CookieError('Attempt to set a reserved key %r' % (key,))
        if not _is_legal_key(key):
            raise CookieError('Illegal key %r' % (key,))

        # It's a good key, so save it.
        self._key = key
        self._value = val
        self._coded_value = coded_val

    def __getstate__(self):
        return {
            'key': self._key,
            'value': self._value,
            'coded_value': self._coded_value,
        }

    def __setstate__(self, state):
        self._key = state['key']
        self._value = state['value']
        self._coded_value = state['coded_value']

    def output(self, attrs=None, header="Set-Cookie:"):
        return "%s %s" % (header, self.OutputString(attrs))

    __str__ = output

    def __repr__(self):
        return '<%s: %s>' % (self.__class__.__name__, self.OutputString())

    def js_output(self, attrs=None):
        # Print javascript
        return """
        <script type="text/javascript">
        <!-- begin hiding
        document.cookie = \"%s\";
        // end hiding -->
        </script>
        """ % (self.OutputString(attrs).replace('"', r'\"'))

    def OutputString(self, attrs=None):
        # Build up our result
        #
        result = []
        append = result.append

        # First, the key=value pair
        append("%s=%s" % (self.key, self.coded_value))

        # Now add any defined attributes
        if attrs is None:
            attrs = self._reserved
        items = sorted(self.items())
        for key, value in items:
            if value == "":
                continue
            if key not in attrs:
                continue
            if key == "expires" and isinstance(value, int):
                append("%s=%s" % (self._reserved[key], _getdate(value)))
            elif key == "max-age" and isinstance(value, int):
                append("%s=%d" % (self._reserved[key], value))
            elif key == "comment" and isinstance(value, str):
                append("%s=%s" % (self._reserved[key], _quote(value)))
            elif key in self._flags:
                if value:
                    append(str(self._reserved[key]))
            else:
                append("%s=%s" % (self._reserved[key], value))

        # Return the result
        return _semispacejoin(result)

    __class_getitem__ = classmethod(types.GenericAlias)


#
# Pattern for finding cookie
#
# This used to be strict parsing based on the RFC2109 and RFC2068
# specifications.  I have since discovered that MSIE 3.0x doesn't
# follow the character rules outlined in those specs.  As a
# result, the parsing rules here are less strict.
#

_LegalKeyChars  = r"\w\d!#%&'~_`><@,:/\$\*\+\-\.\^\|\)\(\?\}\{\="
_LegalValueChars = _LegalKeyChars + r'\[\]'
_CookiePattern = re.compile(r"""
    \s*                            # Optional whitespace at start of cookie
    (?P<key>                       # Start of group 'key'
    [""" + _LegalKeyChars + r"""]+?   # Any word of at least one letter
    )                              # End of group 'key'
    (                              # Optional group: there may not be a value.
    \s*=\s*                          # Equal Sign
    (?P<val>                         # Start of group 'val'
    "(?:[^\\"]|\\.)*"                  # Any doublequoted string
    |                                  # or
    \w{3},\s[\w\d\s-]{9,11}\s[\d:]{8}\sGMT  # Special case for "expires" attr
    |                                  # or
    [""" + _LegalValueChars + r"""]*      # Any word or empty string
    )                                # End of group 'val'
    )?                             # End of optional value group
    \s*                            # Any number of spaces.
    (\s+|;|$)                      # Ending either at space, semicolon, or EOS.
    """, re.ASCII | re.VERBOSE)    # re.ASCII may be removed if safe.


# At long last, here is the cookie class.  Using this class is almost just like
# using a dictionary.  See this module's docstring for example usage.
#
class BaseCookie(dict):
    """A container class for a set of Morsels."""

    def value_decode(self, val):
        """real_value, coded_value = value_decode(STRING)
        Called prior to setting a cookie's value from the network
        representation.  The VALUE is the value read from HTTP
        header.
        Override this function to modify the behavior of cookies.
        """
        return val, val

    def value_encode(self, val):
        """real_value, coded_value = value_encode(VALUE)
        Called prior to setting a cookie's value from the dictionary
        representation.  The VALUE is the value being assigned.
        Override this function to modify the behavior of cookies.
        """
        strval = str(val)
        return strval, strval

    def __init__(self, input=None):
        if input:
            self.load(input)

    def __set(self, key, real_value, coded_value):
        """Private method for setting a cookie's value"""
        M = self.get(key, Morsel())
        M.set(key, real_value, coded_value)
        dict.__setitem__(self, key, M)

    def __setitem__(self, key, value):
        """Dictionary style assignment."""
        if isinstance(value, Morsel):
            # allow assignment of constructed Morsels (e.g. for pickling)
            dict.__setitem__(self, key, value)
        else:
            rval, cval = self.value_encode(value)
            self.__set(key, rval, cval)

    def output(self, attrs=None, header="Set-Cookie:", sep="\015\012"):
        """Return a string suitable for HTTP."""
        result = []
        items = sorted(self.items())
        for key, value in items:
            result.append(value.output(attrs, header))
        return sep.join(result)

    __str__ = output

    def __repr__(self):
        l = []
        items = sorted(self.items())
        for key, value in items:
            l.append('%s=%s' % (key, repr(value.value)))
        return '<%s: %s>' % (self.__class__.__name__, _spacejoin(l))

    def js_output(self, attrs=None):
        """Return a string suitable for JavaScript."""
        result = []
        items = sorted(self.items())
        for key, value in items:
            result.append(value.js_output(attrs))
        return _nulljoin(result)

    def load(self, rawdata):
        """Load cookies from a string (presumably HTTP_COOKIE) or
        from a dictionary.  Loading cookies from a dictionary 'd'
        is equivalent to calling:
            map(Cookie.__setitem__, d.keys(), d.values())
        """
        if isinstance(rawdata, str):
            self.__parse_string(rawdata)
        else:
            # self.update() wouldn't call our custom __setitem__
            for key, value in rawdata.items():
                self[key] = value
        return

    def __parse_string(self, str, patt=_CookiePattern):
        i = 0                 # Our starting point
        n = len(str)          # Length of string
        parsed_items = []     # Parsed (type, key, value) triples
        morsel_seen = False   # A key=value pair was previously encountered

        TYPE_ATTRIBUTE = 1
        TYPE_KEYVALUE = 2

        # We first parse the whole cookie string and reject it if it's
        # syntactically invalid (this helps avoid some classes of injection
        # attacks).
        while 0 <= i < n:
            # Start looking for a cookie
            match = patt.match(str, i)
            if not match:
                # No more cookies
                break

            key, value = match.group("key"), match.group("val")
            i = match.end(0)

            if key[0] == "$":
                if not morsel_seen:
                    # We ignore attributes which pertain to the cookie
                    # mechanism as a whole, such as "$Version".
                    # See RFC 2965. (Does anyone care?)
                    continue
                parsed_items.append((TYPE_ATTRIBUTE, key[1:], value))
            elif key.lower() in Morsel._reserved:
                if not morsel_seen:
                    # Invalid cookie string
                    return
                if value is None:
                    if key.lower() in Morsel._flags:
                        parsed_items.append((TYPE_ATTRIBUTE, key, True))
                    else:
                        # Invalid cookie string
                        return
                else:
                    parsed_items.append((TYPE_ATTRIBUTE, key, _unquote(value)))
            elif value is not None:
                parsed_items.append((TYPE_KEYVALUE, key, self.value_decode(value)))
                morsel_seen = True
            else:
                # Invalid cookie string
                return

        # The cookie string is valid, apply it.
        M = None         # current morsel
        for tp, key, value in parsed_items:
            if tp == TYPE_ATTRIBUTE:
                assert M is not None
                M[key] = value
            else:
                assert tp == TYPE_KEYVALUE
                rval, cval = value
                self.__set(key, rval, cval)
                M = self[key]


class SimpleCookie(BaseCookie):
    """
    SimpleCookie supports strings as cookie values.  When setting
    the value using the dictionary assignment notation, SimpleCookie
    calls the builtin str() to convert the value to a string.  Values
    received from HTTP are kept as strings.
    """
    def value_decode(self, val):
        return _unquote(val), val

    def value_encode(self, val):
        strval = str(val)
        return strval, _quote(strval)


~~~

#### 3. view

~~~
{
 "path": "/testbed/test/test_cookies.py",
 "start": 243
}
~~~

**Result 3**

~~~
/testbed/test/test_cookies.py, lines 243-285 of 285
243	    def test_lenient_parsing(self):
244	        self._run_tests(
245	            (
246	                "Ignore and try to skip invalid cookies",
247	                'chips={"ahoy;": 1}; vienna="finger;"',
248	                {"vienna": "finger;"},
249	            ),
250	            (
251	                "Ignore cookies without a name",
252	                "a=b; unnamed; c=d",
253	                {"a": "b", "c": "d"},
254	            ),
255	            (
256	                "Ignore '\"' cookie without name",
257	                'a=b; "; c=d',
258	                {"a": "b", "c": "d"},
259	            ),
260	            (
261	                "Skip all space separated values",
262	                "x a=b c=d x; e=f",
263	                {"a": "b", "c": "d", "e": "f"},
264	            ),
265	            (
266	                "Skip all space separated values",
267	                'x a=b; data={"complex": "json", "with": "key=value"}; x c=d x',
268	                {"a": "b", "c": "d"},
269	            ),
270	            (
271	                "Expect quote mending",
272	                'a=b; invalid="; c=d',
273	                {"a": "b", "c": "d"},
274	            ),
275	            (
276	                "Reset morsel after invalid to not capture attributes",
277	                "a=b; invalid; Version=1; c=d",
278	                {"a": "b", "c": "d"},
279	            ),
280	            (
281	                "Continue after non-flag attribute without value",
282	                "a=b; path; Version=1; c=d",
283	                {"a": "b", "c": "d"},
284	            ),
285	        )
~~~

#### 4. bash

~~~
cd /testbed; grep -n "_calc_cookies" -A8 yt_dlp/YoutubeDL.py; sed -n 1080,1100p yt_dlp/cookies.py; grep -rn "_get_cookies(" yt_dlp | head -40
~~~

**Result 4**

~~~
exit code 0, 0.2s
2326:        cookies = self._calc_cookies(info_dict['url'])
2327-        if cookies:
2328-            res['Cookie'] = cookies
2329-
2330-        if 'X-Forwarded-For' not in res:
2331-            x_forwarded_for_ip = info_dict.get('__x_forwarded_for_ip')
2332-            if x_forwarded_for_ip:
2333-                res['X-Forwarded-For'] = x_forwarded_for_ip
2334-
--
2337:    def _calc_cookies(self, url):
2338-        pr = sanitized_Request(url)
2339-        self.cookiejar.add_cookie_header(pr)
2340-        return pr.get_header('Cookie')
2341-
2342-    def _sort_thumbnails(self, thumbnails):
2343-        thumbnails.sort(key=lambda t: (
2344-            t.get('preference') if t.get('preference') is not None else -1,
2345-            t.get('width') if t.get('width') is not None else -1,
                    value, _ = self.value_decode(value)

                morsel[key] = value

            elif value is not None:
                morsel = self.get(key, http.cookies.Morsel())
                real_value, coded_value = self.value_decode(value)
                morsel.set(key, real_value, coded_value)
                self[key] = morsel

            else:
                morsel = None
yt_dlp/extractor/viewlift.py:37:        cookies = self._get_cookies(url)
yt_dlp/extractor/dplay.py:24:        st = self._get_cookies(disco_base).get('st')
yt_dlp/extractor/dplay.py:36:            if not self._get_cookies(disco_base).get('st'):
yt_dlp/extractor/rokfin.py:210:            - set(self._get_cookies(self._AUTH_BASE)))
yt_dlp/extractor/fujitv.py:44:        token = self._get_cookies(url).get('CT')
yt_dlp/extractor/funimation.py:29:        region_cookie = self._get_cookies('https://www.funimation.com').get('region')
yt_dlp/extractor/discovery.py:65:        cookies = self._get_cookies(url)
yt_dlp/extractor/gaia.py:53:        auth = self._get_cookies('https://www.gaia.com/').get('auth')
yt_dlp/extractor/medici.py:39:                'X-CSRFToken': self._get_cookies(url)['csrftoken'].value,
yt_dlp/extractor/twitch.py:143:        gql_auth = self._get_cookies('https://gql.twitch.tv').get('auth-token')
yt_dlp/extractor/instagram.py:399:        if self._get_cookies(url).get('sessionid'):
yt_dlp/extractor/instagram.py:411:        csrf_token = self._get_cookies('https://www.instagram.com').get('csrftoken')
yt_dlp/extractor/canvas.py:292:                    '_csrf': self._get_cookies('https://login.vrt.be').get('OIDCXSRF').value,
yt_dlp/extractor/fc2.py:204:            'Cookie': str(self._get_cookies('https://live.fc2.com/'))[12:],
yt_dlp/extractor/iqiyi.py:560:        cookie = self._get_cookies('https://iq.com/').get(name)
yt_dlp/extractor/hotstar.py:162:        cookies = self._get_cookies(url)  # Cookies before any request
yt_dlp/extractor/common.py:3643:    def _get_cookies(self, url):
yt_dlp/extractor/curiositystream.py:23:            auth_cookie = self._get_cookies('https://curiositystream.com').get('auth_token')
yt_dlp/extractor/openrec.py:40:            cookies = self._get_cookies('https://www.openrec.tv/')
yt_dlp/extractor/mailru.py:145:        video_key = self._get_cookies('https://my.mail.ru').get('video_key')
yt_dlp/extractor/archiveorg.py:300:            is_logged_in = bool(self._get_cookies('https://archive.org').get('logged-in-sig'))
yt_dlp/extractor/tennistv.py:107:        cookies = self._get_cookies('https://www.tennistv.com/')
yt_dlp/extractor/redbee.py:232:        if self._get_cookies(self._LOGIN_URL).get(self._LOGIN_COOKIE_ID):
yt_dlp/extractor/redbee.py:255:        login_token = self._get_cookies(url).get(self._LOGIN_COOKIE_ID)
yt_dlp/extractor/redbee.py:259:        session_jwt = try_call(lambda: self._get_cookies(url)['rtbf_jwt'].value) or self._download_json(
yt_dlp/extractor/sevenplus.py:45:        cookies = self._get_cookies('https://7plus.com.au')
yt_dlp/extractor/tiktok.py:48:        webpage_cookies = self._get_cookies(self._WEBPAGE_HOST)
yt_dlp/extractor/tiktok.py:232:        auth_cookie = self._get_cookies(self._WEBPAGE_HOST).get('sid_tt')
yt_dlp/extractor/tiktok.py:594:        verifyfp_cookie = self._get_cookies('https://www.tiktok.com').get('s_v_web_id')
yt_dlp/extractor/dailymotion.py:30:        return self._get_cookies('https://www.dailymotion.com/')
yt_dlp/extractor/linkedin.py:67:        if not self._get_cookies(api_url).get('JSESSIONID'):
yt_dlp/extractor/linkedin.py:71:                'Csrf-Token': self._get_cookies(api_url)['JSESSIONID'].value,
yt_dlp/extractor/twitter.py:90:        token = self._get_cookies(self._API_BASE).get('ct0')
yt_dlp/extractor/nebula.py:57:        nebula_cookies = self._get_cookies('https://nebula.app')
yt_dlp/extractor/youtube.py:415:        cookies = self._get_cookies('https://www.youtube.com/')
yt_dlp/extractor/youtube.py:430:        cookies = self._get_cookies('https://www.youtube.com/')
yt_dlp/extractor/youtube.py:494:            yt_cookies = self._get_cookies('https://www.youtube.com')
yt_dlp/extractor/espn.py:342:            cookie = self._get_cookies(url).get('ESPN-ONESITE.WEB-PROD.token')
yt_dlp/extractor/minds.py:17:        token = self._get_cookies(api_url).get('XSRF-TOKEN')
yt_dlp/extractor/crunchyroll.py:57:        if self._get_cookies(self._LOGIN_URL).get('etp_rt'):

~~~

#### 5. edit

~~~
{
 "path": "/testbed/test/test_cookies.py",
 "old": "                \"a=b; path; Version=1; c=d\",\n                {\"a\": \"b\", \"c\": \"d\"},\n            ),\n        )",
 "new": "                \"a=b; path; Version=1; c=d\",\n                {\"a\": \"b\", \"c\": \"d\"},\n            ),\n            # https://github.com/yt-dlp/yt-dlp/issues/5186\n            (\n                \"Skip values with spaces that look like an invalid key\",\n                \"OptanonControl=ccc=DE&otvers=6.26.0&reg=gdpr&pctm=Tue Dec 07 2021 11:41:12 GMT+0100 \"\n                \"(Central European Standard Time)&vers=3.0.3; etp_rt=token\",\n                {\"OptanonControl\": \"ccc=DE&otvers=6.26.0&reg=gdpr&pctm=Tue\", \"etp_rt\": \"token\"},\n            ),\n            (\n                \"Allow parentheses in values\",\n                \"OptanonConsent=isIABGlobal=false&datestamp=Fri+Dec+10+2021+02%3A20%3A35+GMT%2B0100+\"\n                \"(Central+European+Standard+Time)&version=6.26.0; etp_rt=token\",\n                {\n                    \"OptanonConsent\": \"isIABGlobal=false&datestamp=Fri+Dec+10+2021+02%3A20%3A35+GMT%2B0100+\"\n                                      \"(Central+European+Standard+Time)&version=6.26.0\",\n                    \"etp_rt\": \"token\",\n                },\n            ),\n            *((\n                f\"Invalid key {key!r} should not result in an error\",\n                f\"Key=Value; {key}=Value; Another=Value\",\n                {\"Key\": \"Value\", \"Another\": \"Value\"},\n            ) for key in (\n                \"[Invalid]\", \"(Invalid)\", \"{Invalid}\", \"<Invalid>\", \"Inva,lid\", \"Inva/lid\", \"Inva?lid\", \"Inva@lid\")),\n            (\n                \"Reset morsel after invalid key to not capture attributes\",\n                \"a=b; (invalid)=x; Version=1; Secure; c=d\",\n                {\"a\": \"b\", \"c\": \"d\"},\n            ),\n            (\n                \"Reset morsel after invalid `$` attribute to not capture attributes\",\n                \"a=b; $invalid; $Version=1; c=d\",\n                {\"a\": \"b\", \"c\": \"d\"},\n            ),\n            (\n                \"Reset morsel after invalid `$` attribute with value\",\n                \"a=b; $invalid=x; Version=1; $=x; c=d\",\n                {\"a\": \"b\", \"c\": \"d\"},\n            ),\n            (\n                \"Allow cookie attributes with `$` prefix\",\n                'Customer=\"WILE_E_COYOTE\"; $Version=1; $Secure; $Path=\"/acme\"',\n                {\"Customer\": (\"WILE_E_COYOTE\", {\"version\": \"1\", \"secure\": True, \"path\": \"/acme\"})},\n            ),\n            (\n                \"Ignore `$` attributes before the first cookie\",\n                \"$Version=1; a=b; $Path=/\",\n                {\"a\": (\"b\", {\"path\": \"/\"})},\n            ),\n            (\n                \"Only invalid keys\",\n                \"(invalid)=x\",\n                {},\n            ),\n        )"
}
~~~

**Result 5**

~~~
Edited /testbed/test/test_cookies.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. bash

~~~
cd /testbed; python -m pytest -q test/test_cookies.py 2>&1 | tail -30
python - <<'E'
from yt_dlp.cookies import LenientSimpleCookie as L
for s in ["a=b; $invalid; $Version=1; c=d",'C="W"; $Version=1; $Secure; $Path="/acme"',"K=V; (I)=V","K=V; [I]=V","$Version=1; a=b; $Path=/","(Central European Standard Time)&vers=3.0.3; etp_rt=token"]:
    try: print(s, [m.OutputString() for m in L(s).values()])
    except Exception as e: print(s, repr(e))
E
~~~

**Result 6**

~~~
exit code 0, 1.0s
                "Only invalid keys",
                "(invalid)=x",
                {},
            ),
        )

test/test_cookies.py:244:
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _
test/test_cookies.py:146: in _run_tests
    cookie = LenientSimpleCookie(raw_cookie)
/usr/local/lib/python3.10/http/cookies.py:465: in __init__
    self.load(input)
yt_dlp/cookies.py:1087: in load
    morsel.set(key, real_value, coded_value)
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _

self = <Morsel: None=None>, key = 'Time)&vers', val = '3.0.3'
coded_val = '3.0.3'

    def set(self, key, val, coded_val):
        if key.lower() in self._reserved:
            raise CookieError('Attempt to set a reserved key %r' % (key,))
        if not _is_legal_key(key):
>           raise CookieError('Illegal key %r' % (key,))
E           http.cookies.CookieError: Illegal key 'Time)&vers'

/usr/local/lib/python3.10/http/cookies.py:335: CookieError
=========================== short test summary info ============================
FAILED test/test_cookies.py::TestLenientSimpleCookie::test_lenient_parsing - ...
========================= 1 failed, 10 passed in 0.32s =========================
a=b; $invalid; $Version=1; c=d CookieError("Invalid attribute 'invalid'")
C="W"; $Version=1; $Secure; $Path="/acme" ['C="W"; Path=True; Secure; Version=True']
K=V; (I)=V CookieError("Illegal key '(I)'")
K=V; [I]=V ['K=V']
$Version=1; a=b; $Path=/ ['a=b; Path=True']
(Central European Standard Time)&vers=3.0.3; etp_rt=token CookieError("Illegal key 'Time)&vers'")

~~~

**Assistant**

~~~
The issue's error reproduces, and the sibling `$attribute` branch raises the same `CookieError`. It also drops attribute values, storing `Path=True`. I'll fix both.
~~~

#### 7. edit

~~~
{
 "path": "/testbed/yt_dlp/cookies.py",
 "old": "            if key[0] == \"$\":\n                if morsel is not None:\n                    morsel[key[1:]] = True\n                continue\n\n            lower_key",
 "new": "            is_attribute = key.startswith(\"$\")\n            if is_attribute:\n                key = key[1:]\n\n            lower_key"
}
~~~

**Result 7**

~~~
Edited /testbed/yt_dlp/cookies.py (1 replacement(s)).
~~~

#### 8. edit

~~~
{
 "path": "/testbed/yt_dlp/cookies.py",
 "old": "            elif value is not None:\n                morsel = self.get(key, http.cookies.Morsel())\n                real_value, coded_value = self.value_decode(value)\n                morsel.set(key, real_value, coded_value)\n                self[key] = morsel",
 "new": "            elif is_attribute:\n                # Unknown attribute\n                morsel = None\n\n            elif value is not None:\n                morsel = self.get(key, http.cookies.Morsel())\n                real_value, coded_value = self.value_decode(value)\n                try:\n                    morsel.set(key, real_value, coded_value)\n                except http.cookies.CookieError:\n                    # The key pattern accepts more than `Morsel` does; skip such cookies\n                    morsel = None\n                    continue\n                self[key] = morsel"
}
~~~

**Result 8**

~~~
Edited /testbed/yt_dlp/cookies.py (1 replacement(s)).
~~~

#### 9. bash

~~~
cd /testbed; python -m pytest -q test/test_cookies.py test/test_YoutubeDLCookieJar.py test/test_InfoExtractor.py test/test_YoutubeDL.py 2>&1 | tail -30; python -m flake8 yt_dlp/cookies.py test/test_cookies.py; git diff yt_dlp
python - <<'E'
import tempfile
from yt_dlp import YoutubeDL
f=tempfile.NamedTemporaryFile('w',suffix='.txt',delete=False)
f.write("# Netscape HTTP Cookie File\n\n.beta.crunchyroll.com\tTRUE\t/\tFALSE\t4070409674\tOptanonControl\tccc=DE&otvers=6.26.0&reg=gdpr&pctm=Tue Dec 07 2021 11:41:12 GMT+0100 (Central European Standard Time)&vers=3.0.3\n.crunchyroll.com\tTRUE\t/\tFALSE\t4070409674\tetp_rt\ttok\n");f.close()
y=YoutubeDL({'cookiefile':f.name})
print(y.get_info_extractor('CrunchyrollBeta')._get_cookies('https://beta.crunchyroll.com/'))
E
~~~

**Result 9**

~~~
exit code 0, 4.4s
============================= test session starts ==============================
platform linux -- Python 3.10.18, pytest-8.4.1, pluggy-1.6.0
rootdir: /testbed
configfile: setup.cfg
plugins: json-report-1.5.0, metadata-3.1.1
collected 51 items

test/test_cookies.py ...........                                         [ 21%]
test/test_YoutubeDLCookieJar.py ...                                      [ 27%]
test/test_InfoExtractor.py ..............                                [ 54%]
test/test_YoutubeDL.py .......................                           [100%]

============================== 51 passed in 3.41s ==============================
/usr/local/bin/python: No module named flake8
diff --git a/yt_dlp/cookies.py b/yt_dlp/cookies.py
index 3032d0712..86a35cd99 100644
--- a/yt_dlp/cookies.py
+++ b/yt_dlp/cookies.py
@@ -1061,10 +1061,9 @@ def load(self, data):

             key, value = match.group("key", "val")

-            if key[0] == "$":
-                if morsel is not None:
-                    morsel[key[1:]] = True
-                continue
+            is_attribute = key.startswith("$")
+            if is_attribute:
+                key = key[1:]

             lower_key = key.lower()
             if lower_key in self._RESERVED:
@@ -1081,10 +1080,19 @@ def load(self, data):

                 morsel[key] = value

+            elif is_attribute:
+                # Unknown attribute
+                morsel = None
+
             elif value is not None:
                 morsel = self.get(key, http.cookies.Morsel())
                 real_value, coded_value = self.value_decode(value)
-                morsel.set(key, real_value, coded_value)
+                try:
+                    morsel.set(key, real_value, coded_value)
+                except http.cookies.CookieError:
+                    # The key pattern accepts more than `Morsel` does; skip such cookies
+                    morsel = None
+                    continue
                 self[key] = morsel

             else:
Set-Cookie: OptanonControl=ccc=DE&otvers=6.26.0&reg=gdpr&pctm=Tue
Set-Cookie: etp_rt=tok

~~~

**Assistant**

~~~
Crunchyroll downloads should no longer break on those Optanon cookies. With the issue's `OptanonControl` cookie in a cookies file, the Crunchyroll extractor now reads its cookies without an error and still finds `etp_rt`. I couldn't test an actual download, as there is no network here.

**Cause:** the value of `OptanonControl` contains spaces, so `LenientSimpleCookie` read a later piece of it (`Time)&vers=3.0.3`) as a separate cookie. Python's cookie class rejects that name, and the error stopped the whole extraction.

**Fix, in `yt_dlp/cookies.py`:**
- **Invalid names:** a cookie whose name Python rejects is now skipped, and parsing carries on with the next one. Attributes that follow a skipped cookie are not attached to the one before it.
- **`$`-prefixed attributes:** these could trigger the same crash (for example `a=b; $invalid`). They now follow the same rules as normal attributes, so unknown ones are ignored. `$Path=/acme` also keeps its value, where before it was stored as `True`.

**Unchanged behaviour:** an unquoted value with spaces is still cut at the first space, so `OptanonControl` itself is read as `ccc=DE&…&pctm=Tue`.

**Tests:** I added cases to `test/test_cookies.py` for the issue's cookies, other invalid names and the `$` attributes. They pass, as do the existing cookie, cookie jar, `InfoExtractor` and `YoutubeDL` tests. `flake8` isn't installed here, so I didn't run a lint check.
~~~

Session completed.
