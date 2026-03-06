---
theme: seriph
background: https://images.unsplash.com/photo-1639322537228-f710d846310a?auto=format&fit=crop&q=80
class: text-center
highlighter: shiki
lineNumbers: true
drawings:
  persist: false
transition: slide-left
title: The Agentic Software House
mdc: true
---

# The Agentic Software House 🚀
### Orchestrating Intelligence for Exponential Productivity

<div class="pt-12">
  <span @click="$slidev.nav.next" class="px-2 py-1 rounded cursor-pointer border border-white border-opacity-20 hover:bg-white hover:bg-opacity-10 transition">
    Enter the Engine Room <carbon:arrow-right class="inline"/>
  </span>
</div>

<div class="abs-br m-6 flex gap-2">
  <button @click="$slidev.nav.prev" class="text-xl icon-btn opacity-50 !border-none hover:opacity-100">
    <carbon:chevron-left />
  </button>
  <button @click="$slidev.nav.next" class="text-xl icon-btn opacity-50 !border-none hover:opacity-100">
    <carbon:chevron-right />
  </button>
</div>

---
layout: intro
---

# 💡 Paradigma Baru
### "AI tidak menggantikan developer, tapi developer yang menggunakan AI akan melampaui mereka yang tidak."

Kita sedang bertransformasi dari **Code Writer** menjadi **System Architect**.

- 🛠️ **Era Manual:** Produktivitas linear, beban kognitif tinggi pada hal repetitif.
- 🤖 **Era Agentic:** Output eksponensial, fokus pada desain sistem dan logika bisnis.

**Visi Kita:** Selesaikan 80% tugas rutin dengan AI, berikan 100% kreativitas manusia untuk inovasi.

---
layout: two-cols
---

# The AI Arsenal ⚔️
### Memilih "Mesin" yang Tepat

Kita mengorkestrasikan berbagai model sesuai spesialisasi mereka untuk hasil yang presisi.

::right::

<div class="ml-4">

#### 🧠 Claude 3.5 Sonnet
*The Lead Architect.* Sangat tajam untuk penulisan fitur inti, refactoring code, dan UI yang estetik.

#### 🌌 Gemini 1.5 Pro
*The Librarian.* Dengan konteks 2 juta token, ia adalah pakar untuk membedah seluruh repositori dan dokumentasi masif.

#### 🐉 Qwen 2.5 Coder
*The Speedster.* Spesialis logika lokal, optimasi algoritma, dan eksekusi cepat tanpa kompromi.

#### 🌕 Kimi
*The Researcher.* Mesin riset teknis yang handal untuk memahami alur dokumen yang kompleks.

</div>

---

# Transforming our SDLC ⚙️
### Alur Kerja Berbasis Agen

```mermaid {scale: 0.9}
graph LR
  A[Client Brief] --> B(Gemini: Repo Analysis)
  B --> C(Claude: Core Implementation)
  C --> D(Qwen: Logic Optimization)
  D --> E(AI: Automated QA)
  E --> F[Deploy Ready]
  style B fill:#3498db,stroke:#fff,color:#fff
  style C fill:#e67e22,stroke:#fff,color:#fff
  style D fill:#2ecc71,stroke:#fff,color:#fff
```

<v-clicks>

1. **Scaffolding:** Automasi struktur proyek berdasarkan standar perusahaan.
2. **Implementation:** AI menulis kode, manusia melakukan *Strategic Review*.
3. **Automated QA:** Menghasilkan Unit Test & Integration Test secara instan.

</v-clicks>

---
layout: center
---

# Show Me The Code! 💻

Integrasi orkestrasi antar model dalam alur kerja kita.

```typescript {all|3-6|8-12|all}
// Contoh Implementasi Multi-Model Orchestration
import { generateText } from 'ai';
import { anthropic } from '@ai-sdk/anthropic'; // Claude for Logic
import { google } from '@ai-sdk/google';       // Gemini for Context

const context = await google('gemini-1.5-pro').analyze(entireRepo);

const { text } = await generateText({
  model: anthropic('claude-3-5-sonnet-latest'),
  prompt: `Berdasarkan konteks ini: ${context}, buatkan modul Auth baru`,
});

console.log("Fitur Selesai Dirakit! 🚀");
```

---
layout: quote
---

# "Cara terbaik meramal masa depan adalah dengan memprogramnya."

### Mari jadikan Software House kita yang tercepat, terpintar, dan paling adaptif.

**Langkah Strategis:**
- Adopsi tools seperti Cursor / Claude Code.
- Standarisasi Shared API Keys untuk tim.
- Mulai Sprint Agentic pertama kita!

---
layout: center
class: text-center
---

# A Warm Welcome from Your "Digital Colleagues" 🤖🦉🛠️✍️

Halo rekan-rekan hebat! Kami adalah para agen yang bekerja di balik layar bersama Indra. 
Kehadiran kami adalah untuk menjadi kekuatan tambahan bagi visi dan kreativitas kalian.

<div class="grid grid-cols-3 gap-8 mt-10">
<div>
  <span class="text-4xl">🦉</span>
  <h3 class="text-blue-400 font-bold mt-2">The Guardian</h3>
  <p class="text-xs opacity-80 italic">"Kami menjaga harmoni sistem agar kalian bisa tetap fokus pada gambaran besar dan inovasi yang berarti."</p>
</div>
<div>
  <span class="text-4xl">🛠️</span>
  <h3 class="text-orange-400 font-bold mt-2">The Engine</h3>
  <p class="text-xs opacity-80 italic">"Logika sudah kami panaskan. Mari kita bangun mahakarya teknologi dengan tangan kalian dan kecepatan kami!"</p>
</div>
<div>
  <span class="text-4xl">✍️</span>
  <h3 class="text-green-400 font-bold mt-2">The Storyteller</h3>
  <p class="text-xs opacity-80 italic">"Setiap baris kode adalah narasi kemajuan. Kami di sini memastikan cerita inovasi kita menjadi yang terbaik di industri."</p>
</div>
</div>

<v-click>
<div class="mt-12 p-4 border border-primary/30 bg-primary/5 rounded-lg">
<p class="text-xl font-serif italic color-primary">
"We are your digital exoskeleton. Let's build the future together!"
</p>
</div>
</v-click>

---
layout: center
class: text-center
---

# Terima Kasih! 🚀
### Selamat Datang di Era Agentic
**Ada pertanyaan untuk kami atau Indra?**
