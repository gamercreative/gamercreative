# Akram Seifeddine

**Computer & Communications Engineering** · **Data Engineering** · **AI/ML & Robotics** · Beirut, Lebanon

Data Engineering Lead and engineering student building reliable data systems, machine-learning projects, and robotics—from first principles.

```julia
struct Akram
    role      :: String   # "Data Engineering Lead @ Meshwar Lebnen"
    studying  :: String   # "CCE @ Université Antonine, class of 2028"
    building  :: Vector{String}
    philosophy:: String   # "implement it once by hand, then you may use the library"
end
```

---

## Things I've built

**[Urania](https://github.com/gamercreative/Urania)** — a machine learning library in Julia. From scratch. No frameworks, no autograd borrowed from anyone. Decision trees, random forests with OOB error and feature subsampling, metrics, cross-validation, and an automatic differentiation engine currently in progress. Named after an iridescent moth, because every good library deserves a pretentious etymology.

**Hexapod RL** — six legs, MuJoCo, PPO, and geometry I modelled myself in Blender. It walks. Sometimes it walks in the direction I intended.

**[Kivio](https://github.com/gamercreative/ai_tutor_kivio)** — type a topic, get a narrated lesson video. A locally-run Mistral-7B is constrained to a strict JSON schema of rendering calls; a slide engine I wrote on Pillow does the drawing; neural TTS narrates; each slide's duration comes from its own audio so nothing drifts. The principle: *the LLM decides what to show, deterministic code decides how.*

**[Orpheus](https://github.com/gamercreative/orpheus)** — a PyTorch network that generates handwriting stroke by stroke. Trained on a dataset I collected and cleaned myself, then spent longer hunting three silent bugs than writing the model. A model that fails loudly is easy. Most of applied ML is the other kind.

**[WRO Future Engineers car](https://github.com/gamercreative/WroPythonNew)** — autonomous car on a Raspberry Pi, all Python, no robotics framework. PID lane-centering off ultrasonic differences, colour-threshold pillar detection, lap counting, and a reverse-out manoeuvre for when optimism meets a wall. ([2025 competition documentation](https://github.com/gamercreative/wroCompetition))

**Meshwar Lebnen** *(private)* — ~100-table production database across seven business domains, every migration since the initial schema, an append-only inventory ledger that survives simultaneous orders, and a two-currency double-entry ledger whose CI check fails the build if the books don't balance. Accounting is just a data structure with strong opinions.

**Pass** *(private)* — nightlife ticketing with a double-entry attribution ledger, so the promoter who actually drove the sale gets credited. Built because the current process is screenshots.

**Research** — co-authoring a paper on learned navigation for medical microrobots, arguing across 14 published systems that weak baselines and the absence of a shared benchmark make the reported progress unmeasurable. Define the evaluation before believing the result.

---

## The stack

**Languages** Python · Julia · Go · C++ · SQL  
**ML** PyTorch · Stable-Baselines3 · MuJoCo · scikit-learn (only to check my own work)  
**Data** PostgreSQL · PostGIS · migrations, CI drift checks, and a personal vendetta against nullable foreign keys  
**LLM** self-hosted inference via Ollama · Claude and OpenAI APIs · an agentic harness I wrote myself because the framework I wanted didn't exist yet  
**Hardware** Raspberry Pi · pigpio · OpenCV · Blender → MJCF

---

## How I work

- Build the primitive first. Frameworks are a reward for understanding, not a substitute.
- Tables get columns based on what they *mean*, not what's convenient to query.
- If it can be wrong silently, it will be, and a CI check should catch it before a human does.
- Document everything. Future me is a stranger with none of the context.

---

## Elsewhere

Sim racing badly in Assetto Corsa · keeping a 2006 Toyota Rav4 alive through willpower · running a home lab that is definitely not too loud for the room it's in.

📫 akramsiefeddine@gmail.com
