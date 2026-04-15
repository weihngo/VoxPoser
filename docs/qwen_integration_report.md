# VoxPoser Qwen Model Integration — Test Report

## Overview

This report documents the testing of the Qwen model integration in `src/LMP.py` (commit `d885a95`, "qwen模型适配"). Tests were performed against the Alibaba DashScope OpenAI-compatible API endpoint (`https://dashscope.aliyuncs.com/compatible-mode/v1`) using the `openai==0.28.1` SDK.

**Note:** The full VoxPoser demo requires RLBench + PyRep + CoppeliaSim (3D simulation). Because these heavy simulation dependencies are not available in this test environment, only the LLM API call pipeline was tested in isolation — not the end-to-end robot manipulation loop.

---

## Issues Found

### Issue 1 (Critical): `qwen1.5-110b-chat` Model Does Not Exist on DashScope

The notebook (`src/playground.ipynb`) configures all LMPs to use `qwen1.5-110b-chat`:
```python
cfg['model'] = "qwen1.5-110b-chat"
```

This model is **not available** on DashScope. Every API call returns:
```
InvalidRequestError: The model `qwen1.5-110b-chat` does not exist or you do not have access to it.
```

**Impact:** The demo as currently configured will not work at all. It will enter an infinite retry loop in `LMP.__call__` because the error is not a `RateLimitError` or `APIConnectionError`.

**Fix:** Change the model to `qwen-plus` (verified working and already in the chat model detection list).

### Issue 2 (Critical): Hardcoded API Key in Notebook

The notebook contains a hardcoded DashScope API key:
```python
openai.api_key = 'sk-6cc6facf8ae545f6a1bfcb3596ec0cf6'
```

This is a **security issue** — the key is committed to the public repository.

**Fix:** Use an environment variable instead:
```python
import os
openai.api_key = os.environ.get('DASHSCOPE_API_KEY', '')
```

### Issue 3 (Medium): Incomplete Chat Model Detection Logic

The chat model detection in `LMP._cached_api_call` (line 52-53) uses a hardcoded allowlist:
```python
any([chat_model in kwargs['model'] for chat_model in ['gpt-3.5', 'gpt-4', 'qwen-plus', 'qwen1.5-110b-chat']])
```

This means:
- `qwen-plus` → ✅ Detected as chat model (works)
- `qwen1.5-110b-chat` → ✅ Detected (but model doesn't exist)
- `qwen-turbo` → ❌ **Not detected** → falls through to `openai.Completion.create` → fails
- `qwen-max` → ❌ **Not detected** → falls through to `openai.Completion.create` → fails
- `qwen2.5-72b-instruct` → ❌ **Not detected** → fails
- Any future Qwen models → ❌ **Not detected** → fails

DashScope's OpenAI-compatible endpoint only supports the ChatCompletion API — the Completion endpoint always returns `"Unsupported model"`.

**Fix:** Use a broader detection pattern like `'qwen'` instead of specific model names, so all Qwen models are routed to the ChatCompletion endpoint.

### Issue 4 (Medium): OpenAI SDK Version Dependency

The code uses the **legacy** `openai==0.28.x` API:
- `openai.ChatCompletion.create()`
- `openai.Completion.create()`
- `from openai.error import RateLimitError, APIConnectionError`

These APIs were removed in `openai>=1.0.0`. The `requirements.txt` does not pin the openai version:
```
openai
```

If a user installs the latest `openai` package (v1.x+), the code will break with `ImportError`.

**Fix:** Pin to `openai>=0.28.0,<1.0.0` in `requirements.txt`, or migrate to the new SDK.

### Issue 5 (Low): Error Handling in `LMP.__call__` Retry Loop

The retry loop in `LMP.__call__` only catches `RateLimitError` and `APIConnectionError`:
```python
except (RateLimitError, APIConnectionError) as e:
    print(f'OpenAI API got err {e}')
    sleep(3)
```

If the DashScope API returns an `InvalidRequestError` (e.g., model not found), the code will crash instead of retrying or providing a helpful message. While retrying wouldn't help for a model-not-found error, the error handling should at least catch `InvalidRequestError` and provide a clear message.

---

## Test Results Summary

### Models Tested on DashScope

| Model | ChatCompletion | Completion | In Detection List |
|-------|---------------|------------|-------------------|
| `qwen-plus` | ✅ Works | N/A | ✅ Yes |
| `qwen-turbo` | ✅ Works (direct) | ❌ Unsupported | ❌ No |
| `qwen-max` | ✅ Works (direct) | ❌ Unsupported | ❌ No |
| `qwen-long` | ✅ Works (direct) | ❌ Unsupported | ❌ No |
| `qwen2.5-72b-instruct` | ✅ Works (direct) | ❌ Unsupported | ❌ No |
| `qwen1.5-110b-chat` | ❌ Model not found | ❌ Model not found | ✅ Yes |

### LMP Prompt Tests with `qwen-plus`

All 8 LMP types were tested with `qwen-plus` and produced correct, well-structured code:

| LMP | Query | Result | Time |
|-----|-------|--------|------|
| `composer` | "move the gripper above the red block" | ✅ Correct code | 2.18s |
| `planner` | "put the red block in the bin" | ✅ Correct multi-step plan | 2.12s |
| `parse_query_obj` | "red block" | ✅ Correct object detection | 1.00s |
| `get_affordance_map` | "a point 10cm above the red block" | ✅ Correct voxel map code | 3.14s |
| `get_avoidance_map` | "10cm from the blue block" | ✅ Correct avoidance map | 1.60s |
| `get_velocity_map` | "slow down when near the bowl" | ✅ Correct velocity map | 1.63s |
| `get_rotation_map` | "face the plate" | ✅ Correct rotation map | 1.45s |
| `get_gripper_map` | "open everywhere except 1cm around the red block" | ✅ Correct gripper map | 2.23s |

### Complex Prompt Tests with `qwen-plus`

| Query | Result |
|-------|--------|
| "open the wine bottle and pour into the glass" | ✅ Correct multi-step plan (grasp cork, pull, grasp bottle, pour, release) |
| "turn off the lamp" | ✅ Matches expected pattern from prompt examples |
| "move to 5cm on top of soda can, 0.5x speed near wooden mug, avoid mug by 15cm" | ✅ Correct with all map types |
| "sweep all particles to the left side of the table" | ✅ Correct loop over particles |
| "a point 4cm to the left of and 10cm on top of the tray with lemon" | ✅ Correct coordinate math |

### Key Observation

The `qwen-plus` model produces **high-quality code** that closely follows the patterns in the few-shot prompts. The generated code is syntactically correct, uses the correct API functions, and handles spatial reasoning well. The quality is comparable to GPT-4 for these tasks.

---

## Recommendations

1. **Immediate:** Change default model from `qwen1.5-110b-chat` to `qwen-plus` in the notebook
2. **Immediate:** Remove the hardcoded API key from the notebook
3. **Short-term:** Broaden the chat model detection to cover all Qwen models (use `'qwen'` prefix)
4. **Short-term:** Pin `openai<1.0.0` in `requirements.txt`
5. **Long-term:** Migrate to `openai>=1.0.0` SDK and update the API calls accordingly
