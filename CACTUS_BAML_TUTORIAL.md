# On-Device Structured LLM Output: Cactus + BAML

Run an LLM **on the iPhone itself** with [swift-cactus](https://github.com/mhayes853/swift-cactus), expose it as a local OpenAI-compatible API, and use BAML's generated Swift client to guarantee typed, structured responses. No cloud, no API keys, fully offline.

```
┌─────────────────────────────────────────────┐
│                 iOS App                     │
│                                             │
│  ┌────────────┐   HTTP     ┌─────────────┐ │
│  │   BAML     │──────────▶│ CactusServer │ │
│  │  generated │ localhost  │             │ │
│  │   client   │◀──────────│  /v1/chat/  │ │
│  │            │   JSON     │ completions │ │
│  └────────────┘            └──────┬──────┘ │
│       │                           │        │
│  TextAnalysis                .gguf model   │
│  (typed struct)              (bundled)     │
└─────────────────────────────────────────────┘
```

**What you get:** Call `AnalyzeText(text:)` → get a typed `TextAnalysis` struct with title, summary, themes, sentiment, key points — all validated by BAML, running entirely on-device.

---

## Prerequisites

- Xcode 15+, iOS 17+ physical device
- [Rust toolchain](https://rustup.rs) installed (for building the BAML CLI)

---

## Step 1 — Build the BAML CLI

The Swift support lives in the `swift` branch of [ATX24/baml-tvg](https://github.com/ATX24/baml-tvg). There are no pre-built binaries yet — build from source:

```bash
git clone https://github.com/ATX24/baml-tvg.git
cd baml-tvg
git checkout swift

cd engine
cargo build --release -p baml-cli
```

Then put it on your PATH:

```bash
sudo cp target/release/baml-cli /usr/local/bin/baml-cli
baml-cli --version
```

---

## Step 2 — BAML Schema

Create `baml_src/` in your project root.

### `baml_src/clients.baml`

```baml
client<llm> CactusLocal {
  provider openai
  options {
    base_url "http://127.0.0.1:8085/v1"
    api_key  "local"
    model    "cactus"
  }
}
```

### `baml_src/functions.baml`

```baml
generator target {
    output_type "swift"
    output_dir "../"
    version "0.219.0"
}

enum Sentiment {
  Positive
  Negative
  Neutral
  Mixed
}

class TextAnalysis {
  title      string    @description("short title, max 10 words")
  summary    string    @description("2-3 sentence summary")
  themes     string[]  @description("3-5 topic tags")
  sentiment  Sentiment
  key_points string[]  @description("3-5 short bullet takeaways")
}

function AnalyzeText(text: string) -> TextAnalysis {
  client CactusLocal
  prompt #"
    Analyze the following text and extract key information.

    Text: {{ text }}

    {{ ctx.output_format }}
  "#
}
```

Generate the client:

```bash
baml-cli generate
```

This writes `baml_client/` — add all 5 files to Xcode.

---

## Step 3 — Add Dependencies

File → Add Package Dependencies in Xcode, add all three:

1. **BamlSwift** — `https://github.com/ATX24/baml-swift-prototype.git` (v0.1.1+)
2. **Cactus** — `https://github.com/mhayes853/swift-cactus` (v2.0.0+)
3. **Swifter** — `https://github.com/httpswift/swifter` (v1.5.0+)

No model file to bundle — `swift-cactus` downloads it automatically on first launch.

---

## Step 4 — Local Server (`CactusServer.swift`)

Swifter runs a local HTTP server. Cactus handles inference. This file bridges them:

```swift
import Foundation
import Cactus
import Swifter

final class CactusServer {
    private var session: CactusAgentSession?
    private let server = HttpServer()

    func start(model: CactusModel.PlatformDownloadRequest = .qwen3_0_6b(), port: UInt16 = 8085) async throws {
        let url = try await CactusModelsDirectory.shared.modelURL(for: model)
        session = try CactusAgentSession(from: url) { "Return structured JSON only." }

        server["/v1/chat/completions"] = { [weak self] req in
            guard let self, let session = self.session else { return .internalServerError }
            let body = Data(req.body)
            guard let json = try? JSONSerialization.jsonObject(with: body) as? [String: Any],
                  let msgs = json["messages"] as? [[String: Any]] else { return .badRequest(nil) }

            let content = msgs.compactMap { msg -> String? in
                if let s = msg["content"] as? String { return s }
                if let parts = msg["content"] as? [[String: Any]] {
                    return parts.compactMap { $0["text"] as? String }.joined()
                }
                return nil
            }.joined(separator: "\n")

            let sem = DispatchSemaphore(value: 0)
            var output = ""
            Task {
                output = (try? await session.respond(to: CactusUserMessage { content }))?.output ?? "{}"
                sem.signal()
            }
            sem.wait()

            let resp: [String: Any] = [
                "id": "cactus-\(UUID().uuidString.prefix(8))", "model": "cactus", "object": "chat.completion",
                "choices": [["index": 0, "message": ["role": "assistant", "content": output], "finish_reason": "stop"]]
            ]
            guard let data = try? JSONSerialization.data(withJSONObject: resp) else { return .internalServerError }
            return .raw(200, "OK", ["Content-Type": "application/json"]) { try $0.write(data) }
        }

        try server.start(port, forceIPv4: true)
    }
}
```

---

## Step 5 — App (`App.swift` + `ContentView.swift`)

### `App.swift`

```swift
import SwiftUI

@main
struct MyApp: App {
    @State private var server = CactusServer()
    @State private var ready = false

    var body: some Scene {
        WindowGroup {
            if ready { ContentView() }
            else {
                ProgressView("Loading model…").task {
                    try? await server.start()
                    ready = true
                }
            }
        }
    }
}
```

### `ContentView.swift`

```swift
import SwiftUI

struct ContentView: View {
    @State private var input = ""
    @State private var result: TextAnalysis?
    @State private var loading = false
    @State private var error: String?

    var body: some View {
        VStack(spacing: 16) {
            TextField("Enter text…", text: $input, axis: .vertical)
                .lineLimit(3...6)
                .textFieldStyle(.roundedBorder)

            Button("Analyze") { Task { await analyze() } }
                .disabled(input.isEmpty || loading)

            if loading { ProgressView() }
            if let r = result {
                Text(r.title).font(.headline)
                Text(r.summary).foregroundStyle(.secondary)
                Text("Sentiment: \(r.sentiment.rawValue)")
            }
            if let e = error { Text(e).foregroundStyle(.red) }
            Spacer()
        }
        .padding()
        .navigationTitle("Cactus + BAML")
    }

    func analyze() async {
        loading = true; result = nil; error = nil
        do { result = try await AnalyzeText(text: input) }
        catch { self.error = error.localizedDescription }
        loading = false
    }
}
```

---

## Run

1. **Cmd+R** on a physical iPhone or simulator
2. First launch downloads the model (~400 MB, cached after)
3. Type text → tap **Analyze** → structured `TextAnalysis` returned

---

## Project Structure

```
MyApp/
├── baml_src/
│   ├── clients.baml
│   └── functions.baml
├── baml_client/          ← generated
├── CactusServer.swift    ← ~45 lines
├── App.swift
└── ContentView.swift
```

**~80 lines of custom code.** Everything else is generated or from packages.
