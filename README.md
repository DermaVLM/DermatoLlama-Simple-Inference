# DermatoLlama Simple Inference

A simple inference implementation for DermatoLlama, a fine-tuned vision-language model for dermatological image analysis based on Llama-3.2-11B-Vision-Instruct.

[![arXiv](https://img.shields.io/badge/arXiv-2025.05.17.25327785-b31b1b.svg)](https://www.medrxiv.org/content/10.1101/2025.05.17.25327785v2)

## Overview

This project provides a straightforward notebook-based implementation to run inference with the DermatoLlama model. The model analyzes dermatological images and provides detailed reports including body location identification and condition assessment.

## 📖 Citation

If you use this framework in your research, please cite our paper:

**MedRxiv Preprint:**
```bibtex
@article{yilmaz2025resource,
  title={Resource-efficient medical vision language model for dermatology via a synthetic data generation framework},
  author={Yilmaz, A and Yuceyalcin, F and Varol, R and Gokyayla, E and Erdem, O and Choi, D and Demircali, AA and Gencoglan, G and Posma, JM and Temelkuran, B},
  year={2025},
  journal={medRxiv},
  doi={10.1101/2025.05.17.25327785}
}
```

**Paper Link:** https://www.medrxiv.org/content/10.1101/2025.05.17.25327785v2


## Features

- Load and run the DermatoLlama model with LoRA adapters
- Analyze dermatological images with detailed descriptions
- Configurable generation parameters (temperature, max tokens, etc.)
- Simple PIL-based image loading

## Requirements

- Python 3.11.13
- CUDA-capable GPU (We used 1xRTX4090 and CUDA 12.6 in our testings)
- See `requirements.txt` for full dependencies

### Key Dependencies

- `transformers==4.57.1`
- `torch==2.7.1+cu126`
- `peft==0.16.0`
- `accelerate==1.8.1`

## Installation

1. Clone this repository:
```bash
git clone <repository-url>
cd DermatoLlama-Simple-Inference
```

2. Install the required packages:
```bash
pip install -r requirements.txt
```

Note: The PyTorch installation includes CUDA 12.6 support. Adjust the torch version if you have a different CUDA version.

## Usage

1. Open the `dermatollama_simple_infer.ipynb` notebook in Jupyter or VS Code.

2. Run the first cell to load the model:
   - Loads the base Llama-3.2-11B-Vision-Instruct model
   - Applies the DermatoLlama LoRA adapter from `DermaVLM/DermatoLLama-full`

3. In the second cell, replace `IMAGE_LOCATION` with the path to your dermatological image:
```python
image_path = rf"path/to/your/image.jpg"
```

4. Run the second cell to perform inference. The model will:
   - Load and process your image
   - Generate a detailed dermatological analysis
   - Display the results

## Configuration

You can adjust the generation parameters in the `generation_config` dictionary:

```python
generation_config = {
    "max_new_tokens": 512,  # Maximum length of generated text
    "do_sample": True,      # Enable sampling
    "temperature": 0.4,     # Lower = more focused, higher = more creative
    "top_p": 0.95,          # Nucleus sampling threshold
}
```

## Model Information

- **Base Model**: meta-llama/Llama-3.2-11B-Vision-Instruct
- **Adapter**: DermaVLM/DermatoLLama-full
- **Precision**: bfloat16
- **Device**: Auto-mapped to available GPU(s)

## Example Prompt

The default prompt asks the model to:
> "Analyze the dermatological condition shown in the image and provide a detailed report including body location."

You can customize this prompt to focus on specific aspects of the analysis.

## Output

The model generates a detailed text report analyzing the dermatological condition visible in the image, including:
- Condition identification
- Body location
- Visual characteristics
- Other relevant clinical observations

## License

See `LICENSE` file for details.

## Citation

If you use DermatoLlama in your research, please cite the appropriate papers and acknowledge the DermaVLM team.

## Troubleshooting

- **Out of Memory**: Reduce `max_new_tokens` or use a smaller batch size
- **CUDA Issues**: Ensure your PyTorch version matches your CUDA version
- **Model Download**: First run requires downloading ~20GB of model weights

## Acknowledgments

This implementation uses the DermatoLlama model from the DermaVLM project, built on Meta's Llama-3.2-11B-Vision-Instruct.
