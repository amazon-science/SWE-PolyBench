# langchain-ai__langchain-6765

Local evaluation result: resolved.

Submitted patch SHA-256: `ea0535e17bdd46a3401ee72ed0422dd7c595067741013a58776163ccf89a0709`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git status --short | head; git log --oneline | head -3; cat langchain/agents/initialize.py langchain/agents/agent_types.py; ls tests/unit_tests/agents; grep -rn "initialize_agent(" --include=*.py . | head -40; git log --oneline -5 -- langchain/agents/initialize.py; python -c 'import langchain; print(langchain.__file__)'
~~~

#### 2. bash

~~~
cd /testbed; cat tests/unit_tests/agents/test_agent.py; grep -rnE "agent(_type)?\.value|AgentType\(|\.value\b" --include=*.py langchain | head -40; cat langchain/agents/loading.py
~~~

**Result 1**

~~~
exit code 0, 2.6s
 D .dockerignore
 M Dockerfile
ba622764 Improve performance when retrieving Notion DB pages (#6710)
ec8247ec Fixed bug in AnalyticDB Vector Store caused by upgrade SQLAlchemy version (#6736)
d84a3bcf Office365 Tool (#6306)
"""Load agent."""
from typing import Any, Optional, Sequence

from langchain.agents.agent import AgentExecutor
from langchain.agents.agent_types import AgentType
from langchain.agents.loading import AGENT_TO_CLASS, load_agent
from langchain.base_language import BaseLanguageModel
from langchain.callbacks.base import BaseCallbackManager
from langchain.tools.base import BaseTool


def initialize_agent(
    tools: Sequence[BaseTool],
    llm: BaseLanguageModel,
    agent: Optional[AgentType] = None,
    callback_manager: Optional[BaseCallbackManager] = None,
    agent_path: Optional[str] = None,
    agent_kwargs: Optional[dict] = None,
    *,
    tags: Optional[Sequence[str]] = None,
    **kwargs: Any,
) -> AgentExecutor:
    """Load an agent executor given tools and LLM.

    Args:
        tools: List of tools this agent has access to.
        llm: Language model to use as the agent.
        agent: Agent type to use. If None and agent_path is also None, will default to
            AgentType.ZERO_SHOT_REACT_DESCRIPTION.
        callback_manager: CallbackManager to use. Global callback manager is used if
            not provided. Defaults to None.
        agent_path: Path to serialized agent to use.
        agent_kwargs: Additional key word arguments to pass to the underlying agent
        tags: Tags to apply to the traced runs.
        **kwargs: Additional key word arguments passed to the agent executor

    Returns:
        An agent executor
    """
    tags_ = list(tags) if tags else []
    if agent is None and agent_path is None:
        agent = AgentType.ZERO_SHOT_REACT_DESCRIPTION
    if agent is not None and agent_path is not None:
        raise ValueError(
            "Both `agent` and `agent_path` are specified, "
            "but at most only one should be."
        )
    if agent is not None:
        if agent not in AGENT_TO_CLASS:
            raise ValueError(
                f"Got unknown agent type: {agent}. "
                f"Valid types are: {AGENT_TO_CLASS.keys()}."
            )
        tags_.append(agent.value)
        agent_cls = AGENT_TO_CLASS[agent]
        agent_kwargs = agent_kwargs or {}
        agent_obj = agent_cls.from_llm_and_tools(
            llm, tools, callback_manager=callback_manager, **agent_kwargs
        )
    elif agent_path is not None:
        agent_obj = load_agent(
            agent_path, llm=llm, tools=tools, callback_manager=callback_manager
        )
        try:
            # TODO: Add tags from the serialized object directly.
            tags_.append(agent_obj._agent_type)
        except NotImplementedError:
            pass
    else:
        raise ValueError(
            "Somehow both `agent` and `agent_path` are None, "
            "this should never happen."
        )
    return AgentExecutor.from_agent_and_tools(
        agent=agent_obj,
        tools=tools,
        callback_manager=callback_manager,
        tags=tags_,
        **kwargs,
    )
from enum import Enum


class AgentType(str, Enum):
    """Enumerator with the Agent types."""

    ZERO_SHOT_REACT_DESCRIPTION = "zero-shot-react-description"
    REACT_DOCSTORE = "react-docstore"
    SELF_ASK_WITH_SEARCH = "self-ask-with-search"
    CONVERSATIONAL_REACT_DESCRIPTION = "conversational-react-description"
    CHAT_ZERO_SHOT_REACT_DESCRIPTION = "chat-zero-shot-react-description"
    CHAT_CONVERSATIONAL_REACT_DESCRIPTION = "chat-conversational-react-description"
    STRUCTURED_CHAT_ZERO_SHOT_REACT_DESCRIPTION = (
        "structured-chat-zero-shot-react-description"
    )
    OPENAI_FUNCTIONS = "openai-functions"
    OPENAI_MULTI_FUNCTIONS = "openai-multi-functions"
__init__.py
test_agent.py
test_mrkl.py
test_public_api.py
test_react.py
test_serialization.py
test_sql.py
test_tools.py
test_types.py
./tests/integration_tests/callbacks/test_openai_callback.py:59:    agent = initialize_agent(
./tests/integration_tests/callbacks/test_langchain_tracer.py:49:        agent = initialize_agent(
./tests/integration_tests/callbacks/test_langchain_tracer.py:61:    agent = initialize_agent(
./tests/integration_tests/callbacks/test_langchain_tracer.py:75:    agent = initialize_agent(
./tests/integration_tests/callbacks/test_langchain_tracer.py:91:    agent = initialize_agent(
./tests/integration_tests/callbacks/test_langchain_tracer.py:104:    agent = initialize_agent(
./tests/integration_tests/callbacks/test_langchain_tracer.py:120:    agent = initialize_agent(
./tests/integration_tests/callbacks/test_langchain_tracer.py:143:    agent = initialize_agent(
./tests/integration_tests/callbacks/test_langchain_tracer.py:154:    agent = initialize_agent(
./tests/integration_tests/callbacks/test_streamlit_callback.py:24:    agent = initialize_agent(
./tests/integration_tests/callbacks/test_wandb_tracer.py:43:        agent = initialize_agent(
./tests/integration_tests/callbacks/test_wandb_tracer.py:57:    agent = initialize_agent(
./tests/integration_tests/callbacks/test_wandb_tracer.py:73:    agent = initialize_agent(
./tests/integration_tests/callbacks/test_wandb_tracer.py:87:    agent = initialize_agent(
./tests/integration_tests/callbacks/test_wandb_tracer.py:105:    agent = initialize_agent(
./tests/unit_tests/agents/test_serialization.py:11:    agent = initialize_agent(
./tests/unit_tests/agents/test_agent.py:65:    agent = initialize_agent(
./tests/unit_tests/agents/test_agent.py:114:    agent = initialize_agent(
./tests/unit_tests/agents/test_agent.py:163:    agent = initialize_agent(
./tests/unit_tests/agents/test_agent.py:189:    agent = initialize_agent(
./tests/unit_tests/agents/test_agent.py:220:    agent = initialize_agent(
./tests/unit_tests/agents/test_agent.py:247:    agent = initialize_agent(
./langchain/tools/jira/tool.py:23:agent = initialize_agent(
./langchain/tools/zapier/tool.py:68:agent = initialize_agent(
./langchain/agents/initialize.py:12:def initialize_agent(
./langchain/llms/openllm.py:201:            agent = initialize_agent(
9c098619 Add tags in agent initialization (#6559)
d3ec00b5 Callbacks Refactor [base] (#3256)
10dab053 Add Enum for agent types (#2321)
cb5c5d1a Harrison/base language model (#2357)
cd45adbe adding new agent types in comments (#1711)
/testbed/langchain/__init__.py

~~~

**Result 2**

~~~
exit code 0, 0.2s
"""Unit tests for agents."""

from typing import Any, List, Mapping, Optional

from langchain.agents import AgentExecutor, AgentType, initialize_agent
from langchain.agents.tools import Tool
from langchain.callbacks.manager import CallbackManagerForLLMRun
from langchain.llms.base import LLM
from tests.unit_tests.callbacks.fake_callback_handler import FakeCallbackHandler


class FakeListLLM(LLM):
    """Fake LLM for testing that outputs elements of a list."""

    responses: List[str]
    i: int = -1

    def _call(
        self,
        prompt: str,
        stop: Optional[List[str]] = None,
        run_manager: Optional[CallbackManagerForLLMRun] = None,
        **kwargs: Any,
    ) -> str:
        """Increment counter, and then return response in that index."""
        self.i += 1
        print(f"=== Mock Response #{self.i} ===")
        print(self.responses[self.i])
        return self.responses[self.i]

    def get_num_tokens(self, text: str) -> int:
        """Return number of tokens in text."""
        return len(text.split())

    @property
    def _identifying_params(self) -> Mapping[str, Any]:
        return {}

    @property
    def _llm_type(self) -> str:
        """Return type of llm."""
        return "fake_list"


def _get_agent(**kwargs: Any) -> AgentExecutor:
    """Get agent for testing."""
    bad_action_name = "BadAction"
    responses = [
        f"I'm turning evil\nAction: {bad_action_name}\nAction Input: misalignment",
        "Oh well\nFinal Answer: curses foiled again",
    ]
    fake_llm = FakeListLLM(responses=responses)
    tools = [
        Tool(
            name="Search",
            func=lambda x: x,
            description="Useful for searching",
        ),
        Tool(
            name="Lookup",
            func=lambda x: x,
            description="Useful for looking up things in a table",
        ),
    ]
    agent = initialize_agent(
        tools,
        fake_llm,
        agent=AgentType.ZERO_SHOT_REACT_DESCRIPTION,
        verbose=True,
        **kwargs,
    )
    return agent


def test_agent_bad_action() -> None:
    """Test react chain when bad action given."""
    agent = _get_agent()
    output = agent.run("when was langchain made")
    assert output == "curses foiled again"


def test_agent_stopped_early() -> None:
    """Test react chain when max iterations or max execution time is exceeded."""
    # iteration limit
    agent = _get_agent(max_iterations=0)
    output = agent.run("when was langchain made")
    assert output == "Agent stopped due to iteration limit or time limit."

    # execution time limit
    agent = _get_agent(max_execution_time=0.0)
    output = agent.run("when was langchain made")
    assert output == "Agent stopped due to iteration limit or time limit."


def test_agent_with_callbacks() -> None:
    """Test react chain with callbacks by setting verbose globally."""
    handler1 = FakeCallbackHandler()
    handler2 = FakeCallbackHandler()

    tool = "Search"
    responses = [
        f"FooBarBaz\nAction: {tool}\nAction Input: misalignment",
        "Oh well\nFinal Answer: curses foiled again",
    ]
    # Only fake LLM gets callbacks for handler2
    fake_llm = FakeListLLM(responses=responses, callbacks=[handler2])
    tools = [
        Tool(
            name="Search",
            func=lambda x: x,
            description="Useful for searching",
        ),
    ]
    agent = initialize_agent(
        tools,
        fake_llm,
        agent=AgentType.ZERO_SHOT_REACT_DESCRIPTION,
    )

    output = agent.run("when was langchain made", callbacks=[handler1])
    assert output == "curses foiled again"

    # 1 top level chain run runs, 2 LLMChain runs, 2 LLM runs, 1 tool run
    assert handler1.chain_starts == handler1.chain_ends == 3
    assert handler1.llm_starts == handler1.llm_ends == 2
    assert handler1.tool_starts == 1
    assert handler1.tool_ends == 1
    # 1 extra agent action
    assert handler1.starts == 7
    # 1 extra agent end
    assert handler1.ends == 7
    assert handler1.errors == 0
    # during LLMChain
    assert handler1.text == 2

    assert handler2.llm_starts == 2
    assert handler2.llm_ends == 2
    assert (
        handler2.chain_starts
        == handler2.tool_starts
        == handler2.tool_ends
        == handler2.chain_ends
        == 0
    )


def test_agent_tool_return_direct() -> None:
    """Test agent using tools that return directly."""
    tool = "Search"
    responses = [
        f"FooBarBaz\nAction: {tool}\nAction Input: misalignment",
        "Oh well\nFinal Answer: curses foiled again",
    ]
    fake_llm = FakeListLLM(responses=responses)
    tools = [
        Tool(
            name="Search",
            func=lambda x: x,
            description="Useful for searching",
            return_direct=True,
        ),
    ]
    agent = initialize_agent(
        tools,
        fake_llm,
        agent=AgentType.ZERO_SHOT_REACT_DESCRIPTION,
    )

    output = agent.run("when was langchain made")
    assert output == "misalignment"


def test_agent_tool_return_direct_in_intermediate_steps() -> None:
    """Test agent using tools that return directly."""
    tool = "Search"
    responses = [
        f"FooBarBaz\nAction: {tool}\nAction Input: misalignment",
        "Oh well\nFinal Answer: curses foiled again",
    ]
    fake_llm = FakeListLLM(responses=responses)
    tools = [
        Tool(
            name="Search",
            func=lambda x: x,
            description="Useful for searching",
            return_direct=True,
        ),
    ]
    agent = initialize_agent(
        tools,
        fake_llm,
        agent=AgentType.ZERO_SHOT_REACT_DESCRIPTION,
        return_intermediate_steps=True,
    )

    resp = agent("when was langchain made")
    assert resp["output"] == "misalignment"
    assert len(resp["intermediate_steps"]) == 1
    action, _action_intput = resp["intermediate_steps"][0]
    assert action.tool == "Search"


def test_agent_with_new_prefix_suffix() -> None:
    """Test agent initilization kwargs with new prefix and suffix."""
    fake_llm = FakeListLLM(
        responses=["FooBarBaz\nAction: Search\nAction Input: misalignment"]
    )
    tools = [
        Tool(
            name="Search",
            func=lambda x: x,
            description="Useful for searching",
            return_direct=True,
        ),
    ]
    prefix = "FooBarBaz"

    suffix = "Begin now!\nInput: {input}\nThought: {agent_scratchpad}"

    agent = initialize_agent(
        tools=tools,
        llm=fake_llm,
        agent=AgentType.ZERO_SHOT_REACT_DESCRIPTION,
        agent_kwargs={"prefix": prefix, "suffix": suffix},
    )

    # avoids "BasePromptTemplate" has no attribute "template" error
    assert hasattr(agent.agent.llm_chain.prompt, "template")  # type: ignore
    prompt_str = agent.agent.llm_chain.prompt.template  # type: ignore
    assert prompt_str.startswith(prefix), "Prompt does not start with prefix"
    assert prompt_str.endswith(suffix), "Prompt does not end with suffix"


def test_agent_lookup_tool() -> None:
    """Test agent lookup tool."""
    fake_llm = FakeListLLM(
        responses=["FooBarBaz\nAction: Search\nAction Input: misalignment"]
    )
    tools = [
        Tool(
            name="Search",
            func=lambda x: x,
            description="Useful for searching",
            return_direct=True,
        ),
    ]
    agent = initialize_agent(
        tools=tools,
        llm=fake_llm,
        agent=AgentType.ZERO_SHOT_REACT_DESCRIPTION,
    )

    assert agent.lookup_tool("Search") == tools[0]
langchain/utilities/openapi.py:234:            operation = getattr(path_item, method.value, None)
langchain/utilities/openapi.py:236:                results.append(method.value)
langchain/tools/gmail/search.py:123:            .get(resource.value, [])
langchain/tools/steamship_image_generation/tool.py:107:            plugin_handle=self.model_name.value, config={"n": 1, "size": self.size}
langchain/tools/json/tool.py:126:        return self.spec.value(tool_input)
langchain/tools/azure_cognitive_services/form_recognizer.py:80:            value = kv_pair.value.content if kv_pair.value else ""
langchain/tools/openapi/utils/api_models.py:53:    + f"Valid values are {[loc.value for loc in SUPPORTED_LOCATIONS]}"
langchain/tools/openapi/utils/api_models.py:507:            return " | ".join([f"'{e.value}'" for e in type_])
langchain/vectorstores/rocksetdb.py:162:            if self.value == "EUCLIDEAN_DIST":
langchain/vectorstores/rocksetdb.py:297:        distance_str = f"""{distance_func.value}({self._embedding_key}, \
langchain/agents/initialize.py:54:        tags_.append(agent.value)
langchain/agents/agent.py:139:            _dict["_type"] = str(_type.value)
langchain/agents/agent_types.py:4:class AgentType(str, Enum):
langchain/output_parsers/enum.py:15:        if not all(isinstance(e.value, str) for e in enum):
langchain/output_parsers/enum.py:21:        return [e.value for e in self.enum]
langchain/document_loaders/confluence.py:256:                expand=content_format.value,
langchain/document_loaders/confluence.py:287:                expand=content_format.value,
langchain/document_loaders/confluence.py:312:                page = get_page(page_id=page_id, expand=content_format.value)
langchain/document_loaders/confluence.py:443:                page["id"], expand="body.view.value", depth="all"
langchain/document_loaders/onedrive.py:51:            if file_type.value == "doc":
langchain/document_loaders/onedrive.py:52:                mime_types_mapping[file_type.value] = "application/msword"
langchain/document_loaders/onedrive.py:53:            elif file_type.value == "docx":
langchain/document_loaders/onedrive.py:55:                    file_type.value
langchain/document_loaders/onedrive.py:57:            elif file_type.value == "pdf":
langchain/document_loaders/onedrive.py:58:                mime_types_mapping[file_type.value] = "application/pdf"
langchain/document_loaders/blockchain.py:59:        self.blockchainType = blockchainType.value
langchain/experimental/plan_and_execute/agent_executor.py:54:                    f"*****\n\nStep: {step.value}", verbose=self.verbose
langchain/chains/api/openapi/chain.py:135:            method = getattr(self.requests, self.api_operation.method.value)
langchain/chains/api/openapi/chain.py:138:                method_str = str(self.api_operation.method.value)
langchain/retrievers/self_query/weaviate.py:36:            "valueText": comparison.value,
langchain/retrievers/self_query/pinecone.py:22:        return f"${func.value}"
langchain/retrievers/self_query/pinecone.py:31:                self._format_func(comparison.comparator): comparison.value
langchain/retrievers/self_query/qdrant.py:43:                key=attribute, match=rest.MatchValue(value=comparison.value)
langchain/retrievers/self_query/qdrant.py:45:        kwargs = {comparison.comparator.value: comparison.value}
langchain/retrievers/self_query/myscale.py:102:        value = comparison.value
langchain/retrievers/self_query/chroma.py:22:        return f"${func.value}"
langchain/retrievers/self_query/chroma.py:31:                self._format_func(comparison.comparator): comparison.value
"""Functionality for loading agents."""
import json
import logging
from pathlib import Path
from typing import Any, List, Optional, Union

import yaml

from langchain.agents.agent import BaseMultiActionAgent, BaseSingleActionAgent
from langchain.agents.tools import Tool
from langchain.agents.types import AGENT_TO_CLASS
from langchain.base_language import BaseLanguageModel
from langchain.chains.loading import load_chain, load_chain_from_config
from langchain.utilities.loading import try_load_from_hub

logger = logging.getLogger(__file__)

URL_BASE = "https://raw.githubusercontent.com/hwchase17/langchain-hub/master/agents/"


def _load_agent_from_tools(
    config: dict, llm: BaseLanguageModel, tools: List[Tool], **kwargs: Any
) -> Union[BaseSingleActionAgent, BaseMultiActionAgent]:
    config_type = config.pop("_type")
    if config_type not in AGENT_TO_CLASS:
        raise ValueError(f"Loading {config_type} agent not supported")

    agent_cls = AGENT_TO_CLASS[config_type]
    combined_config = {**config, **kwargs}
    return agent_cls.from_llm_and_tools(llm, tools, **combined_config)


def load_agent_from_config(
    config: dict,
    llm: Optional[BaseLanguageModel] = None,
    tools: Optional[List[Tool]] = None,
    **kwargs: Any,
) -> Union[BaseSingleActionAgent, BaseMultiActionAgent]:
    """Load agent from Config Dict."""
    if "_type" not in config:
        raise ValueError("Must specify an agent Type in config")
    load_from_tools = config.pop("load_from_llm_and_tools", False)
    if load_from_tools:
        if llm is None:
            raise ValueError(
                "If `load_from_llm_and_tools` is set to True, "
                "then LLM must be provided"
            )
        if tools is None:
            raise ValueError(
                "If `load_from_llm_and_tools` is set to True, "
                "then tools must be provided"
            )
        return _load_agent_from_tools(config, llm, tools, **kwargs)
    config_type = config.pop("_type")

    if config_type not in AGENT_TO_CLASS:
        raise ValueError(f"Loading {config_type} agent not supported")

    agent_cls = AGENT_TO_CLASS[config_type]
    if "llm_chain" in config:
        config["llm_chain"] = load_chain_from_config(config.pop("llm_chain"))
    elif "llm_chain_path" in config:
        config["llm_chain"] = load_chain(config.pop("llm_chain_path"))
    else:
        raise ValueError("One of `llm_chain` and `llm_chain_path` should be specified.")
    if "output_parser" in config:
        logger.warning(
            "Currently loading output parsers on agent is not supported, "
            "will just use the default one."
        )
        del config["output_parser"]

    combined_config = {**config, **kwargs}
    return agent_cls(**combined_config)  # type: ignore


def load_agent(
    path: Union[str, Path], **kwargs: Any
) -> Union[BaseSingleActionAgent, BaseMultiActionAgent]:
    """Unified method for loading a agent from LangChainHub or local fs."""
    if hub_result := try_load_from_hub(
        path, _load_agent_from_file, "agents", {"json", "yaml"}
    ):
        return hub_result
    else:
        return _load_agent_from_file(path, **kwargs)


def _load_agent_from_file(
    file: Union[str, Path], **kwargs: Any
) -> Union[BaseSingleActionAgent, BaseMultiActionAgent]:
    """Load agent from file."""
    # Convert file to Path object.
    if isinstance(file, str):
        file_path = Path(file)
    else:
        file_path = file
    # Load from either json or yaml.
    if file_path.suffix == ".json":
        with open(file_path) as f:
            config = json.load(f)
    elif file_path.suffix == ".yaml":
        with open(file_path, "r") as f:
            config = yaml.safe_load(f)
    else:
        raise ValueError("File type must be json or yaml")
    # Load the agent from the config now.
    return load_agent_from_config(config, **kwargs)

~~~

**Assistant**

~~~
The cause is clear. I'll check the related spots: `_agent_type` handling in `agent.py`, how the path branch tags, and the available fakes.
~~~

#### 3. bash

~~~
cd /testbed; sed -n 40,240p langchain/agents/agent.py; grep -rn -A3 "def _agent_type" --include=*.py langchain; cat langchain/agents/types.py; git show 9c098619 --stat
~~~

**Result 3**

~~~
exit code 0, 0.2s
from langchain.utilities.asyncio import asyncio_timeout

logger = logging.getLogger(__name__)


class BaseSingleActionAgent(BaseModel):
    """Base Agent class."""

    @property
    def return_values(self) -> List[str]:
        """Return values of the agent."""
        return ["output"]

    def get_allowed_tools(self) -> Optional[List[str]]:
        return None

    @abstractmethod
    def plan(
        self,
        intermediate_steps: List[Tuple[AgentAction, str]],
        callbacks: Callbacks = None,
        **kwargs: Any,
    ) -> Union[AgentAction, AgentFinish]:
        """Given input, decided what to do.

        Args:
            intermediate_steps: Steps the LLM has taken to date,
                along with observations
            callbacks: Callbacks to run.
            **kwargs: User inputs.

        Returns:
            Action specifying what tool to use.
        """

    @abstractmethod
    async def aplan(
        self,
        intermediate_steps: List[Tuple[AgentAction, str]],
        callbacks: Callbacks = None,
        **kwargs: Any,
    ) -> Union[AgentAction, AgentFinish]:
        """Given input, decided what to do.

        Args:
            intermediate_steps: Steps the LLM has taken to date,
                along with observations
            callbacks: Callbacks to run.
            **kwargs: User inputs.

        Returns:
            Action specifying what tool to use.
        """

    @property
    @abstractmethod
    def input_keys(self) -> List[str]:
        """Return the input keys.

        :meta private:
        """

    def return_stopped_response(
        self,
        early_stopping_method: str,
        intermediate_steps: List[Tuple[AgentAction, str]],
        **kwargs: Any,
    ) -> AgentFinish:
        """Return response when agent has been stopped due to max iterations."""
        if early_stopping_method == "force":
            # `force` just returns a constant string
            return AgentFinish(
                {"output": "Agent stopped due to iteration limit or time limit."}, ""
            )
        else:
            raise ValueError(
                f"Got unsupported early_stopping_method `{early_stopping_method}`"
            )

    @classmethod
    def from_llm_and_tools(
        cls,
        llm: BaseLanguageModel,
        tools: Sequence[BaseTool],
        callback_manager: Optional[BaseCallbackManager] = None,
        **kwargs: Any,
    ) -> BaseSingleActionAgent:
        raise NotImplementedError

    @property
    def _agent_type(self) -> str:
        """Return Identifier of agent type."""
        raise NotImplementedError

    def dict(self, **kwargs: Any) -> Dict:
        """Return dictionary representation of agent."""
        _dict = super().dict()
        _type = self._agent_type
        if isinstance(_type, AgentType):
            _dict["_type"] = str(_type.value)
        else:
            _dict["_type"] = _type
        return _dict

    def save(self, file_path: Union[Path, str]) -> None:
        """Save the agent.

        Args:
            file_path: Path to file to save the agent to.

        Example:
        .. code-block:: python

            # If working with agent executor
            agent.agent.save(file_path="path/agent.yaml")
        """
        # Convert file to Path object.
        if isinstance(file_path, str):
            save_path = Path(file_path)
        else:
            save_path = file_path

        directory_path = save_path.parent
        directory_path.mkdir(parents=True, exist_ok=True)

        # Fetch dictionary to save
        agent_dict = self.dict()

        if save_path.suffix == ".json":
            with open(file_path, "w") as f:
                json.dump(agent_dict, f, indent=4)
        elif save_path.suffix == ".yaml":
            with open(file_path, "w") as f:
                yaml.dump(agent_dict, f, default_flow_style=False)
        else:
            raise ValueError(f"{save_path} must be json or yaml")

    def tool_run_logging_kwargs(self) -> Dict:
        return {}


class BaseMultiActionAgent(BaseModel):
    """Base Agent class."""

    @property
    def return_values(self) -> List[str]:
        """Return values of the agent."""
        return ["output"]

    def get_allowed_tools(self) -> Optional[List[str]]:
        return None

    @abstractmethod
    def plan(
        self,
        intermediate_steps: List[Tuple[AgentAction, str]],
        callbacks: Callbacks = None,
        **kwargs: Any,
    ) -> Union[List[AgentAction], AgentFinish]:
        """Given input, decided what to do.

        Args:
            intermediate_steps: Steps the LLM has taken to date,
                along with observations
            callbacks: Callbacks to run.
            **kwargs: User inputs.

        Returns:
            Actions specifying what tool to use.
        """

    @abstractmethod
    async def aplan(
        self,
        intermediate_steps: List[Tuple[AgentAction, str]],
        callbacks: Callbacks = None,
        **kwargs: Any,
    ) -> Union[List[AgentAction], AgentFinish]:
        """Given input, decided what to do.

        Args:
            intermediate_steps: Steps the LLM has taken to date,
                along with observations
            callbacks: Callbacks to run.
            **kwargs: User inputs.

        Returns:
            Actions specifying what tool to use.
        """

    @property
    @abstractmethod
    def input_keys(self) -> List[str]:
        """Return the input keys.

        :meta private:
        """

    def return_stopped_response(
        self,
        early_stopping_method: str,
langchain/agents/mrkl/base.py:45:    def _agent_type(self) -> str:
langchain/agents/mrkl/base.py-46-        """Return Identifier of agent type."""
langchain/agents/mrkl/base.py-47-        return AgentType.ZERO_SHOT_REACT_DESCRIPTION
langchain/agents/mrkl/base.py-48-
--
langchain/agents/conversational_chat/base.py:47:    def _agent_type(self) -> str:
langchain/agents/conversational_chat/base.py-48-        raise NotImplementedError
langchain/agents/conversational_chat/base.py-49-
langchain/agents/conversational_chat/base.py-50-    @property
--
langchain/agents/structured_chat/base.py:140:    def _agent_type(self) -> str:
langchain/agents/structured_chat/base.py-141-        raise ValueError
--
langchain/agents/self_ask_with_search/base.py:29:    def _agent_type(self) -> str:
langchain/agents/self_ask_with_search/base.py-30-        """Return Identifier of agent type."""
langchain/agents/self_ask_with_search/base.py-31-        return AgentType.SELF_ASK_WITH_SEARCH
langchain/agents/self_ask_with_search/base.py-32-
--
langchain/agents/react/base.py:30:    def _agent_type(self) -> str:
langchain/agents/react/base.py-31-        """Return Identifier of agent type."""
langchain/agents/react/base.py-32-        return AgentType.REACT_DOCSTORE
langchain/agents/react/base.py-33-
--
langchain/agents/chat/base.py:136:    def _agent_type(self) -> str:
langchain/agents/chat/base.py-137-        raise ValueError
--
langchain/agents/agent.py:130:    def _agent_type(self) -> str:
langchain/agents/agent.py-131-        """Return Identifier of agent type."""
langchain/agents/agent.py-132-        raise NotImplementedError
langchain/agents/agent.py-133-
--
langchain/agents/agent.py:254:    def _agent_type(self) -> str:
langchain/agents/agent.py-255-        """Return Identifier of agent type."""
langchain/agents/agent.py-256-        raise NotImplementedError
langchain/agents/agent.py-257-
--
langchain/agents/conversational/base.py:33:    def _agent_type(self) -> str:
langchain/agents/conversational/base.py-34-        """Return Identifier of agent type."""
langchain/agents/conversational/base.py-35-        return AgentType.CONVERSATIONAL_REACT_DESCRIPTION
langchain/agents/conversational/base.py-36-
from typing import Dict, Type, Union

from langchain.agents.agent import BaseSingleActionAgent
from langchain.agents.agent_types import AgentType
from langchain.agents.chat.base import ChatAgent
from langchain.agents.conversational.base import ConversationalAgent
from langchain.agents.conversational_chat.base import ConversationalChatAgent
from langchain.agents.mrkl.base import ZeroShotAgent
from langchain.agents.openai_functions_agent.base import OpenAIFunctionsAgent
from langchain.agents.openai_functions_multi_agent.base import OpenAIMultiFunctionsAgent
from langchain.agents.react.base import ReActDocstoreAgent
from langchain.agents.self_ask_with_search.base import SelfAskWithSearchAgent
from langchain.agents.structured_chat.base import StructuredChatAgent

AGENT_TYPE = Union[Type[BaseSingleActionAgent], Type[OpenAIMultiFunctionsAgent]]

AGENT_TO_CLASS: Dict[AgentType, AGENT_TYPE] = {
    AgentType.ZERO_SHOT_REACT_DESCRIPTION: ZeroShotAgent,
    AgentType.REACT_DOCSTORE: ReActDocstoreAgent,
    AgentType.SELF_ASK_WITH_SEARCH: SelfAskWithSearchAgent,
    AgentType.CONVERSATIONAL_REACT_DESCRIPTION: ConversationalAgent,
    AgentType.CHAT_ZERO_SHOT_REACT_DESCRIPTION: ChatAgent,
    AgentType.CHAT_CONVERSATIONAL_REACT_DESCRIPTION: ConversationalChatAgent,
    AgentType.STRUCTURED_CHAT_ZERO_SHOT_REACT_DESCRIPTION: StructuredChatAgent,
    AgentType.OPENAI_FUNCTIONS: OpenAIFunctionsAgent,
    AgentType.OPENAI_MULTI_FUNCTIONS: OpenAIMultiFunctionsAgent,
}
commit 9c0986194633a19888a6b6d6d0d0b8fa53dbf8d7
Author: [author removed]
Date:   Thu Jun 22 22:35:00 2023 -0700

    Add tags in agent initialization (#6559)

    Add better docstrings for agent executor as well

    Inspo: https://github.com/hwchase17/langchainjs/pull/1722

    ![image](https://github.com/hwchase17/langchain/assets/130414180/d11662bc-0c0e-4166-9ff3-354d41a9144a)

 langchain/agents/agent.py      | 30 ++++++++++++++++++++++++++++++
 langchain/agents/initialize.py | 11 +++++++++++
 2 files changed, 41 insertions(+)

~~~

#### 4. bash

~~~
cd /testbed; cat tests/unit_tests/agents/test_serialization.py tests/unit_tests/agents/test_types.py tests/unit_tests/llms/fake_llm.py; grep -rn "agent: \(str\|Optional\[AgentType\|AgentType\)\|agent_type: " --include=*.py langchain; grep -rnE "agent=['\"]" --include=*.py --include=*.md --include=*.ipynb . | head -20; grep -rn "\.tags\|tags=" tests/unit_tests --include=*.py | head
~~~

**Result 4**

~~~
exit code 0, 0.2s
from pathlib import Path
from tempfile import TemporaryDirectory

from langchain.agents.agent_types import AgentType
from langchain.agents.initialize import initialize_agent, load_agent
from langchain.agents.tools import Tool
from langchain.llms.fake import FakeListLLM


def test_mrkl_serialization() -> None:
    agent = initialize_agent(
        [
            Tool(
                name="Test tool",
                func=lambda x: x,
                description="Test description",
            )
        ],
        FakeListLLM(responses=[]),
        agent=AgentType.ZERO_SHOT_REACT_DESCRIPTION,
        verbose=True,
    )
    with TemporaryDirectory() as tempdir:
        file = Path(tempdir) / "agent.json"
        agent.save_agent(file)
        load_agent(file)
import unittest

from langchain.agents.agent_types import AgentType
from langchain.agents.types import AGENT_TO_CLASS


class TestTypes(unittest.TestCase):
    def test_confirm_full_coverage(self) -> None:
        self.assertEqual(list(AgentType), list(AGENT_TO_CLASS.keys()))
"""Fake LLM wrapper for testing purposes."""
from typing import Any, List, Mapping, Optional, cast

from pydantic import validator

from langchain.callbacks.manager import CallbackManagerForLLMRun
from langchain.llms.base import LLM


class FakeLLM(LLM):
    """Fake LLM wrapper for testing purposes."""

    queries: Optional[Mapping] = None
    sequential_responses: Optional[bool] = False
    response_index: int = 0

    @validator("queries", always=True)
    def check_queries_required(
        cls, queries: Optional[Mapping], values: Mapping[str, Any]
    ) -> Optional[Mapping]:
        if values.get("sequential_response") and not queries:
            raise ValueError(
                "queries is required when sequential_response is set to True"
            )
        return queries

    def get_num_tokens(self, text: str) -> int:
        """Return number of tokens."""
        return len(text.split())

    @property
    def _llm_type(self) -> str:
        """Return type of llm."""
        return "fake"

    def _call(
        self,
        prompt: str,
        stop: Optional[List[str]] = None,
        run_manager: Optional[CallbackManagerForLLMRun] = None,
        **kwargs: Any,
    ) -> str:
        if self.sequential_responses:
            return self._get_next_response_in_sequence

        if self.queries is not None:
            return self.queries[prompt]
        if stop is None:
            return "foo"
        else:
            return "bar"

    @property
    def _identifying_params(self) -> Mapping[str, Any]:
        return {}

    @property
    def _get_next_response_in_sequence(self) -> str:
        queries = cast(Mapping, self.queries)
        response = queries[list(queries.keys())[self.response_index]]
        self.response_index = self.response_index + 1
        return response
langchain/agents/initialize.py:15:    agent: Optional[AgentType] = None,
langchain/agents/agent_toolkits/python/base.py:20:    agent_type: AgentType = AgentType.ZERO_SHOT_REACT_DESCRIPTION,
langchain/agents/agent_toolkits/pandas/base.py:248:    agent_type: AgentType = AgentType.ZERO_SHOT_REACT_DESCRIPTION,
langchain/agents/agent_toolkits/sql/base.py:29:    agent_type: AgentType = AgentType.ZERO_SHOT_REACT_DESCRIPTION,
langchain/document_loaders/reddit.py:35:        user_agent: str,

~~~

**Transport notice**

~~~
Usage limit reached.
~~~

Session interrupted (HTTP 429).

### Resume after usage limit

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

**Assistant**

~~~
Next come the tests, written before the fix.
~~~

#### 5. create

~~~
{
 "path": "/testbed/tests/unit_tests/agents/test_initialize.py",
 "content": "\"\"\"Test the initialize module.\"\"\"\nfrom pathlib import Path\nfrom typing import Union\n\nimport pytest\n\nfrom langchain.agents.agent_types import AgentType\nfrom langchain.agents.initialize import initialize_agent\nfrom langchain.agents.types import AGENT_TO_CLASS\nfrom langchain.memory import ConversationBufferMemory\nfrom langchain.tools.base import tool\nfrom tests.unit_tests.llms.fake_llm import FakeLLM\n\n# These need a specific LLM or specific tools to be constructed.\n_SPECIAL_AGENT_TYPES = {\n    AgentType.REACT_DOCSTORE,\n    AgentType.SELF_ASK_WITH_SEARCH,\n    AgentType.OPENAI_FUNCTIONS,\n    AgentType.OPENAI_MULTI_FUNCTIONS,\n}\n_AGENT_TYPES = [t for t in AgentType if t not in _SPECIAL_AGENT_TYPES]\n\n\n@tool\ndef my_tool(query: str) -> str:\n    \"\"\"A fake tool.\"\"\"\n    return \"fake tool\"\n\n\ndef test_initialize_agent_with_str_agent_type_from_issue() -> None:\n    \"\"\"Test the call that used to raise an AttributeError.\"\"\"\n    agent = initialize_agent(\n        agent=\"zero-shot-react-description\",\n        tools=[my_tool],\n        llm=FakeLLM(),\n        verbose=True,\n        max_iterations=30,\n        memory=ConversationBufferMemory(),\n        handle_parsing_errors=True,\n    )\n    assert agent.agent._agent_type == AgentType.ZERO_SHOT_REACT_DESCRIPTION\n    assert agent.tags == [\"zero-shot-react-description\"]\n\n\n@pytest.mark.parametrize(\"agent_type\", _AGENT_TYPES)\n@pytest.mark.parametrize(\"as_str\", [True, False])\ndef test_initialize_agent_str_and_enum(agent_type: AgentType, as_str: bool) -> None:\n    \"\"\"Test that strings and enum members give the same agent and plain str tags.\"\"\"\n    agent: Union[str, AgentType] = agent_type.value if as_str else agent_type\n    executor = initialize_agent([my_tool], FakeLLM(), agent)\n    assert isinstance(executor.agent, AGENT_TO_CLASS[agent_type])\n    assert executor.tags == [agent_type.value]\n    assert type(executor.tags[0]) is str\n\n\ndef test_initialize_agent_str_keeps_user_tags() -> None:\n    \"\"\"Test that the agent tag is added to a copy of the user's tags.\"\"\"\n    tags = [\"mine\"]\n    executor = initialize_agent(\n        [my_tool], FakeLLM(), \"zero-shot-react-description\", tags=tags\n    )\n    assert executor.tags == [\"mine\", \"zero-shot-react-description\"]\n    assert tags == [\"mine\"]\n\n\ndef test_initialize_agent_default_agent_type() -> None:\n    \"\"\"Test that the default agent type is used when none is given.\"\"\"\n    executor = initialize_agent([my_tool], FakeLLM())\n    assert executor.tags == [\"zero-shot-react-description\"]\n\n\n@pytest.mark.parametrize(\"agent\", [\"not-an-agent\", \"\"])\ndef test_initialize_agent_unknown_str(agent: str) -> None:\n    \"\"\"Test that unknown strings still give a helpful error.\"\"\"\n    with pytest.raises(ValueError, match=\"Got unknown agent type\"):\n        initialize_agent([my_tool], FakeLLM(), agent)\n\n\ndef test_initialize_agent_str_and_path(tmp_path: Path) -> None:\n    \"\"\"Test that an agent string and a path are still mutually exclusive.\"\"\"\n    with pytest.raises(ValueError, match=\"at most only one should be\"):\n        initialize_agent(\n            [my_tool],\n            FakeLLM(),\n            \"zero-shot-react-description\",\n            agent_path=str(tmp_path / \"agent.json\"),\n        )\n"
}
~~~

#### 6. bash

~~~
cd /testbed; python -m pytest -q tests/unit_tests/agents/test_initialize.py 2>&1 | tail -30
~~~

**Result 5**

~~~
Created /testbed/tests/unit_tests/agents/test_initialize.py. (A test file: usable by your checks, left out of the patch.)
~~~

**Result 6**

~~~
exit code 0, 2.7s
            agent = AgentType.ZERO_SHOT_REACT_DESCRIPTION
        if agent is not None and agent_path is not None:
            raise ValueError(
                "Both `agent` and `agent_path` are specified, "
                "but at most only one should be."
            )
        if agent is not None:
            if agent not in AGENT_TO_CLASS:
                raise ValueError(
                    f"Got unknown agent type: {agent}. "
                    f"Valid types are: {AGENT_TO_CLASS.keys()}."
                )
>           tags_.append(agent.value)
E           AttributeError: 'str' object has no attribute 'value'

langchain/agents/initialize.py:54: AttributeError
--------------------------- snapshot report summary ----------------------------

============================= slowest 5 durations ==============================

(5 durations < 0.005s hidden.  Use -vv to show these durations.)
=========================== short test summary info ============================
FAILED tests/unit_tests/agents/test_initialize.py::test_initialize_agent_with_str_agent_type_from_issue
FAILED tests/unit_tests/agents/test_initialize.py::test_initialize_agent_str_and_enum[True-zero-shot-react-description]
FAILED tests/unit_tests/agents/test_initialize.py::test_initialize_agent_str_and_enum[True-conversational-react-description]
FAILED tests/unit_tests/agents/test_initialize.py::test_initialize_agent_str_and_enum[True-chat-zero-shot-react-description]
FAILED tests/unit_tests/agents/test_initialize.py::test_initialize_agent_str_and_enum[True-chat-conversational-react-description]
FAILED tests/unit_tests/agents/test_initialize.py::test_initialize_agent_str_and_enum[True-structured-chat-zero-shot-react-description]
FAILED tests/unit_tests/agents/test_initialize.py::test_initialize_agent_str_keeps_user_tags
7 failed, 9 passed in 1.86s

~~~

**Assistant**

~~~
Every string form fails with the issue's `AttributeError`, and the cases that should stay the same pass. Now the fix.
~~~

#### 7. edit

~~~
{
 "path": "/testbed/langchain/agents/initialize.py",
 "old": "        tags_.append(agent.value)",
 "new": "        tags_.append(agent.value if isinstance(agent, AgentType) else agent)"
}
~~~

**Result 7**

~~~
Edited /testbed/langchain/agents/initialize.py (1 replacement(s)).
~~~

#### 8. edit

~~~
{
 "path": "/testbed/langchain/agents/initialize.py",
 "old": "    agent: Optional[AgentType] = None,",
 "new": "    agent: Optional[Union[AgentType, str]] = None,"
}
~~~

**Result 8**

~~~
Edited /testbed/langchain/agents/initialize.py (1 replacement(s)).
~~~

#### 9. edit

~~~
{
 "path": "/testbed/langchain/agents/initialize.py",
 "old": "from typing import Any, Optional, Sequence\n",
 "new": "from typing import Any, Optional, Sequence, Union\n"
}
~~~

**Result 9**

~~~
Edited /testbed/langchain/agents/initialize.py (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "/testbed/langchain/agents/initialize.py",
 "old": "        agent: Agent type to use. If None and agent_path is also None, will default to\n            AgentType.ZERO_SHOT_REACT_DESCRIPTION.",
 "new": "        agent: Agent type to use, as an AgentType or its string value. If None and\n            agent_path is also None, will default to\n            AgentType.ZERO_SHOT_REACT_DESCRIPTION."
}
~~~

**Result 10**

~~~
Edited /testbed/langchain/agents/initialize.py (1 replacement(s)).
~~~

#### 11. bash

~~~
{
 "command": "cd /testbed; python -m pytest -q tests/unit_tests/agents tests/unit_tests/callbacks 2>&1 | tail -8; python -m mypy langchain/agents/initialize.py tests/unit_tests/agents/test_initialize.py 2>&1 | tail -8; python -m black --check langchain/agents/initialize.py tests/unit_tests/agents/test_initialize.py; python -m ruff langchain/agents/initialize.py tests/unit_tests/agents/test_initialize.py; git diff langchain",
 "timeout_s": 900
}
~~~

**Result 11**

~~~
exit code 0, 55.4s

============================= slowest 5 durations ==============================
0.06s call     tests/unit_tests/callbacks/tracers/test_base_tracer.py::test_tracer_llm_run
0.02s call     tests/unit_tests/agents/test_sql.py::test_create_sql_agent
0.01s call     tests/unit_tests/callbacks/tracers/test_langchain_v1.py::test_tracer_nested_run
0.01s call     tests/unit_tests/callbacks/tracers/test_base_tracer.py::test_tracer_nested_run
0.01s call     tests/unit_tests/callbacks/tracers/test_langchain_v1.py::test_tracer_nested_runs_on_error
89 passed in 2.03s
langchain/agents/initialize.py:56: error: Invalid index type "str" for "Dict[AgentType, Union[Type[BaseSingleActionAgent], Type[OpenAIMultiFunctionsAgent]]]"; expected type "AgentType"  [index]
tests/unit_tests/agents/test_initialize.py:34: error: List item 0 has incompatible type "Callable[..., Any]"; expected "BaseTool"  [list-item]
tests/unit_tests/agents/test_initialize.py:50: error: List item 0 has incompatible type "Callable[..., Any]"; expected "BaseTool"  [list-item]
tests/unit_tests/agents/test_initialize.py:60: error: List item 0 has incompatible type "Callable[..., Any]"; expected "BaseTool"  [list-item]
tests/unit_tests/agents/test_initialize.py:68: error: List item 0 has incompatible type "Callable[..., Any]"; expected "BaseTool"  [list-item]
tests/unit_tests/agents/test_initialize.py:76: error: List item 0 has incompatible type "Callable[..., Any]"; expected "BaseTool"  [list-item]
tests/unit_tests/agents/test_initialize.py:83: error: List item 0 has incompatible type "Callable[..., Any]"; expected "BaseTool"  [list-item]
Found 7 errors in 2 files (checked 2 source files)
All done! ✨ 🍰 ✨
2 files would be left unchanged.
diff --git a/langchain/agents/initialize.py b/langchain/agents/initialize.py
index cb26fb63..32b29a2c 100644
--- a/langchain/agents/initialize.py
+++ b/langchain/agents/initialize.py
@@ -1,5 +1,5 @@
 """Load agent."""
-from typing import Any, Optional, Sequence
+from typing import Any, Optional, Sequence, Union

 from langchain.agents.agent import AgentExecutor
 from langchain.agents.agent_types import AgentType
@@ -12,7 +12,7 @@ from langchain.tools.base import BaseTool
 def initialize_agent(
     tools: Sequence[BaseTool],
     llm: BaseLanguageModel,
-    agent: Optional[AgentType] = None,
+    agent: Optional[Union[AgentType, str]] = None,
     callback_manager: Optional[BaseCallbackManager] = None,
     agent_path: Optional[str] = None,
     agent_kwargs: Optional[dict] = None,
@@ -25,7 +25,8 @@ def initialize_agent(
     Args:
         tools: List of tools this agent has access to.
         llm: Language model to use as the agent.
-        agent: Agent type to use. If None and agent_path is also None, will default to
+        agent: Agent type to use, as an AgentType or its string value. If None and
+            agent_path is also None, will default to
             AgentType.ZERO_SHOT_REACT_DESCRIPTION.
         callback_manager: CallbackManager to use. Global callback manager is used if
             not provided. Defaults to None.
@@ -51,7 +52,7 @@ def initialize_agent(
                 f"Got unknown agent type: {agent}. "
                 f"Valid types are: {AGENT_TO_CLASS.keys()}."
             )
-        tags_.append(agent.value)
+        tags_.append(agent.value if isinstance(agent, AgentType) else agent)
         agent_cls = AGENT_TO_CLASS[agent]
         agent_kwargs = agent_kwargs or {}
         agent_obj = agent_cls.from_llm_and_tools(

~~~

**Solver note**

~~~
Tests pass, but widening the annotation triggers a mypy error at the dict lookup, so I'm silencing it there instead of converting to AgentType to keep custom string keys working. I'm fixing the typing in my test file next.


~~~

#### 12. edit

~~~
{
 "path": "/testbed/langchain/agents/initialize.py",
 "old": "        agent_cls = AGENT_TO_CLASS[agent]\n",
 "new": "        # AgentType is a str enum, so its string values are valid keys too.\n        agent_cls = AGENT_TO_CLASS[agent]  # type: ignore[index]\n"
}
~~~

**Result 12**

~~~
Edited /testbed/langchain/agents/initialize.py (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "/testbed/tests/unit_tests/agents/test_initialize.py",
 "old": "@tool\ndef my_tool(query: str) -> str:\n    \"\"\"A fake tool.\"\"\"\n    return \"fake tool\"\n",
 "new": "my_tool = Tool(name=\"my_tool\", func=lambda x: x, description=\"A fake tool.\")\n"
}
~~~

**Result 13**

~~~
Edited /testbed/tests/unit_tests/agents/test_initialize.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. edit

~~~
{
 "path": "/testbed/tests/unit_tests/agents/test_initialize.py",
 "old": "from langchain.agents.types import AGENT_TO_CLASS\nfrom langchain.memory import ConversationBufferMemory\nfrom langchain.tools.base import tool\n",
 "new": "from langchain.agents.tools import Tool\nfrom langchain.agents.types import AGENT_TO_CLASS\nfrom langchain.memory import ConversationBufferMemory\n"
}
~~~

**Result 14**

~~~
Edited /testbed/tests/unit_tests/agents/test_initialize.py (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. bash

~~~
{
 "command": "cd /testbed; python -m pytest -q tests/unit_tests 2>&1 | tail -8; python -m mypy langchain/agents tests/unit_tests/agents 2>&1 | tail -8; python -m black --check langchain/agents/initialize.py tests/unit_tests/agents/test_initialize.py; python -m ruff langchain/agents/initialize.py tests/unit_tests/agents/test_initialize.py; git status --short",
 "timeout_s": 1200
}
~~~

**Result 15**

~~~
exit code 0, 14.3s
0.99s call     tests/unit_tests/test_sql_database_schema.py::test_table_info
0.13s call     tests/unit_tests/test_sql_database_schema.py::test_sql_database_run
0.10s call     tests/unit_tests/test_bash.py::test_create_directory_and_files
0.07s call     tests/unit_tests/document_loaders/test_readthedoc.py::test_main_id_main_content
0.06s call     tests/unit_tests/client/test_runner_utils.py::test_run_chat_model_all_formats[inputs5]
=========================== short test summary info ============================
FAILED tests/unit_tests/test_pytest_config.py::test_socket_disabled - request...
1 failed, 752 passed, 81 skipped, 25 warnings in 6.70s
Success: no issues found in 111 source files
All done! ✨ 🍰 ✨
2 files would be left unchanged.
 D .dockerignore
 M Dockerfile
 M langchain/agents/initialize.py
?? tests/unit_tests/agents/test_initialize.py

~~~

**Assistant**

~~~
One unrelated-looking failure: `test_socket_disabled`. I'll check whether it comes from how I ran the suite.
~~~

#### 16. bash

~~~
cd /testbed; cat tests/unit_tests/test_pytest_config.py; grep -n "disable-socket" Makefile; python -m pytest -q --disable-socket --allow-unix-socket tests/unit_tests/test_pytest_config.py tests/unit_tests/agents 2>&1 | tail -4
~~~

**Result 16**

~~~
exit code 0, 2.7s
import pytest
import pytest_socket
import requests


def test_socket_disabled() -> None:
    """This test should fail."""
    with pytest.raises(pytest_socket.SocketBlockedError):
        requests.get("https://www.example.com")
41:	poetry run pytest --disable-socket --allow-unix-socket $(TEST_FILE)
44:	poetry run pytest --disable-socket --allow-unix-socket $(TEST_FILE)
47:	poetry run pytest --disable-socket --allow-unix-socket --only-extended tests/unit_tests
0.01s call     tests/unit_tests/agents/test_agent.py::test_agent_lookup_tool
=========================== short test summary info ============================
FAILED tests/unit_tests/test_pytest_config.py::test_socket_disabled - request...
1 failed, 52 passed in 2.07s

~~~

**Assistant**

~~~
It still fails with the Makefile's flags, so that wasn't the reason. I'll look at the actual error.
~~~

#### 17. bash

~~~
cd /testbed; python -m pytest -q --disable-socket --allow-unix-socket tests/unit_tests/test_pytest_config.py 2>&1 | grep -E "^E " | tail -8; env | grep -i proxy | sed 's/=.*//'; rm -rf /tmp/base && mkdir /tmp/base && git archive HEAD | tar x -C /tmp/base && cd /tmp/base && python -c 'import langchain; print(langchain.__file__)' && python -m pytest -q --disable-socket --allow-unix-socket tests/unit_tests/test_pytest_config.py 2>&1 | tail -3; rm -rf /tmp/base
~~~

**Result 17**

~~~
exit code 0, 4.1s
E       socket.gaierror: [Errno -3] Temporary failure in name resolution
E           urllib3.exceptions.NewConnectionError: <urllib3.connection.HTTPSConnection object at 0x7ffffd0fa880>: Failed to establish a new connection: [Errno -3] Temporary failure in name resolution
E           urllib3.exceptions.MaxRetryError: HTTPSConnectionPool(host='www.example.com', port=443): Max retries exceeded with url: / (Caused by NewConnectionError('<urllib3.connection.HTTPSConnection object at 0x7ffffd0fa880>: Failed to establish a new connection: [Errno -3] Temporary failure in name resolution'))
E           requests.exceptions.ConnectionError: HTTPSConnectionPool(host='www.example.com', port=443): Max retries exceeded with url: / (Caused by NewConnectionError('<urllib3.connection.HTTPSConnection object at 0x7ffffd0fa880>: Failed to establish a new connection: [Errno -3] Temporary failure in name resolution'))
/tmp/base/langchain/__init__.py
=========================== short test summary info ============================
FAILED tests/unit_tests/test_pytest_config.py::test_socket_disabled - request...
1 failed in 0.16s

~~~

**Assistant**

~~~
`initialize_agent` accepts the agent type as a string again, so the exact call from the issue now works.

**Cause:** the recent tags change called `agent.value`, which only exists on `AgentType` members. Plain strings had passed the check just before it, because `AgentType` is a string enum.

**Fix (`langchain/agents/initialize.py`):**
- The tag is now the enum's value for an `AgentType`, or the string itself for a string. Both forms give the same agent and the same tags.
- The type annotation and docstring now say that strings are accepted. That needed one commented `type: ignore` on the lookup of the agent class.
- Unknown strings still raise the "Got unknown agent type" error.

**Tests:** I added `tests/unit_tests/agents/test_initialize.py`, which won't be part of the patch. It covers:
- the issue's call
- string and enum forms for the five agent types that need no special model or tools
- user-supplied tags and the default agent
- unknown or empty strings, and passing both `agent` and `agent_path`

The string cases failed with the issue's error before the fix and pass now, and mypy, black and ruff are clean.

In the full unit suite, 752 tests pass and one fails: `test_socket_disabled`. It fails the same way on the original code, because the container has no network and the DNS lookup fails before the socket block it expects.

**Not changed:** from reading the code, loading a chat or structured-chat agent through `agent_path` could still raise a bare `ValueError` when it is tagged. Those classes raise `ValueError` for their type, and only `NotImplementedError` is caught. That is separate from this issue.
~~~

Session completed.
