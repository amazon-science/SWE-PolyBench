# langchain-ai__langchain-19331

Local evaluation result: resolved.

Submitted patch SHA-256: `820f449804cf75a54611f72b25af5ca8fc614aab62cea42420a700196ceb4582`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed && git log --oneline | head -3; git status --short; cd libs/core; grep -rn "cache" langchain_core/language_models/*.py; grep -rln "get_prompts\|update_cache\|llm_cache" /testbed/libs --include=*.py; ls tests/unit_tests/language_models/*; python -c 'import langchain_core; print(langchain_core.__file__)'
~~~

#### 2. bash

~~~
cd /testbed/libs/core; sed -n 1,185p langchain_core/language_models/llms.py; echo -------; sed -n 520,1010p langchain_core/language_models/llms.py
~~~

**Result 1**

~~~
exit code 127, 1.4s
5fc7bb01e docs: weaviate docs (#20042)
38fb1429f docs: fix together model tab (#20032)
b69af2671 docs[patch]: Fix Model I/O quickstart (#20031)
langchain_core/language_models/base.py:4:from functools import lru_cache
langchain_core/language_models/base.py:34:    from langchain_core.caches import BaseCache
langchain_core/language_models/base.py:39:@lru_cache(maxsize=None)  # Cache the tokenizer
langchain_core/language_models/base.py:55:    # get the cached tokenizer
langchain_core/language_models/base.py:82:    cache: Union[BaseCache, bool, None] = None
langchain_core/language_models/base.py:83:    """Whether to cache the response.
langchain_core/language_models/base.py:85:    * If true, will use the global cache.
langchain_core/language_models/base.py:86:    * If false, will not use a cache
langchain_core/language_models/base.py:87:    * If None, will use the global cache if it's set, otherwise no cache.
langchain_core/language_models/base.py:88:    * If instance of BaseCache, will use the provided cache.
langchain_core/language_models/chat_models.py:22:from langchain_core.caches import BaseCache
langchain_core/language_models/chat_models.py:31:from langchain_core.globals import get_llm_cache
langchain_core/language_models/chat_models.py:405:                    self._generate_with_cache(
langchain_core/language_models/chat_models.py:492:                self._agenerate_with_cache(
langchain_core/language_models/chat_models.py:568:    def _generate_with_cache(
langchain_core/language_models/chat_models.py:575:        if isinstance(self.cache, BaseCache):
langchain_core/language_models/chat_models.py:576:            llm_cache = self.cache
langchain_core/language_models/chat_models.py:578:            llm_cache = get_llm_cache()
langchain_core/language_models/chat_models.py:579:        # We should check the cache unless it's explicitly set to False
langchain_core/language_models/chat_models.py:580:        # A None cache means we should use the default global cache
langchain_core/language_models/chat_models.py:582:        check_cache = self.cache or self.cache is None
langchain_core/language_models/chat_models.py:583:        if check_cache:
langchain_core/language_models/chat_models.py:584:            if llm_cache:
langchain_core/language_models/chat_models.py:587:                cache_val = llm_cache.lookup(prompt, llm_string)
langchain_core/language_models/chat_models.py:588:                if isinstance(cache_val, list):
langchain_core/language_models/chat_models.py:589:                    return ChatResult(generations=cache_val)
langchain_core/language_models/chat_models.py:590:            elif self.cache is None:
langchain_core/language_models/chat_models.py:594:                    "Asked to cache, but no cache found at `langchain.cache`."
langchain_core/language_models/chat_models.py:642:        if check_cache and llm_cache:
langchain_core/language_models/chat_models.py:643:            llm_cache.update(prompt, llm_string, result.generations)
langchain_core/language_models/chat_models.py:646:    async def _agenerate_with_cache(
langchain_core/language_models/chat_models.py:653:        if isinstance(self.cache, BaseCache):
langchain_core/language_models/chat_models.py:654:            llm_cache = self.cache
langchain_core/language_models/chat_models.py:656:            llm_cache = get_llm_cache()
langchain_core/language_models/chat_models.py:657:        # We should check the cache unless it's explicitly set to False
langchain_core/language_models/chat_models.py:658:        # A None cache means we should use the default global cache
langchain_core/language_models/chat_models.py:660:        check_cache = self.cache or self.cache is None
langchain_core/language_models/chat_models.py:661:        if check_cache:
langchain_core/language_models/chat_models.py:662:            if llm_cache:
langchain_core/language_models/chat_models.py:665:                cache_val = await llm_cache.alookup(prompt, llm_string)
langchain_core/language_models/chat_models.py:666:                if isinstance(cache_val, list):
langchain_core/language_models/chat_models.py:667:                    return ChatResult(generations=cache_val)
langchain_core/language_models/chat_models.py:668:            elif self.cache is None:
langchain_core/language_models/chat_models.py:672:                    "Asked to cache, but no cache found at `langchain.cache`."
langchain_core/language_models/chat_models.py:723:        if check_cache and llm_cache:
langchain_core/language_models/chat_models.py:724:            await llm_cache.aupdate(prompt, llm_string, result.generations)
langchain_core/language_models/llms.py:41:from langchain_core.caches import BaseCache
langchain_core/language_models/llms.py:50:from langchain_core.globals import get_llm_cache
langchain_core/language_models/llms.py:68:@functools.lru_cache
langchain_core/language_models/llms.py:121:    """Get prompts that are already cached."""
langchain_core/language_models/llms.py:126:    llm_cache = get_llm_cache()
langchain_core/language_models/llms.py:128:        if llm_cache is not None:
langchain_core/language_models/llms.py:129:            cache_val = llm_cache.lookup(prompt, llm_string)
langchain_core/language_models/llms.py:130:            if isinstance(cache_val, list):
langchain_core/language_models/llms.py:131:                existing_prompts[i] = cache_val
langchain_core/language_models/llms.py:141:    """Get prompts that are already cached. Async version."""
langchain_core/language_models/llms.py:146:    llm_cache = get_llm_cache()
langchain_core/language_models/llms.py:148:        if llm_cache:
langchain_core/language_models/llms.py:149:            cache_val = await llm_cache.alookup(prompt, llm_string)
langchain_core/language_models/llms.py:150:            if isinstance(cache_val, list):
langchain_core/language_models/llms.py:151:                existing_prompts[i] = cache_val
langchain_core/language_models/llms.py:158:def update_cache(
langchain_core/language_models/llms.py:165:    """Update the cache and get the LLM output."""
langchain_core/language_models/llms.py:166:    llm_cache = get_llm_cache()
langchain_core/language_models/llms.py:170:        if llm_cache is not None:
langchain_core/language_models/llms.py:171:            llm_cache.update(prompt, llm_string, result)
langchain_core/language_models/llms.py:176:async def aupdate_cache(
langchain_core/language_models/llms.py:183:    """Update the cache and get the LLM output. Async version"""
langchain_core/language_models/llms.py:184:    llm_cache = get_llm_cache()
langchain_core/language_models/llms.py:188:        if llm_cache:
langchain_core/language_models/llms.py:189:            await llm_cache.aupdate(prompt, llm_string, result)
langchain_core/language_models/llms.py:721:        if isinstance(self.cache, BaseCache):
langchain_core/language_models/llms.py:723:                "Local cache is not yet supported for " "LLMs (only chat models)"
langchain_core/language_models/llms.py:725:        disregard_cache = self.cache is not None and not self.cache
langchain_core/language_models/llms.py:729:        if get_llm_cache() is None or disregard_cache:
langchain_core/language_models/llms.py:730:            if self.cache is not None and self.cache:
langchain_core/language_models/llms.py:732:                    "Asked to cache, but no cache found at `langchain.cache`."
langchain_core/language_models/llms.py:767:            llm_output = update_cache(
langchain_core/language_models/llms.py:934:        if isinstance(self.cache, BaseCache):
langchain_core/language_models/llms.py:936:                "Local cache is not yet supported for " "LLMs (only chat models)"
langchain_core/language_models/llms.py:939:        disregard_cache = self.cache is not None and not self.cache
langchain_core/language_models/llms.py:943:        if get_llm_cache() is None or disregard_cache:
langchain_core/language_models/llms.py:944:            if self.cache is not None and self.cache:
langchain_core/language_models/llms.py:946:                    "Asked to cache, but no cache found at `langchain.cache`."
langchain_core/language_models/llms.py:995:            llm_output = await aupdate_cache(
/testbed/libs/partners/mongodb/tests/integration_tests/test_cache.py
/testbed/libs/partners/mongodb/tests/unit_tests/test_cache.py
/testbed/libs/community/langchain_community/cache.py
/testbed/libs/core/tests/unit_tests/language_models/chat_models/test_cache.py
/testbed/libs/core/langchain_core/language_models/chat_models.py
/testbed/libs/core/langchain_core/language_models/llms.py
/testbed/libs/core/langchain_core/runnables/base.py
/testbed/libs/core/langchain_core/globals.py
/testbed/libs/langchain/tests/integration_tests/cache/test_momento_cache.py
/testbed/libs/langchain/tests/integration_tests/cache/test_upstash_redis_cache.py
/testbed/libs/langchain/tests/integration_tests/cache/test_azure_cosmosdb_cache.py
/testbed/libs/langchain/tests/integration_tests/cache/test_redis_cache.py
/testbed/libs/langchain/tests/integration_tests/cache/test_gptcache.py
/testbed/libs/langchain/tests/integration_tests/cache/test_cassandra.py
/testbed/libs/langchain/tests/integration_tests/cache/test_astradb.py
/testbed/libs/langchain/tests/unit_tests/smith/evaluation/test_runner_utils.py
/testbed/libs/langchain/tests/unit_tests/llms/test_base.py
/testbed/libs/langchain/tests/unit_tests/test_cache.py
/testbed/libs/langchain/langchain/__init__.py
/testbed/libs/langchain/langchain/globals/__init__.py
tests/unit_tests/language_models/__init__.py
tests/unit_tests/language_models/test_imports.py

tests/unit_tests/language_models/chat_models:
__init__.py
test_base.py
test_cache.py

tests/unit_tests/language_models/llms:
__init__.py
test_base.py
/usr/bin/bash: line 1: python: command not found

~~~

#### 3. bash

~~~
cd /testbed/libs/core; cat tests/unit_tests/language_models/chat_models/test_cache.py; cat langchain_core/caches.py; sed -n 60,125p langchain_core/language_models/base.py
~~~

**Result 2**

~~~
exit code 0, 0.1s
"""Base interface for large language models to expose."""

from __future__ import annotations

import asyncio
import functools
import inspect
import json
import logging
import uuid
import warnings
from abc import ABC, abstractmethod
from pathlib import Path
from typing import (
    Any,
    AsyncIterator,
    Callable,
    Dict,
    Iterator,
    List,
    Optional,
    Sequence,
    Tuple,
    Type,
    Union,
    cast,
)

import yaml
from tenacity import (
    RetryCallState,
    before_sleep_log,
    retry,
    retry_base,
    retry_if_exception_type,
    stop_after_attempt,
    wait_exponential,
)

from langchain_core._api import deprecated
from langchain_core.caches import BaseCache
from langchain_core.callbacks import (
    AsyncCallbackManager,
    AsyncCallbackManagerForLLMRun,
    BaseCallbackManager,
    CallbackManager,
    CallbackManagerForLLMRun,
    Callbacks,
)
from langchain_core.globals import get_llm_cache
from langchain_core.language_models.base import BaseLanguageModel, LanguageModelInput
from langchain_core.load import dumpd
from langchain_core.messages import (
    AIMessage,
    BaseMessage,
    convert_to_messages,
    get_buffer_string,
)
from langchain_core.outputs import Generation, GenerationChunk, LLMResult, RunInfo
from langchain_core.prompt_values import ChatPromptValue, PromptValue, StringPromptValue
from langchain_core.pydantic_v1 import Field, root_validator
from langchain_core.runnables import RunnableConfig, ensure_config, get_config_list
from langchain_core.runnables.config import run_in_executor

logger = logging.getLogger(__name__)


@functools.lru_cache
def _log_error_once(msg: str) -> None:
    """Log an error once."""
    logger.error(msg)


def create_base_retry_decorator(
    error_types: List[Type[BaseException]],
    max_retries: int = 1,
    run_manager: Optional[
        Union[AsyncCallbackManagerForLLMRun, CallbackManagerForLLMRun]
    ] = None,
) -> Callable[[Any], Any]:
    """Create a retry decorator for a given LLM and provided list of error types."""

    _logging = before_sleep_log(logger, logging.WARNING)

    def _before_sleep(retry_state: RetryCallState) -> None:
        _logging(retry_state)
        if run_manager:
            if isinstance(run_manager, AsyncCallbackManagerForLLMRun):
                coro = run_manager.on_retry(retry_state)
                try:
                    loop = asyncio.get_event_loop()
                    if loop.is_running():
                        loop.create_task(coro)
                    else:
                        asyncio.run(coro)
                except Exception as e:
                    _log_error_once(f"Error in on_retry: {e}")
            else:
                run_manager.on_retry(retry_state)
        return None

    min_seconds = 4
    max_seconds = 10
    # Wait 2^x * 1 second between each retry starting with
    # 4 seconds, then up to 10 seconds, then 10 seconds afterwards
    retry_instance: "retry_base" = retry_if_exception_type(error_types[0])
    for error in error_types[1:]:
        retry_instance = retry_instance | retry_if_exception_type(error)
    return retry(
        reraise=True,
        stop=stop_after_attempt(max_retries),
        wait=wait_exponential(multiplier=1, min=min_seconds, max=max_seconds),
        retry=retry_instance,
        before_sleep=_before_sleep,
    )


def get_prompts(
    params: Dict[str, Any], prompts: List[str]
) -> Tuple[Dict[int, List], str, List[int], List[str]]:
    """Get prompts that are already cached."""
    llm_string = str(sorted([(k, v) for k, v in params.items()]))
    missing_prompts = []
    missing_prompt_idxs = []
    existing_prompts = {}
    llm_cache = get_llm_cache()
    for i, prompt in enumerate(prompts):
        if llm_cache is not None:
            cache_val = llm_cache.lookup(prompt, llm_string)
            if isinstance(cache_val, list):
                existing_prompts[i] = cache_val
            else:
                missing_prompts.append(prompt)
                missing_prompt_idxs.append(i)
    return existing_prompts, llm_string, missing_prompt_idxs, missing_prompts


async def aget_prompts(
    params: Dict[str, Any], prompts: List[str]
) -> Tuple[Dict[int, List], str, List[int], List[str]]:
    """Get prompts that are already cached. Async version."""
    llm_string = str(sorted([(k, v) for k, v in params.items()]))
    missing_prompts = []
    missing_prompt_idxs = []
    existing_prompts = {}
    llm_cache = get_llm_cache()
    for i, prompt in enumerate(prompts):
        if llm_cache:
            cache_val = await llm_cache.alookup(prompt, llm_string)
            if isinstance(cache_val, list):
                existing_prompts[i] = cache_val
            else:
                missing_prompts.append(prompt)
                missing_prompt_idxs.append(i)
    return existing_prompts, llm_string, missing_prompt_idxs, missing_prompts


def update_cache(
    existing_prompts: Dict[int, List],
    llm_string: str,
    missing_prompt_idxs: List[int],
    new_results: LLMResult,
    prompts: List[str],
) -> Optional[dict]:
    """Update the cache and get the LLM output."""
    llm_cache = get_llm_cache()
    for i, result in enumerate(new_results.generations):
        existing_prompts[missing_prompt_idxs[i]] = result
        prompt = prompts[missing_prompt_idxs[i]]
        if llm_cache is not None:
            llm_cache.update(prompt, llm_string, result)
    llm_output = new_results.llm_output
    return llm_output


async def aupdate_cache(
    existing_prompts: Dict[int, List],
    llm_string: str,
    missing_prompt_idxs: List[int],
    new_results: LLMResult,
    prompts: List[str],
) -> Optional[dict]:
    """Update the cache and get the LLM output. Async version"""
    llm_cache = get_llm_cache()
    for i, result in enumerate(new_results.generations):
-------
            stop,
            run_manager.get_sync() if run_manager else None,
            **kwargs,
        )

    def _stream(
        self,
        prompt: s
...[9066 characters omitted]...
x in missing_prompt_idxs
            ]
            new_results = self._generate_helper(
                missing_prompts, stop, run_managers, bool(new_arg_supported), **kwargs
            )
            llm_output = update_cache(
                existing_prompts, llm_string, missing_prompt_idxs, new_results, prompts
            )
            run_info = (
                [RunInfo(run_id=run_manager.run_id) for run_manager in run_managers]
                if run_managers
                else None
            )
        else:
            llm_output = {}
            run_info = None
        generations = [existing_prompts[i] for i in range(len(prompts))]
        return LLMResult(generations=generations, llm_output=llm_output, run=run_info)

    @staticmethod
    def _get_run_ids_list(
        run_id: Optional[Union[uuid.UUID, List[Optional[uuid.UUID]]]], prompts: list
    ) -> list:
        if run_id is None:
            return [None] * len(prompts)
        if isinstance(run_id, list):
            if len(run_id) != len(prompts):
                raise ValueError(
                    "Number of manually provided run_id's does not match batch length."
                    f" {len(run_id)} != {len(prompts)}"
                )
            return run_id
        return [run_id] + [None] * (len(prompts) - 1)

    async def _agenerate_helper(
        self,
        prompts: List[str],
        stop: Optional[List[str]],
        run_managers: List[AsyncCallbackManagerForLLMRun],
        new_arg_supported: bool,
        **kwargs: Any,
    ) -> LLMResult:
        try:
            output = (
                await self._agenerate(
                    prompts,
                    stop=stop,
                    run_manager=run_managers[0] if run_managers else None,
                    **kwargs,
                )
                if new_arg_supported
                else await self._agenerate(prompts, stop=stop)
            )
        except BaseException as e:
            await asyncio.gather(
                *[
                    run_manager.on_llm_error(e, response=LLMResult(generations=[]))
                    for run_manager in run_managers
                ]
            )
            raise e
        flattened_outputs = output.flatten()
        await asyncio.gather(
            *[
                run_manager.on_llm_end(flattened_output)
                for run_manager, flattened_output in zip(
                    run_managers, flattened_outputs
                )
            ]
        )
        if run_managers:
            output.run = [
                RunInfo(run_id=run_manager.run_id) for run_manager in run_managers
            ]
        return output

    async def agenerate(
        self,
        prompts: List[str],
        stop: Optional[List[str]] = None,
        callbacks: Optional[Union[Callbacks, List[Callbacks]]] = None,
        *,
        tags: Optional[Union[List[str], List[List[str]]]] = None,
        metadata: Optional[Union[Dict[str, Any], List[Dict[str, Any]]]] = None,
        run_name: Optional[Union[str, List[str]]] = None,
        run_id: Optional[Union[uuid.UUID, List[Optional[uuid.UUID]]]] = None,
        **kwargs: Any,
    ) -> LLMResult:
        """Asynchronously pass a sequence of prompts to a model and return generations.

        This method should make use of batched calls for models that expose a batched
        API.

        Use this method when you want to:
            1. take advantage of batched calls,
            2. need more output from the model than just the top generated value,
            3. are building chains that are agnostic to the underlying language model
                type (e.g., pure text completion models vs chat models).

        Args:
            prompts: List of string prompts.
            stop: Stop words to use when generating. Model output is cut off at the
                first occurrence of any of these substrings.
            callbacks: Callbacks to pass through. Used for executing additional
                functionality, such as logging or streaming, throughout generation.
            **kwargs: Arbitrary additional keyword arguments. These are usually passed
                to the model provider API call.

        Returns:
            An LLMResult, which contains a list of candidate Generations for each input
                prompt and additional model provider-specific output.
        """
        # Create callback managers
        if isinstance(callbacks, list) and (
            isinstance(callbacks[0], (list, BaseCallbackManager))
            or callbacks[0] is None
        ):
            # We've received a list of callbacks args to apply to each input
            assert len(callbacks) == len(prompts)
            assert tags is None or (
                isinstance(tags, list) and len(tags) == len(prompts)
            )
            assert metadata is None or (
                isinstance(metadata, list) and len(metadata) == len(prompts)
            )
            assert run_name is None or (
                isinstance(run_name, list) and len(run_name) == len(prompts)
            )
            callbacks = cast(List[Callbacks], callbacks)
            tags_list = cast(List[Optional[List[str]]], tags or ([None] * len(prompts)))
            metadata_list = cast(
                List[Optional[Dict[str, Any]]], metadata or ([{}] * len(prompts))
            )
            run_name_list = run_name or cast(
                List[Optional[str]], ([None] * len(prompts))
            )
            callback_managers = [
                AsyncCallbackManager.configure(
                    callback,
                    self.callbacks,
                    self.verbose,
                    tag,
                    self.tags,
                    meta,
                    self.metadata,
                )
                for callback, tag, meta in zip(callbacks, tags_list, metadata_list)
            ]
        else:
            # We've received a single callbacks arg to apply to all inputs
            callback_managers = [
                AsyncCallbackManager.configure(
                    cast(Callbacks, callbacks),
                    self.callbacks,
                    self.verbose,
                    cast(List[str], tags),
                    self.tags,
                    cast(Dict[str, Any], metadata),
                    self.metadata,
                )
            ] * len(prompts)
            run_name_list = [cast(Optional[str], run_name)] * len(prompts)
        run_ids_list = self._get_run_ids_list(run_id, prompts)
        params = self.dict()
        params["stop"] = stop
        options = {"stop": stop}
        (
            existing_prompts,
            llm_string,
            missing_prompt_idxs,
            missing_prompts,
        ) = await aget_prompts(params, prompts)
        if isinstance(self.cache, BaseCache):
            raise NotImplementedError(
                "Local cache is not yet supported for " "LLMs (only chat models)"
            )

        disregard_cache = self.cache is not None and not self.cache
        new_arg_supported = inspect.signature(self._agenerate).parameters.get(
            "run_manager"
        )
        if get_llm_cache() is None or disregard_cache:
            if self.cache is not None and self.cache:
                raise ValueError(
                    "Asked to cache, but no cache found at `langchain.cache`."
                )
            run_managers = await asyncio.gather(
                *[
                    callback_manager.on_llm_start(
                        dumpd(self),
                        [prompt],
                        invocation_params=params,
                        options=options,
                        name=run_name,
                        batch_size=len(prompts),
                        run_id=run_id_,
                    )
                    for callback_manager, prompt, run_name, run_id_ in zip(
                        callback_managers, prompts, run_name_list, run_ids_list
                    )
                ]
            )
            run_managers = [r[0] for r in run_managers]  # type: ignore[misc]
            output = await self._agenerate_helper(
                prompts,
                stop,
                run_managers,  # type: ignore[arg-type]
                bool(new_arg_supported),
                **kwargs,  # type: ignore[arg-type]
            )
            return output
        if len(missing_prompts) > 0:
            run_managers = await asyncio.gather(
                *[
                    callback_managers[idx].on_llm_start(
                        dumpd(self),
                        [prompts[idx]],
                        invocation_params=params,
                        options=options,
                        name=run_name_list[idx],
                        batch_size=len(missing_prompts),
                    )
                    for idx in missing_prompt_idxs
                ]
            )
            run_managers = [r[0] for r in run_managers]  # type: ignore[misc]
            new_results = await self._agenerate_helper(
                missing_prompts,
                stop,
                run_managers,  # type: ignore[arg-type]
                bool(new_arg_supported),
                **kwargs,  # type: ignore[arg-type]
            )
            llm_output = await aupdate_cache(
                existing_prompts, llm_string, missing_prompt_idxs, new_results, prompts
            )
            run_info = (
                [RunInfo(run_id=run_manager.run_id) for run_manager in run_managers]  # type: ignore[attr-defined]
                if run_managers
                else None
            )
        else:
            llm_output = {}
            run_info = None
        generations = [existing_prompts[i] for i in range(len(prompts))]
        return LLMResult(generations=generations, llm_output=llm_output, run=run_info)

    @deprecated("0.1.7", alternative="invoke", removal="0.2.0")
    def __call__(

~~~

**Result 3**

~~~
exit code 0, 0.1s
"""Module tests interaction of chat model with caching abstraction.."""
from typing import Any, Dict, Optional, Tuple

import pytest

from langchain_core.caches import RETURN_VAL_TYPE, BaseCache
from langchain_core.globals import set_llm_cache
from langchain_core.language_models.fake_chat_models import (
    FakeListChatModel,
    GenericFakeChatModel,
)
from langchain_core.messages import AIMessage
from langchain_core.outputs import ChatGeneration


class InMemoryCache(BaseCache):
    """In-memory cache used for testing purposes."""

    def __init__(self) -> None:
        """Initialize with empty cache."""
        self._cache: Dict[Tuple[str, str], RETURN_VAL_TYPE] = {}

    def lookup(self, prompt: str, llm_string: str) -> Optional[RETURN_VAL_TYPE]:
        """Look up based on prompt and llm_string."""
        return self._cache.get((prompt, llm_string), None)

    def update(self, prompt: str, llm_string: str, return_val: RETURN_VAL_TYPE) -> None:
        """Update cache based on prompt and llm_string."""
        self._cache[(prompt, llm_string)] = return_val

    def clear(self, **kwargs: Any) -> None:
        """Clear cache."""
        self._cache = {}


def test_local_cache_sync() -> None:
    """Test that the local cache is being populated but not the global one."""
    global_cache = InMemoryCache()
    local_cache = InMemoryCache()
    try:
        set_llm_cache(global_cache)
        chat_model = FakeListChatModel(
            cache=local_cache, responses=["hello", "goodbye"]
        )
        assert chat_model.invoke("How are you?").content == "hello"
        # If the cache works we should get the same response since
        # the prompt is the same
        assert chat_model.invoke("How are you?").content == "hello"
        # The global cache should be empty
        assert global_cache._cache == {}
        # The local cache should be populated
        assert len(local_cache._cache) == 1
        llm_result = list(local_cache._cache.values())
        chat_generation = llm_result[0][0]
        assert isinstance(chat_generation, ChatGeneration)
        assert chat_generation.message.content == "hello"
        # Verify that another prompt will trigger the call to the model
        assert chat_model.invoke("meow?").content == "goodbye"
        # The global cache should be empty
        assert global_cache._cache == {}
        # The local cache should be populated
        assert len(local_cache._cache) == 2
    finally:
        set_llm_cache(None)


async def test_local_cache_async() -> None:
    # Use MockCache as the cache
    global_cache = InMemoryCache()
    local_cache = InMemoryCache()
    try:
        set_llm_cache(global_cache)
        chat_model = FakeListChatModel(
            cache=local_cache, responses=["hello", "goodbye"]
        )
        assert (await chat_model.ainvoke("How are you?")).content == "hello"
        # If the cache works we should get the same response since
        # the prompt is the same
        assert (await chat_model.ainvoke("How are you?")).content == "hello"
        # The global cache should be empty
        assert global_cache._cache == {}
        # The local cache should be populated
        assert len(local_cache._cache) == 1
        llm_result = list(local_cache._cache.values())
        chat_generation = llm_result[0][0]
        assert isinstance(chat_generation, ChatGeneration)
        assert chat_generation.message.content == "hello"
        # Verify that another prompt will trigger the call to the model
        assert chat_model.invoke("meow?").content == "goodbye"
        # The global cache should be empty
        assert global_cache._cache == {}
        # The local cache should be populated
        assert len(local_cache._cache) == 2
    finally:
        set_llm_cache(None)


def test_global_cache_sync() -> None:
    """Test that the global cache gets populated when cache = True."""
    global_cache = InMemoryCache()
    try:
        set_llm_cache(global_cache)
        chat_model = FakeListChatModel(
            cache=True, responses=["hello", "goodbye", "meow", "woof"]
        )
        assert (chat_model.invoke("How are you?")).content == "hello"
        # If the cache works we should get the same response since
        # the prompt is the same
        assert (chat_model.invoke("How are you?")).content == "hello"
        # The global cache should be populated
        assert len(global_cache._cache) == 1
        llm_result = list(global_cache._cache.values())
        chat_generation = llm_result[0][0]
        assert isinstance(chat_generation, ChatGeneration)
        assert chat_generation.message.content == "hello"
        # Verify that another prompt will trigger the call to the model
        assert chat_model.invoke("nice").content == "goodbye"
        # The local cache should be populated
        assert len(global_cache._cache) == 2
    finally:
        set_llm_cache(None)


async def test_global_cache_async() -> None:
    """Test that the global cache gets populated when cache = True."""
    global_cache = InMemoryCache()
    try:
        set_llm_cache(global_cache)
        chat_model = FakeListChatModel(
            cache=True, responses=["hello", "goodbye", "meow", "woof"]
        )
        assert (await chat_model.ainvoke("How are you?")).content == "hello"
        # If the cache works we should get the same response since
        # the prompt is the same
        assert (await chat_model.ainvoke("How are you?")).content == "hello"
        # The global cache should be populated
        assert len(global_cache._cache) == 1
        llm_result = list(global_cache._cache.values())
        chat_generation = llm_result[0][0]
        assert isinstance(chat_generation, ChatGeneration)
        assert chat_generation.message.content == "hello"
        # Verify that another prompt will trigger the call to the model
        assert chat_model.invoke("nice").content == "goodbye"
        # The local cache should be populated
        assert len(global_cache._cache) == 2
    finally:
        set_llm_cache(None)


def test_no_cache_sync() -> None:
    global_cache = InMemoryCache()
    try:
        set_llm_cache(global_cache)
        chat_model = FakeListChatModel(
            cache=False, responses=["hello", "goodbye"]
        )  # Set cache=False
        assert (chat_model.invoke("How are you?")).content == "hello"
        # The global cache should not be populated since cache=False
        # so we should get the second response
        assert (chat_model.invoke("How are you?")).content == "goodbye"
        # The global cache should not be populated since cache=False
        assert len(global_cache._cache) == 0
    finally:
        set_llm_cache(None)


async def test_no_cache_async() -> None:
    global_cache = InMemoryCache()
    try:
        set_llm_cache(global_cache)
        chat_model = FakeListChatModel(
            cache=False, responses=["hello", "goodbye"]
        )  # Set cache=False
        assert (await chat_model.ainvoke("How are you?")).content == "hello"
        # The global cache should not be populated since cache=False
        # so we should get the second response
        assert (await chat_model.ainvoke("How are you?")).content == "goodbye"
        # The global cache should not be populated since cache=False
        assert len(global_cache._cache) == 0
    finally:
        set_llm_cache(None)


async def test_global_cache_abatch() -> None:
    global_cache = InMemoryCache()
    try:
        set_llm_cache(global_cache)
        chat_model = FakeListChatModel(
            cache=True, responses=["hello", "goodbye", "meow", "woof"]
        )
        results = await chat_model.abatch(["first prompt", "second prompt"])
        assert results[0].content == "hello"
        assert results[1].content == "goodbye"

        # Now try with the same prompt
        results = await chat_model.abatch(["first prompt", "first prompt"])
        assert results[0].content == "hello"
        assert results[1].content == "hello"

        ## RACE CONDITION -- note behavior is different from sync
        # Now, reset cache and test the race condition
        # For now we just hard-code the result, if this changes
        # we can investigate further
        global_cache = InMemoryCache()
        set_llm_cache(global_cache)
        assert global_cache._cache == {}
        results = await chat_model.abatch(["prompt", "prompt"])
        # suspecting that tasks will be scheduled and executed in order
        # if this ever fails, we can relax to a set comparison
        # Cache misses likely guaranteed?
        assert results[0].content == "meow"
        assert results[1].content == "woof"
    finally:
        set_llm_cache(None)


def test_global_cache_batch() -> None:
    global_cache = InMemoryCache()
    try:
        set_llm_cache(global_cache)
        chat_model = FakeListChatModel(
            cache=True, responses=["hello", "goodbye", "meow", "woof"]
        )
        results = chat_model.batch(["first prompt", "second prompt"])
        # These may be in any order
        assert {results[0].content, results[1].content} == {"hello", "goodbye"}

        # Now try with the same prompt
        results = chat_model.batch(["first prompt", "first prompt"])
        # These could be either "hello" or "goodbye" and should be identical
        assert results[0].content == results[1].content
        assert {results[0].content, results[1].content}.issubset({"hello", "goodbye"})

        ## RACE CONDITION -- note behavior is different from async
        # Now, reset cache and test the race condition
        # For now we just hard-code the result, if this changes
        # we can investigate further
        global_cache = InMemoryCache()
        set_llm_cache(global_cache)
        assert global_cache._cache == {}
        results = chat_model.batch(
            [
                "prompt",
                "prompt",
            ]
        )
        assert {results[0].content, results[1].content} == {"meow"}
    finally:
        set_llm_cache(None)


@pytest.mark.xfail(reason="Abstraction does not support caching for streaming yet.")
def test_global_cache_stream() -> None:
    """Test streaming."""
    global_cache = InMemoryCache()
    try:
        set_llm_cache(global_cache)
        messages = [
            AIMessage(content="hello world"),
            AIMessage(content="goodbye world"),
        ]
        model = GenericFakeChatModel(messages=iter(messages), cache=True)
        chunks = [chunk for chunk in model.stream("some input")]
        assert len(chunks) == 3
        # Assert that streaming information gets cached
        assert global_cache._cache != {}
    finally:
        set_llm_cache(None)
"""
.. warning::
  Beta Feature!

**Cache** provides an optional caching layer for LLMs.

Cache is useful for two reasons:

- It can save you money by reducing the number of API calls you make to the LLM
  provider if you're often requesting the same completion multiple times.
- It can speed up your application by reducing the number of API calls you make
  to the LLM provider.

Cache directly competes with Memory. See documentation for Pros and Cons.

**Class hierarchy:**

.. code-block::

    BaseCache --> <name>Cache  # Examples: InMemoryCache, RedisCache, GPTCache
"""
from __future__ import annotations

from abc import ABC, abstractmethod
from typing import Any, Optional, Sequence

from langchain_core.outputs import Generation
from langchain_core.runnables import run_in_executor

RETURN_VAL_TYPE = Sequence[Generation]


class BaseCache(ABC):
    """Base interface for cache."""

    @abstractmethod
    def lookup(self, prompt: str, llm_string: str) -> Optional[RETURN_VAL_TYPE]:
        """Look up based on prompt and llm_string."""

    @abstractmethod
    def update(self, prompt: str, llm_string: str, return_val: RETURN_VAL_TYPE) -> None:
        """Update cache based on prompt and llm_string."""

    @abstractmethod
    def clear(self, **kwargs: Any) -> None:
        """Clear cache that can take additional keyword arguments."""

    async def alookup(self, prompt: str, llm_string: str) -> Optional[RETURN_VAL_TYPE]:
        """Look up based on prompt and llm_string."""
        return await run_in_executor(None, self.lookup, prompt, llm_string)

    async def aupdate(
        self, prompt: str, llm_string: str, return_val: RETURN_VAL_TYPE
    ) -> None:
        """Update cache based on prompt and llm_string."""
        return await run_in_executor(None, self.update, prompt, llm_string, return_val)

    async def aclear(self, **kwargs: Any) -> None:
        """Clear cache that can take additional keyword arguments."""
        return await run_in_executor(None, self.clear, **kwargs)


LanguageModelInput = Union[PromptValue, str, Sequence[MessageLikeRepresentation]]
LanguageModelOutput = Union[BaseMessage, str]
LanguageModelLike = Runnable[LanguageModelInput, LanguageModelOutput]
LanguageModelOutputVar = TypeVar("LanguageModelOutputVar", BaseMessage, str)


def _get_verbosity() -> bool:
    from langchain_core.globals import get_verbose

    return get_verbose()


class BaseLanguageModel(
    RunnableSerializable[LanguageModelInput, LanguageModelOutputVar], ABC
):
    """Abstract base class for interfacing with language models.

    All language model wrappers inherit from BaseLanguageModel.
    """

    cache: Union[BaseCache, bool, None] = None
    """Whether to cache the response.

    * If true, will use the global cache.
    * If false, will not use a cache
    * If None, will use the global cache if it's set, otherwise no cache.
    * If instance of BaseCache, will use the provided cache.

    Caching is not currently supported for streaming methods of models.
    """
    verbose: bool = Field(default_factory=_get_verbosity)
    """Whether to print out response text."""
    callbacks: Callbacks = Field(default=None, exclude=True)
    """Callbacks to add to the run trace."""
    tags: Optional[List[str]] = Field(default=None, exclude=True)
    """Tags to add to the run trace."""
    metadata: Optional[Dict[str, Any]] = Field(default=None, exclude=True)
    """Metadata to add to the run trace."""

    @validator("verbose", pre=True, always=True)
    def set_verbose(cls, verbose: Optional[bool]) -> bool:
        """If verbose is None, set it.

        This allows users to pass in None as verbose to access the global setting.
        """
        if verbose is None:
            return _get_verbosity()
        else:
            return verbose

    @property
    def InputType(self) -> TypeAlias:
        """Get the input type for this runnable."""
        from langchain_core.prompt_values import (
            ChatPromptValueConcrete,
            StringPromptValue,
        )

        # This is a version of LanguageModelInput which replaces the abstract
        # base class BaseMessage with a union of its subclasses, which makes
        # for a much better schema.
        return Union[
            str,
            Union[StringPromptValue, ChatPromptValueConcrete],

~~~

#### 4. bash

~~~
cd /testbed/libs/core; ls -a /testbed | head -50; which -a python3 python3.11 poetry conda uv; ls -d /testbed/.venv /opt/* /root/.venv /venv ~/.pyenv /testbed/libs/core/.venv /usr/local/bin/python* 2>/dev/null; find / -name "python*" -path "*bin*" -not -path "/proc/*" 2>/dev/null | head -20
~~~

**Result 4**

~~~
exit code 0, 0.4s
.
..
.devcontainer
.git
.gitattributes
.github
.gitignore
.readthedocs.yaml
CITATION.cff
LICENSE
MIGRATE.md
Makefile
README.md
SECURITY.md
cookbook
docker
docs
libs
poetry.lock
poetry.toml
pyproject.toml
templates
/usr/bin/python3
/bin/python3
/root/.local/bin/poetry
/root/.local/share/pypoetry/venv/bin/python3
/root/.local/share/pypoetry/venv/bin/python
/root/.local/share/pypoetry/venv/bin/python3.10
/usr/bin/python3
/usr/bin/python3.10
/usr/bin/python3.10-config
/usr/bin/python3-config
/usr/share/binfmts/python3.10
/usr/lib/binfmt.d/python3.10.conf

~~~

#### 5. bash

~~~
cd /testbed/libs/core; sed -n 176,196p langchain_core/language_models/llms.py; echo -----; sed -n 700,790p langchain_core/language_models/llms.py; grep -n "_identifying_params" -A8 langchain_core/language_models/llms.py; grep -n "def dict" -A6 langchain_core/language_models/llms.py
~~~

**Result 5**

~~~
exit code 0, 0.2s
async def aupdate_cache(
    existing_prompts: Dict[int, List],
    llm_string: str,
    missing_prompt_idxs: List[int],
    new_results: LLMResult,
    prompts: List[str],
) -> Optional[dict]:
    """Update the cache and get the LLM output. Async version"""
    llm_cache = get_llm_cache()
    for i, result in enumerate(new_results.generations):
        existing_prompts[missing_prompt_idxs[i]] = result
        prompt = prompts[missing_prompt_idxs[i]]
        if llm_cache:
            await llm_cache.aupdate(prompt, llm_string, result)
    llm_output = new_results.llm_output
    return llm_output


class BaseLLM(BaseLanguageModel[str], ABC):
    """Base LLM abstract interface.

-----
                CallbackManager.configure(
                    cast(Callbacks, callbacks),
                    self.callbacks,
                    self.verbose,
                    cast(List[str], tags),
                    self.tags,
                    cast(Dict[str, Any], metadata),
                    self.metadata,
                )
            ] * len(prompts)
            run_name_list = [cast(Optional[str], run_name)] * len(prompts)
        run_ids_list = self._get_run_ids_list(run_id, prompts)
        params = self.dict()
        params["stop"] = stop
        options = {"stop": stop}
        (
            existing_prompts,
            llm_string,
            missing_prompt_idxs,
            missing_prompts,
        ) = get_prompts(params, prompts)
        if isinstance(self.cache, BaseCache):
            raise NotImplementedError(
                "Local cache is not yet supported for " "LLMs (only chat models)"
            )
        disregard_cache = self.cache is not None and not self.cache
        new_arg_supported = inspect.signature(self._generate).parameters.get(
            "run_manager"
        )
        if get_llm_cache() is None or disregard_cache:
            if self.cache is not None and self.cache:
                raise ValueError(
                    "Asked to cache, but no cache found at `langchain.cache`."
                )
            run_managers = [
                callback_manager.on_llm_start(
                    dumpd(self),
                    [prompt],
                    invocation_params=params,
                    options=options,
                    name=run_name,
                    batch_size=len(prompts),
                    run_id=run_id_,
                )[0]
                for callback_manager, prompt, run_name, run_id_ in zip(
                    callback_managers, prompts, run_name_list, run_ids_list
                )
            ]
            output = self._generate_helper(
                prompts, stop, run_managers, bool(new_arg_supported), **kwargs
            )
            return output
        if len(missing_prompts) > 0:
            run_managers = [
                callback_managers[idx].on_llm_start(
                    dumpd(self),
                    [prompts[idx]],
                    invocation_params=params,
                    options=options,
                    name=run_name_list[idx],
                    batch_size=len(missing_prompts),
                )[0]
                for idx in missing_prompt_idxs
            ]
            new_results = self._generate_helper(
                missing_prompts, stop, run_managers, bool(new_arg_supported), **kwargs
            )
            llm_output = update_cache(
                existing_prompts, llm_string, missing_prompt_idxs, new_results, prompts
            )
            run_info = (
                [RunInfo(run_id=run_manager.run_id) for run_manager in run_managers]
                if run_managers
                else None
            )
        else:
            llm_output = {}
            run_info = None
        generations = [existing_prompts[i] for i in range(len(prompts))]
        return LLMResult(generations=generations, llm_output=llm_output, run=run_info)

    @staticmethod
    def _get_run_ids_list(
        run_id: Optional[Union[uuid.UUID, List[Optional[uuid.UUID]]]], prompts: list
    ) -> list:
        if run_id is None:
            return [None] * len(prompts)
        if isinstance(run_id, list):
            if len(run_id) != len(prompts):
                raise ValueError(
                    "Number of manually provided run_id's does not match batch length."
1116:        return f"{cls_name}\nParams: {self._identifying_params}"
1117-
1118-    @property
1119-    @abstractmethod
1120-    def _llm_type(self) -> str:
1121-        """Return type of llm."""
1122-
1123-    def dict(self, **kwargs: Any) -> Dict:
1124-        """Return a dictionary of the LLM."""
1125:        starter_dict = dict(self._identifying_params)
1126-        starter_dict["_type"] = self._llm_type
1127-        return starter_dict
1128-
1129-    def save(self, file_path: Union[Path, str]) -> None:
1130-        """Save the LLM.
1131-
1132-        Args:
1133-            file_path: Path to file to save the LLM to.
1123:    def dict(self, **kwargs: Any) -> Dict:
1124-        """Return a dictionary of the LLM."""
1125-        starter_dict = dict(self._identifying_params)
1126-        starter_dict["_type"] = self._llm_type
1127-        return starter_dict
1128-
1129-    def save(self, file_path: Union[Path, str]) -> None:

~~~

#### 6. bash

~~~
cd /testbed/libs/core; cat langchain_core/language_models/fake.py; cat tests/unit_tests/language_models/llms/test_base.py; cat langchain_core/globals.py | sed -n 140,220p; grep -rn "local cache\|Local cache\|no cache found" /testbed/libs /testbed/docs --include=*.py --include=*.ipynb --include=*.md* -i | head -20
~~~

**Result 6**

~~~
exit code 0, 0.3s
import asyncio
import time
from typing import Any, AsyncIterator, Iterator, List, Mapping, Optional

from langchain_core.callbacks import (
    AsyncCallbackManagerForLLMRun,
    CallbackManagerForLLMRun,
)
from langchain_core.language_models import LanguageModelInput
from langchain_core.language_models.llms import LLM
from langchain_core.runnables import RunnableConfig


class FakeListLLM(LLM):
    """Fake LLM for testing purposes."""

    responses: List[str]
    sleep: Optional[float] = None
    i: int = 0

    @property
    def _llm_type(self) -> str:
        """Return type of llm."""
        return "fake-list"

    def _call(
        self,
        prompt: str,
        stop: Optional[List[str]] = None,
        run_manager: Optional[CallbackManagerForLLMRun] = None,
        **kwargs: Any,
    ) -> str:
        """Return next response"""
        response = self.responses[self.i]
        if self.i < len(self.responses) - 1:
            self.i += 1
        else:
            self.i = 0
        return response

    async def _acall(
        self,
        prompt: str,
        stop: Optional[List[str]] = None,
        run_manager: Optional[AsyncCallbackManagerForLLMRun] = None,
        **kwargs: Any,
    ) -> str:
        """Return next response"""
        response = self.responses[self.i]
        if self.i < len(self.responses) - 1:
            self.i += 1
        else:
            self.i = 0
        return response

    @property
    def _identifying_params(self) -> Mapping[str, Any]:
        return {"responses": self.responses}


class FakeStreamingListLLM(FakeListLLM):
    """Fake streaming list LLM for testing purposes."""

    error_on_chunk_number: Optional[int] = None

    def stream(
        self,
        input: LanguageModelInput,
        config: Optional[RunnableConfig] = None,
        *,
        stop: Optional[List[str]] = None,
        **kwargs: Any,
    ) -> Iterator[str]:
        result = self.invoke(input, config)
        for i_c, c in enumerate(result):
            if self.sleep is not None:
                time.sleep(self.sleep)

            if (
                self.error_on_chunk_number is not None
                and i_c == self.error_on_chunk_number
            ):
                raise Exception("Fake error")
            yield c

    async def astream(
        self,
        input: LanguageModelInput,
        config: Optional[RunnableConfig] = None,
        *,
        stop: Optional[List[str]] = None,
        **kwargs: Any,
    ) -> AsyncIterator[str]:
        result = await self.ainvoke(input, config)
        for i_c, c in enumerate(result):
            if self.sleep is not None:
                await asyncio.sleep(self.sleep)

            if (
                self.error_on_chunk_number is not None
                and i_c == self.error_on_chunk_number
            ):
                raise Exception("Fake error")
            yield c
from typing import Any, AsyncIterator, Iterator, List, Optional

import pytest

from langchain_core.callbacks import (
    AsyncCallbackManagerForLLMRun,
    CallbackManagerForLLMRun,
)
from langchain_core.language_models import BaseLLM, FakeListLLM, FakeStreamingListLLM
from langchain_core.outputs import Generation, GenerationChunk, LLMResult
from langchain_core.tracers.context import collect_runs
from tests.unit_tests.fake.callbacks import (
    BaseFakeCallbackHandler,
    FakeAsyncCallbackHandler,
    FakeCallbackHandler,
)


def test_batch() -> None:
    llm = FakeListLLM(responses=["foo"] * 3)
    output = llm.batch(["foo", "bar", "foo"])
    assert output == ["foo"] * 3

    output = llm.batch(["foo", "bar", "foo"], config={"max_concurrency": 2})
    assert output == ["foo"] * 3


async def test_abatch() -> None:
    llm = FakeListLLM(responses=["foo"] * 3)
    output = await llm.abatch(["foo", "bar", "foo"])
    assert output == ["foo"] * 3

    output = await llm.abatch(["foo", "bar", "foo"], config={"max_concurrency": 2})
    assert output == ["foo"] * 3


def test_batch_size() -> None:
    llm = FakeListLLM(responses=["foo"] * 3)
    with collect_runs() as cb:
        llm.batch(["foo", "bar", "foo"], {"callbacks": [cb]})
        assert all([(r.extra or {}).get("batch_size") == 3 for r in cb.traced_runs])
        assert len(cb.traced_runs) == 3
    llm = FakeListLLM(responses=["foo"])
    with collect_runs() as cb:
        llm.batch(["foo"], {"callbacks": [cb]})
        assert all([(r.extra or {}).get("batch_size") == 1 for r in cb.traced_runs])
        assert len(cb.traced_runs) == 1

    llm = FakeListLLM(responses=["foo"])
    with collect_runs() as cb:
        llm.invoke("foo")
        assert len(cb.traced_runs) == 1
        assert (cb.traced_runs[0].extra or {}).get("batch_size") == 1

    llm = FakeListLLM(responses=["foo"])
    with collect_runs() as cb:
        list(llm.stream("foo"))
        assert len(cb.traced_runs) == 1
        assert (cb.traced_runs[0].extra or {}).get("batch_size") == 1

    llm = FakeListLLM(responses=["foo"] * 1)
    with collect_runs() as cb:
        llm.predict("foo")
        assert len(cb.traced_runs) == 1
        assert (cb.traced_runs[0].extra or {}).get("batch_size") == 1


async def test_async_batch_size() -> None:
    llm = FakeListLLM(responses=["foo"] * 3)
    with collect_runs() as cb:
        await llm.abatch(["foo", "bar", "foo"], {"callbacks": [cb]})
        assert all([(r.extra or {}).get("batch_size") == 3 for r in cb.traced_runs])
        assert len(cb.traced_runs) == 3
    llm = FakeListLLM(responses=["foo"])
    with collect_runs() as cb:
        await llm.abatch(["foo"], {"callbacks": [cb]})
        assert all([(r.extra or {}).get("batch_size") == 1 for r in cb.traced_runs])
        assert len(cb.traced_runs) == 1

    llm = FakeListLLM(responses=["foo"])
    with collect_runs() as cb:
        await llm.ainvoke("foo")
        assert len(cb.traced_runs) == 1
        assert (cb.traced_runs[0].extra or {}).get("batch_size") == 1

    llm = FakeListLLM(responses=["foo"])
    with collect_runs() as cb:
        async for _ in llm.astream("foo"):
            pass
        assert len(cb.traced_runs) == 1
        assert (cb.traced_runs[0].extra or {}).get("batch_size") == 1


async def test_stream_error_callback() -> None:
    message = "test"

    def eval_response(callback: BaseFakeCallbackHandler, i: int) -> None:
        assert callback.errors == 1
        assert len(callback.errors_args) == 1
        llm_result: LLMResult = callback.errors_args[0]["kwargs"]["response"]
        if i == 0:
            assert llm_result.generations == []
        else:
            assert llm_result.generations[0][0].text == message[:i]

    for i in range(0, 2):
        llm = FakeStreamingListLLM(
            responses=[message],
            error_on_chunk_number=i,
        )
        with pytest.raises(Exception):
            cb_async = FakeAsyncCallbackHandler()
            async for _ in llm.astream("Dummy message", callbacks=[cb_async]):
                pass
            eval_response(cb_async, i)

            cb_sync = FakeCallbackHandler()
            for _ in llm.stream("Dumy message", callbacks=[cb_sync]):
                pass

            eval_response(cb_sync, i)


async def test_astream_fallback_to_ainvoke() -> None:
    """Test astream uses appropriate implementation."""

    class ModelWithGenerate(BaseLLM):
        def _generate(
            self,
            prompts: List[str],
            stop: Optional[List[str]] = None,
            run_manager: Optional[CallbackManagerForLLMRun] = None,
            **kwargs: Any,
        ) -> LLMResult:
            generations = [Generation(text="hello")]
            return LLMResult(generations=[generations])

        @property
        def _llm_type(self) -> str:
            return "fake-chat-model"

    model = ModelWithGenerate()
    chunks = [chunk for chunk in model.stream("anything")]
    assert chunks == ["hello"]

    chunks = [chunk async for chunk in model.astream("anything")]
    assert chunks == ["hello"]


async def test_astream_implementation_fallback_to_stream() -> None:
    """Test astream uses appropriate implementation."""

    class ModelWithSyncStream(BaseLLM):
        def _generate(
            self,
            prompts: List[str],
            stop: Optional[List[str]] = None,
            run_manager: Optional[CallbackManagerForLLMRun] = None,
            **kwargs: Any,
        ) -> LLMResult:
            """Top Level call"""
            raise NotImplementedError()

        def _stream(
            self,
            prompt: str,
            stop: Optional[List[str]] = None,
            run_manager: Optional[CallbackManagerForLLMRun] = None,
            **kwargs: Any,
        ) -> Iterator[GenerationChunk]:
            """Stream the output of the model."""
            yield GenerationChunk(text="a")
            yield GenerationChunk(text="b")

        @property
        def _llm_type(self) -> str:
            return "fake-chat-model"

    model = ModelWithSyncStream()
    chunks = [chunk for chunk in model.stream("anything")]
    assert chunks == ["a", "b"]
    assert type(model)._astream == BaseLLM._astream
    astream_chunks = [chunk async for chunk in model.astream("anything")]
    assert astream_chunks == ["a", "b"]


async def test_astream_implementation_uses_astream() -> None:
    """Test astream uses appropriate implementation."""

    class ModelWithAsyncStream(BaseLLM):
        def _generate(
            self,
            prompts: List[str],
            stop: Optional[List[str]] = None,
            run_manager: Optional[CallbackManagerForLLMRun] = None,
            **kwargs: Any,
        ) -> LLMResult:
            """Top Level call"""
            raise NotImplementedError()

        async def _astream(
            self,
            prompt: str,
            stop: Optional[List[str]] = None,
            run_manager: Optional[AsyncCallbackManagerForLLMRun] = None,
            **kwargs: Any,
        ) -> AsyncIterator[GenerationChunk]:
            """Stream the output of the model."""
            yield GenerationChunk(text="a")
            yield GenerationChunk(text="b")

        @property
        def _llm_type(self) -> str:
            return "fake-chat-model"

    model = ModelWithAsyncStream()
    chunks = [chunk async for chunk in model.astream("anything")]
    assert chunks == ["a", "b"]
        import langchain  # type: ignore[import]

        # We're about to run some deprecated code, don't report warnings from it.
        # The user called the correct (non-deprecated) code path and shouldn't get warnings.
        with warnings.catch_warnings():
            warnings.filterwarnings(
                "ignore",
                message=(
                    "Importing llm_cache from langchain root module is no longer supported"
                ),
            )
            # N.B.: This is a workaround for an unfortunate quirk of Python's
            #       module-level `__getattr__()` implementation:
            # https://github.com/langchain-ai/langchain/pull/11311#issuecomment-1743780004
            #
            # Remove it once `langchain.llm_cache` is no longer supported, and
            # once all users have migrated to using `set_llm_cache()` here.
            langchain.llm_cache = value
    except ImportError:
        pass

    global _llm_cache
    _llm_cache = value


def get_llm_cache() -> "BaseCache":
    """Get the value of the `llm_cache` global setting."""
    try:
        import langchain  # type: ignore[import]

        # We're about to run some deprecated code, don't report warnings from it.
        # The user called the correct (non-deprecated) code path and shouldn't get warnings.
        with warnings.catch_warnings():
            warnings.filterwarnings(
                "ignore",
                message=(
                    "Importing llm_cache from langchain root module is no longer supported"
                ),
            )
            # N.B.: This is a workaround for an unfortunate quirk of Python's
            #       module-level `__getattr__()` implementation:
            # https://github.com/langchain-ai/langchain/pull/11311#issuecomment-1743780004
            #
            # Remove it once `langchain.llm_cache` is no longer supported, and
            # once all users have migrated to using `set_llm_cache()` here.
            #
            # In the meantime, the `llm_cache` setting returns whichever of
            # its two backing sources is truthy (not `None` and non-empty),
            # or the old value if both are falsy. This accommodates users
            # who haven't migrated to using `set_llm_cache()` yet.
            # Those users are getting deprecation warnings directing them
            # to use `set_llm_cache()` when they import `langhchain.llm_cache`.
            old_llm_cache = langchain.llm_cache
    except ImportError:
        old_llm_cache = None

    global _llm_cache
    return _llm_cache or old_llm_cache
/testbed/libs/core/tests/unit_tests/language_models/chat_models/test_cache.py:37:    """Test that the local cache is being populated but not the global one."""
/testbed/libs/core/tests/unit_tests/language_models/chat_models/test_cache.py:51:        # The local cache should be populated
/testbed/libs/core/tests/unit_tests/language_models/chat_models/test_cache.py:61:        # The local cache should be populated
/testbed/libs/core/tests/unit_tests/language_models/chat_models/test_cache.py:82:        # The local cache should be populated
/testbed/libs/core/tests/unit_tests/language_models/chat_models/test_cache.py:92:        # The local cache should be populated
/testbed/libs/core/tests/unit_tests/language_models/chat_models/test_cache.py:118:        # The local cache should be populated
/testbed/libs/core/tests/unit_tests/language_models/chat_models/test_cache.py:144:        # The local cache should be populated
/testbed/libs/core/langchain_core/language_models/chat_models.py:594:                    "Asked to cache, but no cache found at `langchain.cache`."
/testbed/libs/core/langchain_core/language_models/chat_models.py:672:                    "Asked to cache, but no cache found at `langchain.cache`."
/testbed/libs/core/langchain_core/language_models/llms.py:723:                "Local cache is not yet supported for " "LLMs (only chat models)"
/testbed/libs/core/langchain_core/language_models/llms.py:732:                    "Asked to cache, but no cache found at `langchain.cache`."
/testbed/libs/core/langchain_core/language_models/llms.py:936:                "Local cache is not yet supported for " "LLMs (only chat models)"
/testbed/libs/core/langchain_core/language_models/llms.py:946:                    "Asked to cache, but no cache found at `langchain.cache`."

~~~

#### 7. bash

~~~
cd /testbed/libs; cat langchain/tests/unit_tests/llms/test_base.py; sed -n 1,400p langchain/tests/unit_tests/test_cache.py; git log --oneline -5 -- core/tests/unit_tests/language_models/chat_models/test_cache.py; git log --stat -3 -S"Local cache is not yet" | head -40; grep -rnw "get_prompts\|aget_prompts\|update_cache\|aupdate_cache" --include=*.py . | grep -v "self\." | head -20
~~~

**Result 7**

~~~
exit code 0, 3.9s
"""Test base LLM functionality."""
from sqlalchemy import Column, Integer, Sequence, String, create_engine

try:
    from sqlalchemy.orm import declarative_base
except ImportError:
    from sqlalchemy.ext.declarative import declarative_base

from langchain_core.outputs import Generation, LLMResult

from langchain.cache import InMemoryCache, SQLAlchemyCache
from langchain.globals import get_llm_cache, set_llm_cache
from langchain.llms.base import __all__
from tests.unit_tests.llms.fake_llm import FakeLLM

EXPECTED_ALL = [
    "BaseLLM",
    "LLM",
    "BaseLanguageModel",
]


def test_all_imports() -> None:
    assert set(__all__) == set(EXPECTED_ALL)


def test_caching() -> None:
    """Test caching behavior."""
    set_llm_cache(InMemoryCache())
    llm = FakeLLM()
    params = llm.dict()
    params["stop"] = None
    llm_string = str(sorted([(k, v) for k, v in params.items()]))
    get_llm_cache().update("foo", llm_string, [Generation(text="fizz")])
    output = llm.generate(["foo", "bar", "foo"])
    expected_cache_output = [Generation(text="foo")]
    cache_output = get_llm_cache().lookup("bar", llm_string)
    assert cache_output == expected_cache_output
    set_llm_cache(None)
    expected_generations = [
        [Generation(text="fizz")],
        [Generation(text="foo")],
        [Generation(text="fizz")],
    ]
    expected_output = LLMResult(
        generations=expected_generations,
        llm_output=None,
    )
    assert output == expected_output


def test_custom_caching() -> None:
    """Test custom_caching behavior."""
    Base = declarative_base()

    class FulltextLLMCache(Base):  # type: ignore
        """Postgres table for fulltext-indexed LLM Cache."""

        __tablename__ = "llm_cache_fulltext"
        id = Column(Integer, Sequence("cache_id"), primary_key=True)
        prompt = Column(String, nullable=False)
        llm = Column(String, nullable=False)
        idx = Column(Integer)
        response = Column(String)

    engine = create_engine("sqlite://")
    set_llm_cache(SQLAlchemyCache(engine, FulltextLLMCache))
    llm = FakeLLM()
    params = llm.dict()
    params["stop"] = None
    llm_string = str(sorted([(k, v) for k, v in params.items()]))
    get_llm_cache().update("foo", llm_string, [Generation(text="fizz")])
    output = llm.generate(["foo", "bar", "foo"])
    expected_cache_output = [Generation(text="foo")]
    cache_output = get_llm_cache().lookup("bar", llm_string)
    assert cache_output == expected_cache_output
    set_llm_cache(None)
    expected_generations = [
        [Generation(text="fizz")],
        [Generation(text="foo")],
        [Generation(text="fizz")],
    ]
    expected_output = LLMResult(
        generations=expected_generations,
        llm_output=None,
    )
    assert output == expected_output
"""Test caching for LLMs and ChatModels."""
import sqlite3
from typing import Dict, Generator, List, Union

import pytest
from _pytest.fixtures import FixtureRequest
from langchain_community.chat_models import FakeListChatModel
from langchain_community.llms import FakeListLLM
from langchain_core.language_models.chat_models import BaseChatModel
from langchain_core.language_models.llms import BaseLLM
from langchain_core.load import dumps
from langchain_core.messages import AIMessage, BaseMessage, HumanMessage
from langchain_core.outputs import ChatGeneration, Generation
from sqlalchemy import create_engine
from sqlalchemy.orm import Session

from langchain.cache import InMemoryCache, SQLAlchemyCache
from langchain.globals import get_llm_cache, set_llm_cache


def get_sqlite_cache() -> SQLAlchemyCache:
    return SQLAlchemyCache(
        engine=create_engine(
            "sqlite://", creator=lambda: sqlite3.connect("file::memory:?cache=shared")
        )
    )


CACHE_OPTIONS = [
    InMemoryCache,
    get_sqlite_cache,
]


@pytest.fixture(autouse=True, params=CACHE_OPTIONS)
def set_cache_and_teardown(request: FixtureRequest) -> Generator[None, None, None]:
    # Will be run before each test
    cache_instance = request.param
    set_llm_cache(cache_instance())
    if llm_cache := get_llm_cache():
        llm_cache.clear()
    else:
        raise ValueError("Cache not set. This should never happen.")

    yield

    # Will be run after each test
    if llm_cache:
        llm_cache.clear()
        set_llm_cache(None)
    else:
        raise ValueError("Cache not set. This should never happen.")


async def test_llm_caching() -> None:
    prompt = "How are you?"
    response = "Test response"
    cached_response = "Cached test response"
    llm = FakeListLLM(responses=[response])
    if llm_cache := get_llm_cache():
        # sync test
        llm_cache.update(
            prompt=prompt,
            llm_string=create_llm_string(llm),
            return_val=[Generation(text=cached_response)],
        )
        assert llm.invoke(prompt) == cached_response
        # async test
        await llm_cache.aupdate(
            prompt=prompt,
            llm_string=create_llm_string(llm),
            return_val=[Generation(text=cached_response)],
        )
        assert await llm.ainvoke(prompt) == cached_response
    else:
        raise ValueError(
            "The cache not set. This should never happen, as the pytest fixture "
            "`set_cache_and_teardown` always sets the cache."
        )


def test_old_sqlite_llm_caching() -> None:
    llm_cache = get_llm_cache()
    if isinstance(llm_cache, SQLAlchemyCache):
        prompt = "How are you?"
        response = "Test response"
        cached_response = "Cached test response"
        llm = FakeListLLM(responses=[response])
        items = [
            llm_cache.cache_schema(
                prompt=prompt,
                llm=create_llm_string(llm),
                response=cached_response,
                idx=0,
            )
        ]
        with Session(llm_cache.engine) as session, session.begin():
            for item in items:
                session.merge(item)
        assert llm(prompt) == cached_response


async def test_chat_model_caching() -> None:
    prompt: List[BaseMessage] = [HumanMessage(content="How are you?")]
    response = "Test response"
    cached_response = "Cached test response"
    cached_message = AIMessage(content=cached_response)
    llm = FakeListChatModel(responses=[response])
    if llm_cache := get_llm_cache():
        # sync test
        llm_cache.update(
            prompt=dumps(prompt),
            llm_string=llm._get_llm_string(),
            return_val=[ChatGeneration(message=cached_message)],
        )
        result = llm(prompt)
        assert isinstance(result, AIMessage)
        assert result.content == cached_response

        # async test
        await llm_cache.aupdate(
            prompt=dumps(prompt),
            llm_string=llm._get_llm_string(),
            return_val=[ChatGeneration(message=cached_message)],
        )
        result = await llm.ainvoke(prompt)
        assert isinstance(result, AIMessage)
        assert result.content == cached_response
    else:
        raise ValueError(
            "The cache not set. This should never happen, as the pytest fixture "
            "`set_cache_and_teardown` always sets the cache."
        )


async def test_chat_model_caching_params() -> None:
    prompt: List[BaseMessage] = [HumanMessage(content="How are you?")]
    response = "Test response"
    cached_response = "Cached test response"
    cached_message = AIMessage(content=cached_response)
    llm = FakeListChatModel(responses=[response])
    if llm_cache := get_llm_cache():
        # sync test
        llm_cache.update(
            prompt=dumps(prompt),
            llm_string=llm._get_llm_string(functions=[]),
            return_val=[ChatGeneration(message=cached_message)],
        )
        result = llm(prompt, functions=[])
        result_no_params = llm(prompt)
        assert isinstance(result, AIMessage)
        assert result.content == cached_response
        assert isinstance(result_no_params, AIMessage)
        assert result_no_params.content == response

        # async test
        await llm_cache.aupdate(
            prompt=dumps(prompt),
            llm_string=llm._get_llm_string(functions=[]),
            return_val=[ChatGeneration(message=cached_message)],
        )
        result = await llm.ainvoke(prompt, functions=[])
        result_no_params = await llm.ainvoke(prompt)
        assert isinstance(result, AIMessage)
        assert result.content == cached_response
        assert isinstance(result_no_params, AIMessage)
        assert result_no_params.content == response
    else:
        raise ValueError(
            "The cache not set. This should never happen, as the pytest fixture "
            "`set_cache_and_teardown` always sets the cache."
        )


async def test_llm_cache_clear() -> None:
    prompt = "How are you?"
    expected_response = "Test response"
    cached_response = "Cached test response"
    llm = FakeListLLM(responses=[expected_response])
    if llm_cache := get_llm_cache():
        # sync test
        llm_cache.update(
            prompt=prompt,
            llm_string=create_llm_string(llm),
            return_val=[Generation(text=cached_response)],
        )
        llm_cache.clear()
        response = llm(prompt)
        assert response == expected_response

        # async test
        await llm_cache.aupdate(
            prompt=prompt,
            llm_string=create_llm_string(llm),
            return_val=[Generation(text=cached_response)],
        )
        await llm_cache.aclear()
        response = await llm.ainvoke(prompt)
        assert response == expected_response
    else:
        raise ValueError(
            "The cache not set. This should never happen, as the pytest fixture "
            "`set_cache_and_teardown` always sets the cache."
        )


def create_llm_string(llm: Union[BaseLLM, BaseChatModel]) -> str:
    _dict: Dict = llm.dict()
    _dict["stop"] = None
    return str(sorted([(k, v) for k, v in _dict.items()]))
50f93d86e core[minor]: Enhance cache flexibility in BaseChatModel (#17386)
commit 50f93d86ec56a92e1d0f5b390514d9a67a95d083
Author: [author removed]
Date:   Tue Mar 19 09:26:58 2024 -0600

    core[minor]: Enhance cache flexibility in BaseChatModel (#17386)

    - **Description:** Enhanced the `BaseChatModel` to support an
    `Optional[Union[bool, BaseCache]]` type for the `cache` attribute,
    allowing for both boolean flags and custom cache implementations.
    Implemented logic within chat model methods to utilize the provided
    custom cache implementation effectively. This change aims to provide
    more flexibility in caching strategies for chat models.
      - **Issue:** Implements enhancement request #17242.
    - **Dependencies:** No additional dependencies required for this change.

    ---------

    Co-authored-by: Eugene Yurtsev <[email removed]>

 libs/core/langchain_core/language_models/llms.py | 10 ++++++++++
 1 file changed, 10 insertions(+)
./community/langchain_community/cache.py:68:from langchain_core.language_models.llms import LLM, aget_prompts, get_prompts
./community/langchain_community/cache.py:1120:        llm_string = get_prompts(
./community/langchain_community/cache.py:1288:        llm_string = get_prompts(
./community/langchain_community/cache.py:1510:        llm_string = get_prompts(
./community/langchain_community/cache.py:1524:            await aget_prompts(
./community/langchain_community/cache.py:1812:        llm_string = get_prompts(
./community/langchain_community/cache.py:1822:            await aget_prompts(
./core/langchain_core/language_models/llms.py:118:def get_prompts(
./core/langchain_core/language_models/llms.py:138:async def aget_prompts(
./core/langchain_core/language_models/llms.py:158:def update_cache(
./core/langchain_core/language_models/llms.py:176:async def aupdate_cache(
./core/langchain_core/language_models/llms.py:720:        ) = get_prompts(params, prompts)
./core/langchain_core/language_models/llms.py:767:            llm_output = update_cache(
./core/langchain_core/language_models/llms.py:933:        ) = await aget_prompts(params, prompts)
./core/langchain_core/language_models/llms.py:995:            llm_output = await aupdate_cache(
./core/langchain_core/runnables/base.py:401:    def get_prompts(

~~~

#### 8. bash

~~~
cd /testbed/libs/core; for p in /usr/bin/python3 /root/.local/share/pypoetry/venv/bin/python; do $p -c 'import sys,langchain_core; print(sys.executable, langchain_core.__file__)'; $p -m pytest --version; done; (cd ../langchain && python3 -c 'import langchain,langchain_community;print(langchain.__file__)'); python3 -m ruff --version; python3 -m mypy --version; sed -n '/cache/p' /testbed/docs/docs/modules/model_io/llms/llm_caching.ipynb | head -30; grep -rn "chat models\|cache=" /testbed/docs/docs/modules/model_io/*/*caching.ipynb | head
~~~

**Result 8**

~~~
exit code 0, 1.3s
/usr/bin/python3 /testbed/libs/core/langchain_core/__init__.py
ERROR: usage: __main__.py [options] [file_or_dir] [file_or_dir] [...]
__main__.py: error: unrecognized arguments: --snapshot-warn-unused
  inifile: /testbed/libs/core/pyproject.toml
  rootdir: /testbed/libs/core

pytest 8.4.1
/root/.local/share/pypoetry/venv/bin/python /testbed/libs/core/langchain_core/__init__.py
/root/.local/share/pypoetry/venv/bin/python: No module named pytest
/testbed/libs/langchain/langchain/__init__.py
ruff 0.1.15
/usr/bin/python3: No module named mypy
    "from langchain.globals import set_llm_cache\n",
    "from langchain.cache import InMemoryCache\n",
    "set_llm_cache(InMemoryCache())\n",
    "# The first time, it is not yet in cache, so it should take longer\n",
    "# We can do the same thing with a SQLite cache\n",
    "from langchain.cache import SQLiteCache\n",
    "set_llm_cache(SQLiteCache(database_path=\".langchain.db\"))"
    "# The first time, it is not yet in cache, so it should take longer\n",
/testbed/docs/docs/modules/model_io/chat/chat_model_caching.ipynb:9:    "LangChain provides an optional caching layer for chat models. This is useful for two reasons:\n",

~~~

#### 9. create

~~~
{
 "path": "/testbed/libs/core/tests/unit_tests/language_models/llms/test_cache.py",
 "content": "\"\"\"Module tests interaction of LLMs with the caching abstraction.\"\"\"\nfrom typing import Any, Dict, Generator, Optional, Tuple\n\nimport pytest\n\nfrom langchain_core.caches import RETURN_VAL_TYPE, BaseCache\nfrom langchain_core.globals import set_llm_cache\nfrom langchain_core.language_models import FakeListLLM\nfrom langchain_core.language_models.llms import (\n    aget_prompts,\n    aupdate_cache,\n    get_prompts,\n    update_cache,\n)\nfrom langchain_core.outputs import Generation, LLMResult\n\n\nclass InMemoryCache(BaseCache):\n    \"\"\"In-memory cache used for testing purposes.\"\"\"\n\n    def __init__(self) -> None:\n        \"\"\"Initialize with empty cache.\"\"\"\n        self._cache: Dict[Tuple[str, str], RETURN_VAL_TYPE] = {}\n\n    def lookup(self, prompt: str, llm_string: str) -> Optional[RETURN_VAL_TYPE]:\n        \"\"\"Look up based on prompt and llm_string.\"\"\"\n        return self._cache.get((prompt, llm_string), None)\n\n    def update(self, prompt: str, llm_string: str, return_val: RETURN_VAL_TYPE) -> None:\n        \"\"\"Update cache based on prompt and llm_string.\"\"\"\n        self._cache[(prompt, llm_string)] = return_val\n\n    def clear(self, **kwargs: Any) -> None:\n        \"\"\"Clear cache.\"\"\"\n        self._cache = {}\n\n\nclass SizedInMemoryCache(InMemoryCache):\n    \"\"\"Cache that is falsy while it is empty.\"\"\"\n\n    def __len__(self) -> int:\n        return len(self._cache)\n\n\nclass InMemoryCacheBad(BaseCache):\n    \"\"\"Cache that must never be used.\"\"\"\n\n    def lookup(self, prompt: str, llm_string: str) -> Optional[RETURN_VAL_TYPE]:\n        raise NotImplementedError(\"This code should not be triggered\")\n\n    def update(self, prompt: str, llm_string: str, return_val: RETURN_VAL_TYPE) -> None:\n        raise NotImplementedError(\"This code should not be triggered\")\n\n    def clear(self, **kwargs: Any) -> None:\n        \"\"\"Clear cache.\"\"\"\n\n\n@pytest.fixture(autouse=True)\ndef reset_global_cache() -> Generator[None, None, None]:\n    set_llm_cache(None)\n    yield\n    set_llm_cache(None)\n\n\n@pytest.mark.parametrize(\"cache_cls\", [InMemoryCache, SizedInMemoryCache])\n@pytest.mark.parametrize(\"global_cache\", [None, InMemoryCacheBad()])\ndef test_local_cache_sync(cache_cls: Any, global_cache: Optional[BaseCache]) -> None:\n    \"\"\"The local cache is used, with or without a global one, which isn't touched.\"\"\"\n    set_llm_cache(global_cache)\n    local_cache = cache_cls()\n    llm = FakeListLLM(cache=local_cache, responses=[\"foo\", \"bar\"])\n    assert llm.invoke(\"foo\") == \"foo\"\n    assert llm.invoke(\"foo\") == \"foo\"\n    assert len(local_cache._cache) == 1\n    assert list(local_cache._cache.values()) == [[Generation(text=\"foo\")]]\n    # Another prompt triggers a call to the model\n    assert llm.invoke(\"other\") == \"bar\"\n    assert len(local_cache._cache) == 2\n\n\n@pytest.mark.parametrize(\"cache_cls\", [InMemoryCache, SizedInMemoryCache])\n@pytest.mark.parametrize(\"global_cache\", [None, InMemoryCacheBad()])\nasync def test_local_cache_async(\n    cache_cls: Any, global_cache: Optional[BaseCache]\n) -> None:\n    \"\"\"The local cache is used, with or without a global one, which isn't touched.\"\"\"\n    set_llm_cache(global_cache)\n    local_cache = cache_cls()\n    llm = FakeListLLM(cache=local_cache, responses=[\"foo\", \"bar\"])\n    assert await llm.ainvoke(\"foo\") == \"foo\"\n    assert await llm.ainvoke(\"foo\") == \"foo\"\n    assert len(local_cache._cache) == 1\n    assert list(local_cache._cache.values()) == [[Generation(text=\"foo\")]]\n    # Another prompt triggers a call to the model\n    assert await llm.ainvoke(\"other\") == \"bar\"\n    assert len(local_cache._cache) == 2\n\n\ndef test_local_cache_generate_partial_hit_sync() -> None:\n    \"\"\"Only the missing prompts are sent to the model, and order is kept.\"\"\"\n    llm = FakeListLLM(cache=InMemoryCache(), responses=[\"a\", \"b\", \"c\"])\n    assert llm.generate([\"1\"]).generations == [[Generation(text=\"a\")]]\n    result = llm.generate([\"2\", \"1\", \"3\"])\n    assert [g[0].text for g in result.generations] == [\"b\", \"a\", \"c\"]\n    assert llm.batch([\"3\", \"2\", \"1\"]) == [\"c\", \"b\", \"a\"]\n\n\nasync def test_local_cache_generate_partial_hit_async() -> None:\n    \"\"\"Only the missing prompts are sent to the model, and order is kept.\"\"\"\n    llm = FakeListLLM(cache=InMemoryCache(), responses=[\"a\", \"b\", \"c\"])\n    assert (await llm.agenerate([\"1\"])).generations == [[Generation(text=\"a\")]]\n    result = await llm.agenerate([\"2\", \"1\", \"3\"])\n    assert [g[0].text for g in result.generations] == [\"b\", \"a\", \"c\"]\n    assert await llm.abatch([\"3\", \"2\", \"1\"]) == [\"c\", \"b\", \"a\"]\n\n\n@pytest.mark.parametrize(\"cache\", [True, None])\ndef test_global_cache_sync(cache: Optional[bool]) -> None:\n    global_cache = InMemoryCache()\n    set_llm_cache(global_cache)\n    llm = FakeListLLM(cache=cache, responses=[\"foo\", \"bar\"])\n    assert llm.invoke(\"foo\") == \"foo\"\n    assert llm.invoke(\"foo\") == \"foo\"\n    assert len(global_cache._cache) == 1\n\n\n@pytest.mark.parametrize(\"cache\", [True, None])\nasync def test_global_cache_async(cache: Optional[bool]) -> None:\n    global_cache = InMemoryCache()\n    set_llm_cache(global_cache)\n    llm = FakeListLLM(cache=cache, responses=[\"foo\", \"bar\"])\n    assert await llm.ainvoke(\"foo\") == \"foo\"\n    assert await llm.ainvoke(\"foo\") == \"foo\"\n    assert len(global_cache._cache) == 1\n\n\ndef test_no_cache_sync() -> None:\n    \"\"\"With cache=False the global cache is neither read nor written.\"\"\"\n    set_llm_cache(InMemoryCacheBad())\n    llm = FakeListLLM(cache=False, responses=[\"foo\", \"bar\"])\n    assert llm.invoke(\"foo\") == \"foo\"\n    assert llm.invoke(\"foo\") == \"bar\"\n\n\nasync def test_no_cache_async() -> None:\n    \"\"\"With cache=False the global cache is neither read nor written.\"\"\"\n    set_llm_cache(InMemoryCacheBad())\n    llm = FakeListLLM(cache=False, responses=[\"foo\", \"bar\"])\n    assert await llm.ainvoke(\"foo\") == \"foo\"\n    assert await llm.ainvoke(\"foo\") == \"bar\"\n\n\nasync def test_no_global_cache_configured() -> None:\n    \"\"\"cache=True needs a global cache, cache=None doesn't.\"\"\"\n    llm = FakeListLLM(cache=True, responses=[\"foo\", \"bar\"])\n    with pytest.raises(ValueError, match=\"Asked to cache\"):\n        llm.invoke(\"foo\")\n    with pytest.raises(ValueError, match=\"Asked to cache\"):\n        await llm.ainvoke(\"foo\")\n\n    llm = FakeListLLM(responses=[\"foo\", \"bar\"])\n    assert llm.invoke(\"foo\") == \"foo\"\n    assert await llm.ainvoke(\"foo\") == \"bar\"\n\n\nasync def test_cache_helpers_default_to_global_cache() -> None:\n    \"\"\"The helpers are used without a cache argument outside of core.\"\"\"\n    params = {\"stop\": None}\n    assert get_prompts(params, []) == ({}, \"[('stop', None)]\", [], [])\n    assert await aget_prompts(params, []) == ({}, \"[('stop', None)]\", [], [])\n\n    global_cache = InMemoryCache()\n    set_llm_cache(global_cache)\n    result = LLMResult(generations=[[Generation(text=\"foo\")]])\n    update_cache({}, \"llm\", [0], result, [\"sync\"])\n    await aupdate_cache({}, \"llm\", [0], result, [\"async\"])\n    assert set(global_cache._cache) == {(\"sync\", \"llm\"), (\"async\", \"llm\")}\n"
}
~~~

**Result 9**

~~~
Created /testbed/libs/core/tests/unit_tests/language_models/llms/test_cache.py. (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. bash

~~~
cd /testbed/libs/core; grep -n "addopts\|asyncio_mode" pyproject.toml; python3 -m pytest -o addopts="" -q tests/unit_tests/language_models 2>&1 | tail -40
~~~

**Result 10**

~~~
exit code 0, 2.1s
100:addopts = "--snapshot-warn-unused --strict-markers --strict-config --durations=5"
108:asyncio_mode = "auto"
    ) = await aget_prompts(params, prompts)
langchain_core/language_models/llms.py:149: in aget_prompts
    cache_val = await llm_cache.alookup(prompt, llm_string)
langchain_core/caches.py:50: in alookup
    return await run_in_executor(None, self.lookup, prompt, llm_string)
langchain_core/runnables/config.py:514: in run_in_executor
    return await asyncio.get_running_loop().run_in_executor(
/usr/lib/python3.10/concurrent/futures/thread.py:58: in run
    result = self.fn(*self.args, **self.kwargs)
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _

self = <tests.unit_tests.language_models.llms.test_cache.InMemoryCacheBad object at 0x7ffffcb8f8e0>
prompt = 'foo'
llm_string = "[('_type', 'fake-list'), ('responses', ['foo', 'bar']), ('stop', None)]"

    def lookup(self, prompt: str, llm_string: str) -> Optional[RETURN_VAL_TYPE]:
>       raise NotImplementedError("This code should not be triggered")
E       NotImplementedError: This code should not be triggered

tests/unit_tests/language_models/llms/test_cache.py:49: NotImplementedError
=============================== warnings summary ===============================
tests/unit_tests/language_models/llms/test_base.py::test_batch_size
  /testbed/libs/core/langchain_core/_api/deprecation.py:117: LangChainDeprecationWarning: The function `predict` was deprecated in LangChain 0.1.7 and will be removed in 0.2.0. Use invoke instead.
    warn_deprecated(

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/unit_tests/language_models/llms/test_cache.py::test_local_cache_sync[None-InMemoryCache]
FAILED tests/unit_tests/language_models/llms/test_cache.py::test_local_cache_sync[None-SizedInMemoryCache]
FAILED tests/unit_tests/language_models/llms/test_cache.py::test_local_cache_sync[global_cache1-InMemoryCache]
FAILED tests/unit_tests/language_models/llms/test_cache.py::test_local_cache_sync[global_cache1-SizedInMemoryCache]
FAILED tests/unit_tests/language_models/llms/test_cache.py::test_local_cache_async[None-InMemoryCache]
FAILED tests/unit_tests/language_models/llms/test_cache.py::test_local_cache_async[None-SizedInMemoryCache]
FAILED tests/unit_tests/language_models/llms/test_cache.py::test_local_cache_async[global_cache1-InMemoryCache]
FAILED tests/unit_tests/language_models/llms/test_cache.py::test_local_cache_async[global_cache1-SizedInMemoryCache]
FAILED tests/unit_tests/language_models/llms/test_cache.py::test_local_cache_generate_partial_hit_sync
FAILED tests/unit_tests/language_models/llms/test_cache.py::test_local_cache_generate_partial_hit_async
FAILED tests/unit_tests/language_models/llms/test_cache.py::test_no_cache_sync
FAILED tests/unit_tests/language_models/llms/test_cache.py::test_no_cache_async
12 failed, 29 passed, 1 xfailed, 1 warning in 1.59s

~~~

#### 11. bash

~~~
cd /testbed/libs/core; sed -n 110,120p langchain_core/language_models/llms.py; grep -n "disregard_cache" -B12 -A8 langchain_core/language_models/llms.py | sed -n 1,5p; awk 'length>88' langchain_core/language_models/llms.py
~~~

**Result 11**

~~~
exit code 0, 0.2s
        reraise=True,
        stop=stop_after_attempt(max_retries),
        wait=wait_exponential(multiplier=1, min=min_seconds, max=max_seconds),
        retry=retry_instance,
        before_sleep=_before_sleep,
    )


def get_prompts(
    params: Dict[str, Any], prompts: List[str]
) -> Tuple[Dict[int, List], str, List[int], List[str]]:
713-        params["stop"] = stop
714-        options = {"stop": stop}
715-        (
716-            existing_prompts,
717-            llm_string,
            config = [{**c, "max_concurrency": None} for c in config]  # type: ignore[misc]
            config = [{**c, "max_concurrency": None} for c in config]  # type: ignore[misc]
                [RunInfo(run_id=run_manager.run_id) for run_manager in run_managers]  # type: ignore[attr-defined]

~~~

#### 12. edit

~~~
{
 "path": "/testbed/libs/core/langchain_core/language_models/llms.py",
 "old": "def get_prompts(\n    params: Dict[str, Any], prompts: List[str]\n) -> Tuple[Dict[int, List], str, List[int], List[str]]:\n    \"\"\"Get prompts that are already cached.\"\"\"\n    llm_string = str(sorted([(k, v) for k, v in params.items()]))\n    missing_prompts = []\n    missing_prompt_idxs = []\n    existing_prompts = {}\n    llm_cache = get_llm_cache()\n",
 "new": "def _resolve_cache(cache: Union[BaseCache, bool, None]) -> Optional[BaseCache]:\n    \"\"\"Resolve the value of a `cache` parameter to the cache to use, if any.\n\n    Args:\n        cache: A cache instance to use that cache, True to use the global cache, None\n            to use the global cache if it's set, or False to not use a cache.\n\n    Returns:\n        The cache to use, or None if caching is disabled.\n\n    Raises:\n        ValueError: If cache is True and no global cache is set.\n    \"\"\"\n    if isinstance(cache, BaseCache):\n        return cache\n    if cache is not None and not cache:\n        return None\n    llm_cache = get_llm_cache()\n    if llm_cache is None and cache:\n        raise ValueError(\"Asked to cache, but no cache found at `langchain.cache`.\")\n    return llm_cache\n\n\ndef get_prompts(\n    params: Dict[str, Any],\n    prompts: List[str],\n    cache: Union[BaseCache, bool, None] = None,\n) -> Tuple[Dict[int, List], str, List[int], List[str]]:\n    \"\"\"Get prompts that are already cached.\"\"\"\n    llm_string = str(sorted([(k, v) for k, v in params.items()]))\n    missing_prompts = []\n    missing_prompt_idxs = []\n    existing_prompts = {}\n    llm_cache = _resolve_cache(cache)\n"
}
~~~

**Result 12**

~~~
Edited /testbed/libs/core/langchain_core/language_models/llms.py (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "/testbed/libs/core/langchain_core/language_models/llms.py",
 "old": "async def aget_prompts(\n    params: Dict[str, Any], prompts: List[str]\n) -> Tuple[Dict[int, List], str, List[int], List[str]]:\n    \"\"\"Get prompts that are already cached. Async version.\"\"\"\n    llm_string = str(sorted([(k, v) for k, v in params.items()]))\n    missing_prompts = []\n    missing_prompt_idxs = []\n    existing_prompts = {}\n    llm_cache = get_llm_cache()\n    for i, prompt in enumerate(prompts):\n        if llm_cache:\n",
 "new": "async def aget_prompts(\n    params: Dict[str, Any],\n    prompts: List[str],\n    cache: Union[BaseCache, bool, None] = None,\n) -> Tuple[Dict[int, List], str, List[int], List[str]]:\n    \"\"\"Get prompts that are already cached. Async version.\"\"\"\n    llm_string = str(sorted([(k, v) for k, v in params.items()]))\n    missing_prompts = []\n    missing_prompt_idxs = []\n    existing_prompts = {}\n    llm_cache = _resolve_cache(cache)\n    for i, prompt in enumerate(prompts):\n        if llm_cache is not None:\n"
}
~~~

**Result 13**

~~~
Edited /testbed/libs/core/langchain_core/language_models/llms.py (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "/testbed/libs/core/langchain_core/language_models/llms.py",
 "old": "    prompts: List[str],\n) -> Optional[dict]:\n    \"\"\"Update the cache and get the LLM output.\"\"\"\n    llm_cache = get_llm_cache()\n",
 "new": "    prompts: List[str],\n    cache: Union[BaseCache, bool, None] = None,\n) -> Optional[dict]:\n    \"\"\"Update the cache and get the LLM output.\"\"\"\n    llm_cache = _resolve_cache(cache)\n"
}
~~~

**Result 14**

~~~
Edited /testbed/libs/core/langchain_core/language_models/llms.py (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "/testbed/libs/core/langchain_core/language_models/llms.py",
 "old": "    prompts: List[str],\n) -> Optional[dict]:\n    \"\"\"Update the cache and get the LLM output. Async version\"\"\"\n    llm_cache = get_llm_cache()\n    for i, result in enumerate(new_results.generations):\n        existing_prompts[missing_prompt_idxs[i]] = result\n        prompt = prompts[missing_prompt_idxs[i]]\n        if llm_cache:\n",
 "new": "    prompts: List[str],\n    cache: Union[BaseCache, bool, None] = None,\n) -> Optional[dict]:\n    \"\"\"Update the cache and get the LLM output. Async version\"\"\"\n    llm_cache = _resolve_cache(cache)\n    for i, result in enumerate(new_results.generations):\n        existing_prompts[missing_prompt_idxs[i]] = result\n        prompt = prompts[missing_prompt_idxs[i]]\n        if llm_cache is not None:\n"
}
~~~

**Result 15**

~~~
Edited /testbed/libs/core/langchain_core/language_models/llms.py (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "/testbed/libs/core/langchain_core/language_models/llms.py",
 "old": "        (\n            existing_prompts,\n            llm_string,\n            missing_prompt_idxs,\n            missing_prompts,\n        ) = get_prompts(params, prompts)\n        if isinstance(self.cache, BaseCache):\n            raise NotImplementedError(\n                \"Local cache is not yet supported for \" \"LLMs (only chat models)\"\n            )\n        disregard_cache = self.cache is not None and not self.cache\n        new_arg_supported = inspect.signature(self._generate).parameters.get(\n            \"run_manager\"\n        )\n        if get_llm_cache() is None or disregard_cache:\n            if self.cache is not None and self.cache:\n                raise ValueError(\n                    \"Asked to cache, but no cache found at `langchain.cache`.\"\n                )\n            run_managers = [",
 "new": "        llm_cache = _resolve_cache(self.cache)\n        new_arg_supported = inspect.signature(self._generate).parameters.get(\n            \"run_manager\"\n        )\n        if llm_cache is None:\n            run_managers = ["
}
~~~

**Result 16**

~~~
Edited /testbed/libs/core/langchain_core/language_models/llms.py (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "/testbed/libs/core/langchain_core/language_models/llms.py",
 "old": "            return output\n        if len(missing_prompts) > 0:\n            run_managers = [",
 "new": "            return output\n        (\n            existing_prompts,\n            llm_string,\n            missing_prompt_idxs,\n            missing_prompts,\n        ) = get_prompts(params, prompts, llm_cache)\n        if len(missing_prompts) > 0:\n            run_managers = ["
}
~~~

**Result 17**

~~~
Edited /testbed/libs/core/langchain_core/language_models/llms.py (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "/testbed/libs/core/langchain_core/language_models/llms.py",
 "old": "            llm_output = update_cache(\n                existing_prompts, llm_string, missing_prompt_idxs, new_results, prompts\n            )",
 "new": "            llm_output = update_cache(\n                existing_prompts,\n                llm_string,\n                missing_prompt_idxs,\n                new_results,\n                prompts,\n                llm_cache,\n            )"
}
~~~

**Result 18**

~~~
Edited /testbed/libs/core/langchain_core/language_models/llms.py (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "/testbed/libs/core/langchain_core/language_models/llms.py",
 "old": "        (\n            existing_prompts,\n            llm_string,\n            missing_prompt_idxs,\n            missing_prompts,\n        ) = await aget_prompts(params, prompts)\n        if isinstance(self.cache, BaseCache):\n            raise NotImplementedError(\n                \"Local cache is not yet supported for \" \"LLMs (only chat models)\"\n            )\n\n        disregard_cache = self.cache is not None and not self.cache\n        new_arg_supported = inspect.signature(self._agenerate).parameters.get(\n            \"run_manager\"\n        )\n        if get_llm_cache() is None or disregard_cache:\n            if self.cache is not None and self.cache:\n                raise ValueError(\n                    \"Asked to cache, but no cache found at `langchain.cache`.\"\n                )\n",
 "new": "        llm_cache = _resolve_cache(self.cache)\n        new_arg_supported = inspect.signature(self._agenerate).parameters.get(\n            \"run_manager\"\n        )\n        if llm_cache is None:\n"
}
~~~

**Result 19**

~~~
Edited /testbed/libs/core/langchain_core/language_models/llms.py (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "/testbed/libs/core/langchain_core/language_models/llms.py",
 "old": "            return output\n        if len(missing_prompts) > 0:\n            run_managers = await",
 "new": "            return output\n        (\n            existing_prompts,\n            llm_string,\n            missing_prompt_idxs,\n            missing_prompts,\n        ) = await aget_prompts(params, prompts, llm_cache)\n        if len(missing_prompts) > 0:\n            run_managers = await"
}
~~~

**Result 20**

~~~
Edited /testbed/libs/core/langchain_core/language_models/llms.py (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "/testbed/libs/core/langchain_core/language_models/llms.py",
 "old": "            llm_output = await aupdate_cache(\n                existing_prompts, llm_string, missing_prompt_idxs, new_results, prompts\n            )",
 "new": "            llm_output = await aupdate_cache(\n                existing_prompts,\n                llm_string,\n                missing_prompt_idxs,\n                new_results,\n                prompts,\n                llm_cache,\n            )"
}
~~~

**Result 21**

~~~
Edited /testbed/libs/core/langchain_core/language_models/llms.py (1 replacement(s)).
~~~

#### 22. bash

~~~
{
 "command": "cd /testbed/libs/core; python3 -m pytest -o addopts=\"\" -q tests/unit_tests 2>&1 | tail -15; git stash list; python3 -m ruff check langchain_core tests/unit_tests/language_models; python3 -m ruff format --check langchain_core/language_models tests/unit_tests/language_models; cd ../langchain; python3 -m pytest -o addopts=\"\" -o asyncio_mode=auto -q tests/unit_tests/test_cache.py tests/unit_tests/llms 2>&1 | tail -8; cd /testbed; git status --short; git diff",
 "timeout_s": 900
}
~~~

**Result 22**

~~~
exit code 0, 4.7s
E   ModuleNotFoundError: No module named 'freezegun'
=============================== warnings summary ===============================
tests/unit_tests/prompts/test_few_shot.py:27
  /testbed/libs/core/tests/unit_tests/prompts/test_few_shot.py:27: PytestRemovedIn9Warning: Marks applied to fixtures have no effect
  See docs: https://docs.pytest.org/en/stable/deprecations.html#applying-a-mark-to-a-fixture-function
    def example_jinja2_prompt() -> Tuple[PromptTemplate, List[Dict[str, str]]]:

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
ERROR tests/unit_tests/runnables/test_fallbacks.py
ERROR tests/unit_tests/runnables/test_graph.py
ERROR tests/unit_tests/runnables/test_runnable.py
ERROR tests/unit_tests/tracers/test_base_tracer.py
!!!!!!!!!!!!!!!!!!! Interrupted: 4 errors during collection !!!!!!!!!!!!!!!!!!!!
1 warning, 4 errors in 1.43s
14 files already formatted

  `from langchain_community.llms import VolcEngineMaasLLM`.

  To install langchain-community run `pip install -U langchain-community`.
    warnings.warn(

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
19 passed, 85 warnings in 1.55s
 M libs/core/langchain_core/language_models/llms.py
?? libs/core/tests/unit_tests/language_models/llms/test_cache.py
diff --git a/libs/core/langchain_core/language_models/llms.py b/libs/core/langchain_core/language_models/llms.py
index 7fe90a0ff..ccc1b336f 100644
--- a/libs/core/langchain_core/language_models/llms.py
+++ b/libs/core/langchain_core/language_models/llms.py
@@ -115,15 +115,40 @@ def create_base_retry_decorator(
     )


+def _resolve_cache(cache: Union[BaseCache, bool, None]) -> Optional[BaseCache]:
+    """Resolve the value of a `cache` parameter to the cache to use, if any.
+
+    Args:
+        cache: A cache instance to use that cache, True to use the global cache, None
+            to use the global cache if it's set, or False to not use a cache.
+
+    Returns:
+        The cache to use, or None if caching is disabled.
+
+    Raises:
+        ValueError: If cache is True and no global cache is set.
+    """
+    if isinstance(cache, BaseCache):
+        return cache
+    if cache is not None and not cache:
+        return None
+    llm_cache = get_llm_cache()
+    if llm_cache is None and cache:
+        raise ValueError("Asked to cache, but no cache found at `langchain.cache`.")
+    return llm_cache
+
+
 def get_prompts(
-    params: Dict[str, Any], prompts: List[str]
+    params: Dict[str, Any],
+    prompts: List[str],
+    cache: Union[BaseCache, bool, None] = None,
 ) -> Tuple[Dict[int, List], str, List[int], List[str]]:
     """Get prompts that are already cached."""
     llm_string = str(sorted([(k, v) for k, v in params.items()]))
     missing_prompts = []
     missing_prompt_idxs = []
     existing_prompts = {}
-    llm_cache = get_llm_cache()
+    llm_cache = _resolve_cache(cache)
     for i, prompt in enumerate(prompts):
         if llm_cache is not None:
             cache_val = llm_cache.lookup(prompt, llm_string)
@@ -136,16 +161,18 @@ def get_prompts(


 async def aget_prompts(
-    params: Dict[str, Any], prompts: List[str]
+    params: Dict[str, Any],
+    prompts: List[str],
+    cache: Union[BaseCache, bool, None] = None,
 ) -> Tuple[Dict[int, List], str, List[int], List[str]]:
     """Get prompts that are already cached. Async version."""
     llm_string = str(sorted([(k, v) for k, v in params.items()]))
     missing_prompts = []
     missing_prompt_idxs = []
     existing_prompts = {}
-    llm_cache = get_llm_cache()
+    llm_cache = _resolve_cache(cache)
     for i, prompt in enumerate(prompts):
-        if llm_cache:
+        if llm_cache is not None:
             cache_val = await llm_cache.alookup(prompt, llm_string)
             if isinstance(cache_val, list):
                 existing_prompts[i] = cache_val
@@ -161,9 +188,10 @@ def update_cache(
     missing_prompt_idxs: List[int],
     new_results: LLMResult,
     prompts: List[str],
+    cache: Union[BaseCache, bool, None] = None,
 ) -> Optional[dict]:
     """Update the cache and get the LLM output."""
-    llm_cache = get_llm_cache()
+    llm_cache = _resolve_cache(cache)
     for i, result in enumerate(new_results.generations):
         existing_prompts[missing_prompt_idxs[i]] = result
         prompt = prompts[missing_prompt_idxs[i]]
@@ -179,13 +207,14 @@ async def aupdate_cache(
     missing_prompt_idxs: List[int],
     new_results: LLMResult,
     prompts: List[str],
+    cache: Union[BaseCache, bool, None] = None,
 ) -> Optional[dict]:
     """Update the cache and get the LLM output. Async version"""
-    llm_cache = get_llm_cache()
+    llm_cache = _resolve_cache(cache)
     for i, result in enumerate(new_results.generations):
         existing_prompts[missing_prompt_idxs[i]] = result
         prompt = prompts[missing_prompt_idxs[i]]
-        if llm_cache:
+        if llm_cache is not None:
             await llm_cache.aupdate(prompt, llm_string, result)
     llm_output = new_results.llm_output
     return llm_output
@@ -712,25 +741,11 @@ class BaseLLM(BaseLanguageModel[str], ABC):
         params = self.dict()
         params["stop"] = stop
         options = {"stop": stop}
-        (
-            existing_prompts,
-            llm_string,
-            missing_prompt_idxs,
-            missing_prompts,
-        ) = get_prompts(params, prompts)
-        if isinstance(self.cache, BaseCache):
-            raise NotImplementedError(
-                "Local cache is not yet supported for " "LLMs (only chat models)"
-            )
-        disregard_cache = self.cache is not None and not self.cache
+        llm_cache = _resolve_cache(self.cache)
         new_arg_supported = inspect.signature(self._generate).parameters.get(
             "run_manager"
         )
-        if get_llm_cache() is None or disregard_cache:
-            if self.cache is not None and self.cache:
-                raise ValueError(
-                    "Asked to cache, but no cache found at `langchain.cache`."
-                )
+        if llm_cache is None:
             run_managers = [
                 callback_manager.on_llm_start(
                     dumpd(self),
@@ -749,6 +764,12 @@ class BaseLLM(BaseLanguageModel[str], ABC):
                 prompts, stop, run_managers, bool(new_arg_supported), **kwargs
             )
             return output
+        (
+            existing_prompts,
+            llm_string,
+            missing_prompt_idxs,
+            missing_prompts,
+        ) = get_prompts(params, prompts, llm_cache)
         if len(missing_prompts) > 0:
             run_managers = [
                 callback_managers[idx].on_llm_start(
@@ -765,7 +786,12 @@ class BaseLLM(BaseLanguageModel[str], ABC):
                 missing_prompts, stop, run_managers, bool(new_arg_supported), **kwargs
             )
             llm_output = update_cache(
-                existing_prompts, llm_string, missing_prompt_idxs, new_results, prompts
+                existing_prompts,
+                llm_string,
+                missing_prompt_idxs,
+                new_results,
+                prompts,
+                llm_cache,
             )
             run_info = (
                 [RunInfo(run_id=run_manager.run_id) for run_manager in run_managers]
@@ -925,26 +951,11 @@ class BaseLLM(BaseLanguageModel[str], ABC):
         params = self.dict()
         params["stop"] = stop
         options = {"stop": stop}
-        (
-            existing_prompts,
-            llm_string,
-            missing_prompt_idxs,
-            missing_prompts,
-        ) = await aget_prompts(params, prompts)
-        if isinstance(self.cache, BaseCache):
-            raise NotImplementedError(
-                "Local cache is not yet supported for " "LLMs (only chat models)"
-            )
-
-        disregard_cache = self.cache is not None and not self.cache
+        llm_cache = _resolve_cache(self.cache)
         new_arg_supported = inspect.signature(self._agenerate).parameters.get(
             "run_manager"
         )
-        if get_llm_cache() is None or disregard_cache:
-            if self.cache is not None and self.cache:
-                raise ValueError(
-                    "Asked to cache, but no cache found at `langchain.cache`."
-                )
+        if llm_cache is None:
             run_managers = await asyncio.gather(
                 *[
                     callback_manager.on_llm_start(
@@ -970,6 +981,12 @@ class BaseLLM(BaseLanguageModel[str], ABC):
                 **kwargs,  # type: ignore[arg-type]
             )
             return output
+        (
+            existing_prompts,
+            llm_string,
+            missing_prompt_idxs,
+            missing_prompts,
+        ) = await aget_prompts(params, prompts, llm_cache)
         if len(missing_prompts) > 0:
             run_managers = await asyncio.gather(
                 *[
@@ -993,7 +1010,12 @@ class BaseLLM(BaseLanguageModel[str], ABC):
                 **kwargs,  # type: ignore[arg-type]
             )
             llm_output = await aupdate_cache(
-                existing_prompts, llm_string, missing_prompt_idxs, new_results, prompts
+                existing_prompts,
+                llm_string,
+                missing_prompt_idxs,
+                new_results,
+                prompts,
+                llm_cache,
             )
             run_info = (
                 [RunInfo(run_id=run_manager.run_id) for run_manager in run_managers]  # type: ignore[attr-defined]

~~~

#### 23. bash

~~~
{
 "command": "cd /testbed/libs/core; python3 -m pytest -o addopts=\"\" -q tests/unit_tests --continue-on-collection-errors 2>&1 | grep -E \"^(FAILED|ERROR)|passed|No module\" ; python3 -m pytest -o addopts=\"\" -q tests/unit_tests/language_models 2>&1 | tail -2",
 "timeout_s": 900
}
~~~

**Result 23**

~~~
exit code 0, 4.5s
E   ModuleNotFoundError: No module named 'syrupy'
E   ModuleNotFoundError: No module named 'syrupy'
E   ModuleNotFoundError: No module named 'freezegun'
E   ModuleNotFoundError: No module named 'freezegun'
ERROR tests/unit_tests/runnables/test_fallbacks.py
ERROR tests/unit_tests/runnables/test_graph.py
ERROR tests/unit_tests/runnables/test_runnable.py
ERROR tests/unit_tests/tracers/test_base_tracer.py
477 passed, 2 xfailed, 6 warnings, 4 errors in 3.04s
-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
41 passed, 1 xfailed, 1 warning in 0.68s

~~~

**Assistant**

~~~
LLMs now accept a cache instance through the `cache` init parameter, in both sync and async calls, the same way chat models do. Before this, passing one raised `NotImplementedError`.

All the LLM and chat model tests in core pass, including the new ones. So do the cache and LLM tests in `libs/langchain`. In the wider core run 477 tests passed, but four test files couldn't be loaded because `syrupy` and `freezegun` aren't installed here: `test_fallbacks.py`, `test_graph.py`, `test_runnable.py` and `test_base_tracer.py`. I also couldn't type-check the change, since `mypy` isn't installed.

**How `cache` behaves now** (all in `libs/core/langchain_core/language_models/llms.py`):

| `cache` value | Behaviour |
|---|---|
| a cache instance | uses that cache and never touches the global one |
| `None` | uses the global cache if one is set |
| `True` | uses the global cache, and raises the same `ValueError` as before if none is set |
| `False` | no caching |

- **`cache=False` fix:** the global cache was still being looked up even when caching was turned off. It is now skipped entirely.
- **Helper functions:** `get_prompts`, `update_cache` and their async versions take an optional `cache` argument. It defaults to the global cache, so existing callers such as `langchain_community` don't need changes.
- **Empty caches:** a local cache that counts as false while empty (for example, one that defines `__len__`) works for LLMs. From reading the code, chat models still use a plain truth check, so they would likely reject such a cache; I left that alone as outside this issue.

I added `tests/unit_tests/language_models/llms/test_cache.py`, which covers each of these settings in sync and async, plus batches where only some prompts are cached. Test files are left out of the patch, so it needs adding separately to meet the issue's unit test requirement.
~~~

Session completed.
