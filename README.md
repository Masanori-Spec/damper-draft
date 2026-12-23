# DamperDraft 1.0

[配布ZIPをダウンロード](./DamperDraft-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。

**Can one sustain pedal produce all the note endings you want?** A small, local tool for composers and MIDI educators. Specify when you lift each key and when its sound should enter release. Keep the physical key events fixed; find a single binary sustain lane for the entire part. No account, packages, Web service or API key required for normal use.

**目的：** MIDIの1パートで、指を離す時刻を変えずに複数の音の伸ばし方を調整します。全音に効く1本のペダルでどこまで希望の離音を実現できるか、短いフレーズ単位で試せます。「余韻が完全に消える時刻」ではなく、MIDI音源に離音を指示するタイミングの計算です。

## Try the example / 最初の一例
Open **examples/lantern-result/report.html** locally for a finished bilingual example. The folder also contains the playable clip.mid, input.json and result.json. Download the ZIP and extract it first.

With Python 3.9+ (verified on 3.12), run from the extracted project directory. On Windows, use `py` in place of `python3` if needed:
```sh
python3 cli.py examples/lantern.json --out my-first-lane
python3 cli.py examples/lantern.json --protect spark --out spark-kept-short
python3 cli.py examples/lantern.json --protect bass --protect spark --out incompatible
```
1. First pass: `[2,6)` matches bass, chord and end. Spark overshoots its tick-4 target by two ticks. No pedal matches only spark and end.
2. Protect spark: the best lane keeps the pedal up, matching 2/4. The smallest gesture count breaks ties.
3. Protect bass as well: at tick 4 spark must release but bass must still be sustained. No common lane exists. Result and report explain this; no MIDI is emitted.

例では4音中3音の目標に合いますが、短く切りたい spark は2ティック余計に伸びます。spark を保護すると2音一致の踏まない案になります。さらに bass を保護するとティック4で「離す」「踏む」が矛盾します。絶対に動かしたくない音を指定すると、どの音を犠牲にするかを具体的に判断できます。

## Make your own / 自分のフレーズに使う
Copy examples/lantern.json. `on` is the key press, `key_off` the physical release, `target` the intended release trigger. Times are integers relative to the excerpt. Use a coarse enough grid to fit; four ticks per quarter means a sixteenth note takes one tick. `bpm` defaults to 120 and `ticks_per_beat` to 4. `protect` is a list of IDs that must be exactly right; repeatable command-line protections are added to this list. The output directory must be new and its parent must exist. Without --out, no files are created. --json prints machine-readable results. No changes to the input file.

`examples/lantern.json` を複製し、各音のID、音高、打鍵・離鍵・目標の各ティックを編集します。結果の表で正の差は遅れ、負の差は早まりです。ペダル区間の左端で踏み、右端で離します。出力フォルダー（新しい名前を指定）には実効入力、計算結果、HTMLレポート、実現可能な場合のみMIDIが入ります。MIDIをDAWの新しいトラックに読み込むと指のノートオフと別レーンのCC64を確認できます。元の演奏やテンポマップを取り込むツールではありません。

## Optimization, limits and compatibility
- A protected note must have its target release. Among valid lanes: maximize exact matches, then minimize presses, then minimize ticks down. Missing by one and missing by many count equally. Inspect individual errors in the report.
- One channel, distinct pitches only, 1–128 notes, horizon 1–256, PPQ 1–960, BPM 4–300. Compact JSON score input; original SMF import, repeated pitches, variable tempo and half pedal are unsupported. Adjacent down runs require an up tick. A fast real or simulated repedal within the same tick is outside the model.
- Format 0 MIDI, channel 1, velocity 80, fixed tempo, CC64 values 0/127. CC events precede key actions at the same tick, then note-offs precede note-ons. Instruments and hosts that ignore the pedal or reorder coincident events may differ.
- CLI exit codes: 0 planned, 3 conflicting protections (diagnostic report still saved if requested), 2 bad inputs or output paths. Terminal IDs and titles must be printable.
- `MODEL.md` explains the algorithm and comparator evidence. `VERIFICATION.md` lists checks and residual risks. MIT License; original synthetic fixtures only.

## 比較・限界
Cubase の「Pedals to Note Length」は、収録済みペダルからノート長を作ります。midiviz は和声などから踏み方を自動提案します。DamperDraft は各音の希望離音と必須条件を入力し、守れない組合せを音IDと時刻で示すことに絞っています。ペダルを自動生成すること自体は既存技術です。譜面の解釈、好ましい演奏の保証、市場需要の検証は対象外です。

## Reproduce the checks / 動作確認
```sh
python3 -m unittest discover -s tests -v
python3 checks/player.py --soundfont /path/to/a/GM-soundfont.sf2
python3 checks/report_qa.py
```
The second command requires a local FluidSynth shared library and a GM soundfont with a sustaining piano patch (validated with TimGM6mb.sf2). Optional browser automation if Playwright and a working Chromium executable are already installed: `python3 checks/browser.py --chromium /path/to/chromium`. These are checks only, not runtime dependencies.
