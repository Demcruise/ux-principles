# UX Principles (Claude skill)

Claude skill untuk mendesain dan me-review antarmuka memakai prinsip UX dan persepsi yang sudah mapan. Disusun menurut masalah desain (grouping, keputusan, memori, interaksi, motivasi), bukan daftar nama.

## Isi

```
ux-principles/
├── SKILL.md                 # skill: workflow, peta gejala, evaluasi
├── AGENT.md                 # definisi agent reviewer
└── references/
    └── principles.md        # prinsip per masalah + pertanyaan cek
```

## Instalasi

Lewat [skills.sh](https://www.skills.sh/) (butuh Node.js 22.20+):

```powershell
npx skills add Demcruise/ux-principles
```

Atau manual:

```powershell
git clone https://github.com/Demcruise/ux-principles.git "$HOME\.claude\skills\ux-principles"
```

Restart sesi Claude Code. Skill aktif saat kamu minta review desain atau menyebut prinsip seperti Fitts, Hick, cognitive load.

## Contoh

- "Review halaman checkout ini."
- "Menu ini terlalu panjang, prinsip apa yang relevan?"
- "Kenapa tombol ini sulit diklik di mobile?"

## Sumber

Prinsip di sini berasal dari literatur psikologi dan HCI (Fitts, Hick, Miller, Gestalt, Tesler, dan lain-lain). Tulisan dan susunan repo ini original. Koleksi populer yang menginspirasi ide ini: [lawsofux.com](https://lawsofux.com/) oleh Jon Yablonski, untuk bacaan lanjutan. Bukan afiliasi resmi.
