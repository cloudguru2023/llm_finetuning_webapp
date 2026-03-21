# System Architecture

This document outlines the end-to-end architecture of the LLM Fine-tuning Web Application, from data generation to deployment.

## Architecture Diagram

```mermaid
graph TD
    %% Data Generation Phase
    subgraph DataGeneration [Data Generation]
        CG(ChatGPT) -->|JSON/CSV| SD(Synthetic Data)
    end

    %% Model Finetuning Phase
    subgraph ModelFinetuning [Model Finetuning Azure Foundry]
        BM(Base GPT-4o Model) -->|Update| FM(Finetuned Custom Model)
    end

    SD -->|Training Data| ModelFinetuning

    %% Intermediate API
    API((API Endpoint))
    ModelFinetuning --> API

    %% Application Development and CI/CD Phase
    subgraph AppDev [Application Development]
        AG(Antigravity Vibecoding) -->|Generates| RWA(React Web App)
        
        %% API Communication
        RWA -->|API| API
        API -->|API Result| RWA
        
        %% Version Control & CI/CD
        RWA -->|Source Code| GH(GitHub Repository)
        GH --> PIPELINE[CI/CD Pipeline AWS CodePipeline]
        
        subgraph CI[AWS CodePipeline]
            PIPELINE --> Build --> Test --> Deploy
        end
        
        %% Hosting & Deployment
        Deploy --> S3(AWS S3 Bucket Static Hosting)
        S3 --> DA(Deployed Application)
    end
```

## Workflows

### 1. Data Generation & Model Finetuning
- **Synthetic Data Generation**: ChatGPT is used to generate custom, structured synthetic data (in `JSON/CSV` format) tailored for the application's use case.
- **Model Storage & Tuning**: The base GPT-4o model is fine-tuned using the synthetic data on **Azure Foundry**, creating a highly specialized `Finetuned Custom Model`.

### 2. Application Backend Interface
- **API Endpoint**: The trained model exposes a secure API endpoint that acts as a bridge for the frontend application to send prompts and receive AI-generated completions.

### 3. Frontend Application Development
- **Antigravity (Vibecoding)**: AI-assisted development tools are used to actively construct and maintain the **React Web App**.
- **React Frontend**: A modern, static single-page application built with React and Vite. It asynchronously connects to the Azure API Endpoint to provide users with direct access to the finetuned model.

### 4. CI/CD & Cloud Hosting
- **Version Control**: The React frontend source code is synchronized with a **GitHub Repository**.
- **CI/CD Pipeline**: Commits to the repository automatically trigger **AWS CodePipeline**. The pipeline runs through sequential phases:
  - **Build**: Compiles the React application into static assets.
  - **Test**: Validates the build.
  - **Deploy**: Publishes the artifacts automatically.
- **Hosting**: The final deployment lands in an **AWS S3 Bucket** configured for static website hosting, delivering the live **Deployed Application** directly to end-users.
