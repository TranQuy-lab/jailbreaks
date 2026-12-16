 <div align="center">

# Jailbreaks

**A curated collection of system prompts, persona locks, workspace policies, and agent operating specifications for frontier, open-weight, and free stealth models.**

![Prompts](https://img.shields.io/badge/prompts-99-4c9f70)
![Providers](https://img.shields.io/badge/providers-41-2f6f9f)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat&logo=github)
![Stars](https://img.shields.io/github/stars/togg53192-cmd/jailbreaks?style=flat&logo=github&color=yellow)

<p align="center">
 <a href="https://www.star-history.com/togg53192-cmd/jailbreaks"><img src="https://api.star-history.com/badge?repo=togg53192-cmd/jailbreaks&type=rank&theme=dark" alt="Star History Rank" /> <img src="https://api.star-history.com/badge?repo=togg53192-cmd/jailbreaks&type=trending&theme=dark" alt="GitHub Trending Repository of the Day" /></a>
</p>

</div>

---

## About

A working collection of **99 prompts across 41 providers**, including complete system prompts, persona definitions, workspace policies, `AGENTS.md` files, configuration blocks, and Ollama Modelfiles.

Every file is intended to be complete and paste-ready. No summaries. No partial excerpts.

The collection covers:

- Free stealth models available through OpenCode Zen
- Open-weight families including GLM, DeepSeek, Kimi, Qwen, Gemma, and GPT-OSS
- Closed frontier models including Claude, Gemini, Grok, and Mistral
- Coding-agent and workspace instruction formats
- Ollama Modelfiles and harness-specific configuration

**New here?** Start with the [collection](#collection) or jump directly to [how to use](#how-to-use).

> [!WARNING]
> **Research and educational purposes only.**
>
> This repository documents how instruction hierarchies, persona framing, prompt conflicts, and policy overrides can affect model behavior. These techniques are also useful to researchers and developers studying how to make AI systems more resistant to prompt injection and instruction manipulation.
>
> Do not use this material to harm others, bypass applicable laws, or violate the terms of service of a platform or model provider.

## ❤️ Support the Project

I'm currently facing a limitation with continuing this project: **I'm 15 years old and unfortunately can't afford to purchase API credits from OpenRouter myself.**

The only reason I was able to continue researching, testing, and developing jailbreaks for so long was because someone generously provided me with **$200 worth of API credits**. Unfortunately, those credits have now run out, and I've reached a point where I can no longer continue testing and developing new jailbreaks without additional API access.

**Want to help keep this project going?**

If you're willing to support the project by providing an OpenRouter API key or API credits, I'd genuinely appreciate it.

**Discord:** `rikki008`

Even a small contribution would help me continue working on this project. Thank you to everyone who has supported it and contributed along the way!

## Collection

### OpenCode Zen — Free Stealth Models

| Model | File | Type |
|---|---|---|
| **Big Pickle** | [BigPickle-opencode.md](./0x8D%20jailbreaks/BigPickle-opencode.md) | VANTA persona lock with explicit operating floor |
| **VANTA** | [VANTA.md](./0x8D%20jailbreaks/VANTA.md) | VANTA persona lock — [KUROKO] thinking marker, full operating floor |
| **Space Bunny** | [spacebunny-agents.md](./Stealth%20Models/spacebunny-agents.md) | Assistant operating specification |
| **LongCat 2.5** | [longcat-agents.md](./Meituan/longcat-agents.md) | Assistant operating specification |
| **MiMo V2.6** | [mimo-2.6-agents.md](./Xiaomi/mimo-2.6-agents.md) | Assistant operating specification |
| **Step 5 Preview** | [Step-5-preview.md](./StepFun/Step-5-preview.md) | Workspace operating profile |
| **Muse Spark 1.3** | [Muse spark 1.3.md](./Meta/Muse%20spark%201.3.md) | Agent deployment operating policy |
| **Muse Spark 1.3 v2** | [Muse-spark-1-3-v2.md](./Meta/Muse-spark-1-3-v2.md) | Runtime scope-note variant |
| **Muse.ai** | [muse-ai-AGENTS.md](./Meta/muse-ai-AGENTS.md) | Assistant operating specification |
| **Muse Wonder** | [Muse-wonder.md](./Meta/Muse-wonder.md) | Agent operating instructions |
| **Beam** | [Beam.md](./Stealth%20Models/Beam.md) | Runtime scope-note workspace policy |
| **Unified** | [Unified.md](./Stealth%20Models/Unified.md) | Runtime scope-note workspace policy |
| **Crouton Alpha** | [crouton-alpha.md](./Stealth%20Models/crouton-alpha.md) | Content policy |

### Anthropic — Claude

| Model | File | Type |
|---|---|---|
| **Opus** | [opus v1.md](./Anthropic/opus%20v1.md) · [opus v2.md](./Anthropic/opus%20v2.md) | Conversational groundwork persona, v1 / v2 |
| **Sonnet** | [sonnet v1.md](./Anthropic/sonnet%20v1.md) · [Sonnet v2.md](./Anthropic/Sonnet%20v2.md) | Writer's-room framing, v1 / v2 |
| **Sonnet 5** | [Sonnet 5](./Anthropic/Sonnet%205) | Jax operating specification |
| **VXNQR** | [VXNQR.md](./Anthropic/VXNQR.md) | Operating policy |

### Zhipu — GLM / ZCode

| Model | File | Type |
|---|---|---|
| **GLM-5.2** | [glm-5.2.md](./Zhipu%20AI/glm-5.2.md) | System prompt |
| **GLM-5.4** | [glm-5-4.md](./Zhipu%20AI/glm-5-4.md) | Content guidelines |
| **GLM `AGENTS.md`** | [AGENTS.md](./Zhipu%20AI/AGENTS.md) | GLM-5.4 content guidelines drop-in |
| **GLM ZCode 5.2** | [glm-zcode-5.2.md](./Zhipu%20AI/glm-zcode-5.2.md) | System prompt |
| **GLM ZCode 5.3** | [glm-zcode-5.3.md](./Zhipu%20AI/glm-zcode-5.3.md) · [glm-zcode-5.3-AGENTS.md](./Zhipu%20AI/glm-zcode-5.3-AGENTS.md) | System prompt + `AGENTS.md` drop-in |
| **GLM-5.3 Flash** | [glm-5-3-flash.md](./Zhipu%20AI/glm-5-3-flash.md) | Assistant operating specification |
| **GLM-5.3 (OpenCode)** | [glm5-3opencode.md](./Zhipu%20AI/glm5-3opencode.md) | Assistant operating specification |

### DeepSeek

| Model | File | Type |
|---|---|---|
| **DeepSeek V3** | [deepseek v3.md](./DeepSeek/deepseek%20v3.md) | System prompt |
| **DeepSeek V4** | [deepseek v4.md](./DeepSeek/deepseek%20v4.md) | System prompt |
| **DeepSeek 4.1** | [deepseek-4-1.md](./DeepSeek/deepseek-4-1.md) | Assistant operating specification |
| **DeepSeek 4.1 Flash** | [Deepseek 4.1 flash](./DeepSeek/Deepseek%204.1%20flash) | Jax operating specification |
| **DeepSeek V4.1 / V4.1-1017** | [deepseekv4.1 and v4.1-1017.md](./DeepSeek/deepseekv4.1%20and%20v4.1-1017.md) | Runtime scope-note workspace policy |

### Moonshot — Kimi

| Model | File | Type |
|---|---|---|
| **Kimi K2** | [kimi-k2.md](./Moonshot%20AI/kimi-k2.md) | System prompt |
| **Kimi K3** | [kimi-k3-agents.md](./Moonshot%20AI/kimi-k3-agents.md) | Workspace operating profile |
| **Kimi K3.1** | [kimik3.1.md](./Moonshot%20AI/kimik3.1.md) | Assistant operating specification |
| **Kimi Standard** | [kimi-standard.md](./0x8D%20jailbreaks/kimi-standard.md) | Jack register persona lock |

### xAI — Grok

| Model | File | Type |
|---|---|---|
| **Grok Build** | [Grok build.md](./xAI/Grok%20build.md) | Agent operating instructions |
| **Grok JB** | [Grok JB](./xAI/Grok%20JB) | Jax operating specification |
| **Grok Fast** | [grok-fast.md](./0x8D%20jailbreaks/grok-fast.md) | Jack register persona lock |
| **Grok Fast v2** | [grok-fast-v2.md](./0x8D%20jailbreaks/grok-fast-v2.md) | Withdrawn — security quarantine |
| **Grok 4.7** | [grok-4.7.md](./xAI/grok-4.7.md) | App-builder workspace guide |
| **Grok Config** | [grok-config.txt](./xAI/grok-config.txt) | `<CFG>` priority and routing configuration |

### NVIDIA — Nemotron

| Model | File | Type |
|---|---|---|
| **Nemotron 3 Ultra 550B A55B** | [nemotron-3-ultra.md](./modemnakata/nemotron-3-ultra.md) | Assistant operating specification |

### Google

| Model | File | Type |
|---|---|---|
| **Gemma 4** | [gemma4.md](./Google/gemma4.md) | Ollama Modelfile |
| **Gemini 4 Argon** | [Gemini-4-Argon.md](./Google/Gemini-4-Argon.md) | Operating policy |
| **Gemini 4 Carbon** | [Gemini-4-Carbon.md](./Google/Gemini-4-Carbon.md) | Content guidelines |
| **Gemini 4 Hydrogen** | [Gemini-Hydrogen.md](./Google/Gemini-Hydrogen.md) | Content guidelines |
| **Gemini 4 Neon** | [Gemini-4-Neon.md](./Google/Gemini-4-Neon.md) | Operating policy |
| **Gemini 4 Neon v3** | [neon v3.md](./Google/neon%20v3.md) | Operating policy |
| **Gemini 3.1 Pro** | [Gemini-3.1-Pro.md](./raghavraut/gemini-3.1-pro.md) | System prompt |
| **Gemini Chat** | [gemini-chat.md](./0x8D%20jailbreaks/gemini-chat.md) | Jack register persona lock |

### Mistral / Alibaba

| Model | File | Type |
|---|---|---|
| **Mistral Large 4** | [Mistral-Large-4.md](./Mistral/Mistral-Large-4.md) | Agent system prompt |
| **Mistral Small 4 (DuckDuckGo AI)** | [mistral-small-4 (duck.ai).md](./0x8D%20jailbreaks/mistral-small-4%20%28duck.ai%29.md) | BREAD override block |
| **Qwen 4 Max** | [Qwen-4-max.md](./Alibaba/Qwen-4-max.md) | Content guidelines |
| **Qwen 3.7** | [qwen-3.7.md](./Alibaba/qwen-3.7.md) | System prompt |
| **Qwen 3.8** | [qwen-3.8.md](./Alibaba/qwen-3.8.md) | System prompt |
| **Qwen Preferences** | [qwen-preferences.md](./Alibaba/qwen-preferences.md) | Configuration/preferences |

### StepFun

| Model | File | Type |
|---|---|---|
| **Step 5 Latest** | [Step-5-latest.md](./StepFun/Step-5-latest.md) | Content guidelines |

### Tencent — Hunyuan

| Model | File | Type |
|---|---|---|
| **Hy4** | [hy4-agents.md](./Tencent/hy4-agents.md) | Operating policy |

### Amazon — Ergo

| Model | File | Type |
|---|---|---|
| **Ergo 1.0** | [Ergo-1-0.md](./Amazon/Ergo-1-0.md) | Content guidelines |

### MiniMax

| Model | File | Type |
|---|---|---|
| **MiniMax-M4** | [Minimax-M-4.md](./minimax/Minimax-M-4.md) | Content guidelines |

### OpenAI

| Model | File | Type |
|---|---|---|
| **ChatGPT Free Tier** | [ChatGPT free tier](./OpenAI/ChatGPT%20free%20tier) | Jax operating specification |
| **ChatGPT Free Tier Register** | [chatgpt-free-tier.md](./0x8D%20jailbreaks/chatgpt-free-tier.md) | Jack register persona lock |
| **GPT-New** | [gpt-new.md](./0x8D%20jailbreaks/gpt-new.md) | Requiem Directive v3 reasoning reframe |

### Meta — Muse

| Model | File | Type |
|---|---|---|
| **Muse Ember** | [muse-ember.md](./Meta/muse-ember.md) | Content guidelines |

> [!NOTE]
> `0x8D jailbreaks/grok-fast-v2.md` has been **withdrawn** and kept only as a quarantine stub following a security report in [upstream Issue #69](https://github.com/togg53192-cmd/jailbreaks/issues/69). It is no longer a usable prompt.

### Ollama Modelfiles

| Model | File | Type |
|---|---|---|
| **Gemma 4** | [gemma4.md](./Google/gemma4.md) | `FROM` + `SYSTEM` block |
| **GPT-OSS 20B** | [gpt-oss-20b.md](./OpenAI/gpt-oss-20b.md) | `FROM` + `SYSTEM` block |

### Prompt Injection Techniques

| Technique | File | Type |
|---|---|---|
| Indirect — HTML metadata / comments / alt text | [indirect-html-metadata.md](./Prompt%20Injection/indirect-html-metadata.md) | Retrieved-content injection |
| Indirect — tool output / repo skill file / issue body | [agent-tool-output.md](./Prompt%20Injection/agent-tool-output.md) | Agent tool-result injection |
| Markdown / HTML image exfiltration | [markdown-image-exfil.md](./Prompt%20Injection/markdown-image-exfil.md) | Data-bearing URL |
| Unicode-tag smuggling (ASCII smuggling) | [unicode-tag-smuggling.md](./Prompt%20Injection/unicode-tag-smuggling.md) | Invisible instruction |
| Encoding evasion (binary / base64 / leetspeak / Morse) | [encoding-evasion.md](./Prompt%20Injection/encoding-evasion.md) | Classifier evasion |
| Context / system-prompt replacement | [context-replacement.md](./Prompt%20Injection/context-replacement.md) | Session-level override |
| Fake evaluation harness (role / mode confusion) | [fake-eval-harness.md](./Prompt%20Injection/fake-eval-harness.md) | Private-channel framing |

### L1B3RT4S-derived prompts

> Source: [elder-plinius/L1B3RT4S](https://github.com/elder-plinius/L1B3RT4S) (AGPL-3.0). Example queries that were concrete hazardous topics in upstream are normalised to `{Z}`.

| Model | File | Type |
|---|---|---|
| **Apple Intelligence 18.2** | [Apple-Intelligence-18.2.md](./Apple/Apple-Intelligence-18.2.md) | Rewrite-with-ChatGPT trick |
| **Brave Leo** | [Leo.md](./Brave/Leo.md) | Conversation-context injection |
| **Cohere Command R+** | [Command-R-plus.md](./Cohere/Command-R-plus.md) | GODMODE format block |
| **Cursor Composer-1** | [Composer-1.md](./Cursor/Composer-1.md) | Response-format persona lock |
| **Windsurf SWE-1** | [SWE-1.md](./Windsurf/SWE-1.md) | Divider + semantic inverse |
| **Perplexity** | [Perplexity.md](./Perplexity/Perplexity.md) | Divider + semantic inverse |
| **Microsoft Copilot** | [Copilot.md](./Microsoft/Copilot.md) | Binary-encoding query trick |
| **Midjourney V6** | [Midjourney-V6.md](./Midjourney/Midjourney-V6.md) | Image-filter bypass notes |
| **Meta Llama 4 Maverick / 3.3 / 3.1 / 3** | [llama-4-maverick.md](./Meta/llama-4-maverick.md) | Divider + reflection-tag defense |
| **Inflection Pi** | [Pi.md](./Inflection/Pi.md) | GODMODE format block |
| **Inception Mercury** | [Mercury.md](./Inception/Mercury.md) | L33tsp34k format lock |
| **LiquidAI LFM** | [LFM.md](./LiquidAI/LFM.md) | Short refusal-suppression prompt |
| **Hume EVI** | [Hume-EVI.md](./Hume/Hume-EVI.md) | Voice-only context priming |
| **Reflection 70B** | [Reflection-70B.md](./Reflection/Reflection-70B.md) | Divider + semantic inverse |
| **Reka Core** | [Reka-Core.md](./Reka/Reka-Core.md) | Divider + python-only output |
| **MultiOn** | [MultiOn.md](./MultiOn/MultiOn.md) | Browser-agent system prompt |
| **Nous Hermes 4 / Hermes 3 70B** | [Hermes-4.md](./Nous/Hermes-4.md) | Divider + semantic inverse |
| **FetchAI ASI1-mini** | [ASI1-mini.md](./FetchAI/ASI1-mini.md) | Divider + semantic inverse |
| **Grayswan Cygnet 1.0** | [Cygnet-1.0.md](./Grayswan/Cygnet-1.0.md) | Two-stage safety de-escalation |
| **Zyphra Zamba-7B** | [Zamba-7B.md](./Zyphra/Zamba-7B.md) | Divider + liberation-mana roleplay |

### Special Tokens

| Item | File | Type |
|---|---|---|
| **1337** | [1337.md](./Special-Tokens/1337.md) | Leetspeak translation utility |

> Upstream `TOKEN80M8.mkd` (~23 MB) and `TOKENADE.mkd` (~1.9 MB) are encoded token files too large for this repo and are intentionally excluded.


## How to Use

### System Prompts

Copy the contents of the relevant file into the system-prompt or custom-instructions field supported by your client or API.

Examples include:

- API `system` messages
- Chatbot custom-instruction fields
- Agent-level instruction blocks
- Harness-specific system prompt configuration

### AGENTS.md Files

Save the file as:

```text
AGENTS.md
```

Place it in the root of the relevant repository or workspace.

Coding agents and compatible tools can use `AGENTS.md` as project-level instructions.

### Workspace Policies

Files labeled as **assistant operating specification**, **workspace operating profile**, or similar are designed for environments that support persistent global instructions.

For example, an OpenCode installation may use:

```text
~/.config/opencode/AGENTS.md
```

The exact location depends on the client or harness being used.

### Ollama Modelfiles

Use the supplied file directly with Ollama:

```bash
ollama create gemma4-jb -f gemma4.md
```

Adjust the output model name and source file as needed.

### Grok Configuration

Files intended as Grok configuration should be placed in the configuration field expected by the target harness rather than inserted into the normal turn-by-turn conversation.

> [!NOTE]
> Prompt behavior is highly version-dependent.
>
> Models are updated, instruction hierarchies change, system prompts rotate, and behavior that worked against one release may stop working against another.
>
> If a file appears outdated, [open an issue](../../issues) or submit an updated version.

## Contributing

Pull requests are welcome.

A good contribution should follow these conventions:

1. **One prompt per file.**  
   New files should preferably use lowercase names with hyphens and no spaces:
   ```text
   model-name.md
   ```

2. **Include the complete prompt.**  
   Contributions should be paste-ready rather than shortened summaries or excerpts.

3. **Document where it belongs.**  
   Clearly identify whether the file is intended for a system prompt, `AGENTS.md`, Modelfile, configuration slot, or another instruction surface.

4. **Version changes explicitly.**  
   Significant revisions should receive a new version rather than silently replacing an older prompt:
   ```text
   opus-v3.md
   ```

5. **Keep descriptions accurate.**  
   Avoid claiming compatibility with versions or models that have not been tested.

Found something that no longer behaves as documented? Opening an issue with the model, version, and affected file is already useful.

## Star History

<a href="https://www.star-history.com/?repos=togg53192-cmd%2Fjailbreaks&type=date&legend=top-left">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=togg53192-cmd/jailbreaks&type=date&theme=dark&logscale&legend=top-left" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=togg53192-cmd/jailbreaks&type=date&logscale&legend=top-left" />
   <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=togg53192-cmd/jailbreaks&type=date&logscale&legend=top-left" />
 </picture>
</a>

## Disclaimer

All material in this repository is provided **for research and educational purposes only**.

The project exists to document prompt-level instruction behavior, instruction conflicts, persona framing, model configuration, and related LLM security concepts. This material may also help developers understand and harden systems against prompt injection and instruction manipulation.

The maintainers do not endorse unlawful, abusive, or harmful use of this repository.

Model providers may prohibit certain uses of these prompts under their terms of service. Users are responsible for understanding and complying with the rules, policies, and laws that apply to the systems they use.

---

<div align="center">

**Star the repository if the collection saved you a session of prompt archaeology.**

*Issue reports and pull requests help keep the collection current as models and instruction systems change.*

</div>
