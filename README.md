
# Project 1: Prompt Playground (Java + IntelliJ + Ollama)

## Overview
This project builds a **console-based ChatGPT-like application** using:
- **Java**
- **Ollama (local LLM, no billing)**
- **HTTP + JSON**
- **Prompt engineering concepts**

You can:
- Chat with a local AI model
- Change system instructions (AI behavior)
- Adjust creativity using temperature
- Reset conversation memory

This project is designed for **absolute beginners** and can be rebuilt later using this README alone.

---

## Key Concepts (Beginner Friendly)

### 1. Ollama (Local AI Server)
Ollama runs AI models **locally on your machine** and exposes an API localhost.


`localhost` = your own computer  
No internet billing, no OpenAI account needed.

---

### 2. HTTP Request / Response
Your Java program:
- Sends a **POST request** to Ollama
- Includes a JSON body (prompt + options)
- Receives a JSON response (AI output)

This is how **real AI APIs** work.

---

### 3. JSON
JSON is a structured data format:

```json
{
  "role": "user",
  "content": "Say hello"
}

Used to send prompts and read responses.

4. Chat Roles

system → rules/personality of AI

user → your input

assistant → AI reply

5. Conversation Memory

AI models do not remember automatically.

To simulate memory:

Store all messages in a list

Send the full list on every request

6. Temperature (Creativity)

0.0 → deterministic / stable

1.0+ → more creative / varied

Requirements

Java JDK 17+

IntelliJ IDEA

Maven

Windows

8GB RAM or more

Step 1: Install and Verify Ollama
Install Ollama

Install Ollama from its official website.

Verify installation

Open Command Prompt and run:

ollama --version

Step 2: Download a Lightweight Model (8GB RAM)

Recommended:

ollama pull phi3:mini


Alternative:

ollama pull gemma:2b

Step 3: Test Model in Terminal
ollama run phi3:mini


Type:

Say hello


If it replies, Ollama is working.

Step 4: Test Ollama Chat API
curl http://localhost:11434/api/chat -d "{\"model\":\"phi3:mini\",\"messages\":[{\"role\":\"user\",\"content\":\"Say hello\"}],\"stream\":false}"


You should receive JSON with:

"content":"Hello! How can I help you today?"

Step 5: Create Java Project (IntelliJ)
Create Maven Project

New Project → Maven

Java 17 or higher

Step 6: Add JSON Dependency (pom.xml)
<dependency>
  <groupId>com.fasterxml.jackson.core</groupId>
  <artifactId>jackson-databind</artifactId>
  <version>2.18.2</version>
</dependency>


Reload Maven.

Step 7: Project Code (Main.java)

📁 Path:

src/main/java/org/example/Main.java

package org.example;

// Jackson for JSON parsing and creation
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;

// Read console input
import java.io.BufferedReader;
import java.io.InputStreamReader;

// HTTP client for API calls
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;

// Conversation memory
import java.util.ArrayList;
import java.util.List;

public class Main {

    private static final String OLLAMA_CHAT_URL = "http://localhost:11434/api/chat";
    private static final String MODEL = "phi3:mini";

    public static void main(String[] args) throws Exception {

        ObjectMapper mapper = new ObjectMapper();
        HttpClient http = HttpClient.newHttpClient();

        // System instruction (AI behavior)
        String system = "You are a patient AI tutor. Explain concepts simply.";

        // Creativity level
        double temperature = 0.3;

        // Conversation memory
        List<Message> messages = new ArrayList<>();
        messages.add(new Message("system", system));

        System.out.println("=== Prompt Playground (type /help) ===");

        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));

        while (true) {
            System.out.print("\nYou> ");
            String userInput = br.readLine();
            if (userInput == null) break;

            if (userInput.equalsIgnoreCase("/exit")) break;

            if (userInput.equalsIgnoreCase("/help")) {
                System.out.println("""
Commands:
  /help
  /exit
  /system <text>
  /temp <0.0-1.5>
  /reset
""");
                continue;
            }

            if (userInput.startsWith("/system ")) {
                system = userInput.substring(8).trim();
                messages.clear();
                messages.add(new Message("system", system));
                System.out.println("System updated.");
                continue;
            }

            if (userInput.startsWith("/temp ")) {
                temperature = Double.parseDouble(userInput.substring(6).trim());
                System.out.println("Temperature set to " + temperature);
                continue;
            }

            if (userInput.equalsIgnoreCase("/reset")) {
                messages.clear();
                messages.add(new Message("system", system));
                System.out.println("Conversation reset.");
                continue;
            }

            // Add user message
            messages.add(new Message("user", userInput));

            String requestJson = buildRequest(mapper, messages, temperature);

            HttpRequest req = HttpRequest.newBuilder()
                    .uri(URI.create(OLLAMA_CHAT_URL))
                    .header("Content-Type", "application/json")
                    .POST(HttpRequest.BodyPublishers.ofString(requestJson))
                    .build();

            HttpResponse<String> res = http.send(req, HttpResponse.BodyHandlers.ofString());

            JsonNode root = mapper.readTree(res.body());
            String assistant = root.path("message").path("content").asText();

            messages.add(new Message("assistant", assistant));
            System.out.println("\nAI> " + assistant);
        }

        System.out.println("\nBye!");
    }

    private static String buildRequest(ObjectMapper mapper, List<Message> messages, double temperature) throws Exception {
        var root = mapper.createObjectNode();
        root.put("model", MODEL);
        root.put("stream", false);

        var arr = mapper.createArrayNode();
        for (Message m : messages) {
            var obj = mapper.createObjectNode();
            obj.put("role", m.role);
            obj.put("content", m.content);
            arr.add(obj);
        }
        root.set("messages", arr);

        var options = mapper.createObjectNode();
        options.put("temperature", temperature);
        root.set("options", options);

        return mapper.writeValueAsString(root);
    }

    static class Message {
        String role;
        String content;
        Message(String role, String content) {
            this.role = role;
            this.content = content;
        }
    }
}

Step 8: Run the Project

Ensure Ollama is running

Available Commands
/help        show commands
/system      change AI behavior
/temp        change creativity
/reset       clear memory
/exit        quit

