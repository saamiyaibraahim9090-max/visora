# VISORA — System Plan and Technical Design

## 1. Purpose

This document describes the proposed system architecture, technology decisions, data flow, AI inference approach, testing strategy and project risks for the VISORA MVP.

## 2. High-level architecture

VISORA has two pipelines that share the same pretrained model and preprocessing policy.

### 2.1 Offline pipeline — catalog indexing

```mermaid
flowchart LR
    A[Product catalog: images + metadata] --> B[Validate and preprocess images]
    B --> C[ResNet50 feature extractor]
    C --> D[Normalize feature vectors]
    D --> E[Save embeddings.npy]
    A --> F[Save product metadata and IDs]
    E --> G[(Indexed catalog artifacts)]
    F --> G
```

**Purpose:** prepare the catalog before customers search.

1. Load catalog image files and metadata.
2. Validate that images are present and readable.
3. Apply the agreed preprocessing transforms.
4. Load the pretrained ResNet50 feature extractor in evaluation mode.
5. Extract a 2,048-dimensional feature vector for each valid catalog image.
6. Normalize vectors for cosine-similarity comparison.
7. Save vectors, product IDs and metadata mapping as catalog artifacts.

### 2.2 Online pipeline — customer search

```mermaid
flowchart LR
    A[Customer image upload] --> B[Validate upload]
    B --> C[Apply same preprocessing]
    C --> D[ResNet50 feature extractor]
    D --> E[Normalize query vector]
    E --> F[Cosine similarity against saved catalog vectors]
    F --> G[Sort and select top 10]
    G --> H[Display names, images and scores]
```

**Purpose:** retrieve visually similar catalog products for each customer query.

1. Receive and validate the uploaded image.
2. Apply the same model-specific preprocessing used for catalog images.
3. Run inference with the loaded ResNet50 feature extractor.
4. Normalize the query vector.
5. Compare it with the saved normalized catalog vectors.
6. Rank products by cosine similarity.
7. Map the highest-ranked product IDs to metadata and image files.
8. Display up to 10 results.

## 3. Model lifecycle and shared artifacts

- The pretrained ResNet50 weights are loaded for inference by the application/runtime.
- The catalog-indexing process uses the feature extractor to create saved catalog embeddings.
- The customer-search process uses the same model architecture, weights and preprocessing configuration to create the query embedding.
- The saved catalog vectors and product ID mapping are shared artifacts between offline indexing and online search.
- When new catalog items are added, those items must be validated, preprocessed and passed through the same feature-extraction process. Their new embeddings and IDs are then added to or used to rebuild the catalog index.
- The model's final classification layer is removed for feature extraction.
- The model is set to evaluation mode and gradient calculations are disabled.
- Embedding generation is inference, not model training.

## 4. Technology stack and justification

| Component | Technology | Purpose / justification |
|---|---|---|
| Language | Python | Main language for data preparation and inference workflow. |
| Data handling | Pandas | Load and inspect product metadata. |
| Numerical operations | NumPy | Store and compare feature vectors. |
| Image preparation | Pillow | Open and prepare image files. |
| Model framework | PyTorch | Run pretrained model inference. |
| Model and transforms | torchvision | Provides ResNet50 weights and model-specific image transforms. |
| Similarity search | NumPy or scikit-learn | Calculate cosine similarity and rank vectors. |
| Storage | CSV, image files, `embeddings.npy`, product ID mapping | Simple MVP catalog and embedding storage. |
| Application | Streamlit | Provides image upload, catalog results and error handling UI. |
| Experimentation | Jupyter / Google Colab | Early experiments and workflow validation. |
| Collaboration | Git and GitHub | Version history and shared specification repository. |

## 5. AI model approach

**Selected model:** ImageNet-pretrained ResNet50 using PyTorch and torchvision.

- Use pretrained weights; do not train from scratch for this MVP.
- Remove the final classifier layer and use the network as a feature extractor.
- Set evaluation mode and disable gradients during inference.
- Produce 2,048-dimensional feature vectors.
- Apply the same weight-specific preprocessing to catalog and query images.
- Normalize vectors before cosine-similarity ranking.

### Why ResNet50 is suitable for the MVP

The assignment specifies a pretrained ResNet50 baseline. It provides reusable image features without requiring the team to train or fine-tune a model for the first version. This keeps the MVP focused on image retrieval and ranking.

### Similarity interpretation

Cosine similarity compares the direction of two feature vectors. Higher similarity indicates closer feature representations. A similarity score is **not a probability** and should not be presented as a confidence probability.

## 6. Storage design

| Artifact | Contents |
|---|---|
| `metadata.csv` | Product ID, product name, category and image path. |
| `images/` | Catalog product image files. |
| `embeddings.npy` | Saved catalog feature vectors. |
| `product_ids` mapping | Ordered mapping between each vector row and its product ID. |
| Model configuration record | Model name, weights identifier and preprocessing configuration used to create the index. |

The team must ensure that vector row order and product ID mapping remain aligned.

## 7. Testing strategy

### Functional tests

- Catalog metadata loads.
- Missing and corrupt catalog images are detected.
- Valid JPEG/PNG uploads are accepted according to the final configured policy.
- Unsupported, empty and unreadable uploads are rejected.
- Catalog and query preprocessing configurations match.
- Feature vectors have 2,048 dimensions.
- Every saved embedding maps to the correct product ID.
- Similarity ranking is sorted from highest to lowest.
- The interface displays up to 10 results with correct names, images and scores.
- Missing artifacts and processing failures produce clear messages.

### Retrieval evaluation

- Prepare at least 30 independent query images.
- Define relevance before evaluating.
- Report Precision@5.
- Report Recall@10 only when the relevant set is exhaustively known.
- Measure search latency on the selected hardware and catalog size.
- Document the test setup and results.

## 8. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Dataset access or license is unsuitable | Verify source, access terms and license before adoption. |
| Product IDs do not match images | Validate image-to-product mapping and check sample records. |
| Corrupt or missing images | Detect and report them during indexing; exclude invalid records. |
| Query and catalog preprocessing differ | Reuse one documented model-specific transform configuration. |
| Embeddings and IDs become misaligned | Save and validate the mapping alongside the vectors. |
| Search is slower than expected | Measure latency on target hardware and document catalog size. |
| Similarity results are not relevant enough | Use independent queries and report retrieval metrics. |
| Query images are retained unnecessarily | Process uploads without unnecessary persistent storage. |

## 9. Decisions requiring team or mentor approval

- Confirm footwear as the first category.
- Approve the dataset after access and license verification.
- Confirm image formats and upload-size limit.
- Confirm the hardware and proposed latency target.
- Confirm the relevance criteria for evaluation.
- Approve the architecture before implementation.
