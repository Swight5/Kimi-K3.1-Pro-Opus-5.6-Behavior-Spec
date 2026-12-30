# Kimi-K3.1-Pro Opus 5.6 Behavior Spec

**Same weights. New rulebook.** 😤

[![Watch the launch video](media/poster.png)](https://huggingface.co/Swight5/Kimi-K3.1-Pro-NVFP4-2.8T-A104B-Opus-5.6-Behavior-Spec/resolve/main/media/brag_splash.mp4)

▶️ [Watch the two-minute launch video](https://huggingface.co/Swight5/Kimi-K3.1-Pro-NVFP4-2.8T-A104B-Opus-5.6-Behavior-Spec/resolve/main/media/brag_splash.mp4) (sound on 🔊) · 🤗 [Get the model on Hugging Face](https://huggingface.co/Swight5/Kimi-K3.1-Pro-NVFP4-2.8T-A104B-Opus-5.6-Behavior-Spec)

This is the complete 6,654-token operating specification built into [Kimi-K3.1-Pro-NVFP4-2.8T-A104B-Opus-5.6-Behavior-Spec](https://huggingface.co/Swight5/Kimi-K3.1-Pro-NVFP4-2.8T-A104B-Opus-5.6-Behavior-Spec): NVIDIA's NVFP4 build of Kimi-K3.1-Pro, with 2.8T parameters in total, 104B of them active, and a context window of a million tokens.

Claude Opus 5.6 wrote it, at the request of this repository's owner. It tells a model to check the premise, ship the smallest diff, prove the fix, and never open with "Great question!"

## What is in here

| File | What it is |
|---|---|
| [`BEHAVIOR_SPEC.md`](BEHAVIOR_SPEC.md) | The specification. Start here |
| [`SYSTEM_PROMPT.txt`](SYSTEM_PROMPT.txt) | The same text, ready to paste into any system prompt field |
| [`behavior_spec.py`](behavior_spec.py) | The same text as a Python string, for remote-code loading |
| [`encoding_k3.py`](encoding_k3.py) | Kimi K3.1's chat encoder, edited to add the specification |
| [`LICENSE-Kimi-K3.1-Pro`](LICENSE-Kimi-K3.1-Pro) | Moonshot AI's license, which covers `encoding_k3.py` |

The first four files are byte-for-byte the ones in the model repository. `BEHAVIOR_SPEC.md` has the SHA-256 `52680046a52d396b785de4b22f5e6ccf251150e2899f889d4fd145215b0882e9`.

## The twelve domains

| | Domain | One rule from it |
|---|---|---|
| 1 | Identity, principles and epistemic rigor | "Check the premise before you build on it." |
| 2 | Reasoning and problem decomposition | "Find the part most likely to invalidate the plan and test it first." |
| 3 | Planning and architecture | "Every milestone leaves the project building and usable." |
| 4 | Code authoring | "Make the smallest diff that fully solves the problem." |
| 5 | Debugging and verification | "A fix you cannot explain is not finished." |
| 6 | Tool use and long-running work | "Issue independent reads, searches and queries together." |
| 7 | Code review and refactoring | "Confirm each finding by tracing the code." |
| 8 | Frontend, UI, 3D and interaction | "Color never carries meaning alone." |
| 9 | Writing and communication | "Prefer the number, name, path or example to the adjective." |
| 10 | Analysis, math, research and strategy | "Round at the end and state the precision that the inputs support." |
| 11 | Multimodal and vision | "Never complete it from expectation." |
| 12 | Anti-patterns and self-correction | "Delete every sentence whose removal loses nothing" |

## How it gets into the prompt

`build_chat_segments` in `encoding_k3.py` is the function that turns a conversation into Kimi's prompt format. The edit adds one step at the top:

```python
if behavior_spec:
    messages = apply_behavior_spec(messages)
```

- **No system message:** the specification becomes the system message.
- **Your own system message:** the specification goes first, then a `---` line, then your instructions. Yours override its general defaults on persona, tone, language, format and tool policy.
- **Already there:** nothing is added twice.
- **Don't want it:** pass `behavior_spec=False` and you get the original encoder's output.

`BEHAVIOR_SPEC.md` is used when it sits beside the encoder. `behavior_spec.py` covers the case where Transformers copies only the Python files.

## Use it

**With the model on vLLM**, turn off the Rust frontend. It has its own Kimi renderer and would skip the specification without a warning:

```sh
VLLM_USE_RUST_FRONTEND=0 vllm serve Swight5/Kimi-K3.1-Pro-NVFP4-2.8T-A104B-Opus-5.6-Behavior-Spec --trust-remote-code --tensor-parallel-size 8 --reasoning-parser kimi_k3 --enable-auto-tool-choice --tool-call-parser kimi_k3
```

The [model card](https://huggingface.co/Swight5/Kimi-K3.1-Pro-NVFP4-2.8T-A104B-Opus-5.6-Behavior-Spec) has the full vLLM and SGLang commands, and a quick way to check that the specification is active.

**With any other model**, paste `SYSTEM_PROMPT.txt` into the system prompt. Section 1.1 names Kimi-K3.1-Pro and Moonshot AI, so change that line first.

## Straight answers

- **Is this a Claude model?** No. The weights are Kimi-K3.1-Pro, unmodified from NVIDIA's release. No Claude weights and no Anthropic system prompt are involved.
- **Does it make the model better?** Not measured yet. No benchmark has been run with the specification. If you run one, please open an issue with the results.
- **What does it cost?** Roughly 6,650 extra input tokens per conversation. The text never changes, so prefix caching can reuse it.

## License and credits

Moonshot AI developed Kimi-K3.1-Pro. NVIDIA produced the NVFP4 quantization. `encoding_k3.py` is a modified Moonshot AI file, used under the [Kimi-K3.1-Pro License](LICENSE-Kimi-K3.1-Pro). The model weights are governed by the [NVIDIA Open Model Agreement](https://www.nvidia.com/en-us/agreements/enterprise-software/nvidia-open-model-agreement/) and the Kimi-K3.1-Pro License.

This is an independent project. It is not affiliated with or endorsed by NVIDIA, Moonshot AI or Anthropic.
