# NeuroFence - Model Loader Module

The ModelLoader module in NeuroFence provides a secure, robust pipeline for verifying, analyzing, and staging Large Language Models (LLMs) before execution. It ensures model files are valid, uncorrupted, safely sharded, and fit within available GPU/CPU memory bounds.

# Key Features
1.Model Compatibility Analysis

Validates structure and critical configuration keys (hidden_size, num_hidden_layers, vocab_size).
Estimates model parameter counts dynamically based on model architecture dimensions.
Memory Projection Calculations

2.Estimates memory consumption across multiple precisions (float32, float16, bfloat16, int8, int4).
Factors in memory overhead multipliers (default: 1.2x) to predict total required VRAM/RAM.
Corrupted Model Detection

3.Scans model directories for missing, unreadable, zero-byte, or malformed configuration JSON files (.safetensors, .bin, .pt, .json, .gguf).
Performance Metrics Tracking

4.Tracks execution latency for directory scanning, configuration verification, and staging steps in milliseconds (ms).
Large Model & Sharding Support

5.Automatically detects sharded weights (e.g., model-00001-of-00002.safetensors) and computes shard counts.
Validation Report Export

6.Exports full model health, memory projections, and verification reports into structured JSON files.
Metadata Caching

7.Maintains an in-memory metadata cache to skip redundant disk scans when repeatedly querying the same model path.
Resilient Edge-Case Handling

8.Gracefully handles None paths, invalid non-dictionary configurations, missing files, and negative parameter inputs.