<img src="assets/banner.svg" width="100%" alt="A jar of pickles. A scan passes over it and one pickle turns red, labelled os.system(). Text: One of these pickles runs code on your machine. I find it before you load it.">

# Hi, I'm Hillel Ohayon

I'm an AI engineer and AI security researcher. At work I take AI models from fine-tuning to production. At Ariel University I research how to catch the ones that attack you.

[LinkedIn](https://www.linkedin.com/in/hillel-ohayon-195797230/) | [SafePickle paper](https://arxiv.org/abs/2602.19818) | [Email me](mailto:hilleloh@gmail.com)

## Try it yourself

Many AI models are shared as Python pickle files. Paste this into Python. It's harmless:

```python
import pickle

class Model:
    def __reduce__(self):
        return print, ("I ran, and you only loaded a file.",)

model_file = pickle.dumps(Model())
pickle.loads(model_file)
```

You never called `print`. Loading the file did. An attacker can replace it with a command that takes over your machine.

## SafePickle finds the bad ones

SafePickle is a machine learning scanner I built with Daniel Gilkarov and Ran Dubin. It reads a file's bytecode without running it and decides whether it's malicious.

| Scanner | F1 score on 727 files from Hugging Face |
|:--|--:|
| **SafePickle** | **90.0%** |
| Fickling | 62.8% |
| PickleScan | 19.2% |
| ModelScan | 18.7% |
| VirusTotal | 14.0% |
| ClamAV | 7.2% |

It was also the only method we compared that caught all 9 Hide-and-Seek models, which were built to evade scanners.

[Read the paper on arXiv](https://arxiv.org/abs/2602.19818) (2026, submitted to IEEE Access)

## More things I've built

- **[KNN+X](https://github.com/danigil/KNN-X)** makes k-nearest neighbors smarter: when the neighbors' vote is too close, it trains a second classifier on them. [Published at CSCML 2024](https://cris.iucc.ac.il/en/publications/knnx/) with Daniel Gilkarov and Lee-Ad Gottlieb.
- **[PyGeoGebra](https://github.com/HILLELOH/Project_Geo_Gebra)** is GeoGebra rebuilt in Python, with a canvas you can draw on, live equations and geometry algorithms.
- **Steganalysis in neural networks** is a statistical algorithm that detects hidden patterns in deep learning models.

## Experience

- **AI Engineer**, Feb 2026 – present. I fine-tune open-source models, design neural networks for classification, and run them in production.
- **Team Lead, Data Analysts & BI**, May 2025 – Feb 2026. I led a cross-functional team that built large-scale ETL pipelines, real-time analytics and executive dashboards.
- **Data Analyst**, Jan 2024 – Dec 2024. I turned large-scale data into analysis that supported operational decisions.

## Education

- **M.Sc. in Computer Science, Data Science & AI track**, Ariel University, Oct 2025 – present. With thesis. Awarded a graduate research prize in 2026.
- **B.Sc. in Computer Science & Mathematics**, Ariel University, 2020 – 2024.

## Tools I use

- **AI:** Hugging Face, vLLM, MCP, agent frameworks, scikit-learn
- **Data:** Airflow, dbt, Kafka, Trino, ClickHouse, CockroachDB, Tableau, Grafana
- **Code:** Python, SQL, Java, C/C++, Node.js, Docker, Git

## Talk to me

If you work on AI security, or you're deciding whether to trust a model you downloaded, I'd like to hear from you: [hilleloh@gmail.com](mailto:hilleloh@gmail.com) or [hillel.ohayon@msmail.ariel.ac.il](mailto:hillel.ohayon@msmail.ariel.ac.il).
