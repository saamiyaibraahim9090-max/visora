# VISORA — Dataset and AI Data Specification

## 1. Purpose

This document defines the proposed image dataset, metadata schema, catalog size, image-to-product mapping, cleaning workflow, access and license checks, and independent evaluation data.

## 2. Dataset selection

The assignment identifies a **Fashion Product Images dataset** as a resource for preparation. The team must verify the exact dataset source and version before adoption.

### Dataset verification checklist

- Record the exact dataset name and source URL.
- Confirm that the team can access and download the data.
- Read and record the applicable license and usage restrictions.
- Confirm whether images may be used in the project demonstration.
- Confirm that product metadata and image files are available.
- Confirm that each image can be mapped to a stable product ID.
- Record the dataset version or download date.

**Status:** source, access and license are to be verified by the team. Do not assume permission from the dataset name alone.

## 3. Catalog size and category

- Target catalog: **2,000–5,000 fashion images**.
- A smaller sample is permitted for early experiments.
- Select one initial category to keep the MVP manageable.
- **Footwear is the proposed first category**, subject to team agreement.

## 4. Proposed metadata schema

| Field | Type | Description | Required |
|---|---|---|---|
| `product_id` | String | Stable unique product identifier | Yes |
| `product_name` | String | Display name of the product | Yes |
| `category` | String | Product category, e.g. footwear | Yes |
| `image_path` | String | Relative path to the product image | Yes |

The final schema must be aligned with the actual fields available in the selected dataset. If a field is absent, document how it will be derived or mapped; do not invent source metadata.

## 5. Image-to-product ID mapping

Each catalog image must be associated with the correct product ID.

The mapping must preserve the relationship:

`embedding row → product_id → metadata record → image file`

Validation checks:

- Product IDs are present and stable.
- Each indexed image maps to the intended product.
- Metadata references an existing image path.
- Every saved embedding row has a corresponding product ID.
- Duplicate or ambiguous records are identified and handled consistently.

## 6. Data cleaning and preparation

Proposed workflow:

1. Inspect the downloaded dataset structure and metadata.
2. Select records from the agreed initial category.
3. Check that image files exist.
4. Attempt to open each image and identify unreadable or corrupt files.
5. Check for missing product IDs, names, categories or paths.
6. Identify duplicate records or repeated image files.
7. Exclude invalid records from indexing and record the reason.
8. Apply the same model-specific preprocessing to all valid catalog images.
9. Generate embeddings and preserve product ID alignment.
10. Save a record of the dataset version and preprocessing configuration.

## 7. Model input and embeddings

- Model: ImageNet-pretrained ResNet50.
- Framework: PyTorch and torchvision.
- Use the selected pretrained weights' corresponding preprocessing transforms.
- Remove the final classifier layer for feature extraction.
- Use evaluation mode and disable gradient calculations.
- Expected feature dimension: 2,048.
- Normalize vectors before cosine-similarity ranking.

The same model weights and preprocessing must be used for catalog images and customer query images.

## 8. Storage artifacts

| Artifact | Purpose |
|---|---|
| `metadata.csv` | Product metadata. |
| `images/` | Catalog image files. |
| `embeddings.npy` | Matrix of saved catalog feature vectors. |
| Product ID mapping | Links each embedding row to its product record. |
| Dataset notes | Source, version, access/license status and cleaning notes. |

## 9. Independent evaluation queries

Prepare **at least 30 independent test queries**. These should be separate query images used to evaluate retrieval, rather than simply reusing the catalog-indexing records without a defined test protocol.

For each query, record:

- Query ID.
- Query image reference.
- Expected relevant product IDs, where known.
- Relevance definition or annotation method.
- Returned top-10 product IDs.
- Evaluation notes.

Define relevance before calculating metrics. For example, the team may agree that a result is relevant when it belongs to the same product category and has the agreed visual characteristics. The final relevance definition must be documented by the team.

### Metrics

- **Precision@5:** relevant results among the first five divided by five.
- **Recall@10:** relevant results among the first ten divided by the total known relevant catalog items for that query. Use only when relevance is exhaustively known.
- **Latency:** measure and report the search time with hardware and test conditions.

## 10. Open data decisions

- Exact dataset source and version: **To Be Verified**.
- Access and download status: **To Be Verified**.
- License and permitted use: **To Be Verified**.
- Final initial category: **Team Decision**.
- Final catalog sample size: **Team Decision within the assignment's 2,000–5,000 target**.
- Relevance annotation method: **Team Decision**.
