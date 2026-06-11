# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a minimal Vercel serverless proxy designed to bypass CORS restrictions for web clients. It has a single source file with no build step, no dependencies, and no test suite.

## Architecture

**Single entry point**: `kamis-proxy/api/proxy.js`

This file exports a Vercel-compatible `handler(req, res)` function. The directory structure (`api/proxy.js` inside the `kamis-proxy/` folder) follows Vercel's file-system routing convention, where `api/` files become serverless function endpoints.

**Request flow**:
1. Client calls `GET /api/proxy?url=<TARGET_URL>`
2. Handler sets permissive CORS headers on every response
3. OPTIONS preflight requests are short-circuited with 200
4. The `url` query parameter is fetched server-side using native `fetch()`
5. The raw response body is forwarded as plain text back to the client

**No package.json, no build tooling, no linting, no tests exist** — the file is deployed as-is.

## Deployment

Deploy by pushing to the connected Vercel project. Vercel detects `api/proxy.js` automatically and routes `GET /api/proxy` to it.

Runtime requirement: Node.js 18+ (uses native `fetch()`).

## Key Constraints

- The `url` query parameter is **required**; omitting it returns `400`.
- All HTTP methods (GET, POST, PUT, PATCH, DELETE) are proxied; OPTIONS is handled locally.
- The proxy forwards requests without passing through any request headers or body from the original client — only the URL is forwarded.
- Error messages are in Korean (`'URL 파라미터가 없습니다.'`, `'프록시 서버 통신 에러'`); keep them in Korean when modifying.
