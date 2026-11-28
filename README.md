# Hugging Face Top AI Models & Downloads API — Apify Actor, MCP Server & n8n Template

Extract clean, structured JSON data from `https://huggingface.co/api/models?sort=downloads&direction=-1&limit=30` in seconds — with **zero headless browser overhead** (`http-json` engine) and **Pay-Per-Event** pricing (`$0.004` per item).

- **Live Apify Store Page:** https://apify.com/furkan_orbeyi/huggingface-trending-models
- **Apify Actor ID:** `furkan_orbeyi/huggingface-trending-models`
- **Compatible with:** Claude Desktop, Cursor, n8n, Make, Zapier, LangGraph, CrewAI

---

## 1. Connect to Claude / Cursor (MCP)
Add this block to your `claude_desktop_config.json` or Cursor MCP config:

```json
{
  "mcpServers": {
    "apify-huggingface-trending-models": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "furkan_orbeyi/huggingface-trending-models"
      ],
      "env": {
        "APIFY_TOKEN": "<YOUR_APIFY_API_TOKEN>"
      }
    }
  }
}
```

## 2. Import into n8n (1-Click)
Download `n8n-workflow.json` from this repository and import it directly into n8n (**Workflows → Import from File**). Set your `APIFY_TOKEN` environment variable and run.

## 3. Sample Live JSON Output
```json
{
  "_id": "621ffdc136468d709f180294",
  "id": "sentence-transformers/all-MiniLM-L6-v2",
  "likes": 6199,
  "private": false,
  "downloads": 161473289,
  "tags": [
    "sentence-transformers",
    "pytorch",
    "tf",
    "rust",
    "onnx",
    "safetensors",
    "openvino",
    "bert",
    "feature-extraction",
    "sentence-similarity",
    "transformers",
    "en",
    "dataset:s2orc",
    "dataset:flax-sentence-embeddings/stackexchange_xml",
    "dataset:ms_marco",
    "dataset:gooaq",
    "dataset:yahoo_answers_topics",
    "dataset:code_search_net",
    "dataset:search_qa",
    "dataset:eli5",
    "dataset:snli",
    "dataset:multi_nli",
    "dataset:wikihow",
    "dataset:natural_questions",
    "dataset:trivia_qa",
    "dataset:embedding-data/sentence-compression",
    "dataset:embedding-data/flickr30k-captions",
    "dataset:embedding-data/altlex",
    "dataset:embedding-data/simple-wiki",
    "dataset:embedding-data/QQP",
    "dataset:embedding-data/SPECTER",
    "dataset:embedding-data/PAQ_pairs",
    "dataset:embedding-data/WikiAnswers",
    "arxiv:1904.06472",
    "arxiv:2102.07033",
    "arxiv:2104.08727",
    "arxiv:1704.05179",
    "arxiv:1810.09305",
    "base_model:nreimers/MiniLM-L6-H384-uncased",
    "base_model:quantized:nreimers/MiniLM-L6-H384-uncased",
    "license:apache-2.0",
    "eval-results",
    "text-embeddings-inference",
    "endpoints_compatible",
    "deploy:sagemaker",
    "deploy:azure",
    "region:us"
  ],
  "pipeline_tag": "sentence-similarity",
  "library_name": "sentence-transformers",
  "createdAt": "2022-03-02T23:29:05.000Z",
  "modelId": "sentence-transformers/all-MiniLM-L6-v2",
  "_sourceUrl": "https://huggingface.co/api/models?sort=downloads&direction=-1&limit=30",
  "_extractedAt": "2026-11-28T20:00:12.553Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~huggingface-trending-models/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```
