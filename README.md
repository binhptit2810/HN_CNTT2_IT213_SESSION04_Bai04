# Session04_Bai04

## Bài 4: Xây dựng API Stream WebFlux với Dynamic ChatOptions

## 1. Mục tiêu

- Xây dựng API SSE
- Sử dụng Spring WebFlux
- Streaming response từ LLM
- Dynamic temperature
- Dynamic maxTokens
- X-Accel-Buffering: no

## 2. Công nghệ

- Java 17
- Spring Boot 4.1.0
- Spring AI 2.0.0
- Spring WebFlux
- OpenRouter
- Gemini 2.5 Flash

## 3. API

GET /api/v1/incident/stream

Parameters:

- rawMessage
- temp
- maxTokens

## 4. Ví dụ

/api/v1/incident/stream?rawMessage=...&temp=0.5&maxTokens=1000

## 5. WebFlux vs Web MVC

[Phần phân tích]

## 6. Minh chứng chạy thực tế

[Dán log console thật]

## 7. Kết quả

API có khả năng stream phản hồi AI
theo thời gian thực thông qua SSE.