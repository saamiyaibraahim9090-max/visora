# VISORA — AI Visual Shopping Intelligence System

> **Project specification package | Somast Project Mentorship | 5 December 2026**

VISORA is an AI-powered visual product search MVP for fashion items. A customer uploads a product photograph, and the system retrieves the **top 10 visually similar catalog products**, displaying each product's name, image, and similarity score.

## 1. Problem

Customers may see a fashion item in a photograph but may not know its product name or the right search terms. Text-based search can be difficult when the customer cannot describe the item accurately.

## 2. Proposed solution

VISORA uses a pretrained computer-vision model to extract image features and compare a customer query image with pre-indexed catalog images. It ranks catalog items using cosine similarity.

## 3. MVP scope

- Start with one fashion category; **footwear is the proposed initial category**.
- Target catalog: 2,000–5,000 images. A smaller sample may be used for early experiments.
- Accept and validate a customer image upload.
- Apply consistent image preprocessing.
- Extract features with ImageNet-pretrained ResNet50.
- Compare normalized feature vectors using cosine similarity.
- Display the top 10 results with product names, images, and similarity scores.

### Out of scope for this MVP

- Training a model from scratch or fine-tuning.
- User accounts and authentication.
- Shopping carts and payments.
- Complex backend services.

## 4. Technology overview

| Area | Proposed technology |
|---|---|
| Programming and data | Python, Pandas, NumPy |
| Image preparation | Pillow, torchvision transforms |
| AI inference | PyTorch, torchvision ResNet50 |
| Similarity ranking | Cosine similarity using NumPy or scikit-learn |
| Storage | CSV metadata, image files, `embeddings.npy`, product ID mapping |
| User interface | Streamlit |
| Experimentation | Jupyter Notebook / Google Colab |
| Collaboration | Git and GitHub |

## 5. Repository structure

```text
VISORA/
├── README.md
├── spec.md
├── plan.md
├── data.md
└── tasks.md
```

This repository initially contains specifications only. Application code is not part of today's assignment.

## 6. Specification documents

- [`spec.md`](spec.md) — problem, users, user stories, scope, requirements and acceptance criteria.
- [`plan.md`](plan.md) — architecture, technology decisions, AI workflow, testing and risks.
- [`data.md`](data.md) — dataset source, schema, preparation, mapping, licensing checks and evaluation queries.
- [`tasks.md`](tasks.md) — work items, owners, dependencies and estimated effort.

## 7. Development approach

The team will use **Spec-Driven Development (SDD)**:

1. Agree on the product problem and MVP boundaries.
2. Review and approve the requirements.
3. Review the architecture, data and AI decisions.
4. Assign implementation tasks after specification review.
5. Begin coding only after mentor review and team agreement.

## 8. Important assumptions and items to verify

- The initial category is proposed to be footwear; the team must confirm it.
- The Fashion Product Images dataset is a suggested resource in the assignment. The team must verify access, image availability, metadata mapping and license before selecting it.
- Performance figures are targets to be proposed and measured on the chosen hardware, not proven results.
- Similarity scores are ranking signals, **not probabilities**.

## 9. Submission

Submit the shared GitHub repository link and specification documents to the team group by **12:00 AM EAT (midnight), 6 December 2026**. The assignment requires specification and structure only; no coding is required today.
