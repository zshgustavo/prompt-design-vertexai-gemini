# prompt-design-vertexai-gemini

Google Colab notebook that practices prompt design with Vertex AI text generation (the `text-bison` model).

The notebook `prompt_design_vertex_ai.ipynb` does the following:

1. Installs `google-cloud-core`, `google-cloud-bigquery`, `google-cloud-aiplatform`, and a `shapely<2` constraint.
2. Optionally restarts the Colab kernel after the installs.
3. Authenticates the Colab user and initializes Vertex AI with a `PROJECT_ID` and `REGION` read from Colab secrets (`userdata`).
4. Loads `TextGenerationModel.from_pretrained("text-bison")` and runs a sample prompt about naming a dried-flower shop (`max_output_tokens=256`).

## Requirements

- A Google Cloud project with the Vertex AI API enabled
- Permission to run text-generation models in that project
- Google Colab, or a local Python 3 environment with the packages in `requirements.txt` (the notebook imports `google.colab`, so Colab is the path that matches the source as written)

## How to run

1. Open the notebook in Colab (the file already has Colab metadata and an "Open in Colab" badge).
2. Store `PROJECT_ID` and `REGION` as Colab secrets. Do not hard-code them in the notebook.
3. Run the cells in order. One cell restarts the kernel on purpose after installing packages; continue from the import/authentication cells after the restart.

```bash
pip install -r requirements.txt
jupyter notebook prompt_design_vertex_ai.ipynb
```

Local execution still needs Application Default Credentials and will require adapting the Colab-only `userdata` / `auth.authenticate_user()` calls.
