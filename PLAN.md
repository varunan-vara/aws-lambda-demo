# Receipt Scanner Lambda Demo: Plan

A serverless receipt-scanning demo for the campus AWS Student Builder Group. A custom branded frontend uploads a receipt image. A Lambda function runs [`bhimrazy/receipt-ocr`](https://github.com/bhimrazy/receipt-ocr) to extract structured JSON. The result is stored in DynamoDB and shown in the UI.

The architecture follows [`aws-samples/sample-ai-receipt-processing-methods`](https://github.com/aws-samples/sample-ai-receipt-processing-methods): S3 upload, event-triggered Lambda, DynamoDB, API Gateway, CDK. We skip its frontend, its Step Functions routing across four methods, and its Textract/BDA paths.

---

## 1. What we found in the two repos

**receipt-ocr** (MIT, Python >=3.10)
- Core deps are only `openai`, `pillow` and `python-dotenv`. It's small and Lambda-friendly.
- It is not an OCR engine in the classic sense. `ReceiptProcessor.process_receipt(image_path, json_schema)` sends the image (base64 PNG, resized to 1080px max) to a **vision LLM** through an OpenAI-compatible chat completions API. It parses the JSON that comes back.
- Output: `merchant_name`, `merchant_address`, `transaction_date`, `transaction_time`, `total_amount`, `line_items[]` (`item_name`, `item_quantity`, `item_price`, `item_total`).
- The default provider reads `OPENAI_API_KEY`, `OPENAI_BASE_URL` and `OPENAI_MODEL`. It also has a `LLMProvider` abstract base class, and `ReceiptProcessor` accepts a custom `provider=`. **That is our hook for Bedrock.**
- The repo also contains a Tesseract module (Docker/FastAPI) and a FastAPI app under `app/`. We don't need either.

**sample-ai-receipt-processing-methods** (MIT-0, CDK in TypeScript)
- Flow: presigned-URL Lambda, S3 upload, S3 event Lambda, OCR Lambda, DynamoDB (`users`, `expenses`, `receipts`), status API, Cognito auth, CloudFront frontend.
- Its "LLM Vision" path (`ocr_with_llm.py`) is the closest match to what we're building. It calls Bedrock Nova/Claude and reports about 5-10 s and about $0.10 per 1K receipts on Nova Lite.

---

## 2. Decisions to make first

| Decision | Recommendation | Why |
|---|---|---|
| LLM backend | **Bedrock, via a custom `LLMProvider` subclass** (Converse API, Nova Lite or Claude Haiku) | No third-party API key to store or leak. It uses IAM only. It matches the AWS sample and is on-theme for an AWS club. |
| Fallback backend | OpenAI-compatible key in Secrets Manager | Works with receipt-ocr unmodified. Use it if Bedrock model access is a blocker. |
| IaC | **AWS CDK (Python)** | One language for infra and Lambda. The sample uses TS, but the patterns carry over. |
| Database | **DynamoDB**, single `receipts` table | Serverless, free-tier friendly, matches the sample. |
| Frontend | **Custom React + Vite, run locally** at first | You're building a branded UI. Optional later step: S3 + CloudFront. |
| Auth | **None for local dev, with API throttling and a usage-plan key**. Cognito is a stretch goal. | An open endpoint that calls Bedrock can run up costs, so cap it. |

> Open item: Bedrock also exposes an OpenAI-compatible endpoint. If it's available in your region, you could run receipt-ocr completely unmodified by pointing `OPENAI_BASE_URL` at it. Verify this before writing the custom provider. If it works, it replaces Phase 3.

---

## 3. Target architecture

```
 Local React UI (branded)
    │  1. POST /receipts/upload-url        ─────►  API Gateway ─► Lambda: presign
    │  2. PUT image to presigned URL       ─────►  S3 (receipts bucket)
    │                                                │ ObjectCreated event
    │                                                ▼
    │                                       Lambda: process-receipt
    │                                        • receipt-ocr + BedrockProvider
    │                                        • writes status + result
    │                                                ▼
    │  3. GET /receipts/{id} (poll)  ◄────  DynamoDB: receipts table
    │  4. GET /receipts (history)    ◄────  API Gateway ─► Lambda: api (list/get)
```

### Resources
- **S3**: `receipts` bucket (private, SSE, CORS for `localhost:5173`, lifecycle rule expiring objects after about 7 days).
- **DynamoDB**: `receipts` table. `PK = receiptId`, plus a GSI for listing recent items (for example `GSI1PK = "RECEIPT"`, `GSI1SK = createdAt`). On-demand billing. Attributes: `status` (`UPLOADED | PROCESSING | DONE | FAILED`), `s3Key`, `result` (map), `error`, `latencyMs`, `model`, `createdAt`.
- **Lambda** (Python 3.12, arm64):
  - `presign`: creates `receiptId` and a presigned PUT URL, and writes a `UPLOADED` row.
  - `process_receipt`: S3-triggered, memory 1024 MB, timeout 60 s.
  - `api`: `GET /receipts` and `GET /receipts/{id}`. This can be merged with `presign` behind one router.
- **API Gateway**: HTTP API (cheaper and simpler than the sample's REST API) with CORS and throttling.
- **IAM**: least privilege. The process Lambda gets `bedrock:InvokeModel` / `bedrock:Converse` on the specific model ARN, `s3:GetObject` on the bucket, and `dynamodb:UpdateItem` on the table.

---

## 4. Phases

### Phase 0: Prerequisites
- [ ] AWS account and SBG credits or budget. Set an **AWS Budget alert** (for example $10) before anything else.
- [ ] `aws login` or SSO configured, region chosen (`us-east-1` is the safest for Bedrock model availability).
- [ ] **Request Bedrock model access** for the chosen model, in the console, in that region.
- [ ] Install Node (for the CDK CLI), Python 3.12, `uv` or `pip`, and Docker (for Lambda bundling).
- [ ] `cdk bootstrap`.

### Phase 1: Prove receipt-ocr works locally
- [ ] Create a venv and `pip install receipt-ocr`.
- [ ] Run `receipt-ocr sample.jpg` against 3-5 test receipts (clean, crumpled, long, non-USD). Use fake or sanitized receipts only. Don't upload real PII.
- [ ] Save the outputs. They are the expected results for the tests in Phase 3.

### Phase 2: Repo scaffold and infrastructure (CDK)
```
lambda-demo/
├── PLAN.md
├── README.md
├── infra/                      # CDK app (Python)
│   ├── app.py
│   └── stacks/
│       ├── storage_stack.py    # S3 + DynamoDB
│       ├── compute_stack.py    # Lambdas + S3 event + IAM
│       └── api_stack.py        # HTTP API + throttling
├── lambdas/
│   ├── presign/handler.py
│   ├── process_receipt/handler.py
│   ├── api/handler.py
│   └── common/                 # shared helpers (ddb, logging)
├── frontend/                   # custom branded React + Vite app
└── samples/                    # fake test receipts
```
- [ ] `StorageStack`: bucket (block public access, CORS, lifecycle), DynamoDB table + GSI.
- [ ] `ComputeStack`: three Lambdas, S3 `ObjectCreated` notification on prefix `uploads/`, env vars (`TABLE_NAME`, `BUCKET`, `MODEL_ID`).
- [ ] `ApiStack`: HTTP API routes, CORS, stage throttling (for example 5 rps / burst 10).
- [ ] CfnOutputs: API URL, bucket name. The frontend reads these.
- [ ] Set removal policy to `DESTROY` and `auto_delete_objects` for easy teardown after the demo.

### Phase 3: The receipt-processing Lambda (core of the demo)
- [ ] **Packaging.** Use `PythonFunction` or Docker bundling with `--platform manylinux2014_aarch64 --only-binary=:all:`. Pillow ships native code, so a build from a Mac must target Linux/arm64. Prefer a Lambda **layer** for `receipt-ocr`, `openai` and `pillow`. Check that the unzipped size is under 250 MB.
- [ ] **`BedrockProvider(LLMProvider)`**:
  - Implements `get_response(image, json_schema, model, response_format_type)`.
  - Reuses receipt-ocr's `SYSTEM_PROMPT`, `USER_PROMPT` and `encode_image_to_base64`.
  - Calls `bedrock-runtime.converse` with the image bytes and the JSON schema in the system prompt.
  - Returns an object shaped like `.choices[0].message.content`, so `ReceiptProcessor` and `ReceiptParser` work unchanged. Alternatively, skip the processor and call the parser directly.
  - Note: `providers.py` imports `openai` at module level, so keep `openai` installed even though we don't call it.
- [ ] **Handler flow**: parse the S3 event, set status `PROCESSING`, download the image to `/tmp`, run the processor, validate the result against the schema, then write `DONE` + `result` + `latencyMs`. On any exception, write `FAILED` + `error`.
- [ ] Handle edge cases: non-image files, files over about 5 MB, HEIC from iPhones (convert or reject with a clear message), and a model that returns malformed JSON (one retry).
- [ ] Make writes idempotent, because S3 events can be delivered more than once.
- [ ] Unit-test the handler locally with a mocked Bedrock client. Compare against the Phase 1 expected outputs.

### Phase 4: API Lambdas
- [ ] `POST /receipts/upload-url`: validate content type (`image/jpeg|png|webp`), generate the ID, return `{receiptId, uploadUrl}`. Presigned URL expiry 5 min, with a content-length limit.
- [ ] `GET /receipts/{id}` and `GET /receipts`: return status and result. Convert DynamoDB `Decimal` values to numbers.
- [ ] Test end to end with `curl`.

### Phase 5: Custom frontend
- [ ] Vite + React (or whichever framework you prefer), with your SBG branding.
- [ ] Screens: upload/camera capture, processing state (poll `GET /receipts/{id}` every 1-2 s), result view (merchant, date, total, line-item table with the receipt image beside it), history list.
- [ ] Config via `VITE_API_URL`. Develop locally on `localhost:5173` (already in the S3/API CORS config).
- [ ] Nice-to-have for the demo: show latency and model name on each result, and a "raw JSON" toggle.
- [ ] Optional later: host on S3 + CloudFront (CDK `BucketDeployment`).

### Phase 6: Hardening and cost safety
- [ ] API throttling and a usage-plan/API key, or Cognito if you have time (see the sample's `authentication-stack.ts`).
- [ ] Lambda reserved concurrency cap (for example 5) to bound Bedrock spend.
- [ ] CloudWatch log retention of 1 week. Alarm on Lambda errors.
- [ ] Optional: enable X-Ray, as the sample does.

### Phase 7: Demo prep
- [ ] Load 5-6 fake receipts and rehearse the live flow end to end.
- [ ] Cold start check. If the first call is slow, warm it up before the demo.
- [ ] Prepare a 1-slide architecture diagram and a short "what's happening" narration: S3 event, Lambda, Bedrock, DynamoDB.
- [ ] Record a backup screen capture in case of venue Wi-Fi trouble.
- [ ] After the event, run `cdk destroy` and confirm in the console that nothing is left running.

---

## 5. Risks and gotchas
- **"OCR" is really a vision LLM.** There's no local text recognition, and accuracy depends on the model. Say so honestly in the demo.
- **Pinned dependency versions.** receipt-ocr pins exact versions (`openai`, `pillow`). They may conflict with the Lambda runtime or other layers, so test installs in a clean environment.
- **Native wheels.** Building Pillow on macOS and shipping it to Lambda will fail at runtime. Always bundle for Linux/arm64.
- **Bedrock availability and quotas.** New accounts may have low default quotas. Request access and test early in Phase 0.
- **Open endpoints cost money.** Without auth, anyone with the URL can trigger Bedrock calls. Keep throttling and concurrency caps in place.
- **Sensitive data.** Use fake receipts only, and apply the S3 lifecycle expiry.
- **Do not copy the sample's frontend or license text blindly.** The AWS sample is MIT-0 and receipt-ocr is MIT. Keep the MIT notice for any receipt-ocr code you copy or vendor.

## 6. Estimated cost (demo scale)
With Nova Lite the AWS sample estimates about $0.10 per 1,000 receipts. Lambda, S3, DynamoDB on-demand and HTTP API at demo volume (hundreds of requests) stay within or near the free tier. The real exposure is an unthrottled public endpoint, which Phase 6 addresses.

## 7. Definition of done
- [ ] `cdk deploy` creates everything from a clean account.
- [ ] Uploading a receipt in the local UI returns structured JSON in under 15 s.
- [ ] Results persist in DynamoDB and show in the history view.
- [ ] README documents deploy, run and teardown.
- [ ] `cdk destroy` removes everything.
