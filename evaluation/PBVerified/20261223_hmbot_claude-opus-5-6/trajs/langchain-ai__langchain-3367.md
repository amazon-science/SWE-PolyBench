# langchain-ai__langchain-3367

Local evaluation result: resolved.

Submitted patch SHA-256: `640afe7ff0ec3b6e6534eaacdde1ab6bd67dbb995db64b38fa5e3942dcd5ecf6`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed && git log --oneline | head -3; git status --short; grep -rn "Could not parse LLM" --include=*.py . ; grep -rnE "Action(\\\\s|:| )" --include=*.py langchain/agents | head -60; ls tests/unit_tests/agents
~~~

**Result 1**

~~~
exit code 0, 0.3s
3a1bdce bump version to 147 (#3353)
a6664be Harrison/myscale (#3352)
6200a2a Harrison/error hf (#3348)
 D .dockerignore
 M Dockerfile
./langchain/agents/mrkl/output_parser.py:24:            raise OutputParserException(f"Could not parse LLM output: `{text}`")
./langchain/agents/react/output_parser.py:12:            raise OutputParserException(f"Could not parse LLM Output: {text}")
./langchain/agents/chat/output_parser.py:26:            raise OutputParserException(f"Could not parse LLM output: {text}")
./langchain/agents/conversational/output_parser.py:23:            raise OutputParserException(f"Could not parse LLM output: `{text}`")
langchain/agents/mrkl/prompt.py:7:Action: the action to take, should be one of [{tool_names}]
langchain/agents/mrkl/prompt.py:8:Action Input: the input to the action
langchain/agents/mrkl/prompt.py:10:... (this Thought/Action/Action Input/Observation can repeat N times)
langchain/agents/mrkl/output_parser.py:21:        regex = r"Action\s*\d*\s*:(.*?)\nAction\s*\d*\s*Input\s*\d*\s*:[\s]*(.*)"
langchain/agents/mrkl/base.py:25:        action: Action function to call.
langchain/agents/agent_toolkits/openapi/planner_prompt.py:82:Action: the action to take, should be one of the tools [{tool_names}]
langchain/agents/agent_toolkits/openapi/planner_prompt.py:83:Action Input: the input to the action
langchain/agents/agent_toolkits/openapi/planner_prompt.py:85:... (this Thought/Action/Action Input/Observation can repeat N times)
langchain/agents/agent_toolkits/openapi/planner_prompt.py:116:Action: the action to take, should be one of the tools [{tool_names}]
langchain/agents/agent_toolkits/openapi/planner_prompt.py:117:Action Input: the input to the action
langchain/agents/agent_toolkits/openapi/planner_prompt.py:119:... (this Thought/Action/Action Input/Observation can repeat N times)
langchain/agents/agent_toolkits/openapi/planner_prompt.py:127:Action: api_planner
langchain/agents/agent_toolkits/openapi/planner_prompt.py:128:Action Input: I need to find the right API calls to add trendy items to the users shopping cart
langchain/agents/agent_toolkits/openapi/planner_prompt.py:133:Action: api_controller
langchain/agents/agent_toolkits/openapi/planner_prompt.py:134:Action Input: 1) GET /items params 'trending' is 'True' to get trending item ids
langchain/agents/react/output_parser.py:10:        action_prefix = "Action: "
langchain/agents/react/wiki_prompt.py:7:Action: Search[Colorado orogeny]
langchain/agents/react/wiki_prompt.py:10:Action: Lookup[eastern sector]
langchain/agents/react/wiki_prompt.py:13:Action: Search[High Plains]
langchain/agents/react/wiki_prompt.py:16:Action: Search[High Plains (United States)]
langchain/agents/react/wiki_prompt.py:19:Action: Finish[1,800 to 7,000 ft]""",
langchain/agents/react/wiki_prompt.py:22:Action: Search[Milhouse]
langchain/agents/react/wiki_prompt.py:25:Action: Lookup[named after]
langchain/agents/react/wiki_prompt.py:28:Action: Finish[Richard Nixon]""",
langchain/agents/react/wiki_prompt.py:31:Action: Search[Adam Clayton Powell]
langchain/agents/react/wiki_prompt.py:34:Action: Search[Adam Clayton Powell (film)]
langchain/agents/react/wiki_prompt.py:37:Action: Finish[The Saimaa Gesture]""",
langchain/agents/react/wiki_prompt.py:40:Action: Search[Nicholas Ray]
langchain/agents/react/wiki_prompt.py:43:Action: Search[Elia Kazan]
langchain/agents/react/wiki_prompt.py:46:Action: Finish[director, screenwriter, actor]""",
langchain/agents/react/wiki_prompt.py:49:Action: Search[Arthur’s Magazine]
langchain/agents/react/wiki_prompt.py:52:Action: Search[First for Women]
langchain/agents/react/wiki_prompt.py:55:Action: Finish[Arthur’s Magazine]""",
langchain/agents/react/wiki_prompt.py:58:Action: Search[Pavel Urysohn]
langchain/agents/react/wiki_prompt.py:61:Action: Search[Leonid Levin]
langchain/agents/react/wiki_prompt.py:64:Action: Finish[yes]""",
langchain/agents/react/textworld_prompt.py:20:Action: Play[go east]
langchain/agents/react/textworld_prompt.py:33:Action: Play[take binder]
langchain/agents/react/textworld_prompt.py:37:Action: Play[put binder on mantelpiece]
langchain/agents/react/textworld_prompt.py:43:Action: Finish[yes]
langchain/agents/chat/prompt.py:21:Action:
langchain/agents/agent.py:59:            Action specifying what tool to use.
langchain/agents/agent.py:74:            Action specifying what tool to use.
langchain/agents/agent.py:298:            Action specifying what tool to use.
langchain/agents/agent.py:316:            Action specifying what tool to use.
langchain/agents/agent.py:381:            Action specifying what tool to use.
langchain/agents/agent.py:398:            Action specifying what tool to use.
langchain/agents/conversational/prompt.py:18:Action: the action to take, should be one of [{tool_names}]
langchain/agents/conversational/prompt.py:19:Action Input: the input to the action
langchain/agents/conversational/output_parser.py:20:        regex = r"Action: (.*?)[\n]*Action Input: (.*)"
__init__.py
test_agent.py
test_mrkl.py
test_react.py
test_sql.py
test_tools.py

~~~

#### 2. bash

~~~
cd /testbed && find langchain/agents -name "output_parser.py" | xargs tail -n +1; cat langchain/agents/mrkl/prompt.py; cat tests/unit_tests/agents/test_mrkl.py; git log --oneline -- langchain/agents/mrkl langchain/agents/chat tests/unit_tests/agents | head -30
~~~

**Result 2**

~~~
exit code 0, 0.2s
==> langchain/agents/mrkl/output_parser.py <==
import re
from typing import Union

from langchain.agents.agent import AgentOutputParser
from langchain.agents.mrkl.prompt import FORMAT_INSTRUCTIONS
from langchain.schema import AgentAction, AgentFinish, OutputParserException

FINAL_ANSWER_ACTION = "Final Answer:"


class MRKLOutputParser(AgentOutputParser):
    def get_format_instructions(self) -> str:
        return FORMAT_INSTRUCTIONS

    def parse(self, text: str) -> Union[AgentAction, AgentFinish]:
        if FINAL_ANSWER_ACTION in text:
            return AgentFinish(
                {"output": text.split(FINAL_ANSWER_ACTION)[-1].strip()}, text
            )
        # \s matches against tab/newline/whitespace
        regex = r"Action\s*\d*\s*:(.*?)\nAction\s*\d*\s*Input\s*\d*\s*:[\s]*(.*)"
        match = re.search(regex, text, re.DOTALL)
        if not match:
            raise OutputParserException(f"Could not parse LLM output: `{text}`")
        action = match.group(1).strip()
        action_input = match.group(2)
        return AgentAction(action, action_input.strip(" ").strip('"'), text)

==> langchain/agents/conversational_chat/output_parser.py <==
from __future__ import annotations

import json
from typing import Union

from langchain.agents import AgentOutputParser
from langchain.agents.conversational_chat.prompt import FORMAT_INSTRUCTIONS
from langchain.schema import AgentAction, AgentFinish


class ConvoOutputParser(AgentOutputParser):
    def get_format_instructions(self) -> str:
        return FORMAT_INSTRUCTIONS

    def parse(self, text: str) -> Union[AgentAction, AgentFinish]:
        cleaned_output = text.strip()
        if "```json" in cleaned_output:
            _, cleaned_output = cleaned_output.split("```json")
        if "```" in cleaned_output:
            cleaned_output, _ = cleaned_output.split("```")
        if cleaned_output.startswith("```json"):
            cleaned_output = cleaned_output[len("```json") :]
        if cleaned_output.startswith("```"):
            cleaned_output = cleaned_output[len("```") :]
        if cleaned_output.endswith("```"):
            cleaned_output = cleaned_output[: -len("```")]
        cleaned_output = cleaned_output.strip()
        response = json.loads(cleaned_output)
        action, action_input = response["action"], response["action_input"]
        if action == "Final Answer":
            return AgentFinish({"output": action_input}, text)
        else:
            return AgentAction(action, action_input, text)

==> langchain/agents/self_ask_with_search/output_parser.py <==
from typing import Union

from langchain.agents.agent import AgentOutputParser
from langchain.schema import AgentAction, AgentFinish, OutputParserException


class SelfAskOutputParser(AgentOutputParser):
    def parse(self, text: str) -> Union[AgentAction, AgentFinish]:
        followup = "Follow up:"
        last_line = text.split("\n")[-1]

        if followup not in last_line:
            finish_string = "So the final answer is: "
            if finish_string not in last_line:
                raise OutputParserException(f"Could not parse output: {text}")
            return AgentFinish({"output": last_line[len(finish_string) :]}, text)

        after_colon = text.split(":")[-1]

        if " " == after_colon[0]:
            after_colon = after_colon[1:]
        return AgentAction("Intermediate Answer", after_colon, text)

==> langchain/agents/react/output_parser.py <==
import re
from typing import Union

from langchain.agents.agent import AgentOutputParser
from langchain.schema import AgentAction, AgentFinish, OutputParserException


class ReActOutputParser(AgentOutputParser):
    def parse(self, text: str) -> Union[AgentAction, AgentFinish]:
        action_prefix = "Action: "
        if not text.strip().split("\n")[-1].startswith(action_prefix):
            raise OutputParserException(f"Could not parse LLM Output: {text}")
        action_block = text.strip().split("\n")[-1]

        action_str = action_block[len(action_prefix) :]
        # Parse out the action and the directive.
        re_matches = re.search(r"(.*?)\[(.*?)\]", action_str)
        if re_matches is None:
            raise OutputParserException(
                f"Could not parse action directive: {action_str}"
            )
        action, action_input = re_matches.group(1), re_matches.group(2)
        if action == "Finish":
            return AgentFinish({"output": action_input}, text)
        else:
            return AgentAction(action, action_input, text)

==> langchain/agents/chat/output_parser.py <==
import json
from typing import Union

from langchain.agents.agent import AgentOutputParser
from langchain.agents.chat.prompt import FORMAT_INSTRUCTIONS
from langchain.schema import AgentAction, AgentFinish, OutputParserException

FINAL_ANSWER_ACTION = "Final Answer:"


class ChatOutputParser(AgentOutputParser):
    def get_format_instructions(self) -> str:
        return FORMAT_INSTRUCTIONS

    def parse(self, text: str) -> Union[AgentAction, AgentFinish]:
        if FINAL_ANSWER_ACTION in text:
            return AgentFinish(
                {"output": text.split(FINAL_ANSWER_ACTION)[-1].strip()}, text
            )
        try:
            action = text.split("```")[1]
            response = json.loads(action.strip())
            return AgentAction(response["action"], response["action_input"], text)

        except Exception:
            raise OutputParserException(f"Could not parse LLM output: {text}")

==> langchain/agents/conversational/output_parser.py <==
import re
from typing import Union

from langchain.agents.agent import AgentOutputParser
from langchain.agents.conversational.prompt import FORMAT_INSTRUCTIONS
from langchain.schema import AgentAction, AgentFinish, OutputParserException


class ConvoOutputParser(AgentOutputParser):
    ai_prefix: str = "AI"

    def get_format_instructions(self) -> str:
        return FORMAT_INSTRUCTIONS

    def parse(self, text: str) -> Union[AgentAction, AgentFinish]:
        if f"{self.ai_prefix}:" in text:
            return AgentFinish(
                {"output": text.split(f"{self.ai_prefix}:")[-1].strip()}, text
            )
        regex = r"Action: (.*?)[\n]*Action Input: (.*)"
        match = re.search(regex, text)
        if not match:
            raise OutputParserException(f"Could not parse LLM output: `{text}`")
        action = match.group(1)
        action_input = match.group(2)
        return AgentAction(action.strip(), action_input.strip(" ").strip('"'), text)
# flake8: noqa
PREFIX = """Answer the following questions as best you can. You have access to the following tools:"""
FORMAT_INSTRUCTIONS = """Use the following format:

Question: the input question you must answer
Thought: you should always think about what to do
Action: the action to take, should be one of [{tool_names}]
Action Input: the input to the action
Observation: the result of the action
... (this Thought/Action/Action Input/Observation can repeat N times)
Thought: I now know the final answer
Final Answer: the final answer to the original input question"""
SUFFIX = """Begin!

Question: {input}
Thought:{agent_scratchpad}"""
"""Test MRKL functionality."""

from typing import Tuple

import pytest

from langchain.agents.mrkl.base import ZeroShotAgent
from langchain.agents.mrkl.output_parser import MRKLOutputParser
from langchain.agents.mrkl.prompt import FORMAT_INSTRUCTIONS, PREFIX, SUFFIX
from langchain.agents.tools import Tool
from langchain.prompts import PromptTemplate
from langchain.schema import AgentAction, OutputParserException
from tests.unit_tests.llms.fake_llm import FakeLLM


def get_action_and_input(text: str) -> Tuple[str, str]:
    output = MRKLOutputParser().parse(text)
    if isinstance(output, AgentAction):
        return output.tool, str(output.tool_input)
    else:
        return "Final Answer", output.return_values["output"]


def test_get_action_and_input() -> None:
    """Test getting an action from text."""
    llm_output = (
        "Thought: I need to search for NBA\n" "Action: Search\n" "Action Input: NBA"
    )
    action, action_input = get_action_and_input(llm_output)
    assert action == "Search"
    assert action_input == "NBA"


def test_get_action_and_input_whitespace() -> None:
    """Test getting an action from text."""
    llm_output = "Thought: I need to search for NBA\nAction: Search \nAction Input: NBA"
    action, action_input = get_action_and_input(llm_output)
    assert action == "Search"
    assert action_input == "NBA"


def test_get_action_and_input_newline() -> None:
    """Test getting an action from text where Action Input is a code snippet."""
    llm_output = (
        "Now I need to write a unittest for the function.\n\n"
        "Action: Python\nAction Input:\n```\nimport unittest\n\nunittest.main()\n```"
    )
    action, action_input = get_action_and_input(llm_output)
    assert action == "Python"
    assert action_input == "```\nimport unittest\n\nunittest.main()\n```"


def test_get_final_answer() -> None:
    """Test getting final answer."""
    llm_output = (
        "Thought: I need to search for NBA\n"
        "Action: Search\n"
        "Action Input: NBA\n"
        "Observation: founded in 1994\n"
        "Thought: I can now answer the question\n"
        "Final Answer: 1994"
    )
    action, action_input = get_action_and_input(llm_output)
    assert action == "Final Answer"
    assert action_input == "1994"


def test_get_final_answer_new_line() -> None:
    """Test getting final answer."""
    llm_output = (
        "Thought: I need to search for NBA\n"
        "Action: Search\n"
        "Action Input: NBA\n"
        "Observation: founded in 1994\n"
        "Thought: I can now answer the question\n"
        "Final Answer:\n1994"
    )
    action, action_input = get_action_and_input(llm_output)
    assert action == "Final Answer"
    assert action_input == "1994"


def test_get_final_answer_multiline() -> None:
    """Test getting final answer that is multiline."""
    llm_output = (
        "Thought: I need to search for NBA\n"
        "Action: Search\n"
        "Action Input: NBA\n"
        "Observation: founded in 1994 and 1993\n"
        "Thought: I can now answer the question\n"
        "Final Answer: 1994\n1993"
    )
    action, action_input = get_action_and_input(llm_output)
    assert action == "Final Answer"
    assert action_input == "1994\n1993"


def test_bad_action_input_line() -> None:
    """Test handling when no action input found."""
    llm_output = "Thought: I need to search for NBA\n" "Action: Search\n" "Thought: NBA"
    with pytest.raises(OutputParserException):
        get_action_and_input(llm_output)


def test_bad_action_line() -> None:
    """Test handling when no action input found."""
    llm_output = (
        "Thought: I need to search for NBA\n" "Thought: Search\n" "Action Input: NBA"
    )
    with pytest.raises(OutputParserException):
        get_action_and_input(llm_output)


def test_from_chains() -> None:
    """Test initializing from chains."""
    chain_configs = [
        Tool(name="foo", func=lambda x: "foo", description="foobar1"),
        Tool(name="bar", func=lambda x: "bar", description="foobar2"),
    ]
    agent = ZeroShotAgent.from_llm_and_tools(FakeLLM(), chain_configs)
    expected_tools_prompt = "foo: foobar1\nbar: foobar2"
    expected_tool_names = "foo, bar"
    expected_template = "\n\n".join(
        [
            PREFIX,
            expected_tools_prompt,
            FORMAT_INSTRUCTIONS.format(tool_names=expected_tool_names),
            SUFFIX,
        ]
    )
    prompt = agent.llm_chain.prompt
    assert isinstance(prompt, PromptTemplate)
    assert prompt.template == expected_template
90ef705 Update Tool Input (#3103)
aad0a49 Harrison/output error (#3094)
2984ad3 updated llm response parsing action (#3058)
db96828 tools refactor (#2961)
e12e00d use output parsers in agents (#2987)
1e655d5 Fixed Regular expression (#2933)
705596b Harrison/fix create sql agent (#2870)
13d1df2 Feature: AgentExecutor execution time limit (#2399)
fd69cc7 Removed duplicate BaseModel dependencies (#2471)
c7b083a bump version to 131 (#2391)
10dab05 Add Enum for agent types (#2321)
cb5c5d1 Harrison/base language model (#2357)
5c907d9 Harrison/base agent without docs (#2166)
f5a4bf0 remove prep (#2136)
9e74df2 Fix issue#1645: Parse llm_output even there's newline (#2092) (#2099)
b7f392f [agent_executor] convenience func: lookup tool by name (#2001)
7cf46b3 Harrison/convo agent (#1642)
9ee2713 Bugfix - allow custom input variables in chat zero shot agent's prompt (#1624)
aed9f9f Harrison/return intermediate (#1633)
72b461e improve chat error (#1632)
cb64608 remove an extra whitespace (#1625)
90846dc fix chat agent (#1586)
a094c49 add chat agent (#1509)
7eba828 Harrison/update regex (#1534)
b7708bb rfc: callback changes (#1165)
7b5e160 Make Tools own model, add ToolKit Concept (#1095)
c64f98e Harrison/format agent instructions (#973)
32b1110 Get elements of ActionInput on newlines (#889)
54f9e42 Pass kwargs from initialize_agent into agent classmethod (#799)
1ad7973 Harrison/tool decorator (#790)

~~~

**Solver note**

~~~
The MRKL regex already handles some newlines, so I'm writing tests first to find which forms break, including the conversational parser, which uses the same format.


~~~

#### 3. edit

~~~
{
 "path": "/testbed/tests/unit_tests/agents/test_mrkl.py",
 "old": "def test_get_final_answer() -> None:",
 "new": "def test_get_action_and_input_newline_after_keyword() -> None:\n    \"\"\"Test when there are new lines after \"Action:\" and \"Action Input:\".\"\"\"\n    llm_output = \"\"\"\n    I can use the `ls` command to list the contents of the directory \\\n    and `grep` to search for the specific file.\n\n    Action:\n    Terminal\n\n    Action Input:\n    ls -l ~/.bashrc.d/\n    \"\"\"\n    action, action_input = get_action_and_input(llm_output)\n    assert action == \"Terminal\"\n    assert action_input == \"ls -l ~/.bashrc.d/\\n\"\n\n\n@pytest.mark.parametrize(\n    \"llm_output\",\n    [\n        \"Thought: list\\nAction:\\nTerminal\\nAction Input:\\nls -l\",\n        \"Thought: list\\nAction:\\n\\nTerminal\\n\\nAction Input:\\n\\nls -l\",\n        \"Thought: list\\n\\nAction: Terminal\\n\\nAction Input: ls -l\",\n        \"Thought: list\\n  Action: Terminal\\n  Action Input: ls -l\",\n        \"Thought: list\\r\\nAction:\\r\\nTerminal\\r\\n\\r\\nAction Input:\\r\\nls -l\",\n        \"Thought: list\\nAction 1:\\nTerminal\\n\\n\\tAction 1 Input 1:\\nls -l\",\n        \"Action: Terminal Action Input: ls -l\",\n    ],\n)\ndef test_get_action_and_input_surrounding_whitespace(llm_output: str) -> None:\n    \"\"\"Test that whitespace around the keywords is not significant.\"\"\"\n    assert get_action_and_input(llm_output) == (\"Terminal\", \"ls -l\")\n\n\ndef test_get_final_answer() -> None:"
}
~~~

**Result 3**

~~~
Edited /testbed/tests/unit_tests/agents/test_mrkl.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 4. create

~~~
{
 "path": "/testbed/tests/unit_tests/agents/test_conversational.py",
 "content": "\"\"\"Test conversational agent output parsing.\"\"\"\n\nfrom typing import Tuple\n\nimport pytest\n\nfrom langchain.agents.conversational.output_parser import ConvoOutputParser\nfrom langchain.schema import AgentAction, AgentFinish, OutputParserException\n\n\ndef get_action_and_input(text: str) -> Tuple[str, str]:\n    output = ConvoOutputParser().parse(text)\n    assert isinstance(output, AgentAction)\n    return output.tool, str(output.tool_input)\n\n\n@pytest.mark.parametrize(\n    \"llm_output\",\n    [\n        \"Thought: Do I need to use a tool? Yes\\nAction: Terminal\\nAction Input: ls -l\",\n        \"Action: Terminal\\n\\nAction Input: ls -l\\n\",\n        'Action: Terminal Action Input: \"ls -l\"',\n        \"Action:\\nTerminal\\nAction Input:\\nls -l\",\n        \"Action:\\n\\nTerminal\\n\\nAction Input:\\n\\nls -l\\n\",\n        \"\\n    Action:\\n    Terminal\\n\\n    Action Input:\\n    ls -l\\n    \",\n        \"Action:\\r\\nTerminal\\r\\n\\r\\nAction Input:\\r\\nls -l\",\n    ],\n)\ndef test_get_action_and_input(llm_output: str) -> None:\n    \"\"\"Test that whitespace around the keywords is not significant.\"\"\"\n    assert get_action_and_input(llm_output) == (\"Terminal\", \"ls -l\")\n\n\ndef test_get_action_and_input_multiline() -> None:\n    \"\"\"Test that an input starting on a new line is not cut short.\"\"\"\n    llm_output = \"Action:\\nPython\\nAction Input:\\n```\\nimport os\\n\\nos.getcwd()\\n```\"\n    assert get_action_and_input(llm_output) == (\n        \"Python\",\n        \"```\\nimport os\\n\\nos.getcwd()\\n```\",\n    )\n\n\ndef test_final_answer() -> None:\n    \"\"\"Test getting the final answer.\"\"\"\n    output = ConvoOutputParser().parse(\"Do I need to use a tool? No\\nAI:\\nhello\")\n    assert isinstance(output, AgentFinish)\n    assert output.return_values == {\"output\": \"hello\"}\n\n\n@pytest.mark.parametrize(\n    \"llm_output\",\n    [\n        \"Action:\\nTerminal\\nThought: ls -l\",\n        \"Thought: Terminal\\nAction Input:\\nls -l\",\n        \"Action: Terminal\\nThought: hmm\\nAction Input: ls -l\",\n    ],\n)\ndef test_bad_output(llm_output: str) -> None:\n    \"\"\"Test handling when a keyword is missing or the action is malformed.\"\"\"\n    with pytest.raises(OutputParserException):\n        get_action_and_input(llm_output)\n"
}
~~~

**Result 4**

~~~
Created /testbed/tests/unit_tests/agents/test_conversational.py. (A test file: usable by your checks, left out of the patch.)
~~~

#### 5. bash

~~~
cd /testbed && python -c 'import langchain;print(langchain.__file__)'; python -m pytest -q tests/unit_tests/agents 2>&1 | grep -vi warn | tail -25; git log --oneline -- langchain/agents/conversational/output_parser.py langchain/agents/conversational/base.py; grep -n "stop" langchain/agents/agent.py; grep -rn "ConvoOutputParser\|MRKLOutputParser" --include=*.py . | grep -v "^./tests"
~~~

**Result 5**

~~~
exit code 0, 6.0s
/testbed/langchain/__init__.py

    def parse(self, text: str) -> Union[AgentAction, AgentFinish]:
        if FINAL_ANSWER_ACTION in text:
            return AgentFinish(
                {"output": text.split(FINAL_ANSWER_ACTION)[-1].strip()}, text
            )
        # \s matches against tab/newline/whitespace
        regex = r"Action\s*\d*\s*:(.*?)\nAction\s*\d*\s*Input\s*\d*\s*:[\s]*(.*)"
        match = re.search(regex, text, re.DOTALL)
        if not match:
>           raise OutputParserException(f"Could not parse LLM output: `{text}`")
E           langchain.schema.OutputParserException: Could not parse LLM output: `Action: Terminal Action Input: ls -l`

langchain/agents/mrkl/output_parser.py:24: OutputParserException
=========================== short test summary info ============================
FAILED tests/unit_tests/agents/test_conversational.py::test_get_action_and_input[Action:\nTerminal\nAction Input:\nls -l]
FAILED tests/unit_tests/agents/test_conversational.py::test_get_action_and_input[Action:\n\nTerminal\n\nAction Input:\n\nls -l\n]
FAILED tests/unit_tests/agents/test_conversational.py::test_get_action_and_input[\n    Action:\n    Terminal\n\n    Action Input:\n    ls -l\n    ]
FAILED tests/unit_tests/agents/test_conversational.py::test_get_action_and_input[Action:\r\nTerminal\r\n\r\nAction Input:\r\nls -l]
FAILED tests/unit_tests/agents/test_conversational.py::test_get_action_and_input_multiline
FAILED tests/unit_tests/agents/test_mrkl.py::test_get_action_and_input_newline_after_keyword
FAILED tests/unit_tests/agents/test_mrkl.py::test_get_action_and_input_surrounding_whitespace[Thought: list\n  Action: Terminal\n  Action Input: ls -l]
FAILED tests/unit_tests/agents/test_mrkl.py::test_get_action_and_input_surrounding_whitespace[Thought: list\nAction 1:\nTerminal\n\n\tAction 1 Input 1:\nls -l]
FAILED tests/unit_tests/agents/test_mrkl.py::test_get_action_and_input_surrounding_whitespace[Action: Terminal Action Input: ls -l]
9 failed, 45 passed in 1.65s
aad0a49 Harrison/output error (#3094)
e12e00d use output parsers in agents (#2987)
10dab05 Add Enum for agent types (#2321)
cb5c5d1 Harrison/base language model (#2357)
7eba828 Harrison/update regex (#1534)
7b5e160 Make Tools own model, add ToolKit Concept (#1095)
c64f98e Harrison/format agent instructions (#973)
5d4b6e4 conversational agent fix (#818)
e2a7fed Harrison/serialize from llm and tools (#760)
1b89a43 (wip) Harrison/serialize agents (#725)
aef82f5 fix whitespace for conversational agent (#690)
74932f2 RFC: conversational agent (#464)
85:    def return_stopped_response(
87:        early_stopping_method: str,
91:        """Return response when agent has been stopped due to max iterations."""
92:        if early_stopping_method == "force":
95:                {"output": "Agent stopped due to iteration limit or time limit."}, ""
99:                f"Got unsupported early_stopping_method `{early_stopping_method}`"
209:    def return_stopped_response(
211:        early_stopping_method: str,
215:        """Return response when agent has been stopped due to max iterations."""
216:        if early_stopping_method == "force":
218:            return AgentFinish({"output": "Agent stopped due to max iterations."}, "")
221:                f"Got unsupported early_stopping_method `{early_stopping_method}`"
281:    stop: List[str]
301:            intermediate_steps=intermediate_steps, stop=self.stop, **kwargs
319:            intermediate_steps=intermediate_steps, stop=self.stop, **kwargs
326:            "observation_prefix": "" if len(self.stop) == 0 else self.stop[0],
354:    def _stop(self) -> List[str]:
409:        new_inputs = {"agent_scratchpad": thoughts, "stop": self._stop}
489:    def return_stopped_response(
491:        early_stopping_method: str,
495:        """Return response when agent has been stopped due to max iterations."""
496:        if early_stopping_method == "force":
499:                {"output": "Agent stopped due to iteration limit or time limit."}, ""
501:        elif early_stopping_method == "generate":
513:            new_inputs = {"agent_scratchpad": thoughts, "stop": self._stop}
527:                "early_stopping_method should be one of `force` or `generate`, "
528:                f"got {early_stopping_method}"
546:    early_stopping_method: str = "force"
807:        output = self.agent.return_stopped_response(
808:            self.early_stopping_method, intermediate_steps, **inputs
845:                output = self.agent.return_stopped_response(
846:                    self.early_stopping_method, intermediate_steps, **inputs
850:                # stop early when interrupted by the async timeout
851:                output = self.agent.return_stopped_response(
852:                    self.early_stopping_method, intermediate_steps, **inputs
./langchain/agents/mrkl/output_parser.py:11:class MRKLOutputParser(AgentOutputParser):
./langchain/agents/mrkl/base.py:10:from langchain.agents.mrkl.output_parser import MRKLOutputParser
./langchain/agents/mrkl/base.py:37:    output_parser: AgentOutputParser = Field(default_factory=MRKLOutputParser)
./langchain/agents/mrkl/base.py:41:        return MRKLOutputParser()
./langchain/agents/conversational_chat/output_parser.py:11:class ConvoOutputParser(AgentOutputParser):
./langchain/agents/conversational_chat/base.py:9:from langchain.agents.conversational_chat.output_parser import ConvoOutputParser
./langchain/agents/conversational_chat/base.py:38:    output_parser: AgentOutputParser = Field(default_factory=ConvoOutputParser)
./langchain/agents/conversational_chat/base.py:42:        return ConvoOutputParser()
./langchain/agents/conversational/output_parser.py:9:class ConvoOutputParser(AgentOutputParser):
./langchain/agents/conversational/base.py:10:from langchain.agents.conversational.output_parser import ConvoOutputParser
./langchain/agents/conversational/base.py:23:    output_parser: AgentOutputParser = Field(default_factory=ConvoOutputParser)
./langchain/agents/conversational/base.py:29:        return ConvoOutputParser(ai_prefix=ai_prefix)

~~~

#### 6. edit

~~~
{
 "path": "/testbed/langchain/agents/mrkl/output_parser.py",
 "old": "        regex = r\"Action\\s*\\d*\\s*:(.*?)\\nAction\\s*\\d*\\s*Input\\s*\\d*\\s*:[\\s]*(.*)\"",
 "new": "        regex = r\"Action\\s*\\d*\\s*:\\s*(.*?)\\s*Action\\s*\\d*\\s*Input\\s*\\d*\\s*:\\s*(.*)\""
}
~~~

**Result 6**

~~~
Edited /testbed/langchain/agents/mrkl/output_parser.py (1 replacement(s)).
~~~

#### 7. edit

~~~
{
 "path": "/testbed/langchain/agents/conversational/output_parser.py",
 "old": "        regex = r\"Action: (.*?)[\\n]*Action Input: (.*)\"",
 "new": "        # The action is a single line, the action input may span multiple lines.\n        # Any whitespace (including newlines) around them is not significant.\n        regex = r\"Action:\\s*(.*?)\\s*Action Input:\\s*([\\s\\S]*)\""
}
~~~

#### 8. edit

~~~
{
 "path": "/testbed/langchain/agents/conversational/output_parser.py",
 "old": "action_input.strip(\" \").strip('\"')",
 "new": "action_input.strip().strip('\"')"
}
~~~

**Result 7**

~~~
Edited /testbed/langchain/agents/conversational/output_parser.py (1 replacement(s)).
~~~

**Result 8**

~~~
Edited /testbed/langchain/agents/conversational/output_parser.py (1 replacement(s)).
~~~

#### 9. bash

~~~
cd /testbed && python -m pytest -q tests/unit_tests 2>&1 | tail -8; python -m black --check langchain/agents tests/unit_tests/agents; python -m ruff langchain/agents tests/unit_tests/agents; python -m mypy langchain/agents/mrkl langchain/agents/conversational 2>&1 | tail -3; git diff langchain
~~~

**Result 9**

~~~
exit code 0, 64.3s
    command = select([table]).limit(self._sample_rows_in_table_info)

tests/unit_tests/test_sql_database_schema.py::test_sql_database_run
  /usr/local/lib/python3.8/site-packages/duckdb_engine/__init__.py:160: DuckDBEngineWarning: duckdb-engine doesn't yet support reflection on indices
    warnings.warn(

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
325 passed, 2 skipped, 5 warnings in 8.26s
All done! ✨ 🍰 ✨
81 files would be left unchanged.
Success: no issues found in 8 source files
diff --git a/langchain/agents/conversational/output_parser.py b/langchain/agents/conversational/output_parser.py
index f11eb54..79467f8 100644
--- a/langchain/agents/conversational/output_parser.py
+++ b/langchain/agents/conversational/output_parser.py
@@ -17,10 +17,12 @@ class ConvoOutputParser(AgentOutputParser):
             return AgentFinish(
                 {"output": text.split(f"{self.ai_prefix}:")[-1].strip()}, text
             )
-        regex = r"Action: (.*?)[\n]*Action Input: (.*)"
+        # The action is a single line, the action input may span multiple lines.
+        # Any whitespace (including newlines) around them is not significant.
+        regex = r"Action:\s*(.*?)\s*Action Input:\s*([\s\S]*)"
         match = re.search(regex, text)
         if not match:
             raise OutputParserException(f"Could not parse LLM output: `{text}`")
         action = match.group(1)
         action_input = match.group(2)
-        return AgentAction(action.strip(), action_input.strip(" ").strip('"'), text)
+        return AgentAction(action.strip(), action_input.strip().strip('"'), text)
diff --git a/langchain/agents/mrkl/output_parser.py b/langchain/agents/mrkl/output_parser.py
index 0309609..ea86f4e 100644
--- a/langchain/agents/mrkl/output_parser.py
+++ b/langchain/agents/mrkl/output_parser.py
@@ -18,7 +18,7 @@ class MRKLOutputParser(AgentOutputParser):
                 {"output": text.split(FINAL_ANSWER_ACTION)[-1].strip()}, text
             )
         # \s matches against tab/newline/whitespace
-        regex = r"Action\s*\d*\s*:(.*?)\nAction\s*\d*\s*Input\s*\d*\s*:[\s]*(.*)"
+        regex = r"Action\s*\d*\s*:\s*(.*?)\s*Action\s*\d*\s*Input\s*\d*\s*:\s*(.*)"
         match = re.search(regex, text, re.DOTALL)
         if not match:
             raise OutputParserException(f"Could not parse LLM output: `{text}`")

~~~

**Assistant**

~~~
Agent output with new lines or indentation around `Action:` and `Action Input:` now parses instead of raising `Could not parse LLM output`. The full unit test suite passes, along with black, ruff and mypy.

I couldn't see the screenshot, so I worked from the issue text and wrote an example in the same shape: `Action:`, then `Terminal` on the next line, a blank line, `Action Input:`, then the command.

**What was wrong**
- **Zero-shot (MRKL) parser:** it already accepted a plain new line after `Action:`. It failed when `Action Input:` was indented, or was on the same line as the action.
- **Conversational parser:** it failed on any new line directly after `Action:` or `Action Input:`.

**The fix:** both parsers now ignore any whitespace around the two keywords. The changes are in `langchain/agents/mrkl/output_parser.py` and `langchain/agents/conversational/output_parser.py`. Output that is missing a keyword still raises the error.

**Behaviour change to know about:** the conversational parser now keeps the whole action input when it spans several lines, as the zero-shot parser already did. Before, it silently kept only the first line. Without this, a command or code block starting on a new line would have been cut short and then run.

I left the ReAct parser alone because it uses a different format, `Action: Tool[input]` on the last line.

I added tests to `test_mrkl.py` and a new `test_conversational.py`. As test files, they aren't part of the patch.
~~~

Session completed.
