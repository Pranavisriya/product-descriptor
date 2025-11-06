# Product descriptor

An agent that parses product descriptions and returns the key details in clean JSON.
## Prerequisites

- Python 3.12 or higher
- uv
- API keys for:
  - Groq


## Installation

1. Clone the repository:
```bash
git clone https://github.com/Pranavisriya/product-descriptor.git
cd product-descriptor
```

2. Create a virtual python environment in this repo
```bash
conda create -p venv python=3.12 -y
```

Any other method can also be used to create python environment.

3. Activate python environment
```bash
conda activate ./venv
```

4. Install `uv` in the environment if it is not present
```bash
pip install uv
```

5. Install dependencies using uv:
```bash
uv add -r requirements.txt
```

6. Create a `.env` file in the project root with your API keys:
```
GROQ_API_KEY=your_groqapi_key
```

## Usage

Run the frontend using app.py:
```bash
streamlit run app.py
```


## Features

- Extracts salient fields from text product descriptions
- Outputs a normalized JSON structure for downstream use


## License

This project is licensed under the terms included in the LICENSE file.

## Author

Pranavi Sriya (pranavisriyavajha9@gmail.com)


