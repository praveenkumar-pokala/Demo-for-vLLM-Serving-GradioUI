# vLLM + Hugging Face + Gradio Chat (Colab-ready, Streaming)

Chat with a Hugging Face model through **vLLM** exposed as an **OpenAI-style API**, and drive it from a clean **Gradio chat UI** with:

- ✅ Google Colab support
- ✅ vLLM OpenAI-compatible server
- ✅ Gradio chat UI
- ✅ **Streaming responses**
- ✅ Temperature & max_tokens controls

## Quickstart (Colab)

1. Open Google Colab.
2. Upload the notebook `vllm_gradio_chat_colab.ipynb` to Colab.
3. Set runtime to GPU: `Runtime → Change runtime type → Hardware accelerator: GPU`.
4. Run all cells in order.
5. At the last cell, click the Gradio `share` URL and start chatting.

## Files

- `README.md` – you are here.
- `vllm_gradio_chat_colab.ipynb` – Colab notebook with everything wired up.

## Notes

- Default model: `facebook/opt-125m` (small and Colab-friendly).
- You can change `MODEL_NAME` in the notebook to any vLLM-supported Hugging Face model,
  as long as your GPU VRAM is sufficient.
