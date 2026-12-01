# Law of UX (Claude skill)

Claude skill yang menerapkan [Laws of UX](https://lawsofux.com/) saat mendesain atau me-review antarmuka. Berisi 30 hukum UX dengan ringkasan singkat dan cara menerapkannya.

Konten ditulis ulang dengan kata sendiri. Baca versi asli lengkap di lawsofux.com (karya Jon Yablonski).

## Isi

```
lawofux/
├── SKILL.md              # instruksi skill + alur kerja review
└── references/
    └── laws.md           # 30 hukum, slug, arti, cara pakai
```

## Instalasi

Via [skills.sh](https://www.skills.sh/) (setelah repo dipublikasikan di sana):

```powershell
npx skills add Demcruise/lawofux
```

Atau manual, clone ke folder skills Claude Code:

```powershell
git clone https://github.com/Demcruise/lawofux.git "$HOME\.claude\skills\lawofux"
```

Restart sesi Claude Code. Skill aktif otomatis saat kamu minta review desain, atau sebut "laws of UX".

## Contoh pemakaian

- "Review halaman checkout ini pakai laws of UX."
- "Menu navigasi ini terlalu panjang, hukum UX mana yang relevan?"
- "Kenapa tombol ini sulit diklik di mobile?" (Fitts's Law)

## Hukum yang dicakup

Aesthetic-Usability Effect, Choice Overload, Chunking, Cognitive Bias, Cognitive Load, Doherty Threshold, Fitts's Law, Flow, Goal-Gradient Effect, Hick's Law, Jakob's Law, Law of Common Region, Law of Proximity, Law of Prägnanz, Law of Similarity, Law of Uniform Connectedness, Mental Model, Miller's Law, Occam's Razor, Paradox of the Active User, Pareto Principle, Parkinson's Law, Peak-End Rule, Postel's Law, Selective Attention, Serial Position Effect, Tesler's Law, Von Restorff Effect, Working Memory, Zeigarnik Effect.

## Kredit

Semua hukum dan nama berasal dari [lawsofux.com](https://lawsofux.com/) oleh Jon Yablonski. Repo ini bukan afiliasi resmi.
