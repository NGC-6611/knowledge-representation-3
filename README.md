# Oncology Screening Knowledge Representation

**Name:** Claire Kimani  
**Student ID:** 671206 
**Course:** Knowledge Base Systems 

---

## 🧠 Knowledge Representation (KR)
Knowledge Representation is the subfield of AI focused on designing formal structures to represent information so that computers can draw conclusions. In this system, information is stored as **Triples** (Subject, Relation, Object).



## 🏥 Project Description
This assignment implements a **Clinical Assistant for Oncology Screening**. It takes patient data (genetic mutations and history) and uses a medical knowledge graph to infer risk levels and recommend specific screening actions (like MRIs).

## 🛠️ Logic & Originality
For this assignment, I have customized the logic to focus on **Cancer Screening**:
- **Facts:** Represented as triples such as `("BRCA1_Mutation", "indicates_risk_for", "Breast_Cancer")`.
- **Rules:** The system uses a multi-step inference rule. It doesn't just link symptoms to illness; it links genetic markers to risk levels, and then risk levels to clinical recommendations.
- **Querying:** I included a query to specifically pull the "Recommended_Action" for the patient.

---

## 📂 Project Structure
- `knowledge_representation.ipynb`: Notebook with triple-based facts, inference, and clinical query.
- `README.md`: Documentation of KR theory and oncology logic.

## 🚀 How to Run
1. Open the repository in VS Code.
2. Run the notebook.
3. The output shows how the system "discovered" that the patient needs an MRI based on their genetic facts.