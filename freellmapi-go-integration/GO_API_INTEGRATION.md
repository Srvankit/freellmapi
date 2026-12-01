# Go API Integration Guide

This guide explains how to integrate Go applications with FreeLLMAPI using its OpenAI-compatible REST API.

## 1. Introduction

FreeLLMAPI provides a unified API endpoint that allows developers to access multiple Large Language Model (LLM) providers through a single interface.

Go developers can use the standard `net/http` package to communicate with the API without installing additional dependencies.

## 2. Prerequisites

Before getting started, ensure you have:

- Go 1.20 or later installed.
- A running FreeLLMAPI instance.
- At least one configured LLM provider.
- A valid FreeLLMAPI unified API key.

## 3. API Configuration

| Configuration | Value |
|---|---|
| Base URL | `http://localhost:3001/v1` |
| Endpoint | `/chat/completions` |
| HTTP Method | POST |
| Content-Type | application/json |
| Authentication | Bearer Token |

Full endpoint:

`http://localhost:3001/v1/chat/completions`

The default URL assumes FreeLLMAPI is running locally on port 3001. Use the appropriate host and port for your deployment.

## 4. Configure API Key

Set your API key as an environment variable.

**Windows PowerShell:**

```powershell
$env:FREELLMAPI_API_KEY = "your-unified-api-key"
```

**Linux / macOS:**

```bash
export FREELLMAPI_API_KEY="your-unified-api-key"
```

Never hard-code your API key in source code.

## 5. Go Implementation

Create a Go project:

```bash
mkdir freellmapi-go-example
cd freellmapi-go-example
go mod init example.com/freellmapi-go-example
```

Create a file named `main.go`.

### Complete Example

```go
package main

import (
	"bytes"
	"encoding/json"
	"fmt"
	"io"
	"net/http"
	"os"
	"time"
)

const endpoint = "http://localhost:3001/v1/chat/completions"

type ChatRequest struct {
	Model    string        `json:"model"`
	Messages []ChatMessage `json:"messages"`
}

type ChatMessage struct {
	Role    string `json:"role"`
	Content string `json:"content"`
}

type ChatResponse struct {
	Choices []struct {
		Message ChatMessage `json:"message"`
	} `json:"choices"`
}

func main() {
	apiKey := os.Getenv("FREELLMAPI_API_KEY")

	if apiKey == "" {
		fmt.Fprintln(os.Stderr, "API key is missing")
		os.Exit(1)
	}

	payload := ChatRequest{
		Model: "auto",
		Messages: []ChatMessage{
			{
				Role:    "user",
				Content: "Hello! Introduce yourself briefly.",
			},
		},
	}

	body, err := json.Marshal(payload)
	if err != nil {
		fmt.Fprintln(os.Stderr, "Request encoding error:", err)
		os.Exit(1)
	}

	req, err := http.NewRequest(
		http.MethodPost,
		endpoint,
		bytes.NewReader(body),
	)

	if err != nil {
		fmt.Fprintln(os.Stderr, "Request creation error:", err)
		os.Exit(1)
	}

	req.Header.Set("Authorization", "Bearer "+apiKey)
	req.Header.Set("Content-Type", "application/json")

	client := &http.Client{
		Timeout: 60 * time.Second,
	}

	resp, err := client.Do(req)

	if err != nil {
		fmt.Fprintln(os.Stderr, "API request failed:", err)
		os.Exit(1)
	}

	defer resp.Body.Close()

	if resp.StatusCode < 200 || resp.StatusCode >= 300 {
		responseBody, _ := io.ReadAll(
			io.LimitReader(resp.Body, 1<<20),
		)

		fmt.Fprintf(
			os.Stderr,
			"API error: %s - %s\n",
			resp.Status,
			string(responseBody),
		)

		os.Exit(1)
	}

	var result ChatResponse

	if err := json.NewDecoder(resp.Body).Decode(&result); err != nil {
		fmt.Fprintln(os.Stderr, "Response decoding error:", err)
		os.Exit(1)
	}

	if len(result.Choices) == 0 {
		fmt.Fprintln(os.Stderr, "No response choices received")
		os.Exit(1)
	}

	fmt.Println("AI Response:")
	fmt.Println(result.Choices[0].Message.Content)
}
```

## 6. Run the Application

Execute the following command:

```bash
go run .
```

If the configuration is correct, the application will send a request to FreeLLMAPI and display the AI-generated response.

## 7. Troubleshooting

| Error | Possible Solution |
|---|---|
| Connection refused | Check whether FreeLLMAPI is running. |
| 401 Unauthorized | Verify your unified API key. |
| Model unavailable | Check provider configuration and model availability. |
| Request timeout | Check network connectivity and provider status. |
| Invalid response | Verify the API endpoint and response format. |

## 8. Security Best Practices

- Store API keys in environment variables.
- Never commit API keys to GitHub.
- Avoid exposing credentials in frontend applications.
- Use HTTPS for production deployments.
- Configure appropriate request timeouts.

## 9. Additional Resources

- FreeLLMAPI Repository: https://github.com/Srvankit/freellmapi
- REST API Documentation: https://github.com/Srvankit/freellmapi/blob/main/docs/en/api/01-rest-api.md
- Agent Client Documentation: https://github.com/Srvankit/freellmapi/blob/main/docs/en/clients/01-agent-clients.md

---

**Contribution:** Go API Integration Documentation  
**Project:** FreeLLMAPI