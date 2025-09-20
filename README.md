# Google-Chrome-Built-Ai
How To Reply Fats Ai Chrome Tools 
# fast_reply_service.py
# Requirements:
# pip install fastapi uvicorn openai cachetools python-multipart

import os
import time
from typing import Optional
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
import openai
from cachetools import TTLCache, cached

# Config
OPENAI_API_KEY = os.getenv("OPENAI_API_KEY")
if not OPENAI_API_KEY:
    raise RuntimeError("Please set OPENAI_API_KEY environment variable.")
openai.api_key = OPENAI_API_KEY

# Change model name as per your access
MODEL = "gpt-5-thinking-mini"   # replace if needed

# Fast reply heuristics
SYSTEM_PROMPT = (
    "You are a helpful assistant that must reply very concisely and directly. "
    "Always keep replies <= 40 words unless user explicitly asks for detail. "
    "When possible, give a one-line answer and optionally one bullet for next step."
)

# Cache to avoid repeated identical generation (small TTL)
cache = TTLCache(maxsize=1024, ttl=60)  # cache results for 60 seconds

class ReplyRequest(BaseModel):
    message: str
    context: Optional[str] = None
    max_tokens: Optional[int] = 60  # short replies
    temperature: Optional[float] = 0.2

app = FastAPI(title="Fast Reply Service")

# simple cache key
def _cache_key(message: str, context: Optional[str], max_tokens: int, temperature: float):
    return f"{message}||{context or ''}||{max_tokens}||{temperature}"

@cached(cache, key=lambda *args, **kwargs: _cache_key(kwargs['req'].message, kwargs['req'].context, kwargs['req'].max_tokens, kwargs['req'].temperature))
def generate_reply_sync(req: ReplyRequest) -> str:
    """
    Synchronous generation call. Uses short max_tokens and low temperature for fast deterministic replies.
    """
    prompt_messages = [
        {"role": "system", "content": SYSTEM_PROMPT},
    ]
    if req.context:
        prompt_messages.append({"role": "system", "content": f"Context: {req.context}"})
    prompt_messages.append({"role": "user", "content": req.message})

    # Note: adjust call type depending on your OpenAI client version. Here we use chat.completions style.
    try:
        resp = openai.ChatCompletion.create(
            model=MODEL,
            messages=prompt_messages,
            max_tokens=req.max_tokens,
            temperature=req.temperature,
            n=1,
            # top_p can help control diversity (optional)
            top_p=1.0,
            # stop could be used to enforce short replies (optional)
        )
    except Exception as e:
        raise RuntimeError(f"OpenAI call failed: {e}")

    # extract text
    choice = resp.get("choices", [{}])[0]
    message = choice.get("message", {}).get("content", "")
    return message.strip()

@app.post("/reply")
def reply_endpoint(req: ReplyRequest):
    """Return a short fast reply string."""
    start = time.time()
    if not req.message or not req.message.strip():
        raise HTTPException(status_code=400, detail="message is required")

    try:
        reply_text = generate_reply_sync(req=req)
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))
    latency = time.time() - start
    return {
        "reply": reply_text,
        "latency_seconds": round(latency, 3),
        "model": MODEL
    }

if __name__ == "__main__":
    import uvicorn
    uvicorn.run("fast_reply_service:app", host="0.0.0.0", port=8000, log_level="info")Programming Language: Python

Backend: FastAPI (lightweight & fast web framework)

Server: Uvicorn (ASGI server for FastAPI)

Package Manager: pipFastAPI → API endpoints बनाने के लिए

OpenAI Python SDK → AI model से reply लेने के लिए

Cachetools → caching implement करने के लिए (fast response)

Uvicorn → API को serve करने के लिए

pydantic → request/response validation
