# nim-client

> The unified SDK for all **77 NVIDIA NIM free endpoints** — TypeScript/JavaScript and Python.

One install. Every model. Zero setup friction.

```ts
import { Nim } from "nim-client";

const nim = new Nim(process.env.NVIDIA_API_KEY);

// Chat
const answer = await nim.chat.ask("Explain quantum entanglement simply.");

// Vision
const caption = await nim.vision.caption("https://example.com/image.jpg");

// Embeddings + semantic search
const results = await nim.embeddings.findMostSimilar(query, documents);

// Protein folding
const structure = await nim.biology.foldProtein(aminoAcidSequence);

// PII detection
const clean = await nim.safety.anonymize("Call John at 555-123-4567");
```

---

## Why nim-client?

NVIDIA offers **77 free AI endpoints** — the most powerful open models in the world including Nemotron-Ultra (550B), Llama 3.3, Qwen3-Coder, ESMFold, and more. The problem: each endpoint has a different API shape, different base URL, different auth pattern, and scattered documentation.

`nim-client` solves that. One SDK, consistent interface, full TypeScript types, auto-retry, streaming, and sensible defaults — for every model NVIDIA offers for free.

---

## Installation

```bash
# TypeScript / JavaScript
npm install nim-client

# Python
pip install nim-client
```

**Get your free API key:** [build.nvidia.com](https://build.nvidia.com) → Sign up → Copy API key

---

## Quickstart

```ts
import { Nim } from "nim-client";

const nim = new Nim({ apiKey: process.env.NVIDIA_API_KEY! });
// or shorthand:
const nim = new Nim(process.env.NVIDIA_API_KEY!);
```

---

## All Endpoints

### 💬 Chat — 15+ models

```ts
// Simple Q&A
const answer = await nim.chat.ask("What is the Riemann hypothesis?");

// With options
const answer = await nim.chat.ask("Analyze this business strategy:", {
  model: nim_client.Models.Chat.NEMOTRON_ULTRA, // 550B, 1M context
  temperature: 0.6,
  max_tokens: 4096,
  system: "You are an expert business analyst.",
});

// Streaming
for await (const token of nim.chat.streamText("Write a short story:")) {
  process.stdout.write(token);
}

// Deep reasoning (Nemotron-Ultra shortcut)
const reasoning = await nim.chat.reason("Solve this step by step: ...");

// Summarize
const summary = await nim.chat.summarize(longText);

// Extract structured JSON
const data = await nim.chat.extract<{ name: string; age: number }>(
  "John Smith is 34 years old.",
  '{ "name": "string", "age": "number" }'
);

// Classify
const category = await nim.chat.classify(
  "My order never arrived!",
  ["complaint", "question", "compliment"]
);
```

**Available models:**

| Constant | Model | Notes |
|---|---|---|
| `Models.Chat.NEMOTRON_ULTRA` | nvidia/nemotron-3-ultra-550b-a55b | 550B params, 1M context, best reasoning |
| `Models.Chat.NEMOTRON_SUPER` | nvidia/llama-3.3-nemotron-super-49b-v1.5 | Fast + capable |
| `Models.Chat.LLAMA_3_3_70B` | meta/llama-3.3-70b-instruct | Great general purpose |
| `Models.Chat.LLAMA_3_1_405B` | meta/llama-3.1-405b-instruct | Largest Llama |
| `Models.Chat.DEEPSEEK_V4_FLASH` | deepseek-ai/deepseek-v4-flash | 1M context, fast |
| `Models.Chat.QWEN3_CODER` | qwen/qwen3-coder-480b-a35b-instruct | Best for code |
| `Models.Chat.PALMYRA_MED` | writer/palmyra-med-70b-32k | Medical domain |
| `Models.Chat.PALMYRA_FIN` | writer/palmyra-fin-70b-32k | Finance domain |
| `Models.Chat.MISTRAL_LARGE` | mistralai/mistral-large-3-675b | 675B params |

---

### 👁️ Vision — Multi-modal image understanding

```ts
// Caption an image
const caption = await nim.vision.caption(imageUrl);

// Ask a question about an image
const answer = await nim.vision.answer(imageUrl, "What brand is the logo?");

// OCR — extract text from images
const text = await nim.vision.ocr(imageUrl);

// Chart/graph → data (powered by DePlot)
const data = await nim.vision.readChart(chartImageUrl);

// Detect objects
const objects = await nim.vision.detectObjects(imageUrl);

// Analyze image from Buffer (no hosting needed)
const result = await nim.vision.analyzeBuffer(imageBuffer, "Describe this.");

// Compare two images
const diff = await nim.vision.compareImages(url1, url2);
```

---

### 🔢 Embeddings — Semantic search & similarity

```ts
// Single embedding
const vector = await nim.embeddings.embed("machine learning");

// Embed multiple texts
const vectors = await nim.embeddings.embedMany(["text 1", "text 2"]);

// Code embeddings (optimized for source code)
const codeVec = await nim.embeddings.embedCode(sourceCode);

// Semantic search — find the most relevant documents
const results = await nim.embeddings.findMostSimilar(query, documents);
// Returns: [{ text, score, index }] sorted by relevance

// Rerank — reorder passages by relevance to a query
const ranked = await nim.embeddings.rerank(query, passages);

// Cosine similarity between two vectors
const score = nim.embeddings.cosineSimilarity(vec1, vec2);
```

---

### 🛡️ Safety — Content moderation & PII protection

```ts
// Check if content is safe
const safe = await nim.safety.isSafe(userMessage);

// Full safety check with categories
const check = await nim.safety.checkContent(text);
// Returns: { safe, violated, scores, explanation }

// PII detection + anonymization
const result = await nim.safety.detectPII(text);
// Returns: { entities, anonymized, hasPII }

// One-liner anonymization
const clean = await nim.safety.anonymize(
  "Call John at john@email.com or 555-123-4567"
);
// → "Call [NAME] at [EMAIL] or [PHONE]"

// Detect jailbreak attempts
const jb = await nim.safety.detectJailbreak(userInput);

// Topic policy enforcement
const policy = await nim.safety.enforceTopicPolicy(
  userMessage,
  ["customer support", "orders", "billing"]
);
// Returns: { allowed: boolean, reason: string }
```

---

### 🧬 Biology — Drug discovery & protein science

```ts
// Predict 3D protein structure from amino acid sequence (ESMFold)
const structure = await nim.biology.foldProtein(aminoAcidSequence);
// Returns: { pdb: string, mean_plddt: number }

// Get protein embedding (ESM2)
const embedding = await nim.biology.getProteinEmbedding(sequence);

// Generate novel molecules from a scaffold (GenMol)
const molecules = await nim.biology.generateMolecules("CC(=O)Oc1ccccc1C(=O)O", {
  numMolecules: 10,
  temperature: 1.0,
});

// Optimize molecule for drug-like properties (MolMIM)
const optimized = await nim.biology.optimizeMolecule(smiles, "qed", {
  numMolecules: 10,
  iterations: 100,
});

// Multiple sequence alignment (MSA Search)
const alignment = await nim.biology.runMSA(proteinSequence);
```

---

### 🎙️ Speech — Transcription & synthesis

```ts
// Transcribe audio (WAV, MP3, etc.)
const result = await nim.speech.transcribe(audioBuffer);
// Returns: { text, segments }

// Multilingual transcription (25 languages)
const result = await nim.speech.transcribeMultilingual(audioBuffer, {
  language: "es",
});

// Text-to-speech
const audioBuffer = await nim.speech.synthesize("Hello, world!");

// Zero-shot voice cloning
const cloned = await nim.speech.zeroShotClone(text, referenceAudioUrl);
```

---

### 📄 Document Intelligence — Parse complex documents

```ts
// Parse a PDF — extract text, tables, images
const parsed = await nim.document.parse(pdfBase64);
// Returns: { pages, full_text }

// OCR on image
const ocr = await nim.document.ocr(imageBase64);

// Extract table from image → structured data
const table = await nim.document.extractTable(imageBase64);
// Returns: { headers: string[], rows: string[][] }

// Convert chart image → data table (DePlot)
const data = await nim.document.chartToData(chartImageBase64);
```

---

### 🌐 Translation — 20+ languages

```ts
// Translate text
const result = await nim.translation.translate(text, "Spanish");
// Returns: { translated_text, target_language, model }

// Detect language
const lang = await nim.translation.detectLanguage(text);
// Returns: "en", "es", "fr", etc.

// Translate to multiple languages at once
const translations = await nim.translation.translateToMany(text, [
  "Spanish", "French", "German", "Japanese"
]);
// Returns: { "Spanish": "...", "French": "...", ... }

// Batch translate
const results = await nim.translation.translateBatch(texts, "Portuguese");
```

---

## Advanced Usage

### Direct client access

```ts
import { NimClient, Models } from "nim-client";

const client = new NimClient({
  apiKey: process.env.NVIDIA_API_KEY!,
  maxRetries: 5,
  retryDelay: 2000,
  timeout: 120_000,
});

// Raw chat completions
const response = await client.chat({
  model: Models.Chat.NEMOTRON_ULTRA,
  messages: [{ role: "user", content: "Hello" }],
  temperature: 0.7,
  max_tokens: 2048,
});

// Raw embeddings
const embedding = await client.embed({
  model: Models.Embeddings.NV_EMBEDQA_E5,
  input: "search query",
  input_type: "query",
});

// Raw reranking
const ranked = await client.rerank({
  model: Models.Rerank.RERANK_MISTRAL,
  query: "my question",
  passages: [{ text: "passage 1" }, { text: "passage 2" }],
});
```

### Streaming with raw chunks

```ts
for await (const chunk of nim.chat.stream(messages, { model: Models.Chat.LLAMA_3_3_70B })) {
  const content = chunk.choices[0]?.delta?.content;
  if (content) process.stdout.write(content);
}
```

---

## Python Usage

```python
from nim_client import Nim, Models
import os

nim = Nim(os.environ["NVIDIA_API_KEY"])

# Chat
answer = nim.chat.ask("What is quantum computing?")
print(answer)

# Streaming
for token in nim.chat.stream("Write a haiku about the ocean:"):
    print(token, end="", flush=True)

# Deep reasoning
reasoning = nim.chat.reason("Prove that there are infinitely many prime numbers.")

# Vision
caption = nim.vision.caption("https://example.com/photo.jpg")

# Semantic search
results = nim.embeddings.find_most_similar(query, documents)

# PII anonymization
clean = nim.safety.detect_pii("Call John at 555-123-4567")["anonymized"]

# Protein folding
structure = nim.biology.fold_protein(amino_acid_sequence)

# Molecule generation
mols = nim.biology.generate_molecules("CC(=O)Oc1ccccc1C(=O)O", num=10)
```

---

## Error Handling

```ts
import { Nim } from "nim-client";
import type { NimError } from "nim-client";

const nim = new Nim(apiKey);

try {
  const result = await nim.chat.ask("Hello");
} catch (err) {
  const nimErr = err as NimError;
  console.error(`Status: ${nimErr.status}`);
  console.error(`Retryable: ${nimErr.retryable}`);
  // 429 = rate limited (auto-retried up to maxRetries)
  // 401 = invalid API key
  // 408 = timeout
}
```

---

## All Available Models

```ts
import { Models } from "nim-client";

Models.Chat.NEMOTRON_ULTRA       // 550B, 1M context
Models.Chat.LLAMA_3_3_70B        // Meta Llama 3.3 70B
Models.Chat.QWEN3_CODER          // 480B code model
Models.Chat.PALMYRA_MED          // Medical domain
Models.Chat.PALMYRA_FIN          // Finance domain
Models.Vision.LLAMA_3_2_90B      // Vision + text
Models.Vision.PALIGEMMA          // Google PaLiGemma
Models.Embeddings.NV_EMBEDQA_E5  // Best for Q&A retrieval
Models.Embeddings.NV_EMBED_CODE  // Code embeddings
Models.Embeddings.BGE_M3         // 100+ languages
Models.Rerank.RERANK_MISTRAL     // Best reranker
Models.Safety.GLINER_PII         // PII detection
Models.Safety.NEMOGUARD_CONTENT  // Content safety
Models.Safety.NEMOJAIL           // Jailbreak detection
Models.Biology.ESMFOLD           // Protein folding
Models.Biology.GENMOL            // Molecule generation
Models.Biology.MOLMIM            // Molecule optimization
Models.Speech.PARAKEET_CTC       // Best English ASR
Models.Speech.CANARY_1B          // Multilingual ASR
Models.Speech.MAGPIE_TTS         // Zero-shot TTS
Models.Document.NEMORETRIEVER_PARSE // PDF parsing
Models.Document.DEPLOT           // Chart → data
Models.Translation.RIVA_TRANSLATE // 20+ languages
```

---

## Running the Examples

```bash
git clone https://github.com/HayreBuilds/nim-client
cd nim-client
npm install

export NVIDIA_API_KEY="your_key_here"

# TypeScript examples (requires ts-node or tsx)
npx tsx examples/basic-chat.ts
npx tsx examples/vision.ts
npx tsx examples/embeddings.ts
npx tsx examples/safety.ts
npx tsx examples/biology.ts
```

---

## License

MIT — free to use, modify, and distribute.

---

## Get Your Free API Key

1. Go to [build.nvidia.com](https://build.nvidia.com)
2. Create a free account
3. Navigate to any model page → click **"Get API Key"**
4. Free tier includes generous rate limits for all 77 endpoints

---

*Built with ❤️ to make NVIDIA's incredible free AI infrastructure actually easy to use.*
