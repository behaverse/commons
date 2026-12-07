# Behaverse Commons

Behaverse Commons[^1] is a shared collection of texts and images for psychological assessments, such as cognitive tests, games, and questionnaires. These elements are shown to people and other agents as instructions, messages between the parts of a test, questions, and the labels of buttons, for example. Each text is stored with its translations.

Behaverse Commons is part of [Behaverse](https://behaverse.org), a set of projects and software for cognitive science research, and its aim is to give researchers a controlled set of these materials, with validated translations, so that they can build assessments of higher quality, transparency and consistency.

There are two main benefits of using Behaverse Commons:

- **Reuse the wording.** Instead of starting from scratch and writing and translating texts, you can use and contribute to the ones shared here.
- **Report precisely what your participants read.** Every text has an identifier and a version. A paper or a dataset can name them, and a reader can look up the exact words (e.g., `msg_few_errors`, version 1, is "Try to make as few errors as possible.").

[^1]: A commons is a resource open to everyone: you may copy these texts, change them and use them in your own assessments.

Currently, the messages of Behaverse Commons come from cognitive tests of the [Behaverse battery](https://behaverse.org/assessments/), such as a flanker test, a card sorting test and multiple object tracking. Each message is written in English and translated into other languages (e.g., French, German, Portuguese, Luxembourgish). When a translation is machine generated, it states `"status": "draft"` until it is validated by a human native speaker.

## Organization of the content

| Path | Content |
|---|---|
| `messages/` | One file per message, named after the message's identifier. |
| `media/` | The image or media files, one folder per element. |
| `roles/behaverse.json` | The roles a message can have on a screen, such as saying what the task is or how to respond. Each role has a definition and the list of the messages that have it. |
| `message_variables.json` | The named variables a text may contain, each with a definition, a type and an example. |
| `variants.json` | Other forms a language's text may take, such as an informal form of address. |
| `replacements.json` | Identifiers that were replaced by another one. |

## Example

[`messages/msg_few_errors.json`](messages/msg_few_errors.json) is an example of a message file. Here it is with three of its languages:

```json
{
  "id": "msg_few_errors",
  "source_language": "en",
  "content": {
    "en": {
      "version": 1,
      "hash": "5c433547",
      "text": "Try to make as few errors as possible."
    },
    "fr": {
      "version": 1,
      "hash": "10e30c95",
      "text": "Essayez de faire le moins d'erreurs possible.",
      "source_version": 1,
      "status": "validated",
      "produced_by": "machine",
      "reviewed_by": "Pedro Cardoso-Leite",
      "date": "2026-12-07"
    },
    "lb": {
      "version": 1,
      "hash": "5b691af2",
      "text": "Probéiert, esou wéineg Feeler wéi méiglech ze maachen.",
      "source_version": 1,
      "status": "draft",
      "produced_by": "machine"
    }
  }
}
```

Its fields:

- `id` is the message's identifier.
- `source_language` is the language the message was written in.
- `content` has one entry per language. An entry holds the `text`, its `version` and a `hash` of the text. The version increases each time the wording changes. For an image, the entry holds the path of the `image` and a `description` of it in words.
- A translation's entry also holds `source_version`, the version of the source text it was made from, and its `status`, `draft` or `validated`.
- `produced_by` says who made a translation: `machine` or `translator`.
- A validated translation also names its reviewer in `reviewed_by` and the day it was validated in `date`.

A text may contain a variable in braces, such as `{ok_button_label}`. A variable may say how its value is written, as in `{accuracy, number, percent}`; the notation is [ICU MessageFormat](https://unicode-org.github.io/icu/userguide/format_parse/messages/), a common way to write messages that contain numbers and plurals. Whatever shows the text fills in the value.

## License and citation

The texts, images and translations are released under [CC0 1.0](LICENSE), which waives copyright in them as far as the law allows. You may use them for any purpose without asking permission. A research group that deposits a text here places it under the same waiver.

If Behaverse Commons is useful to your work, please cite it as [`CITATION.cff`](CITATION.cff) describes.
