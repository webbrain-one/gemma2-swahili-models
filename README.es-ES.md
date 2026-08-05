

![D](https://github.com/user-attachments/assets/85d65364-360c-40f6-b144-14543757b26b)

# Gemma 2 Swahili 🌍

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![Hugging Face](https://img.shields.io/badge/🤗%20Hugging%20Face-Models-yellow)](https://huggingface.co/collections/Alfaxad/gemma-2-swahili-678c96591c0169c0bc1d4c34)
[![Kaggle](https://img.shields.io/badge/Kaggle-Models-blue)](https://www.kaggle.com/models/alfaxadeyembe/gemma-2-swahili)
[![Documentation](https://img.shields.io/badge/Documentation-Technical%20Reports-green)](Technical-Reports/)

Gemma 2 Swahili es un conjunto integral de modelos de lenguaje específicamente adaptados para la comprensión y generación del idioma swahili. Este proyecto lleva capacidades avanzadas de IA a más de 200 millones de hablantes de swahili mediante una adaptación eficiente de los modelos Gemma 2 de Google.

## Models 🚀

| Modelo | Parámetros | Tipo | Memoria | Enlaces |
|-------|------------|------|---------|-------|
| Gemma2-2B-Swahili-Preview | 2B | Base | ~4GB | [HF](https://huggingface.co/Alfaxad/gemma2-2b-swahili-preview) \| [Kaggle](https://www.kaggle.com/models/alfaxadeyembe/gemma-2-swahili/transformers/gemma2-2b-swahili-preview) |
| Gemma2-2B-Swahili-IT | 2B | Afinado por instrucciones | ~4GB | [HF](https://huggingface.co/Alfaxad/gemma2-2b-swahili-it) \| [Kaggle](https://www.kaggle.com/models/alfaxadeyembe/gemma-2-swahili/transformers/gemma2-2b-swahili-it) |
| Gemma2-9B-Swahili-IT | 9B | Afinado por instrucciones | ~18GB | [HF](https://huggingface.co/Alfaxad/gemma2-9b-swahili-it) \| [Kaggle](https://www.kaggle.com/models/alfaxadeyembe/gemma-2-swahili/transformers/gemma2-9b-swahili-it) |
| Gemma2-27B-Swahili-IT (4-bit) | 27B | Afinado por instrucciones | ~54GB | [HF](https://huggingface.co/Alfaxad/gemma2-27b-swahili-it) \| [Kaggle](https://www.kaggle.com/models/alfaxadeyembe/gemma-2-swahili/transformers/gemma2-27b-swahili-it) |

## Características ✨

- Generación nativa del idioma swahili
- Seguimiento avanzado de instrucciones en swahili
- Alto rendimiento en tareas académicas y profesionales
- Conciencia del contexto cultural para contenido del África Oriental
- Opciones de despliegue eficientes para diferentes escalas

## Rendimiento 📊

### Resultados de Evaluación

| Modelo | MMLU (SW) | Sentimiento | Traducción |
|-------|-----------|-----------|-------------|
| 2B-IT | 34.17% (+19.17) | 66.50% (+17.50) | 0.3735 BLEU-1 |
| 9B-IT | 55.83% (+12.50) | 86.50% (+3.08) | 0.4709 BLEU-1 |
| 27B-IT (4-bit) | 54.17% (+34.17) | 88.50% (+1.00) | 0.4994 BLEU-1 |

## Inicio Rápido 🚀

### Instalación

```bash
pip install transformers accelerate
```

### Uso Básico

```python
import torch
from transformers import AutoTokenizer, AutoModelForCausalLM

# Load model and tokenizer
model_path = "Alfaxad/gemma2-2b-swahili-it"
tokenizer = AutoTokenizer.from_pretrained(model_path)
model = AutoModelForCausalLM.from_pretrained(
    model_path,
    device_map="auto",
    torch_dtype=torch.bfloat16
)

# Generate text
prompt = "Eleza umuhimu wa teknolojia ya kidijitali"
inputs = tokenizer(prompt, return_tensors="pt")
outputs = model.generate(
    **inputs,
    max_new_tokens=500,
    do_sample=True,
    temperature=0.7,
    top_p=0.95
)
print(tokenizer.decode(outputs[0], skip_special_tokens=True))
```

### Uso de Cuantización de 4 bits (para modelos de 9B y 27B)

```python
from transformers import BitsAndBytesConfig

# Quantization config
bnb_config = BitsAndBytesConfig(
    load_in_4bit=True,
    bnb_4bit_quant_type="nf4",
    bnb_4bit_compute_dtype=torch.bfloat16,
    bnb_4bit_use_double_quant=True
)

# Load model with quantization
model = AutoModelForCausalLM.from_pretrained(
    model_path,
    quantization_config=bnb_config,
    device_map="auto",
    trust_remote_code=True
)
```

## Documentación 📚

- [Informes Técnicos](Technical-Reports)
- [Cuadernos de Entrenamiento](Notebooks)
- [Resultados de Evaluación](Technical-Reports/Gemma2%20Swahili%20Models%20Benchmarking%20Report.pdf)
- [Tarjetas de Modelo](https://huggingface.co/collections/Alfaxad/gemma-2-swahili-678c96591c0169c0bc1d4c34)

## Evaluaciones 📊

Evaluación exhaustiva en múltiples tareas:
- Swahili MMLU (14.042 preguntas)
- Análisis de Sentimiento (3.925 muestras)
- Calidad de Traducción (corpus de Wikimedia)

## Metodología de Entrenamiento 🔬

Los modelos se afinaron utilizando:
- LoRA para los modelos de 2B y 9B
- QLoRA para el modelo de 27B
- Entrenamiento de precisión mixta
- Gradient checkpointing
- Tamaños de lote optimizados

## Citas 📖

```bibtex
@software{Gemma 2 swahili,
  title = {Gemma 2 Swahili: State-of-the-art Swahili Variations of Gemma Models},
  author = {Eyembe, Alfaxad and Mtenga, Mrina},
  year = {2025},
  publisher = {GitHub},
  url = {https://github.com/Gemma-2-Swahili}
}
```

## Agradecimientos 🙏

- Al equipo de Gemma de Google por los modelos base
- A Lelapa AI por el conjunto de datos Inkuba-Mono
- A Neurotech por el conjunto de datos de Análisis de Sentimiento en Swahili
- Al proyecto GouRMET por los datos de traducción
- A Bactrian X por los datos de instrucciones
- A Chris Ngiongolo por el Swahili MMLU

## Licencia 📝

Este proyecto está licenciado bajo la Licencia Apache 2.0; consulta el archivo [LICENSE](LICENSE) para más detalles.

## Contribuciones 🤝

¡Agradecemos las contribuciones! Por favor, consulta nuestro [CONTRIBUTING.md](CONTRIBUTING.md) para conocer las directrices.
