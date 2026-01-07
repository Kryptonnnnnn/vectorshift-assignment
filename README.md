# VectorShift Frontend Technical Assessment

This project implements a node-based pipeline editor with dynamic nodes, styled UI, and backend validation.  
The solution covers all four parts of the VectorShift technical assessment.

---

## 🚀 Features Implemented

### ✅ Part 1: Node Abstraction
- Introduced a reusable `BaseNode` component
- Centralized layout, styling, and handle logic
- Enables rapid creation of new node types
- Existing nodes refactored without breaking behavior

### ✅ Part 2: Styling
- Clean, modern dark UI inspired by node-based editors
- Consistent spacing, borders, shadows, and typography
- Improved canvas contrast and usability

### ✅ Part 3: Text Node Logic
- Auto-resizing textarea for better UX
- Supports dynamic variables using `{{variable}}` syntax
- Each variable creates a dynamic input handle
- Handles update automatically when variables change
- Valid JavaScript identifiers only

### ✅ Part 4: Backend Integration
- Frontend submits pipeline (nodes + edges) to FastAPI backend
- Backend computes:
  - Number of nodes
  - Number of edges
  - Whether the pipeline is a DAG
- DAG validation implemented using Kahn’s Algorithm
- Result displayed to the user via alert

---

## 🧱 Tech Stack

### Frontend
- React
- React Flow
- Zustand (state management)

### Backend
- FastAPI
- Python
- CORS middleware enabled for frontend communication

---

## 🖥️ How to Run the Project

### 1️⃣ Frontend

```bash
cd frontend
npm install
npm start
