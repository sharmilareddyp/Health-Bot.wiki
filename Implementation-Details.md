[Home](Home) | [Cloud Deployment](Cloud-Deployment)

# Implementation Details

## NLP Processing Flow
1. User input is captured (text or voice)
2. Text is tokenized and lemmatized
3. Bag-of-words representation is created
4. Neural network predicts the intent
5. Response is selected from the knowledge base
6. Links are processed if present
7. Response is delivered (text and optional voice)

## Knowledge Base Structure
The system uses a JSON-based knowledge structure with:
- Intent tags (e.g., "Cuts", "Fracture", "Cough")
- Pattern phrases for training
- Response options for each intent
- Context settings for complex interactions

## Speech Processing
- Client-side speech recognition using WebkitSpeechRecognition
- Server-side text-to-speech using pyttsx3
- Client-side speech synthesis fallback using SpeechSynthesisUtterance
