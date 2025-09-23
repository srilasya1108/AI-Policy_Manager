# AI Policy Manager

## Project Overview
**AI Policy Manager** is a Python-based RESTful API designed to help organizations efficiently manage internal policies. It provides a centralized platform for **CRUD operations** on various policy types, including Leave Policies, HR Policies, IT Policies, and Customer Policies. The system also integrates a **chat-based assistant** powered by **Gemini embeddings** and **ChromaDB**, allowing intelligent search and retrieval of policies via natural language queries.  

---

## Features

### CRUD Operations
- **Create**: Add new policies with details such as name, type, description, effective date, and documents.  
- **Read**: Retrieve individual or all policies with filtering options (by type or date).  
- **Update**: Modify existing policies, including content updates and document replacements.  
- **Delete**: Remove outdated or obsolete policies.  
- **Validation & Security**: Robust data validation, error handling, and secure access to endpoints.  

### Policy Listing
- Display all policies with metadata and links to download associated documents.  

### Chat Assistant
- **Natural Language Queries**: Search policies using user prompts.  
- **Vector DB Integration**: Uses **ChromaDB** to store embeddings generated from policy documents.  
- **Gemini Embeddings**: Generates embeddings for uploaded PDF/DOC files for intelligent retrieval.  
- **Business Logic Layer**:  
  - PDF chunking and embedding generation.  
  - Metadata association with policy IDs.  
  - Context-aware fetching of policy information.  

---

## Architecture

Frontend (Vue.js)
│
▼
Backend (FastAPI) ──> Policy CRUD
│
├─► Policy Assistant Layer (Chat)
│ ├─ Vector DB (ChromaDB)
│ └─ LLM Layer (Gemini-2.5-flash)
│
Database


---

## API Endpoints

### Policy Management
- `POST /policies` – Add a new policy  
- `GET /policies` – Retrieve all policies  
- `GET /policies/{id}` – Retrieve a single policy by ID  
- `PUT /policies/{id}` – Update an existing policy  
- `DELETE /policies/{id}` – Delete a policy  

### Policy Assistant
- `POST /assistant/get-policy` – Search for policies using natural language queries  

---

## Usage

- Use **Postman** or a browser to test CRUD endpoints.  
- Upload PDF/DOC policy files via the assistant endpoint to generate embeddings and store them in **ChromaDB**.  
- Ask queries in natural language to retrieve policy information via the chat assistant.  

---

## Technologies Used

- **Backend**: Python, FastAPI  
- **Frontend**: Vue.js  
- **Database**: PostgreSQL/MySQL, ChromaDB  
- **AI/ML**: Gemini embeddings, LLM integration  
- **Tools**: Postman, VS Code  

---

## Future Enhancements

- Role-based access control for policies.  
- Support for multi-language policy documents.  
- Advanced analytics and reporting for policy usage.  

