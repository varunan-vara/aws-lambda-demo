# aws-lambda-demo

### TBD
 
Event-driven AWS Lambda demo: S3 uploads flow through SQS-backed Lambda stages, with an AI step via Amazon Bedrock and metadata stored in DynamoDB.
Infrastructure as code (SAM/CDK) — deploy with a single command; usage and architecture docs coming soon.

## Credits

Receipt extraction uses [receipt-ocr](https://github.com/bhimrazy/receipt-ocr) v0.4.0 by Bhimraj Yadav (MIT), vendored in `lambdas/process_receipt/receipt_ocr/` with its original license. Architecture is inspired by [aws-samples/sample-ai-receipt-processing-methods](https://github.com/aws-samples/sample-ai-receipt-processing-methods).