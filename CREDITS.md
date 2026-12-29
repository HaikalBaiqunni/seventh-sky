# Kredit & lisensi aset

**Seventh Sky dibuat oleh Haikal Baiqunni** (ide, cerita, arahan & karakter).

## Karakter kru VRM (VRoid)
- **AvatarSample_A, C, T, Y, L** — model contoh VRoid Studio oleh pixiv Inc. Syarat pakai: https://vroid.pixiv.help/hc/en-us/articles/4402394424089 (boleh dipakai siapa saja, komersial/non-komersial, kredit tidak wajib; dilarang menjual ulang file .vroid/VRM mentahnya, memberi lisensi CC0, atau memakainya untuk layanan pembuat karakter).
- Diekspor dari VRoid Studio 2.17.1 → `assets-src/vroid/Char1–5.vrm`; tekstur diperkecil (maks 1024 px, WebP) dengan `tools/vrm_shrink.py` → `public/models/vroid/crewA–E.vrm` (A = AvatarSample_A, B = C, C = T, D = Y, E = L).
- Dimuat dengan **@pixiv/three-vrm** — MIT.

## Suara tokoh
- `public/voices/` dibuat dengan model **Kokoro-82M** (hexgrad), Apache 2.0, https://huggingface.co/hexgrad/Kokoro-82M (versi ONNX: onnx-community). Isinya ucapan kalimat di game dan ocehan bahasa karangan. Modelnya tidak ikut dibagikan; cara membuat ulang ada di `tools/voices/`.
- Pelafalan Inggris & tabel kana memakai data **Misaki** (hexgrad), Apache 2.0 (bagian kana dari cutlet, MIT), https://github.com/hexgrad/misaki.

## Lainnya
- three.js — MIT.
- Model kru (`crew.glb`) dibuat prosedural oleh skrip di `tools/blender/`.
