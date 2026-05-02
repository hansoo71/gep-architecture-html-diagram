# GEP Architecture HTML Diagram

Google Gemini Enterprise Platform(GEP) 구성요소와 기능을 공식 Google Cloud 블로그 및 연결 문서 기반으로 정리한 HTML 아키텍처 다이어그램입니다.

- Standalone delivery: `/opt/data/out/gep-architecture-stripe.html`
- Source: `src/index.html`, `src/styles.css`
- GitHub Pages copy: `docs/index.html`
- Research extracts: `docs/sources/`
- Design source: `https://getdesign.md/design-md/stripe/DESIGN.md`

## Run locally

```bash
python3 -m http.server 8080 -d src
```

Open <http://127.0.0.1:8080/>.

## Main source

https://cloud.google.com/blog/ko/products/ai-machine-learning/introducing-gemini-enterprise-agent-platform
