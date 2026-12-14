# Day 1 – LLM Ecosystem and Fundamentals

## 1. What is an LLM?

A Large Language Model (LLM) is a neural network trained on large-scale text datasets to learn language patterns and generate text by predicting the next token based on preceding context.

Key concepts:
- Tokenization
- Transformer architecture
- Self-attention
- Next-token prediction
- Context window

## 2. Traditional NLP vs LLMs

| Traditional NLP | LLMs |
|---|---|
| Often task-specific | General-purpose language capabilities |
| Feature engineering may be required | Learns representations during training |
| Often requires separate models for different tasks | Can perform multiple tasks through prompting |
| Examples: Naive Bayes, SVM, CRF | Examples: GPT, Llama, Qwen |

## 3. Generative AI

Generative AI refers to AI systems capable of generating new content, such as:
- Text
- Images
- Audio
- Video
- Code

LLMs are a major category of generative AI models focused on language.

## 4. LLM Development Lifecycle

### Pretraining
The model learns general language patterns from large datasets, commonly through next-token prediction.

### Fine-tuning
A pretrained model undergoes additional training on a specific dataset to adapt its behaviour or capabilities.

### Inference
The trained model processes input and generates output using its existing parameters.

Important distinction:
- Training updates model parameters.
- Inference uses existing parameters.

## 5. Open-weight vs Hosted Models

### Open-weight models
- Model weights are available under specified licences.
- Can be deployed on local or cloud infrastructure.
- Provide more control over deployment.

Examples: Llama, Qwen, Gemma.

### Hosted models
- Accessed through a provider's API.
- Infrastructure is managed by the provider.
- Usually charged according to usage or subscription.

Examples: OpenAI API and Groq API.

Note: Open-weight does not automatically mean open-source.

## 6. Model vs API vs SDK

- Model: The trained neural network and its learned parameters.
- API: An interface through which an application communicates with a service.
- Hosted service: Infrastructure that runs a model and exposes its functionality.
- SDK: A programming library that simplifies API communication.

## 7. Hands-on Experience

Provider: Groq

Model: open-weight model accessed through hosted inference.

Implementation:
- Python
- Groq Python SDK
- Google Colab
- Git and GitHub

Completed:
- Configured API access using Colab Secrets.
- Sent an inference request.
- Received a generated response.

## 8. Interview Questions

1. What is an LLM?
2. How is an LLM different from traditional NLP?
3. What is Generative AI?
4. Explain pretraining, fine-tuning and inference.
5. What is the difference between open-weight and hosted models?
6. What is the difference between a model and an API?
7. What is an SDK?

## 9. Key Takeaways

- LLMs are generally based on Transformer architectures.
- Autoregressive LLMs predict subsequent tokens.
- Pretraining establishes general model capabilities.
- Fine-tuning adapts an existing model.
- Inference generates outputs using trained parameters.
- APIs allow applications to access hosted model functionality.