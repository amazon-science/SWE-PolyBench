# langchain-ai__langchain-4009

Local evaluation result: resolved.

Submitted patch SHA-256: `76b74480ef178415724147ee7c880d3b192e1d10f772ceceb1a62eeb23996623`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git status --short | head; git log --oneline | head -3; cat langchain/callbacks/openai_info.py; grep -rn "openai_info\|get_openai_model_cost\|get_openai_token_cost\|MODEL_COST_PER_1K\|Known models are" --include=*.py --include=*.ipynb --include=*.md . ; ls tests/unit_tests/callbacks; python -c 'import langchain; print(langchain.__file__)'
~~~

#### 2. bash

~~~
cd /testbed; cat tests/unit_tests/callbacks/test_openai_info.py; git log --oneline -- langchain/callbacks/openai_info.py tests/unit_tests/callbacks/test_openai_info.py; grep -rniE "fine-?tuned|ft-|:ft" --include=*.py langchain tests | head -40; grep -n "def modelname_to_contextsize" -A70 langchain/llms/openai.py; cat tests/integration_tests/test_*openai*callback* tests/integration_tests/callbacks/test_openai* 2>/dev/null
~~~

**Result 1**

~~~
exit code 0, 4.7s
 D .dockerignore
 M Dockerfile
aa383559 Vwp/docs improved document loaders (#4006)
1c68cbdb Fix typing of attribute (#3999)
36ee60c9 Update \docs\modules\models\text_embedding\examples\openai.ipynb (#3976)
"""Callback Handler that prints to std out."""
from typing import Any, Dict, List, Optional, Union

from langchain.callbacks.base import BaseCallbackHandler
from langchain.schema import AgentAction, AgentFinish, LLMResult


def get_openai_model_cost_per_1k_tokens(
    model_name: str, is_completion: bool = False
) -> float:
    model_cost_mapping = {
        "gpt-4": 0.03,
        "gpt-4-0314": 0.03,
        "gpt-4-completion": 0.06,
        "gpt-4-0314-completion": 0.06,
        "gpt-4-32k": 0.06,
        "gpt-4-32k-0314": 0.06,
        "gpt-4-32k-completion": 0.12,
        "gpt-4-32k-0314-completion": 0.12,
        "gpt-3.5-turbo": 0.002,
        "gpt-3.5-turbo-0301": 0.002,
        "text-ada-001": 0.0004,
        "ada": 0.0004,
        "text-babbage-001": 0.0005,
        "babbage": 0.0005,
        "text-curie-001": 0.002,
        "curie": 0.002,
        "text-davinci-003": 0.02,
        "text-davinci-002": 0.02,
        "code-davinci-002": 0.02,
    }

    cost = model_cost_mapping.get(
        model_name.lower()
        + ("-completion" if is_completion and model_name.startswith("gpt-4") else ""),
        None,
    )
    if cost is None:
        raise ValueError(
            f"Unknown model: {model_name}. Please provide a valid OpenAI model name."
            "Known models are: " + ", ".join(model_cost_mapping.keys())
        )

    return cost


class OpenAICallbackHandler(BaseCallbackHandler):
    """Callback Handler that tracks OpenAI info."""

    total_tokens: int = 0
    prompt_tokens: int = 0
    completion_tokens: int = 0
    successful_requests: int = 0
    total_cost: float = 0.0

    def __repr__(self) -> str:
        return (
            f"Tokens Used: {self.total_tokens}\n"
            f"\tPrompt Tokens: {self.prompt_tokens}\n"
            f"\tCompletion Tokens: {self.completion_tokens}\n"
            f"Successful Requests: {self.successful_requests}\n"
            f"Total Cost (USD): ${self.total_cost}"
        )

    @property
    def always_verbose(self) -> bool:
        """Whether to call verbose callbacks even if verbose is False."""
        return True

    def on_llm_start(
        self, serialized: Dict[str, Any], prompts: List[str], **kwargs: Any
    ) -> None:
        """Print out the prompts."""
        pass

    def on_llm_new_token(self, token: str, **kwargs: Any) -> None:
        """Print out the token."""
        pass

    def on_llm_end(self, response: LLMResult, **kwargs: Any) -> None:
        """Collect token usage."""
        if response.llm_output is not None:
            self.successful_requests += 1
            if "token_usage" in response.llm_output:
                token_usage = response.llm_output["token_usage"]
                if "model_name" in response.llm_output:
                    completion_cost = get_openai_model_cost_per_1k_tokens(
                        response.llm_output["model_name"], is_completion=True
                    ) * (token_usage.get("completion_tokens", 0) / 1000)
                    prompt_cost = get_openai_model_cost_per_1k_tokens(
                        response.llm_output["model_name"]
                    ) * (token_usage.get("prompt_tokens", 0) / 1000)

                    self.total_cost += prompt_cost + completion_cost

                if "total_tokens" in token_usage:
                    self.total_tokens += token_usage["total_tokens"]
                if "prompt_tokens" in token_usage:
                    self.prompt_tokens += token_usage["prompt_tokens"]
                if "completion_tokens" in token_usage:
                    self.completion_tokens += token_usage["completion_tokens"]

    def on_llm_error(
        self, error: Union[Exception, KeyboardInterrupt], **kwargs: Any
    ) -> None:
        """Do nothing."""
        pass

    def on_chain_start(
        self, serialized: Dict[str, Any], inputs: Dict[str, Any], **kwargs: Any
    ) -> None:
        """Print out that we are entering a chain."""
        pass

    def on_chain_end(self, outputs: Dict[str, Any], **kwargs: Any) -> None:
        """Print out that we finished a chain."""
        pass

    def on_chain_error(
        self, error: Union[Exception, KeyboardInterrupt], **kwargs: Any
    ) -> None:
        """Do nothing."""
        pass

    def on_tool_start(
        self,
        serialized: Dict[str, Any],
        input_str: str,
        **kwargs: Any,
    ) -> None:
        """Print out the log in specified color."""
        pass

    def on_tool_end(
        self,
        output: str,
        color: Optional[str] = None,
        observation_prefix: Optional[str] = None,
        llm_prefix: Optional[str] = None,
        **kwargs: Any,
    ) -> None:
        """If not the final action, print out observation."""
        pass

    def on_tool_error(
        self, error: Union[Exception, KeyboardInterrupt], **kwargs: Any
    ) -> None:
        """Do nothing."""
        pass

    def on_agent_action(self, action: AgentAction, **kwargs: Any) -> Any:
        """Run on agent action."""
        pass

    def on_agent_finish(
        self, finish: AgentFinish, color: Optional[str] = None, **kwargs: Any
    ) -> None:
        """Run on agent end."""
        pass

    def __copy__(self) -> "OpenAICallbackHandler":
        """Return a copy of the callback handler."""
        return self

    def __deepcopy__(self, memo: Any) -> "OpenAICallbackHandler":
        """Return a deep copy of the callback handler."""
        return self
./langchain/llms/openai.py:515:                "Known models are: " + ", ".join(model_token_mapping.keys())
./langchain/callbacks/openai_info.py:8:def get_openai_model_cost_per_1k_tokens(
./langchain/callbacks/openai_info.py:41:            "Known models are: " + ", ".join(model_cost_mapping.keys())
./langchain/callbacks/openai_info.py:87:                    completion_cost = get_openai_model_cost_per_1k_tokens(
./langchain/callbacks/openai_info.py:90:                    prompt_cost = get_openai_model_cost_per_1k_tokens(
./langchain/callbacks/__init__.py:10:from langchain.callbacks.openai_info import OpenAICallbackHandler
./langchain/callbacks/manager.py:20:from langchain.callbacks.openai_info import OpenAICallbackHandler
__init__.py
fake_callback_handler.py
test_callback_manager.py
tracers
/testbed/langchain/__init__.py

~~~

**Result 2**

~~~
exit code 1, 0.5s
cat: tests/unit_tests/callbacks/test_openai_info.py: No such file or directory
d3ec00b5 Callbacks Refactor [base] (#3256)
70ffe470 Add easy print method to openai callback (#2848)
7a8f1d28 Add total_cost estimates based on token count for openai (#2243)
8441cbfc Add successful request count to OpenAI callback (#2128)
e8d9cbca Add prompt and completion token tracking (#2080)
b7708bbe rfc: callback changes (#1165)
caa8e474 Enable streaming for OpenAI LLM (#986)
57609845 add tracing support to langchain (#741)
3a30e6da Harrison/openai callback (#684)
langchain/utilities/searx_search.py:7:<https://github.com/dewitt/opensearch/blob/master/opensearch-1-1-draft-6.md>`_
langchain/utilities/google_search.py:34:    In the left-side menu, click Edit search engine → {your search engine name}
langchain/llms/nlpcloud.py:25:    model_name: str = "finetuned-gpt-neox-20b"
474:    def modelname_to_contextsize(self, modelname: str) -> int:
475-        """Calculate the maximum number of tokens possible to generate for a model.
476-
477-        Args:
478-            modelname: The modelname we want to know the context size for.
479-
480-        Returns:
481-            The maximum context size
482-
483-        Example:
484-            .. code-block:: python
485-
486-                max_tokens = openai.modelname_to_contextsize("text-davinci-003")
487-        """
488-        model_token_mapping = {
489-            "gpt-4": 8192,
490-            "gpt-4-0314": 8192,
491-            "gpt-4-32k": 32768,
492-            "gpt-4-32k-0314": 32768,
493-            "gpt-3.5-turbo": 4096,
494-            "gpt-3.5-turbo-0301": 4096,
495-            "text-ada-001": 2049,
496-            "ada": 2049,
497-            "text-babbage-001": 2040,
498-            "babbage": 2049,
499-            "text-curie-001": 2049,
500-            "curie": 2049,
501-            "davinci": 2049,
502-            "text-davinci-003": 4097,
503-            "text-davinci-002": 4097,
504-            "code-davinci-002": 8001,
505-            "code-davinci-001": 8001,
506-            "code-cushman-002": 2048,
507-            "code-cushman-001": 2048,
508-        }
509-
510-        context_size = model_token_mapping.get(modelname, None)
511-
512-        if context_size is None:
513-            raise ValueError(
514-                f"Unknown model: {modelname}. Please provide a valid OpenAI model name."
515-                "Known models are: " + ", ".join(model_token_mapping.keys())
516-            )
517-
518-        return context_size
519-
520-    def max_tokens_for_prompt(self, prompt: str) -> int:
521-        """Calculate the maximum number of tokens possible to generate for a prompt.
522-
523-        Args:
524-            prompt: The prompt to pass into the model.
525-
526-        Returns:
527-            The maximum number of tokens to generate for a prompt.
528-
529-        Example:
530-            .. code-block:: python
531-
532-                max_tokens = openai.max_token_for_prompt("Tell me a joke.")
533-        """
534-        num_tokens = self.get_num_tokens(prompt)
535-
536-        # get max context size for model by name
537-        max_size = self.modelname_to_contextsize(self.model_name)
538-        return max_size - num_tokens
539-
540-
541-class OpenAI(BaseOpenAI):
542-    """Wrapper around OpenAI large language models.
543-
544-    To use, you should have the ``openai`` python package installed, and the
"""Integration tests for the langchain tracer module."""
import asyncio

import pytest

from langchain.agents import AgentType, initialize_agent, load_tools
from langchain.callbacks import get_openai_callback
from langchain.llms import OpenAI


@pytest.mark.asyncio
async def test_openai_callback() -> None:
    llm = OpenAI(temperature=0)
    with get_openai_callback() as cb:
        llm("What is the square root of 4?")

    total_tokens = cb.total_tokens
    assert total_tokens > 0

    with get_openai_callback() as cb:
        llm("What is the square root of 4?")
        llm("What is the square root of 4?")

    assert cb.total_tokens == total_tokens * 2

    with get_openai_callback() as cb:
        await asyncio.gather(
            *[llm.agenerate(["What is the square root of 4?"]) for _ in range(3)]
        )

    assert cb.total_tokens == total_tokens * 3

    task = asyncio.create_task(llm.agenerate(["What is the square root of 4?"]))
    with get_openai_callback() as cb:
        await llm.agenerate(["What is the square root of 4?"])

    await task
    assert cb.total_tokens == total_tokens


def test_openai_callback_agent() -> None:
    llm = OpenAI(temperature=0)
    tools = load_tools(["serpapi", "llm-math"], llm=llm)
    agent = initialize_agent(
        tools, llm, agent=AgentType.ZERO_SHOT_REACT_DESCRIPTION, verbose=True
    )
    with get_openai_callback() as cb:
        agent.run(
            "Who is Olivia Wilde's boyfriend? "
            "What is his current age raised to the 0.23 power?"
        )
        print(f"Total Tokens: {cb.total_tokens}")
        print(f"Prompt Tokens: {cb.prompt_tokens}")
        print(f"Completion Tokens: {cb.completion_tokens}")
        print(f"Total Cost (USD): ${cb.total_cost}")

~~~

#### 3. bash

~~~
cd /testbed; grep -rnE "model_name|modelname|encoding_for_model" langchain/llms/openai.py langchain/chat_models/*openai*.py; grep -rn "llm_output" langchain --include=*.py | head -30; ls tests/unit_tests/llms; grep -rn "modelname_to_contextsize\|max_tokens_for_prompt" langchain tests | grep -v "^Binary"; grep -rnil "fine-tun\|finetun" docs --include=*.ipynb --include=*.md --include=*.rst | head; python -c "import openai, tiktoken; print(openai.__version__, tiktoken.__version__)"
~~~

#### 4. bash

~~~
cd /testbed; sed -n 1,40p tests/unit_tests/callbacks/test_callback_manager.py; sed -n 100,215p langchain/llms/openai.py; sed -n 415,475p langchain/llms/openai.py; grep -rn "openai" tests/unit_tests --include=*.py -il
~~~

**Result 3**

~~~
exit code 1, 2.4s
langchain/llms/openai.py:127:    model_name: str = "text-davinci-003"
langchain/llms/openai.py:167:        model_name = data.get("model_name", "")
langchain/llms/openai.py:168:        if model_name.startswith("gpt-3.5-turbo") or model_name.startswith("gpt-4"):
langchain/llms/openai.py:394:        llm_output = {"token_usage": token_usage, "model_name": self.model_name}
langchain/llms/openai.py:442:        return {**{"model_name": self.model_name}, **self._default_params}
langchain/llms/openai.py:463:        enc = tiktoken.encoding_for_model(self.model_name)
langchain/llms/openai.py:474:    def modelname_to_contextsize(self, modelname: str) -> int:
langchain/llms/openai.py:478:            modelname: The modelname we want to know the context size for.
langchain/llms/openai.py:486:                max_tokens = openai.modelname_to_contextsize("text-davinci-003")
langchain/llms/openai.py:510:        context_size = model_token_mapping.get(modelname, None)
langchain/llms/openai.py:514:                f"Unknown model: {modelname}. Please provide a valid OpenAI model name."
langchain/llms/openai.py:537:        max_size = self.modelname_to_contextsize(self.model_name)
langchain/llms/openai.py:554:            openai = OpenAI(model_name="text-davinci-003")
langchain/llms/openai.py:559:        return {**{"model": self.model_name}, **super()._invocation_params}
langchain/llms/openai.py:575:            openai = AzureOpenAI(model_name="text-davinci-003")
langchain/llms/openai.py:611:            openaichat = OpenAIChat(model_name="gpt-3.5-turbo")
langchain/llms/openai.py:615:    model_name: str = "gpt-3.5-turbo"
langchain/llms/openai.py:707:        params: Dict[str, Any] = {**{"model": self.model_name}, **self._default_params}
langchain/llms/openai.py:741:                "model_name": self.model_name,
langchain/llms/openai.py:778:                "model_name": self.model_name,
langchain/llms/openai.py:790:        return {**{"model_name": self.model_name}, **self._default_params}
langchain/llms/openai.py:811:        enc = tiktoken.encoding_for_model("gpt-3.5-turbo")
langchain/chat_models/openai.py:111:            openai = ChatOpenAI(model_name="gpt-3.5-turbo")
langchain/chat_models/openai.py:115:    model_name: str = "gpt-3.5-turbo"
langchain/chat_models/openai.py:194:            "model": self.model_name,
langchain/chat_models/openai.py:246:        return {"token_usage": overall_token_usage, "model_name": self.model_name}
langchain/chat_models/openai.py:277:        params: Dict[str, Any] = {**{"model": self.model_name}, **self._default_params}
langchain/chat_models/openai.py:291:        llm_output = {"token_usage": response["usage"], "model_name": self.model_name}
langchain/chat_models/openai.py:326:        return {**{"model_name": self.model_name}, **self._default_params}
langchain/chat_models/openai.py:342:        enc = tiktoken.encoding_for_model(self.model_name)
langchain/chat_models/openai.py:364:        model = self.model_name
langchain/chat_models/openai.py:376:            encoding = tiktoken.encoding_for_model(model)
langchain/chat_models/promptlayer_openai.py:33:            openai = PromptLayerChatOpenAI(model_name="gpt-3.5-turbo")
langchain/llms/promptlayer_openai.py:56:                "llm_output": generated_responses.llm_output,
langchain/llms/promptlayer_openai.py:94:                "llm_output": generated_responses.llm_output,
langchain/llms/promptlayer_openai.py:160:                "llm_output": generated_responses.llm_output,
langchain/llms/promptlayer_openai.py:198:                "llm_output": generated_responses.llm_output,
langchain/llms/openai.py:394:        llm_output = {"token_usage": token_usage, "model_name": self.model_name}
langchain/llms/openai.py:395:        return LLMResult(generations=generations, llm_output=llm_output)
langchain/llms/openai.py:739:            llm_output = {
langchain/llms/openai.py:747:                llm_output=llm_output,
langchain/llms/openai.py:776:            llm_output = {
langchain/llms/openai.py:784:                llm_output=llm_output,
langchain/llms/base.py:61:    llm_output = new_results.llm_output
langchain/llms/base.py:62:    return llm_output
langchain/llms/base.py:201:            llm_output = update_cache(
langchain/llms/base.py:205:            llm_output = {}
langchain/llms/base.py:207:        return LLMResult(generations=generations, llm_output=llm_output)
langchain/llms/base.py:268:            llm_output = update_cache(
langchain/llms/base.py:272:            llm_output = {}
langchain/llms/base.py:274:        return LLMResult(generations=generations, llm_output=llm_output)
langchain/chat_models/openai.py:234:    def _combine_llm_outputs(self, llm_outputs: List[Optional[dict]]) -> dict:
langchain/chat_models/openai.py:236:        for output in llm_outputs:
langchain/chat_models/openai.py:291:        llm_output = {"token_usage": response["usage"], "model_name": self.model_name}
langchain/chat_models/openai.py:292:        return ChatResult(generations=generations, llm_output=llm_output)
langchain/chat_models/base.py:58:    def _combine_llm_outputs(self, llm_outputs: List[Optional[dict]]) -> dict:
langchain/chat_models/base.py:90:        llm_output = self._combine_llm_outputs([res.llm_output for res in results])
langchain/chat_models/base.py:92:        output = LLMResult(generations=generations, llm_output=llm_output)
langchain/chat_models/base.py:127:        llm_output = self._combine_llm_outputs([res.llm_output for res in results])
langchain/chat_models/base.py:129:        output = LLMResult(generations=generations, llm_output=llm_output)
langchain/callbacks/openai_info.py:82:        if response.llm_output is not None:
langchain/callbacks/openai_info.py:84:            if "token_usage" in response.llm_output:
langchain/callbacks/openai_info.py:85:                token_usage = response.llm_output["token_usage"]
__init__.py
fake_llm.py
test_base.py
test_callbacks.py
test_loading.py
test_utils.py
/usr/bin/grep: langchain/llms/__pycache__/openai.cpython-39.pyc: binary file matches
/usr/bin/grep: langchain/__pycache__/text_splitter.cpython-39.pyc: binary file matches
langchain/llms/openai.py:368:            params["max_tokens"] = self.max_tokens_for_prompt(prompts[0])
langchain/llms/openai.py:474:    def modelname_to_contextsize(self, modelname: str) -> int:
langchain/llms/openai.py:486:                max_tokens = openai.modelname_to_contextsize("text-davinci-003")
langchain/llms/openai.py:520:    def max_tokens_for_prompt(self, prompt: str) -> int:
langchain/llms/openai.py:537:        max_size = self.modelname_to_contextsize(self.model_name)
langchain/text_splitter.py:155:                "This is needed in order to calculate max_tokens_for_prompt. "
tests/integration_tests/llms/test_openai.py:216:def test_openai_modelname_to_contextsize_valid() -> None:
tests/integration_tests/llms/test_openai.py:218:    assert OpenAI().modelname_to_contextsize("davinci") == 2049
tests/integration_tests/llms/test_openai.py:221:def test_openai_modelname_to_contextsize_invalid() -> None:
tests/integration_tests/llms/test_openai.py:224:        OpenAI().modelname_to_contextsize("foobar")
docs/ecosystem/deeplake.md
docs/modules/models/llms/integrations/forefrontai_example.ipynb
docs/modules/agents/agent_executors/examples/sharedmemory_for_tools.ipynb
docs/modules/agents/tools/examples/searx_search.ipynb
docs/modules/agents/toolkits/examples/json.ipynb
docs/modules/agents/toolkits/examples/openapi.ipynb
Traceback (most recent call last):
  File "<string>", line 1, in <module>
ModuleNotFoundError: No module named 'tiktoken'

~~~

**Result 4**

~~~
exit code 1, 0.4s
"""Test CallbackManager."""
from typing import List, Tuple

import pytest

from langchain.callbacks.base import BaseCallbackHandler
from langchain.callbacks.manager import AsyncCallbackManager, CallbackManager
from langchain.callbacks.stdout import StdOutCallbackHandler
from langchain.schema import AgentAction, AgentFinish, LLMResult
from tests.unit_tests.callbacks.fake_callback_handler import (
    BaseFakeCallbackHandler,
    FakeAsyncCallbackHandler,
    FakeCallbackHandler,
)


def _test_callback_manager(
    manager: CallbackManager, *handlers: BaseFakeCallbackHandler
) -> None:
    """Test the CallbackManager."""
    run_manager = manager.on_llm_start({}, [])
    run_manager.on_llm_end(LLMResult(generations=[]))
    run_manager.on_llm_error(Exception())
    run_manager.on_llm_new_token("foo")
    run_manager.on_text("foo")

    run_manager_chain = manager.on_chain_start({"name": "foo"}, {})
    run_manager_chain.on_chain_end({})
    run_manager_chain.on_chain_error(Exception())
    run_manager_chain.on_agent_action(AgentAction(tool_input="foo", log="", tool=""))
    run_manager_chain.on_agent_finish(AgentFinish(log="", return_values={}))
    run_manager_chain.on_text("foo")

    run_manager_tool = manager.on_tool_start({}, "")
    run_manager_tool.on_tool_end("")
    run_manager_tool.on_tool_error(Exception())
    run_manager_tool.on_text("foo")
    _check_num_calls(handlers)


    retry_decorator = _create_retry_decorator(llm)

    @retry_decorator
    def _completion_with_retry(**kwargs: Any) -> Any:
        return llm.client.create(**kwargs)

    return _completion_with_retry(**kwargs)


async def acompletion_with_retry(
    llm: Union[BaseOpenAI, OpenAIChat], **kwargs: Any
) -> Any:
    """Use tenacity to retry the async completion call."""
    retry_decorator = _create_retry_decorator(llm)

    @retry_decorator
    async def _completion_with_retry(**kwargs: Any) -> Any:
        # Use OpenAI's async api https://github.com/openai/openai-python#async-api
        return await llm.client.acreate(**kwargs)

    return await _completion_with_retry(**kwargs)


class BaseOpenAI(BaseLLM):
    """Wrapper around OpenAI large language models."""

    client: Any  #: :meta private:
    model_name: str = "text-davinci-003"
    """Model name to use."""
    temperature: float = 0.7
    """What sampling temperature to use."""
    max_tokens: int = 256
    """The maximum number of tokens to generate in the completion.
    -1 returns as many tokens as possible given the prompt and
    the models maximal context size."""
    top_p: float = 1
    """Total probability mass of tokens to consider at each step."""
    frequency_penalty: float = 0
    """Penalizes repeated tokens according to frequency."""
    presence_penalty: float = 0
    """Penalizes repeated tokens."""
    n: int = 1
    """How many completions to generate for each prompt."""
    best_of: int = 1
    """Generates best_of completions server-side and returns the "best"."""
    model_kwargs: Dict[str, Any] = Field(default_factory=dict)
    """Holds any model parameters valid for `create` call not explicitly specified."""
    openai_api_key: Optional[str] = None
    openai_api_base: Optional[str] = None
    openai_organization: Optional[str] = None
    batch_size: int = 20
    """Batch size to use when passing multiple documents to generate."""
    request_timeout: Optional[Union[float, Tuple[float, float]]] = None
    """Timeout for requests to OpenAI completion API. Default is 600 seconds."""
    logit_bias: Optional[Dict[str, float]] = Field(default_factory=dict)
    """Adjust the probability of specific tokens being generated."""
    max_retries: int = 6
    """Maximum number of retries to make when generating."""
    streaming: bool = False
    """Whether to stream the results or not."""
    allowed_special: Union[Literal["all"], AbstractSet[str]] = set()
    """Set of special tokens that are allowed。"""
    disallowed_special: Union[Literal["all"], Collection[str]] = "all"
    """Set of special tokens that are not allowed。"""

    def __new__(cls, **data: Any) -> Union[OpenAIChat, BaseOpenAI]:  # type: ignore
        """Initialize the OpenAI object."""
        model_name = data.get("model_name", "")
        if model_name.startswith("gpt-3.5-turbo") or model_name.startswith("gpt-4"):
            warnings.warn(
                "You are trying to use a chat model. This way of initializing it is "
                "no longer supported. Instead, please use: "
                "`from langchain.chat_models import ChatOpenAI`"
            )
            return OpenAIChat(**data)
        return super().__new__(cls)

    class Config:
        """Configuration for this pydantic object."""

        extra = Extra.ignore

    @root_validator(pre=True)
    def build_extra(cls, values: Dict[str, Any]) -> Dict[str, Any]:
        """Build extra kwargs from additional params that were passed in."""
        all_required_field_names = {field.alias for field in cls.__fields__.values()}

        extra = values.get("model_kwargs", {})
        for field_name in list(values):
            if field_name not in all_required_field_names:
                if field_name in extra:
                    raise ValueError(f"Found {field_name} supplied twice.")
                logger.warning(
                    f"""WARNING! {field_name} is not default parameter.
                    {field_name} was transfered to model_kwargs.
                    Please confirm that {field_name} is what you intended."""
                )
                extra[field_name] = values.pop(field_name)
        values["model_kwargs"] = extra
        return values

    @root_validator()
    def validate_environment(cls, values: Dict) -> Dict:
        """Validate that api key and python package exists in environment."""
        openai_api_key = get_from_dict_or_env(
            values, "openai_api_key", "OPENAI_API_KEY"
        )
        openai_api_base = get_from_dict_or_env(
            values,
            "openai_api_base",
            "OPENAI_API_BASE",
            default="",
        )
        openai_organization = get_from_dict_or_env(
            values,
            "openai_organization",
                    yield token
        """
        params = self.prep_streaming_params(stop)
        generator = self.client.create(prompt=prompt, **params)

        return generator

    def prep_streaming_params(self, stop: Optional[List[str]] = None) -> Dict[str, Any]:
        """Prepare the params for streaming."""
        params = self._invocation_params
        if params["best_of"] != 1:
            raise ValueError("OpenAI only supports best_of == 1 for streaming")
        if stop is not None:
            if "stop" in params:
                raise ValueError("`stop` found in both the input and default params.")
            params["stop"] = stop
        params["stream"] = True
        return params

    @property
    def _invocation_params(self) -> Dict[str, Any]:
        """Get the parameters used to invoke the model."""
        return self._default_params

    @property
    def _identifying_params(self) -> Mapping[str, Any]:
        """Get the identifying parameters."""
        return {**{"model_name": self.model_name}, **self._default_params}

    @property
    def _llm_type(self) -> str:
        """Return type of llm."""
        return "openai"

    def get_num_tokens(self, text: str) -> int:
        """Calculate num tokens with tiktoken package."""
        # tiktoken NOT supported for Python < 3.8
        if sys.version_info[1] < 8:
            return super().get_num_tokens(text)
        try:
            import tiktoken
        except ImportError:
            raise ValueError(
                "Could not import tiktoken python package. "
                "This is needed in order to calculate get_num_tokens. "
                "Please install it with `pip install tiktoken`."
            )

        enc = tiktoken.encoding_for_model(self.model_name)

        tokenized_text = enc.encode(
            text,
            allowed_special=self.allowed_special,
            disallowed_special=self.disallowed_special,
        )

        # calculate the number of tokens in the encoded text
        return len(tokenized_text)

    def modelname_to_contextsize(self, modelname: str) -> int:
        """Calculate the maximum number of tokens possible to generate for a model.

~~~

#### 5. create

~~~
{
 "path": "tests/unit_tests/callbacks/test_openai_info.py",
 "content": "\"\"\"Test the OpenAI callback handler.\"\"\"\nfrom typing import Any, Dict\n\nimport pytest\n\nfrom langchain.callbacks import get_openai_callback\nfrom langchain.callbacks.manager import CallbackManager\nfrom langchain.callbacks.openai_info import (\n    OpenAICallbackHandler,\n    get_openai_model_cost_per_1k_tokens,\n)\nfrom langchain.llms.openai import BaseOpenAI\nfrom langchain.schema import LLMResult\n\n\n@pytest.fixture\ndef handler() -> OpenAICallbackHandler:\n    return OpenAICallbackHandler()\n\n\ndef _result(**llm_output: Any) -> LLMResult:\n    token_usage: Dict[str, int] = {\n        \"prompt_tokens\": 2000,\n        \"completion_tokens\": 1000,\n        \"total_tokens\": 3000,\n    }\n    return LLMResult(\n        generations=[], llm_output={\"token_usage\": token_usage, **llm_output}\n    )\n\n\ndef _check_usage(handler: OpenAICallbackHandler) -> None:\n    assert handler.successful_requests == 1\n    assert handler.total_tokens == 3000\n    assert handler.prompt_tokens == 2000\n    assert handler.completion_tokens == 1000\n\n\ndef test_on_llm_end(handler: OpenAICallbackHandler) -> None:\n    handler.on_llm_end(_result(model_name=BaseOpenAI.__fields__[\"model_name\"].default))\n    _check_usage(handler)\n    assert handler.total_cost == pytest.approx(0.06)\n\n\ndef test_on_llm_end_completion_priced_separately(\n    handler: OpenAICallbackHandler,\n) -> None:\n    handler.on_llm_end(_result(model_name=\"gpt-4\"))\n    _check_usage(handler)\n    assert handler.total_cost == pytest.approx(0.12)\n\n\n# \"FT_MODEL\" is the name used in the issue.\n@pytest.mark.parametrize(\"model_name\", [\"FT_MODEL\", \"foo-bar\", \"foo:ft-org-2023\", \"\"])\ndef test_on_llm_end_unknown_model(\n    handler: OpenAICallbackHandler, model_name: str\n) -> None:\n    \"\"\"Tokens are counted even if the price of the model is not known.\"\"\"\n    handler.on_llm_end(_result(model_name=model_name))\n    _check_usage(handler)\n    assert handler.total_cost == 0\n\n\ndef test_on_llm_end_no_model_name(handler: OpenAICallbackHandler) -> None:\n    handler.on_llm_end(_result())\n    _check_usage(handler)\n    assert handler.total_cost == 0\n\n\n@pytest.mark.parametrize(\n    \"model_name,cost_per_1k\",\n    [\n        (\"ada:ft-your-org:custom-model-name-2022-02-15-04-21-04\", 0.0016),\n        (\"babbage:ft-your-org-2022-02-15-04-21-04\", 0.0024),\n        (\"curie:ft-your-org-2022-02-15-04-21-04\", 0.012),\n        (\"davinci:ft-your-org-2022-02-15-04-21-04\", 0.12),\n    ],\n)\ndef test_on_llm_end_finetuned_model(\n    handler: OpenAICallbackHandler, model_name: str, cost_per_1k: float\n) -> None:\n    assert get_openai_model_cost_per_1k_tokens(model_name) == cost_per_1k\n    assert (\n        get_openai_model_cost_per_1k_tokens(model_name, is_completion=True)\n        == cost_per_1k\n    )\n    handler.on_llm_end(_result(model_name=model_name))\n    _check_usage(handler)\n    assert handler.total_cost == pytest.approx(3 * cost_per_1k)\n\n\ndef test_get_openai_callback_finetuned_model() -> None:\n    with get_openai_callback() as cb:\n        run_manager = CallbackManager.configure().on_llm_start({}, [\"QUERY\"])\n        run_manager.on_llm_end(_result(model_name=\"FT_MODEL\"))\n    _check_usage(cb)\n\n\ndef test_cost_unknown_model_raises() -> None:\n    with pytest.raises(ValueError, match=\"Unknown model: foo-bar\"):\n        get_openai_model_cost_per_1k_tokens(\"foo-bar\")\n"
}
~~~

**Result 5**

~~~
Created tests/unit_tests/callbacks/test_openai_info.py. (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. create

~~~
{
 "path": "tests/unit_tests/llms/test_openai.py",
 "content": "\"\"\"Test OpenAI model name handling that needs no API access.\"\"\"\nimport sys\nfrom types import SimpleNamespace\nfrom typing import Any\nfrom unittest.mock import MagicMock\n\nimport pytest\n\nfrom langchain.llms.openai import BaseOpenAI\n\nFINETUNED = \"curie:ft-your-org:custom-name-2022-02-15-04-21-04\"\n\n\n@pytest.mark.parametrize(\"base\", [\"ada\", \"babbage\", \"curie\", \"davinci\"])\ndef test_modelname_to_contextsize_finetuned(base: str) -> None:\n    llm = BaseOpenAI.construct()\n    size = llm.modelname_to_contextsize(base)\n    assert llm.modelname_to_contextsize(f\"{base}:ft-your-org-2022-02-15\") == size\n\n\n@pytest.mark.parametrize(\"name\", [\"foobar\", \"foobar:ft-your-org-2022-02-15\"])\ndef test_modelname_to_contextsize_invalid(name: str) -> None:\n    with pytest.raises(ValueError, match=f\"Unknown model: {name}\"):\n        BaseOpenAI.construct().modelname_to_contextsize(name)\n\n\ndef test_max_tokens_for_prompt_finetuned(monkeypatch: Any) -> None:\n    encoding_for_model = MagicMock()\n    encoding_for_model.return_value.encode.return_value = [1, 2, 3]\n    monkeypatch.setitem(\n        sys.modules, \"tiktoken\", SimpleNamespace(encoding_for_model=encoding_for_model)\n    )\n    llm = BaseOpenAI.construct(model_name=FINETUNED)\n    assert llm.max_tokens_for_prompt(\"QUERY\") == 2049 - 3\n    encoding_for_model.assert_called_once_with(\"curie\")\n"
}
~~~

**Result 6**

~~~
Created tests/unit_tests/llms/test_openai.py. (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. bash

~~~
cd /testbed; python -m pytest -q tests/unit_tests/callbacks/test_openai_info.py tests/unit_tests/llms/test_openai.py 2>&1 | tail -40
~~~

**Result 7**

~~~
exit code 0, 4.6s
            "ada": 2049,
            "text-babbage-001": 2040,
            "babbage": 2049,
            "text-curie-001": 2049,
            "curie": 2049,
            "davinci": 2049,
            "text-davinci-003": 4097,
            "text-davinci-002": 4097,
            "code-davinci-002": 8001,
            "code-davinci-001": 8001,
            "code-cushman-002": 2048,
            "code-cushman-001": 2048,
        }

        context_size = model_token_mapping.get(modelname, None)

        if context_size is None:
>           raise ValueError(
                f"Unknown model: {modelname}. Please provide a valid OpenAI model name."
                "Known models are: " + ", ".join(model_token_mapping.keys())
            )
E           ValueError: Unknown model: curie:ft-your-org:custom-name-2022-02-15-04-21-04. Please provide a valid OpenAI model name.Known models are: gpt-4, gpt-4-0314, gpt-4-32k, gpt-4-32k-0314, gpt-3.5-turbo, gpt-3.5-turbo-0301, text-ada-001, ada, text-babbage-001, babbage, text-curie-001, curie, davinci, text-davinci-003, text-davinci-002, code-davinci-002, code-davinci-001, code-cushman-002, code-cushman-001

langchain/llms/openai.py:513: ValueError
=========================== short test summary info ============================
FAILED tests/unit_tests/callbacks/test_openai_info.py::test_on_llm_end_unknown_model[FT_MODEL]
FAILED tests/unit_tests/callbacks/test_openai_info.py::test_on_llm_end_unknown_model[foo-bar]
FAILED tests/unit_tests/callbacks/test_openai_info.py::test_on_llm_end_unknown_model[foo:ft-org-2023]
FAILED tests/unit_tests/callbacks/test_openai_info.py::test_on_llm_end_unknown_model[]
FAILED tests/unit_tests/callbacks/test_openai_info.py::test_on_llm_end_finetuned_model[ada:ft-your-org:custom-model-name-2022-02-15-04-21-04-0.0016]
FAILED tests/unit_tests/callbacks/test_openai_info.py::test_on_llm_end_finetuned_model[babbage:ft-your-org-2022-02-15-04-21-04-0.0024]
FAILED tests/unit_tests/callbacks/test_openai_info.py::test_on_llm_end_finetuned_model[curie:ft-your-org-2022-02-15-04-21-04-0.012]
FAILED tests/unit_tests/callbacks/test_openai_info.py::test_on_llm_end_finetuned_model[davinci:ft-your-org-2022-02-15-04-21-04-0.12]
FAILED tests/unit_tests/callbacks/test_openai_info.py::test_get_openai_callback_finetuned_model
FAILED tests/unit_tests/llms/test_openai.py::test_modelname_to_contextsize_finetuned[ada]
FAILED tests/unit_tests/llms/test_openai.py::test_modelname_to_contextsize_finetuned[babbage]
FAILED tests/unit_tests/llms/test_openai.py::test_modelname_to_contextsize_finetuned[curie]
FAILED tests/unit_tests/llms/test_openai.py::test_modelname_to_contextsize_finetuned[davinci]
FAILED tests/unit_tests/llms/test_openai.py::test_max_tokens_for_prompt_finetuned
14 failed, 6 passed in 3.17s

~~~

**Assistant**

~~~
The tests fail for the reason in the issue. Now the fix.
~~~

#### 8. edit

~~~
{
 "path": "langchain/callbacks/openai_info.py",
 "old": ") -> float:\n    model_cost_mapping = {",
 "new": ") -> float:\n    \"\"\"Get the cost in USD per 1K tokens of an OpenAI model.\n\n    Fine-tuned models, named like ``curie:ft-your-org-2023-05-01-00-00-00``, are\n    priced by the base model they were trained from.\n\n    Args:\n        model_name: Name of the model.\n        is_completion: Whether the tokens are completion or prompt tokens.\n\n    Returns:\n        The cost per 1K tokens.\n\n    Raises:\n        ValueError: If the price of the model is not known.\n    \"\"\"\n    model_cost_mapping = {"
}
~~~

**Result 8**

~~~
Edited langchain/callbacks/openai_info.py (1 replacement(s)).
~~~

#### 9. edit

~~~
{
 "path": "langchain/callbacks/openai_info.py",
 "old": "        \"text-davinci-003\": 0.02,\n        \"text-davinci-002\": 0.02,\n        \"code-davinci-002\": 0.02,\n    }\n\n    cost = model_cost_mapping.get(\n        model_name.lower()\n        + (\"-completion\" if is_completion and model_name.startswith(\"gpt-4\") else \"\"),\n        None,\n    )",
 "new": "        \"davinci\": 0.02,\n        \"text-davinci-003\": 0.02,\n        \"text-davinci-002\": 0.02,\n        \"code-davinci-002\": 0.02,\n        \"ada-finetuned\": 0.0016,\n        \"babbage-finetuned\": 0.0024,\n        \"curie-finetuned\": 0.012,\n        \"davinci-finetuned\": 0.12,\n    }\n\n    base_model, finetune_separator, _ = model_name.lower().partition(\":ft-\")\n    if finetune_separator:\n        cost_key = base_model + \"-finetuned\"\n    elif is_completion and base_model.startswith(\"gpt-4\"):\n        cost_key = base_model + \"-completion\"\n    else:\n        cost_key = base_model\n\n    cost = model_cost_mapping.get(cost_key)"
}
~~~

**Result 9**

~~~
Edited langchain/callbacks/openai_info.py (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "langchain/callbacks/openai_info.py",
 "old": "                    completion_cost = get_openai_model_cost_per_1k_tokens(\n                        response.llm_output[\"model_name\"], is_completion=True\n                    ) * (token_usage.get(\"completion_tokens\", 0) / 1000)\n                    prompt_cost = get_openai_model_cost_per_1k_tokens(\n                        response.llm_output[\"model_name\"]\n                    ) * (token_usage.get(\"prompt_tokens\", 0) / 1000)\n\n                    self.total_cost += prompt_cost + completion_cost\n",
 "new": "                    model_name = response.llm_output[\"model_name\"]\n                    try:\n                        completion_cost = get_openai_model_cost_per_1k_tokens(\n                            model_name, is_completion=True\n                        ) * (token_usage.get(\"completion_tokens\", 0) / 1000)\n                        prompt_cost = get_openai_model_cost_per_1k_tokens(\n                            model_name\n                        ) * (token_usage.get(\"prompt_tokens\", 0) / 1000)\n                    except ValueError:\n                        # The price is not known, but the tokens still count.\n                        pass\n                    else:\n                        self.total_cost += prompt_cost + completion_cost\n"
}
~~~

**Result 10**

~~~
Edited langchain/callbacks/openai_info.py (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "langchain/llms/openai.py",
 "old": "        enc = tiktoken.encoding_for_model(self.model_name)\n",
 "new": "        # fine-tuned models (\"curie:ft-...\") use the encoding of their base model\n        enc = tiktoken.encoding_for_model(self.model_name.split(\":ft-\")[0])\n"
}
~~~

**Result 11**

~~~
Edited langchain/llms/openai.py (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "langchain/llms/openai.py",
 "old": "        context_size = model_token_mapping.get(modelname, None)\n",
 "new": "        # fine-tuned models (\"curie:ft-...\") have the context size of their base model\n        context_size = model_token_mapping.get(modelname.split(\":ft-\")[0], None)\n"
}
~~~

**Result 12**

~~~
Edited langchain/llms/openai.py (1 replacement(s)).
~~~

#### 13. bash

~~~
{
 "command": "cd /testbed; python -m pytest -q tests/unit_tests 2>&1 | tail -15; F=\"langchain/callbacks/openai_info.py langchain/llms/openai.py tests/unit_tests/callbacks/test_openai_info.py tests/unit_tests/llms/test_openai.py\"; black --check $F; ruff $F; mypy $F 2>&1 | tail -5; git diff langchain",
 "timeout_s": 600
}
~~~

**Result 13**

~~~
exit code 0, 3.8s
    @pytest.mark.asyncio

tests/unit_tests/tools/shell/test_shell.py:33
  /testbed/tests/unit_tests/tools/shell/test_shell.py:33: PytestUnknownMarkWarning: Unknown pytest.mark.asyncio - is this a typo?  You can register custom marks to avoid this warning - for details, see https://docs.pytest.org/en/stable/how-to/mark.html
    @pytest.mark.asyncio

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
ERROR tests/unit_tests/callbacks/tracers/test_tracer.py
ERROR tests/unit_tests/chains/query_constructor/test_parser.py
ERROR tests/unit_tests/document_loader/test_csv_loader.py
ERROR tests/unit_tests/test_depedencies.py
ERROR tests/unit_tests/utilities/test_loading.py
!!!!!!!!!!!!!!!!!!! Interrupted: 5 errors during collection !!!!!!!!!!!!!!!!!!!!
4 warnings, 5 errors in 2.98s
/usr/bin/bash: line 1: black: command not found
/usr/bin/bash: line 1: ruff: command not found
/usr/bin/bash: line 1: mypy: command not found
diff --git a/langchain/callbacks/openai_info.py b/langchain/callbacks/openai_info.py
index 3c77f1f2..619a5f4c 100644
--- a/langchain/callbacks/openai_info.py
+++ b/langchain/callbacks/openai_info.py
@@ -8,6 +8,21 @@ from langchain.schema import AgentAction, AgentFinish, LLMResult
 def get_openai_model_cost_per_1k_tokens(
     model_name: str, is_completion: bool = False
 ) -> float:
+    """Get the cost in USD per 1K tokens of an OpenAI model.
+
+    Fine-tuned models, named like ``curie:ft-your-org-2023-05-01-00-00-00``, are
+    priced by the base model they were trained from.
+
+    Args:
+        model_name: Name of the model.
+        is_completion: Whether the tokens are completion or prompt tokens.
+
+    Returns:
+        The cost per 1K tokens.
+
+    Raises:
+        ValueError: If the price of the model is not known.
+    """
     model_cost_mapping = {
         "gpt-4": 0.03,
         "gpt-4-0314": 0.03,
@@ -25,16 +40,25 @@ def get_openai_model_cost_per_1k_tokens(
         "babbage": 0.0005,
         "text-curie-001": 0.002,
         "curie": 0.002,
+        "davinci": 0.02,
         "text-davinci-003": 0.02,
         "text-davinci-002": 0.02,
         "code-davinci-002": 0.02,
+        "ada-finetuned": 0.0016,
+        "babbage-finetuned": 0.0024,
+        "curie-finetuned": 0.012,
+        "davinci-finetuned": 0.12,
     }

-    cost = model_cost_mapping.get(
-        model_name.lower()
-        + ("-completion" if is_completion and model_name.startswith("gpt-4") else ""),
-        None,
-    )
+    base_model, finetune_separator, _ = model_name.lower().partition(":ft-")
+    if finetune_separator:
+        cost_key = base_model + "-finetuned"
+    elif is_completion and base_model.startswith("gpt-4"):
+        cost_key = base_model + "-completion"
+    else:
+        cost_key = base_model
+
+    cost = model_cost_mapping.get(cost_key)
     if cost is None:
         raise ValueError(
             f"Unknown model: {model_name}. Please provide a valid OpenAI model name."
@@ -84,14 +108,19 @@ class OpenAICallbackHandler(BaseCallbackHandler):
             if "token_usage" in response.llm_output:
                 token_usage = response.llm_output["token_usage"]
                 if "model_name" in response.llm_output:
-                    completion_cost = get_openai_model_cost_per_1k_tokens(
-                        response.llm_output["model_name"], is_completion=True
-                    ) * (token_usage.get("completion_tokens", 0) / 1000)
-                    prompt_cost = get_openai_model_cost_per_1k_tokens(
-                        response.llm_output["model_name"]
-                    ) * (token_usage.get("prompt_tokens", 0) / 1000)
-
-                    self.total_cost += prompt_cost + completion_cost
+                    model_name = response.llm_output["model_name"]
+                    try:
+                        completion_cost = get_openai_model_cost_per_1k_tokens(
+                            model_name, is_completion=True
+                        ) * (token_usage.get("completion_tokens", 0) / 1000)
+                        prompt_cost = get_openai_model_cost_per_1k_tokens(
+                            model_name
+                        ) * (token_usage.get("prompt_tokens", 0) / 1000)
+                    except ValueError:
+                        # The price is not known, but the tokens still count.
+                        pass
+                    else:
+                        self.total_cost += prompt_cost + completion_cost

                 if "total_tokens" in token_usage:
                     self.total_tokens += token_usage["total_tokens"]
diff --git a/langchain/llms/openai.py b/langchain/llms/openai.py
index b29cbf60..b3efd094 100644
--- a/langchain/llms/openai.py
+++ b/langchain/llms/openai.py
@@ -460,7 +460,8 @@ class BaseOpenAI(BaseLLM):
                 "Please install it with `pip install tiktoken`."
             )

-        enc = tiktoken.encoding_for_model(self.model_name)
+        # fine-tuned models ("curie:ft-...") use the encoding of their base model
+        enc = tiktoken.encoding_for_model(self.model_name.split(":ft-")[0])

         tokenized_text = enc.encode(
             text,
@@ -507,7 +508,8 @@ class BaseOpenAI(BaseLLM):
             "code-cushman-001": 2048,
         }

-        context_size = model_token_mapping.get(modelname, None)
+        # fine-tuned models ("curie:ft-...") have the context size of their base model
+        context_size = model_token_mapping.get(modelname.split(":ft-")[0], None)

         if context_size is None:
             raise ValueError(

~~~

#### 14. edit

~~~
{
 "path": "langchain/callbacks/openai_info.py",
 "old": "are\n    priced by the base model they were trained from.",
 "new": "have\n    the fine-tuned usage price of their base model."
}
~~~

**Result 14**

~~~
Edited langchain/callbacks/openai_info.py (1 replacement(s)).
~~~

#### 15. bash

~~~
{
 "command": "cd /testbed; python -m pytest -q tests/unit_tests --continue-on-collection-errors 2>&1 | grep -E \"^(E  .*(Error|No module)|FAILED|ERROR)|passed\" | sort | uniq -c | head -60; python -m pytest -q tests/unit_tests/callbacks/test_openai_info.py tests/unit_tests/llms/test_openai.py | tail -3; awk 'length>88' langchain/callbacks/openai_info.py langchain/llms/openai.py",
 "timeout_s": 600
}
~~~

**Result 15**

~~~
exit code 0, 6.5s
      1 12 failed, 441 passed, 8 skipped, 9 warnings, 8 errors in 4.13s
      7 E           ImportError: jinja2 not installed, which is needed to use the jinja2_formatter. Please install it with `pip install jinja2`.
      2 E           ImportError: pexpect required for persistent bash processes. To install, run `pip install pexpect`.
      7 E           ModuleNotFoundError: No module named 'jinja2'
      2 E           ModuleNotFoundError: No module named 'pexpect'
      2 E       sqlalchemy.exc.NoSuchModuleError: Can't load plugin: sqlalchemy.dialects:duckdb
      1 E   ModuleNotFoundError: No module named 'freezegun'
      1 E   ModuleNotFoundError: No module named 'lark'
      1 E   ModuleNotFoundError: No module named 'pytest_mock'
      1 E   ModuleNotFoundError: No module named 'responses'
      1 E   ModuleNotFoundError: No module named 'toml'
      1 ERROR tests/unit_tests/callbacks/tracers/test_tracer.py
      1 ERROR tests/unit_tests/chains/query_constructor/test_parser.py
      1 ERROR tests/unit_tests/document_loader/test_csv_loader.py
      1 ERROR tests/unit_tests/prompts/test_few_shot.py::test_prompt_jinja2_extra_input_variables
      1 ERROR tests/unit_tests/prompts/test_few_shot.py::test_prompt_jinja2_functionality
      1 ERROR tests/unit_tests/prompts/test_few_shot.py::test_prompt_jinja2_missing_input_variables
      1 ERROR tests/unit_tests/test_depedencies.py
      1 ERROR tests/unit_tests/utilities/test_loading.py
      1 FAILED tests/unit_tests/agents/test_tools.py::test_create_async_tool - Failed...
      1 FAILED tests/unit_tests/callbacks/test_callback_manager.py::test_async_callback_manager
      1 FAILED tests/unit_tests/callbacks/test_callback_manager.py::test_async_callback_manager_sync_handler
      1 FAILED tests/unit_tests/prompts/test_prompt.py::test_prompt_from_jinja2_template
      1 FAILED tests/unit_tests/prompts/test_prompt.py::test_prompt_jinja2_extra_input_variables
      1 FAILED tests/unit_tests/prompts/test_prompt.py::test_prompt_jinja2_missing_input_variables
      1 FAILED tests/unit_tests/prompts/test_prompt.py::test_prompt_jinja2_wrong_input_variables
      1 FAILED tests/unit_tests/test_bash.py::test_create_bash_persistent - ImportErr...
      1 FAILED tests/unit_tests/test_bash.py::test_pwd_command_persistent - ImportErr...
      1 FAILED tests/unit_tests/test_sql_database_schema.py::test_sql_database_run - ...
      1 FAILED tests/unit_tests/test_sql_database_schema.py::test_table_info - sqlalc...
      1 FAILED tests/unit_tests/tools/shell/test_shell.py::test_shell_tool_arun - Fai...
....................                                                     [100%]
20 passed in 1.11s

~~~

**Assistant**

~~~
`get_openai_callback()` now works with fine-tuned models. All 20 of my new tests pass. In the wider unit suite, 12 tests fail and 8 error. The logged errors are packages missing from this container (jinja2, pexpect, pytest-asyncio and others), not the code I changed. I didn't run the suite without my change to compare, and `black`, `ruff` and `mypy` aren't installed here, so lint and type checks haven't been run.

**Callback (`langchain/callbacks/openai_info.py`)**
- **Fine-tuned names:** names like `curie:ft-your-org-2023-…` are now recognised for ada, babbage, curie and davinci, and priced at the fine-tuned rate. The rates per 1K tokens are $0.0016, $0.0024, $0.012 and $0.12. I entered these from memory of OpenAI's pricing at the time, with no network to check them, so please confirm them.
- **Unknown names:** a model with no known price, such as the issue's `FT_MODEL`, no longer causes an error. Its tokens are counted and it adds nothing to `total_cost`, so a cost of 0 can mean "price unknown".
- **Calling the price function directly:** `get_openai_model_cost_per_1k_tokens` still raises `ValueError` for unknown models.
- **Base `davinci`:** I added its price (also from memory), because it was missing and would otherwise have silently counted as free.

**OpenAI LLM (`langchain/llms/openai.py`)**
- This goes slightly beyond the issue. `modelname_to_contextsize` rejected fine-tuned names with the same "Unknown model" error, which would have broken `max_tokens=-1`.
- It now uses the base model's context size, and `get_num_tokens` uses the base model's encoding. `tiktoken` isn't installed here, so I tested that part with a stand-in.

The new tests are in `tests/unit_tests/callbacks/test_openai_info.py` and `tests/unit_tests/llms/test_openai.py`. They won't be part of the patch.
~~~

Session completed.
