# Prontoclip downloads

Installers and speech models for [Prontoclip](https://prontoclip.com), the desktop video editor for Windows and macOS. This repository holds binaries only.

- Get the app: https://prontoclip.com
- Help: hello@prontoclip.com

## Speech models (release `voz-1`)

Prontoclip downloads these files only when it has to transcribe speech on the computer itself (for example, when the online transcription can’t be reached), and checks each one against a SHA-256 list that ships inside the app. They are 8-bit quantized copies of [Systran/faster-whisper-small](https://huggingface.co/Systran/faster-whisper-small) and [Systran/faster-whisper-medium](https://huggingface.co/Systran/faster-whisper-medium), which are CTranslate2 conversions of [OpenAI Whisper](https://github.com/openai/whisper). Both are distributed under the MIT License:

> Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:
>
> The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

Whisper: Copyright (c) 2022 OpenAI. faster-whisper conversions: Copyright (c) SYSTRAN.

---

Prontoclip is a product of UNISOLLUS CONSULTORIA, LDA. [Terms](https://prontoclip.com/terms) · [Privacy](https://prontoclip.com/privacy)
