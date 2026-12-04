# ELOS packages

Optional data packages downloaded by the ELOS Android app when the learner asks for them. No app source code is here.

## Grammar package (`grammar-en-6.8-1`)

`elos-grammar-en-6.8-1.zip` holds the English rules, dictionaries and language models used by the app's offline grammar check:

- [LanguageTool](https://languagetool.org) 6.8 (`org.languagetool:language-en`, `languagetool-core`, `english-pos-dict`), licensed under the
  [GNU Lesser General Public License 2.1 or later](https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html).
  Source: https://github.com/languagetool-org/languagetool (tag `v6.8`).
- Apache OpenNLP English models (`en-token.bin`, `en-pos-maxent.bin`, `en-chunker.bin`, via `edu.washington.cs.knowitall:opennlp-chunk-models` 1.5),
  Apache License 2.0.

The files are unmodified copies of those published artifacts. The app accepts the file only if its SHA-256 matches the value built into it:

```
2981e7bce15e58e5cc54cb2cc08707fe229fc8ddefc47f34150095f925cd50e4  elos-grammar-en-6.8-1.zip  (16,304,142 bytes)
```
