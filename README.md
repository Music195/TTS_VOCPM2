# 🎙️ Burmese TTS with VoxCPM2 · VoxCPM2 မြန်မာ အသံထုတ်စနစ်

**Language / ဘာသာစကား:** [English](#english) · [မြန်မာ](#မြန်မာ)

---

<a id="english"></a>

## English

### What is this?

This project turns **Burmese (Myanmar) text into natural-sounding speech** with the open-source
[openbmb/VoxCPM2](https://huggingface.co/openbmb/VoxCPM2) model. It runs in **Google Colab** on a GPU
and reads and saves files in **Google Drive**.

There are two notebooks:

| Notebook | What it does |
|---|---|
| `TTS_Voice.ipynb` | **Voice cloning.** Copies the voice from a short reference recording (`.wav`) and reads your Burmese text in that voice. Can process a whole script file (one `.wav` per sentence) or text you type into a web form. |
| `design_voice.ipynb` | **Voice design.** No reference recording needed. You describe the voice in words (for example *"Friendly Burmese male speaker, calm natural pace"*) and pick a seed number to keep the same speaker each time. |

### Requirements

- A Google account with Google Drive
- Google Colab with a **GPU runtime** (`Runtime → Change runtime type → T4 GPU` or better)
- For voice cloning:
  - a clean reference recording, about 5–20 seconds, saved as `.wav`
  - *(optional)* a `.txt` file with the exact words spoken in that recording

The first cell installs the Python packages: `voxcpm`, `soundfile`, `numpy`, `google-api-python-client`, `google-auth`.
The model is downloaded from Hugging Face the first time it loads, which takes a few minutes.

### Set up your reference voice

By default the notebooks look for these files in your Drive:

```
MyDrive/ref_voice/voice5/fv_voice.wav   ← reference voice recording
MyDrive/ref_voice/voice5/fv_text.txt    ← transcript of that recording (optional)
```

To change the voice, edit one word at the top of **Cell 1** of `TTS_Voice.ipynb`, then run Cell 1 again:

```
VOICE = "voice5"
```

| `VOICE` | Use it for |
|---|---|
| `voice5` | normal voice (default) |
| `lively` | facts, openings |
| `calm` | danger, first aid, serious topics |
| `sad` | sad stories |
| `mystery` | suspense, unsolved stories |

The name is a folder inside `MyDrive/ref_voice/`. To add your own voice, make a new folder there with `fv_voice.wav` and
`fv_text.txt`, and use its name. The Cell 5 form has its own path box, so change the folder name there too.

### Cloning modes

| Mode | When it is used | Result |
|---|---|---|
| **High-Fidelity Prompt Cloning** | Reference `.wav` **and** its transcript `.txt` are given | Closest match to the reference voice |
| **Zero-Shot Reference Cloning** | Only the reference `.wav` is given | Copies the voice tone (timbre); lets you add a style tag such as `[Energetic]` or `[Whispering]` |

To use Zero-Shot mode in the batch workflow, set `hasTranscript = False` in Cell 1.

---

### How to use `TTS_Voice.ipynb`

> ⚠️ Run the cells **in order, from top to bottom**. Each cell depends on the one before it.

#### A. Batch mode: turn a whole script file into audio (Cells 1–4b)

1. **Cell 1: Setup.** Installs packages and mounts Google Drive. You are asked for a voice style
   (for example `[Energetic]`); press Enter to leave it blank.
2. **Cell 2: Choose your text file.** A dropdown appears. Click through folders and select your
   Burmese script (`.txt` or `.md`). The selected path is printed below the dropdown.
3. **Cell 3: Helper functions.** Loads the code that reads the file and splits it into sentences
   at the Burmese full stop **`။`**.
4. **Cell 4: Generate.** Loads VoxCPM2 on the GPU and creates one audio file per sentence.
5. **Cell 4b: Same loudness.** Saves a copy of every clip at the same loudness (-22 LUFS). The originals are kept.

**Output** (saved next to your script file):

```
your_folder/
├── TTS.txt                     ← your input script
├── wav_TTS/                    ← wav_<script name>, from Cell 4
│   ├── 1.wav                   ← sentence 1
│   ├── 2.wav                   ← sentence 2
│   └── ...
├── wav_TTS_norm/               ← the same clips at equal loudness, from Cell 4b
└── TTS_cloned_output.txt       ← the text that was spoken, in order
```

#### B. Studio mode: type text and listen right away (Cell 5)

**Cell 5** opens a small web app inside Colab called **"Custom Text-To-Speech Studio"**:

1. Type or paste Burmese text.
2. *(Optional)* Enter a style, such as `[Energetic]`.
3. Check the reference `.wav` path and, if you have one, the transcript `.txt` path.
4. Click the button. A progress bar shows each sentence as it is generated.
5. When it finishes, an audio player appears so you can listen.

Sentences are joined into a single file with a 0.25-second pause between them, saved to:

```
MyDrive/interactive_tts/synthesized_output.wav
```

> This file is **overwritten** each time. Rename or move it if you want to keep it.

If the model is not loaded yet, Cell 5 loads it for you. So for studio mode you only need to run **Cell 1** and then **Cell 5**.

---

### How to use `design_voice.ipynb`

1. **Cell 1:** installs packages.
2. **Cell 2:** mounts Google Drive (approve access when asked), then opens **"Burmese Voice Style Generator"**:
   - **Voice preset:** Friendly male, Energetic male (announcement), Soft/whispering female, or *Custom*
   - **Voice style prompt:** an English description of the voice (you can edit it)
   - **Random seed:** keep the same number to keep the same speaker
   - **Burmese text** to read
3. Click generate and listen to the result.

Output (overwritten each time):

```
MyDrive/burmese_style_tts/styled_output.wav
```

---

### Settings

| Setting | Value | Meaning |
|---|---|---|
| `cfg_value` | `2.0` (Cell 5: `2.1`) | How closely the model follows the text and voice prompt |
| `inference_timesteps` | `15` (`design_voice.ipynb`: `10`) | Quality vs. speed. Higher is slower and may sound smoother |
| `load_denoiser` | `False` | The denoiser is not loaded, which saves memory and time |

### Tips

- **End every sentence with `။`.** The text is split at `။`. A long paragraph without `။` is treated as one
  very long chunk, which is slow and can sound unnatural.
- Use a **clean reference recording**: one speaker, no music, little background noise.
- If you give a transcript, it must match the words in the recording **exactly**.
- In batch mode (Cell 4) the script is split at **`။`** (one sentence = one clip). To split by new line instead, set `split_by_newline = True` in Cell 3. The one style you enter in Cell 1 is added to **every clip** in both modes. Leave it blank for the most consistent voice. Cell 4b then makes all clips the same loudness (copies go in `wav_<script>_norm`).

### Troubleshooting

| Message | Fix |
|---|---|
| `INPUT_SOURCE is currently empty!` | Choose a file from the dropdown in Cell 2 before running Cell 4. |
| `Reference audio not found at: ...` | Check that Drive is mounted and the `.wav` path is correct. |
| `Local file not found at: ...` | Check the spelling of the text file path. |
| Very slow, or a CUDA / GPU error | Make sure the Colab runtime type is set to **GPU**. |
| `You are sending unauthenticated requests to the HF Hub` | Only a warning; it is safe to ignore. Setting an `HF_TOKEN` makes downloads faster. |

### Credits

- Model: [openbmb/VoxCPM2](https://huggingface.co/openbmb/VoxCPM2) by OpenBMB. See the model page for its license and terms of use.
- Only clone voices you have permission to use.

---

<a id="မြန်မာ"></a>

## မြန်မာ

### ဒီ Project က ဘာလဲ?

ဒီ project ဟာ open-source ဖြစ်တဲ့ [openbmb/VoxCPM2](https://huggingface.co/openbmb/VoxCPM2) model ကို အသုံးပြုပြီး
**မြန်မာစာသားတွေကို သဘာဝကျကျ အသံထွက်ဖတ်ပေးတဲ့ (Text-to-Speech)** စနစ် ဖြစ်ပါတယ်။
**Google Colab** ရဲ့ GPU ပေါ်မှာ run ပြီး ဖိုင်တွေကို **Google Drive** ကနေ ဖတ်ပြီး Drive ထဲကိုပဲ သိမ်းပေးပါတယ်။

Notebook နှစ်ခု ပါဝင်ပါတယ်။

| Notebook | လုပ်ဆောင်ချက် |
|---|---|
| `TTS_Voice.ipynb` | **အသံပုံတူကူးခြင်း (Voice Cloning)**။ နမူနာအသံဖိုင် (`.wav`) တစ်ခုထဲက အသံကို ကူးယူပြီး သင့်ရဲ့ မြန်မာစာသားကို အဲဒီအသံနဲ့ ဖတ်ပေးပါတယ်။ Script ဖိုင်တစ်ခုလုံးကို ဝါကျတစ်ကြောင်းချင်းစီ `.wav` ဖိုင်တွေအဖြစ် ထုတ်ပေးနိုင်သလို၊ web form ထဲမှာ စာရိုက်ပြီး ချက်ချင်းနားထောင်လို့လည်း ရပါတယ်။ |
| `design_voice.ipynb` | **အသံဒီဇိုင်းဆွဲခြင်း (Voice Design)**။ နမူနာအသံဖိုင် မလိုပါဘူး။ လိုချင်တဲ့အသံကို စကားလုံးနဲ့ ဖော်ပြပြီး (ဥပမာ *"Friendly Burmese male speaker, calm natural pace"*) seed နံပါတ်တစ်ခု ရွေးထားရင် အကြိမ်တိုင်း အသံရှင် တစ်ယောက်တည်းကို ပြန်ရပါတယ်။ |

### လိုအပ်ချက်များ

- Google Drive ပါတဲ့ Google account တစ်ခု
- **GPU runtime** ပါတဲ့ Google Colab (`Runtime → Change runtime type → T4 GPU` သို့မဟုတ် ပိုကောင်းတာ)
- Voice cloning အတွက်
  - စက္ကန့် ၅ မှ ၂၀ လောက်ရှိတဲ့ ကြည်လင်တဲ့ နမူနာအသံဖိုင် (`.wav`)
  - *(မထည့်လည်းရ)* အဲဒီအသံဖိုင်ထဲမှာ ပြောထားတဲ့ စကားလုံးအတိအကျပါတဲ့ `.txt` ဖိုင်

ပထမ cell က လိုအပ်တဲ့ Python package တွေ (`voxcpm`, `soundfile`, `numpy`, `google-api-python-client`, `google-auth`) ကို install လုပ်ပေးပါတယ်။
Model ကို ပထမဆုံးအကြိမ် load လုပ်ချိန်မှာ Hugging Face ကနေ download ဆွဲတဲ့အတွက် မိနစ်အနည်းငယ် ကြာနိုင်ပါတယ်။

### နမူနာအသံ (Reference Voice) ပြင်ဆင်ခြင်း

မူလအနေနဲ့ notebook တွေက Drive ထဲက ဒီဖိုင်တွေကို ရှာပါတယ်။

```
MyDrive/ref_voice/voice5/fv_voice.wav   ← နမူနာအသံဖိုင်
MyDrive/ref_voice/voice5/fv_text.txt    ← အဲဒီအသံရဲ့ စာသား (မထည့်လည်းရ)
```

အသံပြောင်းချင်ရင် `TTS_Voice.ipynb` ရဲ့ **Cell 1** ထိပ်က စကားလုံးတစ်လုံးကို ပြောင်းပြီး Cell 1 ကို ပြန် run ပါ။

```
VOICE = "voice5"
```

| `VOICE` | ဘယ်နေရာမှာ သုံးလဲ |
|---|---|
| `voice5` | ပုံမှန်အသံ (မူလ) |
| `lively` | အချက်အလက်များ၊ အဖွင့်များ |
| `calm` | အန္တရာယ်၊ ရှေးဦးသူနာပြု၊ လေးနက်တဲ့ အကြောင်းအရာများ |
| `sad` | ဝမ်းနည်းစရာ ဇာတ်လမ်းများ |
| `mystery` | လျှို့ဝှက်ဆန်းကြယ် ဇာတ်လမ်းများ |

ဒီနာမည်ဟာ `MyDrive/ref_voice/` ထဲက folder နာမည်ပါ။ ကိုယ့်အသံ ထည့်ချင်ရင် အဲဒီထဲမှာ folder အသစ်တစ်ခု လုပ်ပြီး `fv_voice.wav` နဲ့
`fv_text.txt` ကို ထည့်ပါ၊ ပြီးရင် အဲဒီ folder နာမည်ကို သုံးပါ။ Cell 5 form မှာ path အကွက် သီးသန့်ရှိလို့ အဲဒီမှာလည်း folder နာမည်ကို ပြောင်းပေးပါ။

### Cloning ပုံစံ နှစ်မျိုး

| ပုံစံ | ဘယ်အချိန် သုံးလဲ | ရလဒ် |
|---|---|---|
| **High-Fidelity Prompt Cloning** | နမူနာ `.wav` **နဲ့** စာသား `.txt` နှစ်ခုလုံး ထည့်ထားရင် | နမူနာအသံနဲ့ အတူဆုံး ထွက်ပါတယ် |
| **Zero-Shot Reference Cloning** | နမူနာ `.wav` တစ်ခုတည်း ထည့်ထားရင် | အသံအနေအထား (timbre) ကို ကူးယူပါတယ်။ `[Energetic]`၊ `[Whispering]` လို style tag တွေ ထည့်သုံးလို့ ရပါတယ် |

Batch mode မှာ Zero-Shot ပုံစံ သုံးချင်ရင် Cell 1 ထဲမှာ `hasTranscript = False` လို့ ပြောင်းပါ။

---

### `TTS_Voice.ipynb` အသုံးပြုနည်း

> ⚠️ Cell တွေကို **အပေါ်ကနေ အောက်ကို အစဉ်လိုက်** run ပါ။ Cell တစ်ခုချင်းစီဟာ အရင် cell ပေါ်မှာ မှီခိုနေပါတယ်။

#### A. Batch Mode: Script ဖိုင်တစ်ခုလုံးကို အသံပြောင်းခြင်း (Cell 1–4b)

1. **Cell 1: ပြင်ဆင်ခြင်း။** Package တွေ install လုပ်ပြီး Google Drive ကို mount လုပ်ပါတယ်။ Voice style
   (ဥပမာ `[Energetic]`) ထည့်ခိုင်းပါလိမ့်မယ်။ မထည့်ချင်ရင် Enter နှိပ်လိုက်ပါ။
2. **Cell 2: စာသားဖိုင် ရွေးခြင်း။** Dropdown တစ်ခု ပေါ်လာပါမယ်။ Folder တွေထဲ ဝင်ပြီး သင့်ရဲ့
   မြန်မာ script ဖိုင် (`.txt` သို့မဟုတ် `.md`) ကို ရွေးပါ။ ရွေးလိုက်တဲ့ path ကို dropdown အောက်မှာ ပြပေးပါမယ်။
3. **Cell 3: Helper function များ။** ဖိုင်ကိုဖတ်ပြီး မြန်မာ ပုဒ်မ **`။`** နေရာတိုင်းမှာ ဝါကျတွေ ခွဲပေးတဲ့ code တွေကို load လုပ်ပါတယ်။
4. **Cell 4: အသံထုတ်ခြင်း။** VoxCPM2 ကို GPU ပေါ် load လုပ်ပြီး ဝါကျတစ်ကြောင်းကို အသံဖိုင်တစ်ခုစီ ထုတ်ပေးပါတယ်။
5. **Cell 4b: အသံကျယ်နှုန်း ညှိခြင်း။** Clip တိုင်းကို အသံကျယ်နှုန်း တူအောင် (-22 LUFS) လုပ်ပြီး မိတ္တူ သိမ်းပေးပါတယ်။ မူရင်းဖိုင်တွေ မပျက်ပါဘူး။

**ရလဒ်** (script ဖိုင်ရှိတဲ့ folder ထဲမှာပဲ သိမ်းပေးပါတယ်)

```
your_folder/
├── TTS.txt                     ← သင့်ရဲ့ script ဖိုင်
├── wav_TTS/                    ← wav_<script နာမည်> (Cell 4)
│   ├── 1.wav                   ← ဝါကျ ၁
│   ├── 2.wav                   ← ဝါကျ ၂
│   └── ...
├── wav_TTS_norm/               ← အသံကျယ်နှုန်း ညှိပြီးသား clip များ (Cell 4b)
└── TTS_cloned_output.txt       ← ဖတ်ခဲ့တဲ့ စာသားများ (အစဉ်လိုက်)
```

#### B. Studio Mode: စာရိုက်ပြီး ချက်ချင်း နားထောင်ခြင်း (Cell 5)

**Cell 5** က Colab ထဲမှာ **"Custom Text-To-Speech Studio"** ဆိုတဲ့ web app လေးတစ်ခု ဖွင့်ပေးပါတယ်။

1. မြန်မာစာသားကို ရိုက်ထည့် (သို့) paste လုပ်ပါ။
2. *(မထည့်လည်းရ)* `[Energetic]` လို style တစ်ခု ထည့်ပါ။
3. နမူနာ `.wav` path နဲ့ (ရှိရင်) စာသား `.txt` path ကို စစ်ဆေးပါ။
4. ခလုတ်ကို နှိပ်ပါ။ ဝါကျတစ်ကြောင်းချင်း ထုတ်နေတာကို progress bar မှာ ပြပေးပါမယ်။
5. ပြီးသွားရင် audio player ပေါ်လာပြီး နားထောင်လို့ ရပါပြီ။

ဝါကျတွေကြားမှာ ၀.၂၅ စက္ကန့် အနားပေးပြီး ဖိုင်တစ်ခုတည်းအဖြစ် ပေါင်းကာ ဒီနေရာမှာ သိမ်းပါတယ်။

```
MyDrive/interactive_tts/synthesized_output.wav
```

> ဒီဖိုင်ကို run တိုင်း **အစားထိုး ရေးသွားပါတယ်**။ သိမ်းထားချင်ရင် နာမည်ပြောင်းတာ (သို့) တခြားနေရာ ရွှေ့တာ လုပ်ပါ။

Model မ load ရသေးရင် Cell 5 က သူ့ဘာသာ load လုပ်ပေးပါတယ်။ ဒါကြောင့် studio mode အတွက်ဆိုရင် **Cell 1** ပြီးရင် **Cell 5** ကို run ရုံပါပဲ။

---

### `design_voice.ipynb` အသုံးပြုနည်း

1. **Cell 1:** package တွေ install လုပ်ပါတယ်။
2. **Cell 2:** Google Drive ကို mount လုပ်ပြီး (ခွင့်ပြုချက် တောင်းရင် ခွင့်ပြုပေးပါ) **"Burmese Voice Style Generator"** ကို ဖွင့်ပေးပါတယ်။
   - **Voice preset:** ဖော်ရွေတဲ့ အမျိုးသားအသံ၊ တက်ကြွတဲ့ အမျိုးသားအသံ (ကြေညာသံ)၊ နူးညံ့/တိုးတိုးပြောတဲ့ အမျိုးသမီးအသံ၊ ဒါမှမဟုတ် *Custom*
   - **Voice style prompt:** အသံပုံစံကို အင်္ဂလိပ်လို ဖော်ပြချက် (ပြင်လို့ရပါတယ်)
   - **Random seed:** နံပါတ်တူတူထားရင် အသံရှင် တစ်ယောက်တည်းကို ပြန်ရပါတယ်
   - ဖတ်စေချင်တဲ့ **မြန်မာစာသား**
3. Generate ကို နှိပ်ပြီး ရလဒ်ကို နားထောင်ပါ။

ရလဒ် (run တိုင်း အစားထိုး ရေးပါတယ်)

```
MyDrive/burmese_style_tts/styled_output.wav
```

---

### Setting များ

| Setting | တန်ဖိုး | အဓိပ္ပာယ် |
|---|---|---|
| `cfg_value` | `2.0` (Cell 5: `2.1`) | Model က စာသားနဲ့ အသံ prompt ကို ဘယ်လောက် တိတိကျကျ လိုက်နာမလဲ |
| `inference_timesteps` | `15` (`design_voice.ipynb`: `10`) | အရည်အသွေးနဲ့ အမြန်နှုန်း ချိန်ညှိချက်။ များလေ နှေးလေ၊ အသံ ပိုချောမွေ့နိုင်လေ |
| `load_denoiser` | `False` | Denoiser ကို load မလုပ်တဲ့အတွက် memory နဲ့ အချိန် သက်သာပါတယ် |

### အကြံပြုချက်များ

- **ဝါကျတိုင်းကို `။` နဲ့ အဆုံးသတ်ပါ။** စာသားကို `။` နေရာမှာ ခွဲပါတယ်။ `။` မပါတဲ့ စာပိုဒ်ရှည်ကြီးဆိုရင်
  အပိုင်းတစ်ခုတည်းအဖြစ် ယူမှာဖြစ်လို့ နှေးပြီး အသံ သဘာဝမကျ ဖြစ်နိုင်ပါတယ်။
- **ကြည်လင်တဲ့ နမူနာအသံ** ကို သုံးပါ။ ပြောသူ တစ်ယောက်တည်း၊ နောက်ခံတေးဂီတ မပါ၊ ဆူညံသံ နည်းပါးရပါမယ်။
- စာသားဖိုင် ထည့်မယ်ဆိုရင် အသံဖိုင်ထဲက စကားလုံးတွေနဲ့ **အတိအကျ** တူရပါမယ်။
- Batch mode (Cell 4) မှာ script ကို **`။`** နေရာမှာ ခွဲပါတယ် (ဝါကျတစ်ကြောင်း = clip တစ်ခု)။ စာကြောင်းအလိုက် ခွဲချင်ရင် Cell 3 ထဲမှာ `split_by_newline = True` လို့ ပြောင်းပါ။ Cell 1 မှာ ထည့်တဲ့ style တစ်ခုကို ပုံစံ နှစ်မျိုးလုံးမှာ **clip တိုင်း** ထည့်ပေးပါတယ်။ အသံ အညီဆုံးဖြစ်ချင်ရင် ဗလာထားပါ။ ပြီးရင် Cell 4b က clip အားလုံးကို အသံကျယ်နှုန်း တူအောင် လုပ်ပေးပါတယ် (`wav_<script>_norm` ထဲမှာ သိမ်းပါတယ်)။

### ပြဿနာ ဖြေရှင်းနည်းများ

| ပေါ်လာတဲ့ စာ | ဖြေရှင်းနည်း |
|---|---|
| `INPUT_SOURCE is currently empty!` | Cell 4 ကို မ run ခင် Cell 2 ရဲ့ dropdown ကနေ ဖိုင်ကို ရွေးပါ။ |
| `Reference audio not found at: ...` | Drive mount ဖြစ်မဖြစ်နဲ့ `.wav` path မှန်မမှန် စစ်ပါ။ |
| `Local file not found at: ...` | စာသားဖိုင် path ကို စာလုံးပေါင်း မှန်မမှန် စစ်ပါ။ |
| အရမ်းနှေးတာ (သို့) CUDA / GPU error | Colab runtime type ကို **GPU** ရွေးထားလား စစ်ပါ။ |
| `You are sending unauthenticated requests to the HF Hub` | သတိပေးချက်သာ ဖြစ်လို့ ဂရုမစိုက်လည်း ရပါတယ်။ `HF_TOKEN` ထည့်ထားရင် download ပိုမြန်ပါတယ်။ |

### Credits

- Model: OpenBMB ရဲ့ [openbmb/VoxCPM2](https://huggingface.co/openbmb/VoxCPM2)။ License နဲ့ အသုံးပြုခွင့် စည်းကမ်းများကို model စာမျက်နှာမှာ ကြည့်ပါ။
- ခွင့်ပြုချက် ရထားတဲ့ အသံတွေကိုသာ ပုံတူကူးပါ။
