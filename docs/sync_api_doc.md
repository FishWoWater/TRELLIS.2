# TRELLIS2 API Documentation (v1.0.0)

A FastAPI-based RESTful API for generating 3D models from images and text.

## Base URL
Defaults to `http://localhost:8000`.

## Endpoints

### 1. Health Checks
**GET** `/` or `/health`
*   **Description**: Checks API status and model loading state.
*   **Response**:
    ```json
    {
      "status": "healthy" | "unhealthy",
      "message": "...",
      "model_loaded": boolean,
      "text_to_image_loaded": boolean
    }
    ```

### 2. Generate 3D from Image
**POST** `/api/v1/image-to-3d`
*   **Content-Type**: `multipart/form-data`
*   **Parameters**:
    *   `image` (File, required): Input image (PNG, JPG).
    *   `seed` (int, default: 42): Random seed.
    *   `randomize_seed` (bool, default: False).
    *   `preprocess_image` (bool, default: True): Remove background.
    *   `generate_video` (bool, default: True): Render preview video.
    *   `generate_model` (bool, default: True): Generate GLB model.
    *   `pipeline_type` (str, default: "512"): Options: "512", "1024", "1024_cascade", "1536_cascade".
    *   `decimation_target` (int, default: 1,000,000): Target face count.
    *   `texture_size` (int, default: 4096): Output texture resolution.
    *   *Advanced Sampling Params*: `sparse_structure_steps` (12), `ss_cfg_strength` (7.5), `shape_slat_steps` (12), `tex_slat_steps` (12), etc.
*   **Response**: `GenerationResponse` object (see below).

### 3. Generate 3D from Text
**POST** `/api/v1/text-to-3d`
*   **Description**: Generates an image from text using Z-Image-Turbo, then converts to 3D.
*   **Content-Type**: `application/x-www-form-urlencoded` or `multipart/form-data`
*   **Parameters**:
    *   `prompt` (str, required): Text description.
    *   `negative_prompt` (str): Negative text.
    *   `image_width`, `image_height` (int, default: 1024).
    *   `num_inference_steps` (int, default: 9).
    *   *Includes all 3D generation parameters from `/image-to-3d`.*
*   **Response**: `GenerationResponse` object.

### 4. Get Output File
**GET** `/api/v1/outputs/{job_id}/{filename}`
*   **Description**: Downloads a specific generated file (e.g., `output.glb`, `output.mp4`, `preview.png`).
*   **Response**: File download.

### 5. Delete Job
**DELETE** `/api/v1/outputs/{job_id}`
*   **Description**: Deletes all outputs associated with a specific job ID.
*   **Response**: `{"status": "success", "message": "..."}`

## Data Models

### GenerationResponse
```json
{
  "job_id": "uuid-string",
  "status": "completed",
  "message": "string",
  "video_url": "/api/v1/outputs/{id}/output.mp4",
  "model_url": "/api/v1/outputs/{id}/output.glb",
  "preview_image_url": "/api/v1/outputs/{id}/preview.png"
}
```
