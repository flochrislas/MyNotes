
# TLDR

I tried, but it is pretty bad... Only gemma4 could render something, and it was slow and not very good.

[Ollama](https://docs.ollama.com/quickstart) is a great tool, and also offers free cloud model. I shall use them instead. An alternative is [LM Studio](https://lmstudio.ai/) (it has voice recognition for free).
[Opencode](https://opencode.ai/) is a great CLI tool to make those models able to work on your computer (can read and write files etc.).

# IA Locale — RTX 5070 12 GB + 32 GB RAM

Configuration Ollama optimisée pour ce matériel exact.

---

## Modèles recommandés (Août 2026)

### Niveau 1 — Tourne confortablement dans 12 GB VRAM (usage quotidien)

| Modèle | Quant. | Contexte | Rôle | Note |
|--------|--------|----------|------|------|
| **Gemma 4 12B** | Q4 | **32K** | Général + vision | ⭐ **Défaut** |
| **Qwen3 14B** | Q4 | **32K** | Général / raisonnement | ⭐ Excellent |
| **Qwen2.5-Coder 14B** | Q4 | **32K** | **Codage** | ⭐ **Défaut code** |
| **DeepSeek-R1 14B** | Q4 | **16–32K** | Raisonnement dur | Spécialiste |
| **Gemma 4 4B** | Q8 | **32–64K** | Tâches rapides | Très rapide |
| **Qwen3 8B** | Q6/Q8 | **32K** | Général rapide | Très bon |

### Niveau 2 — Tourne avec offload CPU/RAM (mode qualité)

| Modèle | Quant. | Contexte | Rôle |
|--------|--------|----------|------|
| Gemma 4 26B | Q4 | 16K | Qualité max |
| Qwen3 30B | Q4 | 16K | Qualité max |
| **Qwen3-Coder 30B** | Q4 | **8–16K** | **Codage qualité max** |
| DeepSeek-R1 32B | Q4 | 16K | Raisonnement max |

---

## Installation recommandée

Install Ollama:
```
irm https://ollama.com/install.ps1 | iex
```


```bash
# Usage quotidien
ollama pull gemma4:12b
ollama pull qwen3:14b
ollama pull qwen2.5-coder:14b
ollama pull deepseek-r1:14b
ollama pull gemma4:4b

# Mode qualité (optionnel)
ollama pull qwen3-coder:30b
ollama pull gemma4:26b
ollama pull deepseek-r1:32b
```

---

## Utilisation par scénario

```
Gemma 4 12B      → Assistant par défaut (texte + images)
Qwen3 14B        → Alternative raisonnement/code
Qwen2.5-Coder 14B→ Codage quotidien
DeepSeek-R1 14B  → Problèmes complexes (maths, logique)
Gemma 4 4B       → Réponses rapides, résumés, transformations
Qwen3-Coder 30B  → Gros refactorings, multi-fichiers, agents
```

---

## Gestion du contexte

**Méthode la plus simple** : Dans l'app Ollama → Settings → Context Length → **32768**.

Ou par session :
```bash
ollama run gemma4:12b
/set parameter num_ctx 32768
```

### Contexte recommandé par taille de modèle

| Taille | Contexte |
|--------|----------|
| 4B | 32K–64K |
| 8B | 32K |
| 12–14B | 16K–32K |
| 26–32B | 8K–16K |

> **Règle** : Ne pas utiliser le contexte max sous prétexte que le modèle le supporte. Le cache KV consomme VRAM/RAM et dégrade drastiquement la vitesse sur 12 GB.

Vérifier l'allocation réelle :
```bash
ollama ps
```

---

## Pourquoi pas Llama ?

Les modèles Llama actuels (3.3 70B, Llama 4) sont trop gros pour une expérience fluide sur 12 GB VRAM. Ils tournent avec beaucoup d'offload RAM → lenteur. Préférer Gemma 4 / Qwen3 / DeepSeek pour ce hardware.

---

## Corrections importantes apportées pendant la conversation

1. **Gemma 4 > Gemma 3** — Génération plus récente, conçue pour raisonnement, code, agents, multimodal.
2. **DeepSeek-R1 32B** mérite sa place pour le raisonnement pur.
3. **Qwen3-Coder 14B n'existe pas** → utiliser **Qwen2.5-Coder 14B** (existe, ~9 GB, 32K).
4. **Qwen3-Coder-Next** (52 GB) : trop gros pour ce matériel.
5. **RTX 5070 12 GB** change tout : les 30B+ deviennent "mode qualité", pas défaut.

---

## Commandes utiles

```bash
# Voir modèles installés
ollama list

# Effacer un modèle
ollama rm <model_name>

# Voir modèle en cours + contexte alloué + GPU/CPU split
ollama ps

# Lancer avec contexte spécifique
ollama run qwen2.5-coder:14b
/set parameter num_ctx 32768

# Lancer un modèle Ollama dans un CLI (claude, opencode
)
ollama launch <cli_name> 
```

---

## Sources

- [Ollama Library](https://ollama.com/library) — tailles, contextes, tags actuels
- Documentation Ollama — gestion contexte, `num_ctx`, `num_gpu`, etc.

---

## Tests sur mon PC perso

Hardware: RTX 5070 12GB, 32GB RAM
Task: build a note from a conversation with ChatGPT in a md file.
All models set with 32K of context. Ran via opencode.

"qwen3:14b": too slow, cannot use. I tried to reduce context to 16K, very slow but could produce a... file.. with nothing but 2 section's titles. It was so bad I wanted to try with claude code instead of open code. But it failed at using its tools or something errored.

"deepseek-r1:14b": Ridiculously bad: it ignored the convo about AI models, and came up with some AI history form 1960 to today that it  repeateadly failed to write in an actual file.

"qwen2.5-coder:14b": Seems like it could not read the file or something, and was not aware of the failure and would jsut get stuck again and again.

"gemma4:12b": Accomplished the task in decent time, but missed some important info I wanted to keep. I tried again with a 16K context, and it was crazy bad, it could not even understand what I was saying, jsut said "ready", then "I'm ready to assist you", then pulled some random stuff about unrelated files... It was so bad that I tried again, but same nonsense happened.

"gemma4:26b": Similar to the 12b model, but missed even more important info, making and even shorter note.

"Big Pickle" (free model coming with opencode): Did almost a perfect job.

"Nemotron 3 Ultra" (free model coming with opencode): Did a perfect job, exactly what I wanted.

==**TLDR**: running a local model sucked for me==. Luckily, I found some free cloud models that did a great job


***
#AI