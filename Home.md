Welcome to the gpt-subtrans wiki!

# How to use gpt-subtrans

The easiest and most flexible way to use **GPT-Subtrans** is with the GUI, [[gui-subtrans | gui]]. See the readme for installation and setup instructions.

The second easiest and most flexible way is to use the command line application **llm-subtrans** with OpenRouter as the provider. See the readme for usage instructions.

## How does it work?

**gpt-subtrans** takes subtitles in a source language, divides them up into batches (grouped into scenes) and politely asks an AI Language Model to translate them to the target language. 

It then attempts to extract the translated lines from the response and map them to the source lines. Basic validation is applied to the translation to check for some of the errors AI tends to introduce, and if any are found a reply is sent noting the issues and asking it to try again. The AI is usually able to correct its mistakes when they are pointed out.

Each batch is treated as a new conversation, with some condensed details from preceding batches to try to help the AI understand the context of the lines it is translating. Additional context for the translation can be provided via project options, e.g. a short synopsis of the film and names of major characters.

Requests are constructed from the file `instructions.txt` (unless overridden), and have been tweaked to minimise the chances of the AI desyncing or going off the rails and inventing its own plot. The prompts use an xml-like syntax that helps the AI understand the request and provide a structured response.

## How good is it?

Modern LLMs are able to follow context across a scene, which marks a significant advance over earlier machine-translation tools. However, it has not actually watched the film so the result is still likely to fall short of what a human translator would produce. The intention is not to replace translators but to open up accessibility to content that is unlikely to receive a professional translation. The goal is a translation that is good enough to follow the dialogue, but assume that manual corrections will be needed if you intend to share the translation more widely.

Since the AI does not actually watch the video it is wholly reliant on the quality of the source subtitles, and will still make mistakes such as misunderstanding who is speaking a particular line, or misinterpret a remark that needs visual context to be understood.

Some post-processing options can be enabled in GPT-Subtrans to help improve the quality of the translations, but I recommend passing the output through [Subtitle Edit](https://www.nikse.dk/subtitleedit)'s "Fix Common Errors" function for a more thorough treatment.

## How long does it take?

It primarily depends on the model, e.g. Gemini 2.x Flash runs blindingly fast and can translate an entire movie in under a minute. Flash Lite is even faster - you may want to set a rate limit in the settings to remain in the "free usage" regime.

Note that if you are using a free model or trial account with any provider then requests are likely to be severely rate limited. Each batch of subtitles is one request, as are any retranslations or retries, so it could potentially take multiple hours to translate a full movie. Paid accounts are generally much less restricted, though there may be a moderate rate limit on new accounts.

The translation time can vary considerably depending on the size of a request. Requests to translate larger batches take exponentially longer to process, but fewer requests are required to process an entire file so there is a "sweet spot" but no easy way to predict what it is. Additionally, larger batches are more likely to encounter errors that require the entire batch to be retried, at least doubling the processing time. Experimenting with different batch sizes is encouraged to find settings that work well for your use case.

Whilst batches in a scene are always processed sequentially, multiple scenes can be processed in parallel (only in the GUI). This dramatically decreases the total processing time, often being bound only by the length of the longest scene. This may affect the quality of the translation though, as summaries for previous scenes may not be available.

## How much does it cost?
Cost depends on:
* Which translation provider is used
* Which model is used as the translator
* How many lines of subtitles?
* How many batch requests?
* How many retries are needed?

Translating an average movie of up to 1,000 lines of dialogue with **Gemini 2.x Flash** is very cheap, generally under $0.10 for a movie and potentially completely free if you use a Preview model.
**OpenRouter** provide a number of completely free models, e.g. `qwen/qwen3-235b-a22b:free`. The downside is that they tend to be slow.
**DeepSeek** is extremely cheap, possibly costing under $0.01 for a movie, or up to $0.10 using **deepseek-reasoner**
**gpt-4o** normally costs less than $0.20. **gpt-5-mini** is cheaper still.

All these models are very capable, so there is little reason to use a more expensive model.

You can use the [LLM Pricing Calculator](https://www.helicone.ai/llm-cost) to get a rough idea of cost, assuming something like 100,000 input and 100,000 output tokens to translate a full length movie with a lot of dialogue. 

## Is it safe?

All subtitles need to be sent to the translation provider's servers for processing, so don't use the app to translate anything you wouldn't want to be used in future training data for their models, though most providers do not train on data from API requests.

I can make no guarantees about the accuracy or suitability of the translations produced, and I can't guarantee that the app won't do something catastrophically stupid with your data so please make sure you have backups. This is not a commercial product and does not come with any sort of warranty or guarantees.

## Which provider should I use?
Google's Gemini 2.x Flash models tend to produce the best translations in my experience, and is smart enough to follow instructions and handle poor quality source material well (e.g. subtitles transcribed with Whisper). It is also cheap and very fast, so it is my default choice.

The app was developed to work with **OpenAI**'s GPT models, so that is the most tested provider and generally a good option - though I think Gemini has taken the lead since the 2.0 release, and GPT-5 has yet to convince me otherwise.

**OpenRouter** provide access to a wide range of models, with varying trade-offs between cost and speed. It's simple to set up and to try, and can potentially provide completely free translations, so it is easy to try a lot of different models to compare the results, and you may find that a free model is good enough for your needs.

**DeepSeek** is especially good with Chinese-English translations (it seems to understand more idioms), and **deepseek-reasoner** returns the thought process that went into deciding how to translate them (this is more entertaining than useful).

**Anthropic Claude Haiku** is a reasonable option if you have API credits going spare, but it is outflanked by Gemini 2.x Flash on price, speed and translation quality.

**Mistral AI** doesn't have any obvious advantages in my tests.

**Bedrock** and **Azure** are *not* recommended for most users because the setup process is complicated, being tailored to professional/corporate users. They do provide access to certain models that are not available from more user-focused APIs, so if you are familiar with AWS or Azure they may be worth a try.

**Locally hosted models** can be interesting to experiment with, but the models that can run on consumer GPU's are probably too small to produce nuanced translations, and the process is likely to be more fraught with errors and frustrations than using a hosted model.

## Which model should I use?
**Google Gemini** is probably the best option for most users - the **Gemini 2.x Flash** models provide very good results at high speed and low cost, and can handle very large batch sizes (150 lines or more). Models listed as Preview are often free to use (there doesn't appear to be an official policy on it though). Given that 2.5 Flash does so well it is not clear there is any reason to use any of the larger or older Gemini models.

For **Open AI** the **gpt-5-mini** model is probably the best current choice as of writing. It is is smart enough to handle context and instructions well (e.g. using provided names consistently), is good with a lot of languages and supports large batches size (100+ lines for average movie dialogue).

The full size **gpt-5** model is very slow, which probably means it wastes a lot of tokens over-thinking and will be expensive. **gpt-5-nano** should be **avoided** - it is fast and cheap but the results are terrible, reading like old-style machine translated subtitles. 

Older models such as **gpt-4o** are still good options for as long as OpenAI makes them available.

For **Anthropic Claude** the **Haiku** model does a good job at a much lower price than the larger **Sonnet** and **Opus** models, so those should probably be reserved for selective retranslation of batches where Haiku failed.

For **DeepSeek** the **chat** model works well. The **reasoner** model may be able to handle poor source material better (e.g. OCR errors), or may end up producing worse results as it tries to guess what might be happening from the dialogue and gets it wrong. The API can be unreliable, and **reasoner** requests often fail or time out.

## Instructions
The instructions tell the AI what its task is and how it should approach the task. The instructions are sent as a `system` message. You've probably heard of prompt engineering - this is where it happens. 

Several sets of instructions are provided, but the default `instructions.txt` should work for most use cases.

If you have specific needs or the source material has special characteristics, consider editing the instructions to guide the model. Instructions can be edited on a per-project basis, but if you are likely to use them with multiple source files consider saving them as `instructions (something).txt` in the same location as `instructions.txt`. They will then become available to select in the project or global settings.

Keep in mind that LLMs work best when they have an example of how they should respond.

A couple of examples of custom instructions are included, e.g. "improve quality" that can be used to fix spelling and grammatical errors without changing the language (it's important to modify the prompt as well in this case).

## Prompt
This is the instruction given as the user at the start of each batch. The default prompt should work for most cases:

- `Please translate these subtitles[ for movie][ to language].`

The `for movie` and `to language` tags are automatically replaced with the name and target language specified for the project. Settings will also be replaced with their value, e.g. you may want to prompt the model in the target language to focus it:

- `Per favore, traduci questi sottotitoli per [movie_name] in [target_language]`

## Description
This is a per-project setting where you can provide some context about the source material to help guide the translator. If you add a synopsis, keep it short (one or two sentences) otherwise the AI can start using it to make up its own plot rather than following the dialog. A short description does encourage it to produce batch and scene summaries, which are useful for giving each batch context about what came before, and it may help to indicate things like that the film is a comedy.

## Names
In theory, providing a list of names should help the translator use names consistently in the translation. In practice, it depends on the AI model how useful this is. The newer models are generally pretty good at factoring the names in and working out when to use them, but older and smaller models like **gpt-3.5-turbo** may just ignore them.

## Substitutions
If you have certain terms (like character names) that should have a specific translation you can add a substitution to replace specific text in either the input or the translation. 

In practice you will probably need to have translated the material to know that a substitution would have been helpful, in which case you should probably just do a search and replace on the output rather than retranslate the whole thing, so this is most likely to be useful when translating multiple episodes of a series where the same substitutions will be relevant.

## What do the other options do?

### Scene threshold
Subtitles will be divided into scenes whenever a gap longer than this threshold is encountered, regardless of the number of lines. An appropriate threshold depends on the source material, as a rule of thumb aim for a threshold that produces around 10 scenes for a feature film as this will maximize the context available to later batches.

### Maximum batch size
It is important to set a maximum batch size that is suitable for the model. There isn't a hard answer for the maximum size as it depends on the content of the subtitles, but empirically speaking these batch sizes work well:

* gpt-3.5-turbo: 60-120 lines (larger batches are much more likely to have desyncs)
* gpt-4 : 60-70 lines (despite the large context size this model is limited to 4K output tokens)
* gpt-4o : 100+ lines (upper limit unknown)
* gemini 1.0 pro : 50-60 lines
* gemini 1.5 flash: 90+ lines (upper limit unknown)
* gemini-2.x-flash: 150+ lines (upper limit unknown)
* claude haiku : currently unknown, please share your findings!
* deepseek-chat : ~100 lines
* deepseek-reasoner : usually fails on batches larger than around 30 lines, but this seems to be more about the servers than the model

Keep in mind that if batches are too large for the model there is a higher chance of errors that require a retry, which is self-defeating. Generally though, newer models provide very large context windows and are smart enough not to mess up the response, so around 100 lines is generally safe.

### Minimum batch size
This is less important as batches over the maximum size are divided at the longest gap to encourage coherence, but specifying a minimum size may prevent an excessive number of small batches if the source has sections of sparse dialogue. Around 8-10 lines is probably a good balance.

### Allow retranslations
LLMs can be unpredictable, and sometimes returns a response that can't be processed or that fails to complete the task. Some simple validations are performed on the response, and if any of them fail the batch will be retried if this setting is enabled. It is strongly advised.

### Enforce line parity
This validates that the number of subtitles in the translation matches the number of lines in the source text. Some models have a tendency to desync when a single sentence spans multiple lines, so this check will catch that and trigger a retranslation request. When the problem is pointed out the AI can usually fix it, so it is strongly advised to enable this check (note: this seems to be less effective than it used to be, new mitigation strategies are being worked on).

### Max characters
Any translated line that exceeds this number of characters will cause the batch to be sent back for retranslation. There is no guarantee that the result will respect the limit though, and if the source material has a lot of long lines it could just result in a lot of pointless retries, so consider raising the value to something that suggests a total failure (e.g. 200 characters) if you see this happening a lot in the logs.

### Max newlines
More than 1 or 2 newlines generally indicates that the response was not in the correct format and multiple lines have been grouped together, so the batch will be retried. If the source material has lines that are longer it might be expected that the translation also will though, so raise if necessary.

### Max threads
It is usually best to process a translation sequentially (the "Play" button on the toolbar) since this means a summary of the previous scene will be available to pass as context when translating the next scene. If you're in a hurry and are not too worried about translation accuracy you can process multiple scenes in parallel (the "Fast Forward" button). 3 or 4 parallel translations is usually enough, there will probably be one or two long scenes that are the bottleneck and one or two extra threads will be able to finish the rest before they are completed.

## How can I help?

Report any issues here on github and I'll do my best to investigate them. Even better, fix them yourself and create a pull request!

If there are any features or changes that would make the app easier to use or more effective the same logic applies.

Spread the word if you find **gpt-subtrans** helpful, or at least unhelpful in interesting ways.