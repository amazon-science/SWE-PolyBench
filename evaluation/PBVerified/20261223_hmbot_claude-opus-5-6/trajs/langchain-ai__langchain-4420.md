# langchain-ai__langchain-4420

Local evaluation result: resolved.

Submitted patch SHA-256: `e9fd4533930cbdf87a3d05188363067da4359cc574d88bec3400db514706a0a7`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; cat langchain/document_loaders/whatsapp_chat.py; grep -ril whatsapp . --include=* --exclude-dir=.git | head -30; git log --oneline -- langchain/document_loaders/whatsapp_chat.py; ls tests/integration_tests/document_loaders tests/unit_tests/document_loader* tests/integration_tests/examples
~~~

**Result 1**

~~~
exit code 0, 0.2s
f2150285 Fix nested runs example ID (#4413)
e4ca511e Delete comment (#4412)
9fafe7b2 fix: remove unnecessary line of code (#4408)
import re
from pathlib import Path
from typing import List

from langchain.docstore.document import Document
from langchain.document_loaders.base import BaseLoader


def concatenate_rows(date: str, sender: str, text: str) -> str:
    """Combine message information in a readable format ready to be used."""
    return f"{sender} on {date}: {text}\n\n"


class WhatsAppChatLoader(BaseLoader):
    """Loader that loads WhatsApp messages text file."""

    def __init__(self, path: str):
        """Initialize with path."""
        self.file_path = path

    def load(self) -> List[Document]:
        """Load documents."""
        p = Path(self.file_path)
        text_content = ""

        with open(p, encoding="utf8") as f:
            lines = f.readlines()

        message_line_regex = r"""
            \[?
            (
                \d{1,2}
                [\/.]
                \d{1,2}
                [\/.]
                \d{2,4}
                ,\s
                \d{1,2}
                :\d{2}
                (?:
                    :\d{2}
                )?
                (?:[ _](?:AM|PM))?
            )
            \]?
            [\s-]*
            ([\w\s]+)
            [:]+
            \s
            (.+)
        """
        for line in lines:
            result = re.match(message_line_regex, line.strip(), flags=re.VERBOSE)
            if result:
                date, sender, text = result.groups()
                text_content += concatenate_rows(date, sender, text)

        metadata = {"source": str(p)}

        return [Document(page_content=text_content, metadata=metadata)]
./docs/modules/indexes/document_loaders/examples/whatsapp_chat.ipynb
./tests/integration_tests/document_loaders/test_whatsapp_chat.py
./langchain/document_loaders/__init__.py
./langchain/document_loaders/whatsapp_chat.py
2a3c5f83 Update WhatsAppChatLoader regex to handle multiple date-time formats (#4186)
7688bf91 WhatsApp document loader - update regex (#2776)
60c837c5 Fix WhatsAppChatLoader regex pattern for 24 hour time format (#2458)
d5825bd3 Harrison/whatsapp loader (#2085)
tests/integration_tests/document_loaders:
__init__.py
parsers
test_arxiv.py
test_bigquery.py
test_bilibili.py
test_blockchain.py
test_bshtml.py
test_confluence.py
test_dataframe.py
test_duckdb.py
test_email.py
test_facebook_chat.py
test_figma.py
test_gitbook.py
test_ifixit.py
test_json_loader.py
test_modern_treasury.py
test_pdf.py
test_python.py
test_sitemap.py
test_slack.py
test_spreedly.py
test_stripe.py
test_telegram.py
test_url.py
test_url_playwright.py
test_whatsapp_chat.py

tests/integration_tests/examples:
default-encoding.py
example-utf8.html
example.html
example.json
facebook_chat.json
hello.msg
hello.pdf
layout-parser-paper.pdf
non-utf8-encoding.py
slack_export.zip
telegram.json
whatsapp_chat.txt

tests/unit_tests/document_loader:
__init__.py
blob_loaders
parsers
test_base.py
test_csv_loader.py
test_youtube.py

~~~

#### 2. bash

~~~
cd /testbed; cat docs/modules/indexes/document_loaders/examples/whatsapp_chat.ipynb; find . -iname '*whatsapp*' -not -path './.git/*' | xargs ls -la; cat tests/integration_tests/document_loaders/test_facebook_chat.py tests/integration_tests/document_loaders/test_telegram.py; python -c 'import langchain; print(langchain.__file__)'
~~~

**Result 2**

~~~
exit code 0, 4.2s
{
 "cells": [
  {
   "cell_type": "markdown",
   "metadata": {},
   "source": [
    "### WhatsApp Chat\n",
    "\n",
    ">[WhatsApp](https://www.whatsapp.com/) (also called `WhatsApp Messenger`) is a freeware, cross-platform, centralized instant messaging (IM) and voice-over-IP (VoIP) service. It allows users to send text and voice messages, make voice and video calls, and share images, documents, user locations, and other content.\n",
    "\n",
    "This notebook covers how to load data from the `WhatsApp Chats` into a format that can be ingested into LangChain."
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 1,
   "metadata": {},
   "outputs": [],
   "source": [
    "from langchain.document_loaders import WhatsAppChatLoader"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 2,
   "metadata": {},
   "outputs": [],
   "source": [
    "loader = WhatsAppChatLoader(\"example_data/whatsapp_chat.txt\")"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "metadata": {},
   "outputs": [],
   "source": [
    "loader.load()"
   ]
  }
 ],
 "metadata": {
  "kernelspec": {
   "display_name": "Python 3 (ipykernel)",
   "language": "python",
   "name": "python3"
  },
  "language_info": {
   "codemirror_mode": {
    "name": "ipython",
    "version": 3
   },
   "file_extension": ".py",
   "mimetype": "text/x-python",
   "name": "python",
   "nbconvert_exporter": "python",
   "pygments_lexer": "ipython3",
   "version": "3.10.6"
  },
  "vscode": {
   "interpreter": {
    "hash": "384707f4965e853a82006e90614c2e1a578ea1f6eb0ee07a1dd78a657d37dd67"
   }
  }
 },
 "nbformat": 4,
 "nbformat_minor": 4
}
-rw-rw-r-- 1 root root  741 Aug 25  2025 ./docs/modules/indexes/document_loaders/examples/example_data/whatsapp_chat.txt
-rw-rw-r-- 1 root root 1647 Aug 25  2025 ./docs/modules/indexes/document_loaders/examples/whatsapp_chat.ipynb
-rw-rw-r-- 1 root root 1605 Aug 25  2025 ./langchain/document_loaders/whatsapp_chat.py
-rw-rw-r-- 1 root root  677 Aug 25  2025 ./tests/integration_tests/document_loaders/test_whatsapp_chat.py
-rw-rw-r-- 1 root root  175 Aug 25  2025 ./tests/integration_tests/examples/whatsapp_chat.txt
from pathlib import Path

from langchain.document_loaders import FacebookChatLoader


def test_facebook_chat_loader() -> None:
    """Test FacebookChatLoader."""
    file_path = Path(__file__).parent.parent / "examples/facebook_chat.json"
    loader = FacebookChatLoader(str(file_path))
    docs = loader.load()

    assert len(docs) == 1
    assert docs[0].metadata["source"] == str(file_path)
    assert docs[0].page_content == (
        "User 2 on 2023-02-05 13:46:11: Bye!\n\n"
        "User 1 on 2023-02-05 13:43:55: Oh no worries! Bye\n\n"
        "User 2 on 2023-02-05 13:24:37: No Im sorry it was my mistake, "
        "the blue one is not for sale\n\n"
        "User 1 on 2023-02-05 13:05:40: I thought you were selling the blue one!\n\n"
        "User 1 on 2023-02-05 13:05:09: Im not interested in this bag. "
        "Im interested in the blue one!\n\n"
        "User 2 on 2023-02-05 13:04:28: Here is $129\n\n"
        "User 2 on 2023-02-05 13:04:05: Online is at least $100\n\n"
        "User 1 on 2023-02-05 12:59:59: How much do you want?\n\n"
        "User 2 on 2023-02-05 08:17:56: Goodmorning! $50 is too low.\n\n"
        "User 1 on 2023-02-05 00:17:02: Hi! Im interested in your bag. "
        "Im offering $50. Let me know if you are interested. Thanks!\n\n"
    )
from pathlib import Path

from langchain.document_loaders import TelegramChatLoader


def test_telegram_chat_loader() -> None:
    """Test TelegramChatLoader."""
    file_path = Path(__file__).parent.parent / "examples/telegram.json"
    loader = TelegramChatLoader(str(file_path))
    docs = loader.load()

    assert len(docs) == 1
    assert docs[0].metadata["source"] == str(file_path)
    assert docs[0].page_content == (
        "Henry on 2020-01-01T00:00:02: It's 2020...\n\n"
        "Henry on 2020-01-01T00:00:04: Fireworks!\n\n"
        "Grace ðŸ§¤ ðŸ\x8d’ on 2020-01-01T00:00:05: You're a minute late!\n\n"
    )
/testbed/langchain/__init__.py

~~~

#### 3. bash

~~~
cd /testbed; cat tests/integration_tests/document_loaders/test_whatsapp_chat.py; cat -A tests/integration_tests/examples/whatsapp_chat.txt; echo; cat -A docs/modules/indexes/document_loaders/examples/example_data/whatsapp_chat.txt; git log -p -3 --format='%h %s%n%b' -- langchain/document_loaders/whatsapp_chat.py tests/integration_tests/document_loaders/test_whatsapp_chat.py tests/integration_tests/examples/whatsapp_chat.txt; python -m pytest -q tests/integration_tests/document_loaders/test_whatsapp_chat.py 2>&1 | tail -5
cat > /tmp/t.py <<'E'
import sys
from langchain.document_loaders import WhatsAppChatLoader
for s in ["[11/8/21, 9:41:32 AM] User name: Message text","[11/8/21, 9:41:32\u202fAM] User name: Message text","\u200e[11/8/21, 9:41:32 AM] User name: \u200eimage omitted","[11/8/21, 9:41:32 AM] ~\u202fUser-n. O'x: Message: text"]:
    open('/tmp/c.txt','w').write(s); print(repr(s), WhatsAppChatLoader('/tmp/c.txt').load())
E
python /tmp/t.py
~~~

**Result 3**

~~~
exit code 0, 6.4s
from pathlib import Path

from langchain.document_loaders import WhatsAppChatLoader


def test_whatsapp_chat_loader() -> None:
    """Test WhatsAppChatLoader."""
    file_path = Path(__file__).parent.parent / "examples" / "whatsapp_chat.txt"
    loader = WhatsAppChatLoader(str(file_path))
    docs = loader.load()

    assert len(docs) == 1
    assert docs[0].metadata["source"] == str(file_path)
    assert docs[0].page_content == (
        "James on 05.05.23, 15:48:11: Hi here\n\n"
        "User name on 11/8/21, 9:41:32 AM: Message 123\n\n"
        "User 2 on 1/23/23, 3:19 AM: Bye!\n\n"
        "User 1 on 1/23/23, 3:22_AM: And let me know if anything changes\n\n"
    )
[05.05.23, 15:48:11] James: Hi here$
[11/8/21, 9:41:32 AM] User name: Message 123$
1/23/23, 3:19 AM - User 2: Bye!$
1/23/23, 3:22_AM - User 1: And let me know if anything changes
1/22/23, 6:30 PM - User 1: Hi! Im interested in your bag. Im offering $50. Let me know if you are interested. Thanks!$
1/22/23, 8:24 PM - User 2: Goodmorning! $50 is too low.$
1/23/23, 2:59 AM - User 1: How much do you want?$
1/23/23, 3:00 AM - User 2: Online is at least $100$
1/23/23, 3:01 AM - User 2: Here is $129$
1/23/23, 3:01 AM - User 2: <Media omitted>$
1/23/23, 3:01 AM - User 1: Im not interested in this bag. Im interested in the blue one!$
1/23/23, 3:02 AM - User 1: I thought you were selling the blue one!$
1/23/23, 3:18 AM - User 2: No Im sorry it was my mistake, the blue one is not for sale$
1/23/23, 3:19 AM - User 1: Oh no worries! Bye$
1/23/23, 3:19 AM - User 2: Bye!$
1/23/23, 3:22_AM - User 1: And let me know if anything changes2a3c5f83 Update WhatsAppChatLoader regex to handle multiple date-time formats (#4186)
This PR updates the `message_line_regex` used by `WhatsAppChatLoader` to
support different date-time formats used in WhatsApp chat exports;
resolves #4153.

The new regex handles the following input formats:
```terminal
[05.05.23, 15:48:11] James: Hi here
[11/8/21, 9:41:32 AM] User name: Message 123
1/23/23, 3:19 AM - User 2: Bye!
1/23/23, 3:22_AM - User 1: And let me know if anything changes
```

Tests have been added to verify that the loader works correctly with all
formats.

diff --git a/langchain/document_loaders/whatsapp_chat.py b/langchain/document_loaders/whatsapp_chat.py
index 2bd1c04a..4cbac88c 100644
--- a/langchain/document_loaders/whatsapp_chat.py
+++ b/langchain/document_loaders/whatsapp_chat.py
@@ -26,16 +26,31 @@ class WhatsAppChatLoader(BaseLoader):
         with open(p, encoding="utf8") as f:
             lines = f.readlines()

-        message_line_regex = (
-            r"(\d{1,2}/\d{1,2}/\d{2,4}, "
-            r"\d{1,2}:\d{1,2}[ _]?(?:AM|PM)?) - "
-            r"(.*?): (.*)"
-        )
-        for line in lines:
-            result = re.match(
-                message_line_regex,
-                line.strip(),
+        message_line_regex = r"""
+            \[?
+            (
+                \d{1,2}
+                [\/.]
+                \d{1,2}
+                [\/.]
+                \d{2,4}
+                ,\s
+                \d{1,2}
+                :\d{2}
+                (?:
+                    :\d{2}
+                )?
+                (?:[ _](?:AM|PM))?
             )
+            \]?
+            [\s-]*
+            ([\w\s]+)
+            [:]+
+            \s
+            (.+)
+        """
+        for line in lines:
+            result = re.match(message_line_regex, line.strip(), flags=re.VERBOSE)
             if result:
                 date, sender, text = result.groups()
                 text_content += concatenate_rows(date, sender, text)
diff --git a/tests/integration_tests/document_loaders/test_whatsapp_chat.py b/tests/integration_tests/document_loaders/test_whatsapp_chat.py
new file mode 100644
index 00000000..788c4099
--- /dev/null
+++ b/tests/integration_tests/document_loaders/test_whatsapp_chat.py
@@ -0,0 +1,19 @@
+from pathlib import Path
+
+from langchain.document_loaders import WhatsAppChatLoader
+
+
+def test_whatsapp_chat_loader() -> None:
+    """Test WhatsAppChatLoader."""
+    file_path = Path(__file__).parent.parent / "examples" / "whatsapp_chat.txt"
+    loader = WhatsAppChatLoader(str(file_path))
+    docs = loader.load()
+
+    assert len(docs) == 1
+    assert docs[0].metadata["source"] == str(file_path)
+    assert docs[0].page_content == (
+        "James on 05.05.23, 15:48:11: Hi here\n\n"
+        "User name on 11/8/21, 9:41:32 AM: Message 123\n\n"
+        "User 2 on 1/23/23, 3:19 AM: Bye!\n\n"
+        "User 1 on 1/23/23, 3:22_AM: And let me know if anything changes\n\n"
+    )
diff --git a/tests/integration_tests/examples/whatsapp_chat.txt b/tests/integration_tests/examples/whatsapp_chat.txt
new file mode 100644
index 00000000..402df938
--- /dev/null
+++ b/tests/integration_tests/examples/whatsapp_chat.txt
@@ -0,0 +1,4 @@
+[05.05.23, 15:48:11] James: Hi here
+[11/8/21, 9:41:32 AM] User name: Message 123
+1/23/23, 3:19 AM - User 2: Bye!
+1/23/23, 3:22_AM - User 1: And let me know if anything changes
\ No newline at end of file
7688bf91 WhatsApp document loader - update regex (#2776)
I was testing out the WhatsApp Document loader, and noticed that
sometimes the date is of the following format (notice the additional
underscore):
```
3/24/23, 1:54_PM - +91 99999 99999 joined using this group's invite link
3/24/23, 6:29_PM - +91 99999 99999: When are we starting then?
```

Wierdly, the underscore is visible in Vim, but not on editors like
VSCode. I presume it is some unusual character/line terminator.
Nevertheless, I think handling this edge case will make the document
loader more robust.

diff --git a/langchain/document_loaders/whatsapp_chat.py b/langchain/document_loaders/whatsapp_chat.py
index bbe12a62..2bd1c04a 100644
--- a/langchain/document_loaders/whatsapp_chat.py
+++ b/langchain/document_loaders/whatsapp_chat.py
@@ -26,9 +26,14 @@ class WhatsAppChatLoader(BaseLoader):
         with open(p, encoding="utf8") as f:
             lines = f.readlines()

+        message_line_regex = (
+            r"(\d{1,2}/\d{1,2}/\d{2,4}, "
+            r"\d{1,2}:\d{1,2}[ _]?(?:AM|PM)?) - "
+            r"(.*?): (.*)"
+        )
         for line in lines:
             result = re.match(
-                r"(\d{1,2}/\d{1,2}/\d{2,4}, \d{1,2}:\d{1,2}(?: AM| PM)?) - (.*?): (.*)",
+                message_line_regex,
                 line.strip(),
             )
             if result:
60c837c5 Fix WhatsAppChatLoader regex pattern for 24 hour time format (#2458)
Fix for 24 hour time format bug. Now whatsapp regex is able to parse
either 12 or 24 hours time format.

Linked [issue](https://github.com/hwchase17/langchain/issues/2457).

diff --git a/langchain/document_loaders/whatsapp_chat.py b/langchain/document_loaders/whatsapp_chat.py
index e7eeeace..bbe12a62 100644
--- a/langchain/document_loaders/whatsapp_chat.py
+++ b/langchain/document_loaders/whatsapp_chat.py
@@ -28,7 +28,7 @@ class WhatsAppChatLoader(BaseLoader):

         for line in lines:
             result = re.match(
-                r"(\d{1,2}/\d{1,2}/\d{2,4}, \d{1,2}:\d{1,2} (?:AM|PM)) - (.*?): (.*)",
+                r"(\d{1,2}/\d{1,2}/\d{2,4}, \d{1,2}:\d{1,2}(?: AM| PM)?) - (.*?): (.*)",
                 line.strip(),
             )
             if result:
.                                                                        [100%]
============================= slowest 5 durations ==============================

(3 durations < 0.005s hidden.  Use -vv to show these durations.)
1 passed in 1.73s
'[11/8/21, 9:41:32 AM] User name: Message text' [Document(page_content='User name on 11/8/21, 9:41:32 AM: Message text\n\n', metadata={'source': '/tmp/c.txt'})]
'[11/8/21, 9:41:32\u202fAM] User name: Message text' [Document(page_content='', metadata={'source': '/tmp/c.txt'})]
'\u200e[11/8/21, 9:41:32 AM] User name: \u200eimage omitted' [Document(page_content='', metadata={'source': '/tmp/c.txt'})]
"[11/8/21, 9:41:32 AM] ~\u202fUser-n. O'x: Message: text" [Document(page_content='', metadata={'source': '/tmp/c.txt'})]

~~~

**Solver note**

~~~
The plain-space WhatsApp line case already parses, but exported lines with U+202F, a U+200E prefix, or special characters in sender names still fail, so I'm writing tests for those first.


~~~

#### 4. bash

~~~
cd /testbed; python - <<'E'
print("ok")
E
git status --short; which black ruff mypy
~~~

**Result 4**

~~~
exit code 1, 0.7s
ok
 D .dockerignore
 M Dockerfile

~~~

#### 5. edit

~~~
{
 "path": "/testbed/tests/integration_tests/document_loaders/test_whatsapp_chat.py",
 "old": "from pathlib import Path\n\nfrom langchain.document_loaders import WhatsAppChatLoader\n\n",
 "new": "from pathlib import Path\n\nimport pytest\n\nfrom langchain.document_loaders import WhatsAppChatLoader\n\n\n@pytest.mark.parametrize(\n    \"line, date, sender, text\",\n    [\n        # The example of the issue, with a plain space and as really exported.\n        (\n            \"[11/8/21, 9:41:32 AM] User name: Message text\",\n            \"11/8/21, 9:41:32 AM\",\n            \"User name\",\n            \"Message text\",\n        ),\n        (\n            \"[11/8/21, 9:41:32\\u202fAM] User name: Message text\",\n            \"11/8/21, 9:41:32\\u202fAM\",\n            \"User name\",\n            \"Message text\",\n        ),\n        (\"1/23/23, 3:19\\u202fPM - User 2: Bye!\", \"1/23/23, 3:19\\u202fPM\", \"User 2\", \"Bye!\"),\n        (\"1/23/23, 3:19\\xa0PM - User 2: Bye!\", \"1/23/23, 3:19\\xa0PM\", \"User 2\", \"Bye!\"),\n        # Lower case and dotted day periods, 24 hour clock.\n        (\"7/20/22, 11:32 am - User 2: Bye\", \"7/20/22, 11:32 am\", \"User 2\", \"Bye\"),\n        (\"7/20/22, 11:32 p.m. - User 2: Bye\", \"7/20/22, 11:32 p.m.\", \"User 2\", \"Bye\"),\n        (\"23/01/2023, 15:19 - User 2: Bye\", \"23/01/2023, 15:19\", \"User 2\", \"Bye\"),\n        # Year first and dashed dates.\n        (\"[2023/5/4, 16:13:23] User 2: Hi\", \"2023/5/4, 16:13:23\", \"User 2\", \"Hi\"),\n        (\"[2023-05-04, 16:13:23] User 2: Hi\", \"2023-05-04, 16:13:23\", \"User 2\", \"Hi\"),\n        # Left-to-right mark in front of attachments.\n        (\n            \"\\u200e[11/8/21, 9:41:32 AM] User name: image omitted\",\n            \"11/8/21, 9:41:32 AM\",\n            \"User name\",\n            \"image omitted\",\n        ),\n        # Senders that are not plain words.\n        (\"[1/24/21, 12:41:03 PM] ~ User 2: Hi\", \"1/24/21, 12:41:03 PM\", \"~ User 2\", \"Hi\"),\n        (\"3/24/23, 6:29_PM - +91 99999 99999: Hi\", \"3/24/23, 6:29_PM\", \"+91 99999 99999\", \"Hi\"),\n        (\"1/23/23, 3:19 AM - Anne-Marie O'Neil Jr.: Hi\", \"1/23/23, 3:19 AM\", \"Anne-Marie O'Neil Jr.\", \"Hi\"),\n        (\"1/23/23, 3:19 AM - Bob 🎉: Hi\", \"1/23/23, 3:19 AM\", \"Bob 🎉\", \"Hi\"),\n        # Colons in the message belong to the message.\n        (\"1/23/23, 3:19 AM - Bob: note: at 10:30\", \"1/23/23, 3:19 AM\", \"Bob\", \"note: at 10:30\"),\n    ],\n)\ndef test_whatsapp_chat_loader_formats(\n    tmp_path: Path, line: str, date: str, sender: str, text: str\n) -> None:\n    \"\"\"Test the line formats found in exported chats.\"\"\"\n    file_path = tmp_path / \"chat.txt\"\n    file_path.write_text(line + \"\\n\", encoding=\"utf8\")\n    docs = WhatsAppChatLoader(str(file_path)).load()\n\n    assert len(docs) == 1\n    assert docs[0].page_content == f\"{sender} on {date}: {text}\\n\\n\"\n\n\n@pytest.mark.parametrize(\n    \"content\",\n    [\n        \"\",\n        \"Just some text: without a date\\n\",\n        \"3/24/23, 1:54_PM - +91 99999 99999 joined using this group's invite link\\n\",\n    ],\n)\ndef test_whatsapp_chat_loader_skips_non_messages(tmp_path: Path, content: str) -> None:\n    \"\"\"Test that lines which are not messages are left out.\"\"\"\n    file_path = tmp_path / \"chat.txt\"\n    file_path.write_text(content, encoding=\"utf8\")\n    docs = WhatsAppChatLoader(str(file_path)).load()\n\n    assert len(docs) == 1\n    assert docs[0].page_content == \"\"\n\n"
}
~~~

#### 6. bash

~~~
cd /testbed; python -m pytest -q tests/integration_tests/document_loaders/test_whatsapp_chat.py 2>&1 | grep -E '^(FAILED|ERROR|E  )|passed|failed'
~~~

**Result 5**

~~~
Edited /testbed/tests/integration_tests/document_loaders/test_whatsapp_chat.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 6**

~~~
exit code 0, 3.2s
E       AssertionError: assert '' == 'User name on...sage text\n\n'
E
E         - User name on 11/8/21, 9:41:32 AM: Message text
E         -
E       AssertionError: assert '' == 'User 2 on 1/...fPM: Bye!\n\n'
E
E         - User 2 on 1/23/23, 3:19 PM: Bye!
E         -
E       AssertionError: assert '' == 'User 2 on 1/...0PM: Bye!\n\n'
E
E         - User 2 on 1/23/23, 3:19 PM: Bye!
E         -
E       AssertionError: assert '' == 'User 2 on 7/...2 am: Bye\n\n'
E
E         - User 2 on 7/20/22, 11:32 am: Bye
E         -
E       AssertionError: assert '' == 'User 2 on 7/...p.m.: Bye\n\n'
E
E         - User 2 on 7/20/22, 11:32 p.m.: Bye
E         -
E       AssertionError: assert '' == 'User 2 on 20...13:23: Hi\n\n'
E
E         - User 2 on 2023/5/4, 16:13:23: Hi
E         -
E       AssertionError: assert '' == 'User 2 on 20...13:23: Hi\n\n'
E
E         - User 2 on 2023-05-04, 16:13:23: Hi
E         -
E       AssertionError: assert '' == 'User name on...e omitted\n\n'
E
E         - User name on 11/8/21, 9:41:32 AM: image omitted
E         -
E       AssertionError: assert '' == '~ User 2 on ...03 PM: Hi\n\n'
E
E         - ~ User 2 on 1/24/21, 12:41:03 PM: Hi
E         -
E       AssertionError: assert '' == '+91 99999 99...29_PM: Hi\n\n'
E
E         - +91 99999 99999 on 3/24/23, 6:29_PM: Hi
E         -
E       assert '' == "Anne-Marie O...19 AM: Hi\n\n"
E
E         - Anne-Marie O'Neil Jr. on 1/23/23, 3:19 AM: Hi
E         -
E       AssertionError: assert '' == 'Bob 🎉 on 1/2...19 AM: Hi\n\n'
E
E         - Bob 🎉 on 1/23/23, 3:19 AM: Hi
E         -
FAILED tests/integration_tests/document_loaders/test_whatsapp_chat.py::test_whatsapp_chat_loader_formats[[11/8/21, 9:41:32\u202fAM] User name: Message text-11/8/21, 9:41:32\u202fAM-User name-Message text]
FAILED tests/integration_tests/document_loaders/test_whatsapp_chat.py::test_whatsapp_chat_loader_formats[1/23/23, 3:19\u202fPM - User 2: Bye!-1/23/23, 3:19\u202fPM-User 2-Bye!]
FAILED tests/integration_tests/document_loaders/test_whatsapp_chat.py::test_whatsapp_chat_loader_formats[1/23/23, 3:19\xa0PM - User 2: Bye!-1/23/23, 3:19\xa0PM-User 2-Bye!]
FAILED tests/integration_tests/document_loaders/test_whatsapp_chat.py::test_whatsapp_chat_loader_formats[7/20/22, 11:32 am - User 2: Bye-7/20/22, 11:32 am-User 2-Bye]
FAILED tests/integration_tests/document_loaders/test_whatsapp_chat.py::test_whatsapp_chat_loader_formats[7/20/22, 11:32 p.m. - User 2: Bye-7/20/22, 11:32 p.m.-User 2-Bye]
FAILED tests/integration_tests/document_loaders/test_whatsapp_chat.py::test_whatsapp_chat_loader_formats[[2023/5/4, 16:13:23] User 2: Hi-2023/5/4, 16:13:23-User 2-Hi]
FAILED tests/integration_tests/document_loaders/test_whatsapp_chat.py::test_whatsapp_chat_loader_formats[[2023-05-04, 16:13:23] User 2: Hi-2023-05-04, 16:13:23-User 2-Hi]
FAILED tests/integration_tests/document_loaders/test_whatsapp_chat.py::test_whatsapp_chat_loader_formats[\u200e[11/8/21, 9:41:32 AM] User name: image omitted-11/8/21, 9:41:32 AM-User name-image omitted]
FAILED tests/integration_tests/document_loaders/test_whatsapp_chat.py::test_whatsapp_chat_loader_formats[[1/24/21, 12:41:03 PM] ~ User 2: Hi-1/24/21, 12:41:03 PM-~ User 2-Hi]
FAILED tests/integration_tests/document_loaders/test_whatsapp_chat.py::test_whatsapp_chat_loader_formats[3/24/23, 6:29_PM - +91 99999 99999: Hi-3/24/23, 6:29_PM-+91 99999 99999-Hi]
FAILED tests/integration_tests/document_loaders/test_whatsapp_chat.py::test_whatsapp_chat_loader_formats[1/23/23, 3:19 AM - Anne-Marie O'Neil Jr.: Hi-1/23/23, 3:19 AM-Anne-Marie O'Neil Jr.-Hi]
FAILED tests/integration_tests/document_loaders/test_whatsapp_chat.py::test_whatsapp_chat_loader_formats[1/23/23, 3:19 AM - Bob \U0001f389: Hi-1/23/23, 3:19 AM-Bob \U0001f389-Hi]
12 failed, 7 passed in 1.95s

~~~

#### 7. edit

~~~
{
 "path": "/testbed/langchain/document_loaders/whatsapp_chat.py",
 "old": "        message_line_regex = r\"\"\"\n            \\[?\n            (\n                \\d{1,2}\n                [\\/.]\n                \\d{1,2}\n                [\\/.]\n                \\d{2,4}\n                ,\\s\n                \\d{1,2}\n                :\\d{2}\n                (?:\n                    :\\d{2}\n                )?\n                (?:[ _](?:AM|PM))?\n            )\n            \\]?\n            [\\s-]*\n            ([\\w\\s]+)\n            [:]+\n            \\s\n            (.+)\n        \"\"\"\n        for line in lines:\n            result = re.match(message_line_regex, line.strip(), flags=re.VERBOSE)\n            if result:",
 "new": "        # WhatsApp may put a (no-break) space of any kind before AM/PM, and an\n        # invisible left-to-right or right-to-left mark in front of a line.\n        message_line_regex = r\"\"\"\n            [\\u200e\\u200f]*\n            \\[?\n            (\n                \\d{1,4}\n                [\\/.-]\n                \\d{1,2}\n                [\\/.-]\n                \\d{1,4}\n                ,\\s\n                \\d{1,2}\n                :\\d{2}\n                (?:\n                    :\\d{2}\n                )?\n                (?:[\\s_]?[AP]\\.?\\s?M\\b\\.?)?\n            )\n            (?:\\]|\\s-)      # end of the date: \"[date] sender\" or \"date - sender\"\n            [\\s-]*\n            (\\S.*?)         # sender: a contact name, \"~ name\" or a phone number\n            [:]+\n            \\s\n            (.+)\n        \"\"\"\n        for line in lines:\n            result = re.match(\n                message_line_regex, line.strip(), flags=re.VERBOSE | re.IGNORECASE\n            )\n            if result:"
}
~~~

#### 8. bash

~~~
cd /testbed; python -m pytest -q tests/integration_tests/document_loaders/test_whatsapp_chat.py 2>&1 | grep -E '^(FAILED|ERROR|E  )|passed|failed'; python /tmp/t.py; python - <<'E'
from langchain.document_loaders import WhatsAppChatLoader as W
print(W('docs/modules/indexes/document_loaders/examples/example_data/whatsapp_chat.txt').load()[0].page_content.count('\n\n'))
E
for t in black ruff mypy; do python -m $t --version; done; python -m black --check --diff langchain/document_loaders/whatsapp_chat.py; rm -f /tmp/t.py /tmp/c.txt; git status --short
~~~

**Result 7**

~~~
Edited /testbed/langchain/document_loaders/whatsapp_chat.py (1 replacement(s)).
~~~

**Result 8**

~~~
exit code 0, 10.6s
19 passed in 2.35s
'[11/8/21, 9:41:32 AM] User name: Message text' [Document(page_content='User name on 11/8/21, 9:41:32 AM: Message text\n\n', metadata={'source': '/tmp/c.txt'})]
'[11/8/21, 9:41:32\u202fAM] User name: Message text' [Document(page_content='User name on 11/8/21, 9:41:32\u202fAM: Message text\n\n', metadata={'source': '/tmp/c.txt'})]
'\u200e[11/8/21, 9:41:32 AM] User name: \u200eimage omitted' [Document(page_content='User name on 11/8/21, 9:41:32 AM: \u200eimage omitted\n\n', metadata={'source': '/tmp/c.txt'})]
"[11/8/21, 9:41:32 AM] ~\u202fUser-n. O'x: Message: text" [Document(page_content="~\u202fUser-n. O'x on 11/8/21, 9:41:32 AM: Message: text\n\n", metadata={'source': '/tmp/c.txt'})]
12
/usr/local/bin/python: No module named black
/usr/local/bin/python: No module named ruff
/usr/local/bin/python: No module named mypy
/usr/local/bin/python: No module named black
 D .dockerignore
 M Dockerfile
 M langchain/document_loaders/whatsapp_chat.py
 M tests/integration_tests/document_loaders/test_whatsapp_chat.py

~~~

**Assistant**

~~~
`WhatsAppChatLoader` now parses chats as WhatsApp actually exports them. All 19 loader tests pass, 18 of them new. `black`, `ruff` and `mypy` aren't installed here, so I couldn't run formatting, lint or type checks; a few lines in the new tests may be too long for the linter.

**Cause:** the issue's line, typed with an ordinary space, already worked since #4186. Real exports can put a narrow no-break space (U+202F) before `AM`/`PM`, which looks the same on screen but which the regex rejected. Those messages were dropped without any error.

**Fix:** in `langchain/document_loaders/whatsapp_chat.py`, the regex now accepts:
- **AM/PM:** any kind of space (or `_`) before it, lower case, and dotted forms such as `p.m.`.
- **Dates:** year-first and dashed dates, such as `2023/5/4` and `2023-05-04`.
- **Hidden marks:** an invisible direction mark at the start of a line, as WhatsApp adds before attachments.
- **Senders:** any contact name, including `~ Name`, phone numbers like `+91 …`, hyphens, apostrophes and emoji. Phone numbers had worked before #4186.

The date must now be followed by `]` or ` -`, so the looser sender rule can't pick up part of the date. Dates and senders appear in the output exactly as in the file, so a narrow no-break space stays in the date text.

**Not changed:**
- Only the first line of a multi-line message is kept.
- `<Media omitted>` lines are still loaded as messages.
- A system notice that contains a colon followed by a space can now be read as a message, because sender names are no longer limited to plain words.

I added the new tests to `tests/integration_tests/document_loaders/test_whatsapp_chat.py`, but test changes are left out of the patch.
~~~

Session completed.
