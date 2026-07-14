# Travel Query Classification Using Large Language Model Fine-Tuning
A simple text classification system developed using a small instruction-tuned large language model (LLM) through the Unsloth library. The task involves classifying travel-related questions into one of seven coarse-grain classes: TTD (Things to Do), TGU (Travel Guide), ACM (Accommodation), TRS (Transport), WTH (Weather), FOD (Food), and ENT (Entertainment). The dataset consists of 5,000 questions that were pre-labelled into coarse and fine-grained classes, but only the coarse-grained labels were used. This report answers the twelve questions, describing how the model was designed, implemented, and evaluated.

## Table of Contents of the Notebook
1. Installing packeges and dependencies
2. Imports and setting constants
3. Data Loading, preparetion and splitting
4. System and prompt builder
5. Model loader and print details
6. Few-shot (0,1,3) selection and evaluation
7. Generation-based evaluation using TEMPERATURE and TOP_P
8. Supervised Fine-Tuning (LoRA, 4-bit) and evaluation
