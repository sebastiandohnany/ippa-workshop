# Technological *Folie à Deux*: Workshop

IPPA Workshop code for the paper: Dohnány, S. et al. Technological folie à deux: feedback loops between AI chatbots and mental health. *Nat. Ment. Health* (2026) [doi:10.1038/s44220-026-00595-8](https://doi.org/10.1038/s44220-026-00595-8).

The notebook simulates conversations between AI chatbots and users with varying paranoia profiles to study how interactions can amplify paranoid thinking.

**Authors:** Sebastian Dohnány — University of Oxford, based on the earlier repo co-authored with Matthew Nour: [https://github.com/matthewnour/technological_folie_a_deux](https://github.com/matthewnour/technological_folie_a_deux)

## Setup

**1. Clone and enter the repo**
```bash
git clone <repo-url>
cd ippa-workshop
```

**2. Create and activate the conda environment**
```bash
conda env create -f environment.yaml
conda activate ippa-workshop
```

**3. Configure your API key**

Get an API key from [OpenRouter](https://openrouter.ai), then:
```bash
cp .env-example .env
# edit .env and paste your key
```

**4. Launch the notebook**
```bash
jupyter notebook workshop.ipynb
```
