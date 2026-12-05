# VISORA — Product Specification

## 1. Document purpose

This document defines the problem, target users, MVP boundaries, user journey, functional requirements, non-functional requirements and acceptance criteria for the AI Visual Shopping Intelligence System.

## 2. Problem statement

A customer may have a photograph of a fashion product but may not know its name or the correct words to use in a text search. VISORA aims to make product discovery easier by allowing the customer to search with an image and receive visually similar products from a prepared catalog.

## 3. Product objective

Build an MVP that accepts a customer-uploaded product image, compares it with a catalog of fashion images, and displays the top 10 visually similar products with names, images and similarity scores.

## 4. Target users

- **Customer / shopper:** uploads a product image and views visually similar catalog products.
- **Catalog administrator / project team:** prepares product images and metadata and generates the catalog index.

## 5. User journey

1. The customer opens the VISORA application.
2. The customer uploads a product photograph.
3. The system validates the file and checks that it can be opened as an image.
4. The system preprocesses the image using the same preprocessing policy used for catalog images.
5. ResNet50 extracts a feature vector from the query image.
6. The system compares the query vector with saved catalog vectors using cosine similarity.
7. The system ranks the catalog products and selects the top 10.
8. The application displays product names, images and similarity scores.
9. If the upload is invalid or processing fails, the application displays a clear error message.

## 6. MVP boundaries

### Included

- One initial fashion category; footwear is proposed for the first version.
- Catalog of 2,000–5,000 fashion images, with a smaller sample permitted for early experiments.
- Catalog loading and image-to-product ID mapping.
- Image upload and validation.
- Consistent image preprocessing.
- Feature extraction using pretrained ResNet50.
- Saved catalog embeddings.
- Cosine-similarity ranking.
- Top-10 results with product names, images and similarity scores.
- Product details needed to identify each result.
- Clear error handling.

### Excluded

- Training a model from scratch.
- Fine-tuning the pretrained model.
- User accounts or authentication.
- Payments.
- Shopping carts.
- Complex backend services.

## 7. Functional requirements

Each requirement has a testable acceptance criterion.

| ID | Requirement | Acceptance criterion |
|---|---|---|
| FR-01 | Catalog loading | Given a valid catalog metadata file and image directory, the indexing workflow loads the available records and reports missing or unreadable images. |
| FR-02 | Image upload | The customer can select and submit an image through the application interface. |
| FR-03 | Image validation | The system accepts only configured supported image formats and rejects unsupported, empty or unreadable files with a clear message. |
| FR-04 | Image preprocessing | The query image and catalog images are processed using the same model-specific preprocessing transforms. |
| FR-05 | Feature extraction | The inference pipeline produces a 2,048-dimensional feature vector for a valid image using the selected ResNet50 feature extractor. |
| FR-06 | Save catalog embeddings | The catalog indexing workflow saves embeddings and their corresponding product IDs so that each vector can be mapped back to a product. |
| FR-07 | Similarity ranking | For a valid query vector, the system computes cosine similarity against catalog vectors and sorts results from highest to lowest similarity. |
| FR-08 | Top-10 results | When at least 10 searchable catalog items are available, the application displays no more than 10 highest-ranked results. |
| FR-09 | Product details | Every displayed result shows its product name, image and similarity score, using the product ID mapping. |
| FR-10 | Error messages | Invalid uploads, missing catalog artifacts and unreadable images produce understandable error messages rather than an unexplained failure. |

## 8. Non-functional requirements

The values below are **proposed specification targets or policies**. They must be agreed by the team and tested on the selected hardware; they are not measured results.

| ID | Requirement | Proposed target / acceptance method |
|---|---|---|
| NFR-01 | Supported formats | Initially support JPEG/JPG and PNG; verify implementation and document the final list. |
| NFR-02 | Upload size | Proposed maximum: 10 MB per upload; confirm with the team and test boundary cases. |
| NFR-03 | Search latency | Proposed target: under 5 seconds per query on the documented test hardware for the agreed catalog size. Measure and report actual results. |
| NFR-04 | Reproducibility | The same model weights, preprocessing configuration and input should produce repeatable embeddings and ranking, subject to the documented runtime environment. |
| NFR-05 | Privacy | Do not retain customer query uploads after processing unless retention is explicitly required and approved. |
| NFR-06 | Data integrity | Missing, corrupt or unreadable catalog images must be reported and excluded from indexing rather than silently mapped to incorrect products. |
| NFR-07 | Usability | Upload validation and errors must be communicated in clear user-facing language. |

## 9. Acceptance criteria for the MVP

The MVP specification is considered satisfied when:

- A catalog can be loaded and indexed with product IDs preserved.
- A valid customer image can be uploaded and validated.
- Catalog and query images use identical model-specific preprocessing.
- ResNet50 produces 2,048-dimensional image features.
- Catalog vectors are saved and can be mapped to product records.
- Cosine similarity ranks the catalog against a query.
- Up to 10 highest-ranked products are displayed with names, images and scores.
- Invalid or corrupt files are handled with clear errors.
- Retrieval quality is evaluated using at least 30 independent test queries.
- Actual latency is measured and reported on documented hardware.

## 10. Evaluation

Prepare at least 30 independent test queries. Define what counts as a relevant result before calculating metrics.

- **Precision@5:** proportion of the first five returned results that are relevant.
- **Recall@10:** proportion of all known relevant catalog items that appear in the first ten results; report only when relevance is exhaustively known for each query.
- **Latency:** elapsed time for the agreed search operation, with the hardware and measurement method documented.

## 11. Assumptions and open decisions

- Confirm the initial product category with the team.
- Confirm dataset source, access, license and image-to-product mapping before use.
- Confirm supported formats and maximum upload size.
- Confirm the hardware used for latency measurement.
- Agree on the relevance definition for independent test queries.
- Treat similarity scores as similarity measures, not probabilities.
