# naslukh-models

Зеркало моделей для приложения «Наслух» (офлайн-распознавание русской речи на Android).
Приложение скачивает архив отсюда при первом запуске распознавания.

Файлы лежат в [Releases](https://github.com/1yoga/naslukh-models/releases):

| Тег | Файл | Размер | SHA-256 |
|---|---|---|---|
| `v0.2.0` | `naslukh-models-0.2.0.zip` | 166 917 570 байт | `a9670042055468e2b10135959343405253020e794c6c3b1f02f32ca73fc84970` |

Внутри архива:

- GigaAM v4 (RNN-T, e2e) в формате sherpa-onnx — модель распознавания от GigaChat Team (ai-sage),
  лицензия MIT, см. [LICENSE-GigaAM](LICENSE-GigaAM) и https://huggingface.co/ai-sage/GigaAM-v4;
- Silero VAD — детектор речи от Silero Team, лицензия MIT, см. [LICENSE-SileroVAD](LICENSE-SileroVAD).

Лицензии также лежат внутри архива рядом с файлами моделей.
